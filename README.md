<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>تعارف لايف - Taarof Live</title>
  <style>
    :root {
      --primary: #008069;
      --bg: #f0f2f5;
      --card: #ffffff;
      --text: #111b21;
      --muted: #667781;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); }
    .app { max-width: 960px; margin: 0 auto; min-height: 100vh; background: var(--card); display: flex; flex-direction: column; }
    header { background: var(--primary); color: #fff; padding: 14px 18px; display: flex; align-items: center; justify-content: space-between; gap: 10px; }
    .btn { border: none; border-radius: 8px; padding: 9px 14px; cursor: pointer; font-weight: 600; }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-light { background: rgba(255,255,255,0.18); color: #fff; }
    .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text); }
    .panel { padding: 18px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 12px; }
    .card { border: 1px solid var(--border); border-radius: 12px; padding: 12px; background: #fff; }
    .avatar { width: 64px; height: 64px; border-radius: 50%; object-fit: cover; border: 2px solid var(--primary); }
    input, select, textarea { width: 100%; padding: 10px; border: 1px solid var(--border); border-radius: 8px; margin-bottom: 10px; }
    .row { display: flex; gap: 8px; align-items: center; }
    .chat-box { height: 320px; overflow-y: auto; border: 1px solid var(--border); border-radius: 10px; padding: 12px; background: #efeae2; display: flex; flex-direction: column; gap: 8px; }
    .msg { max-width: 75%; padding: 8px 12px; border-radius: 10px; background: #fff; align-self: flex-start; }
    .msg.me { background: #d9fdd3; align-self: flex-end; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div class="row">
        <button id="backBtn" class="btn btn-light hidden" onclick="goBack()">← رجوع</button>
        <strong>تعارف لايف</strong>
      </div>
      <div id="userBadge" class="row hidden">
        <span id="userName"></span>
        <button class="btn btn-light" onclick="logout()">خروج</button>
      </div>
    </header>

    <!-- شاشة الدخول وإنشاء الحساب -->
    <section id="authScreen" class="panel">
      <h2>تسجيل الدخول / إنشاء حساب</h2>
      <input id="email" type="email" placeholder="البريد الإلكتروني (Gmail أو غيره)" />
      <input id="password" type="password" placeholder="كلمة المرور (6 أحرف على الأقل)" />
      <div class="row">
        <button class="btn btn-primary" onclick="signIn()">دخول</button>
        <button class="btn btn-outline" onclick="openSignup()">إنشاء حساب جديد</button>
      </div>
      <p id="authMsg" style="color:#b91c1c;"></p>
    </section>

    <!-- نموذج إكمال الملف الشخصي -->
    <section id="signupScreen" class="panel hidden">
      <h3>معلومات الحساب للتعارف</h3>
      <input id="firstName" placeholder="الاسم الشخصي" />
      <input id="lastName" placeholder="النسب" />
      <input id="age" type="number" min="18" max="99" placeholder="السن" />
      <input id="city" placeholder="المدينة (مثال: مراكش، جرسيف، باريس، مدريد)" />
      <textarea id="bio" placeholder="نبذة مختصرة"></textarea>
      <label>الصورة الشخصية:</label>
      <input id="avatarFile" type="file" accept="image/*" />
      <button class="btn btn-primary" onclick="registerAndSaveProfile()">حفظ الحساب والمتابعة</button>
    </section>

    <!-- الشاشة الرئيسية -->
    <section id="mainScreen" class="panel hidden">
      <div class="row" style="margin-bottom:14px;">
        <input id="citySearch" placeholder="ابحث عن أشخاص حسب المدينة..." style="margin:0;" />
        <button class="btn btn-primary" onclick="loadProfiles()">بحث</button>
      </div>
      <div id="profilesGrid" class="grid"></div>

      <div id="chatSection" class="hidden" style="margin-top:20px;">
        <h3 id="chatWithTitle">المحادثة</h3>
        <div id="chatBox" class="chat-box"></div>
        <div class="row" style="margin-top:8px;">
          <input id="msgInput" placeholder="اكتب رسالة..." style="margin:0;" />
          <button class="btn btn-primary" onclick="sendChatMessage()">إرسال</button>
        </div>
      </div>
    </section>
  </div>

  <script type="module">
    import { createClient } from "https://cdn.jsdelivr.net/npm/@supabase/supabase-js/+esm";

    // ضع بيانات مشروعك من Supabase (Project Settings > API)
    const SUPABASE_URL = "https://YOUR_PROJECT_REF.supabase.co";
    const SUPABASE_ANON_KEY = "YOUR_ANON_KEY";
    const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    let currentUser = null;
    let activePeer = null;
    let channel = null;
    const historyStack = [];

    function showScreen(id, pushHistory = true) {
      const current = ["authScreen", "signupScreen", "mainScreen"].find(
        (s) => !document.getElementById(s).classList.contains("hidden")
      );
      if (pushHistory && current && current !== id) historyStack.push(current);

      ["authScreen", "signupScreen", "mainScreen"].forEach((s) =>
        document.getElementById(s).classList.add("hidden")
      );
      document.getElementById(id).classList.remove("hidden");
      document.getElementById("backBtn").classList.toggle("hidden", historyStack.length === 0);
    }

    window.goBack = () => {
      const chatSec = document.getElementById("chatSection");
      if (!chatSec.classList.contains("hidden")) {
        chatSec.classList.add("hidden");
        activePeer = null;
        return;
      }
      const prev = historyStack.pop();
      if (prev) showScreen(prev, false);
    };

    window.openSignup = () => showScreen("signupScreen");

    window.signIn = async () => {
      const email = document.getElementById("email").value.trim();
      const password = document.getElementById("password").value;
      const { data, error } = await supabase.auth.signInWithPassword({ email, password });
      if (error) return (document.getElementById("authMsg").textContent = error.message);
      currentUser = data.user;
      afterLogin();
    };

    window.registerAndSaveProfile = async () => {
      const email = document.getElementById("email").value.trim();
      const password = document.getElementById("password").value;
      const first_name = document.getElementById("firstName").value.trim();
      const last_name = document.getElementById("lastName").value.trim();
      const age = Number(document.getElementById("age").value);
      const city = document.getElementById("city").value.trim();
      const bio = document.getElementById("bio").value.trim();
      const file = document.getElementById("avatarFile").files[0];

      const { data, error } = await supabase.auth.signUp({ email, password });
      if (error) return alert(error.message);
      currentUser = data.user;

      let avatar_url = "https://via.placeholder.com/150";
      if (file && currentUser) {
        const path = `${currentUser.id}/${Date.now()}-${file.name}`;
        const up = await supabase.storage.from("avatars").upload(path, file, { upsert: true });
        if (!up.error) {
          avatar_url = supabase.storage.from("avatars").getPublicUrl(path).data.publicUrl;
        }
      }

      if (currentUser) {
        await supabase.from("profiles").upsert({
          id: currentUser.id, first_name, last_name, age, city, bio, avatar_url
        });
      }
      afterLogin();
    };

    async function afterLogin() {
      document.getElementById("userBadge").classList.remove("hidden");
      document.getElementById("userName").textContent = currentUser.email;
      showScreen("mainScreen");
      await loadProfiles();
      subscribeRealtime();
    }

    window.logout = async () => {
      await supabase.auth.signOut();
      currentUser = null;
      historyStack.length = 0;
      document.getElementById("userBadge").classList.add("hidden");
      showScreen("authScreen", false);
    };

    window.loadProfiles = async () => {
      const city = document.getElementById("citySearch").value.trim();
      let q = supabase.from("profiles").select("*");
      if (city) q = q.ilike("city", `%${city}%`);
      const { data } = await q;

      const grid = document.getElementById("profilesGrid");
      grid.innerHTML = "";
      (data || [])
        .filter((p) => p.id !== currentUser?.id)
        .forEach((p) => {
          const div = document.createElement("div");
          div.className = "card";
          div.innerHTML = `
            <div class="row">
              <img class="avatar" src="${p.avatar_url || "https://via.placeholder.com/150"}" alt="" />
              <div>
                <strong>${p.first_name} ${p.last_name}</strong><br/>
                <small>${p.age ?? ""} سنة • ${p.city ?? ""}</small>
              </div>
            </div>
            <p style="font-size:13px;color:#475569;">${p.bio || ""}</p>
            <button class="btn btn-primary" onclick="openChat('${p.id}', '${p.first_name} ${p.last_name}')">محادثة</button>
          `;
          grid.appendChild(div);
        });
    };

    window.openChat = async (peerId, peerName) => {
      activePeer = { id: peerId, name: peerName };
      document.getElementById("chatWithTitle").textContent = `محادثة مع ${peerName}`;
      document.getElementById("chatSection").classList.remove("hidden");
      document.getElementById("backBtn").classList.remove("hidden");

      const { data } = await supabase
        .from("messages")
        .select("*")
        .or(`and(sender_id.eq.${currentUser.id},receiver_id.eq.${peerId}),and(sender_id.eq.${peerId},receiver_id.eq.${currentUser.id})`)
        .order("created_at", { ascending: true });

      const box = document.getElementById("chatBox");
      box.innerHTML = "";
      (data || []).forEach(renderMessage);
      box.scrollTop = box.scrollHeight;
    };

    function renderMessage(m) {
      if (!activePeer) return;
      const isPair =
        (m.sender_id === currentUser.id && m.receiver_id === activePeer.id) ||
        (m.sender_id === activePeer.id && m.receiver_id === currentUser.id);
      if (!isPair) return;

      const div = document.createElement("div");
      div.className = `msg ${m.sender_id === currentUser.id ? "me" : ""}`;
      div.textContent = m.content;
      document.getElementById("chatBox").appendChild(div);
    }

    window.sendChatMessage = async () => {
      const input = document.getElementById("msgInput");
      const content = input.value.trim();
      if (!content || !activePeer) return;
      input.value = "";
      await supabase.from("messages").insert({
        sender_id: currentUser.id,
        receiver_id: activePeer.id,
        content
      });
    };

    function subscribeRealtime() {
      if (channel) supabase.removeChannel(channel);
      channel = supabase
        .channel("dm-feed")
        .on("postgres_changes", { event: "INSERT", schema: "public", table: "messages" }, (payload) => {
          renderMessage(payload.new);
        })
        .subscribe();
    }
  </script>
</body>
</html>
