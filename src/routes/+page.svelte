<script lang="ts">
  import Header from '$lib/Header.svelte';
  import Hero from '$lib/Hero.svelte';
  import Products from '$lib/Products.svelte';
  import Features from '$lib/Features.svelte';
  import WhyChooseUs from '$lib/WhyChooseUs.svelte';
  import QuoteForm from '$lib/QuoteForm.svelte';
  import Testimonials from '$lib/Testimonials.svelte';
  import ContentFAQ from '$lib/ContentFAQ.svelte';
  import Footer from '$lib/Footer.svelte';
</script>

<svelte:head>
  <title>Custom Packaging Boxes - Wholesale Packaging Boxes | OXO Packaging</title>
  <meta name="description" content="Order your Custom packaging Boxes with Logo at affordable wholesale prices. OXO Packaging provides custom made boxes with free design and shipping in the USA">
  <meta name="keywords" content="custom boxes, custom boxes with logo, custom boxes wholesale, custom printed boxes, OXO Packaging">
  <meta name="robots" content="index, follow">
  <link rel="canonical" href="https://oxopackaging.com">
  <meta property="og:title" content="Custom Packaging Boxes - Wholesale Packaging Boxes | OXO Packaging">
  <meta property="og:description" content="Order your Custom packaging Boxes with Logo at affordable wholesale prices. OXO Packaging provides custom made boxes with free design and shipping in the USA">
  <meta property="og:image" content="https://oxopackaging.com/assets/images/banner-122.webp">
  <meta property="og:url" content="https://oxopackaging.com">
  <meta property="og:type" content="website">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Custom Packaging Boxes - Wholesale Packaging Boxes | OXO Packaging">
  <meta name="twitter:description" content="Order your Custom packaging Boxes with Logo at affordable wholesale prices. OXO Packaging provides custom made boxes with free design and shipping in the USA">
  <meta name="twitter:image" content="https://oxopackaging.com/assets/images/banner-122.webp">
  <link rel="shortcut icon" type="image/png" href="https://oxopackaging.com/assets/images/favicon.png">
</svelte:head>

<!-- Page Structure -->
<Header />
<main>
  <Hero />
  <Products />
  <Features />
  <WhyChooseUs />
  <QuoteForm />
  <Testimonials />
  <ContentFAQ />
</main>
<Footer />

<!-- Floating Phone Button -->
<a href="tel:(510) 500-9533" class="common_phone_call_icon" aria-label="Call OXO Packaging">
  <i class="fas fa-phone-alt" style="color:#fff;font-size:20px;"></i>
</a>

<!-- Floating Get Quote Button -->
<a href="#get-quote" class="common_get_quote_button">
  Get a Free Quote
</a>
