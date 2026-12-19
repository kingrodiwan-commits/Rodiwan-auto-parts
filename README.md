
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#111111">
  <meta name="description" content="Rodiwan Spare Parts - Sinotruk HOWO truck spare parts in Mengo Kisenyi, Kampala. WhatsApp ordering and delivery across Uganda.">
  <title>Rodiwan Spare Parts | Sinotruk HOWO Truck Parts</title>

  <style>
    :root {
      --gold: #d6a72c;
      --dark: #111111;
      --dark2: #1c1c1c;
      --light: #f5f5f2;
      --muted: #a9a9a9;
      --white: #ffffff;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    html { scroll-behavior: smooth; }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: var(--light);
      color: #202020;
      line-height: 1.6;
    }

    a { text-decoration: none; color: inherit; }

    button, input { font: inherit; }

    .topbar {
      background: #080808;
      color: #ddd;
      padding: 9px 6%;
      font-size: 12px;
      display: flex;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    header {
      background: var(--dark);
      color: white;
      padding: 16px 6%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
      position: sticky;
      top: 0;
      z-index: 10;
      border-bottom: 1px solid #333;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      min-width: 0;
    }

    .brand-mark {
      width: 45px;
      height: 45px;
      border: 2px solid var(--gold);
      color: var(--gold);
      display: grid;
      place-items: center;
      font-weight: 900;
      font-size: 19px;
      transform: skew(-7deg);
    }

    .brand h1 { font-size: 19px; line-height: 1.15; }
    .brand small { color: var(--gold); font-size: 10px; letter-spacing: 2px; }

    nav {
      display: flex;
      gap: 23px;
      align-items: center;
      font-size: 13px;
      font-weight: bold;
    }

    nav a:hover { color: var(--gold); }

    .nav-order {
      background: var(--gold);
      color: #111;
      padding: 10px 15px;
      border-radius: 4px;
    }

    .hero {
      min-height: 530px;
      background:
        linear-gradient(90deg, rgba(0,0,0,.94), rgba(0,0,0,.72), rgba(0,0,0,.35)),
        url("https://www.truckmanauto.com/Uploads/products/en_howo_parts_5_20211204145415.jpg");
      background-size: cover;
      background-position: center;
      color: white;
      display: flex;
      align-items: center;
      padding: 70px 8%;
    }

    .hero-content { max-width: 650px; }

    .eyebrow {
      color: var(--gold);
      font-size: 12px;
      letter-spacing: 3px;
      font-weight: bold;
      margin-bottom: 15px;
    }

    .hero h2 {
      font-size: clamp(38px, 6vw, 65px);
      line-height: 1.08;
      margin-bottom: 20px;
      text-transform: uppercase;
    }

    .hero h2 span { color: var(--gold); }

    .hero p {
      color: #ddd;
      max-width: 540px;
      margin-bottom: 28px;
      font-size: 16px;
    }

    .btn {
      display: inline-block;
      padding: 13px 20px;
      border-radius: 4px;
      font-weight: bold;
      font-size: 13px;
      transition: .2s;
      border: 1px solid transparent;
    }

    .btn-gold { background: var(--gold); color: #111; }
    .btn-gold:hover { background: #f0c34e; }
    .btn-outline { border-color: white; color: white; margin-left: 9px; }

    .features {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      background: #191919;
      color: white;
      padding: 25px 6%;
      gap: 20px;
    }

    .feature { text-align: center; }
    .feature strong { color: var(--gold); display: block; font-size: 15px; }
    .feature span { color: #bbb; font-size: 12px; }

    section { padding: 75px 7%; }

    .section-heading { text-align: center; margin-bottom: 35px; }
    .section-heading small { color: #a77d13; letter-spacing: 3px; font-weight: bold; }
    .section-heading h2 { font-size: 34px; margin: 8px 0; }
    .section-heading p { color: #777; font-size: 14px; }

    .catalogue { background: #f5f5f2; }

    .catalogue-tools {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      justify-content: space-between;
      margin-bottom: 25px;
    }

    .search {
      flex: 1;
      min-width: 200px;
      padding: 13px 15px;
      border: 1px solid #ddd;
      border-radius: 5px;
      background: white;
      outline-color: var(--gold);
    }

    .filters { display: flex; gap: 7px; flex-wrap: wrap; }

    .filter {
      border: 1px solid #ccc;
      background: white;
      padding: 10px 13px;
      border-radius: 4px;
      cursor: pointer;
      font-size: 12px;
    }

    .filter.active, .filter:hover {
      background: var(--dark);
      color: var(--gold);
      border-color: var(--dark);
    }

    .currency-control {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: bold;
    }

    .currency-control button {
      border: 1px solid #ccc;
      background: white;
      padding: 9px 12px;
      cursor: pointer;
      border-radius: 4px;
    }

    .currency-control button.active {
      background: var(--gold);
      border-color: var(--gold);
    }

    .products {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }

    .product {
      background: white;
      border: 1px solid #e8e8e8;
      border-radius: 7px;
      overflow: hidden;
      transition: .25s;
    }

    .product:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 25px #00000012;
    }

    .product img {
      width: 100%;
      height: 220px;
      object-fit: contain;
      background: #eeeeeb;
      padding: 12px;
    }

    .product-info { padding: 19px; }
    .product-category { color: #a77d13; font-size: 10px; font-weight: bold; letter-spacing: 1px; }
    .product h3 { font-size: 17px; margin: 5px 0; }
    .product p { color: #777; font-size: 12px; min-height: 40px; }
    .price { font-weight: bold; margin: 13px 0; font-size: 14px; }

    .product .btn {
      width: 100%;
      text-align: center;
      background: #171717;
      color: var(--gold);
    }

    .product .btn:hover { background: var(--gold); color: #111; }

    .empty { display: none; text-align: center; padding: 35px; color: #777; }

    .about {
      background: #171717;
      color: white;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 45px;
      align-items: center;
    }

    .about-image img {
      width: 100%;
      max-height: 380px;
      object-fit: cover;
      border-radius: 6px;
    }

    .about h2 { font-size: 34px; margin: 8px 0 18px; }
    .about p { color: #ccc; margin-bottom: 14px; font-size: 14px; }
    .about .eyebrow { margin-bottom: 8px; }

    .about-points { margin-top: 20px; }
    .about-points div { margin: 10px 0; color: #eee; font-size: 14px; }
    .about-points span { color: var(--gold); margin-right: 8px; }

    .delivery { background: white; }

    .delivery-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .delivery-card {
      padding: 28px;
      border: 1px solid #eee;
      border-radius: 6px;
      text-align: center;
    }

    .delivery-card .symbol { font-size: 30px; }
    .delivery-card h3 { margin: 10px 0; font-size: 17px; }
    .delivery-card p { color: #777; font-size: 13px; }

    .contact {
      background: #eee;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 35px;
    }

    .contact h2 { font-size: 32px; margin-bottom: 15px; }
    .contact p { color: #666; font-size: 14px; margin-bottom: 12px; }

    .contact-box {
      background: white;
      padding: 25px;
      border-radius: 6px;
    }

    .contact-line { padding: 12px 0; border-bottom: 1px solid #eee; font-size: 14px; }
    .contact-line strong { display: block; color: #9b7418; font-size: 11px; letter-spacing: 1px; }

    .map-link {
      display: inline-block;
      margin-top: 15px;
      color: #8a6410;
      text-decoration: underline;
      font-weight: bold;
      font-size: 13px;
    }

    footer {
      background: #080808;
      color: white;
      padding: 35px 7%;
      text-align: center;
    }

    footer strong { color: var(--gold); }
    footer p { color: #999; font-size: 12px; margin-top: 8px; }

    .whatsapp-float {
      position: fixed;
      bottom: 20px;
      right: 18px;
      z-index: 20;
      background: #20b85a;
      color: white;
      padding: 13px 17px;
      border-radius: 30px;
      box-shadow: 0 4px 15px #0003;
      font-weight: bold;
      font-size: 13px;
    }

    @media (max-width: 850px) {
      nav { gap: 12px; font-size: 11px; }
      .products { grid-template-columns: repeat(2, 1fr); }
      .features { grid-template-columns: repeat(2, 1fr); }
    }

    @media (max-width: 620px) {
      .topbar { justify-content: center; text-align: center; }
      header { padding: 12px 5%; flex-wrap: wrap; }
      nav { width: 100%; overflow-x: auto; padding: 8px 0; }
      nav a { white-space: nowrap; }
      .hero { min-height: 470px; padding: 55px 6%; }
      .hero h2 { font-size: 43px; }
      section { padding: 55px 5%; }
      .products { grid-template-columns: 1fr; }
      .product img { height: 230px; }
      .about, .contact { grid-template-columns: 1fr; }
      .delivery-grid { grid-template-columns: 1fr; }
      .section-heading h2 { font-size: 28px; }
      .btn-outline { margin: 10px 0 0; }
    }
  </style>
</head>

<body>

  <div class="topbar">
    <span>📍 Mengo Kisenyi, Kampala, Uganda</span>
    <span>📞 0751 620 933 &nbsp; | &nbsp; WhatsApp: 0789 233 838</span>
  </div>

  <header>
    <a href="#home" class="brand">
      <div class="brand-mark">R</div>
      <div>
        <h1>RODIWAN</h1>
        <small>SPARE PARTS</small>
      </div>
    </a>

    <nav>
      <a href="#home">HOME</a>
      <a href="#products">PRODUCTS</a>
      <a href="#about">ABOUT</a>
      <a href="#delivery">DELIVERY</a>
      <a href="#contact">CONTACT</a>
      <a class="nav-order" href="https://wa.me/256789233838">ORDER NOW</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-content">
        <div class="eyebrow">YOUR TRUCK PARTS PARTNER</div>
        <h2>POWER YOUR <span>TRUCK.</span><br>KEEP MOVING.</h2>
        <p>
          Welcome to Rodiwan Spare Parts. Find truck spare parts for
          Sinotruk HOWO vehicles, including HOWO 371. Contact us to
          confirm availability, price and compatibility.
        </p>
        <a class="btn btn-gold" href="#products">EXPLORE PRODUCTS</a>
        <a class="btn btn-outline" href="https://wa.me/256789233838">CONTACT US</a>
      </div>
    </section>

    <div class="features">
      <div class="feature"><strong>TRUCK PARTS</strong><span>Sinotruk HOWO range</span></div>
      <div class="feature"><strong>UGX & USD</strong><span>Ask for current prices</span></div>
      <div class="feature"><strong>UGANDA-WIDE</strong><span>Delivery arrangements</span></div>
      <div class="feature"><strong>DIRECT CONTACT</strong><span>Phone and WhatsApp</span></div>
    </div>

    <section class="catalogue" id="products">
      <div class="section-heading">
        <small>OUR CATALOGUE</small>
        <h2>Truck Spare Parts</h2>
        <p>Browse our product categories and contact us to confirm your part.</p>
      </div>

      <div class="catalogue-tools">
        <input class="search" id="search" type="search" placeholder="Search spare parts...">

        <div class="currency-control">
          <span>CURRENCY:</span>
          <button class="active" id="ugxBtn" onclick="setCurrency('UGX')">UGX</button>
          <button id="usdBtn" onclick="setCurrency('USD')">USD</button>
        </div>

        <div class="filters">
          <button class="filter active" data-category="all">ALL PARTS</button>
          <button class="filter" data-category="brakes">BRAKES</button>
          <button class="filter" data-category="engine">ENGINE</button>
          <button class="filter" data-category="bearings">BEARINGS</button>
          <button class="filter" data-category="body">BODY PARTS</button>
        </div>
      </div>

      <div class="products" id="productGrid">

        <article class="product" data-category="brakes" data-name="brake drum sinotruk howo 371">
          <img src="https://image.made-in-china.com/2f0j00CFEhAWBInzgi/Free-Sample-Dump-Truck-Parts-Wheel-Brake-Drum-for-FAW-Sinotruk-HOWO-371.jpg" alt="Truck brake drum reference image" loading="lazy">
          <div class="product-info">
            <span class="product-category">BRAKE SYSTEM</span>
            <h3>Brake Drum</h3>
            <p>Brake drum reference for heavy-duty truck applications. Confirm specifications before ordering.</p>
            <div class="price">Price: Request Price</div>
            <a class="btn order-product" href="#">ORDER ON WHATSAPP</a>
          </div>
        </article>

        <article class="product" data-category="brakes" data-name="brake lining brake pads">
          <img src="https://image.made-in-china.com/2f0j00sDyqacrnCGzk/Good-Price-High-Quality-China-Brake-Pads-for-Sinotruk-HOWO-Truck-Parts-6-Hole-8-Hole-14-Hole-16-Hole.webp" alt="Truck brake lining reference image" loading="lazy">
          <div class="product-info">
            <span class="product-category">BRAKE SYSTEM</span>
            <h3>Brake Lining / Pads</h3>
            <p>Brake lining reference image. Ask us about the correct size for your truck.</p>
            <div class="price">Price: Request Price</div>
            <a class="btn order-product" href="#">ORDER ON WHATSAPP</a>
          </div>
        </article>

        <article class="product" data-category="bearings" data-name="bearings repair kit steering joint">
          <img src="https://s.alicdn.com/@sc04/kf/H665fc84f2e20457080d8cf6175940279q/SITRAK-HOWO-Light-Truck-Parts-Steering-Joint-Repair-Kit-Bearing-Gaskets-Grease-Fittings-and-Other-Components.jpg" alt="Truck bearing and repair kit reference image" loading="lazy">
          <div class="product-info">
            <span class="product-category">BEARINGS & KITS</span>
            <h3>Bearings & Repair Kits</h3>
            <p>Reference image of bearing and steering repair components.</p>
            <div class="price">Price: Request Price</div>
            <a class="btn order-product" href="#">ORDER ON WHATSAPP</a>
          </div>
        </article>

        <article class="product" data-category="brakes" data-name="front rear brake drum howo 371">
          <img src="https://s.alicdn.com/@sc04/kf/Hc5b4dfeb43334890bf2743022eca17adt/Factory-Direct-Brake-Drums-SINOTRUK-HOWO-High-Quality-Brake-Drums-371-Truck-Front-and-Rear-Brake-Drums-Spare-Parts.jpg" alt="HOWO brake drum reference image" loading="lazy">
          <div class="product-info">
            <span class="product-category">BRAKE SYSTEM</span>
            <h3>HOWO Brake Drum</h3>
            <p>Reference image of HOWO-style front and rear brake drums.</p>
            <div class="price">Price: Request Price</div>
            <a class="btn order-product" href="#">ORDER ON WHATSAPP</a>
          </div>
        </article>

        <article class="product" data-category="body" data-name="bonnet hinge right stand">
          <img src="https://www.truckmanauto.com/Uploads/products/en_howo_parts_5_20211204145415.jpg" alt="Truck parts assortment reference image" loading="lazy">
          <div class="product-info">
            <span class="product-category">BODY PARTS</span>
            <h3>Bonnet Hinges & Body Parts</h3>
            <p>Ask about right or left bonnet hinges and other body components.</p>
            <div class="price">Price: Request Price</div>
            <a class="btn order-product" href="#">ORDER ON WHATSAPP</a>
          </div>
        </article>

        <article class="product" data-category="engine" data-name="sinotruk howo 371 engine parts">
          <img src="https://www.truckmanauto.com/Uploads/products/en_howo_parts_5_20211204145415.jpg" alt="Truck components reference image" loading="lazy">
          <div class="product-info">
            <span class="product-category">ENGINE & OTHER PARTS</span>
            <h3>HOWO 371 Other Parts</h3>
            <p>Contact us with the part name or a photo to help identify what you need.</p>
            <div class="price">Price: Request Price</div>
            <a class="btn order-product" href="#">ORDER ON WHATSAPP</a>
          </div>
        </article>

      </div>

      <div class="empty" id="emptyMessage">No matching products found. Try another search.</div>

      <p style="font-size:11px;color:#777;margin-top:22px;text-align:center;">
        Product photographs are illustrative supplier references, not confirmation of current stock.
        Confirm the exact part number, model and fitment with us before ordering.
      </p>
    </section>

    <section class="about" id="about">
      <div class="about-image">
        <img src="https://www.truckmanauto.com/Uploads/products/en_howo_parts_5_20211204145415.jpg" alt="Heavy truck spare parts reference" loading="lazy">
      </div>
      <div>
        <div class="eyebrow">ABOUT OUR BUSINESS</div>
        <h2>Welcome to Rodiwan Spare Parts</h2>
        <p>
          Rodiwan Spare Parts is a truck spare-parts business based in
          Mengo Kisenyi, Kampala, Uganda.
        </p>
        <p>
          We focus on helping customers find the parts they need for
          Sinotruk HOWO trucks, including HOWO 371.
        </p>
        <p>
          Contact our team with your part name, part number or a clear
          photograph so we can help check availability and compatibility.
        </p>

        <div class="about-points">
          <div><span>✓</span> Truck spare-parts enquiries</div>
          <div><span>✓</span> UGX and USD price enquiries</div>
          <div><span>✓</span> WhatsApp ordering</div>
          <div><span>✓</span> Uganda-wide delivery arrangements</div>
        </div>
      </div>
    </section>

    <section class="delivery" id="delivery">
      <div class="section-heading">
        <small>SHOP WITH CONFIDENCE</small>
        <h2>Ordering & Delivery</h2>
        <p>Contact us to confirm your order details before payment or dispatch.</p>
      </div>

      <div class="delivery-grid">
        <div class="delivery-card">
          <div class="symbol">🔎</div>
          <h3>Find Your Part</h3>
          <p>Send us the part name, truck model, part number or a photograph.</p>
        </div>
        <div class="delivery-card">
          <div class="symbol">💬</div>
          <h3>Confirm Your Order</h3>
          <p>Ask us to confirm availability, compatibility and the current price.</p>
        </div>
        <div class="delivery-card">
          <div class="symbol">🚚</div>
          <h3>Delivery Across Uganda</h3>
          <p>Ask us about delivery arrangements, charges and estimated timing for your location.</p>
        </div>
      </div>
    </section>

    <section class="contact" id="contact">
      <div>
        <div class="eyebrow">GET IN TOUCH</div>
        <h2>Contact Rodiwan Spare Parts</h2>
        <p>Need a Sinotruk HOWO 371 spare part? Contact us directly by phone or WhatsApp.</p>
        <a class="btn btn-gold" href="https://wa.me/256789233838">CHAT ON WHATSAPP</a>
      </div>

      <div class="contact-box">
        <div class="contact-line">
          <strong>BUSINESS NAME</strong>
          Rodiwan Spare Parts
        </div>
        <div class="contact-line">
          <strong>PHONE</strong>
          <a href="tel:+256751620933">0751 620 933</a>
        </div>
        <div class="contact-line">
          <strong>WHATSAPP</strong>
          <a href="https://wa.me/256789233838">0789 233 838</a>
        </div>
        <div class="contact-line">
          <strong>LOCATION</strong>
          Mengo Kisenyi, Mengo Hill Road, Kampala, Uganda
        </div>
        <div class="contact-line">
          <strong>DELIVERY</strong>
          Uganda-wide delivery arrangements
        </div>
        <a class="map-link" target="_blank" rel="noopener"
           href="https://www.google.com/maps/search/?api=1&query=Mengo+Hill+Road+Kisenyi+Kampala+Uganda">
          FIND US ON GOOGLE MAPS →
        </a>
      </div>
    </section>
  </main>

  <footer>
    <strong>RODIWAN SPARE PARTS</strong>
    <p>Truck spare parts | Sinotruk HOWO | Kampala, Uganda</p>
    <p>© <span id="year"></span> Rodiwan Spare Parts. All rights reserved.</p>
  </footer>

  <a class="whatsapp-float" href="https://wa.me/256789233838">WhatsApp Us</a>

  <script>
    let currency = "UGX";
    let activeCategory = "all";

    document.getElementById("year").textContent = new Date().getFullYear();

    function setCurrency(value) {
      currency = value;
      document.getElementById("ugxBtn").classList.toggle("active", value === "UGX");
      document.getElementById("usdBtn").classList.toggle("active", value === "USD");
      document.querySelectorAll(".price").forEach(item => {
        item.textContent = value + ": Request Price";
      });
    }

    function filterProducts() {
      const searchText = document.getElementById("search").value.toLowerCase();
      const products = document.querySelectorAll(".product");
      let visible = 0;

      products.forEach(product => {
        const matchesSearch =
          product.dataset.name.toLowerCase().includes(searchText);
        const matchesCategory =
          activeCategory === "all" ||
          product.dataset.category === activeCategory;

        const show = matchesSearch && matchesCategory;
        product.style.display = show ? "" : "none";
        if (show) visible++;
      });

      document.getElementById("emptyMessage").style.display =
        visible === 0 ? "block" : "none";
    }

    document.getElementById("search").addEventListener("input", filterProducts);

    document.querySelectorAll(".filter").forEach(button => {
      button.addEventListener("click", () => {
        document.querySelector(".filter.active").classList.remove("active");
        button.classList.add("active");
        activeCategory = button.dataset.category;
        filterProducts();
      });
    });

    document.querySelectorAll(".order-product").forEach(button => {
      button.addEventListener("click", event => {
        event.preventDefault();
        const product = button.closest(".product");
        const name = product.querySelector("h3").textContent;
        const message =
          "Hello Rodiwan Spare Parts. I am interested in: " + name +
          ". Please confirm availability, compatibility and price in " +
          currency + ".";
        window.open(
          "https://wa.me/256789233838?text=" + encodeURIComponent(message),
          "_blank"
        );
      });
    });
  </script>

</body>
</html>

