<script lang="ts">
  let expanded = $state(false);
  let openFaq = $state<number | null>(null);

  function toggleFaq(i: number) {
    openFaq = openFaq === i ? null : i;
  }

  const faqs = [
    {
      q: 'What materials are commonly used in custom packaging boxes?',
      a: 'Boxes are generally crafted from kraft paper, cardstock, corrugated cardboard, paperboard, and rigid stock. Many other packaging materials are also used, like corrugated cardboard, chipboard, and more.'
    },
    {
      q: 'Do you offer other packaging types, sizes, or colors?',
      a: 'Certainly! You can get custom packaging in your required sizes, prints, colors, shapes, and finishes. With our endless customization options, you can create perfect packaging for your products, meeting all your needs without a hassle.'
    },
    {
      q: 'Can I order a sample before placing a full production run?',
      a: 'Sure. We offer sampling on some of our products. However, for all our items, you can avail of 3D mockups that help you finalize the design before a full production run.'
    },
    {
      q: 'How long is the production time?',
      a: 'The production time of packaging varies depending on the material you choose and the type of customization. However, our standard turnaround time after your design is finalized is 10 to 12 business days, which includes production, quality check, and shipping.'
    },
    {
      q: 'Which are the best companies for custom packaging boxes in the US?',
      a: 'The best company is the one that meets your requirements within the required timeframe. Some reputable names in the US packaging market are: OXO Packaging, Bennett Packaging, The Customize Boxes, and Custom Boxes Lane.'
    },
    {
      q: 'What are the top-rated custom packaging box services for e-commerce products?',
      a: 'When buying custom packaging for e-commerce products, make sure to pay attention to: custom styles & sizes for a snug fit, unique and catchy packaging designs, personalized printing highlighting your brand, tailored finishes, custom inserts, 3D mockups or samples for quality checks, and faster turnaround time.'
    },
    {
      q: 'Where can I find eco-friendly custom box manufacturers?',
      a: 'If you\'re looking for custom packaging that meets your eco-friendly requirements, you can reach out to OXO Packaging. We are among the leading eco-friendly packaging suppliers across the USA.'
    },
  ];
</script>

<!-- SEO Content Section -->
<section class="py-5" style="background:#fff;">
  <div class="container">
    <span class="clr-orange d-block text-center mb-4">Custom Packaging Boxes for Every Business</span>
    <div class="content-inner" style="max-height: {expanded ? '9999px' : '400px'}; transition: max-height 0.4s ease;">
      <h2 class="my-3" style="font-size:22px;font-weight:700;">Get Your Custom Boxes with Logo for Every Product at Wholesale Rate</h2>
      <p style="text-align:justify;">
        OXO Packaging is a USA-based manufacturers' hub for producing all sorts of Custom Boxes in exquisite style.
        Your products will no longer have to be wrapped in standard boring boxes. We can create personalized subscription
        boxes in all sizes and classes according to clients' requirements and product specifications. Our printing experts
        and graphic designers have the skillset to develop the perfect aesthetics to design and produce Custom Boxes with
        Logo in the most flattering manner. As a gesture of good faith, we don't even charge clients for design customization.
        So you can come freely and get hassle-free services.
      </p>
      <p style="text-align:justify;">
        It would be worthwhile for you to experience the best benefits in the market in the USA. You can also get
        <a href="https://oxopackaging.com/pillow-boxes.html" style="color:#2980b9;font-weight:600;">Pillow Boxes</a> &amp;
        Custom Cosmetic Boxes with plain and printed designs, all of which come with a logo printed with high-quality
        printing technologies. Our custom-printed boxes are also market leaders regarding the safety and protection they
        provide to the encased product.
      </p>

      <h2 style="font-size:22px;font-weight:700;">Custom Product Boxes Increase the Value of a Product</h2>
      <p style="text-align:justify;">
        People only think of packaging as a simple utility to place the product inside. When they think of it this way,
        they eventually undermine the essential aspects of Custom Packaging. Through the package, customers become able
        to recognize the product; they can also read the ingredient details. Above all, the beautiful design of the box
        tells customers that the product encased inside is also valuable.
      </p>

      <h2 style="font-size:22px;font-weight:700;">Custom Packaging Covers Numerous Industries</h2>
      <p style="text-align:justify;">
        The most profound benefit of Custom Boxes is that you can get these boxes for a wide range of products.
        Custom packaging covers multiple industries. You can have custom boxes for grocery, cosmetics, jewelry, CBD,
        and retail industry products. Common types include Custom CBD Boxes, Custom Jewellery Boxes, Custom Soap Packaging,
        Custom Vape Boxes, Custom Cosmetic Boxes, Custom Bakery Boxes, Custom Pillow Boxes, and many more.
      </p>

      <h2 style="font-size:22px;font-weight:700;">Attractive Custom Boxes Styles for Every Product</h2>
      <p style="text-align:justify;">
        The one thing that makes custom packaging popular is the style it has to offer. The wide range of styles and
        attractive packaging templates make such packaging a need for every business. In the modern world, astonishingly
        crafted and well-designed custom packaging boxes have the influential power to pave your business's way towards
        remarkable growth.
      </p>

      <h3 style="font-size:18px;font-weight:700;">Premium Quality Material for Custom Printed Boxes</h3>
      <p style="text-align:justify;">
        There are various options regarding the packaging material that the market offers. OXO Packaging uses top-quality
        packaging materials — Kraft paper, cardboard, corrugated material, and Rigid stock — to make Custom Boxes
        long-lasting and attractive.
      </p>

      <h3 style="font-size:18px;font-weight:700;">Eco-Friendly and Biodegradable Kraft Paper Boxes</h3>
      <p style="text-align:justify;">
        The custom boxes made from eco-friendly Kraft paper are the least costly than other packaging boxes.
        Kraft is a biodegradable natural material extracted from wood pulp. Using this material for making unique
        custom boxes helps protect the environment.
      </p>

      <h3 style="font-size:18px;font-weight:700;">Smoothly Printed Cardboard Boxes</h3>
      <p style="text-align:justify;">
        Cardboard Boxes are the right pick if you want to perfectly display your product. These boxes are made with
        a higher quantity of smooth cardboard. Cardboard is a smooth material with a surface that can easily be printed
        by offset and digital printing methods.
      </p>
    </div>

    <button class="read-more btn btn-link ps-0 text-decoration-none" onclick={() => expanded = !expanded}
      style="color:#fab900;font-weight:700;font-size:14px;">
      {expanded ? '▲ Read Less' : '▼ Read More'}
    </button>
  </div>
</section>

<!-- FAQ Section -->
<section class="testi-sec py-5" style="background:#f8f8f8;">
  <div class="container">
    <div class="row">
      <div class="col-lg-5 mb-4 mb-lg-0">
        <div class="hd-txt">
          <h4>FAQ</h4>
          <span class="d-block">Frequently Asked Questions</span>
          <hr>
        </div>
        <p class="ready_to_start_detail">
          Everything you need to know about custom packaging boxes. Can't find what you're looking for?
          <a href="mailto:sales@oxopackaging.com" style="color:#fab900;font-weight:600;">Contact us</a>.
        </p>
        <img src="https://oxopackaging.com/assets/images/faq-img.webp" alt="FAQ" loading="lazy" class="mt-3 d-none d-lg-block" style="width:100%;max-width:350px;border-radius:8px;">
      </div>

      <div class="col-lg-7">
        <div class="accordion" id="faqAccordion">
          {#each faqs as faq, i}
            <div class="accordion-item mb-2">
              <h2 class="accordion-header">
                <button
                  class="accordion-button {openFaq === i ? '' : 'collapsed'}"
                  type="button"
                  onclick={() => toggleFaq(i)}
                >
                  {faq.q}
                </button>
              </h2>
              {#if openFaq === i}
                <div class="accordion-body">
                  {faq.a}
                </div>
              {/if}
            </div>
          {/each}
        </div>
      </div>
    </div>
  </div>
</section>
