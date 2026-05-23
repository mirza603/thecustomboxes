<script lang="ts">
  const BASE = 'https://oxopackaging.com/assets/images';
  const features = [
    { img: `${BASE}/no.webp`,           label: 'No Die &\nPlate Charges' },
    { img: `${BASE}/high.webp`,         label: 'Quick\nTurnaround Time' },
    { img: `${BASE}/15-business.webp`,  label: 'Free\nShipping' },
    { img: `${BASE}/starting.webp`,     label: 'Starting From\n50 Boxes' },
    { img: `${BASE}/custom.webp`,       label: 'Customize Size\n& Style' },
    { img: `${BASE}/ellipse.webp`,      label: 'Free Graphic\nDesigning' },
  ];
</script>

<section class="section-bg py-5">
  <div class="container">
    <div class="text-center mb-4">
      <h2 class="home_page_h1">One Place for All Your Packaging Needs</h2>
      <p class="text-muted">VARIETY OF FINISHING OPTIONS TO ENSURE SPECTACULAR LOOKS AND PREMIUM FEEL OF CUSTOM BOXES</p>
    </div>
    <div class="row justify-content-center g-4">
      {#each features as feat}
        <div class="col-6 col-sm-4 col-md-3 col-lg-auto">
          <div class="text-center px-3">
            <div class="fbox-icon mb-2">
              <img src={feat.img} alt={feat.label} width="80" height="80" loading="lazy" style="width:80px;height:80px;object-fit:contain;">
            </div>
            <p class="point-name pt-2">
              {#each feat.label.split('\n') as line, i}
                {line}{#if i < feat.label.split('\n').length - 1}<br>{/if}
              {/each}
            </p>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>
