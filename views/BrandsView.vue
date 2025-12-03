<template>
  <section class="brand-page py-12 px-6 max-w-7xl mx-auto">

    <!-- Title -->
    <div class="text-center mb-12">
      <h1 class="text-4xl font-bold text-primary">Our Brands</h1>
      <p class="text-muted mt-3">Explore the top brands we sell and trust.</p>
    </div>

    <!-- Bootstrap Carousel -->
    <div id="brandCarousel" class="carousel slide mb-12" data-bs-ride="carousel">

      <!-- Indicators -->
      <div class="carousel-indicators">
        <button 
          v-for="(slide,index) in brandSlides"
          :key="index"
          type="button"
          :data-bs-target="'#brandCarousel'"
          :data-bs-slide-to="index"
          :class="{ active: index === 0 }"
        ></button>
      </div>

      <!-- Slides -->
      <div class="carousel-inner rounded-4 shadow">

        <div v-for="(slide, index) in brandSlides" :key="index" class="carousel-item" :class="{ active: index === 0 }"
        >
          <div class="d-flex justify-content-center align-items-center p-4 bg-light" style="height: 280px;">
            <img 
              :src="slide.image" 
              :alt="slide.name"
              class="img-fluid"
              style="max-height: 200px;"
            />
          </div>
          <div class="carousel-caption d-none d-md-block">
            <h5 class="fw-bold text-dark bg-white px-3 py-1 rounded-pill d-inline-block">
              {{ slide.name }}
            </h5>
          </div>
        </div>

      </div>

      <!-- Controls -->
      <button 
        class="carousel-control-prev" 
        type="button" 
        data-bs-target="#brandCarousel" 
        data-bs-slide="prev"
      >
        <span class="carousel-control-prev-icon"></span>
      </button>

      <button 
        class="carousel-control-next" 
        type="button" 
        data-bs-target="#brandCarousel" 
        data-bs-slide="next"
      >
        <span class="carousel-control-next-icon"></span>
      </button>

    </div>
    <div class="container py-5">
  <div class="text-center mb-5">
    <h1 class="fw-bold text-primary">💻 Computer Brands</h1>
    <p class="text-muted">Explore our featured laptops, desktops, and gaming PC brands.</p>
  </div>

  <div class="row row-cols-1 row-cols-md-3 g-4">

    <!-- Dell -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm p-3">
        <div class="card-body">
          <h5 class="card-title fw-bold">Dell</h5>
          <p class="card-text">
            Reliable laptops and desktops for work, gaming, and everyday use. Known for durability, performance, and excellent customer support.
          </p>
        </div>
      </div>
    </div>

    <!-- HP -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm p-3">
        <div class="card-body">
          <h5 class="card-title fw-bold">HP (Hewlett-Packard)</h5>
          <p class="card-text">
            High-performance PCs and laptops designed for productivity and gaming. Stylish designs with cutting-edge features for home and office.
          </p>
        </div>
      </div>
    </div>

    <!-- Lenovo -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm p-3">
        <div class="card-body">
          <h5 class="card-title fw-bold">Lenovo</h5>
          <p class="card-text">
            Innovative laptops and desktops that combine reliability, performance, and portability. Ideal for professionals, students, and gamers.
          </p>
        </div>
      </div>
    </div>

    <!-- ASUS -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm p-3">
        <div class="card-body">
          <h5 class="card-title fw-bold">ASUS</h5>
          <p class="card-text">
            Powerful gaming laptops, ultrabooks, and desktops. Offers high performance, modern design, and advanced cooling technology.
          </p>
        </div>
      </div>
    </div>

    <!-- Acer -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm p-3">
        <div class="card-body">
          <h5 class="card-title fw-bold">Acer</h5>
          <p class="card-text">
            Affordable laptops, desktops, and gaming PCs with solid performance. Perfect for budget-conscious users without compromising quality.
          </p>
        </div>
      </div>
    </div>

    <!-- MSI -->
    <div class="col">
      <div class="card h-100 text-center shadow-sm p-3">
        <div class="card-body">
          <h5 class="card-title fw-bold">MSI</h5>
          <p class="card-text">
            Top-tier gaming laptops, desktops, and components. Built for gamers and enthusiasts who demand high performance and reliability.
          </p>
        </div>
      </div>
    </div>

  </div>
</div>

  </section>
</template>

<script>
export default {
  data() {
    return {
      brandSlides: [
        {
          name: "ASUS",
          image: "src/assets/photo/Dell_14.avif"
        },
        {
          name: "Acer",
          image: "src/assets/photo/dell_14.jpg"
        },
        {
          name: "Dell",
          image: "src/assets/photo/dell_pro.webp"
        },
        {
          name: "HP",
          image: "src/assets/photo/dell.avif"
        },
        {
          name: "Lenovo",
          image: "src/assets/photo/XPS_13.avif"
        },
        {
          name: "MSI",
          image: "src/assets/photo/Dell_14.avif"
        },
        {
          name: "Apple",
          image: "src/assets/photo/MacBook.webp"
        }
      ]
    };
  }
};
</script>

<style scoped>
.brand-page {
  font-family: "Poppins", sans-serif;
}

.carousel-item img {
  object-fit: contain;
}
</style>
