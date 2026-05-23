<script lang="ts">
  const products = [
    { name: 'Rigid Boxes', img: 'https://oxopackaging.com/assets/categories/rigid-category2.webp', href: 'https://oxopackaging.com/rigid-boxes.html' },
    { name: 'Custom Mylar Bags', img: 'https://oxopackaging.com/assets/categories/custom mylar.webp', href: 'https://oxopackaging.com/mylar-bags.html' },
    { name: 'Coffee Packaging', img: 'https://oxopackaging.com/assets/categories/coffee packaging.webp', href: 'https://oxopackaging.com/coffee-packaging.html' },
    { name: 'Custom Kraft Boxes', img: 'https://oxopackaging.com/assets/categories/custom kraft boxes.webp', href: 'https://oxopackaging.com/kraft-boxes.html' },
    { name: 'Gable Boxes', img: 'https://oxopackaging.com/assets/categories/black-gable-packaging-boxes-WholeSale-Home.webp', href: 'https://oxopackaging.com/gable-boxes.html' },
    { name: 'Cosmetic Boxes', img: 'https://oxopackaging.com/assets/categories/Cosmetic-Boxes-wholesale.webp', href: 'https://oxopackaging.com/cosmetic-boxes.html' },
    { name: 'Candle Boxes', img: 'https://oxopackaging.com/assets/categories/custom-printed-candle-aromatherapy-packaging-boxes.webp', href: 'https://oxopackaging.com/candle-boxes.html' },
    { name: 'Soap Boxes', img: 'https://oxopackaging.com/assets/categories/custom-printed-soap-packaging-boxes.webp', href: 'https://oxopackaging.com/soap-boxes.html' },
    { name: 'Bakery Boxes', img: 'https://oxopackaging.com/assets/categories/custom-bakery-boxes.webp', href: 'https://oxopackaging.com/bakery-boxes.html' },
    { name: 'Display Boxes', img: 'https://oxopackaging.com/assets/categories/candy-display-boxes-Home-Page.webp', href: 'https://oxopackaging.com/display-boxes.html' },
    { name: 'Food Boxes', img: 'https://oxopackaging.com/assets/categories/custom-printed-food-packaging-boxes.webp', href: 'https://oxopackaging.com/food-boxes.html' },
    { name: 'Pillow Boxes', img: 'https://oxopackaging.com/assets/categories/custom-wholesale-pillow-packaging-Home-Page.webp', href: 'https://oxopackaging.com/pillow-boxes.html' },
    { name: 'Chocolate Boxes', img: 'https://oxopackaging.com/assets/categories/Custom-Printed-Bonbon-Boxes-Wholesale-Home.webp', href: 'https://oxopackaging.com/chocolate-boxes.html' },
    { name: 'Window Packaging', img: 'https://oxopackaging.com/assets/categories/custom-kraft-window-box-wholesale-Home.webp', href: 'https://oxopackaging.com/window-boxes.html' },
    { name: 'Gift Boxes', img: 'https://oxopackaging.com/assets/categories/custom-gift-boxes.webp', href: 'https://oxopackaging.com/gift-boxes.html' },
    { name: 'Tuck Boxes', img: 'https://oxopackaging.com/assets/categories/top-tuck-packaging-boxes-Home-Page.webp', href: 'https://oxopackaging.com/tuck-boxes.html' },
    { name: 'Trays & Sleeves', img: 'https://oxopackaging.com/assets/categories/rigid-sleeve-and-tray-packaging-boxes_15.webp', href: 'https://oxopackaging.com/tray-sleeve-boxes.html' },
    { name: 'Tin Packaging', img: 'https://oxopackaging.com/assets/categories/screw-top-tins-wholesale-homepage.webp', href: 'https://oxopackaging.com/tin-packaging.html' },
    { name: 'Tea Packaging', img: 'https://oxopackaging.com/assets/categories/2.webp', href: 'https://oxopackaging.com/tea-packaging.html' },
    { name: 'Christmas Boxes', img: 'https://oxopackaging.com/assets/categories/christmas-boxes.webp', href: 'https://oxopackaging.com/christmas-boxes.html' },
  ];
</script>

<section class="products py-5">
  <div class="container">
    <div class="text-center mb-4">
      <h2 class="home_page_h1">Your Custom Packaging Partner</h2>
      <p class="text-muted mt-2">Premium custom boxes for every industry — designed, printed & shipped across the USA.</p>
    </div>

    <div class="row g-3">
      {#each products as product}
        <div class="col-6 col-sm-4 col-md-3 col-lg-2">
          <a href={product.href} class="text-decoration-none">
            <div class="product-block shadow-sm rounded overflow-hidden bg-white">
              <img
                src={product.img}
                alt={product.name}
                loading="lazy"
                width="220"
                height="220"
                style="width:100%;height:160px;object-fit:cover;"
              >
              <div class="p-2 text-center">
                <p class="product-name mb-0" style="font-size:12px;">{product.name}</p>
              </div>
            </div>
          </a>
        </div>
      {/each}
    </div>

    <div class="text-center mt-4">
      <a href="https://oxopackaging.com/all-products" class="btn-red px-5 py-3 d-inline-block" style="font-size:14px;font-weight:600;">
        View All Products
      </a>
    </div>
  </div>
</section>
