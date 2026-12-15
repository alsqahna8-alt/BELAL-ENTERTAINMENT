index.html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090d1c">
<title>BELAL | عالم الترفيه الذكي</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090d1c;color:#fff;font-family:Arial,sans-serif}
button,input{font:inherit}
button{cursor:pointer;border:0}
header{padding:18px 5%;display:flex;align-items:center;justify-content:space-between;background:#11182b;border-bottom:1px solid #26314c;position:sticky;top:0;z-index:10}
.logo{font-size:26px;font-weight:900;color:#45d9ff}
.logo span{color:#a56bff}
nav{display:flex;gap:8px;flex-wrap:wrap}
nav button,.btn{padding:11px 15px;border-radius:12px;background:#202b45;color:white}
nav button.active,nav button:hover,.primary{background:linear-gradient(120deg,#087df5,#923cff)}
main{max-width:1150px;margin:auto;padding:25px 16px}
.hero{text-align:center;padding:48px 15px 35px;background:radial-gradient(ellipse at top,#243e78,#10172c 65%);border-radius:24px}
.hero h1{font-size:clamp(30px,7vw,55px);margin:0 0 12px}
.hero h1 span{color:#4bdcff}
.hero p{color:#c5cce0;line-height:1.8}
.search{display:flex;max-width:700px;margin:24px auto 0;gap:8px}
.search input,.chat-input input{flex:1;min-width:0;padding:15px;border-radius:12px;border:1px solid #394768;background:#0b1224;color:white;outline:none}
.search button{padding:0 22px;border-radius:12px;background:#1687ff;color:white}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:15px;margin:25px 0}
.card{background:#141e34;border:1px solid #293755;border-radius:18px;padding:20px;min-height:145px}
.card h3{margin:8px 0}
.card p{color:#b9c5dc;line-height:1.6;font-size:14px}
.card button{margin-top:8px}
.section{display:none}
.section.active{display:block}
.section-title{margin:25px 0 15px}
.panel{background:#111a2e;border:1px solid #293755;border-radius:18px;padding:16px;margin:15px 0}
#browserFrame{width:100%;height:60vh;border:0;border-radius:12px;background:white}
.browserbar{display:flex;gap:8px;margin-bottom:12px}
.browserbar input{flex:1;min-width:0;background:#080f20;color:white;border:1px solid #394768;padding:12px;border-radius:10px}
.notice{color:#c6d2e8;font-size:13px;line-height:1.8}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.actions a,.actions button{display:inline-block;text-decoration:none;color:white;background:#263653;padding:11px 14px;border-radius:10px}
.actions .primary{background:linear-gradient(120deg,#087df5,#923cff)}
.chatbox{height:330px;overflow:auto;background:#080f20;border-radius:12px;padding:14px}
.msg{padding:12px;margin:8px 0;border-radius:12px;max-width:90%;line-height:1.6}
.user{background:#174b83;margin-right:auto}
.bot{background:#26314b;margin-left:auto}
.chat-input{display:flex;gap:8px;margin-top:12px}
.chat-input button{background:#1687ff;color:white;border-radius:10px;padding:0 18px}
.game-grid{display:grid;grid-template-columns:repeat(3,85px);gap:8px;justify-content:center;margin:20px}
.cell{height:85px;border-radius:12px;background:#263653;color:#fff;font-size:32px}
footer{text-align:center;padding:28px;color:#aebbd2;border-top:1px solid #293755;margin-top:35px}
footer a{color:#54d9ff}
@media(max-width:600px){
 header{align-items:flex-start;gap:12px;flex-direction:column}
 nav{width:100%}
 nav button{flex:1;font-size:12px;padding:10px 5px}
 .hero{padding:35px 12px}
 .search button{padding:0 14px}
 #browserFrame{height:55vh}
}
</style>
</head>
<body>

<header>
  <div class="logo">BELAL <span>★</span></div>
  <nav>
    <button class="active" onclick="showSection('home',this)">الرئيسية</button>
    <button onclick="showSection('browser',this)">المتصفح</button>
    <button onclick="showSection('ai',this)">الذكاء الاصطناعي</button>
    <button onclick="showSection('games',this)">الألعاب</button>
  </nav>
</header>

<main>
<section id="home" class="section active">
  <div class="hero">
    <h1>أهلاً بك في <span>BELAL</span></h1>
    <p>عالمك الخاص للبحث والترفيه والألعاب والذكاء الاصطناعي</p>
    <div class="search">
      <input id="mainSearch" placeholder="ابحث عن موقع أو فيديو أو أي شيء...">
      <button onclick="searchMain()">بحث</button>
    </div>
  </div>

  <h2 class="section-title">اكتشف BELAL</h2>
  <div class="cards">
    <div class="card">
      <div style="font-size:30px">🌐</div>
      <h3>متصفح الإنترنت</h3>
      <p>اكتب رابط الموقع وافتحه من داخل واجهة BELAL متى سمح الموقع بذلك.</p>
      <button class="btn primary" onclick="showSection('browser')">افتح المتصفح</button>
    </div>
    <div class="card">
      <div style="font-size:30px">▶️</div>
      <h3>يوتيوب</h3>
      <p>ابحث عن الفيديوهات وافتح نتائج يوتيوب.</p>
      <button class="btn primary" onclick="youtubeSearch()">افتح يوتيوب</button>
    </div>
    <div class="card">
      <div style="font-size:30px">🤖</div>
      <h3>المساعد الذكي</h3>
      <p>واجهة محادثة جاهزة للربط بخدمة ذكاء اصطناعي.</p>
      <button class="btn primary" onclick="showSection('ai')">ابدأ المحادثة</button>
    </div>
    <div class="card">
      <div style="font-size:30px">🎮</div>
      <h3>الألعاب</h3>
      <p>استمتع بألعاب بسيطة تعمل بدون إنترنت.</p>
      <button class="btn primary" onclick="showSection('games')">العب الآن</button>
    </div>
    <div class="card">
      <div style="font-size:30px">⚡</div>
      <h3>QUREO SOLVER</h3>
      <p>افتح منصة QUREO SOLVER مباشرة.</p>
      <button class="btn primary" onclick="openQureo()">فتح المنصة</button>
    </div>
    <div class="card">
      <div style="font-size:30px">💬</div>
      <h3>تواصل معنا</h3>
      <p>تواصل عبر واتساب.</p>
      <button class="btn primary" onclick="openWhatsApp()">واتساب</button>
    </div>
  </div>
</section>

<section id="browser" class="section">
  <h2>🌐 متصفح BELAL</h2>
  <div class="panel">
    <div class="browserbar">
      <input id="address" placeholder="اكتب رابط الموقع أو عبارة للبحث">
      <button class="btn primary" onclick="navigate()">اذهب</button>
    </div>
    <div class="actions">
      <button onclick="quickSite('https://www.google.com')">Google</button>
      <button onclick="quickSite('https://www.youtube.com')">YouTube</button>
      <button onclick="quickSite('https://www.wikipedia.org')">Wikipedia</button>
      <button onclick="quickSite('https://qureosolver.net')">QUREO</button>
    </div>
    <p class="notice">بعض المواقع تمنع فتح صفحاتها داخل المتصفحات المضمنة. لو لم تظهر الصفحة، استخدم زر الفتح الخارجي.</p>
    <div class="actions">
      <button class="primary" id="externalLink" onclick="openExternal()">فتح الموقع خارجياً</button>
    </div>
  </div>
  <div class="panel">
    <iframe id="browserFrame" title="متصفح BELAL" src="about:blank"></iframe>
  </div>
</section>

<section id="ai" class="section">
  <h2>🤖 مساعد BELAL الذكي</h2>
  <div class="panel">
    <div class="chatbox" id="chatbox">
      <div class="msg bot">أهلاً بك! أنا واجهة مساعد BELAL. لبدء الإجابة الذكية الحقيقية، يجب ربط خادم آمن بمزود ذكاء اصطناعي.</div>
    </div>
    <div class="chat-input">
      <input id="chatInput" placeholder="اكتب رسالتك هنا..." onkeydown="if(event.key==='Enter')sendChat()">
      <button onclick="sendChat()">إرسال</button>
    </div>
    <p class="notice">المحادثة في هذه النسخة واجهة فقط، وليست متصلة بعد بنموذج ذكاء اصطناعي.</p>
  </div>
</section>

<section id="games" class="section">
  <h2>🎮 ألعاب BELAL</h2>
  <div class="panel" style="text-align:center">
    <h3>لعبة X و O</h3>
    <p>العب مع صديق على نفس الجهاز</p>
    <h3 id="gameStatus">الدور على X</h3>
    <div class="game-grid" id="gameGrid"></div>
    <button class="btn primary" onclick="resetGame()">لعبة جديدة</button>
  </div>
  <div class="panel">
    <h3>🧠 تحدي الذاكرة</h3>
    <p>اضغط على البطاقات وابحث عن الأزواج المتشابهة.</p>
    <div id="memoryGrid" class="cards"></div>
    <button class="btn primary" onclick="startMemory()">إعادة اللعبة</button>
  </div>
</section>
</main>

<footer>
  <div class="logo">BELAL ★</div>
  <p>كل عالم الترفيه في مكان واحد</p>
  <p><a href="https://qureosolver.net" target="_blank" rel="noopener">QUREO SOLVER</a></p>
  <p>© BELAL - جميع الحقوق محفوظة</p>
</footer>

<script>
function showSection(id,btn){
  document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
  if(btn)btn.classList.add('active');
  window.scrollTo({top:0,behavior:'smooth'});
}
function searchMain(){
  const q=document.getElementById('mainSearch').value.trim();
  if(!q)return;
  if(/youtube|يوتيوب|فيديو/i.test(q)){
    window.open('https://www.youtube.com/results?search_query='+encodeURIComponent(q),'_blank');
  }else{
    document.getElementById('address').value=q;
    showSection('browser');
    navigate();
  }
}
document.getElementById('mainSearch').addEventListener('keydown',e=>{
  if(e.key==='Enter')searchMain();
});
function normalizeUrl(value){
  value=value.trim();
  if(!value)return '';
  if(!/^https?:\/\//i.test(value)){
    if(value.includes('.')&&!value.includes(' '))value='https://'+value;
    else value='https://duckduckgo.com/?q='+encodeURIComponent(value);
  }
  try{
    const u=new URL(value);
    if(!['http:','https:'].includes(u.protocol))return '';
    return u.href;
  }catch(e){return ''}
}
let currentUrl='';
function navigate(){
  const value=document.getElementById('address').value;
  const url=normalizeUrl(value);
  if(!url){alert('اكتب رابطاً صحيحاً أو عبارة للبحث');return}
  currentUrl=url;
  document.getElementById('browserFrame').src=url;
}
function quickSite(url){
  document.getElementById('address').value=url;
  navigate();
}
function openExternal(){
  if(currentUrl)window.open(currentUrl,'_blank','noopener');
}
function youtubeSearch(){
  const q=prompt('اكتب اسم الفيديو الذي تبحث عنه:');
  if(q)window.open('https://www.youtube.com/results?search_query='+encodeURIComponent(q),'_blank','noopener');
}
function openQureo(){
  window.open('https://qureosolver.net','_blank','noopener');
}
function openWhatsApp(){
  window.open('https://wa.me/201039479192','_blank','noopener');
}
function sendChat(){
  const input=document.getElementById('chatInput');
  const value=input.value.trim();
  if(!value)return;
  const box=document.getElementById('chatbox');
  const user=document.createElement('div');
  user.className='msg user';
  user.textContent=value;
  box.appendChild(user);
  const bot=document.createElement('div');
  bot.className='msg bot';
  bot.textContent='المساعد الذكي لم يتم ربطه بالخادم بعد. عند إضافة خدمة الذكاء الاصطناعي سيتمكن من الرد على رسالتك.';
  box.appendChild(bot);
  input.value='';
  box.scrollTop=box.scrollHeight;
}
let board=Array(9).fill('');
let turn='X';
let finished=false;
function drawGame(){
  const grid=document.getElementById('gameGrid');
  grid.innerHTML='';
  board.forEach((v,i)=>{
    const b=document.createElement('button');
    b.className='cell';
    b.textContent=v;
    b.onclick=()=>play(i);
    grid.appendChild(b);
  });
}
function play(i){
  if(board[i]||finished)return;
  board[i]=turn;
  const wins=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
  const win=wins.some(line=>line.every(n=>board[n]===turn));
  if(win){
    document.getElementById('gameStatus').textContent='الفائز هو '+turn+' 🎉';
    finished=true;
  }else if(board.every(Boolean)){
    document.getElementById('gameStatus').textContent='تعادل!';
    finished=true;
  }else{
    turn=turn==='X'?'O':'X';
    document.getElementById('gameStatus').textContent='الدور على '+turn;
  }
  drawGame();
}
function resetGame(){
  board=Array(9).fill('');
  turn='X';finished=false;
  document.getElementById('gameStatus').textContent='الدور على X';
  drawGame();
}
drawGame();

let memoryValues=[],first=null,lock=false,matches=0;
function startMemory(){
  const icons=['🍎','🚀','🐱','⚽','🌟','🎧'];
  memoryValues=[...icons,...icons].sort(()=>Math.random()-.5);
  first=null;lock=false;matches=0;
  const grid=document.getElementById('memoryGrid');
  grid.innerHTML='';
  memoryValues.forEach((v,i)=>{
    const b=document.createElement('button');
    b.className='cell';
    b.style.width='100%';
    b.style.height='75px';
    b.textContent='❔';
    b.dataset.value=v;
    b.onclick=()=>{
      if(lock||b.textContent!=='❔')return;
      b.textContent=v;
      if(!first){first=b;return}
      if(first===b)return;
      if(first.dataset.value===b.dataset.value){
        matches++;first=null;
        if(matches===6)setTimeout(()=>alert('مبروك! فزت 🎉'),200);
      }else{
        lock=true;
        const previous=first;
        first=null;
        setTimeout(()=>{
          previous.textContent='❔';
          b.textContent='❔';
          lock=false;
        },750);
      }
    };
    grid.appendChild(b);
  });
}
startMemory();
</script>
</body>
</html>
