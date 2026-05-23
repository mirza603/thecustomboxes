<script lang="ts">
  const BASE = 'https://oxopackaging.com/assets/images';
  const reasons = [
    { img: `${BASE}/Layer-107.webp`,  title: 'Lowest Prices Guaranteed!',      desc: 'Prices you\'ll find nowhere! Scale your business with cost-efficient custom packaging without any compromise on quality.' },
    { img: `${BASE}/Layer-1001.webp`, title: 'Customer Satisfaction Above All!', desc: 'Our Customers Always Come First! Our CSRs are available 24/7. Feel free to get in touch.' },
    { img: `${BASE}/Layer-108.webp`,  title: 'Quick Turnaround Time',           desc: 'We offer fast production and delivery. Most orders ship within 10–12 business days after design approval.' },
    { img: `${BASE}/Layer-1100.webp`, title: 'Free Design Support',             desc: 'You visualize, and our exceptional team of designers makes that design a reality.' },
    { img: `${BASE}/no.webp`,         title: 'No Die & Plate Charges',          desc: 'Save more with zero die and plate charges on every order. Quality packaging doesn\'t have to break the bank.' },
    { img: `${BASE}/Layer-1002.webp`, title: 'Eco-Friendly Materials',          desc: 'We\'re only offering exquisite custom boxes made up of sustainable and eco-friendly materials.' },
  ];
</script>

<section class="why-sec r-c-before">
  <div class="container-fluid" style="padding: 0 7%;">
    <div class="row align-items-start">
      <div class="col-lg-6 col-md-12">
        <div class="hd-txt">
          <h4>WHY CHOOSE US</h4>
          <span class="d-block">Why Choose OXO Packaging?</span>
          <hr>
        </div>
        <div class="ready_to_start mb-3">Give your Sales a New Direction<br>with Custom Boxes Wholesale</div>
        <p class="ready_to_start_detail">
          OXO Packaging is the most trusted name in the custom packaging industry in the USA.
          We provide high-quality custom boxes at wholesale rates with free design, free shipping,
          and no die charges. Our state-of-the-art printing and packaging technology ensures
          every box reflects your brand perfectly.
        </p>
        <a href="#get-quote" class="btn-red px-4 py-3 d-inline-block mt-3" style="font-size:14px;font-weight:600;">
          Get Your Custom Boxes Now
        </a>
      </div>

      <div class="col-lg-6 col-md-12 why-sec-row">
        <div class="row g-3">
          {#each reasons as reason}
            <div class="col-12 col-sm-6">
              <div class="why-box d-flex align-items-start gap-3 bg-white p-3 rounded shadow-sm">
                <img src={reason.img} alt={reason.title} width="50" height="50" loading="lazy" style="width:50px;height:50px;object-fit:contain;flex-shrink:0;">
                <div>
                  <p class="why-span mb-1" style="font-size:15px;font-weight:700;">{reason.title}</p>
                  <p class="mb-0" style="font-size:12px;color:#555;line-height:1.5;">{reason.desc}</p>
                </div>
              </div>
            </div>
          {/each}
        </div>
      </div>
    </div>
  </div>
</section>
