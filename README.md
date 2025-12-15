<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>متجري الإلكتروني</title>
  <style>
    body{font-family:Arial, sans-serif;margin:0;background:#f5f5f5}
    header{background:#000;color:#fff;padding:15px;text-align:center}
    .container{max-width:1100px;margin:auto;padding:20px}
    .products{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:20px}
    .card{background:#fff;border-radius:10px;padding:15px;box-shadow:0 2px 5px rgba(0,0,0,.1)}
    .card img{width:100%;border-radius:10px}
    .card h3{margin:10px 0;font-size:18px}
    .price{color:green;font-weight:bold}
    button{background:#000;color:#fff;border:none;padding:10px;width:100%;border-radius:5px;cursor:pointer}
    footer{background:#222;color:#fff;text-align:center;padding:10px;margin-top:30px}
  </style>
</head>
<body>
  <header>
    <img src="/mnt/data/medea (1).png" alt="Medea Store" style="max-width:140px;display:block;margin:0 auto 10px" />
    <h1>🛒 Medea Store</h1>
    <p>الدفع عند الاستلام – توصيل لجميع الولايات</p>
  </header>

  <div class="container">
    <h2>المنتجات</h2>
    <div class="products">
      <div class="card">
        <img src="https://via.placeholder.com/300" />
        <h3>منتج 1</h3>
        <p class="price">3500 دج</p>
        <a href="https://wa.me/213783816012" target="_blank"><button>اطلب عبر واتساب</button></a>
      </div>
      <div class="card">
        <img src="https://via.placeholder.com/300" />
        <h3>منتج 2</h3>
        <p class="price">4200 دج</p>
        <a href="https://wa.me/213783816012" target="_blank"><button>اطلب عبر واتساب</button></a>
      </div>
      <div class="card">
        <img src="https://via.placeholder.com/300" />
        <h3>منتج 3</h3>
        <p class="price">5100 دج</p>
        <a href="https://wa.me/213783816012" target="_blank"><button>اطلب عبر واتساب</button></a>
      </div>
    </div>
  </div>

  <footer>
    <p>© 2025 جميع الحقوق محفوظة</p>
  </footer>
</body>
</html>
