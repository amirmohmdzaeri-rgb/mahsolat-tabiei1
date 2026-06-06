<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>فروشگاه محصولات طبیعی</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:tahoma,sans-serif;
}

body{
    background:#f9f6ef;
    color:#333;
}

header{
    background:#2e7d32;
    color:white;
    padding:20px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    font-size:28px;
    font-weight:bold;
}

nav a{
    color:white;
    text-decoration:none;
    margin-right:20px;
}

.hero{
    background:linear-gradient(rgba(0,0,0,.4),rgba(0,0,0,.4)),
    url('https://images.unsplash.com/photo-1471193945509-9ad0617afabf');
    background-size:cover;
    background-position:center;
    height:500px;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    color:white;
    text-align:center;
}

.hero h1{
    font-size:48px;
    margin-bottom:15px;
}

.hero p{
    font-size:20px;
    margin-bottom:25px;
}

.btn{
    background:#c62828;
    color:white;
    padding:12px 30px;
    text-decoration:none;
    border-radius:8px;
}

.section-title{
    text-align:center;
    margin:50px 0 30px;
    color:#2e7d32;
    font-size:34px;
}

.products{
    width:90%;
    margin:auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:25px;
    padding-bottom:50px;
}

.card{
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 5px 15px rgba(0,0,0,.1);
    transition:.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card-content{
    padding:20px;
    text-align:center;
}

.card h3{
    color:#2e7d32;
    margin-bottom:10px;
}

.price{
    color:#c62828;
    font-size:20px;
    margin:15px 0;
    font-weight:bold;
}

.buy-btn{
    background:#2e7d32;
    color:white;
    border:none;
    padding:10px 25px;
    border-radius:6px;
    cursor:pointer;
}

.about{
    background:white;
    padding:60px 10%;
    text-align:center;
}

footer{
    background:#2e7d32;
    color:white;
    text-align:center;
    padding:20px;
}
</style>
</head>

<body>

<header>
    <div class="logo">🌿 محصولات طبیعی</div>

    <nav>
        <a href="#">خانه</a>
        <a href="#">محصولات</a>
        <a href="#">درباره ما</a>
        <a href="#">تماس با ما</a>
    </nav>
</header>

<section class="hero">
    <h1>طعم سلامتی از دل طبیعت</h1>
    <p>عرضه بهترین عسل طبیعی، عرقیجات گیاهی و آب انار تازه</p>
    <a href="#" class="btn">مشاهده محصولات</a>
</section>

<h2 class="section-title">محصولات ویژه</h2>

<section class="products">

<div class="card">
<img src="https://images.unsplash.com/photo-1587049352851-8d4e89133924" alt="">
<div class="card-content">
<h3>عسل طبیعی</h3>
<p>عسل خالص و ارگانیک از بهترین مناطق</p>
<div class="price">۳۵۰,۰۰۰ تومان</div>
<button class="buy-btn">خرید محصول</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1615485291234-9fbc5b0980c9" alt="">
<div class="card-content">
<h3>عرقیجات گیاهی</h3>
<p>نعناع، کاسنی، بیدمشک و بهارنارنج</p>
<div class="price">۹۰,۰۰۰ تومان</div>
<button class="buy-btn">خرید محصول</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1600271886742-f049cd5bba3f" alt="">
<div class="card-content">
<h3>آب انار طبیعی</h3>
<p>تازه و بدون مواد نگهدارنده</p>
<div class="price">۱۲۰,۰۰۰ تومان</div>
<button class="buy-btn">خرید محصول</button>
</div>
</div>

</section>

<section class="about">
<h2>درباره ما</h2>
<br>
<p>
ما با هدف عرضه محصولات سالم و طبیعی فعالیت می‌کنیم.
تمامی محصولات ما با کیفیت بالا و از منابع معتبر تهیه می‌شوند.
</p>
</section>

<footer>
© 2026 تمامی حقوق برای فروشگاه محصولات طبیعی محفوظ است.
</footer>

</body>
</html>
