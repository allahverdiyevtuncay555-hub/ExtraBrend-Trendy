<!doctype html>
<html lang="az">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Extra Brend — Onlayn Mağaza</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#ffffff; --muted:#9b9b9b; --accent:#111111; --card:#faf9f7;
      --maxw:1100px;
    }
    *{box-sizing:border-box}
    body{font-family:Montserrat,system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial; margin:0; background:var(--bg); color:var(--accent);}
    .container{max-width:var(--maxw); margin:32px auto; padding:0 20px}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:28px}
    .brand{font-weight:700;font-size:20px;letter-spacing:0.6px}
    .tag{font-weight:300;color:var(--muted);font-size:13px}
    .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center;margin-bottom:28px}
    .hero-left h1{font-size:34px;margin:0 0 12px}
    .hero-left p{margin:0 0 18px;color:var(--muted);line-height:1.5}
    .btn{display:inline-block;padding:12px 18px;border-radius:10px;background:#111;color:#fff;text-decoration:none;font-weight:600}
    .hero-right{background:var(--card);border-radius:12px;padding:18px;display:flex;flex-direction:column;gap:12px;align-items:center}
    .category-list{display:flex;gap:8px}
    .cat{padding:10px 12px;border-radius:10px;background:#fff;border:1px solid #eee;font-size:13px}

    /* products grid */
    .products{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-bottom:36px}
    .card{background:#fff;border-radius:12px;box-shadow:0 6px 18px rgba(16,16,16,0.04);overflow:hidden;border:1px solid #f2f2f2}
    .card img{width:100%;height:260px;object-fit:cover;display:block}
    .card-body{padding:14px}
    .product-title{font-weight:600;margin:0 0 8px;font-size:15px}
    .price{color:var(--muted);font-size:14px;margin-bottom:10px}
    .order{display:flex;gap:8px}
    .order a{flex:1;text-align:center;padding:10px;border-radius:8px;text-decoration:none;font-weight:600}
    .wh{background:#25D366;color:#fff}
    .more{background:#f5f5f5;color:var(--accent)}

    footer{padding:20px 0;border-top:1px solid #f2f2f2;color:var(--muted);display:flex;justify-content:space-between;align-items:center}
    .about{max-width:640px}

    @media(max-width:900px){
      .hero{grid-template-columns:1fr}
      .products{grid-template-columns:repeat(2,1fr)}
    }
    @media(max-width:600px){
      .products{grid-template-columns:1fr}
      .hero-right{order:2}
      header{flex-direction:column;align-items:flex-start;gap:10px}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <div class="brand">Extra Brend</div>
        <div class="tag">Dəbin və zövqün yeni ünvanı.</div>
      </div>
      <nav>
        <a class="btn" href="#products">İndi alış-verişə başla</a>
      </nav>
    </header>

    <section class="hero">
      <div class="hero-left">
        <h1>Yeni, dəbli və minimal — Extra Brend</h1>
        <p>Keyfiyyətli saatlar, qolbaqlar, çantalar və paltarlar. Minimalist dizayn, uyğun qiymətlər və sürətli əlaqə. Sifariş üçün WhatsApp ilə yazın.</p>
        <a class="btn" href="#products">Məhsullara bax</a>
      </div>

      <aside class="hero-right">
        <div style="font-weight:700">Kateqoriyalar</div>
        <div class="category-list">
          <div class="cat">Saat</div>
          <div class="cat">Qolbaq</div>
          <div class="cat">Çanta</div>
          <div class="cat">Paltar</div>
        </div>
        <div style="width:100%;margin-top:6px">
          <img src="https://via.placeholder.com/400x220?text=Extra+Brend" alt="banner" style="width:100%;border-radius:8px;">
        </div>
      </aside>
    </section>

    <main>
      <h2 id="products" style="margin:0 0 14px">Məhsullar</h2>

      <div class="products" id="productGrid">
        <!-- JS will inject products here -->
      </div>
    </main>

    <footer>
      <div class="about">
        <strong>Haqqımızda</strong>
        <p>Extra Brend — keyfiyyətli geyim və aksesuarları müasir, minimalist dizaynla təqdim edən onlayn mağazadır. Məqsədimiz — hər kəsin zövqünə uyğun, münasib qiymətli məhsulları təqdim etməkdir. Bizimlə zövqü sadə, amma fərqli yaşa.</p>
      </div>
      <div>
        <div><strong>Əlaqə</strong></div>
        <div style="margin-top:8px">Telefon: <a href="tel:+994503231705">050 323 17 05</a></div>
        <div style="margin-top:8px">WhatsApp: <a href="https://wa.me/994503231705" target="_blank">Yaz</a></div>
      </div>
    </footer>
  </div>

  <script>
    const phone = '994503231705'; // WhatsApp üçün (AZ +994)

    const products = [
      {id:1, title:'Klasik Saat', price:'45 AZN', img:'https://via.placeholder.com/600x600?text=Saat+1', desc:'Minimal və zərif klassik saat.'},
      {id:2, title:'Sport Qolbaq', price:'18 AZN', img:'https://via.placeholder.com/600x600?text=Qolbaq+1', desc:'Gündəlik istifadə üçün rahat qolbaq.'},
      {id:3, title:'Krossover Çanta', price:'60 AZN', img:'https://via.placeholder.com/600x600?text=Çanta+1', desc:'Praktik və dəbli çanta.'},
      {id:4, title:'Casual Paltar', price:'35 AZN', img:'https://via.placeholder.com/600x600?text=Paltar+1', desc:'Hər gün üçün sadə və şık paltar.'},
      {id:5, title:'Dəri Saat', price:'55 AZN', img:'https://via.placeholder.com/600x600?text=Saat+2', desc:'Dəri qayışı ilə elegant model.'},
      {id:6, title:'Zəncir Qolbaq', price:'22 AZN', img:'https://via.placeholder.com/600x600?text=Qolbaq+2', desc:'Minimal zəncirli qolbaq.'}
    ];

    const grid = document.getElementById('productGrid');

    function openWhatsApp(product){
      const text = encodeURIComponent(`Salam Extra Brend! Mən "+product.title+` +` haqqında sifariş vermək istəyirəm. Məhsul ID: `+product.id+` Qiymət: `+product.price+`. Zəhmət olmasa çatdırılma və ödəniş məlumatı göndərin.`);
      const url = `https://wa.me/${phone}?text=${text}`;
      window.open(url, '_blank');
    }

    products.forEach(p=>{
      const el = document.createElement('div'); el.className='card';
      el.innerHTML = `
        <img src="${p.img}" alt="${p.title}">
        <div class="card-body">
          <h3 class="product-title">${p.title}</h3>
          <div class="price">${p.price}</div>
          <div style="color:var(--muted);font-size:13px;margin-bottom:10px">${p.desc}</div>
          <div class="order">
            <a class="wh" href="https://wa.me/${phone}?text=${encodeURIComponent('Salam! Mən '+p.title+' sifariş etmək istəyirəm.')}" target="_blank">WhatsApp ilə sifariş</a>
            <a class="more" href="#" onclick="alert('Məhsul haqqında əlavə məlumat: ${p.desc}');return false;">Ətraflı</a>
          </div>
        </div>
      `;
      grid.appendChild(el);
    });
  </script>
</body>
</html>
