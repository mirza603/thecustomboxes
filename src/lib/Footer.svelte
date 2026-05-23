<script lang="ts">
  let newsletter = $state({ email: '', submitted: false });

  function submitNewsletter(e: SubmitEvent) {
    e.preventDefault();
    if (newsletter.email.trim()) newsletter.submitted = true;
  }

  const infoLinks = [
    { name: 'About Us', href: 'https://oxopackaging.com/about-us.html' },
    { name: 'Blog', href: 'https://oxopackaging.com/blog' },
    { name: 'Case Studies', href: 'https://oxopackaging.com/case-studies' },
    { name: 'Reviews', href: 'https://oxopackaging.com/reviews' },
    { name: 'Portfolio', href: 'https://oxopackaging.com/portfolio' },
    { name: 'Privacy Policy', href: 'https://oxopackaging.com/privacy-policy.html' },
    { name: 'Terms & Conditions', href: 'https://oxopackaging.com/terms-conditions.html' },
    { name: 'Sitemap', href: 'https://oxopackaging.com/sitemap.xml' },
  ];

  const productLinks = [
    { name: 'Rigid Boxes', href: 'https://oxopackaging.com/rigid-boxes.html' },
    { name: 'Kraft Boxes', href: 'https://oxopackaging.com/kraft-boxes.html' },
    { name: 'Cosmetic Boxes', href: 'https://oxopackaging.com/cosmetic-boxes.html' },
    { name: 'Candle Boxes', href: 'https://oxopackaging.com/candle-boxes.html' },
    { name: 'Soap Boxes', href: 'https://oxopackaging.com/soap-boxes.html' },
    { name: 'Display Boxes', href: 'https://oxopackaging.com/display-boxes.html' },
    { name: 'Mailer Boxes', href: 'https://oxopackaging.com/mailer-boxes.html' },
    { name: 'Gable Boxes', href: 'https://oxopackaging.com/gable-boxes.html' },
    { name: 'Pillow Boxes', href: 'https://oxopackaging.com/pillow-boxes.html' },
    { name: 'Food Boxes', href: 'https://oxopackaging.com/food-boxes.html' },
    { name: 'CBD Boxes', href: 'https://oxopackaging.com/cbd-boxes.html' },
    { name: 'Mylar Bags', href: 'https://oxopackaging.com/mylar-bags.html' },
  ];

  const footerProducts = [
    { name: 'Rigid Boxes', img: 'https://oxopackaging.com/assets/categories/rigid-category2.webp', href: 'https://oxopackaging.com/rigid-boxes.html' },
    { name: 'Cosmetic Boxes', img: 'https://oxopackaging.com/assets/categories/Cosmetic-Boxes-wholesale.webp', href: 'https://oxopackaging.com/cosmetic-boxes.html' },
    { name: 'Kraft Boxes', img: 'https://oxopackaging.com/assets/categories/custom kraft boxes.webp', href: 'https://oxopackaging.com/kraft-boxes.html' },
    { name: 'Candle Boxes', img: 'https://oxopackaging.com/assets/categories/custom-printed-candle-aromatherapy-packaging-boxes.webp', href: 'https://oxopackaging.com/candle-boxes.html' },
    { name: 'Bakery Boxes', img: 'https://oxopackaging.com/assets/categories/custom-bakery-boxes.webp', href: 'https://oxopackaging.com/bakery-boxes.html' },
    { name: 'Gift Boxes', img: 'https://oxopackaging.com/assets/categories/custom-gift-boxes.webp', href: 'https://oxopackaging.com/gift-boxes.html' },
  ];
</script>

<!-- Footer Products Strip -->
<section class="py-4" style="background:#fff;border-top:1px solid #eee;">
  <div class="container">
    <h5 class="text-center mb-4" style="font-weight:700;font-size:16px;text-transform:uppercase;letter-spacing:1px;">Popular Products</h5>
    <div class="row g-3 justify-content-center">
      {#each footerProducts as p}
        <div class="col-6 col-sm-4 col-md-2">
          <a href={p.href} class="text-decoration-none d-block text-center">
            <img src={p.img} alt={p.name} loading="lazy" width="140" height="140"
              style="width:100%;height:110px;object-fit:cover;border-radius:6px;">
            <p style="font-size:11px;font-weight:600;margin-top:6px;color:#2e2e2e;">{p.name}</p>
          </a>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- Main Footer -->
<section class="footer py-5" style="background:#fff;border-top:2px solid #f3f3f3;">
  <div class="container">
    <div class="row g-4">

      <!-- Logo & Info -->
      <div class="col-lg-3 col-md-6">
        <a href="https://oxopackaging.com">
          <img src="https://oxopackaging.com/assets/images/logo1_1.webp" alt="OXO Packaging" width="180" height="50" loading="lazy"
            style="width:180px;height:auto;margin-bottom:16px;" class="footer-logo">
        </a>
        <p style="font-size:13px;color:#555;line-height:1.7;">
          OXO Packaging is a leading provider of custom packaging boxes in the USA. We offer premium quality
          custom boxes at wholesale rates with free design and fast shipping.
        </p>
        <!-- Social Icons -->
        <div class="d-flex gap-2 mt-3">
          <a href="https://www.facebook.com/OXOPackaging/" target="_blank" rel="noopener"
            style="background:#fab900;color:#fff;width:35px;height:35px;border-radius:50%;display:flex;align-items:center;justify-content:center;" aria-label="Facebook">
            <i class="fab fa-facebook-f"></i>
          </a>
          <a href="https://twitter.com/oxopackaging" target="_blank" rel="noopener"
            style="background:#fab900;color:#fff;width:35px;height:35px;border-radius:50%;display:flex;align-items:center;justify-content:center;" aria-label="Twitter">
            <i class="fab fa-twitter"></i>
          </a>
          <a href="https://www.instagram.com/oxopackaging/" target="_blank" rel="noopener"
            style="background:#fab900;color:#fff;width:35px;height:35px;border-radius:50%;display:flex;align-items:center;justify-content:center;" aria-label="Instagram">
            <i class="fab fa-instagram"></i>
          </a>
          <a href="https://www.linkedin.com/company/oxo-packaging" target="_blank" rel="noopener"
            style="background:#fab900;color:#fff;width:35px;height:35px;border-radius:50%;display:flex;align-items:center;justify-content:center;" aria-label="LinkedIn">
            <i class="fab fa-linkedin-in"></i>
          </a>
          <a href="https://www.youtube.com/channel/UCuZFPozMCr2H6XkfY5tB0Aw" target="_blank" rel="noopener"
            style="background:#fab900;color:#fff;width:35px;height:35px;border-radius:50%;display:flex;align-items:center;justify-content:center;" aria-label="YouTube">
            <i class="fab fa-youtube"></i>
          </a>
        </div>
      </div>

      <!-- Information Links -->
      <div class="col-lg-2 col-md-6 col-6">
        <p class="heading-footer">Information</p>
        <ul class="list-unstyled">
          {#each infoLinks as link}
            <li class="mb-1"><a href={link.href} style="font-size:12px;color:#555;">{link.name}</a></li>
          {/each}
        </ul>
      </div>

      <!-- Packaging Products Links -->
      <div class="col-lg-2 col-md-6 col-6">
        <p class="heading-footer">Packaging Products</p>
        <ul class="list-unstyled">
          {#each productLinks as link}
            <li class="mb-1"><a href={link.href} style="font-size:12px;color:#555;">{link.name}</a></li>
          {/each}
        </ul>
      </div>

      <!-- Contact & Newsletter -->
      <div class="col-lg-5 col-md-12">
        <p class="heading-footer contact_us">Contact Us</p>
        <div class="d-flex align-items-center mb-3">
          <i class="fas fa-map-marker-alt icon-footer text-white"></i>
          <span class="text-darks" style="font-size:13px;">39899 Balentine Drive Suite 200, Newark, CA 94560</span>
        </div>
        <div class="d-flex align-items-center mb-3">
          <i class="fas fa-phone-alt icon-footer text-white"></i>
          <a href="tel:(510) 500-9533" class="text-darks" style="font-size:13px;">(510) 500-9533</a>
        </div>
        <div class="d-flex align-items-center mb-4">
          <i class="far fa-envelope icon-footer text-white"></i>
          <a href="mailto:sales@oxopackaging.com" class="text-darks" style="font-size:13px;">sales@oxopackaging.com</a>
        </div>

        <!-- Newsletter -->
        <p class="heading-footer" style="font-size:14px;">Subscribe to Newsletter</p>
        {#if newsletter.submitted}
          <p style="color:#fab900;font-weight:600;font-size:13px;">✓ Thank you for subscribing!</p>
        {:else}
          <form onsubmit={submitNewsletter} class="d-flex gap-2">
            <input
              type="email"
              class="form-control"
              placeholder="Enter your email"
              bind:value={newsletter.email}
              style="font-size:13px;"
            >
            <button type="submit" class="btn-qty px-3 py-2" style="white-space:nowrap;width:auto;font-size:12px;">Subscribe</button>
          </form>
        {/if}

        <!-- Payment Icons -->
        <div class="d-flex align-items-center mt-3 flex-wrap gap-2">
          <span class="paymentfooter" style="font-size:12px;font-weight:600;">Secure Payment:</span>
          <img src="https://oxopackaging.com/assets/images/payment-icons.webp" alt="Payment Methods" height="30" loading="lazy" style="height:30px;width:auto;">
        </div>
      </div>

    </div>
  </div>
</section>

<!-- Footer Bottom Bar -->
<div class="footbg">
  <div class="container">
    <div class="row align-items-center py-2">
      <div class="col-md-8">
        <p class="mb-0" style="font-size:12px;color:#555;">
          © {new Date().getFullYear()} OXO Packaging. All Rights Reserved. |
          <a href="https://oxopackaging.com/privacy-policy.html" style="color:#555;">Privacy Policy</a> |
          <a href="https://oxopackaging.com/terms-conditions.html" style="color:#555;">Terms & Conditions</a>
        </p>
      </div>
      <div class="col-md-4 text-md-end mt-2 mt-md-0">
        <img src="https://oxopackaging.com/assets/images/ssl-secure.webp" alt="SSL Secure" height="30" loading="lazy" style="height:30px;width:auto;">
      </div>
    </div>
  </div>
</div>
