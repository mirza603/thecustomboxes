<script lang="ts">
  const testimonials = [
    {
      initials: 'JM', name: 'James Mitchell', rating: 5,
      text: 'OXO Packaging delivered exactly what we needed. The quality of the custom boxes was outstanding and the turnaround time was faster than expected. Highly recommend!'
    },
    {
      initials: 'SL', name: 'Sarah Lee', rating: 5,
      text: 'We\'ve been using OXO for over two years now. Consistent quality, great customer service, and the best prices we\'ve found. Our customers love the packaging!'
    },
    {
      initials: 'RK', name: 'Robert Kim', rating: 5,
      text: 'The free design support alone is worth choosing OXO. Their designers created exactly what we envisioned. The boxes arrived on time and looked amazing.'
    },
    {
      initials: 'AM', name: 'Angela Moore', rating: 5,
      text: 'Placed my first order and was blown away. The Kraft boxes were eco-friendly and perfectly printed. Will definitely order again for my bakery business.'
    },
    {
      initials: 'TC', name: 'Tom Clark', rating: 5,
      text: 'Excellent service from start to finish. Quick response, professional team, and the final product exceeded our expectations. Perfect for our CBD product line.'
    },
    {
      initials: 'NP', name: 'Nina Patel', rating: 5,
      text: 'OXO Packaging helped us launch our cosmetics brand with beautiful custom boxes. The quality is premium and the pricing is unbeatable at wholesale rates.'
    },
    {
      initials: 'DW', name: 'David Wilson', rating: 4,
      text: 'Really happy with the rigid boxes we ordered. Premium look and feel at a great price. Customer support was responsive throughout the entire process.'
    },
    {
      initials: 'LG', name: 'Laura Green', rating: 5,
      text: 'The window packaging came out perfectly. Customers can see our candles and it\'s boosted our retail sales significantly. Thank you OXO!'
    },
  ];
</script>

<section class="testi-sec" style="background:#f8f8f8;">
  <div class="container">
    <div class="text-center mb-5">
      <h4 class="text-uppercase" style="color:#919295;letter-spacing:1px;font-size:13px;font-weight:300;">HAPPY CUSTOMERS</h4>
      <span class="testi-span d-block" style="color:#002025;">What Our Customers Say</span>
      <hr style="width:50px;border-top:2px solid #900109;margin:20px auto;">
    </div>

    <div class="testi-carousel">
      <div class="testi-track">
        {#each [...testimonials, ...testimonials] as t, i}
          <div class="testi-card">
            <!-- Stars -->
            <div class="mb-3 d-flex gap-1">
              {#each Array(5) as _, j}
                <i class="fas fa-star" style="color:{j < t.rating ? '#fab900' : '#ddd'};font-size:14px;"></i>
              {/each}
            </div>
            <!-- Review text -->
            <p style="font-size:13px;color:#444;line-height:1.7;margin-bottom:20px;">"{t.text}"</p>
            <!-- User info -->
            <div class="d-flex align-items-center gap-3">
              <div class="user_profile d-flex align-items-center justify-content-center text-white fw-bold"
                style="background:#fab900;font-size:18px;flex-shrink:0;">
                {t.initials}
              </div>
              <div>
                <p class="mb-0" style="font-weight:700;font-size:14px;">{t.name}</p>
                <p class="mb-0" style="font-size:11px;color:#999;">Verified Customer</p>
              </div>
            </div>
          </div>
        {/each}
      </div>
    </div>

    <!-- Trust logos -->
    <div class="d-flex justify-content-center align-items-center gap-4 mt-5 flex-wrap">
      <a href="https://www.trustpilot.com/review/oxopackaging.com" target="_blank" rel="noopener">
        <img src="https://oxopackaging.com/assets/images/trustpilot.webp" alt="Trustpilot" height="40" loading="lazy" style="height:40px;width:auto;">
      </a>
      <a href="https://www.bbb.org/us/ca/newark/profile/boxes/oxo-packaging-1116-898818" target="_blank" rel="noopener">
        <img src="https://oxopackaging.com/assets/images/bbb.webp" alt="BBB" height="55" loading="lazy" style="height:55px;width:auto;">
      </a>
      <a href="https://www.google.com/search?q=oxo+packaging+reviews" target="_blank" rel="noopener">
        <img src="https://oxopackaging.com/assets/images/google-review.webp" alt="Google Reviews" height="40" loading="lazy" style="height:40px;width:auto;">
      </a>
    </div>
  </div>
</section>
