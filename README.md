<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#090b14">
<title>HansStore — Top Up Game</title>
<meta name="description" content="HansStore — layanan pemesanan top up game melalui WhatsApp.">
<style>
:root{--bg:#090b14;--panel:#111626;--panel2:#171e31;--line:#26314b;--text:#f4f7ff;--muted:#9ba8c2;--blue:#6d8cff;--cyan:#51d5e8;--purple:#a879ff;--green:#31d69a}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(circle at 80% -10%,#27346b 0,transparent 32%),radial-gradient(circle at 0 30%,#1b1745 0,transparent 28%),var(--bg);color:var(--text);font:15px/1.55 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
a{color:inherit;text-decoration:none}.wrap{width:min(1100px,92%);margin:auto}
header{position:sticky;top:0;z-index:10;background:#090b14df;backdrop-filter:blur(14px);border-bottom:1px solid #ffffff12}
.nav{height:72px;display:flex;align-items:center;justify-content:space-between;gap:18px}.brand{display:flex;align-items:center;gap:11px;font-weight:850;font-size:20px;letter-spacing:.2px}.logo{width:39px;height:39px;border-radius:13px;background:linear-gradient(135deg,var(--blue),var(--purple));display:grid;place-items:center;box-shadow:0 8px 28px #6d8cff55}.logo svg{width:23px}.navlinks{display:flex;gap:22px;color:var(--muted);font-size:14px}.navlinks a:hover{color:white}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;border:0;border-radius:12px;padding:12px 17px;background:linear-gradient(120deg,#627fff,#9868f4);color:white;font-weight:750;cursor:pointer;box-shadow:0 9px 25px #627fff35}.btn:hover{filter:brightness(1.1);transform:translateY(-1px)}.btn.secondary{background:#202941;border:1px solid var(--line);box-shadow:none}
.hero{padding:72px 0 48px;display:grid;grid-template-columns:1.1fr .9fr;gap:42px;align-items:center}.eyebrow{display:inline-flex;align-items:center;gap:8px;color:#b9c8ff;background:#192344;border:1px solid #334578;border-radius:99px;padding:7px 12px;font-size:12px;font-weight:700}.dot{width:7px;height:7px;border-radius:50%;background:var(--green);box-shadow:0 0 12px var(--green)}h1{font-size:clamp(40px,6vw,65px);line-height:1.05;letter-spacing:-2.5px;margin:19px 0}.gradient{background:linear-gradient(100deg,#fff,#aabaff 48%,#c39bff);-webkit-background-clip:text;background-clip:text;color:transparent}.hero p{max-width:520px;color:var(--muted);font-size:17px}.hero-actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:25px}.visual{position:relative;min-height:330px;border:1px solid #344064;border-radius:27px;background:linear-gradient(145deg,#202a4a,#111629 60%,#241b49);overflow:hidden;display:grid;place-items:center;box-shadow:0 25px 80px #0008}.orb{position:absolute;width:230px;height:230px;border-radius:50%;background:linear-gradient(135deg,#597dff,#b46bff);filter:blur(2px);opacity:.75;box-shadow:0 0 100px #826dff88}.controller{position:relative;width:230px;filter:drop-shadow(0 22px 24px #0008)}.visual-label{position:absolute;bottom:22px;left:24px;color:#d9e0ff;font-weight:800;letter-spacing:2px;font-size:12px}
section{padding:38px 0}.section-head{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:20px}.section-head h2{font-size:27px;margin:0;letter-spacing:-.6px}.section-head p{margin:5px 0 0;color:var(--muted)}.games{display:grid;grid-template-columns:repeat(5,1fr);gap:14px}.game{background:linear-gradient(160deg,#171f34,#101522);border:1px solid var(--line);border-radius:18px;padding:17px;transition:.2s;min-width:0}.game:hover{transform:translateY(-4px);border-color:#647dca}.game-icon{height:112px;border-radius:13px;display:grid;place-items:center;margin-bottom:13px;overflow:hidden}.game-icon svg{width:66px;height:66px}.game h3{font-size:15px;margin:0 0 4px}.game small{color:var(--muted)}.tag{display:inline-block;margin-top:11px;font-size:11px;color:#c6d2ff;background:#202b4b;padding:5px 8px;border-radius:7px}
.order-layout{display:grid;grid-template-columns:1fr .8fr;gap:18px}.box{background:linear-gradient(160deg,#151d30,#101522);border:1px solid var(--line);border-radius:20px;padding:22px}.box h3{margin:0 0 16px;font-size:19px}label{display:block;color:#c5cee2;font-size:13px;font-weight:650;margin:13px 0 7px}input,select,textarea{width:100%;padding:13px 14px;border-radius:11px;border:1px solid #303c59;background:#0b1020;color:white;font:inherit;outline:none}input:focus,select:focus{border-color:#8297ff;box-shadow:0 0 0 3px #8297ff22}.hint{font-size:12px;color:var(--muted);margin-top:7px}.full{width:100%;margin-top:18px}.steps{display:grid;gap:16px}.step{display:flex;gap:13px}.num{flex:0 0 34px;height:34px;border-radius:11px;background:#222e51;color:#bfcaff;display:grid;place-items:center;font-weight:800}.step strong{display:block;margin-bottom:3px}.step span{font-size:13px;color:var(--muted)}
.notice{margin-top:18px;border:1px solid #5b4b2d;background:#2a2115;color:#f1d7a5;border-radius:13px;padding:13px;font-size:12px}
footer{margin-top:45px;border-top:1px solid var(--line);padding:26px 0 38px;color:var(--muted);font-size:13px}.foot{display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}
@media(max-width:850px){.games{grid-template-columns:repeat(3,1fr)}.hero{grid-template-columns:1fr;padding-top:48px}.visual{min-height:260px}.order-layout{grid-template-columns:1fr}}
@media(max-width:560px){.nav{height:64px}.navlinks{display:none}.nav>.btn{padding:10px 12px;font-size:12px}.games{grid-template-columns:repeat(2,1fr);gap:10px}.game{padding:12px}.game-icon{height:90px}.hero{gap:25px}.hero p{font-size:15px}.section-head{display:block}.box{padding:17px}}
</style>
</head>
<body>
<header><div class="wrap nav">
 <a class="brand" href="#"><span class="logo"><svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2"><path d="M6 10h12a4 4 0 0 1 3.8 5.2l-.7 2.2a2 2 0 0 1-3.2 1l-2.2-1.7H10l-2.2 1.7a2 2 0 0 1-3.2-1l-.7-2.2A4 4 0 0 1 7.7 10Z"/><path d="M8 13v4m-2-2h4M16 14h.01M18 16h.01"/></svg></span>HansStore</a>
 <nav class="navlinks"><a href="#game">Game</a><a href="#pesan">Cara pesan</a></nav>
 <a class="btn" href="#pesan">Pesan sekarang</a>
</div></header>
<main>
<div class="wrap hero">
 <div><span class="eyebrow"><i class="dot"></i> TOKO TOP UP GAME</span><h1>Main lebih seru,<br><span class="gradient">top up di HansStore.</span></h1><p>Pilih game favoritmu, isi data akun dengan benar, lalu kirim pesanan langsung melalui WhatsApp.</p><div class="hero-actions"><a class="btn" href="#pesan">Mulai pesan ↗</a><a class="btn secondary" href="#game">Lihat katalog</a></div></div>
 <div class="visual"><div class="orb"></div><svg class="controller" viewBox="0 0 240 160" fill="none"><path d="M55 42C35 42 25 57 18 87l-8 34c-4 17 14 28 27 17l34-28h98l34 28c13 11 31 0 27-17l-8-34c-7-30-17-45-37-45H55Z" fill="#E9EDFF"/><path d="M68 68v34M51 85h34" stroke="#29365E" stroke-width="9" stroke-linecap="round"/><circle cx="169" cy="77" r="8" fill="#6F82FF"/><circle cx="190" cy="96" r="8" fill="#A879FF"/><path d="M103 69h34" stroke="#B9C5F7" stroke-width="5" stroke-linecap="round"/></svg><div class="visual-label">PLAY • TOP UP • REPEAT</div></div>
</div>
<section id="game"><div class="wrap"><div class="section-head"><div><h2>Pilih game favorit</h2><p>Katalog layanan HansStore</p></div></div><div class="games">
 <article class="game"><div class="game-icon" style="background:linear-gradient(135deg,#284a79,#17213b)"><svg viewBox="0 0 80 80"><path d="M17 53 25 22h30l8 31-23-8-23 8Z" fill="#f2c65d"/><path d="M30 29h20v17H30z" fill="#e9f2ff"/><path d="m40 29 5 17H35z" fill="#4387d5"/></svg></div><h3>Mobile Legends</h3><small>Diamond</small><span class="tag">Top up game</span></article>
 <article class="game"><div class="game-icon" style="background:linear-gradient(135deg,#8b3f26,#34202a)"><svg viewBox="0 0 80 80"><path d="M18 56 25 19h30l7 37-22-9-22 9Z" fill="#ffbd57"/><path d="M30 28h20v20H30z" fill="#fff0c8"/><path d="m40 28 6 20H34z" fill="#d75a35"/></svg></div><h3>Free Fire</h3><small>Diamond</small><span class="tag">Top up game</span></article>
 <article class="game"><div class="game-icon" style="background:linear-gradient(135deg,#5b633c,#1b2c2a)"><svg viewBox="0 0 80 80"><path d="M40 12 65 25v30L40 68 15 55V25z" fill="#d6d6c2"/><path d="m40 12 25 13-25 13-25-13z" fill="#f2f0dc"/><path d="M40 38v30" stroke="#737b68" stroke-width="3"/></svg></div><h3>PUBG Mobile</h3><small>UC</small><span class="tag">Top up game</span></article>
 <article class="game"><div class="game-icon" style="background:linear-gradient(135deg,#4d3d91,#19264a)"><svg viewBox="0 0 80 80"><path d="M40 12 48 31l20 2-15 14 4 21-17-11-17 11 4-21-15-14 20-2z" fill="#b8e9ff"/><circle cx="40" cy="39" r="10" fill="#fff"/></svg></div><h3>Genshin Impact</h3><small>Genesis Crystal</small><span class="tag">Top up game</span></article>
 <article class="game"><div class="game-icon" style="background:linear-gradient(135deg,#3c5266,#1b2338)"><svg viewBox="0 0 80 80"><path d="M16 24 34 18l12 10 18-6v34l-18 6-12-10-18 6z" fill="#e7edf7"/><path d="m34 18 12 10v34L34 52z" fill="#8ea2bd"/><path d="m16 24 18-6v34l-18 6z" fill="#fff"/></svg></div><h3>Roblox</h3><small>Robux / item</small><span class="tag">Top up game</span></article>
 </div></div></section>
<section id="pesan"><div class="wrap"><div class="section-head"><div><h2>Form pemesanan</h2><p>Isi detail berikut untuk membuat pesan WhatsApp.</p></div></div><div class="order-layout">
 <div class="box"><h3>Detail pesanan</h3><form id="orderForm">
  <label for="game">Pilih game</label><select id="game" required><option value="">Pilih game</option><option>Mobile Legends</option><option>Free Fire</option><option>PUBG Mobile</option><option>Genshin Impact</option><option>Roblox</option></select>
  <label for="item">Paket / nominal yang diinginkan</label><input id="item" required placeholder="Contoh: 86 Diamond / 100 Robux">
  <label for="player">User ID / Player ID</label><input id="player" required placeholder="Masukkan ID pemain">
  <label for="server">Server / Zone ID (jika ada)</label><input id="server" placeholder="Contoh: 1234 (opsional)">
  <label for="contact">Nama pemesan</label><input id="contact" required placeholder="Nama kamu">
  <label for="note">Catatan (opsional)</label><input id="note" placeholder="Catatan tambahan">
  <button class="btn full" type="submit">Kirim pesanan via WhatsApp ↗</button>
  <p class="hint">Tombol akan membuka WhatsApp dengan detail pesanan yang sudah terisi.</p>
 </form></div>
 <aside class="box"><h3>Bagaimana cara pesan?</h3><div class="steps">
  <div class="step"><div class="num">1</div><div><strong>Pilih game</strong><span>Tentukan game dan paket top up yang kamu inginkan.</span></div></div>
  <div class="step"><div class="num">2</div><div><strong>Isi data dengan teliti</strong><span>Pastikan User ID dan server benar sebelum mengirim.</span></div></div>
  <div class="step"><div class="num">3</div><div><strong>Kirim ke WhatsApp</strong><span>Admin akan mengonfirmasi harga, ketersediaan, dan metode pembayaran.</span></div></div>
  <div class="step"><div class="num">4</div><div><strong>Tunggu konfirmasi</strong><span>Top up diproses setelah detail dan pembayaran dikonfirmasi.</span></div></div>
 </div><div class="notice"><strong>Catatan:</strong> Harga dan stok dikonfirmasi admin melalui WhatsApp. Jangan pernah memberikan password atau kode OTP akun game.</div></aside>
 </div></div></section>
</main>
<footer><div class="wrap foot"><span>© <span id="year"></span> HansStore. All rights reserved.</span><span>Top up game • Pesan mudah melalui WhatsApp</span></div></footer>
<script>
const WA_NUMBER = "6287898594023";
document.getElementById("year").textContent = new Date().getFullYear();
document.getElementById("orderForm").addEventListener("submit", function(e){
 e.preventDefault();
 const game=document.getElementById("game").value.trim();
 const item=document.getElementById("item").value.trim();
 const player=document.getElementById("player").value.trim();
 const server=document.getElementById("server").value.trim();
 const contact=document.getElementById("contact").value.trim();
 const note=document.getElementById("note").value.trim();
 const message=["Halo HansStore, saya ingin memesan top up game.","","Game: "+game,"Paket/Nominal: "+item,"User ID: "+player,"Server/Zone ID: "+(server||"-"),"Nama pemesan: "+contact,"Catatan: "+(note||"-"),"","Mohon konfirmasi harga dan langkah selanjutnya."].join("\\n");
 window.open("https://wa.me/"+WA_NUMBER+"?text="+encodeURIComponent(message),"_blank","noopener");
});
</script>
</body></html>