
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:var(--font-sans);font-size:15px;color:var(--color-text-primary);background:var(--color-background-tertiary);min-height:100vh}
h2{font-size:18px;font-weight:500;margin-bottom:1rem}
h3{font-size:16px;font-weight:500}
input,select,textarea{font-family:var(--font-sans);font-size:14px;width:100%;padding:8px 12px;border:0.5px solid var(--color-border-secondary);border-radius:var(--border-radius-md);background:var(--color-background-primary);color:var(--color-text-primary);outline:none;transition:border-color 0.15s}
input:focus,select:focus,textarea:focus{border-color:var(--color-border-primary)}
.btn{font-family:var(--font-sans);font-size:14px;font-weight:500;padding:8px 16px;border-radius:var(--border-radius-md);border:0.5px solid var(--color-border-secondary);background:var(--color-background-primary);color:var(--color-text-primary);cursor:pointer;transition:all 0.15s;display:inline-flex;align-items:center;gap:6px}
.btn:hover{background:var(--color-background-secondary)}
.btn:active{transform:scale(0.98)}
.btn-primary{background:#1D9E75;color:#fff;border-color:#0F6E56}
.btn-primary:hover{background:#0F6E56;color:#fff}
.btn-danger{background:var(--color-background-danger);color:var(--color-text-danger);border-color:var(--color-border-danger)}
.btn-danger:hover{background:#F09595;color:#501313}
.card{background:var(--color-background-primary);border:0.5px solid var(--color-border-tertiary);border-radius:var(--border-radius-lg);padding:1.25rem}
.badge{font-size:11px;font-weight:500;padding:3px 8px;border-radius:var(--border-radius-md)}
.badge-green{background:#EAF3DE;color:#27500A}
.badge-amber{background:#FAEEDA;color:#633806}
.badge-red{background:#FCEBEB;color:#501313}
.tag{font-size:11px;padding:2px 8px;border-radius:var(--border-radius-md);background:var(--color-background-secondary);color:var(--color-text-secondary)}
#app{min-height:600px}
.nav{background:var(--color-background-primary);border-bottom:0.5px solid var(--color-border-tertiary);padding:0 1.5rem;display:flex;align-items:center;justify-content:space-between;height:52px;position:sticky;top:0;z-index:100}
.nav-brand{font-size:16px;font-weight:500;color:#1D9E75;cursor:pointer;display:flex;align-items:center;gap:8px}
.nav-actions{display:flex;align-items:center;gap:8px}
.cart-btn{position:relative}
.cart-count{position:absolute;top:-6px;right:-6px;background:#1D9E75;color:#fff;font-size:10px;font-weight:500;min-width:16px;height:16px;border-radius:8px;display:flex;align-items:center;justify-content:center;padding:0 3px}
.page{padding:1.5rem;max-width:1000px;margin:0 auto;display:none}
.page.active{display:block}
.products-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:1rem;margin-top:1rem}
.product-card{background:var(--color-background-primary);border:0.5px solid var(--color-border-tertiary);border-radius:var(--border-radius-lg);overflow:hidden;cursor:pointer;transition:border-color 0.15s}
.product-card:hover{border-color:var(--color-border-primary)}
.product-img{height:140px;display:flex;align-items:center;justify-content:center;font-size:52px;background:var(--color-background-secondary)}
.product-info{padding:1rem}
.product-name{font-size:14px;font-weight:500;margin-bottom:4px}
.product-price{font-size:18px;font-weight:500;color:#1D9E75;margin-bottom:8px}
.product-rating{font-size:12px;color:var(--color-text-secondary);margin-bottom:10px}
.filter-bar{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-bottom:1rem}
.filter-chip{font-size:13px;padding:5px 12px;border:0.5px solid var(--color-border-secondary);border-radius:20px;cursor:pointer;background:var(--color-background-primary);color:var(--color-text-secondary);transition:all 0.15s}
.filter-chip.active,.filter-chip:hover{border-color:#1D9E75;color:#1D9E75;background:#EAF3DE}
.search-wrap{flex:1;max-width:280px;position:relative}
.search-wrap i{position:absolute;left:10px;top:50%;transform:translateY(-50%);font-size:16px;color:var(--color-text-tertiary)}
.search-wrap input{padding-left:32px}
.detail-back{display:flex;align-items:center;gap:6px;color:var(--color-text-secondary);cursor:pointer;font-size:14px;margin-bottom:1.5rem}
.detail-back:hover{color:var(--color-text-primary)}
.detail-layout{display:grid;grid-template-columns:1fr 1fr;gap:2rem}
.detail-img{border-radius:var(--border-radius-lg);background:var(--color-background-secondary);height:280px;display:flex;align-items:center;justify-content:center;font-size:96px}
.detail-title{font-size:22px;font-weight:500;margin-bottom:8px}
.detail-price{font-size:28px;font-weight:500;color:#1D9E75;margin-bottom:12px}
.detail-desc{font-size:14px;line-height:1.7;color:var(--color-text-secondary);margin-bottom:1rem}
.qty-control{display:flex;align-items:center;gap:8px;margin-bottom:1rem}
.qty-btn{width:32px;height:32px;border:0.5px solid var(--color-border-secondary);border-radius:var(--border-radius-md);background:var(--color-background-primary);cursor:pointer;font-size:16px;display:flex;align-items:center;justify-content:center;color:var(--color-text-primary)}
.qty-btn:hover{background:var(--color-background-secondary)}
.qty-num{font-size:16px;font-weight:500;min-width:24px;text-align:center}
.reviews{margin-top:2rem}
.review-item{padding:1rem 0;border-top:0.5px solid var(--color-border-tertiary)}
.review-author{font-size:13px;font-weight:500}
.review-text{font-size:13px;color:var(--color-text-secondary);margin-top:4px}
.cart-page{display:grid;grid-template-columns:1fr 340px;gap:1.5rem}
.cart-item{display:flex;align-items:center;gap:1rem;padding:1rem 0;border-bottom:0.5px solid var(--color-border-tertiary)}
.cart-item-img{width:56px;height:56px;border-radius:var(--border-radius-md);background:var(--color-background-secondary);display:flex;align-items:center;justify-content:center;font-size:28px;flex-shrink:0}
.cart-item-name{font-size:14px;font-weight:500}
.cart-item-price{font-size:14px;color:#1D9E75;margin-top:2px}
.cart-item-qty{display:flex;align-items:center;gap:6px;margin-top:8px}
.cart-summary{position:sticky;top:70px}
.summary-row{display:flex;justify-content:space-between;font-size:14px;padding:6px 0}
.summary-total{font-size:16px;font-weight:500;padding-top:12px;border-top:0.5px solid var(--color-border-tertiary);margin-top:4px}
.form-group{margin-bottom:1rem}
.form-label{font-size:13px;color:var(--color-text-secondary);margin-bottom:4px;display:block}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.auth-card{max-width:400px;margin:3rem auto}
.auth-tabs{display:flex;border-bottom:0.5px solid var(--color-border-tertiary);margin-bottom:1.5rem}
.auth-tab{padding:10px 20px;font-size:14px;cursor:pointer;border-bottom:2px solid transparent;margin-bottom:-0.5px;color:var(--color-text-secondary)}
.auth-tab.active{color:#1D9E75;border-bottom-color:#1D9E75}
.orders-list{display:flex;flex-direction:column;gap:1rem}
.order-card{background:var(--color-background-primary);border:0.5px solid var(--color-border-tertiary);border-radius:var(--border-radius-lg);padding:1.25rem}
.order-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem}
.order-items-mini{display:flex;gap:8px;flex-wrap:wrap}
.order-item-mini{font-size:13px;color:var(--color-text-secondary);background:var(--color-background-secondary);padding:4px 10px;border-radius:var(--border-radius-md)}
.alert{padding:10px 14px;border-radius:var(--border-radius-md);font-size:13px;margin-bottom:1rem;display:flex;align-items:center;gap:8px}
.alert-success{background:#EAF3DE;color:#27500A;border:0.5px solid #C0DD97}
.alert-danger{background:#FCEBEB;color:#501313;border:0.5px solid #F0C0C0}
.empty-state{text-align:center;padding:4rem 2rem;color:var(--color-text-secondary)}
.empty-state i{font-size:48px;display:block;margin-bottom:1rem;color:var(--color-text-tertiary)}
.stars{color:#EF9F27;letter-spacing:1px}
.user-bar{display:flex;align-items:center;gap:6px;font-size:13px;color:var(--color-text-secondary)}
.avatar{width:28px;height:28px;border-radius:50%;background:#EAF3DE;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:500;color:#27500A}
@media(max-width:700px){.detail-layout,.cart-page,.form-row{grid-template-columns:1fr}.products-grid{grid-template-columns:repeat(auto-fill,minmax(160px,1fr))}.cart-summary{position:static}}
</style>

<h2 class="sr-only">ShopGreen — an e-commerce store with product listings, cart, user accounts, and orders</h2>

<div id="app">
<nav class="nav">
  <div class="nav-brand" onclick="nav('home')"><i class="ti ti-leaf" aria-hidden="true"></i> ShopGreen</div>
  <div class="nav-actions">
    <span id="user-bar"></span>
    <button class="btn cart-btn" onclick="nav('cart')" aria-label="Shopping cart"><i class="ti ti-shopping-cart" aria-hidden="true"></i><span id="cart-badge" class="cart-count" style="display:none">0</span></button>
  </div>
</nav>

<div id="page-home" class="page active">
  <div class="filter-bar">
    <div class="search-wrap"><i class="ti ti-search" aria-hidden="true"></i><input type="text" placeholder="Search products…" id="search-input" oninput="filterProducts()"></div>
    <button class="filter-chip active" onclick="setCategory('all',this)">All</button>
    <button class="filter-chip" onclick="setCategory('electronics',this)">Electronics</button>
    <button class="filter-chip" onclick="setCategory('clothing',this)">Clothing</button>
    <button class="filter-chip" onclick="setCategory('home',this)">Home</button>
    <button class="filter-chip" onclick="setCategory('food',this)">Food</button>
  </div>
  <div id="product-grid" class="products-grid"></div>
</div>

<div id="page-detail" class="page">
  <div class="detail-back" onclick="nav('home')"><i class="ti ti-arrow-left" aria-hidden="true"></i> Back to products</div>
  <div class="detail-layout">
    <div>
      <div id="detail-img" class="detail-img"></div>
    </div>
    <div>
      <div id="detail-tag"></div>
      <div id="detail-title" class="detail-title" style="margin-top:8px"></div>
      <div id="detail-rating" class="product-rating" style="margin-top:4px"></div>
      <div id="detail-price" class="detail-price"></div>
      <div id="detail-desc" class="detail-desc"></div>
      <div id="detail-stock"></div>
      <div class="qty-control" style="margin-top:1rem">
        <button class="qty-btn" onclick="changeQty(-1)">−</button>
        <span id="detail-qty" class="qty-num">1</span>
        <button class="qty-btn" onclick="changeQty(1)">+</button>
      </div>
      <button class="btn btn-primary" onclick="addToCartFromDetail()"><i class="ti ti-shopping-cart-plus" aria-hidden="true"></i> Add to cart</button>
    </div>
  </div>
  <div id="detail-reviews" class="reviews"></div>
</div>

<div id="page-cart" class="page">
  <h2>Shopping cart</h2>
  <div class="cart-page">
    <div id="cart-items"></div>
    <div>
      <div class="card cart-summary" id="cart-summary"></div>
    </div>
  </div>
</div>

<div id="page-checkout" class="page">
  <h2>Checkout</h2>
  <div class="cart-page">
    <div>
      <div class="card" style="margin-bottom:1rem">
        <h3 style="margin-bottom:1rem">Delivery details</h3>
        <div class="form-row">
          <div class="form-group"><label class="form-label">First name</label><input id="co-fname" type="text" placeholder="First name"></div>
          <div class="form-group"><label class="form-label">Last name</label><input id="co-lname" type="text" placeholder="Last name"></div>
        </div>
        <div class="form-group"><label class="form-label">Email</label><input id="co-email" type="email" placeholder="you@email.com"></div>
        <div class="form-group"><label class="form-label">Address</label><input id="co-addr" type="text" placeholder="Street address"></div>
        <div class="form-row">
          <div class="form-group"><label class="form-label">City</label><input id="co-city" type="text" placeholder="City"></div>
          <div class="form-group"><label class="form-label">Postcode</label><input id="co-post" type="text" placeholder="Postcode"></div>
        </div>
      </div>
      <div class="card">
        <h3 style="margin-bottom:1rem">Payment</h3>
        <div class="form-group"><label class="form-label">Card number</label><input id="co-card" type="text" placeholder="1234 5678 9012 3456" maxlength="19" oninput="formatCard(this)"></div>
        <div class="form-row">
          <div class="form-group"><label class="form-label">Expiry</label><input id="co-exp" type="text" placeholder="MM/YY" maxlength="5"></div>
          <div class="form-group"><label class="form-label">CVV</label><input id="co-cvv" type="text" placeholder="123" maxlength="3"></div>
        </div>
        <div id="co-alert"></div>
        <button class="btn btn-primary" style="width:100%;justify-content:center" onclick="placeOrder()"><i class="ti ti-lock" aria-hidden="true"></i> Place order</button>
      </div>
    </div>
    <div>
      <div class="card cart-summary" id="checkout-summary"></div>
    </div>
  </div>
</div>

<div id="page-orders" class="page">
  <h2>My orders</h2>
  <div id="orders-list" class="orders-list"></div>
</div>

<div id="page-auth" class="page">
  <div class="card auth-card">
    <div class="auth-tabs">
      <div class="auth-tab active" id="tab-login" onclick="switchTab('login')">Sign in</div>
      <div class="auth-tab" id="tab-register" onclick="switchTab('register')">Create account</div>
    </div>
    <div id="auth-alert"></div>
    <div id="login-form">
      <div class="form-group"><label class="form-label">Email</label><input id="login-email" type="email" placeholder="you@email.com"></div>
      <div class="form-group"><label class="form-label">Password</label><input id="login-pass" type="password" placeholder="Password"></div>
      <button class="btn btn-primary" style="width:100%;justify-content:center" onclick="doLogin()">Sign in</button>
      <p style="margin-top:1rem;font-size:13px;color:var(--color-text-secondary)">No account? <a href="#" onclick="switchTab('register');return false" style="color:#1D9E75">Create one</a></p>
    </div>
    <div id="register-form" style="display:none">
      <div class="form-row">
        <div class="form-group"><label class="form-label">First name</label><input id="reg-fname" type="text" placeholder="First name"></div>
        <div class="form-group"><label class="form-label">Last name</label><input id="reg-lname" type="text" placeholder="Last name"></div>
      </div>
      <div class="form-group"><label class="form-label">Email</label><input id="reg-email" type="email" placeholder="you@email.com"></div>
      <div class="form-group"><label class="form-label">Password</label><input id="reg-pass" type="password" placeholder="Min. 6 characters"></div>
      <button class="btn btn-primary" style="width:100%;justify-content:center" onclick="doRegister()">Create account</button>
      <p style="margin-top:1rem;font-size:13px;color:var(--color-text-secondary)">Already have an account? <a href="#" onclick="switchTab('login');return false" style="color:#1D9E75">Sign in</a></p>
    </div>
  </div>
</div>

<div id="page-confirm" class="page" style="text-align:center;padding:4rem 2rem">
  <i class="ti ti-circle-check" style="font-size:64px;color:#1D9E75;display:block;margin-bottom:1rem" aria-hidden="true"></i>
  <h2 style="font-size:22px;margin-bottom:0.5rem">Order confirmed!</h2>
  <p style="color:var(--color-text-secondary);margin-bottom:1.5rem">Thanks for shopping with ShopGreen. Your order is on its way.</p>
  <div style="display:flex;gap:8px;justify-content:center">
    <button class="btn" onclick="nav('orders')"><i class="ti ti-package" aria-hidden="true"></i> View orders</button>
    <button class="btn btn-primary" onclick="nav('home')"><i class="ti ti-shopping-bag" aria-hidden="true"></i> Keep shopping</button>
  </div>
</div>
</div>

<script>
const PRODUCTS=[
  {id:1,name:'Wireless Noise-Cancelling Headphones',emoji:'🎧',category:'electronics',price:149.99,stock:12,rating:4.5,reviews:128,desc:'Premium over-ear headphones with 30-hour battery life, active noise cancellation, and crystal-clear sound. Foldable design for easy portability.',tags:['Best seller','Electronics'],reviews_data:[{author:'Alex T.',stars:5,text:'Incredible sound quality. The ANC is so effective I can actually focus at work.'},{author:'Priya M.',stars:4,text:'Very comfortable and battery lasts forever. Worth every rupee.'}]},
  {id:2,name:'Organic Cotton T-Shirt',emoji:'👕',category:'clothing',price:29.99,stock:35,rating:4.2,reviews:64,desc:'Sustainably made from 100% organic cotton. Soft, breathable, and available in a range of earthy tones. Ethically produced.',tags:['Eco-friendly','Clothing'],reviews_data:[{author:'Sam K.',stars:4,text:'Really soft fabric, fits true to size. Love that it\'s sustainable.'},{author:'Nisha R.',stars:5,text:'My favourite everyday tee. Washes well and keeps its shape.'}]},
  {id:3,name:'Smart LED Desk Lamp',emoji:'💡',category:'electronics',price:59.99,stock:20,rating:4.7,reviews:89,desc:'Adjustable colour temperature from warm to daylight. USB-C charging port on the base. Touch controls with 5 brightness levels.',tags:['Electronics'],reviews_data:[{author:'Raj P.',stars:5,text:'The colour temperature control is a game-changer for late-night reading.'},{author:'Emma C.',stars:4,text:'Sleek design and the USB port is really handy for charging my phone.'}]},
  {id:4,name:'Bamboo Cutting Board Set',emoji:'🪵',category:'home',price:44.99,stock:18,rating:4.3,reviews:47,desc:'Set of 3 sustainably sourced bamboo cutting boards in graduating sizes. Naturally antibacterial and gentle on knife edges.',tags:['Home','Eco-friendly'],reviews_data:[{author:'Lisa H.',stars:4,text:'Beautiful boards, very solid and easy to clean.'},{author:'Tom B.',stars:5,text:'Excellent quality. The smallest one is perfect for herbs.'}]},
  {id:5,name:'Cold Brew Coffee Kit',emoji:'☕',category:'food',price:34.99,stock:25,rating:4.6,reviews:203,desc:'Everything you need to make smooth, rich cold brew at home. Includes a glass jar, reusable fine-mesh filter, and a guide to ratios and steeping times.',tags:['Food','Best seller'],reviews_data:[{author:'Kiran A.',stars:5,text:'So easy to use and the coffee tastes amazing. Worth it.'},{author:'Sophie L.',stars:4,text:'Great kit, I make a batch every Sunday now.'}]},
  {id:6,name:'Merino Wool Beanie',emoji:'🧢',category:'clothing',price:24.99,stock:40,rating:4.4,reviews:55,desc:'Super-soft 100% merino wool. Naturally temperature-regulating, moisture-wicking, and odour-resistant. One size fits most.',tags:['Clothing'],reviews_data:[{author:'Chris N.',stars:5,text:'Softest beanie I\'ve ever owned. No itchiness at all.'},{author:'Ayesha K.',stars:4,text:'Keeps me warm without overheating. Great quality.'}]},
  {id:7,name:'Portable Bluetooth Speaker',emoji:'🔊',category:'electronics',price:79.99,stock:15,rating:4.3,reviews:112,desc:'360° sound with deep bass. IPX7 waterproof, 12-hour battery, and a compact cylindrical design. Pairs with two devices simultaneously.',tags:['Electronics'],reviews_data:[{author:'Marco D.',stars:4,text:'Great sound for the size, takes it to the beach all the time.'},{author:'Nia F.',stars:5,text:'Paired it with my laptop for video calls — crystal clear.'}]},
  {id:8,name:'Artisan Honey Gift Set',emoji:'🍯',category:'food',price:38.99,stock:10,rating:4.8,reviews:76,desc:'Three hand-harvested raw honeys — wildflower, manuka, and citrus blossom — in beautiful glass jars. Makes a perfect gift.',tags:['Food'],reviews_data:[{author:'Deepa M.',stars:5,text:'The manuka is gorgeous, rich and complex. Incredible gift.'},{author:'Oliver T.',stars:5,text:'Bought this as a present, the packaging is beautiful.'}]},
  {id:9,name:'Yoga Mat — 6mm',emoji:'🧘',category:'home',price:54.99,stock:22,rating:4.5,reviews:98,desc:'Non-slip textured surface on both sides. Extra-thick 6mm cushioning protects joints. Includes carry strap. Eco-friendly TPE material.',tags:['Home'],reviews_data:[{author:'Riya S.',stars:5,text:'The grip is excellent even when I get sweaty. Very well made.'},{author:'James W.',stars:4,text:'Great mat, very comfortable for floor exercises.'}]}
];

let state={cart:{},user:null,orders:[],currentProduct:null,currentQty:1,category:'all'};

function save(){try{sessionStorage.setItem('sg_state',JSON.stringify(state))}catch(e){}}
function load(){try{const d=sessionStorage.getItem('sg_state');if(d)state=JSON.parse(d)}catch(e){}}
load();

function nav(page){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById('page-'+page).classList.add('active');
  if(page==='home')renderGrid();
  if(page==='cart')renderCart();
  if(page==='checkout')renderCheckoutSummary();
  if(page==='orders')renderOrders();
  updateNav();
  window.scrollTo(0,0);
}

function updateNav(){
  const total=Object.values(state.cart).reduce((a,c)=>a+c.qty,0);
  const badge=document.getElementById('cart-badge');
  badge.textContent=total;
  badge.style.display=total>0?'flex':'none';
  const bar=document.getElementById('user-bar');
  if(state.user){
    bar.innerHTML=`<div class="user-bar"><div class="avatar">${state.user.fname[0]+state.user.lname[0]}</div><span>${state.user.fname}</span> · <a href="#" onclick="goOrders();return false" style="color:#1D9E75;font-size:13px">Orders</a> · <a href="#" onclick="doLogout();return false" style="color:var(--color-text-secondary);font-size:13px">Sign out</a></div>`;
  } else {
    bar.innerHTML=`<button class="btn" onclick="nav('auth')" style="font-size:13px"><i class="ti ti-user" aria-hidden="true"></i> Sign in</button>`;
  }
}

function goOrders(){if(!state.user){nav('auth');}else{nav('orders');}}

function stars(r){const full=Math.floor(r);const half=r%1>=0.5?1:0;return '★'.repeat(full)+(half?'½':'')+('☆'.repeat(5-full-half));}

function renderGrid(){
  const q=(document.getElementById('search-input').value||'').toLowerCase();
  let prods=PRODUCTS.filter(p=>(state.category==='all'||p.category===state.category)&&(!q||p.name.toLowerCase().includes(q)||p.category.includes(q)));
  const grid=document.getElementById('product-grid');
  if(!prods.length){grid.innerHTML='<div class="empty-state"><i class="ti ti-mood-empty" aria-hidden="true"></i>No products found</div>';return;}
  grid.innerHTML=prods.map(p=>`
    <div class="product-card" onclick="showDetail(${p.id})" role="button" tabindex="0" aria-label="${p.name}">
      <div class="product-img">${p.emoji}</div>
      <div class="product-info">
        ${p.tags.map(t=>`<span class="tag">${t}</span>`).join(' ')}
        <div class="product-name" style="margin-top:6px">${p.name}</div>
        <div class="product-rating"><span class="stars">${stars(p.rating)}</span> ${p.rating} (${p.reviews})</div>
        <div class="product-price">₹${(p.price*83).toFixed(0).replace(/\B(?=(\d{3})+(?!\d))/g,',')}</div>
        <button class="btn btn-primary" style="width:100%;justify-content:center" onclick="event.stopPropagation();quickAdd(${p.id})"><i class="ti ti-shopping-cart-plus" aria-hidden="true"></i> Add to cart</button>
      </div>
    </div>`).join('');
}

function setCategory(cat,el){
  state.category=cat;
  document.querySelectorAll('.filter-chip').forEach(c=>c.classList.remove('active'));
  el.classList.add('active');
  renderGrid();
}

function filterProducts(){renderGrid();}

function showDetail(id){
  const p=PRODUCTS.find(x=>x.id===id);
  if(!p)return;
  state.currentProduct=p;
  state.currentQty=1;
  document.getElementById('detail-img').textContent=p.emoji;
  document.getElementById('detail-title').textContent=p.name;
  document.getElementById('detail-tag').innerHTML=p.tags.map(t=>`<span class="tag">${t}</span>`).join(' ');
  document.getElementById('detail-rating').innerHTML=`<span class="stars">${stars(p.rating)}</span> ${p.rating} · ${p.reviews} reviews`;
  document.getElementById('detail-price').textContent=`₹${(p.price*83).toFixed(0).replace(/\B(?=(\d{3})+(?!\d))/g,',')}`;
  document.getElementById('detail-desc').textContent=p.desc;
  document.getElementById('detail-stock').innerHTML=p.stock>5?`<span class="badge badge-green"><i class="ti ti-check" aria-hidden="true"></i> In stock (${p.stock})</span>`:p.stock>0?`<span class="badge badge-amber">Only ${p.stock} left</span>`:`<span class="badge badge-red">Out of stock</span>`;
  document.getElementById('detail-qty').textContent=1;
  document.getElementById('detail-reviews').innerHTML=`<h3 style="margin-bottom:0.5rem">Customer reviews</h3>${p.reviews_data.map(r=>`<div class="review-item"><div class="review-author"><span class="stars" style="font-size:13px">${'★'.repeat(r.stars)+'☆'.repeat(5-r.stars)}</span> ${r.author}</div><div class="review-text">${r.text}</div></div>`).join('')}`;
  nav('detail');
}

function changeQty(d){
  const p=state.currentProduct;
  if(!p)return;
  state.currentQty=Math.max(1,Math.min(p.stock,state.currentQty+d));
  document.getElementById('detail-qty').textContent=state.currentQty;
}

function quickAdd(id){
  const p=PRODUCTS.find(x=>x.id===id);
  if(!p||p.stock===0)return;
  if(!state.cart[id])state.cart[id]={product:p,qty:0};
  state.cart[id].qty=Math.min(p.stock,state.cart[id].qty+1);
  save();
  updateNav();
  showToast(`${p.name} added to cart`);
}

function addToCartFromDetail(){
  const p=state.currentProduct;
  if(!p)return;
  if(!state.cart[p.id])state.cart[p.id]={product:p,qty:0};
  state.cart[p.id].qty=Math.min(p.stock,state.cart[p.id].qty+state.currentQty);
  save();
  updateNav();
  showToast(`Added to cart`);
}

function showToast(msg){
  let t=document.getElementById('sg-toast');
  if(!t){t=document.createElement('div');t.id='sg-toast';t.style.cssText='position:fixed;bottom:24px;left:50%;transform:translateX(-50%);background:#1D9E75;color:#fff;font-size:13px;font-weight:500;padding:10px 20px;border-radius:20px;z-index:9999;transition:opacity 0.3s';document.body.appendChild(t);}
  t.textContent=msg;t.style.opacity='1';
  clearTimeout(t._t);t._t=setTimeout(()=>t.style.opacity='0',2000);
}

function fmtPrice(p){return `₹${(p*83).toFixed(0).replace(/\B(?=(\d{3})+(?!\d))/g,',')}`;}

function renderCart(){
  const items=Object.values(state.cart);
  const el=document.getElementById('cart-items');
  if(!items.length){el.innerHTML='<div class="empty-state"><i class="ti ti-shopping-cart-off" aria-hidden="true"></i>Your cart is empty<br><br><button class="btn btn-primary" onclick="nav(\'home\')">Start shopping</button></div>';document.getElementById('cart-summary').innerHTML='';return;}
  el.innerHTML=items.map(({product:p,qty})=>`
    <div class="cart-item">
      <div class="cart-item-img">${p.emoji}</div>
      <div style="flex:1">
        <div class="cart-item-name">${p.name}</div>
        <div class="cart-item-price">${fmtPrice(p.price)} each</div>
        <div class="cart-item-qty">
          <button class="qty-btn" onclick="cartQty(${p.id},-1)">−</button>
          <span class="qty-num">${qty}</span>
          <button class="qty-btn" onclick="cartQty(${p.id},1)">+</button>
          <button class="btn btn-danger" style="margin-left:8px;padding:4px 10px" onclick="removeFromCart(${p.id})"><i class="ti ti-trash" aria-hidden="true"></i></button>
        </div>
      </div>
      <div style="font-size:15px;font-weight:500;color:#1D9E75;white-space:nowrap">${fmtPrice(p.price*qty)}</div>
    </div>`).join('');
  renderSummary('cart-summary',true);
}

function renderSummary(elId,showCheckout){
  const items=Object.values(state.cart);
  const subtotal=items.reduce((a,{product:p,qty})=>a+p.price*qty,0);
  const ship=subtotal>50?0:4.99;
  const tax=subtotal*0.18;
  const total=subtotal+ship+tax;
  document.getElementById(elId).innerHTML=`
    <h3 style="margin-bottom:1rem">Order summary</h3>
    ${items.map(({product:p,qty})=>`<div class="summary-row"><span>${p.name.length>28?p.name.slice(0,28)+'…':p.name} ×${qty}</span><span>${fmtPrice(p.price*qty)}</span></div>`).join('')}
    <div class="summary-row" style="margin-top:8px"><span style="color:var(--color-text-secondary)">Subtotal</span><span>${fmtPrice(subtotal)}</span></div>
    <div class="summary-row"><span style="color:var(--color-text-secondary)">Shipping</span><span>${ship===0?'<span class="badge badge-green">Free</span>':fmtPrice(ship)}</span></div>
    <div class="summary-row"><span style="color:var(--color-text-secondary)">GST (18%)</span><span>${fmtPrice(tax)}</span></div>
    <div class="summary-row summary-total"><span>Total</span><span style="color:#1D9E75">${fmtPrice(total)}</span></div>
    ${showCheckout?`<button class="btn btn-primary" style="width:100%;justify-content:center;margin-top:1rem" onclick="goCheckout()"><i class="ti ti-lock" aria-hidden="true"></i> Proceed to checkout</button>`:''}`;
}

function renderCheckoutSummary(){renderSummary('checkout-summary',false);}

function cartQty(id,d){
  if(!state.cart[id])return;
  const p=state.cart[id].product;
  const newQty=state.cart[id].qty+d;
  if(newQty<1){removeFromCart(id);return;}
  state.cart[id].qty=Math.min(p.stock,newQty);
  save();updateNav();renderCart();
}

function removeFromCart(id){delete state.cart[id];save();updateNav();renderCart();}

function goCheckout(){
  if(!state.user){nav('auth');showToast('Please sign in to continue');return;}
  if(state.user&&document.getElementById('co-email').value==='')document.getElementById('co-email').value=state.user.email;
  nav('checkout');
}

function formatCard(el){el.value=el.value.replace(/\D/g,'').replace(/(.{4})/g,'$1 ').trim();}

function placeOrder(){
  const fields=['co-fname','co-lname','co-email','co-addr','co-city','co-post','co-card','co-exp','co-cvv'];
  for(const f of fields){if(!document.getElementById(f).value.trim()){showCoAlert('Please fill in all fields.','danger');return;}}
  const card=document.getElementById('co-card').value.replace(/\s/g,'');
  if(card.length<16){showCoAlert('Please enter a valid 16-digit card number.','danger');return;}
  const items=Object.values(state.cart);
  const subtotal=items.reduce((a,{product:p,qty})=>a+p.price*qty,0);
  const ship=subtotal>50?0:4.99;
  const total=subtotal+subtotal*0.18+ship;
  const order={id:'ORD-'+Date.now().toString().slice(-6),date:new Date().toLocaleDateString('en-IN',{day:'numeric',month:'short',year:'numeric'}),items:items.map(({product:p,qty})=>({name:p.name,emoji:p.emoji,qty,price:p.price})),total,status:'Confirmed'};
  if(!state.orders)state.orders=[];
  state.orders.unshift(order);
  state.cart={};
  save();updateNav();
  ['co-fname','co-lname','co-addr','co-city','co-post','co-card','co-exp','co-cvv'].forEach(f=>document.getElementById(f).value='');
  nav('confirm');
}

function showCoAlert(msg,type){
  document.getElementById('co-alert').innerHTML=`<div class="alert alert-${type}" style="margin-bottom:1rem"><i class="ti ti-alert-circle" aria-hidden="true"></i>${msg}</div>`;
  setTimeout(()=>document.getElementById('co-alert').innerHTML='',3000);
}

function renderOrders(){
  const el=document.getElementById('orders-list');
  if(!state.orders||!state.orders.length){el.innerHTML='<div class="empty-state"><i class="ti ti-package-off" aria-hidden="true"></i>No orders yet<br><br><button class="btn btn-primary" onclick="nav(\'home\')">Start shopping</button></div>';return;}
  el.innerHTML=state.orders.map(o=>`
    <div class="order-card">
      <div class="order-header">
        <div>
          <div style="font-size:14px;font-weight:500">${o.id}</div>
          <div style="font-size:12px;color:var(--color-text-secondary);margin-top:2px">${o.date}</div>
        </div>
        <div style="text-align:right">
          <span class="badge badge-green">${o.status}</span>
          <div style="font-size:15px;font-weight:500;color:#1D9E75;margin-top:4px">${fmtPrice(o.total)}</div>
        </div>
      </div>
      <div class="order-items-mini">${o.items.map(i=>`<span class="order-item-mini">${i.emoji} ${i.name} ×${i.qty}</span>`).join('')}</div>
    </div>`).join('');
}

function switchTab(tab){
  document.getElementById('auth-alert').innerHTML='';
  document.getElementById('login-form').style.display=tab==='login'?'block':'none';
  document.getElementById('register-form').style.display=tab==='register'?'block':'none';
  document.getElementById('tab-login').classList.toggle('active',tab==='login');
  document.getElementById('tab-register').classList.toggle('active',tab==='register');
}

function doLogin(){
  const email=document.getElementById('login-email').value.trim();
  const pass=document.getElementById('login-pass').value;
  let users=[];try{users=JSON.parse(sessionStorage.getItem('sg_users')||'[]')}catch(e){}
  const u=users.find(x=>x.email===email&&x.pass===pass);
  if(!u){showAuthAlert('Incorrect email or password.','danger');return;}
  state.user=u;save();updateNav();nav('home');showToast(`Welcome back, ${u.fname}!`);
}

function doRegister(){
  const fname=document.getElementById('reg-fname').value.trim();
  const lname=document.getElementById('reg-lname').value.trim();
  const email=document.getElementById('reg-email').value.trim();
  const pass=document.getElementById('reg-pass').value;
  if(!fname||!lname||!email||!pass){showAuthAlert('Please fill in all fields.','danger');return;}
  if(pass.length<6){showAuthAlert('Password must be at least 6 characters.','danger');return;}
  if(!/\S+@\S+\.\S+/.test(email)){showAuthAlert('Please enter a valid email address.','danger');return;}
  let users=[];try{users=JSON.parse(sessionStorage.getItem('sg_users')||'[]')}catch(e){}
  if(users.find(x=>x.email===email)){showAuthAlert('An account with that email already exists.','danger');return;}
  const u={fname,lname,email,pass};
  users.push(u);
  sessionStorage.setItem('sg_users',JSON.stringify(users));
  state.user=u;save();updateNav();nav('home');showToast(`Account created! Welcome, ${fname}!`);
}

function doLogout(){state.user=null;save();updateNav();nav('home');showToast('Signed out.');}

function showAuthAlert(msg,type){
  document.getElementById('auth-alert').innerHTML=`<div class="alert alert-${type}"><i class="ti ti-alert-circle" aria-hidden="true"></i>${msg}</div>`;
}

updateNav();
renderGrid();
</script>
