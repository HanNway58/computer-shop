<template>
  <section class="support-page container py-5">

    <!-- Page Header -->
    <div class="text-center mb-5">
      <h1 class="fw-bold text-primary">🛠 Customer Support</h1>
      <p class="text-muted">We are here to help you with your computer needs.</p>
    </div>

    <!-- Support Services Cards -->
    <div class="row row-cols-1 row-cols-md-3 g-4 mb-5">

      <!-- Technical Assistance -->
      <div class="col">
        <div class="card h-100 text-center shadow-sm p-3">
          <div class="card-body">
            <h5 class="card-title fw-bold">Technical Assistance</h5>
            <p class="card-text">
              Need help setting up your new PC or troubleshooting hardware and software issues? Our experts are ready to assist you.
            </p>
          </div>
        </div>
      </div>

      <!-- Warranty & Repairs -->
      <div class="col">
        <div class="card h-100 text-center shadow-sm p-3">
          <div class="card-body">
            <h5 class="card-title fw-bold">Warranty & Repairs</h5>
            <p class="card-text">
              We provide repair services and warranty support for all major brands. Get your devices fixed quickly and efficiently.
            </p>
          </div>
        </div>
      </div>

      <!-- Product Guidance -->
      <div class="col">
        <div class="card h-100 text-center shadow-sm p-3">
          <div class="card-body">
            <h5 class="card-title fw-bold">Product Guidance</h5>
            <p class="card-text">
              Not sure which computer or component fits your needs? Our specialists can guide you to choose the right products.
            </p>
          </div>
        </div>
      </div>

    </div>

    <!-- Contact Information -->
    <div class="contact-info text-center">
      <h2 class="fw-bold mb-3">Contact Us</h2>
      <p class="mb-1"><strong>Email:</strong> support@yourcomputershop.com</p>
      <p class="mb-1"><strong>Phone:</strong> +1 234 567 890</p>
      <p class="mb-3"><strong>Live Chat:</strong> Available 24/7</p>
      <a href="mailto:support@yourcomputershop.com" class="btn btn-primary">Send an Email</a>
    </div>

  </section>
</template>

<script>
export default {
  name: "SupportPage"
};
</script>

<style scoped>
.support-page {
  font-family: "Poppins", sans-serif;
}

.card {
  border-radius: 15px;
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
}

.contact-info {
  margin-top: 40px;
}

.contact-info h2 {
  color: #1d4ed8;
}

.btn {
  margin-top: 15px;
  transition: background-color 0.3s;
}

.btn:hover {
  background-color: #0d4ed8cc;
}
</style>
