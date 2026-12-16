
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Mivili</title>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<style>
:root{--green:#19b879;--dark:#087d51;--bg:#eff8f2;--white:#fff;--text:#183c2c}
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:var(--bg);color:var(--text)}
header{background:var(--green);color:white;padding:17px;display:flex;align-items:center;justify-content:space-between}
header h1{margin:0;font-size:25px}
button{border:0;border-radius:10px;padding:11px 15px;background:var(--green);color:white;font-weight:bold;cursor:pointer;margin:3px}
button:hover{background:var(--dark)}
input{width:100%;padding:13px;border:1px solid #c9ded0;border-radius:10px;margin:7px 0;font-size:15px}
.panel{background:white;padding:20px;border-radius:15px;box-shadow:0 3px 15px #0000000c;margin:15px auto;max-width:480px}
.hidden{display:none!important}
.tabs{display:flex;gap:8px;margin-bottom:15px}
.tabs button{flex:1}
.user{padding:13px;border-bottom:1px solid #e4eee7;cursor:pointer}
.user:hover{background:#eff8f2}
#messages{height:300px;overflow:auto;padding:12px;background:#f4faf5;border-radius:12px;margin:12px 0}
.message{background:#d9f5e5;padding:10px;border-radius:12px;margin:7px 0;max-width:85%;overflow-wrap:anywhere}
.message.mine{margin-left:auto;background:#b9ecd0}
.small{font-size:12px;color:#71907d}
.message audio{width:100%;max-width:250px;margin-top:5px}
.row{display:flex;gap:5px;flex-wrap:wrap;align-items:center}
.row button{flex:1}
.danger{background:#d94b4b}
.danger:hover{background:#a82d2d}
.callbox{position:fixed;inset:0;background:#0009;display:flex;align-items:center;justify-content:center;padding:15px;z-index:10}
.callcard{background:white;border-radius:20px;padding:25px;width:100%;max-width:360px;text-align:center;box-shadow:0 8px 35px #0003}
.callcard h2{margin:10px 0}
.callbuttons{display:flex;justify-content:center;gap:15px;margin:20px 0}
.callbuttons button{border-radius:50%;width:58px;height:58px;font-size:20px}
#volume{width:100%}
</style>
</head>
<body>

<header>
<h1>Mivili</h1>
<button onclick="showAdminLogin()">Администратор</button>
</header>

<section id="auth" class="panel">
<h2 id="authTitle">Вход в Mivili</h2>
<div class="tabs">
<button onclick="setMode('login')">Войти</button>
<button onclick="setMode('register')">Регистрация</button>
</div>
<input id="userId" placeholder="ID пользователя">
<input id="userName" placeholder="Ваше имя" class="hidden">
<input id="userPass" type="password" placeholder="Пароль">
<button style="width:100%" onclick="authenticate()">Продолжить</button>
<p id="authError"></p>
</section>

<section id="app" class="hidden">
<div class="panel">
<h2>Привет, <span id="myName"></span>!</h2>
<p class="small">Ваш ID: <span id="myId"></span></p>
<input id="search" placeholder="Найти пользователя..." oninput="renderUsers()">
<div id="users"></div>
<button onclick="logout()">Выйти</button>
</div>

<div id="chat" class="panel hidden">
<h2 id="chatTitle">Чат</h2>
<div id="messages"></div>
<input id="messageInput" placeholder="Напишите сообщение..." onkeydown="if(event.key==='Enter')sendMessage()">
<div class="row">
<button onclick="sendMessage()">Отправить</button>
<button onclick="startRecording()" id="recordButton">🎙 Аудио</button>
<button onclick="startCall()">📞 Позвонить</button>
</div>
<p id="recordStatus" class="small"></p>
<p id="callStatus" class="small"></p>
</div>
</section>

<section id="adminLogin" class="panel hidden">
<h2>Вход администратора</h2>
<input id="adminPassword" type="password" placeholder="Пароль администратора">
<button onclick="adminAuthenticate()">Войти</button>
<button onclick="hideAdmin()">Назад</button>
<p id="adminError"></p>
</section>

<section id="adminPanel" class="panel hidden">
<h2>Панель администратора</h2>
<p class="small">Управление аккаунтами Mivili</p>
<input id="adminSearch" placeholder="Поиск по ID или имени" oninput="renderAdminUsers()">
<div id="adminUsers"></div>
<button onclick="adminLogout()">Выйти из панели</button>
</section>

<div id="incomingCall" class="callbox hidden">
<div class="callcard">
<div style="font-size:38px">📞</div>
<h2 id="incomingName">Входящий звонок</h2>
<p class="small">Вам звонят в Mivili</p>
<div class="callbuttons">
<button class="danger" onclick="rejectCall()">✕</button>
<button onclick="acceptCall()">✓</button>
</div>
<p>Отклонить · Принять</p>
</div>
</div>

<div id="activeCall" class="callbox hidden">
<div class="callcard">
<div style="font-size:38px">📞</div>
<h2 id="activeCallName">Звонок</h2>
<p id="callTimer" class="small">Соединение...</p>
<div class="callbuttons">
<button id="muteButton" onclick="toggleMute()">🎙</button>
<button class="danger" onclick="endCall()">✕</button>
</div>
<label class="small">Громкость собеседника</label>
<input id="volume" type="range" min="0" max="1" step="0.05" value="1" oninput="setVolume(this.value)">
<p class="small">Микрофон · Завершить звонок</p>
</div>
</div>

<audio id="remoteAudio" autoplay></audio>

<script>
const DB="https://mivili-90f16-default-rtdb.firebaseio.com";
const ADMIN_PASSWORD="Mivili#9Qx!72_Rp@L5v$K8";

let mode="login",me=null,activeUser=null,peer=null;
let currentCall=null,localStream=null,incoming=null;
let recorder=null,audioChunks=[],recording=false;
let usersCache={},poller=null,muted=false,callStarted=0,timer=null;
let messageKeys=new Set();

function $(id){return document.getElementById(id)}
function setMode(next){
 mode=next;
 $("authTitle").textContent=next==="login"?"Вход в Mivili":"Регистрация";
 $("userName").classList.toggle("hidden",next!=="register");
 $("userId").placeholder=next==="register"?"Желаемый ID":"ID пользователя";
 $("authError").textContent="";
}
async function dbGet(path){
 const r=await fetch(`${DB}/${path}.json`);
 if(!r.ok)throw Error("Ошибка подключения к серверу");
 return r.json();
}
async function dbPut(path,data){
 const r=await fetch(`${DB}/${path}.json`,{
 method:"PUT",headers:{"Content-Type":"application/json"},
 body:JSON.stringify(data)
 });
 if(!r.ok)throw Error("Не удалось сохранить данные");
 return r.json();
}
async function authenticate(){
 const id=$("userId").value.trim(),pass=$("userPass").value;
 const name=$("userName").value.trim();
 try{
  if(!id||!pass)throw Error("Заполните ID и пароль");
  if(mode==="register"){
   if(!name)throw Error("Введите имя");
   if(pass.length<8)throw Error("Пароль должен содержать минимум 8 символов");
   const old=await dbGet("users/"+encodeURIComponent(id));
   if(old)throw Error("Этот ID уже занят");
   await dbPut("users/"+encodeURIComponent(id),{id,name,pass});
  }
  const account=await dbGet("users/"+encodeURIComponent(id));
  if(!account||account.pass!==pass)throw Error("Неверный ID или пароль");
  me={id:account.id,name:account.name};
  localStorage.setItem("mivili_cloud_id",me.id);
  openApp();
 }catch(e){$("authError").textContent=e.message}
}
async function openApp(){
 $("auth").classList.add("hidden");
 $("adminLogin").classList.add("hidden");
 $("app").classList.remove("hidden");
 $("myName").textContent=me.name;
 $("myId").textContent=me.id;
 await loadUsers();
 connectPeer();
 if(poller)clearInterval(poller);
 poller=setInterval(()=>{loadUsers();if(activeUser)loadMessages()},3000);
}
async function loadUsers(){
 try{usersCache=await dbGet("users")||{};renderUsers()}
 catch(e){console.error(e)}
}
function renderUsers(){
 if(!me)return;
 const q=$("search").value.toLowerCase(),root=$("users");
 root.innerHTML="";
 Object.values(usersCache).forEach(u=>{
  if(!u||u.id===me.id)return;
  if(!(`${u.name} ${u.id}`).toLowerCase().includes(q))return;
  const d=document.createElement("div");
  d.className="user";d.textContent=u.name+" · ID "+u.id;
  d.onclick=()=>openChat(u);root.appendChild(d);
 });
}
function openChat(user){
 activeUser=user;messageKeys.clear();
 $("chat").classList.remove("hidden");
 $("chatTitle").textContent=user.name;
 loadMessages();
}
function chatPath(){
 const ids=[me.id,activeUser.id].sort();
 return "messages/"+encodeURIComponent(ids[0]+"_"+ids[1]);
}
async function loadMessages(){
 if(!activeUser)return;
 try{
  const data=await dbGet(chatPath())||{};
  const root=$("messages");
  Object.entries(data).forEach(([key,m])=>{
   if(messageKeys.has(key))return;
   messageKeys.add(key);
   const div=document.createElement("div");
   div.className="message"+(m.from===me.id?" mine":"");
   const label=document.createElement("div");
   label.textContent=m.fromName+":";
   div.appendChild(label);
   if(m.type==="audio"){
    const audio=document.createElement("audio");
    audio.controls=true;audio.src=m.audio;
    div.appendChild(audio);
   }else{
    const body=document.createElement("div");
    body.textContent=m.text||"";div.appendChild(body);
   }
   root.appendChild(div);
  });
  root.scrollTop=root.scrollHeight;
 }catch(e){console.error(e)}
}
async function sendMessage(){
 const input=$("messageInput"),text=input.value.trim();
 if(!text||!activeUser)return;
 try{
  const data=await dbGet(chatPath())||{};
  data[Date.now()+"_"+Math.random().toString(36).slice(2,7)]={
   from:me.id,fromName:me.name,text,type:"text",time:Date.now()
  };
  await dbPut(chatPath(),data);
  input.value="";await loadMessages();
 }catch(e){alert(e.message)}
}
async function startRecording(){
 if(recording){recorder.stop();return}
 if(!activeUser)return alert("Сначала откройте чат");
 try{
  const stream=await navigator.mediaDevices.getUserMedia({audio:true});
  audioChunks=[];
  recorder=new MediaRecorder(stream);
  recorder.ondataavailable=e=>{if(e.data.size)audioChunks.push(e.data)};
  recorder.onstop=async()=>{
   try{
    const blob=new Blob(audioChunks,{type:recorder.mimeType||"audio/webm"});
    if(blob.size>2*1024*1024)throw Error("Аудио слишком длинное. Запишите короче.");
    const reader=new FileReader();
    reader.onloadend=async()=>{
     try{
      const data=await dbGet(chatPath())||{};
      data[Date.now()+"_"+Math.random().toString(36).slice(2,7)]={
       from:me.id,fromName:me.name,type:"audio",audio:reader.result,time:Date.now()
      };
      await dbPut(chatPath(),data);await loadMessages();
      $("recordStatus").textContent="Аудиосообщение отправлено";
     }catch(e){alert(e.message)}
    };
    reader.readAsDataURL(blob);
   }catch(e){alert(e.message)}
   stream.getTracks().forEach(t=>t.stop());
   recording=false;$("recordButton").textContent="🎙 Аудио";
  };
  recorder.start();recording=true;
  $("recordButton").textContent="■ Остановить";
  $("recordStatus").textContent="Идёт запись...";
 }catch(e){alert("Не удалось включить микрофон: "+e.message)}
}
function connectPeer(){
 if(!window.Peer){$("callStatus").textContent="Сервис звонков недоступен";return}
 peer=new Peer("mivili-"+me.id);
 peer.on("open",()=>{$("callStatus").textContent="Сервис звонков готов"});
 peer.on("call",call=>{
  if(currentCall||incoming){call.close();return}
  incoming=call;
  $("incomingName").textContent=activeUser&&activeUser.id===call.peer.replace("mivili-","")?activeUser.name:"Входящий звонок";
  $("incomingCall").classList.remove("hidden");
 });
 peer.on("error",err=>{$("callStatus").textContent="Ошибка звонка: "+err.type});
}
async function startCall(){
 if(!activeUser||!peer)return alert("Откройте чат с пользователем");
 try{
  localStream=await navigator.mediaDevices.getUserMedia({audio:true});
  currentCall=peer.call("mivili-"+activeUser.id,localStream);
  if(!currentCall)throw Error("Не удалось начать вызов");
  setupCall(currentCall,activeUser.name);
  $("activeCall").classList.remove("hidden");
  $("activeCallName").textContent=activeUser.name;
  $("callTimer").textContent="Вызов...";
 }catch(e){cleanupCall();alert("Не удалось начать звонок: "+e.message)}
}
async function acceptCall(){
 if(!incoming)return;
 try{
  localStream=await navigator.mediaDevices.getUserMedia({audio:true});
  currentCall=incoming;incoming=null;
  currentCall.answer(localStream);
  $("incomingCall").classList.add("hidden");
  $("activeCall").classList.remove("hidden");
  setupCall(currentCall,$("incomingName").textContent);
 }catch(e){alert("Не удалось включить микрофон");rejectCall()}
}
function setupCall(call,name){
 $("activeCallName").textContent=name||"Звонок";
 call.on("stream",stream=>{
  const audio=$("remoteAudio");
  audio.srcObject=stream;audio.volume=Number($("volume").value);
  audio.play().catch(()=>{});
  callStarted=Date.now();
  $("callTimer").textContent="Звонок подключён";
  if(timer)clearInterval(timer);
  timer=setInterval(()=>{
   const sec=Math.floor((Date.now()-callStarted)/1000);
   $("callTimer").textContent=
    "Разговор: "+String(Math.floor(sec/60)).padStart(2,"0")+":"+String(sec%60).padStart(2,"0");
  },1000);
 });
 call.on("close",()=>cleanupCall());
 call.on("error",()=>cleanupCall());
}
function rejectCall(){
 if(incoming){incoming.close();incoming=null}
 $("incomingCall").classList.add("hidden");
}
function toggleMute(){
 if(!localStream)return;
 muted=!muted;
 localStream.getAudioTracks().forEach(t=>t.enabled=!muted);
 $("muteButton").textContent=muted?"🔇":"🎙";
}
function setVolume(value){$("remoteAudio").volume=Number(value)}
function endCall(){
 if(currentCall)currentCall.close();
 cleanupCall();
}
function cleanupCall(){
 if(timer)clearInterval(timer);timer=null;
 if(currentCall){currentCall=null}
 if(localStream){localStream.getTracks().forEach(t=>t.stop());localStream=null}
 $("remoteAudio").srcObject=null;
 $("activeCall").classList.add("hidden");
 $("incomingCall").classList.add("hidden");
 $("callStatus").textContent="Звонок завершён";
 muted=false;$("muteButton").textContent="🎙";
}
function logout(){
 if(poller)clearInterval(poller);
 endCall();if(peer)peer.destroy();
 localStorage.removeItem("mivili_cloud_id");
 localStorage.removeItem("mivili_cloud_name");
 location.reload();
}
function showAdminLogin(){
 $("auth").classList.add("hidden");$("app").classList.add("hidden");
 $("adminLogin").classList.remove("hidden");
}
function hideAdmin(){
 $("adminLogin").classList.add("hidden");$("auth").classList.remove("hidden");
}
function adminAuthenticate(){
 if($("adminPassword").value!==ADMIN_PASSWORD){
  $("adminError").textContent="Неверный пароль";return;
 }
 $("adminLogin").classList.add("hidden");
 $("adminPanel").classList.remove("hidden");
 dbGet("users").then(data=>{usersCache=data||{};renderAdminUsers()})
 .catch(e=>$("adminError").textContent=e.message);
}
function renderAdminUsers(){
 const q=$("adminSearch").value.toLowerCase(),root=$("adminUsers");
 root.innerHTML="";
 Object.values(usersCache).forEach(u=>{
  if(!u||!(`${u.id} ${u.name}`).toLowerCase().includes(q))return;
  const d=document.createElement("div");d.className="user";
  const label=document.createElement("div");
  label.textContent=u.name+" · ID "+u.id;
  const btn=document.createElement("button");
  btn.textContent="Изменить пароль";
  btn.onclick=()=>resetUserPassword(u);
  d.append(label,btn);root.appendChild(d);
 });
}
async function resetUserPassword(user){
 const pass=prompt("Новый пароль для "+user.name+":");
 if(pass===null)return;
 if(pass.length<8)return alert("Пароль должен содержать минимум 8 символов");
 try{
  await dbPut("users/"+encodeURIComponent(user.id),{...user,pass});
  alert("Пароль изменён");
 }catch(e){alert(e.message)}
}
function adminLogout(){
 $("adminPanel").classList.add("hidden");
 $("adminLogin").classList.remove("hidden");
}
(async function restore(){
 const id=localStorage.getItem("mivili_cloud_id");
 if(!id)return;
 try{
  const a=await dbGet("users/"+encodeURIComponent(id));
  if(a){me={id:a.id,name:a.name};openApp()}
 }catch(e){console.error(e)}
})();
</script>
</body>
</html>
