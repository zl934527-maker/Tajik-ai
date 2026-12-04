from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="tg">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TAJIK AI — Сохтани видео</title>
<style>
:root{--bg:#08111f;--panel:#111e31;--line:#263852;--text:#f4f7fb;--muted:#a9b7ca;--accent:#7c5cff;--accent2:#18c6a3}
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:radial-gradient(circle at top right,#20204b 0,#08111f 48%);color:var(--text);min-height:100vh}
.wrap{max-width:900px;margin:auto;padding:28px 18px 50px}
header{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:52px}
.logo{font-weight:900;font-size:23px;letter-spacing:1px}.logo span{color:#9d8aff}
.badge{font-size:13px;color:#c7d2e3;border:1px solid var(--line);padding:8px 12px;border-radius:30px}
.hero{text-align:center;margin-bottom:30px}
h1{font-size:clamp(32px,6vw,52px);margin:0 0 12px}
.hero p{color:var(--muted);font-size:17px;line-height:1.6;margin:0 auto;max-width:620px}
.card{background:rgba(17,30,49,.94);border:1px solid var(--line);border-radius:22px;padding:24px;box-shadow:0 20px 60px #0005}
label{display:block;font-weight:700;margin:0 0 10px}
textarea,select{width:100%;background:#0a1525;border:1px solid #30435f;border-radius:13px;color:var(--text);padding:14px;font:inherit;outline:none}
textarea{min-height:145px;resize:vertical;line-height:1.5}
textarea:focus,select:focus{border-color:var(--accent)}
.row{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-top:20px}
.pricebox{background:#0a1525;border:1px solid #30435f;border-radius:13px;padding:14px}
.price{font-size:24px;font-weight:800;color:var(--accent2);margin-top:5px}
small,.hint{color:var(--muted);line-height:1.5}
button{width:100%;margin-top:22px;border:0;border-radius:14px;padding:16px;background:linear-gradient(90deg,var(--accent),#a14dff);color:white;font-size:17px;font-weight:800;cursor:pointer}
button:hover{filter:brightness(1.1)}
.notice{margin-top:18px;background:#18283c;border-left:4px solid #f0b84b;padding:13px 15px;border-radius:8px;color:#d8e1ed;font-size:13px;line-height:1.55}
footer{text-align:center;color:var(--muted);font-size:13px;margin-top:25px}
@media(max-width:600px){header{margin-bottom:38px}.row{grid-template-columns:1fr}.card{padding:18px}}
</style>
</head>
<body>
<div class="wrap">
<header><div class="logo">TAJIK <span>AI</span></div><div class="badge">Видео аз рӯйи матн</div></header>
<section class="hero">
<h1>Ғояатро ба видео табдил деҳ</h1>
<p>Матн навис, давомнокиро интихоб кун ва барои сохтани видеои сунъӣ омода шав.</p>
</section>
<main class="card">
<label for="prompt">Матни видео (промт)</label>
<textarea id="prompt" placeholder="Масалан: Шере бо бачааш бо забони тоҷикӣ суҳбат мекунад..."></textarea>
<div class="row">
<div>
<label for="duration">Давомнокии видео</label>
<select id="duration">
<option value="15">15 сония</option>
<option value="30">30 сония</option>
<option value="60">1 дақиқа</option>
<option value="120">2 дақиқа</option>
<option value="300">5 дақиқа</option>
<option value="600">10 дақиқа</option>
</select>
</div>
<div>
<label>Нархи тахминӣ</label>
<div class="pricebox"><div class="price" id="price">0,50 сомонӣ</div><small>Ҳисоб: 0,50 сомонӣ барои ҳар 15 сония</small></div>
</div>
</div>
<button id="generate">СОХТАНИ ВИДЕО</button>
<div class="notice" id="message">Ин ҳоло намунаи намоишии сайт аст. Барои воқеан сохтани видео, пайваст кардани хизматрасонии AI ва сервер лозим мешавад. Пардохт ҳоло фаъол нест.</div>
</main>
<footer>© TAJIK AI — Лоиҳаи намунавӣ</footer>
</div>
<script>
const duration=document.getElementById('duration');
const price=document.getElementById('price');
const promptBox=document.getElementById('prompt');
const message=document.getElementById('message');
function updatePrice(){
  const seconds=Number(duration.value);
  const amount=seconds/15*0.5;
  price.textContent=amount.toLocaleString('tg-TJ',{minimumFractionDigits:2,maximumFractionDigits:2})+' сомонӣ';
}
duration.addEventListener('change',updatePrice);
document.getElementById('generate').addEventListener('click',()=>{
  if(!promptBox.value.trim()){
    message.textContent='Лутфан аввал матни видеоро навис.';
    promptBox.focus(); return;
  }
  message.textContent='Матни ту қабул шуд. Барои тавлиди воқеии видео ҳоло бояд муҳаррики AI ба сайт пайваст карда шавад. Ин тугма дар версияи намунавӣ видео намесозад ва пул намегирад.';
});
updatePrice();
</script>
</body>
</html>'''
path = Path("/mnt/data/tajik_ai_site.html")
path.write_text(html, encoding="utf-8")
print(f"Сайти намунавӣ сохта шуд: {path}")
