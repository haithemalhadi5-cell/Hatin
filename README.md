<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>AlAhli Services</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;800&display=swap" rel="stylesheet">

<style>
:root{
--bg:#020617;
--card:#020617;
--text:#e5e7eb;
--main:#2563eb;
--red:#dc2626;
}
.light{
--bg:#f1f5f9;
--card:#ffffff;
--text:#020617;
}
*{box-sizing:border-box}
body{
margin:0;
font-family:'Cairo';
background:linear-gradient(135deg,#020617,#0f172a);
color:var(--text);
min-height:100vh;
}
.card{
max-width:920px;
margin:16px auto;
background:rgba(2,6,23,.97);
padding:22px;
border-radius:28px;
box-shadow:0 25px 60px rgba(0,0,0,.6);
animation:fade .5s;
}
@keyframes fade{from{opacity:0;transform:translateY(30px)}to{opacity:1}}
button,input{
width:100%;
padding:13px;
border:none;
border-radius:16px;
font-family:'Cairo';
margin:6px 0;
font-size:15px;
}
button{
background:linear-gradient(135deg,#2563eb,#7c3aed);
color:#fff;
font-weight:800;
transition:.3s;
cursor:pointer;
}
button:hover{transform:scale(1.05)}
.hidden{display:none}
.top{
display:flex;
justify-content:space-between;
align-items:center;
gap:10px;
}
.grid{
display:grid;
grid-template-columns:repeat(auto-fill,minmax(140px,1fr));
gap:16px;
margin-top:14px;
}
.cardBox{
background:linear-gradient(135deg,#1e293b,#020617);
border-radius:24px;
padding:18px;
text-align:center;
transition:.35s;
box-shadow:0 15px 35px rgba(0,0,0,.45);
cursor:pointer;
}
.cardBox:hover{transform:translateY(-8px) scale(1.05)}
.cardBox img{
width:55px;
margin-bottom:10px;
}
.cardBox p{
margin:0;
font-weight:800;
}
.row{
display:flex;
justify-content:space-between;
align-items:center;
gap:10px;
margin:10px 0;
}
.serviceList{margin-top:10px}
.red{background:var(--red)!important}
.hero{
border-radius:20px;
overflow:hidden;
margin:10px 0;
}
.hero img{
width:100%;
display:block;
}
hr{border:.5px solid #334155}
</style>
</head>

<body>

<!-- تسجيل -->
<div class="card" id="login">
<h2>✨ AlAhli Services</h2>
<p style="opacity:.8;margin-top:-10px">
هنا تلقى جميع الأشياء ✨<br>
رشق • اشتراكات • شحن • خدمات رقمية
</p>

<input id="username" placeholder="اسم المستخدم (اختياري)">
<button onclick="register()">تسجيل جديد</button>

<hr>

<input id="codeInput" placeholder="رمز المستخدم">
<button onclick="loginUser()">دخول</button>

<hr>

<input id="adminCode" placeholder="رمز المشرف">
<button onclick="adminLogin()">لوحة المشرف</button>
</div>

<!-- التطبيق -->
<div class="card hidden" id="app">
<div class="top">
<b>💰 الرصيد: <span id="balance">0</span> د.ل</b>
<button onclick="openPage('settings')">⚙️</button>
</div>

<div class="hero">
<img src="https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e">
</div>

<div class="grid">
<div class="cardBox" onclick="openPage('services')">
<img src="https://cdn-icons-png.flaticon.com/512/1077/1077035.png">
<p>الخدمات</p>
</div>
<div class="cardBox" onclick="openPage('orders')">
<img src="https://cdn-icons-png.flaticon.com/512/3500/3500833.png">
<p>طلباتي</p>
</div>
<div class="cardBox" onclick="openPage('charge')">
<img src="https://cdn-icons-png.flaticon.com/512/3135/3135706.png">
<p>شحن الرصيد</p>
</div>
</div>
</div>

<!-- المنصات -->
<div class="card hidden" id="services">
<h3>المنصات</h3>
<div class="grid">
<div class="cardBox" onclick="openPage('ig')"><img src="https://cdn-icons-png.flaticon.com/512/174/174855.png"><p>Instagram</p></div>
<div class="cardBox" onclick="openPage('tt')"><img src="https://cdn-icons-png.flaticon.com/512/3046/3046122.png"><p>TikTok</p></div>
<div class="cardBox" onclick="openPage('yt')"><img src="https://cdn-icons-png.flaticon.com/512/1384/1384060.png"><p>YouTube</p></div>
<div class="cardBox" onclick="openPage('fb')"><img src="https://cdn-icons-png.flaticon.com/512/733/733547.png"><p>Facebook</p></div>
<div class="cardBox" onclick="openPage('x')"><img src="https://cdn-icons-png.flaticon.com/512/5968/5968830.png"><p>X (Twitter)</p></div>
<div class="cardBox" onclick="openPage('tg')"><img src="https://cdn-icons-png.flaticon.com/512/2111/2111646.png"><p>Telegram</p></div>
<div class="cardBox" onclick="openPage('subs')"><img src="https://cdn-icons-png.flaticon.com/512/1027/1027128.png"><p>الاشتراكات</p></div>
</div>
<button onclick="back()">⬅️ رجوع</button>
</div>

<!-- صفحات -->
<div class="card hidden" id="ig"></div>
<div class="card hidden" id="tt"></div>
<div class="card hidden" id="yt"></div>
<div class="card hidden" id="fb"></div>
<div class="card hidden" id="x"></div>
<div class="card hidden" id="tg"></div>
<div class="card hidden" id="subs"></div>

<!-- الطلب -->
<div class="card hidden" id="orderBox">
<h3 id="orderTitle"></h3>
<input type="number" id="orderQty" placeholder="الكمية">
<p>💵 السعر: <b><span id="orderPrice">0</span> د.ل</b></p>
<button onclick="confirmOrder()">تأكيد الطلب</button>
<button onclick="back()">إلغاء</button>
</div>

<!-- الطلبات -->
<div class="card hidden" id="orders">
<h3>📦 طلباتي</h3>
<div id="ordersList"></div>
<button onclick="back()">رجوع</button>
</div>

<!-- الشحن -->
<div class="card hidden" id="charge">
<p>📱 مدار: <b>0910767383</b></p>
<p>📱 ليبيانا: <b>0926609941</b></p>
<button onclick="back()">رجوع</button>
</div>

<!-- الإعدادات -->
<div class="card hidden" id="settings">
<button onclick="toggleTheme()">🌗 تغيير الوضع</button>
<button class="red" onclick="logout()">🚪 تسجيل خروج</button>
<button onclick="back()">رجوع</button>
</div>

<!-- لوحة المشرف -->
<div class="card hidden" id="admin">
<h3>لوحة المشرف</h3>
<input id="userKey" placeholder="رمز المستخدم">
<input id="amount" placeholder="قيمة الشحن">
<button onclick="addBalance()">إضافة رصيد</button>
<hr>
<h4>📥 الطلبات الواردة</h4>
<div id="adminOrders"></div>
<button class="red" onclick="logout()">خروج</button>
</div>

<script>
/* ===== أسعار زيكو الأساسية ===== */
const BASE_PRICES={
"IG متابعين عرب":13,"IG متابعين أجانب":10,"IG لايكات":8,"IG تعليقات":16,"IG مشاركات":6,"IG حفظ":5,"IG مشاهدات":4,
"TT متابعين":12,"TT لايكات":7,"TT تعليقات":14,"TT مشاركات":5,"TT مشاهدات":3,
"YT مشتركين":18,"YT لايكات":10,"YT تعليقات":22,"YT مشاهدات":5,
"FB متابعين":8,"FB لايكات":4,"FB تعليقات":12,"FB مشاركات":6,
"X لايكات":2,"X متابعين":6,"X ريتويت":5,
"TG متابعين":6,"TG مشاهدات":3,"TG تفاعلات":8
};

/* ===== الاشتراكات (ثابتة) ===== */
const FIXED_PRICES={
"شاهد VIP شهر":39,
"iTunes أمريكي 2$":30,
"iTunes أمريكي 10$":130,
"Snapchat Plus 3 شهور":65,
"Snapchat Plus 6 شهور":140,
"Snapchat Plus 12 شهر":205
};

/* ===== الزيادة ===== */
const MARKUP={cheap:2,medium:5,high:15};
function getMarkup(s){
if(s.includes("مشاهدات")||s.includes("لايكات"))return MARKUP.cheap;
if(s.includes("مشاركات")||s.includes("ريتويت"))return MARKUP.medium;
return MARKUP.high;
}

/* ===== منطق التطبيق ===== */
let currentUser="",pricePer1000=0;

if(!localStorage.getItem("ALL_ORDERS")){
localStorage.setItem("ALL_ORDERS",JSON.stringify([]));
}
if(localStorage.getItem("user")){
currentUser=localStorage.getItem("user");
showApp();
}

function register(){
currentUser="U"+Math.floor(100000+Math.random()*900000);
localStorage.setItem(currentUser,JSON.stringify({balance:0,orders:[]}));
localStorage.setItem("user",currentUser);
alert("رمزك احفظه: "+currentUser);
showApp();
}
function loginUser(){
currentUser=codeInput.value;
if(localStorage.getItem(currentUser)){
localStorage.setItem("user",currentUser);
showApp();
}else alert("رمز غير صحيح");
}
function adminLogin(){
if(adminCode.value==="5599"){
login.classList.add("hidden");
admin.classList.remove("hidden");
loadAdminOrders();
}
}
function showApp(){
login.classList.add("hidden");
openPage("app");
loadUser();
renderServices();
}
function loadUser(){
let d=JSON.parse(localStorage.getItem(currentUser));
balance.innerText=d.balance;
ordersList.innerHTML="";
d.orders.forEach(o=>{
let div=document.createElement("div");
div.className="cardBox";
div.innerText=o;
ordersList.appendChild(div);
});
}

function serviceHTML(title,arr){
let h=`<h3>${title}</h3>
<input placeholder="🔍 ابحث عن خدمة" oninput="filterServices(this)">
<div class="serviceList">`;
arr.forEach(s=>{
h+=`<div class="row serviceItem">
<span>${s}</span>
<button onclick="openOrder('${s}')">طلب</button>
</div>`;
});
h+=`</div><button onclick="back()">رجوع</button>`;
return h;
}

function renderServices(){
ig.innerHTML=serviceHTML("Instagram",["IG متابعين عرب","IG متابعين أجانب","IG لايكات","IG تعليقات","IG مشاركات","IG حفظ","IG مشاهدات"]);
tt.innerHTML=serviceHTML("TikTok",["TT متابعين","TT لايكات","TT تعليقات","TT مشاركات","TT مشاهدات"]);
yt.innerHTML=serviceHTML("YouTube",["YT مشتركين","YT لايكات","YT تعليقات","YT مشاهدات"]);
fb.innerHTML=serviceHTML("Facebook",["FB متابعين","FB لايكات","FB تعليقات","FB مشاركات"]);
x.innerHTML=serviceHTML("X",["X لايكات","X متابعين","X ريتويت"]);
tg.innerHTML=serviceHTML("Telegram",["TG متابعين","TG مشاهدات","TG تفاعلات"]);
subs.innerHTML=serviceHTML("الاشتراكات",Object.keys(FIXED_PRICES));
}

function openOrder(name){
if(FIXED_PRICES[name]){
pricePer1000=FIXED_PRICES[name];
}else{
pricePer1000=BASE_PRICES[name]+getMarkup(name);
}
orderQty.value="";
orderPrice.innerText="0";
orderTitle.innerText=name;
openPage("orderBox");
}

orderQty.oninput=()=>{
let q=Number(orderQty.value)||1;
orderPrice.innerText=((q/1000)*pricePer1000).toFixed(2);
};

function confirmOrder(){
let q=Number(orderQty.value)||1;
let total=(q/1000)*pricePer1000;
let d=JSON.parse(localStorage.getItem(currentUser));
if(d.balance<total)return alert("الرصيد غير كافي");
d.balance-=total;
d.orders.push(`${orderTitle.innerText} | ${total.toFixed(2)} د.ل`);
localStorage.setItem(currentUser,JSON.stringify(d));

let all=JSON.parse(localStorage.getItem("ALL_ORDERS"));
all.push({user:currentUser,service:orderTitle.innerText,qty:q,price:total});
localStorage.setItem("ALL_ORDERS",JSON.stringify(all));

loadUser(); alert("✅ تم إرسال الطلب"); back();
}

function loadAdminOrders(){
adminOrders.innerHTML="";
JSON.parse(localStorage.getItem("ALL_ORDERS")).reverse().forEach(o=>{
let d=document.createElement("div");
d.className="cardBox";
d.innerHTML=`${o.service}<br>👤 ${o.user}<br>💰 ${o.price} د.ل`;
adminOrders.appendChild(d);
});
}
function addBalance(){
let d=JSON.parse(localStorage.getItem(userKey.value));
d.balance+=Number(amount.value);
localStorage.setItem(userKey.value,JSON.stringify(d));
alert("تم الشحن");
}
function filterServices(i){
let v=i.value.toLowerCase();
i.parentElement.querySelectorAll(".serviceItem").forEach(e=>{
e.style.display=e.innerText.toLowerCase().includes(v)?"flex":"none";
});
}
function openPage(id){
document.querySelectorAll(".card").forEach(e=>e.classList.add("hidden"));
document.getElementById(id).classList.remove("hidden");
}
function back(){openPage("app")}
function toggleTheme(){document.body.classList.toggle("light")}
function logout(){localStorage.clear();location.reload()}
</script>

</body>
</html>
