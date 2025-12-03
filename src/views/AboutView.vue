<template>
  <section class="about-page container py-5">

    <!-- Page Header -->
    <div class="text-center mb-5">
      <h1 class="fw-bold text-primary">💻 About Us</h1>
      <h3 class="text-muted">Learn more about our computer store and what we offer.</h3>
    </div>

    <!-- About Company -->
    <div class="row align-items-center mb-5">
      <div class="col-md-6">
        <img src="../assets/photo/computer_shop.jpg" alt="About Us" class="img-fluid rounded shadow-sm" />
      </div>
      <div class="col-md-6">
        <h2 class="fw-bold">Who We Are</h2>
        <p>
          We are a leading computer shop dedicated to providing high-quality laptops, desktops, gaming PCs, and accessories. 
          Our team is passionate about technology and committed to helping our customers find the perfect devices for work, study, or gaming.
        </p>
        <p>
          With years of experience in the computer industry, we combine expert knowledge, excellent service, and the latest products 
          to meet all your computing needs.
        </p>
      </div>
    </div>

    <!-- Mission & Vision -->
    <div class="row text-center mb-5">
      <div class="col-md-6 mb-4">
        <div class="p-4 border rounded shadow-sm h-100">
          <h3 class="fw-bold text-primary">Our Mission</h3>
          <p>
            To provide reliable, affordable, and high-performance computer products that empower our customers to achieve more.
          </p>
        </div>
      </div>
      <div class="col-md-6 mb-4">
        <div class="p-4 border rounded shadow-sm h-100">
          <h3 class="fw-bold text-primary">Our Vision</h3>
          <p>
            To become the go-to computer shop known for quality products, exceptional customer service, and innovative technology solutions.
          </p>
        </div>
      </div>
    </div>

    <!-- Why Choose Us -->
    <div class="row g-4 text-center">
      <div class="col-md-4">
        <div class="p-4 border rounded shadow-sm h-100">
          <h4 class="fw-bold text-primary">Wide Selection</h4>
          <p>We offer a large range of laptops, desktops, gaming PCs, and accessories for every budget.</p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="p-4 border rounded shadow-sm h-100">
          <h4 class="fw-bold text-primary">Expert Advice</h4>
          <p>Our knowledgeable staff guide you to choose the right products for your needs.</p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="p-4 border rounded shadow-sm h-100">
          <h4 class="fw-bold text-primary">Customer Support</h4>
          <p>We provide reliable support, warranty services, and assistance whenever you need it.</p>
        </div>
      </div>
    </div>

  </section>
</template>

<script>
export default {
  name: "AboutPage"
};
</script>

<style scoped>
.about-page {
  font-family: "Poppins", sans-serif;
}

h1, h2, h3, h4 {
  margin-bottom: 15px;
}

.border {
  border-color: #d1d5db !important;
}

.shadow-sm {
  transition: transform 0.3s ease;
}

.shadow-sm:hover {
  transform: translateY(-5px);
}

.img-fluid {
  max-height: 400px;
  object-fit: cover;
}
</style>
