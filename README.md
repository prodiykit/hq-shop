# kedai-saya-1
pro diy kit
<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PRO DIY KIT MAGIC BLACK PAINT</title>
<style>
  :root{
    --black:#111214;
    --dark:#1b1d21;
    --card:#23262b;
    --red:#e5252a;
    --orange:#ff7a00;
    --text:#f2f2f2;
    --muted:#9aa0a6;
  }
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',Arial,sans-serif;}
  body{background:var(--black);color:var(--text);}
  a{text-decoration:none;color:inherit;}
  img{max-width:100%;display:block;}

  /* HEADER */
  header{background:linear-gradient(90deg,var(--black),var(--dark));position:sticky;top:0;z-index:100;border-bottom:2px solid var(--red);}
  .topbar{display:flex;align-items:center;gap:14px;padding:12px 18px;max-width:1200px;margin:auto;}
  .logo{font-weight:800;font-size:18px;color:#fff;white-space:nowrap;}
  .logo span{color:var(--orange);}
  .search{flex:1;display:flex;background:#fff;border-radius:30px;overflow:hidden;}
  .search input{flex:1;border:none;padding:10px 16px;font-size:14px;outline:none;}
  .search button{background:var(--red);border:none;color:#fff;padding:0 18px;cursor:pointer;font-size:16px;}
  .search button:hover{background:var(--orange);}
  .lang{background:var(--card);border:1px solid var(--orange);color:var(--orange);border-radius:20px;padding:6px 12px;cursor:pointer;font-size:13px;font-weight:600;}
  .cart-btn{position:relative;font-size:22px;cursor:pointer;color:#fff;}
  .cart-count{position:absolute;top:-8px;right:-10px;background:var(--red);color:#fff;font-size:11px;font-weight:700;border-radius:50%;padding:2px 6px;}

  /* CATEGORIES */
  .cats{display:flex;gap:10px;overflow-x:auto;padding:14px 18px;max-width:1200px;margin:auto;}
  .cat{background:var(--card);border:1px solid #333;border-radius:20px;padding:8px 16px;font-size:13px;white-space:nowrap;cursor:pointer;transition:.2s;}
  .cat:hover,.cat.active{background:var(--red);border-color:var(--red);}

  /* HERO */
  .hero{max-width:1200px;margin:10px auto;padding:0 18px;}
  .hero-inner{background:linear-gradient(120deg,var(--red),var(--orange));border-radius:18px;padding:30px 26px;display:flex;justify-content:space-between;align-items:center;gap:20px;}
  .hero h1{font-size:26px;margin-bottom:8px;color:#fff;}
  .hero p{color:#fff;opacity:.95;font-size:14px;}
  .hero .badge{background:#000;color:var(--orange);padding:10px 18px;border-radius:12px;font-weight:700;white-space:nowrap;}

  /* PRODUCTS */
  .section{max-width:1200px;margin:24px auto;padding:0 18px;}
  .section h2{font-size:20px;margin-bottom:16px;border-left:4px solid var(--orange);padding-left:10px;}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:14px;}
  .card{background:var(--card);border-radius:14px;overflow:hidden;transition:.25s;border:1px solid #2c2f35;display:flex;flex-direction:column;}
  .card:hover{transform:translateY(-5px);border-color:var(--orange);box-shadow:0 8px 20px rgba(255,122,0,.15);}
  .card .img{height:170px;background:#2a2d33;display:flex;align-items:center;justify-content:center;font-size:42px;position:relative;}
  .card .disc{position:absolute;top:8px;left:8px;background:var(--red);color:#fff;font-size:11px;padding:3px 7px;border-radius:6px;font-weight:700;}
  .card .info{padding:12px;display:flex;flex-direction:column;flex:1;}
  .card .name{font-size:14px;font-weight:600;margin-bottom:6px;min-height:38px;}
  .card .price{color:var(--orange);font-weight:800;font-size:17px;}
  .card .old{color:var(--muted);font-size:12px;text-decoration:line-through;margin-left:6px;}
  .card .rating{font-size:12px;color:#ffc107;margin-top:4px;}
  .card .add{margin-top:10px;background:var(--red);color:#fff;border:none;border-radius:10px;padding:9px;cursor:pointer;font-weight:600;font-size:13px;transition:.2s;}
  .card .add:hover{background:var(--orange);}

  /* CART DRAWER */
  .overlay{position:fixed;inset:0;background:rgba(0,0,0,.6);display:none;z-index:200;}
  .overlay.show{display:block;}
  .drawer{position:fixed;top:0;right:-420px;width:380px;max-width:92vw;height:100%;background:var(--dark);z-index:201;transition:.3s;display:flex;flex-direction:column;}
  .drawer.show{right:0;}
  .drawer-head{padding:16px;border-bottom:1px solid #333;display:flex;justify-content:space-between;align-items:center;}
  .drawer-head h3{color:var(--orange);}
  .close{background:none;border:none;color:#fff;font-size:24px;cursor:pointer;}
  .cart-items{flex:1;overflow-y:auto;padding:14px;}
  .ci{display:flex;gap:10px;background:var(--card);border-radius:10px;padding:10px;margin-bottom:10px;align-items:center;}
  .ci .thumb{font-size:28px;}
  .ci .t{flex:1;font-size:13px;}
  .ci .t .p{color:var(--orange);font-weight:700;}
  .ci .qty{display:flex;align-items:center;gap:6px;}
  .ci .qty button{background:var(--red);border:none;color:#fff;width:22px;height:22px;border-radius:6px;cursor:pointer;}
  .ci .rm{background:none;border:none;color:var(--muted);cursor:pointer;font-size:16px;}
  .drawer-foot{padding:16px;border-top:1px solid #333;}
  .total{display:flex;justify-content:space-between;margin-bottom:12px;font-weight:700;}
  .total span:last-child{color:var(--orange);font-size:18px;}
  .checkout{width:100%;background:linear-gradient(90deg,var(--red),var(--orange));border:none;color:#fff;padding:13px;border-radius:12px;font-weight:700;cursor:pointer;font-size:15px;}
  .checkout:hover{opacity:.9;}
  .empty{text-align:center;color:var(--muted);padding:40px 0;}

  /* FOOTER */
  footer{background:var(--dark);margin-top:40px;padding:30px 18px;border-top:2px solid var(--red);}
  .foot{max-width:1200px;margin:auto;display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:20px;}
  .foot h4{color:var(--orange);margin-bottom:8px;font-size:15px;}
  .foot p,.foot a{color:var(--muted);font-size:13px;line-height:1.8;display:block;}
  .foot a:hover{color:var(--orange);}
  .copy{text-align:center;color:var(--muted);font-size:12px;margin-top:24px;}

  @media(max-width:600px){
    .logo{font-size:14px;}
    .hero h1{font-size:20px;}
    .hero .badge{display:none;}
  }
</style>
</head>
<body>

<header>
  <div class="topbar">
    <div class="logo">PRO DIY <span>KIT</span></div>
    <div class="search">
      <input id="searchInput" type="text" placeholder="Cari produk...">
      <button onclick="filterProducts()">🔍</button>
    </div>
    <button class="lang" id="langBtn" onclick="toggleLang()">EN</button>
    <div class="cart-btn" onclick="openCart()">🛒<span class="cart-count" id="cartCount">0</span></div>
  </div>
</header>

<div class="cats" id="cats"></div>

<div class="hero">
  <div class="hero-inner">
    <div>
      <h1 id="heroTitle">PRO DIY KIT MAGIC BLACK PAINT</h1>
      <p id="heroSub">Cat hitam ajaib — mudah guna, tahan lama, untuk DIY anda!</p>
    </div>
    <div class="badge" id="heroBadge">🔥 PROMO 50%</div>
  </div>
</div>

<div class="section">
  <h2 id="prodTitle">Semua Produk</h2>
  <div class="grid" id="grid"></div>
</div>

<!-- CART -->
<div class="overlay" id="overlay" onclick="closeCart()"></div>
<div class="drawer" id="drawer">
  <div class="drawer-head">
    <h3 id="cartTitle">Troli</h3>
    <button class="close" onclick="closeCart()">×</button>
  </div>
  <div class="cart-items" id="cartItems"></div>
  <div class="drawer-foot">
    <div class="total"><span id="totalLabel">Jumlah</span><span id="totalPrice">RM0.00</span></div>
    <button class="checkout" onclick="checkout()" id="checkoutBtn">Buat Pesanan via WhatsApp</button>
  </div>
</div>

<footer>
  <div class="foot">
    <div>
      <h4 id="f1t">PRO DIY KIT</h4>
      <p id="f1p">Cat hitam ajaib untuk projek DIY anda.</p>
    </div>
    <div>
      <h4 id="f2t">Hubungi</h4>
      <a href="https://wa.me/60147340290" target="_blank">WhatsApp: 60147340290</a>
    </div>
    <div>
      <h4 id="f3t">Ikut Kami</h4>
      <a href="#">Instagram</a>
      <a href="#">TikTok</a>
      <a href="#">Facebook</a>
    </div>
  </div>
  <div class="copy" id="copy">© 2025 PRO DIY KIT MAGIC BLACK PAINT. Hak cipta terpelihara.</div>
</footer>

<script>
/* ===== DATA ===== */
const products = [
  {id:1, icon:"🖤", name:{ms:"Magic Black Paint 100ml", en:"Magic Black Paint 100ml"}, price:19.90, old:39.90, rating:4.9, cat:"paint"},
  {id:2, icon:"🖤", name:{ms:"Magic Black Paint 250ml", en:"Magic Black Paint 250ml"}, price:34.90, old:69.90, rating:4.8, cat:"paint"},
  {id:3, icon:"🖤", name:{ms:"Magic Black Paint 500ml", en:"Magic Black Paint 500ml"}, price:59.90, old:119.90, rating:4.9, cat:"paint"},
  {id:4, icon:"🖌️", name:{ms:"Berus Cat Profesional", en:"Professional Paint Brush"}, price:9.90, old:19.90, rating:4.7, cat:"tools"},
  {id:5, icon:"🧽", name:{ms:"Span DIY Set 5pcs", en:"DIY Sponge Set 5pcs"}, price:7.90, old:14.90, rating:4.6, cat:"tools"},
  {id:6, icon:"📦", name:{ms:"DIY Kit Lengkap (Paint+Tools)", en:"Complete DIY Kit (Paint+Tools)"}, price:79.90, old:159.90, rating:5.0, cat:"kit"},
  {id:7, icon:"🧤", name:{ms:"Sarung Tangan Tahan Lama", en:"Durable Gloves"}, price:5.90, old:9.90, rating:4.5, cat:"tools"},
  {id:8, icon:"🎁", name:{ms:"Pakej Hadiah DIY Premium", en:"Premium DIY Gift Pack"}, price:99.90, old:199.90, rating:4.9, cat:"kit"}
];

const cats = [
  {id:"all", ms:"Semua", en:"All"},
  {id:"paint", ms:"Cat", en:"Paint"},
  {id:"tools", ms:"Alatan", en:"Tools"},
  {id:"kit", ms:"Kit", en:"Kit"}
];

/* ===== STATE ===== */
let lang = localStorage.getItem('lang') || 'ms';
let cart = JSON.parse(localStorage.getItem('cart') || '[]');
let activeCat = 'all';
let searchQ = '';

/* ===== TRANSLATIONS ===== */
const T = {
  ms:{
    search:"Cari produk...",
    heroTitle:"PRO DIY KIT MAGIC BLACK PAINT",
    heroSub:"Cat hitam ajaib — mudah guna, tahan lama, untuk DIY anda!",
    heroBadge:"🔥 PROMO 50%",
    prodTitle:"Semua Produk",
    cartTitle:"Troli",
    total:"Jumlah",
    checkout:"Buat Pesanan via WhatsApp",
    add:"Tambah",
    empty:"Troli kosong",
    f1t:"PRO DIY KIT",
    f1p:"Cat hitam ajaib untuk projek DIY anda.",
    f2t:"Hubungi",
    f3t:"Ikut Kami",
    copy:"© 2025 PRO DIY KIT MAGIC BLACK PAINT. Hak cipta terpelihara.",
    langBtn:"EN",
    productsTitle:"Produk"
  },
  en:{
    search:"Search products...",
    heroTitle:"PRO DIY KIT MAGIC BLACK PAINT",
    heroSub:"Magic black paint — easy to use, long lasting, for your DIY!",
    heroBadge:"🔥 50% PROMO",
    prodTitle:"All Products",
    cartTitle:"Cart",
    total:"Total",
    checkout:"Order via WhatsApp",
    add:"Add",
    empty:"Cart is empty",
    f1t:"PRO DIY KIT",
    f1p:"Magic black paint for your DIY projects.",
    f2t:"Contact",
    f3t:"Follow Us",
    copy:"© 2025 PRO DIY KIT MAGIC BLACK PAINT. All rights reserved.",
    langBtn:"BM",
    productsTitle:"Products"
  }
};

/* ===== RENDER ===== */
function t(k){return T[lang][k];}

function renderCats(){
  const el = document.getElementById('cats');
  el.innerHTML = cats.map(c=>`<div class="cat ${activeCat===c.id?'active':''}" onclick="setCat('${c.id}')">${c[lang]}</div>`).join('');
}

function renderProducts(){
  const grid = document.getElementById('grid');
  let list = products.filter(p=>{
    const matchCat = activeCat==='all' || p.cat===activeCat;
    const matchQ = p.name[lang].toLowerCase().includes(searchQ.toLowerCase());
    return matchCat && matchQ;
  });
  if(list.length===0){
    grid.innerHTML = `<p style="grid-column:1/-1;text-align:center;color:var(--muted);">—</p>`;
    return;
  }
  grid.innerHTML = list.map(p=>{
    const disc = Math.round((1 - p.price/p.old)*100);
    return `
    <div class="card">
      <div class="img">${p.icon}<span class="disc">-${disc}%</span></div>
      <div class="info">
        <div class="name">${p.name[lang]}</div>
        <div><span class="price">RM${p.price.toFixed(2)}</span><span class="old">RM${p.old.toFixed(2)}</span></div>
        <div class="rating">⭐ ${p.rating}</div>
        <button class="add" onclick="addToCart(${p.id})">${t('add')}</button>
      </div>
    </div>`;
  }).join('');
}

function renderCart(){
  const el = document.getElementById('cartItems');
  const count = cart.reduce((s,i)=>s+i.qty,0);
  document.getElementById('cartCount').textContent = count;
  if(cart.length===0){
    el.innerHTML = `<div class="empty">${t('empty')}</div>`;
    document.getElementById('totalPrice').textContent = "RM0.00";
    return;
  }
  el.innerHTML = cart.map(i=>{
    const p = products.find(x=>x.id===i.id);
    return `
    <div class="ci">
      <div class="thumb">${p.icon}</div>
      <div class="t">
        <div>${p.name[lang]}</div>
        <div class="p">RM${(p.price*i.qty).toFixed(2)}</div>
      </div>
      <div class="qty">
        <button onclick="changeQty(${i.id},-1)">−</button>
        <span>${i.qty}</span>
        <button onclick="changeQty(${i.id},1)">+</button>
      </div>
      <button class="rm" onclick="removeItem(${i.id})">🗑️</button>
    </div>`;
  }).join('');
  const total = cart.reduce((s,i)=>{
    const p = products.find(x=>x.id===i.id);
    return s + p.price*i.qty;
  },0);
  document.getElementById('totalPrice').textContent = "RM"+total.toFixed(2);
}

/* ===== ACTIONS ===== */
function setCat(id){activeCat=id;renderCats();renderProducts();}
function filterProducts(){searchQ=document.getElementById('searchInput').value;renderProducts();}
document.getElementById('searchInput').addEventListener('input',filterProducts);

function addToCart(id){
  const item = cart.find(i=>i.id===id);
  if(item) item.qty++;
  else cart.push({id,qty:1});
  saveCart();
}
function changeQty(id,d){
  const item = cart.find(i=>i.id===id);
  if(!item) return;
  item.qty += d;
  if(item.qty<=0) cart = cart.filter(i=>i.id!==id);
  saveCart();
}
function removeItem(id){cart = cart.filter(i=>i.id!==id);saveCart();}
function saveCart(){
  localStorage.setItem('cart',JSON.stringify(cart));
  renderCart();
}

function openCart(){document.getElementById('drawer').classList.add('show');document.getElementById('overlay').classList.add('show');}
function closeCart(){document.getElementById('drawer').classList.remove('show');document.getElementById('overlay').classList.remove('show');}

function checkout(){
  if(cart.length===0){alert(lang==='ms'?'Troli kosong!':'Cart is empty!');return;}
  let msg = lang==='ms'?'Hai! Saya nak buat pesanan:%0A%0A':'Hi! I want to order:%0A%0A';
  let total = 0;
  cart.forEach(i=>{
    const p = products.find(x=>x.id===i.id);
    const sub = p.price*i.qty;
    total += sub;
    msg += `• ${p.name[lang]} x${i.qty} = RM${sub.toFixed(2)}%0A`;
  });
  msg += `%0A${lang==='ms'?'Jumlah':'Total'}: RM${total.toFixed(2)}`;
  window.open(`https://wa.me/60147340290?text=${msg}`,'_blank');
}

/* ===== LANGUAGE ===== */
function toggleLang(){
  lang = lang==='ms'?'en':'ms';
  localStorage.setItem('lang',lang);
  applyLang();
}
function applyLang(){
  document.getElementById('searchInput').placeholder = t('search');
  document.getElementById('heroTitle').textContent = t('heroTitle');
  document.getElementById('heroSub').textContent = t('heroSub');
  document.getElementById('heroBadge').textContent = t('heroBadge');
  document.getElementById('prodTitle').textContent = t('prodTitle');
  document.getElementById('cartTitle').textContent = t('cartTitle');
  document.getElementById('totalLabel').textContent = t('total');
  document.getElementById('checkoutBtn').textContent = t('checkout');
  document.getElementById('f1t').textContent = t('f1t');
  document.getElementById('f1p').textContent = t('f1p');
  document.getElementById('f2t').textContent = t('f2t');
  document.getElementById('f3t').textContent = t('f3t');
  document.getElementById('copy').textContent = t('copy');
  document.getElementById('langBtn').textContent = t('langBtn');
  renderCats();renderProducts();renderCart();
}

/* ===== INIT ===== */
applyLang();
</script>
</body>
</html>