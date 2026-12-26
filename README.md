
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>توب ناجي ماركت | كافة المواد الغذائية</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Tahoma, Arial, sans-serif;
    background: #f5f7f5;
    color: #222;
}

header {
    background: #137b43;
    color: white;
    text-align: center;
    padding: 25px 15px;
}

.logo {
    width: 140px;
    height: 140px;
    object-fit: contain;
    border-radius: 50%;
    background: white;
}

header h1 {
    margin-top: 12px;
    font-size: 30px;
}

header p {
    margin-top: 8px;
}

.facebook {
    display: inline-block;
    margin-top: 15px;
    color: white;
    text-decoration: none;
}

.banner {
    display: flex;
    gap: 12px;
    overflow-x: auto;
    padding: 20px;
    background: white;
}

.banner img {
    width: 130px;
    height: 100px;
    object-fit: cover;
    border-radius: 12px;
}

main {
    max-width: 1100px;
    margin: auto;
    padding: 25px 15px;
}

main h2 {
    text-align: center;
    color: #137b43;
    margin-bottom: 25px;
    font-size: 28px;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 22px;
}

.product {
    background: white;
    border-radius: 15px;
    overflow: hidden;
    text-align: center;
    box-shadow: 0 3px 12px #00000012;
    transition: 0.3s;
}

.product:hover {
    transform: translateY(-5px);
}

.product img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.product h3 {
    color: #137b43;
    margin: 15px 5px 8px;
}

.product p {
    color: #666;
    margin: 10px;
}

.price {
    color: #e58b16;
    font-size: 21px;
    font-weight: bold;
    margin: 15px;
}

footer {
    background: #183c2b;
    color: white;
    text-align: center;
    padding: 30px 15px;
    margin-top: 35px;
}

footer a {
    color: #8df0ad;
    text-decoration: none;
    display: inline-block;
    margin: 10px;
}

.whatsapp {
    position: fixed;
    bottom: 20px;
    left: 20px;
    background: #20b95b;
    color: white;
    padding: 14px 20px;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
    box-shadow: 0 3px 12px #0003;
}

@media(max-width: 500px) {
    header h1 {
        font-size: 24px;
    }

    .products {
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
    }

    .product img {
        height: 140px;
    }

    .product h3 {
        font-size: 16px;
    }
}
</style>
</head>

<body>

<header>
    <img src="img/logo.jpg" class="logo"
         alt="شعار توب ناجي ماركت">

    <h1>توب ناجي ماركت</h1>
    <p>كافة المواد الغذائية بأفضل الأسعار</p>

    <a class="facebook"
       href="https://www.facebook.com/share/1Fe9QUeLrA/">
       صفحتنا على فيسبوك
    </a>
</header>

<div class="banner">
    <img src="img/pineapple.jpg" alt="جيلي أناناس">
    <img src="img/argentine.jpg" alt="سمك أرجنتيني">
    <img src="img/cola.jpg" alt="جيلي كولا">
    <img src="img/fillet.jpg" alt="سمك فيليه">
    <img src="img/lips.jpg" alt="جيلي شفايف">
</div>

<main>
    <h2>كل الأصناف</h2>

    <div class="products">

        <div class="product">
            <img src="img/pineapple.jpg" alt="جيلي أناناس">
            <h3>جيلي أناناس</h3>
            <p>طرية بشكل أناناس</p>
            <div class="price">1$</div>
        </div>

        <div class="product">
            <img src="img/cola.jpg" alt="جيلي كولا">
            <h3>جيلي كولا</h3>
            <p>طرية بشكل قنينة</p>
            <div class="price">1$</div>
        </div>

        <div class="product">
            <img src="img/lips.jpg" alt="جيلي شفايف">
            <h3>جيلي شفايف</h3>
            <p>طرية حمراء</p>
            <div class="price">1$</div>
        </div>

        <div class="product">
            <img src="img/argentine.jpg" alt="سمك أرجنتيني">
            <h3>سمك أرجنتيني</h3>
            <p>مجمد، منظف بدون رأس</p>
            <div class="price">13$ للكيلو</div>
        </div>

        <div class="product">
            <img src="img/fillet.jpg" alt="سمك فيليه">
            <h3>سمك فيليه</h3>
            <p>شرائح مجمدة للطبخ</p>
            <div class="price">12$ للكيلو</div>
        </div>

    </div>
</main>

<footer>
    <h3>توب ناجي ماركت</h3>
    <p>نحن هنا لخدمتكم</p>

    <a href="https://www.facebook.com/share/1Fe9QUeLrA/">
        فيسبوك
    </a>

    <a href="https://wa.me/963983829636">
        واتساب: 0983829636
    </a>

    <p>جميع الحقوق محفوظة © توب ناجي ماركت</p>
</footer>

<a class="whatsapp"
   href="https://wa.me/963983829636">
   تواصل معنا واتساب
</a>

</body>
</html>
