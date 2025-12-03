<template>
  <div class="shop-page container py-5">

    <!-- Page Header -->
    <div class="text-center mb-5">
      <h1 class="fw-bold text-primary">🛒 Our Products</h1>
      <p class="text-muted">Browse laptops, desktops, gaming PCs, and computer accessories.</p>
    </div>

    <!-- Search + Category Filter -->
    <div class="row mb-4 g-3">
      <div class="col-md-6">
        <input 
          v-model="searchQuery"
          type="text"
          class="form-control"
          placeholder="Search product..."
        />
      </div>

      <div class="col-md-6">
        <select v-model="selectedCategory" class="form-select">
          <option value="">All Categories</option>
          <option value="Laptop">Laptop</option>
          <option value="Desktop">Desktop</option>
          <option value="Gaming PC">Gaming PC</option>
          <option value="Parts">Computer Parts</option>
          <option value="Accessories">Accessories</option>
        </select>
      </div>
    </div>

    <!-- Product Grid -->
    <div class="row g-4">
      <div class="col-md-4" v-for="product in filteredProducts" :key="product.id">
        <div class="card h-100 shadow-sm">
          <img 
            :src="product.image" 
            class="card-img-top p-3" 
            alt="product image"
            style="height: 220px; object-fit: contain;"
          />
          <div class="card-body">
            <h5 class="card-title fw-bold">{{ product.name }}</h5>
            <p class="text-muted small">{{ product.category }}</p>
            <p class="fw-bold text-primary fs-5">$ {{ product.price }}</p>
            <button 
              class="btn btn-primary w-100"
              @click="addToCart(product)"
            >
              Add to Cart
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Cart Section -->
    <div class="cart-section mt-5">
      <h2 class="cart-title">🛒 Your Cart</h2>

      <!-- Empty cart state -->
      <div v-if="cart.length === 0" class="empty">Your cart is empty</div>

      <!-- Cart with items -->
      <ul v-else class="cart-list">
        <li v-for="item in cart" :key="item.uid" class="cart-item">
          <span>{{ item.name }} - ${{ item.price }}</span>
          <button class="remove-btn" @click="removeFromCart(item)">Remove</button>
        </li>
      </ul>

      <div v-if="cart.length" class="checkout-area">
        <p class="total">Total: ${{ totalPrice }}</p>
        <button class="checkout-btn" @click="showModal=true">💸 Checkout</button>
      </div>
    </div>
    <!-- Receipt Modal (teleported to body to avoid stacking issues) -->
   <teleport to="body">
  <div
    v-if="showModal"
    class="custom-modal-overlay"
    @click.self="showModal = false"
  >
    <div class="custom-modal-content" role="dialog" aria-modal="true">
      <h2 class="receipt-title">Receipt</h2>

      <ul class="receipt-list">
        <li v-for="item in cart" :key="item.uid">
          {{ item.name }} - ${{ item.price }}
        </li>
      </ul>

      <p class="receipt-total">Total: ${{ totalPrice }}</p>

      <button class="close-btn" @click="resetCart">Done</button>
    </div>
  </div>
</teleport>


    
  </div>
  
</template>

<script>
export default {
  name: "ShopPage",
  data() {
    return {
      searchQuery: "",
      selectedCategory: "",
      products: [
        {
          id: 1,
          name: "ASUS VivoBook 15",
          category: "Laptop",
          price: 650,
          image: "src/assets/photo/Dell_14.avif"
        },
        {
          id: 2,
          name: "HP Pavilion Gaming",
          category: "Gaming PC",
          price: 1100,
          image: "src/assets/photo/dell_14.jpg"
        },
        {
          id: 3,
          name: "Lenovo ThinkCentre Desktop",
          category: "Desktop",
          price: 500,
          image: "src/assets/photo/dell_pro.webp"
        },
        {
          id: 4,
          name: "AMD Ryzen 5 5600X",
          category: "Parts",
          price: 210,
          image: "src/assets/photo/dell.avif"
        },
        {
          id: 5,
          name: "NVIDIA RTX 3060",
          category: "Parts",
          price: 399,
          image: "src/assets/photo/XPS_13.avif"
        },
        {
          id: 6,
          name: "Logitech G502 Mouse",
          category: "Accessories",
          price: 55,
          image: "src/assets/photo/Dell_14.avif"
        }
      ],
      cart: [],
      showModal: false,
    };
  },

  computed: {
    filteredProducts() {
      return this.products.filter(product => {
        const matchesSearch =
          product.name.toLowerCase().includes(this.searchQuery.toLowerCase());

        const matchesCategory =
          this.selectedCategory === "" ||
          product.category === this.selectedCategory;

        return matchesSearch && matchesCategory;
      });
    },

    totalPrice() {
      return this.cart.reduce((sum, item) => sum + item.price, 0);
    },
  },

  methods: {
    addToCart(product) {
      this.cart.push({ ...product, uid: Date.now() + Math.random() });
    },
    removeFromCart(item) {
      this.cart = this.cart.filter((product) => product.uid !== item.uid);
    },
    resetCart() {
      this.cart = [];
      this.showModal = false;
    },
  }
};
</script>

<style scoped>
.shop-page {
  font-family: "Poppins", sans-serif;
}

.card {
  border-radius: 15px;
}

.card img {
  transition: 0.3s ease;
}

.card img:hover {
  transform: scale(1.05);
}

.cart-section {
  margin-top: 3rem;
  padding: 1.5rem;
  background-color: #f8fafc;
  border-radius: 15px;
}

.empty {
  text-align: center;
  padding: 30px;
  color: #64748b;
  font-style: italic;
  background-color: #f8fafc;
  border-radius: 10px;
  border: 2px dashed #cbd5e1;
}

.cart-list {
  list-style: none;
  margin: 20px 0;
  padding: 0;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  padding: 12px 16px;
  background-color: white;
  border-radius: 8px;
  margin-bottom: 10px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

.remove-btn {
  background-color: #ef4444;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 6px;
  cursor: pointer;
}

.remove-btn:hover {
  background-color: #dc2626;
}

.checkout-area {
  background-color: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.total {
  font-size: 20px;
  font-weight: 600;
  text-align: center;
  margin-bottom: 1rem;
}

.checkout-btn {
  background-color: #10b981;
  color: white;
  border: none;
  padding: 12px;
  width: 100%;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 600;
}

.checkout-btn:hover {
  background-color: #0da271;
}

/* Modal (custom names to avoid Bootstrap collision) */
.custom-modal-overlay {
  position: fixed;
  inset: 0;                        /* top:0; right:0; bottom:0; left:0 */
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0,0,0,0.55);
  z-index: 9999;                   /* very high so it sits above everything */
  padding: 1.5rem;
}

.custom-modal-content {
  background: #fff;
  padding: 28px;
  border-radius: 14px;
  width: 100%;
  max-width: 560px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.25);
  position: relative;
  z-index: 10000;                  /* ensure content sits above the overlay */
}

/* keep your .receipt-title, .receipt-list, etc. styles */
.receipt-title {
  margin-top: 0;
  color: #1e40af;
  text-align: center;
}

.receipt-list {
  list-style: none;
  padding: 0;
  margin: 18px 0;
  max-height: 260px;
  overflow: auto;
}

.receipt-list li {
  padding: 10px 0;
  border-bottom: 1px solid #e5e7eb;
}

.receipt-total {
  font-size: 22px;
  font-weight: 700;
  text-align: center;
  color: #059669;
  margin: 18px 0;
}

.close-btn {
  width: 100%;
  padding: 12px;
  border: none;
  background: #4f46e5;
  color: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 600;
}

.close-btn:hover {
  background: #4338ca;
}

</style>