<script lang="ts">
  let form = $state({
    name: '', phone: '', email: '', quantity: '', color: '',
    product: '', length: '', width: '', depth: '', message: '',
    captchaA: '', captchaB: Math.floor(Math.random() * 10),
    captchaC: Math.floor(Math.random() * 10),
  });
  let captchaAnswer = $state('');
  let errors = $state<Record<string, string>>({});
  let submitted = $state(false);

  function validate() {
    const e: Record<string, string> = {};
    if (!form.name.trim()) e.name = 'Name is required';
    if (!form.phone.trim()) e.phone = 'Phone is required';
    if (!form.email.trim() || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) e.email = 'Valid email required';
    if (!form.quantity.trim()) e.quantity = 'Quantity is required';
    if (!form.product.trim()) e.product = 'Product name is required';
    if (parseInt(captchaAnswer) !== form.captchaB + form.captchaC) e.captcha = 'Incorrect answer';
    errors = e;
    return Object.keys(e).length === 0;
  }

  function handleSubmit(e: SubmitEvent) {
    e.preventDefault();
    if (validate()) submitted = true;
  }
</script>

<section id="get-quote" class="py-5" style="background: linear-gradient(135deg, #f9fbed 0%, #fff 60%);">
  <div class="container">
    <div class="row align-items-center">
      <div class="col-lg-5 mb-4 mb-lg-0">
        <h2 class="ready_to_start mb-3">GET CUSTOM QUOTE</h2>
        <p class="ready_to_start_detail">
          Fill in the form and our team will get back to you within 24 hours with a competitive quote.
          No hidden charges. Free design mockup included.
        </p>
        <div class="d-flex flex-column gap-3 mt-4">
          <div class="d-flex align-items-center gap-3">
            <div class="icon-bg p-2 text-white rounded" style="width:40px;height:40px;display:flex;align-items:center;justify-content:center;">
              <i class="fas fa-phone-alt"></i>
            </div>
            <a href="tel:(510) 500-9533" class="text-dark" style="font-weight:600;">(510) 500-9533</a>
          </div>
          <div class="d-flex align-items-center gap-3">
            <div class="icon-bg p-2 text-white rounded" style="width:40px;height:40px;display:flex;align-items:center;justify-content:center;">
              <i class="far fa-envelope"></i>
            </div>
            <a href="mailto:sales@oxopackaging.com" class="text-dark" style="font-weight:600;">sales@oxopackaging.com</a>
          </div>
          <div class="d-flex align-items-center gap-3">
            <div class="icon-bg p-2 text-white rounded" style="width:40px;height:40px;display:flex;align-items:center;justify-content:center;">
              <i class="fab fa-whatsapp"></i>
            </div>
            <a href="https://api.whatsapp.com/send?phone=15105009533" target="_blank" class="text-dark" style="font-weight:600;">Chat on WhatsApp</a>
          </div>
        </div>
      </div>

      <div class="col-lg-7">
        <div class="get_quote_main shadow-lg p-4">
          {#if submitted}
            <div class="text-center py-5">
              <i class="fas fa-check-circle fa-4x mb-3" style="color:#fab900;"></i>
              <h4 style="font-weight:700;">Quote Request Submitted!</h4>
              <p class="text-muted">Thank you! We'll reach out within 24 hours with your custom quote.</p>
              <button class="btn-qty mt-3 px-4" onclick={() => { submitted = false; }} style="width:auto;">Submit Another</button>
            </div>
          {:else}
            <h4 class="mb-4" style="font-weight:700;color:#2e2e2e;font-size:20px;">Get Your Free Custom Quote</h4>
            <form onsubmit={handleSubmit} novalidate>
              <div class="row g-2">
                <!-- Name -->
                <div class="col-md-6">
                  <input type="text" class="form-control" placeholder="Your Name *" bind:value={form.name}>
                  {#if errors.name}<small class="text-danger">{errors.name}</small>{/if}
                </div>
                <!-- Phone -->
                <div class="col-md-6">
                  <input type="tel" class="form-control" placeholder="Phone Number *" bind:value={form.phone}>
                  {#if errors.phone}<small class="text-danger">{errors.phone}</small>{/if}
                </div>
                <!-- Email -->
                <div class="col-md-6">
                  <input type="email" class="form-control" placeholder="Email Address *" bind:value={form.email}>
                  {#if errors.email}<small class="text-danger">{errors.email}</small>{/if}
                </div>
                <!-- Quantity -->
                <div class="col-md-3">
                  <input type="number" class="form-control" placeholder="Quantity *" bind:value={form.quantity}>
                  {#if errors.quantity}<small class="text-danger">{errors.quantity}</small>{/if}
                </div>
                <!-- Color -->
                <div class="col-md-3">
                  <select class="form-control" bind:value={form.color}>
                    <option value="">Select Color</option>
                    <option value="1">1 Color</option>
                    <option value="2">2 Colors</option>
                    <option value="4">4 Colors (CMYK)</option>
                    <option value="custom">Custom</option>
                  </select>
                </div>
                <!-- Product Name -->
                <div class="col-12">
                  <input type="text" class="form-control" placeholder="Product Name *" bind:value={form.product}>
                  {#if errors.product}<small class="text-danger">{errors.product}</small>{/if}
                </div>
                <!-- Dimensions -->
                <div class="col-md-4">
                  <div class="input-group">
                    <span class="input-group-text" style="font-size:12px;background:#f5f5f5;">L</span>
                    <input type="number" class="form-control" placeholder='Length (in)"' bind:value={form.length}>
                  </div>
                </div>
                <div class="col-md-4">
                  <div class="input-group">
                    <span class="input-group-text" style="font-size:12px;background:#f5f5f5;">W</span>
                    <input type="number" class="form-control" placeholder='Width (in)"' bind:value={form.width}>
                  </div>
                </div>
                <div class="col-md-4">
                  <div class="input-group">
                    <span class="input-group-text" style="font-size:12px;background:#f5f5f5;">D</span>
                    <input type="number" class="form-control" placeholder='Depth (in)"' bind:value={form.depth}>
                  </div>
                </div>
                <!-- Message -->
                <div class="col-12">
                  <textarea class="form-control" rows="3" placeholder="Additional Details or Special Requirements" bind:value={form.message}></textarea>
                </div>
                <!-- Captcha -->
                <div class="col-12">
                  <div class="d-flex align-items-center gap-3">
                    <span style="font-size:14px;font-weight:600;">{form.captchaB} + {form.captchaC} = ?</span>
                    <input type="number" class="form-control" style="max-width:100px;" placeholder="Answer" bind:value={captchaAnswer}>
                    {#if errors.captcha}<small class="text-danger ms-2">{errors.captcha}</small>{/if}
                  </div>
                </div>
                <!-- Submit -->
                <div class="col-12 mt-2">
                  <button type="submit" class="btn-qty">
                    <i class="fas fa-paper-plane me-2"></i> GET MY FREE QUOTE NOW
                  </button>
                </div>
              </div>
            </form>
          {/if}
        </div>
      </div>
    </div>
  </div>
</section>
