<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Sparkle Car &amp; Carpet Wash</title>
<meta name="claude:search" content="Booking page for a car and carpet wash. Visitors pick a service, see the price in Kenya shillings, choose a time and send the booking on WhatsApp. Blue and yellow single-page design.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,600;12..96,800&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef6f8;--card:#fff;--ink:#08303f;--soft:#4a6873;--water:#0b6e8a;--sun:#ffd23f;--line:#b9d3da;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#061f29;--card:#0d2f3d;--ink:#e8f6f9;--soft:#9fc0ca;--water:#0b6e8a;--line:#285160;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#061f29;--card:#0d2f3d;--ink:#e8f6f9;--soft:#9fc0ca;--line:#285160;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Bricolage Grotesque",system-ui,sans-serif}
header{background:var(--water);color:#fff;padding:40px 20px 56px;border-radius:0 0 50% 50%/0 0 32px 32px}
header div,main{max-width:640px;margin:auto}
h1{font-size:clamp(2.2rem,9vw,3.6rem);line-height:1;margin:0 0 12px;font-weight:800}
header p{margin:0}
main{padding:24px 16px 48px}
h2{margin:28px 0 10px;font-size:1.35rem}
table{width:100%;border-collapse:collapse}
td{padding:10px 0;border-bottom:1px solid var(--line)}
td+td{text-align:right;font-weight:800;white-space:nowrap}
form,#done{background:var(--card);border-radius:16px;padding:20px}
label{display:block;margin-bottom:14px;font-weight:600}
input,select{width:100%;margin-top:4px;padding:12px;font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:8px}
#price{font-size:1.3rem;font-weight:800;margin:4px 0 14px}
button,.btn{display:block;width:100%;padding:14px;border:0;border-radius:40px;background:var(--sun);color:#08303f;font:800 1.05rem "Bricolage Grotesque",system-ui,sans-serif;text-align:center;text-decoration:none;cursor:pointer}
:focus-visible{outline:3px solid var(--water);outline-offset:2px}
#err{color:#d33;font-weight:600}
[hidden]{display:none!important}
#msg{white-space:pre-wrap;user-select:all;color:var(--soft)}
footer{margin-top:28px;color:var(--soft);text-align:center}
</style>
</head>
<body>
<header><div>
<h1>Sparkle Car &amp; Carpet Wash</h1>
<p>Book your wash online. Open 6 am to 9 pm.</p>
</div></header>
<main>
<h2>Prices</h2>
<table>
<tr><td>Ordinary car wash</td><td>KSh 350</td></tr>
<tr><td>Car wash with vacuum</td><td>KSh 550</td></tr>
<tr><td>Carpet over 20 kg</td><td>KSh 1,200</td></tr>
<tr><td>Carpet 20 kg and below</td><td>Quoted on weighing</td></tr>
</table>

<h2>Book a service</h2>
<form id="f">
<label>Service
<select id="service">
<option value="Ordinary car wash">Ordinary car wash</option>
<option value="Car wash with vacuum">Car wash with vacuum</option>
<option value="Carpet wash">Carpet wash</option>
</select></label>
<label id="kgBox" hidden>Carpet weight in kg (an estimate is fine)
<input id="kg" type="number" min="1" step="0.5" inputmode="decimal"></label>
<div id="price" aria-live="polite"></div>
<label>Your name<input id="name" required autocomplete="name"></label>
<label>Phone number<input id="phone" type="tel" required pattern="(\+254|0)[17][0-9]{8}" placeholder="07XXXXXXXX" autocomplete="tel"></label>
<label>Date<input id="date" type="date" required></label>
<label>Time (6 am to 9 pm)<input id="time" type="time" min="06:00" max="21:00" required></label>
<p id="err" role="alert"></p>
<button>Book now</button>
</form>

<section id="done" hidden tabindex="-1">
<h2 style="margin-top:0">One more step</h2>
<p>Your booking is not sent yet. Tap the button, then press send in WhatsApp. We will reply to confirm your slot.</p>
<a class="btn" id="wa" target="_blank" rel="noopener">Send booking on WhatsApp</a>
<p>If WhatsApp does not open, send this message to 0707 591 833:</p>
<p id="msg"></p>
<button type="button" id="again">Change or book again</button>
</section>
<footer>Call or WhatsApp 0707 591 833</footer>
</main>
<script>
const $=id=>document.getElementById(id);
const BUSINESS='254707591833';
const now=()=>new Date(new Date().toLocaleString('en-US',{timeZone:'Africa/Nairobi'}));
const pad=n=>String(n).padStart(2,'0');
const today=()=>{const d=now();return d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate())};
$('date').min=$('date').value=today();
function price(){
  const s=$('service').value,carpet=s==='Carpet wash';
  $('kgBox').hidden=!carpet;$('kg').required=carpet;$('kg').disabled=!carpet;
  let p;
  if(!carpet)p=s==='Ordinary car wash'?'KSh 350':'KSh 550';
  else if(!$('kg').value)p='enter the weight';
  else p=Number($('kg').value)>20?'KSh 1,200':'quoted on weighing';
  $('price').textContent='Price: '+p;
  return p;
}
$('service').onchange=$('kg').oninput=price;
price();
$('f').onsubmit=e=>{
  e.preventDefault();
  const d=now(),t=$('time').value;
  if($('date').value===today()&&t<pad(d.getHours())+':'+pad(d.getMinutes())){
    $('err').textContent='That time has passed. Choose a later time or another date.';return;
  }
  $('err').textContent='';
  const s=$('service').value;
  const text=`Hello, I would like to book.
Name: ${$('name').value}
Phone: ${$('phone').value}
Service: ${s}${s==='Carpet wash'?' ('+$('kg').value+' kg)':''}
Price: ${price()}
When: ${$('date').value} at ${t}`;
  $('msg').textContent=text;
  $('wa').href='https://wa.me/'+BUSINESS+'?text='+encodeURIComponent(text);
  $('f').hidden=true;$('done').hidden=false;$('done').focus();
};
$('again').onclick=()=>{$('done').hidden=true;$('f').hidden=false};
</script>
</body>
</html>
