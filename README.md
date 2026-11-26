<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Flipkart BD - Online Shopping Site for Mobiles, Electronics, Furniture & More</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='22' fill='%232874f0'/><path d='M35 28h32l-4 14H45l-2 10h18l-3 13H40l-4 17H22L35 28z' fill='%23ffe500'/><text x='56' y='83' font-family='Arial' font-weight='900' font-size='18' fill='%23ffffff'>BD</text></svg>">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Roboto, Arial, sans-serif; }
    body { background: #f1f3f6; color: #212121; padding-bottom: 70px; }

    /* Navbar */
    .navbar { background: #2874f0; color: white; padding: 10px 12px; position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 6px rgba(0,0,0,0.18); }
    .nav-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; gap: 6px; }
    .brand { display: flex; align-items: center; gap: 7px; cursor: pointer; }
    .app-icon { width: 32px; height: 32px; background: #ffe500; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-weight: 900; color: #2874f0; font-size: 20px; font-style: italic; box-shadow: 0 2px 4px rgba(0,0,0,0.25); }
    .brand-text { display: flex; flex-direction: column; line-height: 1.05; }
    .brand-title { font-size: 17px; font-weight: 800; font-style: italic; }
    .brand-title span { color: #ffe500; }
    .brand-sub { font-size: 9.5px; color: #ffe500; font-style: italic; font-weight: 600; }
    .nav-actions { display: flex; gap: 6px; align-items: center; }
    .nav-btn { background: none; border: none; color: white; font-size: 12px; font-weight: 600; cursor: pointer; position: relative; }
    .sell-pill { background: #ffe500; color: #212121; padding: 4px 8px; border-radius: 3px; font-weight: 800; font-size: 11px; }
    .login-pill { background: white; color: #2874f0; padding: 4px 8px; border-radius: 3px; font-weight: 700; font-size: 11px; }
    .coin-pill { background: rgba(0,0,0,0.22); color: #ffe500; padding: 3px 6px; border-radius: 12px; font-size: 10.5px; font-weight: 700; }
    .badge { position: absolute; top: -6px; right: -7px; background: #ff6161; color: white; font-size: 9px; padding: 1px 5px; border-radius: 10px; font-weight: bold; }
    .search-box { width: 100%; background: white; border-radius: 4px; display: flex; align-items: center; padding: 7px 10px; }
    .search-box input { border: none; outline: none; width: 100%; font-size: 13px; margin-left: 7px; }

    /* Location Bar */
    .loc-bar { background: #1c5dc9; color: white; padding: 6px 12px; font-size: 11.5px; display: flex; justify-content: space-between; align-items: center; cursor: pointer; }

    /* Categories */
    .categories { display: flex; overflow-x: auto; background: white; padding: 10px 8px; gap: 15px; border-bottom: 1px solid #e0e0e0; }
    .categories::-webkit-scrollbar { display: none; }
    .cat-item { display: flex; flex-direction: column; align-items: center; min-width: 58px; font-size: 11px; font-weight: 600; color: #333; cursor: pointer; }
    .cat-icon { width: 42px; height: 42px; background: #f0f5ff; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 20px; margin-bottom: 4px; border: 1px solid #dce8ff; }

    /* Slider Banner */
    .banner-wrap { margin: 10px; border-radius: 8px; overflow: hidden; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    .banner-slide { background: linear-gradient(135deg, #2874f0, #133b82); color: white; padding: 15px; display: flex; justify-content: space-between; align-items: center; min-height: 105px; }
    .banner-tag { background: #ffe500; color: #212121; font-size: 10px; font-weight: 800; padding: 2px 7px; border-radius: 3px; display: inline-block; margin-bottom: 5px; }
    .banner-slide h2 { font-size: 16px; margin-bottom: 3px; }
    .banner-slide p { font-size: 11.5px; opacity: 0.92; }
    .timer-box { background: rgba(0,0,0,0.3); border: 1px dashed #ffe500; padding: 6px 8px; border-radius: 5px; text-align: center; font-size: 11px; color: #ffe500; font-weight: 700; min-width: 86px; }

    /* Filter & Sort Bar */
    .filter-bar { background: white; padding: 8px 12px; display: flex; justify-content: space-between; align-items: center; border-top: 1px solid #eee; border-bottom: 1px solid #eee; }
    .filter-bar span { font-size: 13px; font-weight: 700; }
    .sort-select { border: 1px solid #ccc; border-radius: 4px; padding: 4px 8px; font-size: 12px; background: #fafafa; }

    /* Product Grid */
    .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; padding: 8px; }
    .card { background: white; border-radius: 4px; padding: 10px; display: flex; flex-direction: column; justify-content: space-between; box-shadow: 0 1px 3px rgba(0,0,0,0.08); position: relative; }
    .wish-btn { position: absolute; top: 8px; right: 8px; background: white; border: 1px solid #eee; width: 26px; height: 26px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 13px; cursor: pointer; z-index: 5; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
    .p-img { height: 120px; background: #f8f9fa; border-radius: 4px; display: flex; align-items: center; justify-content: center; font-size: 48px; margin-bottom: 8px; position: relative; cursor: pointer; overflow: hidden; }
    .p-img img, .p-img video { width: 100%; height: 100%; object-fit: cover; }
    .vid-pill { position: absolute; bottom: 5px; right: 5px; background: rgba(0,0,0,0.72); color: #ffe500; font-size: 9.5px; font-weight: 700; padding: 2px 5px; border-radius: 3px; }
    .discount-pill { position: absolute; top: 5px; left: 5px; background: #388e3c; color: white; font-size: 10px; font-weight: bold; padding: 2px 5px; border-radius: 2px; z-index: 2; }
    .assured-badge { font-size: 10px; font-weight: 800; color: #2874f0; font-style: italic; margin-bottom: 2px; }
    .seller-tag { font-size: 10px; color: #666; margin-bottom: 3px; }
    .p-title { font-size: 13px; font-weight: 600; margin-bottom: 4px; line-height: 1.3; cursor: pointer; }
    .rating-row { display: flex; align-items: center; gap: 5px; margin-bottom: 5px; }
    .rating-badge { background: #388e3c; color: white; font-size: 11px; font-weight: bold; padding: 1px 5px; border-radius: 3px; }
    .rating-count { font-size: 11px; color: #878787; }
    .price-row { display: flex; align-items: baseline; gap: 6px; margin-bottom: 4px; }
    .price { font-size: 15px; font-weight: 700; color: #212121; }
    .old-price { font-size: 11px; color: #878787; text-decoration: line-through; }
    .replace-tag { font-size: 10px; color: #2874f0; background: #eef4ff; padding: 2px 5px; border-radius: 3px; margin-bottom: 6px; display: inline-block; font-weight: 600; }
    .btn-group { display: flex; gap: 5px; }
    .btn-cart { flex: 1; background: #ff9f00; color: white; border: none; padding: 7px 4px; border-radius: 3px; font-size: 11px; font-weight: 700; cursor: pointer; }
    .btn-buy { flex: 1; background: #fb641b; color: white; border: none; padding: 7px 4px; border-radius: 3px; font-size: 11px; font-weight: 700; cursor: pointer; }
    .seller-manage-row { display: flex; gap: 5px; margin-top: 6px; }
    .btn-edit { flex: 1; background: #eef4ff; color: #2874f0; border: 1px solid #2874f0; padding: 4px; border-radius: 3px; font-size: 10.5px; font-weight: 700; cursor: pointer; }
    .btn-del { background: #ffebee; color: #c62828; border: 1px solid #ef9a9a; padding: 4px 7px; border-radius: 3px; font-size: 10.5px; font-weight: 700; cursor: pointer; }

    /* Modals */
    .modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.65); z-index: 200; justify-content: center; align-items: flex-end; }
    .modal.active { display: flex; }
    .modal-box { background: white; width: 100%; max-height: 92vh; border-radius: 14px 14px 0 0; padding: 16px; overflow-y: auto; }
    .modal-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #eee; padding-bottom: 10px; margin-bottom: 12px; }
    .close-btn { background: #eee; border: none; width: 28px; height: 28px; border-radius: 50%; font-weight: bold; cursor: pointer; }

    /* Business Account Banner & Box */
    .biz-banner { background: linear-gradient(135deg, #102a56, #2874f0); color: #ffe500; padding: 14px; border-radius: 8px; margin-bottom: 14px; }
    .biz-card { background: #eef4ff; border: 1px solid #bcd4ff; border-radius: 8px; padding: 12px; margin-bottom: 12px; }
    .biz-badge { display: inline-block; background: #ffe500; color: #102a56; font-size: 10px; font-weight: 800; padding: 2px 7px; border-radius: 3px; margin-bottom: 5px; }

    /* Seller Form & Media Preview */
    .form-label { font-size: 12px; font-weight: 700; color: #333; display: block; margin-bottom: 4px; }
    .form-input { width: 100%; padding: 9px; margin-bottom: 9px; border: 1px solid #ccc; border-radius: 4px; font-size: 13px; background: white; }
    .media-preview-box { background: #f8f9fa; border: 1px dashed #2874f0; border-radius: 6px; padding: 8px; margin-bottom: 10px; text-align: center; }
    .media-preview-box img, .media-preview-box video { max-width: 100%; max-height: 150px; border-radius: 4px; margin-top: 6px; }
    .seller-item-row { display: flex; justify-content: space-between; align-items: center; border: 1px solid #e0e0e0; border-radius: 6px; padding: 8px; margin-bottom: 8px; gap: 8px; }

    /* Product Details Modal (PDP) */
    .pdp-hero { background: #f8f9fa; border-radius: 8px; min-height: 170px; max-height: 240px; display: flex; align-items: center; justify-content: center; font-size: 72px; margin-bottom: 12px; position: relative; overflow: hidden; }
    .pdp-hero img, .pdp-hero video { width: 100%; max-height: 230px; object-fit: contain; }
    .spec-box { background: #f9fafb; border: 1px solid #eee; border-radius: 6px; padding: 10px; margin: 10px 0; font-size: 12px; }
    .review-item { border-bottom: 1px solid #f0f0f0; padding: 8px 0; font-size: 12px; }

    /* Login & OTP */
    .login-banner { background: #2874f0; color: white; padding: 14px; border-radius: 8px; margin-bottom: 14px; }
    .otp-hint { background: #fff8e1; border: 1px solid #ffe082; color: #5d4037; padding: 8px 10px; border-radius: 6px; font-size: 12px; margin-bottom: 10px; display: none; }
    .otp-input { letter-spacing: 6px; font-size: 18px; font-weight: 700; text-align: center; }
    .link-btn { background: none; border: none; color: #2874f0; font-size: 12px; font-weight: 600; cursor: pointer; text-decoration: underline; }
    .profile-box { background: #f0f5ff; border: 1px solid #cce0ff; padding: 14px; border-radius: 8px; text-align: center; }
    .logout-btn { margin-top: 10px; background: #d32f2f; color: white; border: none; padding: 8px 16px; border-radius: 4px; font-size: 12px; font-weight: bold; cursor: pointer; }

    /* Cart & Checkout */
    .cart-item { display: flex; justify-content: space-between; align-items: center; padding: 8px 0; border-bottom: 1px solid #f0f0f0; }
    .coupon-box { display: flex; gap: 6px; margin: 12px 0; }
    .coupon-box input { flex: 1; padding: 8px; border: 1px solid #ccc; border-radius: 4px; font-size: 13px; text-transform: uppercase; }
    .coupon-box button { background: #2874f0; color: white; border: none; padding: 0 14px; border-radius: 4px; font-weight: bold; cursor: pointer; }
    .bill-box { background: #f8f9fa; padding: 10px; border-radius: 6px; font-size: 13px; margin-bottom: 12px; }
    .bill-row { display: flex; justify-content: space-between; margin-bottom: 5px; }
    .bill-total { font-weight: 800; font-size: 15px; border-top: 1px dashed #ccc; padding-top: 6px; margin-top: 4px; }
    .place-order-btn { width: 100%; background: #fb641b; color: white; border: none; padding: 12px; border-radius: 4px; font-size: 15px; font-weight: bold; cursor: pointer; }

    /* Orders & Tracking */
    .order-card { border: 1px solid #e0e0e0; border-radius: 6px; padding: 10px; margin-bottom: 10px; }
    .order-status { font-size: 11px; font-weight: bold; color: #388e3c; background: #e8f5e9; padding: 2px 6px; border-radius: 3px; }
    .track-steps { display: flex; justify-content: space-between; margin: 10px 0; font-size: 10px; color: #388e3c; font-weight: 700; background: #f4fbf4; padding: 6px; border-radius: 4px; }
    .replace-btn { margin-top: 6px; background: white; border: 1px solid #2874f0; color: #2874f0; padding: 5px 10px; border-radius: 4px; font-size: 12px; font-weight: 600; cursor: pointer; }

    /* Helpline */
    .helpline-card { background: #f0f5ff; border: 1px solid #cce0ff; border-radius: 8px; padding: 12px; margin-bottom: 12px; }
    .helpline-num { font-size: 16px; font-weight: 800; color: #2874f0; margin: 6px 0; }
    .call-btn { display: inline-block; background: #388e3c; color: white; text-decoration: none; padding: 7px 14px; border-radius: 4px; font-size: 12px; font-weight: bold; margin-right: 6px; }
    .copy-btn { background: #2874f0; color: white; border: none; padding: 7px 12px; border-radius: 4px; font-size: 12px; font-weight: bold; cursor: pointer; }
    .ticket-item { background: #fafafa; border-left: 3px solid #2874f0; padding: 8px; margin-bottom: 8px; font-size: 12px; border-radius: 4px; }

    /* Bottom Nav */
    .bottom-nav { position: fixed; bottom: 0; left: 0; right: 0; background: white; border-top: 1px solid #ddd; display: flex; justify-content: space-around; padding: 7px 0; z-index: 90; }
    .b-item { display: flex; flex-direction: column; align-items: center; font-size: 10.5px; color: #555; cursor: pointer; font-weight: 600; }
    .b-item.active { color: #2874f0; }
  </style>
</head>
<body>

  <!-- Top Navbar -->
  <div class="navbar">
    <div class="nav-top">
      <div class="brand" onclick="filterCat('All')">
        <div class="app-icon">f</div>
        <div class="brand-text">
          <div class="brand-title">Flipkart <span>BD</span></div>
          <div class="brand-sub">Explore Plus ✦</div>
        </div>
      </div>
      <div class="nav-actions">
        <button class="sell-pill" id="headerBizBtn" onclick="openBusinessGateway()">🏢 Business</button>
        <span class="coin-pill">🪙 <span id="coinCount">50</span></span>
        <button class="nav-btn login-pill" id="headerLoginBtn" onclick="openModal('loginModal')">🔐 Login</button>
        <button class="nav-btn" onclick="openModal('wishlistModal')">❤️ <span class="badge" id="wishCount">0</span></button>
        <button class="nav-btn" onclick="openModal('cartModal')">🛒 <span class="badge" id="cartCount">0</span></button>
      </div>
    </div>
    <div class="search-box">
      <span>🔍</span>
      <input type="text" id="searchInput" onkeyup="filterProducts()" placeholder="Flipkart BD-তে মোবাইল, ফ্যাশন, গ্যাজেট খুঁজুন...">
    </div>
  </div>

  <!-- Delivery Location Bar -->
  <div class="loc-bar" onclick="changeLocation()">
    <span>📍 ডেলিভারি লোকেশন: <strong id="userLocation">Dhaka - 1200</strong></span>
    <span style="text-decoration:underline;">পরিবর্তন করুন ▾</span>
  </div>

  <!-- Categories -->
  <div class="categories">
    <div class="cat-item" onclick="filterCat('All')"><div class="cat-icon">🏪</div>All</div>
    <div class="cat-item" onclick="filterCat('Mobile')"><div class="cat-icon">📱</div>Mobiles</div>
    <div class="cat-item" onclick="filterCat('Fashion')"><div class="cat-icon">👕</div>Fashion</div>
    <div class="cat-item" onclick="filterCat('Electronics')"><div class="cat-icon">🎧</div>Electronics</div>
    <div class="cat-item" onclick="filterCat('Watch')"><div class="cat-icon">⌚</div>Watches</div>
    <div class="cat-item" onclick="filterCat('Home')"><div class="cat-icon">🏠</div>Home</div>
  </div>

  <!-- Rotating Offer Banner + Live Flash Timer -->
  <div class="banner-wrap">
    <div class="banner-slide">
      <div>
        <span class="banner-tag" id="bannerTag">BIG BANGLADESH SALE</span>
        <h2 id="bannerTitle">সকল পণ্যে বিশাল ছাড়!</h2>
        <p id="bannerSub">কুপন: BD100 | FLIP500 | SUPER50</p>
      </div>
      <div class="timer-box">
        <div>ENDS IN</div>
        <div id="flashTimer" style="font-size:13px; color:white; margin-top:2px;">05:59:59</div>
      </div>
    </div>
  </div>

  <!-- Sort & Filter Bar -->
  <div class="filter-bar">
    <span id="gridHeading">সেরা ডিলসমূহ (Best Deals)</span>
    <select class="sort-select" id="sortSelect" onchange="sortProducts()">
      <option value="default">Sort: Popularity</option>
      <option value="low">Price: Low to High</option>
      <option value="high">Price: High to Low</option>
      <option value="rating">Top Rated ★</option>
    </select>
  </div>

  <!-- Products Grid -->
  <div class="grid" id="productGrid"></div>

  <!-- Dedicated Business Account Login & Registration Modal -->
  <div class="modal" id="bizLoginModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🏢 Business Account Login</h3>
        <button class="close-btn" onclick="closeModal('bizLoginModal')">✕</button>
      </div>

      <div id="bizLoggedOutArea">
        <div class="biz-banner">
          <span class="biz-badge">FLIPKART BD SELLER PORTAL</span>
          <h4 style="font-size:15px; color:white; margin-bottom:4px;">আলাদা বিজনেস অ্যাকাউন্টে লগইন করুন</h4>
          <p style="font-size:11.5px; color:#dce8ff;">শুধুমাত্র ভেরিফায়েড বিজনেস/সেলার অ্যাকাউন্ট দিয়ে ছবি-ভিডিওসহ প্রোডাক্ট পোস্ট ও এডিট করা যাবে।</p>
        </div>

        <div id="bizStepDetails">
          <label class="form-label">Business / Shop Name *</label>
          <input type="text" id="bizShopName" class="form-input" placeholder="যেমন: Habib Enterprise BD">

          <label class="form-label">Trade License / Business Reg No (ঐচ্ছিক)</label>
          <input type="text" id="bizLicense" class="form-input" placeholder="যেমন: TRAD/DHK/12345">

          <label class="form-label">Business Mobile Number *</label>
          <input type="tel" id="bizPhone" class="form-input" maxlength="11" placeholder="017XXXXXXXX">

          <button class="place-order-btn" style="background:#102a56;" onclick="sendBizOTP()">Business OTP পাঠান</button>
        </div>

        <div id="bizStepOTP" style="display:none;">
          <div class="otp-hint" id="bizDemoOtpBox"></div>
          <label class="form-label">৪ ডিজিটের Business OTP লিখুন</label>
          <input type="tel" id="bizOtpInput" class="form-input otp-input" maxlength="4" placeholder="• • • •">
          <button class="place-order-btn" onclick="verifyBizOTP()">Verify & Open Seller Studio</button>
          <div style="display:flex; justify-content:space-between; margin-top:10px;">
            <button class="link-btn" onclick="resetBizLoginSteps()">বিজনেস তথ্য পরিবর্তন করুন</button>
            <button class="link-btn" onclick="sendBizOTP()">Resend OTP</button>
          </div>
        </div>
      </div>

      <div id="bizActiveArea" class="biz-card" style="display:none;">
        <span class="biz-badge">VERIFIED BUSINESS ACCOUNT</span>
        <h4 style="font-size:15px; margin-bottom:4px;" id="activeBizName"></h4>
        <div style="font-size:12px; color:#333;" id="activeBizPhone"></div>
        <div style="font-size:11.5px; color:#555; margin-top:2px;" id="activeBizLicense"></div>
        <div style="display:flex; gap:8px; margin-top:12px;">
          <button class="place-order-btn" style="background:#2874f0; padding:9px; font-size:13px;" onclick="closeModal('bizLoginModal'); openSellerModal();">🛍️ Seller Studio খুলুন</button>
          <button class="logout-btn" style="margin:0;" onclick="logoutBusiness()">Biz Logout</button>
        </div>
      </div>
    </div>
  </div>

  <!-- Seller Post & Edit Product Modal -->
  <div class="modal" id="sellerModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="sellerModalTitle">🛍️ Seller Studio - Product Post</h3>
        <button class="close-btn" onclick="closeModal('sellerModal')">✕</button>
      </div>

      <div class="biz-card" style="padding:8px 10px; margin-bottom:10px; display:flex; justify-content:space-between; align-items:center;">
        <div style="font-size:11.5px;">
          <strong>Business:</strong> <span id="studioBizLabel"></span>
        </div>
        <button class="link-btn" onclick="closeModal('sellerModal'); openModal('bizLoginModal');">Account</button>
      </div>

      <input type="hidden" id="editProductId">

      <label class="form-label">Seller / Shop Name</label>
      <input type="text" id="sellerName" class="form-input" placeholder="আপনার শপ বা সেলার নাম">

      <label class="form-label">Product Name *</label>
      <input type="text" id="prodName" class="form-input" placeholder="প্রোডাক্টের নাম লিখুন">

      <div style="display:flex; gap:8px;">
        <div style="flex:1;">
          <label class="form-label">Category</label>
          <select id="prodCat" class="form-input">
            <option value="Mobile">Mobile</option>
            <option value="Fashion">Fashion</option>
            <option value="Electronics">Electronics</option>
            <option value="Watch">Watch</option>
            <option value="Home">Home</option>
          </select>
        </div>
        <div style="flex:1;">
          <label class="form-label">Price (৳) *</label>
          <input type="number" id="prodPrice" class="form-input" placeholder="যেমন: 1500">
        </div>
      </div>

      <div style="display:flex; gap:8px;">
        <div style="flex:1;">
          <label class="form-label">Old Price (৳)</label>
          <input type="number" id="prodOldPrice" class="form-input" placeholder="আগের দাম (ঐচ্ছিক)">
        </div>
        <div style="flex:1;">
          <label class="form-label">Replacement Policy</label>
          <select id="prodReplace" class="form-input">
            <option value="7 Days Replacement">7 Days Replacement</option>
            <option value="3 Days Replacement">3 Days Replacement</option>
            <option value="No Replacement">No Replacement</option>
          </select>
        </div>
      </div>

      <label class="form-label">Product Photo (গ্যালারি থেকে ছবি বা Image URL)</label>
      <input type="file" id="prodImageFile" accept="image/*" class="form-input" onchange="handleImageUpload(event)">
      <input type="text" id="prodImageUrl" class="form-input" placeholder="অথবা ছবির লিংক (https://...)" oninput="previewMedia()">

      <label class="form-label">Product Video (গ্যালারি থেকে ভিডিও বা Video URL)</label>
      <input type="file" id="prodVideoFile" accept="video/*" class="form-input" onchange="handleVideoUpload(event)">
      <input type="text" id="prodVideoUrl" class="form-input" placeholder="অথবা ভিডিওর লিংক (https://...)" oninput="previewMedia()">

      <label class="form-label">Emoji Icon (ছবি না থাকলে ব্যাকআপ আইকন)</label>
      <input type="text" id="prodEmoji" class="form-input" value="📦" maxlength="4" oninput="previewMedia()">

      <label class="form-label">Description & Highlights</label>
      <textarea id="prodSpecs" class="form-input" rows="2" placeholder="প্রোডাক্টের বিবরণ, সাইজ, কালার বা ওয়ারেন্টি লিখুন..."></textarea>

      <div class="media-preview-box" id="sellerMediaPreview">
        <div style="font-size:11px; color:#555; font-weight:600;">Live Media Preview</div>
        <div id="previewContent" style="font-size:40px; margin-top:4px;">📦</div>
      </div>

      <div style="display:flex; gap:8px;">
        <button class="place-order-btn" style="background:#2874f0;" id="saveProdBtn" onclick="saveProductPost()">Publish Product</button>
        <button type="button" onclick="resetSellerForm()" style="background:#eee; border:none; padding:0 14px; border-radius:4px; font-weight:700; cursor:pointer;">Clear</button>
      </div>

      <div style="margin-top:16px;">
        <h4 style="font-size:13px; margin-bottom:8px;">📋 সব প্রোডাক্ট (Edit / Delete করুন)</h4>
        <div id="sellerProductManageList"></div>
      </div>
    </div>
  </div>

  <!-- Product Details Modal (PDP) -->
  <div class="modal" id="pdpModal">
    <div class="modal-box" id="pdpContent"></div>
  </div>

  <!-- Wishlist Modal -->
  <div class="modal" id="wishlistModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>❤️ আপনার উইশলিস্ট (Wishlist)</h3>
        <button class="close-btn" onclick="closeModal('wishlistModal')">✕</button>
      </div>
      <div id="wishlistItems"></div>
    </div>
  </div>

  <!-- Buyer Number + OTP Login Modal -->
  <div class="modal" id="loginModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🔐 Customer Login (Number + OTP)</h3>
        <button class="close-btn" onclick="closeModal('loginModal')">✕</button>
      </div>

      <div id="loginFormArea">
        <div class="login-banner">
          <h4 style="font-size:15px; margin-bottom:4px;">Flipkart BD কাস্টমার অ্যাকাউন্ট</h4>
          <p style="font-size:12px; opacity:0.9;">শপিং ও অর্ডারের জন্য মোবাইল নম্বর ও OTP দিয়ে লগইন করুন। (সেলারদের জন্য উপরে 🏢 Business লগইন আলাদা)</p>
        </div>

        <div id="stepPhone">
          <label class="form-label">মোবাইল নম্বর</label>
          <input type="tel" id="loginPhone" class="form-input" maxlength="11" placeholder="017XXXXXXXX">
          <button class="place-order-btn" style="background:#2874f0;" onclick="sendOTP()">OTP পাঠান</button>
        </div>

        <div id="stepOTP" style="display:none;">
          <div class="otp-hint" id="demoOtpBox"></div>
          <label class="form-label">৪ ডিজিটের OTP কোড লিখুন</label>
          <input type="tel" id="otpInput" class="form-input otp-input" maxlength="4" placeholder="• • • •">
          <button class="place-order-btn" onclick="verifyOTP()">Verify & Login</button>
          <div style="display:flex; justify-content:space-between; margin-top:10px;">
            <button class="link-btn" onclick="changePhone()">নম্বর পরিবর্তন করুন</button>
            <button class="link-btn" onclick="sendOTP()">Resend OTP</button>
          </div>
        </div>
      </div>

      <div id="profileArea" class="profile-box" style="display:none;">
        <div style="font-size:34px; margin-bottom:6px;">✅</div>
        <h4 style="font-size:15px; margin-bottom:4px;">Flipkart BD Customer</h4>
        <div style="font-size:14px; font-weight:700; color:#2874f0;" id="loggedPhoneText"></div>
        <div style="font-size:12px; color:#555; margin-top:4px;">মোট SuperCoins: <strong id="profileCoins">50</strong> 🪙</div>
        <button class="logout-btn" onclick="logoutUser()">Logout</button>
      </div>
    </div>
  </div>

  <!-- Cart & Checkout Modal -->
  <div class="modal" id="cartModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🛒 আপনার কার্ট ও চেকআউট</h3>
        <button class="close-btn" onclick="closeModal('cartModal')">✕</button>
      </div>
      <div id="cartItems"></div>

      <div class="coupon-box">
        <input type="text" id="couponInput" placeholder="কুপন: BD100 / FLIP500 / SUPER50">
        <button onclick="applyCoupon()">Apply</button>
      </div>
      <div id="couponMsg" style="font-size:12px; margin-bottom:8px;"></div>

      <div class="bill-box" id="billBox"></div>

      <h4 style="margin-bottom:8px; font-size:14px;">ডেলিভারি তথ্য ও পেমেন্ট</h4>
      <input type="text" id="custName" class="form-input" placeholder="আপনার পূর্ণ নাম">
      <input type="tel" id="custPhone" class="form-input" placeholder="মোবাইল নম্বর (017XXXXXXXX)">
      <input type="text" id="custAddress" class="form-input" placeholder="সম্পূর্ণ ঠিকানা (জেলা, থানা, বাসা)">
      <select id="payMethod" class="form-input">
        <option value="Cash on Delivery">Cash on Delivery (হাতে পেয়ে পেমেন্ট)</option>
        <option value="bKash">bKash Payment</option>
        <option value="Nagad">Nagad Payment</option>
        <option value="Rocket">Rocket Payment</option>
      </select>
      <button class="place-order-btn" onclick="placeOrder()">অর্ডার কনফার্ম করুন</button>
    </div>
  </div>

  <!-- Orders & Replacement Modal -->
  <div class="modal" id="orderModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>📦 আমার অর্ডার, ট্র্যাকিং ও রিপ্লেসমেন্ট</h3>
        <button class="close-btn" onclick="closeModal('orderModal')">✕</button>
      </div>
      <div id="orderList"></div>
    </div>
  </div>

  <!-- Helpline Modal -->
  <div class="modal" id="helplineModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🎧 Flipkart BD ২৪/৭ হেল্পলাইন</h3>
        <button class="close-btn" onclick="closeModal('helplineModal')">✕</button>
      </div>

      <div class="helpline-card">
        <div style="font-size:12px; font-weight:700; color:#333;">সরাসরি কাস্টমার কেয়ার নম্বর:</div>
        <div class="helpline-num" id="helplineNumber">+880 1700-000000</div>
        <div style="font-size:11px; color:#555; margin-bottom:8px;">অর্ডার, পেমেন্ট বা ৭ দিনের রিপ্লেসমেন্ট সংক্রান্ত যেকোনো সহায়তায় কল করুন।</div>
        <a href="tel:+8801700000000" class="call-btn">📞 এখনই কল করুন</a>
        <button class="copy-btn" onclick="copyHelpline()">📋 নম্বর কপি করুন</button>
      </div>

      <h4 style="margin-bottom:8px; font-size:14px;">সাপোর্ট মেসেজ পাঠান</h4>
      <input type="text" id="helpOrderId" class="form-input" placeholder="অর্ডার আইডি (যদি থাকে, যেমন: FBD-123456)">
      <select id="helpTopic" class="form-input">
        <option value="Order Tracking / Delivery">অর্ডার ট্র্যাকিং / ডেলিভারি সমস্যা</option>
        <option value="7 Days Replacement">৭ দিনের রিপ্লেসমেন্ট / রিটার্ন</option>
        <option value="Payment / Coupon Issue">পেমেন্ট বা কুপন কোড সমস্যা</option>
        <option value="General Inquiry">সাধারণ জিজ্ঞাসা</option>
      </select>
      <textarea id="helpMsg" class="form-input" rows="2" placeholder="আপনার সমস্যা বিস্তারিত লিখুন..."></textarea>
      <button class="place-order-btn" style="background:#2874f0;" onclick="submitSupportTicket()">মেসেজ পাঠান</button>

      <div class="ticket-list" id="ticketList"></div>
    </div>
  </div>

  <!-- Bottom Navigation -->
  <div class="bottom-nav">
    <div class="b-item active" onclick="filterCat('All')">🏠<span>Home</span></div>
    <div class="b-item" onclick="openBusinessGateway()">🏢<span>Business</span></div>
    <div class="b-item" onclick="openModal('orderModal')">📦<span>Orders</span></div>
    <div class="b-item" onclick="openModal('helplineModal')">🎧<span>Helpline</span></div>
    <div class="b-item" onclick="openModal('loginModal')">👤<span>Account</span></div>
  </div>

  <script>
    const defaultProducts = [
      {
        id: 1, seller: "Flipkart BD Official", name: "OnePlus Nord CE 5G (12GB/256GB)", cat: "Mobile",
        price: 28500, oldPrice: 32000, rating: 4.6, reviews: 1240, icon: "📱",
        image: "", video: "", replace: "7 Days Replacement",
        specs: "6.43-inch 90Hz Fluid AMOLED • Snapdragon 750G 5G • 64MP Camera • 4500mAh Fast Charge",
        userReviews: ["অসাধারণ স্পিড এবং ক্যামেরা কোয়ালিটি!", "ডেলিভারি দ্রুত পেয়েছি।"]
      },
      {
        id: 2, seller: "Gadget Hub BD", name: "T800 Ultra Smart Watch", cat: "Watch",
        price: 1150, oldPrice: 1800, rating: 4.3, reviews: 856, icon: "⌚",
        image: "", video: "", replace: "7 Days Replacement",
        specs: "1.99-inch HD Display • Bluetooth Calling • Wireless Charging • IP67",
        userReviews: ["বাজেটের মধ্যে সেরা স্মার্টওয়াচ।"]
      },
      {
        id: 3, seller: "Dhaka Fashion House", name: "Premium Cotton Polo T-Shirt", cat: "Fashion",
        price: 550, oldPrice: 950, rating: 4.4, reviews: 2110, icon: "👕",
        image: "", video: "", replace: "7 Days Replacement",
        specs: "100% Export Quality Cotton • Breathable Fabric • Regular Fit",
        userReviews: ["কাপড়ের মান খুবই আরামদায়ক।"]
      },
      {
        id: 4, seller: "SoundTech BD", name: "ANC Wireless Earbuds Pro", cat: "Electronics",
        price: 1450, oldPrice: 2200, rating: 4.5, reviews: 640, icon: "🎧",
        image: "", video: "", replace: "7 Days Replacement",
        specs: "Active Noise Cancellation • 30H Battery Backup • Type-C Fast Charge",
        userReviews: ["সাউন্ড কোয়ালিটি দারুণ।"]
      }
    ];

    let products = JSON.parse(localStorage.getItem("fbd_products_v1")) || [...defaultProducts];
    let businessAccount = JSON.parse(localStorage.getItem("fbd_biz_account_v1")) || null;
    let currentList = [...products];
    let cart = [];
    let wishlist = [];
    let orders = [];
    let tickets = [];
    let superCoins = 50;
    let discountAmount = 0;
    let appliedCoupon = "";
    let generatedOTP = "";
    let bizGeneratedOTP = "";
    let loggedInPhone = "";
    let uploadedImageData = "";
    let uploadedVideoData = "";

    function persistProducts() {
      try {
        localStorage.setItem("fbd_products_v1", JSON.stringify(products));
      } catch (e) {
        alert("বড় ভিডিও/ছবি ব্রাউজার স্টোরেজে সেভ নাও হতে পারে; সেশন চলাকালীন দেখা যাবে।");
      }
    }

    function calcDiscount(price, oldPrice) {
      if (!oldPrice || oldPrice <= price) return "Best Deal";
      const pct = Math.round(((oldPrice - price) / oldPrice) * 100);
      return pct > 0 ? `${pct}% off` : "Best Deal";
    }

    function getProductMediaHTML(p, isPDP = false) {
      if (p.video) {
        return `<video src="${p.video}" controls ${isPDP ? "autoplay playsinline" : "muted playsinline"}></video>`;
      }
      if (p.image) {
        return `<img src="${p.image}" alt="${p.name}">`;
      }
      return p.icon || "📦";
    }

    /* Rotating Banners */
    const banners = [
      { tag: "BIG BANGLADESH SALE", title: "সকল পণ্যে বিশাল ছাড়!", sub: "কুপন: BD100 | FLIP500 | SUPER50" },
      { tag: "BUSINESS SELLER LOGIN", title: "আলাদা বিজনেস অ্যাকাউন্টে লগইন করুন", sub: "ছবি ও ভিডিও দিয়ে প্রোডাক্ট পোস্ট ও এডিট করুন" },
      { tag: "FLIPKART BD ASSURED", title: "৭ দিনের সহজ রিপ্লেসমেন্ট!", sub: "সারা বাংলাদেশে ক্যাশ অন ডেলিভারি সুবিধা" }
    ];
    let bannerIdx = 0;
    setInterval(() => {
      bannerIdx = (bannerIdx + 1) % banners.length;
      document.getElementById("bannerTag").innerText = banners[bannerIdx].tag;
      document.getElementById("bannerTitle").innerText = banners[bannerIdx].title;
      document.getElementById("bannerSub").innerText = banners[bannerIdx].sub;
    }, 4000);

    /* Flash Sale Countdown */
    let secondsLeft = 21599;
    setInterval(() => {
      if (secondsLeft > 0) secondsLeft--;
      const h = String(Math.floor(secondsLeft / 3600)).padStart(2, '0');
      const m = String(Math.floor((secondsLeft % 3600) / 60)).padStart(2, '0');
      const s = String(secondsLeft % 60).padStart(2, '0');
      document.getElementById("flashTimer").innerText = `${h}:${m}:${s}`;
    }, 1000);

    function changeLocation() {
      const loc = prompt("আপনার জেলা ও পোস্টকোড লিখুন:", document.getElementById("userLocation").innerText);
      if (loc && loc.trim()) document.getElementById("userLocation").innerText = loc.trim();
    }

    /* Separate Business Account Login */
    function updateBizUI() {
      const btn = document.getElementById("headerBizBtn");
      const loggedOutArea = document.getElementById("bizLoggedOutArea");
      const activeArea = document.getElementById("bizActiveArea");

      if (businessAccount) {
        btn.innerText = "🏢 " + businessAccount.shopName.slice(0, 8);
        loggedOutArea.style.display = "none";
        activeArea.style.display = "block";
        document.getElementById("activeBizName").innerText = businessAccount.shopName;
        document.getElementById("activeBizPhone").innerText = "Business Mobile: " + businessAccount.phone;
        document.getElementById("activeBizLicense").innerText = businessAccount.license ? "License/ID: " + businessAccount.license : "Verified Seller Account";
        document.getElementById("studioBizLabel").innerText = `${businessAccount.shopName} (${businessAccount.phone})`;
      } else {
        btn.innerText = "🏢 Business";
        loggedOutArea.style.display = "block";
        activeArea.style.display = "none";
        resetBizLoginSteps();
      }
    }

    function openBusinessGateway() {
      updateBizUI();
      if (businessAccount) {
        openSellerModal();
      } else {
        document.getElementById("bizLoginModal").classList.add("active");
      }
    }

    function resetBizLoginSteps() {
      document.getElementById("bizStepDetails").style.display = "block";
      document.getElementById("bizStepOTP").style.display = "none";
      document.getElementById("bizDemoOtpBox").style.display = "none";
    }

    function sendBizOTP() {
      const shopName = document.getElementById("bizShopName").value.trim();
      const phone = document.getElementById("bizPhone").value.trim();
      if (!shopName) return alert("দয়া করে Business / Shop Name লিখুন।");
      if (!/^01[3-9]\d{8}$/.test(phone)) return alert("সঠিক ১১ ডিজিটের Business মোবাইল নম্বর দিন (যেমন: 01712345678)।");

      bizGeneratedOTP = String(Math.floor(1000 + Math.random() * 9000));
      document.getElementById("bizStepDetails").style.display = "none";
      document.getElementById("bizStepOTP").style.display = "block";
      const box = document.getElementById("bizDemoOtpBox");
      box.style.display = "block";
      box.innerHTML = `<strong>${shopName} (${phone})</strong> বিজনেস নম্বরে ডেমো OTP পাঠানো হয়েছে: <strong>${bizGeneratedOTP}</strong>`;
      document.getElementById("bizOtpInput").value = "";
    }

    function verifyBizOTP() {
      const entered = document.getElementById("bizOtpInput").value.trim();
      if (entered !== bizGeneratedOTP) return alert("ভুল Business OTP! সঠিক ৪ ডিজিটের OTP দিন।");

      const shopName = document.getElementById("bizShopName").value.trim();
      const license = document.getElementById("bizLicense").value.trim();
      const phone = document.getElementById("bizPhone").value.trim();

      businessAccount = { shopName, license, phone };
      localStorage.setItem("fbd_biz_account_v1", JSON.stringify(businessAccount));
      updateBizUI();
      closeModal("bizLoginModal");
      alert(`বিজনেস অ্যাকাউন্ট "${shopName}" সফলভাবে লগইন হয়েছে!`);
      openSellerModal();
    }

    function logoutBusiness() {
      businessAccount = null;
      localStorage.removeItem("fbd_biz_account_v1");
      updateBizUI();
      alert("Business Account থেকে লগআউট করা হয়েছে।");
    }

    /* Render Products */
    function renderProducts(list) {
      const grid = document.getElementById("productGrid");
      grid.innerHTML = list.map(p => {
        const isWished = wishlist.includes(p.id);
        const disc = calcDiscount(p.price, p.oldPrice);
        return `
        <div class="card">
          <button class="wish-btn" onclick="toggleWishlist(${p.id})">${isWished ? '❤️' : '🤍'}</button>
          <div>
            <div class="p-img" onclick="openPDP(${p.id})">
              <span class="discount-pill">${disc}</span>
              ${getProductMediaHTML(p, false)}
              ${p.video ? '<span class="vid-pill">▶ VIDEO</span>' : ''}
            </div>
            <div class="assured-badge">🛡️ f-Assured</div>
            <div class="seller-tag">Business: ${p.seller || "Flipkart BD Seller"}</div>
            <div class="p-title" onclick="openPDP(${p.id})">${p.name}</div>
            <div class="rating-row">
              <span class="rating-badge">${p.rating || 4.5} ★</span>
              <span class="rating-count">(${p.reviews || 120})</span>
            </div>
            <div class="price-row">
              <span class="price">৳${Number(p.price).toLocaleString()}</span>
              ${p.oldPrice ? `<span class="old-price">৳${Number(p.oldPrice).toLocaleString()}</span>` : ""}
            </div>
            <div class="replace-tag">🔄 ${p.replace || "7 Days Replacement"}</div>
          </div>
          <div>
            <div class="btn-group">
              <button class="btn-cart" onclick="addToCart(${p.id}, false)">Add Cart</button>
              <button class="btn-buy" onclick="addToCart(${p.id}, true)">Buy Now</button>
            </div>
            <div class="seller-manage-row">
              <button class="btn-edit" onclick="editProduct(${p.id})">✏️ Edit</button>
              <button class="btn-del" onclick="deleteProduct(${p.id})">🗑️</button>
            </div>
          </div>
        </div>
      `;
      }).join("");
    }

    function filterProducts() {
      const q = document.getElementById("searchInput").value.toLowerCase();
      currentList = products.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.cat.toLowerCase().includes(q) ||
        (p.seller && p.seller.toLowerCase().includes(q))
      );
      renderProducts(currentList);
    }

    function filterCat(cat) {
      document.getElementById("gridHeading").innerText = cat === "All" ? "সেরা ডিলসমূহ (Best Deals)" : `${cat} কালেকশন`;
      currentList = cat === "All" ? [...products] : products.filter(p => p.cat === cat);
      sortProducts();
    }

    function sortProducts() {
      const mode = document.getElementById("sortSelect").value;
      let sorted = [...currentList];
      if (mode === "low") sorted.sort((a, b) => a.price - b.price);
      else if (mode === "high") sorted.sort((a, b) => b.price - a.price);
      else if (mode === "rating") sorted.sort((a, b) => b.rating - a.rating);
      renderProducts(sorted);
    }

    /* Seller Post, Image/Video Upload, Edit & Delete (Protected by Business Account) */
    function requireBusinessAccount() {
      if (!businessAccount) {
        alert("প্রোডাক্ট পোস্ট বা এডিট করার জন্য আগে আলাদা Business Account-এ লগইন করুন।");
        updateBizUI();
        document.getElementById("bizLoginModal").classList.add("active");
        return false;
      }
      return true;
    }

    function openSellerModal() {
      if (!requireBusinessAccount()) return;
      resetSellerForm();
      renderSellerManageList();
      document.getElementById("sellerModal").classList.add("active");
    }

    function resetSellerForm() {
      document.getElementById("editProductId").value = "";
      document.getElementById("sellerModalTitle").innerText = "🛍️ Seller Studio - Product Post";
      document.getElementById("saveProdBtn").innerText = "Publish Product";
      document.getElementById("sellerName").value = businessAccount ? businessAccount.shopName : "";
      document.getElementById("prodName").value = "";
      document.getElementById("prodCat").value = "Mobile";
      document.getElementById("prodPrice").value = "";
      document.getElementById("prodOldPrice").value = "";
      document.getElementById("prodReplace").value = "7 Days Replacement";
      document.getElementById("prodImageFile").value = "";
      document.getElementById("prodImageUrl").value = "";
      document.getElementById("prodVideoFile").value = "";
      document.getElementById("prodVideoUrl").value = "";
      document.getElementById("prodEmoji").value = "📦";
      document.getElementById("prodSpecs").value = "";
      uploadedImageData = "";
      uploadedVideoData = "";
      previewMedia();
    }

    function handleImageUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(ev) {
        uploadedImageData = ev.target.result;
        document.getElementById("prodImageUrl").value = "";
        previewMedia();
      };
      reader.readAsDataURL(file);
    }

    function handleVideoUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      if (file.size > 12 * 1024 * 1024) {
        alert("ছোট ভিডিও (১২ MB এর নিচে) দিলে মোবাইলে দ্রুত লোড হবে।");
      }
      const reader = new FileReader();
      reader.onload = function(ev) {
        uploadedVideoData = ev.target.result;
        document.getElementById("prodVideoUrl").value = "";
        previewMedia();
      };
      reader.readAsDataURL(file);
    }

    function previewMedia() {
      const vid = uploadedVideoData || document.getElementById("prodVideoUrl").value.trim();
      const img = uploadedImageData || document.getElementById("prodImageUrl").value.trim();
      const emoji = document.getElementById("prodEmoji").value.trim() || "📦";
      const box = document.getElementById("previewContent");

      if (vid) {
        box.innerHTML = `<video src="${vid}" controls muted playsinline></video>`;
      } else if (img) {
        box.innerHTML = `<img src="${img}" alt="Preview">`;
      } else {
        box.innerHTML = `<span>${emoji}</span>`;
      }
    }

    function saveProductPost() {
      if (!requireBusinessAccount()) return;
      const editId = document.getElementById("editProductId").value;
      const seller = document.getElementById("sellerName").value.trim() || businessAccount.shopName;
      const name = document.getElementById("prodName").value.trim();
      const cat = document.getElementById("prodCat").value;
      const price = Number(document.getElementById("prodPrice").value);
      const oldPrice = Number(document.getElementById("prodOldPrice").value) || 0;
      const replace = document.getElementById("prodReplace").value;
      const image = uploadedImageData || document.getElementById("prodImageUrl").value.trim();
      const video = uploadedVideoData || document.getElementById("prodVideoUrl").value.trim();
      const icon = document.getElementById("prodEmoji").value.trim() || "📦";
      const specs = document.getElementById("prodSpecs").value.trim() || "Quality checked product by business seller.";

      if (!name || !price || price <= 0) {
        return alert("দয়া করে প্রোডাক্টের নাম এবং সঠিক দাম লিখুন।");
      }

      if (editId) {
        const idx = products.findIndex(p => p.id === Number(editId));
        if (idx !== -1) {
          products[idx] = {
            ...products[idx],
            seller, name, cat, price, oldPrice, replace,
            image: image || products[idx].image,
            video: video || products[idx].video,
            icon, specs
          };
          alert("প্রোডাক্টটি সফলভাবে এডিট / আপডেট হয়েছে!");
        }
      } else {
        const newProd = {
          id: Date.now(),
          seller, name, cat, price, oldPrice,
          rating: 4.5, reviews: 1,
          icon, image, video, replace, specs,
          userReviews: ["নতুন প্রোডাক্ট লিস্ট হয়েছে।"]
        };
        products.unshift(newProd);
        alert("নতুন প্রোডাক্ট ছবি/ভিডিওসহ সফলভাবে পোস্ট হয়েছে!");
      }

      persistProducts();
      currentList = [...products];
      renderProducts(currentList);
      renderSellerManageList();
      resetSellerForm();
    }

    function editProduct(id) {
      if (!requireBusinessAccount()) return;
      const p = products.find(item => item.id === id);
      if (!p) return;
      document.getElementById("sellerModal").classList.add("active");
      document.getElementById("editProductId").value = p.id;
      document.getElementById("sellerModalTitle").innerText = "✏️ Edit Product";
      document.getElementById("saveProdBtn").innerText = "Update Product";
      document.getElementById("sellerName").value = p.seller || businessAccount.shopName;
      document.getElementById("prodName").value = p.name;
      document.getElementById("prodCat").value = p.cat;
      document.getElementById("prodPrice").value = p.price;
      document.getElementById("prodOldPrice").value = p.oldPrice || "";
      document.getElementById("prodReplace").value = p.replace || "7 Days Replacement";
      uploadedImageData = p.image || "";
      uploadedVideoData = p.video || "";
      document.getElementById("prodImageUrl").value = p.image && !p.image.startsWith("data:") ? p.image : "";
      document.getElementById("prodVideoUrl").value = p.video && !p.video.startsWith("data:") ? p.video : "";
      document.getElementById("prodEmoji").value = p.icon || "📦";
      document.getElementById("prodSpecs").value = p.specs || "";
      previewMedia();
      renderSellerManageList();
      document.querySelector("#sellerModal .modal-box").scrollTop = 0;
    }

    function deleteProduct(id) {
      if (!requireBusinessAccount()) return;
      if (!confirm("আপনি কি এই প্রোডাক্টটি মুছে ফেলতে চান?")) return;
      products = products.filter(p => p.id !== id);
      wishlist = wishlist.filter(w => w !== id);
      document.getElementById("wishCount").innerText = wishlist.length;
      persistProducts();
      currentList = [...products];
      renderProducts(currentList);
      renderSellerManageList();
    }

    function renderSellerManageList() {
      const wrap = document.getElementById("sellerProductManageList");
      if (products.length === 0) {
        wrap.innerHTML = "<p style='font-size:12px; color:#777;'>কোনো প্রোডাক্ট নেই।</p>";
        return;
      }
      wrap.innerHTML = products.map(p => `
        <div class="seller-item-row">
          <div style="flex:1;">
            <div style="font-size:12.5px; font-weight:700;">${p.name}</div>
            <div style="font-size:11px; color:#388e3c;">৳${Number(p.price).toLocaleString()} • ${p.cat} ${p.video ? "• Video" : ""} ${p.image ? "• Photo" : ""}</div>
          </div>
          <button class="btn-edit" style="flex:none; padding:5px 9px;" onclick="editProduct(${p.id})">Edit</button>
          <button class="btn-del" onclick="deleteProduct(${p.id})">Delete</button>
        </div>
      `).join("");
    }

    /* Product Details Modal (PDP) */
    function openPDP(id) {
      const p = products.find(item => item.id === id);
      if (!p) return;
      const box = document.getElementById("pdpContent");
      const disc = calcDiscount(p.price, p.oldPrice);
      box.innerHTML = `
        <div class="modal-header">
          <h3 style="font-size:15px;">প্রোডাক্ট বিস্তারিত</h3>
          <button class="close-btn" onclick="closeModal('pdpModal')">✕</button>
        </div>
        <div class="pdp-hero">
          <span class="discount-pill">${disc}</span>
          ${getProductMediaHTML(p, true)}
        </div>
        <div class="assured-badge">🛡️ Flipkart BD Assured • Business: ${p.seller || "Flipkart BD"}</div>
        <h2 style="font-size:17px; margin-bottom:6px;">${p.name}</h2>
        <div class="rating-row">
          <span class="rating-badge">${p.rating || 4.5} ★</span>
          <span class="rating-count">${p.reviews || 120} Ratings & Reviews</span>
        </div>
        <div class="price-row" style="margin:8px 0;">
          <span class="price" style="font-size:20px;">৳${Number(p.price).toLocaleString()}</span>
          ${p.oldPrice ? `<span class="old-price" style="font-size:14px;">৳${Number(p.oldPrice).toLocaleString()}</span>` : ""}
        </div>
        <div class="replace-tag">🔄 ${p.replace || "7 Days Replacement"} | 🚚 ফ্রি ডেলিভারি ওভার ৳৫,০০০</div>
        <div class="spec-box">
          <strong>হাইলাইটস ও বিবরণ:</strong>
          <p style="margin-top:4px; color:#444; line-height:1.4;">${p.specs || ""}</p>
        </div>
        <div style="margin:10px 0;">
          <strong style="font-size:13px;">কাস্টমার রিভিউ:</strong>
          ${(p.userReviews || []).map(r => `<div class="review-item">⭐ "${r}"</div>`).join("")}
          <div style="display:flex; gap:6px; margin-top:8px;">
            <input type="text" id="newReviewInput" class="form-input" style="margin:0;" placeholder="আপনার রিভিউ লিখুন...">
            <button onclick="addReview(${p.id})" style="background:#2874f0; color:white; border:none; padding:0 12px; border-radius:4px; font-weight:bold;">Post</button>
          </div>
        </div>
        <div class="btn-group" style="margin-top:12px;">
          <button class="btn-cart" style="padding:11px; font-size:13px;" onclick="addToCart(${p.id}, false); closeModal('pdpModal');">Add to Cart</button>
          <button class="btn-buy" style="padding:11px; font-size:13px;" onclick="closeModal('pdpModal'); addToCart(${p.id}, true);">Buy Now</button>
          <button class="btn-edit" style="flex:none; padding:11px;" onclick="closeModal('pdpModal'); editProduct(${p.id});">✏️ Edit</button>
        </div>
      `;
      document.getElementById("pdpModal").classList.add("active");
    }

    function addReview(id) {
      const txt = document.getElementById("newReviewInput").value.trim();
      if (!txt) return;
      const p = products.find(item => item.id === id);
      p.userReviews.unshift(txt);
      p.reviews = (p.reviews || 0) + 1;
      persistProducts();
      openPDP(id);
      renderProducts(currentList);
    }

    /* Wishlist */
    function toggleWishlist(id) {
      if (wishlist.includes(id)) wishlist = wishlist.filter(w => w !== id);
      else wishlist.push(id);
      document.getElementById("wishCount").innerText = wishlist.length;
      renderProducts(currentList);
    }

    function renderWishlist() {
      const container = document.getElementById("wishlistItems");
      if (wishlist.length === 0) {
        container.innerHTML = "<p style='color:#777; font-size:13px;'>আপনার উইশলিস্টে কোনো প্রোডাক্ট নেই।</p>";
        return;
      }
      container.innerHTML = wishlist.map(id => {
        const p = products.find(item => item.id === id);
        if (!p) return "";
        return `
          <div class="cart-item">
            <div>
              <div style="font-size:13px; font-weight:600;">${p.icon || "📦"} ${p.name}</div>
              <div style="font-size:12px; color:#388e3c;">৳${Number(p.price).toLocaleString()}</div>
            </div>
            <div style="display:flex; gap:6px;">
              <button onclick="addToCart(${p.id}, true); closeModal('wishlistModal');" style="background:#fb641b; color:white; border:none; padding:5px 8px; border-radius:3px; font-size:11px; font-weight:bold;">Buy</button>
              <button onclick="toggleWishlist(${p.id}); renderWishlist();" style="color:red; border:none; background:none; font-weight:bold;">✕</button>
            </div>
          </div>
        `;
      }).join("");
    }

    /* Customer OTP Login */
    function sendOTP() {
      const phone = document.getElementById("loginPhone").value.trim();
      if (!/^01[3-9]\d{8}$/.test(phone)) {
        return alert("সঠিক ১১ ডিজিটের বাংলাদেশি মোবাইল নম্বর দিন (যেমন: 01712345678)।");
      }
      generatedOTP = String(Math.floor(1000 + Math.random() * 9000));
      document.getElementById("stepPhone").style.display = "none";
      document.getElementById("stepOTP").style.display = "block";
      const box = document.getElementById("demoOtpBox");
      box.style.display = "block";
      box.innerHTML = `<strong>${phone}</strong> নম্বরে ডেমো OTP পাঠানো হয়েছে: <strong>${generatedOTP}</strong>`;
      document.getElementById("otpInput").value = "";
    }

    function verifyOTP() {
      const entered = document.getElementById("otpInput").value.trim();
      if (entered !== generatedOTP) return alert("ভুল OTP! সঠিক ৪ ডিজিটের OTP দিন।");
      loggedInPhone = document.getElementById("loginPhone").value.trim();
      document.getElementById("custPhone").value = loggedInPhone;
      updateLoginUI();
      alert("সফলভাবে লগইন হয়েছে! নম্বর: " + loggedInPhone);
      closeModal("loginModal");
    }

    function changePhone() {
      document.getElementById("stepOTP").style.display = "none";
      document.getElementById("stepPhone").style.display = "block";
    }

    function logoutUser() {
      loggedInPhone = "";
      generatedOTP = "";
      document.getElementById("loginPhone").value = "";
      updateLoginUI();
    }

    function updateLoginUI() {
      const headerBtn = document.getElementById("headerLoginBtn");
      const loginFormArea = document.getElementById("loginFormArea");
      const profileArea = document.getElementById("profileArea");
      document.getElementById("coinCount").innerText = superCoins;
      document.getElementById("profileCoins").innerText = superCoins;

      if (loggedInPhone) {
        headerBtn.innerText = "👤 " + loggedInPhone.slice(-4);
        loginFormArea.style.display = "none";
        profileArea.style.display = "block";
        document.getElementById("loggedPhoneText").innerText = "মোবাইল: " + loggedInPhone;
      } else {
        headerBtn.innerText = "🔐 Login";
        loginFormArea.style.display = "block";
        profileArea.style.display = "none";
        document.getElementById("stepPhone").style.display = "block";
        document.getElementById("stepOTP").style.display = "none";
      }
    }

    /* Cart & Coupons */
    function addToCart(id, openCheckout) {
      const item = products.find(p => p.id === id);
      if (!item) return;
      cart.push(item);
      updateCartUI();
      if (openCheckout) openModal("cartModal");
    }

    function removeFromCart(index) {
      cart.splice(index, 1);
      updateCartUI();
    }

    function applyCoupon() {
      const code = document.getElementById("couponInput").value.trim().toUpperCase();
      const msg = document.getElementById("couponMsg");
      const subtotal = cart.reduce((sum, item) => sum + item.price, 0);

      if (subtotal === 0) {
        msg.style.color = "red";
        msg.innerText = "আগে কার্টে প্রোডাক্ট যোগ করুন!";
        return;
      }
      if (code === "BD100") {
        discountAmount = 100;
        appliedCoupon = "BD100";
        msg.style.color = "green";
        msg.innerText = "কুপন সফল! ৳১০০ ছাড় দেওয়া হয়েছে।";
      } else if (code === "FLIP500" && subtotal >= 2000) {
        discountAmount = 500;
        appliedCoupon = "FLIP500";
        msg.style.color = "green";
        msg.innerText = "কুপন সফল! ৳৫০০ ছাড় দেওয়া হয়েছে।";
      } else if (code === "SUPER50" && superCoins >= 50) {
        discountAmount = 50;
        appliedCoupon = "SUPER50";
        msg.style.color = "green";
        msg.innerText = "SuperCoins কুপন সফল! ৳৫০ ছাড় দেওয়া হয়েছে।";
      } else {
        discountAmount = 0;
        appliedCoupon = "";
        msg.style.color = "red";
        msg.innerText = "কুপন প্রযোজ্য নয়! BD100, FLIP500 (৳২০০০+) বা SUPER50 দিন।";
      }
      updateCartUI();
    }

    function updateCartUI() {
      document.getElementById("cartCount").innerText = cart.length;
      const cartDiv = document.getElementById("cartItems");
      const billBox = document.getElementById("billBox");

      if (cart.length === 0) {
        cartDiv.innerHTML = "<p style='color:#777; font-size:13px;'>আপনার কার্ট বর্তমানে খালি।</p>";
        billBox.innerHTML = "";
        discountAmount = 0;
        return;
      }

      cartDiv.innerHTML = cart.map((item, idx) => `
        <div class="cart-item">
          <div>
            <div style="font-size:13px; font-weight:600;">${item.icon || "📦"} ${item.name}</div>
            <div style="font-size:12px; color:#388e3c;">৳${Number(item.price).toLocaleString()}</div>
          </div>
          <button onclick="removeFromCart(${idx})" style="color:red; border:none; background:none; font-weight:bold; cursor:pointer;">Remove</button>
        </div>
      `).join("");

      const subtotal = cart.reduce((sum, item) => sum + item.price, 0);
      const delivery = subtotal >= 5000 ? 0 : 60;
      const total = Math.max(0, subtotal + delivery - discountAmount);

      billBox.innerHTML = `
        <div class="bill-row"><span>প্রোডাক্ট মূল্য (${cart.length}টি)</span><span>৳${subtotal.toLocaleString()}</span></div>
        <div class="bill-row"><span>ডেলিভারি চার্জ</span><span>${delivery === 0 ? 'FREE' : '৳' + delivery}</span></div>
        <div class="bill-row" style="color:green;"><span>কুপন ছাড় ${appliedCoupon ? '('+appliedCoupon+')' : ''}</span><span>- ৳${discountAmount}</span></div>
        <div class="bill-row bill-total"><span>সর্বমোট বিল</span><span>৳${total.toLocaleString()}</span></div>
      `;
    }

    function placeOrder() {
      if (cart.length === 0) return alert("কার্টে কোনো প্রোডাক্ট নেই!");
      const name = document.getElementById("custName").value.trim();
      const phone = document.getElementById("custPhone").value.trim();
      const address = document.getElementById("custAddress").value.trim();
      const payment = document.getElementById("payMethod").value;

      if (!name || !phone || !address) return alert("দয়া করে নাম, মোবাইল নম্বর এবং ঠিকানা পূরণ করুন।");

      const subtotal = cart.reduce((sum, item) => sum + item.price, 0);
      const delivery = subtotal >= 5000 ? 0 : 60;
      const total = Math.max(0, subtotal + delivery - discountAmount);
      const earned = Math.floor(total / 100);
      superCoins += earned;
      document.getElementById("coinCount").innerText = superCoins;

      const newOrder = {
        orderId: "FBD-" + Math.floor(100000 + Math.random() * 900000),
        items: [...cart],
        total, customer: name, phone, address, payment,
        status: "Order Confirmed",
        replaced: false
      };

      orders.unshift(newOrder);
      cart = [];
      discountAmount = 0;
      appliedCoupon = "";
      document.getElementById("couponInput").value = "";
      document.getElementById("couponMsg").innerText = "";
      updateCartUI();
      closeModal("cartModal");
      alert(`অভিনন্দন! অর্ডার সফল হয়েছে (ID: ${newOrder.orderId})। আপনি +${earned} SuperCoins জিতেছেন!`);
      openModal("orderModal");
    }

    function requestReplacement(index) {
      const reason = prompt("রিপ্লেসমেন্টের কারণ লিখুন:");
      if (reason && reason.trim() !== "") {
        orders[index].replaced = true;
        orders[index].status = "Replacement Requested (" + reason + ")";
        renderOrders();
        alert("আপনার রিপ্লেসমেন্ট রিকোয়েস্ট গ্রহণ করা হয়েছে!");
      }
    }

    function renderOrders() {
      const list = document.getElementById("orderList");
      if (orders.length === 0) {
        list.innerHTML = "<p style='color:#777; font-size:13px;'>এখনো কোনো অর্ডার করা হয়নি।</p>";
        return;
      }
      list.innerHTML = orders.map((o, idx) => `
        <div class="order-card">
          <div style="display:flex; justify-content:space-between; margin-bottom:5px;">
            <strong style="font-size:13px;">ID: ${o.orderId}</strong>
            <span class="order-status">${o.status}</span>
          </div>
          <div class="track-steps">
            <span>✓ Ordered</span><span>✓ Packed</span><span>🚚 In Transit</span><span>🏠 Delivery</span>
          </div>
          <div style="font-size:12px; color:#444; margin-bottom:4px;">পণ্য: ${o.items.map(i => i.name).join(", ")}</div>
          <div style="font-size:12px; color:#555;">মোট বিল: <strong>৳${o.total.toLocaleString()}</strong> (${o.payment})</div>
          <div style="font-size:11px; color:#777;">ঠিকানা: ${o.customer}, ${o.phone}, ${o.address}</div>
          ${!o.replaced
            ? `<button class="replace-btn" onclick="requestReplacement(${idx})">🔄 রিপ্লেসমেন্ট রিকোয়েস্ট করুন</button>`
            : `<div style="margin-top:6px; font-size:11px; color:#2874f0; font-weight:bold;">✓ রিপ্লেসমেন্ট প্রক্রিয়াধীন</div>`}
        </div>
      `).join("");
    }

    /* Helpline */
    function copyHelpline() {
      const num = document.getElementById("helplineNumber").innerText;
      if (navigator.clipboard) navigator.clipboard.writeText(num);
      alert("হেল্পলাইন নম্বর কপি হয়েছে: " + num);
    }

    function submitSupportTicket() {
      const oid = document.getElementById("helpOrderId").value.trim() || "N/A";
      const topic = document.getElementById("helpTopic").value;
      const msg = document.getElementById("helpMsg").value.trim();
      if (!msg) return alert("দয়া করে আপনার সমস্যা বা মেসেজ লিখুন।");

      tickets.unshift({
        id: "TKT-" + Math.floor(1000 + Math.random() * 9000),
        orderId: oid, topic, msg
      });
      document.getElementById("helpOrderId").value = "";
      document.getElementById("helpMsg").value = "";
      renderTickets();
      alert("আপনার সাপোর্ট মেসেজটি হেল্পলাইনে পাঠানো হয়েছে!");
    }

    function renderTickets() {
      const container = document.getElementById("ticketList");
      if (tickets.length === 0) {
        container.innerHTML = "";
        return;
      }
      container.innerHTML = "<h4 style='font-size:13px; margin:10px 0 6px;'>পাঠানো সাপোর্ট মেসেজসমূহ:</h4>" + tickets.map(t => `
        <div class="ticket-item">
          <strong>${t.id}</strong> • <span>${t.topic}</span> (Order: ${t.orderId})
          <div style="color:#444; margin-top:3px;">${t.msg}</div>
        </div>
      `).join("");
    }

    function openModal(id) {
      if (id === "loginModal") updateLoginUI();
      if (id === "cartModal") updateCartUI();
      if (id === "orderModal") renderOrders();
      if (id === "helplineModal") renderTickets();
      if (id === "wishlistModal") renderWishlist();
      if (id === "bizLoginModal") updateBizUI();
      document.getElementById(id).classList.add("active");
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove("active");
    }

    updateBizUI();
    renderProducts(currentList);
  </script>
</body>
</html>
