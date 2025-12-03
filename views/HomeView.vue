<script>
export default{
    data(){
      return{
        showContent: false
      }
    }
}
</script>
<template>
  <main>
    <div class="container-fluid">
      <div class="overlay">
        <h1>TechZone Computer Store</h1>
        <h3>Laptops, Desktops, Gaming PCs & Accessories — All in One Place.</h3>
        <p>
          Upgrade your tech with high-performance devices, trusted brands, and affordable prices.
        </p>
        <br />
        
          <a class="btn" href="#content" role="button" @click="showContent=true">READ MORE</a>
        
      </div>
    </div>
    <div id="content" class="content" v-if="showContent"
    @click.self="showReceipt = false">
      <div class="container py-5" id="content">

  <!-- Hero Banner -->
  <div class="card border-0 shadow-sm mb-2 image-card">
    <img src="../assets/photo/your-banner.jpg" class="card-img-top" alt="TechZone Banner">
    <img src="../assets/photo/banner.jpg" class="card-img-top" alt="TechZone Banner">
  </div>

  <!-- Welcome Section -->
  <div class="alert alert-success p-4 shadow-sm">
    <h2 class="fw-bold mb-3">Welcome to TechZone Computers — Your Trusted Technology Partner</h2>
    <p class="mb-0">
      At TechZone Computers, we believe that technology should empower your life, simplify your work, 
      and elevate your creativity. Since our establishment, our mission has been to provide customers 
      with high-performance computers, reliable tech solutions, and friendly customer service—all at prices 
      that fit every budget.
    </p>

    <p class="mt-3 fw-semibold">
      Whether you are a student, professional, business owner, or gamer, we offer a complete range of 
      devices and services carefully selected to match your needs.
    </p>
  </div>

  <!-- What We Offer -->
  <div class="card shadow-sm border-0 mb-4">
    <div class="card-body">

      <h3 class="fw-bold mb-4">
        <i class="bi bi-gem text-primary"></i> What We Offer
      </h3>

      <!-- Laptops Section -->
      <div class="mb-4">
        <h5 class="fw-bold">
          <i class="bi bi-laptop me-2"></i> Premium Laptops
        </h5>
        <p class="text-muted">
          From lightweight student laptops to powerful business machines, we provide the latest models 
          from top brands such as Asus, Dell, HP, Acer, Lenovo, and more. Every device is tested for 
          quality and includes warranty support.
        </p>
      </div>

      <hr>

      <!-- Desktop & Office PCs -->
      <div class="mb-4">
        <h5 class="fw-bold">
          <i class="bi bi-pc-display me-2"></i> Desktop & Office PCs
        </h5>
        <p class="text-muted">
          Perfect for home use, online classes, office work, and small businesses. We offer budget-friendly 
          setups as well as advanced workstations for heavy tasks like video editing or programming.
        </p>
      </div>

      <hr>

      <!-- Gaming PCs -->
      <div class="mb-4">
        <h5 class="fw-bold">
          <i class="bi bi-controller me-2"></i> Gaming PCs
        </h5>
        <p class="text-muted">
          Experience high FPS and ultra graphics settings with our custom-built gaming rigs designed for 
          modern AAA titles and competitive esports.
        </p>
      </div>

      <hr>

      <!-- Computer Parts -->
      <div class="mb-4">
        <h5 class="fw-bold">
          <i class="bi bi-cpu me-2"></i> Computer Parts & Accessories
        </h5>
        <p class="text-muted">
          We offer graphics cards, processors, RAM, SSDs, gaming keyboards, RGB fans, and many more 
          components from trusted brands.
        </p>
      </div>

      <hr>

      <!-- Services -->
      <div class="mb-4">
        <h5 class="fw-bold">
          <i class="bi bi-tools me-2"></i> Technical Services & Repair
        </h5>
        <p class="text-muted">
          Professional repair, system installation, virus removal, upgrades, and performance optimization 
          done by certified technicians.
        </p>
      </div>

    </div>
  </div>

</div>

      </div>

  </main>
</template>
<style scoped>
.container-fluid {
  background-image: url(../assets/photo/computer_shop.jpg);
  text-align: center;
  width: 100%;
  height: auto;
  background-size: cover;
  background-attachment: fixed;
  position: relative;
  overflow: hidden;
  
}
.overlay{
  width: 100%;
  height: 100%;
  padding: 200px;
  color: #FFF;
  text-shadow: 1px 1px 1px #333;
  background-image: linear-gradient( 135deg, #9f05ff69 10%, #fd5e086b 100%);
}
.btn{
  text-decoration: none;
    border: none;
    border-radius: 15px;
    padding: 10px;
    background-color: rgb(180, 230, 250);
    box-shadow: 0 4px 10px rgba(0,0,0,0.5);
    transition: all 1s ;
    cursor: pointer;
}
.btn:hover{
  background-color: brown;
    color: white;
    transform: scale(1.2);
    border: none;
}
.content{
  background:linear-gradient(rgb(197, 236, 197),rgb(190, 224, 238), rgb(248, 206, 212));
  padding: 35px 20px;
  
}
.image-card{
  display: flex;
  flex-direction: row;
}
img{
  width:50%;
  height: auto;
}
</style>