<script lang="ts">
  const BASE = 'https://oxopackaging.com/assets/images';
  const clientLogos = [
    { src: `${BASE}/71.webp`, alt: 'OXO Packaging client' },
    { src: `${BASE}/4.webp`,  alt: 'OXO Packaging client' },
    { src: `${BASE}/3.webp`,  alt: 'OXO Packaging client' },
    { src: `${BASE}/5.webp`,  alt: 'OXO Packaging client' },
    { src: `${BASE}/6.webp`,  alt: 'OXO Packaging client' },
    { src: `${BASE}/1.webp`,  alt: 'OXO Packaging client' },
    { src: `${BASE}/2.webp`,  alt: 'OXO Packaging client' },
    { src: `${BASE}/8.webp`,  alt: 'OXO Packaging client' },
    { src: `${BASE}/10.webp`, alt: 'OXO Packaging client' },
    { src: `${BASE}/9.webp`,  alt: 'OXO Packaging client' },
    { src: `${BASE}/11.webp`, alt: 'OXO Packaging client' },
  ];
</script>

<!-- Hero Banner -->
<div class="hero-wrapper">
  <div class="hero">
    <div class="hero-sizing"></div>
  </div>
  <div class="hero-content">
    <div style="max-width:420px;">
      <span class="d-block">Custom Packaging</span>
      <p>your customers will love</p>
    </div>
    <div class="d-flex align-items-center gap-3 flex-wrap">
      <a href="https://www.bbb.org/us/ca/newark/profile/boxes/oxo-packaging-1116-898818" target="_blank" rel="noopener">
        <img src="https://oxopackaging.com/assets/images/bbb.webp" alt="BBB Accredited" width="70" height="70" style="object-fit:contain;">
      </a>
      <a href="https://www.google.com/search?q=oxo+packaging+reviews" target="_blank" rel="noopener">
        <img src="https://oxopackaging.com/assets/images/gvr.webp" alt="OXO Packaging Google Reviews rating" width="120" height="auto" style="width:120px;">
      </a>
      <a href="https://www.trustpilot.com/review/oxopackaging.com" target="_blank" rel="noopener">
        <img src="https://oxopackaging.com/assets/images/tp.webp" alt="OXO Packaging Trustpilot customer reviews" width="80" height="auto" style="width:80px;">
      </a>
    </div>
  </div>
</div>

<!-- Client Logos Marquee -->
<div class="client_logos py-3">
  <div class="slideshow">
    <div class="move">
      {#each [...clientLogos, ...clientLogos] as logo}
        <img src={logo.src} alt={logo.alt} height="50" loading="lazy" style="height:50px;width:auto;object-fit:contain;">
      {/each}
    </div>
  </div>
</div>
