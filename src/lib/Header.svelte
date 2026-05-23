<script lang="ts">
  let mobileNavOpen = $state(false);

  const BASE = 'https://oxopackaging.com';
  const ICON = `${BASE}/assets/categories-icon`;
  const IMG  = `${BASE}/assets/images`;

  const industryLinks = [
    { name: 'Apparel Boxes',    href: `${BASE}/apparel-boxes.html`,           icon: `${ICON}/custom-printed-apparel-packaging-boxes_icon.webp` },
    { name: 'Auto Parts',       href: `${BASE}/auto-parts-packaging.html`,    icon: `${ICON}/auto-parts.png` },
    { name: 'Bakery Boxes',     href: `${BASE}/bakery-boxes.html`,            icon: `${ICON}/custom-bakery-boxes_icon.webp` },
    { name: 'Bottle Boxes',     href: `${BASE}/bottle-boxes.html`,            icon: `${ICON}/I-CON.png` },
    { name: 'Candle Boxes',     href: `${BASE}/candle-boxes.html`,            icon: `${ICON}/custom-printed-candle-aromatherapy-packaging-boxes_icon.webp` },
    { name: 'CBD Boxes',        href: `${BASE}/cbd-boxes.html`,               icon: `${ICON}/cbd-packaging_icon.webp` },
    { name: 'Cereal Boxes',     href: `${BASE}/cereal-boxes.html`,            icon: `${ICON}/cereal-boxes_icon.webp` },
    { name: 'Chocolate Boxes',  href: `${BASE}/chocolate-boxes.html`,         icon: `${ICON}/chocolate-boxes_icon.webp` },
    { name: 'Christmas Boxes',  href: `${BASE}/christmas-boxes.html`,         icon: `${ICON}/custom-christmas-gift-packaging-boxes_icon.webp` },
    { name: 'Cigarette Boxes',  href: `${BASE}/cigarette-boxes.html`,         icon: `${ICON}/custom-cigarette-packaging-boxes_icon.webp` },
    { name: 'Coffee Packaging', href: `${BASE}/coffee-packaging.html`,        icon: `${ICON}/coffee.webp` },
    { name: 'Cosmetic Boxes',   href: `${BASE}/cosmetic-boxes.html`,          icon: `${ICON}/custom-printed-cosmetic-packaging-boxes_icon.webp` },
    { name: 'Electronics Boxes',href: `${BASE}/electronics-packaging.html`,   icon: `${ICON}/electronics.png` },
    { name: 'Food Boxes',       href: `${BASE}/food-boxes.html`,              icon: `${ICON}/custom-printed-food-packaging-boxes_icon.webp` },
    { name: 'Gift Boxes',       href: `${BASE}/custom-gift-boxes.html`,       icon: `${ICON}/custom-gift-boxes_icon.webp` },
    { name: 'Hardware Boxes',   href: `${BASE}/hardware-packaging.html`,      icon: `${ICON}/hardware.png` },
    { name: 'Health Boxes',     href: `${BASE}/health-boxes.html`,            icon: `${ICON}/custom-printed-health-packaging-boxes_icon.webp` },
    { name: 'Hemp Boxes',       href: `${BASE}/hemp-boxes.html`,              icon: `${ICON}/hemp-boxes_icon.webp` },
    { name: 'Holiday Boxes',    href: `${BASE}/holiday-packaging.html`,       icon: `${ICON}/gift_Box1.webp` },
    { name: 'Jewelry Boxes',    href: `${BASE}/custom-jewelry-boxes.html`,    icon: `${ICON}/custom-printed-jewellery-gift-packaging-boxes_icon.webp` },
    { name: 'Phrma Boxes',      href: `${BASE}/pharmaceutical-packaging.html`,icon: `${ICON}/medicine-boxes.png` },
    { name: 'Pizza Boxes',      href: `${BASE}/pizza-boxes.html`,             icon: `${ICON}/pizza-boxes_icon.webp` },
    { name: 'Pre Roll Boxes',   href: `${BASE}/pre-roll-boxes.html`,          icon: `${ICON}/custom-printed-pre-roll-packaging-boxes_icon.webp` },
    { name: 'Product Boxes',    href: `${BASE}/custom-product-boxes.html`,    icon: `${ICON}/custom product boxes1.webp` },
    { name: 'Retail Boxes',     href: `${BASE}/retail-boxes.html`,            icon: `${ICON}/custom-printed-retail-wholesales-packaging-boxes_icon.webp` },
    { name: 'Shipping Boxes',   href: `${BASE}/shipping-boxes.html`,          icon: `${ICON}/Untitled-1.png` },
    { name: 'Soap Boxes',       href: `${BASE}/soap-boxes.html`,              icon: `${ICON}/custom-printed-soap-packaging-boxes_icon.webp` },
    { name: 'Spice Packaging',  href: `${BASE}/spice-packaging.html`,         icon: `${ICON}/spice packaging.png` },
    { name: 'Sports Boxes',     href: `${BASE}/sports-boxes.html`,            icon: `${ICON}/custom-printed-sports-packaging-boxes_icon.webp` },
    { name: 'Stationery Boxes', href: `${BASE}/stationery-boxes.html`,        icon: `${ICON}/stationery-boxes.png` },
    { name: 'Tea Packaging',    href: `${BASE}/tea-packaging.html`,           icon: `${ICON}/tea-packaging-oxo.webp` },
    { name: 'Vape Boxes',       href: `${BASE}/vape-boxes.html`,              icon: `${ICON}/vape-packaging-boxes_icon.webp` },
  ];

  const materialLinks = [
    { name: 'Cardboard Boxes',    href: `${BASE}/cardboard-boxes.html` },
    { name: 'Corrugated Boxes',   href: `${BASE}/corrugated-boxes.html` },
    { name: 'Rigid Boxes',        href: `${BASE}/rigid-boxes.html` },
    { name: 'Custom Kraft Boxes', href: `${BASE}/kraft-boxes.html` },
    { name: 'Tin Packaging',      href: `${BASE}/tin-packaging.html` },
    { name: 'Poly Bags',          href: `${BASE}/poly-bags.html` },
    { name: 'Cosmetic Jars',      href: `${BASE}/cosmetic-jars.html` },
  ];

  const styleLinks = [
    { name: 'Custom Hang Tags',   href: `${BASE}/hang-tags.html`,                   icon: `${ICON}/custom-printed-hang-tags_icon.webp` },
    { name: 'Custom Mylar Bags',  href: `${BASE}/mylar-bags.html`,                  icon: `${ICON}/mylar1.webp` },
    { name: 'Custom Paper Bags',  href: `${BASE}/paper-bags.html`,                  icon: `${ICON}/paper-bag.webp` },
    { name: 'Custom Tote Bag',    href: `${BASE}/custom-tote-bag.html`,             icon: `${ICON}/tote-bag.webp` },
    { name: 'Custom Tuck Boxes',  href: `${BASE}/tuck-boxes.html`,                  icon: `${ICON}/tuck boxes (1).webp` },
    { name: 'Display Boxes',      href: `${BASE}/display-boxes.html`,               icon: `${ICON}/custom-printed-display-packaging-boxes_icon.webp` },
    { name: 'Favor Boxes',        href: `${BASE}/favor-boxes.html`,                 icon: `${ICON}/favor boxes.png` },
    { name: 'Gable Boxes',        href: `${BASE}/gable-boxes.html`,                 icon: `${ICON}/gable-boxes.webp` },
    { name: 'Labels & Stickers',  href: `${BASE}/labels-and-stickers.html`,         icon: `${ICON}/label and stickers (1).webp` },
    { name: 'Mailer Boxes',       href: `${BASE}/mailer-boxes.html`,                icon: `${ICON}/mailer-box.webp` },
    { name: 'Pillow Boxes',       href: `${BASE}/pillow-boxes.html`,                icon: `${ICON}/pillow boxes.webp` },
    { name: 'Round Boxes',        href: `${BASE}/custom-round-boxes.html`,          icon: `${ICON}/round boxes (1).webp` },
    { name: 'Spouted Pouches',    href: `${BASE}/spouted-pouches.html`,             icon: `${ICON}/spout pouch (1).webp` },
    { name: 'Trays and Sleeves',  href: `${BASE}/tray-and-sleeves.html`,            icon: `${ICON}/sleeve-and-tray.webp` },
    { name: 'Tube Packaging',     href: `${BASE}/tube-packaging.html`,              icon: `${ICON}/tube packaging (1).webp` },
    { name: 'Window Packaging',   href: `${BASE}/window-packaging-boxes.html`,      icon: `${ICON}/window packaging boxes (2).webp` },
    { name: 'Wrapping Paper',     href: `${BASE}/wrapping-paper.html`,              icon: `${ICON}/wrapping paper2.webp` },
  ];

  function openNav() { mobileNavOpen = true; }
  function closeNav() { mobileNavOpen = false; }
</script>

<!-- Mobile Off-canvas Nav -->
{#if mobileNavOpen}
  <div class="offcanvas-overlay" role="button" tabindex="0" onclick={closeNav} onkeydown={(e) => e.key === 'Escape' && closeNav()} style="position:fixed;inset:0;background:rgba(0,0,0,0.5);z-index:10000;"></div>
  <div class="offcanvas-nav" style="position:fixed;top:0;left:0;width:290px;height:100%;background:#fff;z-index:10001;overflow-y:auto;padding:20px;">
    <button onclick={closeNav} style="position:absolute;top:12px;right:12px;background:none;border:none;font-size:24px;cursor:pointer;">✕</button>
    <a href="https://oxopackaging.com">
      <img src="https://oxopackaging.com/assets/images/logo1_1.webp" alt="OXO Packaging" style="width:160px;margin-bottom:20px;">
    </a>
    <div class="accordion" id="mobileAccordion">
      <div class="accordion-item border-0 mb-1">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed py-2" type="button" data-bs-toggle="collapse" data-bs-target="#mob-industry" style="font-size:13px;font-weight:600;color:#2e2e2e!important;background:#f5f5f5!important;">
            Boxes by Industry
          </button>
        </h2>
        <div id="mob-industry" class="accordion-collapse collapse">
          <div class="accordion-body p-2">
            {#each industryLinks as link}
              <a href={link.href} class="d-block py-1" style="font-size:12px;color:#333;">{link.name}</a>
            {/each}
          </div>
        </div>
      </div>
      <div class="accordion-item border-0 mb-1">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed py-2" type="button" data-bs-toggle="collapse" data-bs-target="#mob-material" style="font-size:13px;font-weight:600;color:#2e2e2e!important;background:#f5f5f5!important;">
            Boxes by Material
          </button>
        </h2>
        <div id="mob-material" class="accordion-collapse collapse">
          <div class="accordion-body p-2">
            {#each materialLinks as link}
              <a href={link.href} class="d-block py-1" style="font-size:12px;color:#333;">{link.name}</a>
            {/each}
          </div>
        </div>
      </div>
      <div class="accordion-item border-0 mb-1">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed py-2" type="button" data-bs-toggle="collapse" data-bs-target="#mob-style" style="font-size:13px;font-weight:600;color:#2e2e2e!important;background:#f5f5f5!important;">
            Boxes by Style
          </button>
        </h2>
        <div id="mob-style" class="accordion-collapse collapse">
          <div class="accordion-body p-2">
            {#each styleLinks as link}
              <a href={link.href} class="d-block py-1" style="font-size:12px;color:#333;">{link.name}</a>
            {/each}
          </div>
        </div>
      </div>
      <a href="https://oxopackaging.com" class="d-block py-2 px-2" style="font-size:13px;font-weight:600;color:#2e2e2e;">Home</a>
      <a href="https://oxopackaging.com/blog" class="d-block py-2 px-2" style="font-size:13px;font-weight:600;color:#2e2e2e;">Blog</a>
      <a href="https://oxopackaging.com/case-studies" class="d-block py-2 px-2" style="font-size:13px;font-weight:600;color:#2e2e2e;">Case Studies</a>
      <a href="https://oxopackaging.com/reviews.html" class="d-block py-2 px-2" style="font-size:13px;font-weight:600;color:#2e2e2e;">Reviews</a>
      <a href="https://oxopackaging.com/portfolio.html" class="d-block py-2 px-2" style="font-size:13px;font-weight:600;color:#2e2e2e;">Portfolio</a>
      <div class="mt-3">
        <a href="#get-quote" class="btn-red py-2 px-4 d-inline-block" onclick={closeNav}>Get a Quote</a>
      </div>
    </div>
  </div>
{/if}

<!-- ===== TOP WHITE BAR (desktop) ===== -->
<header class="text-center sticky-top bg-white d-none d-lg-block border-bottom">
  <div class="container">
    <div class="row py-2 align-items-center">
      <div class="col-md-3 d-flex align-items-center">
        <a class="navbar-brand" href="https://oxopackaging.com">
          <img class="default-logo1 px-3" src="{IMG}/logo1_1.webp" width="223" height="45" alt="OXO Packaging">
        </a>
      </div>
      <div class="col-md-6 text-center">
        <i class="fas fa-phone-alt icon-bg px-2 py-2 text-white"></i>
        <a href="tel:(510) 500-9533" class="text-dark mediumbold px-2">(510) 500-9533</a>
        <span class="fontsize22">|</span>
        <i class="far fa-envelope icon-bg px-2 py-2 text-white ms-2"></i>
        <a href="mailto:sales@oxopackaging.com" class="text-dark mediumbold px-2">sales@oxopackaging.com</a>
      </div>
      <div class="col-md-3 text-end d-flex align-items-center justify-content-end gap-2">
        <a target="_blank" href="https://api.whatsapp.com/send?phone=15105009533&text=Hi, I'm looking for customize boxes.">
          <img src="{IMG}/wplogo.webp" alt="WhatsApp OXO Packaging" width="40" height="40">
        </a>
        <a class="btn-red px-4 py-2 rounded" href="#get-quote" style="white-space:nowrap;">Get Quote</a>
      </div>
    </div>
  </div>
</header>

<!-- ===== MOBILE TOP BAR ===== -->
<div class="header d-lg-none d-flex align-items-center px-3">
  <i class="fas fa-phone-alt icon-bg px-1 py-1 text-white me-1"></i>
  <a href="tel:(510) 500-9533" class="text-white mediumbold px-2">(510) 500-9533</a>
  <span class="fontsize22 text-white">|</span>
  <i class="far fa-envelope icon-bg px-1 py-1 text-white me-1 ms-1"></i>
  <a href="mailto:sales@oxopackaging.com" class="text-white mediumbold px-2">sales@oxopackaging.com</a>
</div>

<!-- ===== MAIN NAVBAR ===== -->
<nav class="navbar navbar-expand-lg navbar-light sticky-top shadow p-3 custom-menu bg-nav mobile_nav_padding" style="z-index:999;">
  <div class="container">

    <!-- Logo (mobile only – desktop logo is in top bar) -->
    <a class="navbar-brand displaynonem d-lg-none" href="https://oxopackaging.com">
      <img class="default-logo1" src="{IMG}/logo1_1.webp" width="180" height="45" alt="OXO Packaging" style="filter:brightness(0) invert(1);">
    </a>

    <!-- WhatsApp mobile -->
    <a target="_blank" class="d-lg-none me-1" href="https://api.whatsapp.com/send?phone=15105009533&text=Hi, I'm looking for customize boxes.">
      <img src="{IMG}/Logo-WhatsApp copy.png" alt="WhatsApp" width="36" height="36">
    </a>

    <!-- Hamburger -->
    <button class="navbar-toggler border-0" type="button" onclick={openNav} aria-label="Toggle navigation">
      <img src="{IMG}/1812743-200.webp" height="28" width="20" alt="menu">
    </button>

    <!-- Desktop Nav -->
    <div class="collapse navbar-collapse" id="main_nav">
      <ul class="navbar-nav col-12 col-lg-auto me-lg-auto mb-2 justify-content-center mb-md-0">

        <li class="nav-item active mx-1">
          <a class="nav-link" href="https://oxopackaging.com">Home</a>
        </li>

        <!-- Boxes by Industry megamenu -->
        <li class="nav-item mx-1 dropdown has-megamenu menga-menu-bullets">
          <a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">
            Boxes by industry <i class="fas fa-angle-down colorbg" aria-hidden="true"></i>
          </a>
          <div class="dropdown-menu megamenu" role="menu">
            <div class="row rowfafari g-3">
              {#each industryLinks as link}
                <div class="col-lg-2 border-right col-md-3 px-2">
                  <div class="col-megamenu">
                    <ul class="list-unstyled megamenu-ul">
                      <li class="py-2">
                        <a class="py-3 px-2" href={link.href}>
                          <img src={link.icon} style="margin-right:9px;width:30px;height:30px;object-fit:contain;" alt={link.name}>
                          {link.name}
                        </a>
                      </li>
                    </ul>
                  </div>
                </div>
              {/each}
            </div>
          </div>
        </li>

        <!-- Boxes by Material dropdown -->
        <li class="nav-item dropdown mx-1">
          <a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">
            Boxes By Material <i class="fas fa-angle-down colorbg" aria-hidden="true"></i>
          </a>
          <div class="dropdown-menu" role="menu">
            <div class="row">
              <ul class="list-unstyled">
                {#each materialLinks as link}
                  <li><a href={link.href}>{link.name}</a></li>
                {/each}
              </ul>
            </div>
          </div>
        </li>

        <!-- Boxes by Style megamenu -->
        <li class="nav-item dropdown mx-1 has-megamenu menga-menu-bullets">
          <a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">
            Boxes By Style <i class="fas fa-angle-down colorbg"></i>
          </a>
          <div class="dropdown-menu megamenu" role="menu">
            <div class="row rowfafari g-3">
              {#each styleLinks as link}
                <div class="col-lg-2 border-right col-md-3 px-2">
                  <div class="col-megamenu">
                    <ul class="list-unstyled megamenu-ul">
                      <li class="py-2">
                        <a class="py-3 px-2" href={link.href}>
                          <img src={link.icon} style="margin-right:9px;width:30px;height:30px;object-fit:contain;" alt={link.name}>
                          {link.name}
                        </a>
                      </li>
                    </ul>
                  </div>
                </div>
              {/each}
            </div>
          </div>
        </li>

        <li class="nav-item mx-1"><a class="nav-link" href="https://oxopackaging.com/blog">Blog</a></li>
        <li class="nav-item mx-1"><a class="nav-link" href="https://oxopackaging.com/case-studies">Case Studies</a></li>
        <li class="nav-item mx-1"><a class="nav-link" href="https://oxopackaging.com/reviews.html">Reviews</a></li>

      </ul>

      <!-- Right: search + portfolio -->
      <ul class="navbar-nav col-12 col-lg-auto mb-3 mb-lg-0 me-lg-3">
        <span class="res-search px-3">
          <a href="https://oxopackaging.com/search">
            <img width="25" height="25" src="{IMG}/search-icon-header.webp" alt="Search" style="width:25px;height:auto;">
          </a>
        </span>
        <li class="nav-item mx-1 py-3">
          <a class="nav-link btn-warning btns" href="https://oxopackaging.com/portfolio.html" style="transition:none !important;">Portfolio</a>
        </li>
      </ul>
    </div>

  </div>
</nav>
