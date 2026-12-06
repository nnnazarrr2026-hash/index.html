<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#fffaf7" />
  <meta name="description" content="FLOW LOVE — авторские букеты и доставка цветов. Закажите букет или напишите нам." />
  <title>FLOW LOVE — цветы с любовью</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root{--ink:#27231f;--muted:#77716b;--cream:#fffaf6;--rose:#e953a4;--rose-dark:#d63e91;--pale:#fce8f2;--green:#57765f;--line:#eee5df;--serif:'Playfair Display',Georgia,serif;--sans:'DM Sans',Arial,sans-serif;--shadow:0 16px 42px #392a2517}
    *{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:82px}body{margin:0;background:var(--cream);color:var(--ink);font-family:var(--sans);line-height:1.55}button,input,textarea,select{font:inherit}button{cursor:pointer}a{color:inherit;text-decoration:none}img{display:block;width:100%;object-fit:cover}.wrap{width:min(1160px,calc(100% - 44px));margin:auto}
    .notice{background:#30483a;color:white;text-align:center;padding:9px 14px;font-size:12px}.notice b{color:#ffd2e7}.notice a{text-decoration:underline;text-underline-offset:3px;margin-left:5px}
    header{position:sticky;top:0;z-index:20;background:#fffaf6ed;backdrop-filter:blur(14px);border-bottom:1px solid #24201c0c}.nav{height:72px;display:flex;align-items:center;justify-content:space-between;gap:20px}.brand{display:flex;align-items:center;gap:9px;font-weight:800;font-size:20px;letter-spacing:.03em}.brand-mark{width:34px;height:34px;display:grid;place-items:center;background:var(--pale);color:var(--rose);border-radius:50%;font-size:18px}.nav-links{display:flex;gap:26px;font-size:13px;color:#625b55}.nav-links a:hover{color:var(--rose)}.actions{display:flex;align-items:center;gap:11px}.city-select{border:1px solid #e8dfd9;border-radius:22px;background:#fffdfb;padding:9px 28px 9px 12px;color:#514b46;font-size:12px;max-width:160px}.phone-link{font-size:13px;font-weight:700;white-space:nowrap}.cart-button{border:0;border-radius:24px;padding:10px 13px;background:var(--ink);color:#fff;font-size:12px;font-weight:700;display:flex;gap:8px;align-items:center}.cart-count{display:grid;place-items:center;min-width:19px;height:19px;background:white;color:var(--ink);border-radius:50%;font-size:10px}
    .hero{padding:27px 0 42px}.hero-panel{min-height:475px;display:grid;grid-template-columns:1fr 1.04fr;background:#f2e9df;overflow:hidden;border-radius:5px}.hero-copy{padding:56px 9% 48px;display:flex;align-items:flex-start;justify-content:center;flex-direction:column}.eyebrow{font-size:10px;letter-spacing:.17em;text-transform:uppercase;font-weight:700;color:var(--rose-dark)}h1,.section-title,.feature-title{font-family:var(--serif);font-weight:600;letter-spacing:-.04em}.hero h1{font-size:clamp(42px,5vw,65px);line-height:1.07;margin:17px 0;max-width:500px}.hero-copy p{max-width:420px;color:#6b625b;font-size:14px;line-height:1.75;margin:0 0 24px}.button-primary{display:inline-flex;align-items:center;justify-content:center;gap:10px;background:var(--rose);color:white;border:0;border-radius:3px;padding:14px 21px;font-weight:700;font-size:13px;transition:.2s}.button-primary:hover{background:var(--rose-dark);transform:translateY(-2px)}.hero-points{display:flex;gap:16px;flex-wrap:wrap;margin-top:18px;color:#615a54;font-size:11px}.hero-points b{color:var(--green);margin-right:5px}.hero-image{position:relative;min-height:400px}.hero-image img{position:absolute;inset:0;height:100%}.image-note{position:absolute;right:20px;bottom:20px;padding:11px 15px;background:#fffefaed;box-shadow:var(--shadow);font:italic 14px var(--serif)}
    .perks{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;padding:0 0 46px;border-bottom:1px solid var(--line)}.perk{display:flex;align-items:center;justify-content:center;gap:11px}.perk-icon{width:37px;height:37px;border:1px solid #ead8cf;border-radius:50%;display:grid;place-items:center;color:var(--rose)}.perk strong{display:block;font-size:12px}.perk small{display:block;color:var(--muted);font-size:11px;margin-top:2px}
    .catalog{padding:58px 0 70px}.section-head{display:flex;align-items:end;justify-content:space-between;gap:20px;margin-bottom:20px}.section-title{font-size:clamp(34px,4vw,46px);line-height:1.1;margin:8px 0 0}.section-head p{max-width:400px;color:var(--muted);font-size:13px;margin:0}.filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:22px}.filter{border:1px solid #e4d9d2;background:transparent;color:#625b55;border-radius:22px;padding:8px 14px;font-size:12px}.filter.active,.filter:hover{background:var(--ink);border-color:var(--ink);color:white}.products{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:18px}.product{background:white;overflow:hidden;transition:.22s;display:flex;flex-direction:column}.product:hover{transform:translateY(-4px);box-shadow:var(--shadow)}.product-image{height:270px;position:relative;background:#f5ece6}.product-image img{height:100%;transition:transform .45s}.product:hover img{transform:scale(1.04)}.tag{position:absolute;left:11px;top:11px;background:#fffefaed;color:var(--rose-dark);padding:5px 8px;border-radius:5px;font-size:10px;text-transform:uppercase;letter-spacing:.07em}.favorite{position:absolute;right:11px;top:11px;width:34px;height:34px;border:0;border-radius:50%;background:#fff;color:var(--rose);font-size:18px;display:grid;place-items:center;cursor:pointer}.product-info{padding:14px;display:flex;flex-direction:column;flex-grow:1}.product-meta{display:flex;justify-content:space-between;color:#817a73;font-size:11px}.available{color:#548267}.rating{color:#bf8b35}.product h3{font:600 17px/1.25 var(--serif);margin:11px 0 6px}.desc{font-size:11px;color:#847c75;margin:0 0 13px;flex-grow:1}.price-row{display:flex;align-items:baseline;gap:8px;margin-top:auto}.price{font-weight:700;font-size:15px}.old-price{font-size:11px;color:#aaa;text-decoration:line-through}.add-button{width:100%;margin-top:13px;border:1px solid var(--ink);background:transparent;padding:10px;font-size:11px;font-weight:700;transition:.2s}.add-button:hover{background:var(--ink);color:white}
    .story{padding:0 0 68px}.story-panel{display:grid;grid-template-columns:1fr 1fr;background:#f1e9e3;min-height:340px}.story-image img{height:100%;min-height:340px}.story-copy{padding:45px 11%;display:flex;flex-direction:column;justify-content:center;align-items:flex-start}.story-title{font:600 35px/1.16 var(--serif);letter-spacing:-.03em;margin:10px 0}.story-copy p{font-size:13px;line-height:1.8;color:#69615b;margin:0 0 19px}.text-link{font-size:12px;color:var(--rose-dark);font-weight:700;border-bottom:1px solid #efb4d2;padding-bottom:4px}
    .contact-section{background:#30483a;color:#fff;text-align:center;padding:48px 0}.contact-section h2{font:600 34px var(--serif);margin:8px 0}.contact-section p{color:#dbe3da;font-size:13px;margin:0 auto 20px;max-width:540px}.contact-ways{display:flex;justify-content:center;gap:10px;flex-wrap:wrap}.contact-way{background:white;color:#26382d;border-radius:3px;padding:12px 18px;font-size:12px;font-weight:700}.contact-way:hover{background:#fce5f2;color:var(--rose-dark)}.contact-details{padding:43px 0;background:#f7f0eb}.contact-grid{display:grid;grid-template-columns:1.2fr 1fr 1fr;gap:25px}.contact-grid h2{font:600 28px var(--serif);margin:6px 0}.contact-grid p{font-size:12px;color:#655e58;margin:6px 0}.label{font-size:9px;color:var(--rose-dark);letter-spacing:.14em;text-transform:uppercase}.footer{background:#26382d;color:#d0d5cd;padding:15px 0;font-size:12px}.footer-inner{display:flex;justify-content:space-between;gap:12px}
    .chat-float{position:fixed;right:22px;bottom:20px;z-index:30;background:#fff;border-radius:30px;padding:8px 14px 8px 8px;display:flex;align-items:center;gap:10px;box-shadow:0 12px 32px #32252424}.chat-float a{width:48px;height:48px;border-radius:50%;display:grid;place-items:center;color:#fff;background:#2dbb69;font-size:21px}.chat-label{font-size:11px;font-weight:700}.chat-label small{display:block;color:var(--muted);font-weight:400}
    .overlay{display:none;position:fixed;inset:0;z-index:50;background:#17141077;justify-content:flex-end}.overlay.open{display:flex}.drawer{background:#fffdfa;width:min(430px,100%);height:100%;padding:23px;display:flex;flex-direction:column}.drawer-head{display:flex;align-items:center;justify-content:space-between;padding-bottom:15px;border-bottom:1px solid var(--line)}.drawer h2{font:600 26px var(--serif);margin:0}.close{border:0;background:none;font-size:26px}.cart-items{overflow:auto;flex:1}.empty{text-align:center;padding:55px 10px;color:var(--muted);font-size:13px}.cart-row{display:grid;grid-template-columns:65px 1fr auto;gap:11px;align-items:center;border-bottom:1px solid var(--line);padding:14px 0}.cart-row img{width:65px;height:72px}.cart-row h3{font:600 14px var(--serif);margin:0}.cart-row small{color:var(--muted);font-size:11px}.quantity{display:flex;align-items:center;gap:8px;margin-top:7px}.quantity button{width:22px;height:22px;background:#fff;border:1px solid var(--line);border-radius:50%}.remove{display:block;border:0;background:none;color:#a1768e;padding:3px 0 0;text-decoration:underline;font-size:11px}.drawer-bottom{border-top:1px solid var(--line);padding-top:15px}.total{display:flex;justify-content:space-between;font-weight:700;margin-bottom:12px}.checkout{width:100%}.toast{position:fixed;z-index:60;bottom:86px;left:50%;transform:translate(-50%,12px);opacity:0;pointer-events:none;background:#273a2d;color:white;padding:10px 16px;border-radius:5px;font-size:13px;transition:.2s}.toast.show{opacity:1;transform:translate(-50%,0)}
    @media(max-width:850px){.products{grid-template-columns:repeat(2,minmax(0,1fr))}.product-image{height:310px}.hero-panel{grid-template-columns:1fr}.story-panel{grid-template-columns:1fr}.story-image img{max-height:350px}.contact-grid{grid-template-columns:1fr 1fr}.contact-grid>div:first-child{grid-column:1/-1}.nav-links{gap:15px}}
    @media(max-width:600px){.wrap{width:calc(100% - 32px)}.notice{font-size:11px}.nav{height:64px}.nav-links{display:none}.brand{font-size:18px}.phone-link{font-size:11px}.cart-button{padding:9px 10px}.cart-button .cart-label{display:none}.hero{padding:17px 0 30px}.hero-copy{padding:32px 22px 27px}.hero h1{font-size:41px}.hero-copy p{font-size:13px}.hero-image{min-height:270px}.hero-points{gap:10px}.perks{grid-template-columns:1fr;gap:13px;padding:7px 0 32px}.perk{justify-content:flex-start}.catalog{padding:44px 0}.section-head{display:block}.section-head p{margin-top:10px}.products{gap:12px}.product-image{height:220px}.product-info{padding:11px}.product h3{font-size:15px}.desc{font-size:11px}.story{padding-bottom:42px}.story-copy{padding:30px 22px}.story-title{font-size:30px}.contact-section{padding:40px 10px}.contact-section h2{font-size:29px}.contact-grid{grid-template-columns:1fr;gap:16px}.contact-grid>div:first-child{grid-column:auto}.footer-inner{display:block;text-align:center}.footer-inner span{display:block;margin:4px}.chat-float{right:12px;bottom:12px}.chat-label{display:none}}
  </style>
</head>
<body>
  <div class="notice">Доставляем цветы в выбранном городе · <b>поможем подобрать букет</b> <a href="#contact">Написать нам</a></div>
  <header>
    <div class="wrap nav">
      <a class="brand" href="#home"><span class="brand-mark">✿</span><span>FLOW LOVE</span></a>
      <nav class="nav-links" aria-label="Навигация"><a href="#catalog">Букеты</a><a href="#about">О нас</a><a href="#contact">Связаться</a></nav>
      <div class="actions">
        <select class="city-select" id="citySelect" aria-label="Выберите город">
          <option value="Пятигорск">Пятигорск</option>
          <option value="Ессентуки" selected>Ессентуки</option>
          <option value="Краснодар">Краснодар</option>
          <option value="Москва">Москва</option>
        </select>
        <a class="phone-link" href="tel:+79283778851">+7 (928) 377-88-51</a>
        <button class="cart-button" id="openCart"><span>♡</span><span class="cart-label">Корзина</span><span class="cart-count" id="cartCount">0</span></button>
      </div>
    </div>
  </header>
  <main id="home">
    <section class="hero"><div class="wrap hero-panel"><div class="hero-copy"><span class="eyebrow">Цветочная студия · <span id="heroCity">Ессентуки</span></span><h1>Пусть цветы скажут главное</h1><p>Авторские букеты, свежие цветы и заботливая доставка. Мы поможем выбрать тот самый букет для важного момента — или просто так.</p><a class="button-primary" href="#catalog">Выбрать букет <span>→</span></a><div class="hero-points"><span><b>✦</b> Свежие цветы</span><span><b>♡</b> Открытка в подарок</span><span><b>✓</b> Быстрая связь</span></div></div><div class="hero-image"><img src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=1400&q=85" alt="Яркий букет свежих цветов" fetchpriority="high" decoding="async"><div class="image-note">Красота — в каждом лепестке</div></div></div></section>
    <section class="wrap perks"><div class="perk"><span class="perk-icon">✿</span><div><strong>Свежесть каждый день</strong><small>Бережно выбираем цветы</small></div></div><div class="perk"><span class="perk-icon">♡</span><div><strong>Подбор под ваш повод</strong><small>И поможем уложиться в бюджет</small></div></div><div class="perk"><span class="perk-icon">✉</span><div><strong>Мы на связи</strong><small>Задайте вопрос удобным способом</small></div></div></section>
    <section class="catalog" id="catalog"><div class="wrap"><div class="section-head"><div><span class="eyebrow">Выберите настроение</span><h2 class="section-title">Букеты, которые хочется дарить</h2></div><p>Собираем вручную, красиво упаковываем и помогаем отправить ваши чувства — даже если вы далеко.</p></div><div class="filters" id="filters"><button class="filter active" data-category="all">Все букеты</button><button class="filter" data-category="розы">Розы</button><button class="filter" data-category="сезонные">Сезонные</button><button class="filter" data-category="авторские">Авторские</button></div><div class="products" id="products"></div></div></section>
    <section class="story" id="about"><div class="wrap story-panel"><div class="story-image"><img src="https://images.unsplash.com/photo-1526047932273-341f2a7631f9?auto=format&fit=crop&w=1100&q=85" alt="Флористический букет в нежной упаковке" decoding="async"></div><div class="story-copy"><span class="eyebrow">FLOW LOVE</span><h2 class="story-title">Поможем подобрать букет, который попадёт в сердце</h2><p>Не знаете, какие цветы выбрать? Напишите нам: расскажите о поводе, любимых цветах и бюджете. Флорист предложит варианты и ответит на ваши вопросы.</p><a class="text-link" href="#contact">Обсудить букет с флористом →</a></div></div></section>
    <section class="contact-section" id="contact"><div class="wrap"><span class="eyebrow" style="color:#ffd2e7">Связаться с нами</span><h2>Мы готовы помочь с выбором</h2><p>Позвоните или напишите в WhatsApp. Нажатие на кнопку откроет чат с уже подготовленным сообщением — вам останется отправить его.</p><div class="contact-ways"><a class="contact-way" href="tel:+79283778851">Позвонить: +7 (928) 377-88-51</a><a class="contact-way" href="https://wa.me/79283778851" target="_blank" rel="noopener noreferrer">Написать в WhatsApp</a><a class="contact-way" href="https://t.me/FLOWLOVE_studio" target="_blank" rel="noopener noreferrer">Написать в Telegram</a></div></div></section>
    <section class="contact-details"><div class="wrap contact-grid"><div><span class="label">FLOW LOVE</span><h2>Заказ и консультация</h2><p>Выберите город в шапке сайта и свяжитесь с нами удобным способом.</p></div><div><span class="label">Телефон и WhatsApp</span><p><a href="tel:+79283778851">+7 (928) 377-88-51</a></p><p><a href="https://wa.me/79283778851" target="_blank" rel="noopener noreferrer">Открыть WhatsApp</a></p></div><div><span class="label">Города</span><p>Пятигорск · Ессентуки</p><p>Краснодар · Москва</p></div></div></section>
  </main>
  <footer class="footer"><div class="wrap footer-inner"><span>© 2026 FLOW LOVE</span><span>Цветы для ваших важных моментов</span></div></footer>
  <div class="chat-float"><a href="https://wa.me/79283778851" target="_blank" rel="noopener noreferrer" aria-label="Написать в WhatsApp">✉</a><span class="chat-label"><small>Есть вопрос?</small>Напишите нам</span></div>
  <div class="overlay" id="cartOverlay" role="dialog" aria-modal="true" aria-labelledby="cartHeading"><aside class="drawer"><div class="drawer-head"><h2 id="cartHeading">Ваша корзина</h2><button class="close" id="closeCart" aria-label="Закрыть корзину">×</button></div><div class="cart-items" id="cartItems"></div><div class="drawer-bottom"><div class="total"><span>Итого</span><span id="cartTotal">0 ₽</span></div><button class="button-primary checkout" id="checkout">Заказать в WhatsApp →</button></div></aside></div>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <script>
    const CONTACT_PHONE='79283778851';
    const products=[
      {id:13,name:'Букет из гортензии, пионовидных роз и дельфиниума',desc:'Гортензия, пионовидные розы, дельфиниум и эвкалипт',price:1390,old:0,category:'авторские',tag:'Авторский',rating:'5.0',image:'./GEM_PHOTO_517F8764-F133-4CBE-9A9B-A83F71F1FE05_L0_001_recent_photo_6E5B91DB-4E06-46BC-A073-7AA976332854.jpg'},
      {id:12,name:'Букет сердце роз 21 шт',desc:'21 красная роза в форме сердца · праздничная упаковка',price:5790,old:0,category:'розы',tag:'Для неё',rating:'5.0',image:'./IMG_0582.jpeg'},
      {id:11,name:'Букет с розами нежность 15 шт',desc:'15 нежных роз · стильная упаковка и лента',price:4570,old:0,category:'розы',tag:'Нежность',rating:'5.0',image:'./GEM_PHOTO_0DF5A5BE-03E0-4B98-A04E-90A2349304C0_L0_001_recent_photo_F91AE3F9-8328-439F-B462-4C64BED12550.jpg'},
      {id:10,name:'Букет из 25 красных роз',desc:'25 свежих красных роз · стильная упаковка и лента',price:6000,old:0,category:'розы',tag:'Хит продаж',rating:'5.0',image:'./IMG_0579.jpeg'},
      {id:9,name:'15 белых роз премиум эквадор',desc:'15 отборных белых роз · лента',price:7300,old:0,category:'розы',tag:'Премиум',rating:'5.0',image:'./IMG_0578.jpeg'},
      {id:1,name:'Красное признание',desc:'11 красных роз · крафт-упаковка',price:3190,old:4200,category:'розы',tag:'Хит продаж',rating:'4.9',image:'https://images.unsplash.com/photo-1518895949257-7621c3c786d7?auto=format&fit=crop&w=900&q=85'},
      {id:2,name:'Нежный вечер',desc:'Розы, эустома и сезонная зелень',price:2790,old:0,category:'авторские',tag:'Любимый выбор',rating:'5.0',image:'https://images.unsplash.com/photo-1526047932273-341f2a7631f9?auto=format&fit=crop&w=900&q=85'},
      {id:3,name:'Белое облако',desc:'9 белых роз · натуральная упаковка',price:2290,old:0,category:'розы',tag:'Свежая поставка',rating:'4.8',image:'https://images.unsplash.com/photo-1563241527-3004b7be0ffd?auto=format&fit=crop&w=900&q=85'},
      {id:4,name:'Солнечный день',desc:'Яркие сезонные цветы',price:2490,old:0,category:'сезонные',tag:'Сезонный',rating:'4.9',image:'https://images.unsplash.com/photo-1462275646964-a0e3386b89fa?auto=format&fit=crop&w=900&q=85'},
      {id:5,name:'Розовый шёлк',desc:'Пионовидные розы · нежная лента',price:3890,old:4500,category:'розы',tag:'Премиум',rating:'4.9',image:'https://images.unsplash.com/photo-1561181286-d3fee7d55364?auto=format&fit=crop&w=900&q=85'},
      {id:6,name:'Полевой роман',desc:'Сезонный микс с ароматной зеленью',price:2690,old:0,category:'сезонные',tag:'Авторский',rating:'4.8',image:'https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=900&q=85'},
      {id:7,name:'Тёплые чувства',desc:'Розы и цветы в пастельных тонах',price:3490,old:0,category:'авторские',tag:'Для неё',rating:'5.0',image:'https://images.unsplash.com/photo-1487530811176-3780de880c2d?auto=format&fit=crop&w=900&q=85'},
      {id:8,name:'Большое счастье',desc:'Пышный букет для особенного дня',price:5490,old:0,category:'авторские',tag:'Особенный',rating:'5.0',image:'https://images.unsplash.com/photo-1508610048659-a06b669e3321?auto=format&fit=crop&w=900&q=85'}
    ];
    const money=n=>new Intl.NumberFormat('ru-RU').format(n)+' ₽';
    const productsNode=document.getElementById('products'),overlay=document.getElementById('cartOverlay'),cartItemsNode=document.getElementById('cartItems');
    let cart={},favorites=[];
    try{cart=JSON.parse(localStorage.getItem('flowlove-cart')||'{}')||{}}catch{cart={}}
    try{favorites=JSON.parse(localStorage.getItem('flowlove-fav')||'[]')||[]}catch{favorites=[]}
    let toastTimeout=null;
    function showToast(text){
      const el=document.getElementById('toast');
      if(toastTimeout)clearTimeout(toastTimeout);
      el.textContent=text;el.classList.add('show');
      toastTimeout=setTimeout(()=>el.classList.remove('show'),2200);
    }
    function renderProducts(category='all'){
      const list=category==='all'?products:products.filter(p=>p.category===category);
      productsNode.innerHTML=list.map(p=>{
        const isFav=favorites.includes(p.id);
        return `<article class="product"><div class="product-image"><img src="${p.image}" alt="Букет «${p.name}»" decoding="async"><span class="tag">${p.tag}</span><button class="favorite" data-id="${p.id}" aria-label="Добавить в избранное" style="color:${isFav?'#d63e91':''}">${isFav?'♥':'♡'}</button></div><div class="product-info"><div class="product-meta"><span class="available">✓ В наличии</span><span class="rating">★ ${p.rating}</span></div><h3>${p.name}</h3><p class="desc">${p.desc}</p><div class="price-row"><span class="price">${money(p.price)}</span>${p.old?`<span class="old-price">${money(p.old)}</span>`:''}</div><button class="add-button" data-add="${p.id}">Добавить в корзину</button></div></article>`;
      }).join('');
    }
    function renderCart(){
      document.getElementById('cartCount').textContent=Object.values(cart).reduce((a,b)=>a+b,0);
      const entries=Object.entries(cart).filter(([,q])=>q>0);
      if(!entries.length){cartItemsNode.innerHTML='<div class="empty">Корзина пока пуста.<br>Выберите букет — поможем оформить заказ.</div>';document.getElementById('cartTotal').textContent=money(0);return}
      let total=0;
      cartItemsNode.innerHTML=entries.map(([id,q])=>{
        const p=products.find(x=>x.id===Number(id));
        if(!p)return '';
        total+=p.price*q;
        return `<div class="cart-row"><img src="${p.image}" alt="" decoding="async"><div><h3>${p.name}</h3><small>${money(p.price)} за букет</small><div class="quantity"><button data-qty="${id}" data-delta="-1" aria-label="Уменьшить">−</button><span>${q}</span><button data-qty="${id}" data-delta="1" aria-label="Увеличить">+</button></div><button class="remove" data-remove="${id}">Убрать</button></div><strong>${money(p.price*q)}</strong></div>`;
      }).join('');
      document.getElementById('cartTotal').textContent=money(total);
    }
    function saveCart(){localStorage.setItem('flowlove-cart',JSON.stringify(cart));renderCart()}
    function saveFav(){localStorage.setItem('flowlove-fav',JSON.stringify(favorites));}
    document.getElementById('citySelect').addEventListener('change',e=>{localStorage.setItem('flowlove-city',e.target.value);document.getElementById('heroCity').textContent=e.target.value;showToast('Город доставки: '+e.target.value)});
    const savedCity=localStorage.getItem('flowlove-city');if(savedCity&&[...document.getElementById('citySelect').options].some(o=>o.value===savedCity)){document.getElementById('citySelect').value=savedCity;document.getElementById('heroCity').textContent=savedCity}
    document.getElementById('filters').addEventListener('click',e=>{const b=e.target.closest('[data-category]');if(!b)return;document.querySelectorAll('.filter').forEach(x=>x.classList.toggle('active',x===b));renderProducts(b.dataset.category)});
    productsNode.addEventListener('click',e=>{
      const add=e.target.closest('[data-add]'),fav=e.target.closest('.favorite');
      if(add){const id=add.dataset.add;cart[id]=(cart[id]||0)+1;saveCart();showToast('Добавили букет в корзину');return}
      if(fav){
        const id=Number(fav.dataset.id);
        const idx=favorites.indexOf(id);
        if(idx>-1){favorites.splice(idx,1);fav.textContent='♡';fav.style.color='';}else{favorites.push(id);fav.textContent='♥';fav.style.color='#d63e91';}
        saveFav();
      }
    });
    cartItemsNode.addEventListener('click',e=>{const step=e.target.closest('[data-qty]'),remove=e.target.closest('[data-remove]');if(step){const id=step.dataset.qty;cart[id]=(cart[id]||0)+Number(step.dataset.delta);if(cart[id]<=0)delete cart[id];saveCart()}if(remove){delete cart[remove.dataset.remove];saveCart()}});
    document.getElementById('openCart').addEventListener('click',()=>{overlay.classList.add('open');document.body.style.overflow='hidden';renderCart()});
    function closeCart(){overlay.classList.remove('open');document.body.style.overflow=''}
    document.getElementById('closeCart').addEventListener('click',closeCart);overlay.addEventListener('click',e=>{if(e.target===overlay)closeCart()});document.addEventListener('keydown',e=>{if(e.key==='Escape')closeCart()});
    document.getElementById('checkout').addEventListener('click',()=>{
      const entries=Object.entries(cart).filter(([,q])=>q>0);
      if(!entries.length){showToast('Сначала добавьте букет в корзину');return}
      const city=document.getElementById('citySelect').value;
      let total=0;
      const lines=entries.map(([id,q])=>{const p=products.find(x=>x.id===Number(id));if(!p)return null;total+=p.price*q;return `${p.name} — ${q} шт., ${money(p.price*q)}`}).filter(Boolean);
      const msg=`Здравствуйте! Хочу заказать в FLOW LOVE:\n${lines.join('\n')}\nИтого: ${money(total)}\nГород: ${city}`;window.open(`https://wa.me/${CONTACT_PHONE}?text=${encodeURIComponent(msg)}`,'_blank','noopener noreferrer');
    });
    renderProducts();renderCart();
  </script>
</body>
</html>
