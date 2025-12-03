<script setup>
import { RouterLink, RouterView } from "vue-router";
</script>

<template>
  <header>
    <div>
      <nav class="navbar navbar-expand-lg bg-info">
        <div class="container-fluid">
          <a class="navbar-brand" href="#">🏠TechZone</a>
          <button
            class="navbar-toggler"
            type="button"
            data-bs-toggle="collapse"
            data-bs-target="#navbarSupportedContent"
            aria-controls="navbarSupportedContent"
            aria-expanded="false"
            aria-label="Toggle navigation"
          >
            <span class="navbar-toggler-icon"></span>
          </button>
          <div class="collapse navbar-collapse" id="navbarSupportedContent">
            <ul class="navbar-nav me-auto mb-2 mb-lg-0">
              <li class="nav-item">
                <RouterLink to="/">Home</RouterLink>
              </li>
              <li class="nav-item">
                 <RouterLink to="/about">About</RouterLink>
              </li>
              <li class="nav-item">
                <RouterLink to="/shop">Products</RouterLink>
              </li>
              <li class="nav-item">
                <RouterLink to="/brand">Brands</RouterLink>
              </li>
              <li class="nav-item">
                <RouterLink to="/support">Support</RouterLink>
              </li>
            </ul>
            <form class="d-flex" role="search">
              <input
                class="form-control me-2"
                type="search"
                placeholder="Search"
                aria-label="Search"
              />
              <button class="btn btn-outline-success" type="submit">
                Search
              </button>
            </form>
          </div>
        </div>
      </nav>

    </div>
  </header>

  <RouterView />
</template>

<style scoped>

.contaner {
  display: flex;
  flex-direction: row;
}
nav {
  width: 100%;
  font-size: 20px;
}
ul {
  list-style: none;
  display: flex;
}
a {
  text-decoration: none;
  color:black;
}
.navbar-brand {
  margin: 10px;
}
.nav-item {
  padding: 10px;
  border: 2px solid burlywood;
  margin: 10px;
  border-radius: 10px;
}
.nav-item:hover{
    background-color: rgb(238, 211, 211);
    cursor: pointer;
    border:2px solid seashell;
    box-shadow: 0 4px 8px 0 rgb(245, 196, 196), 0 6px 20px 0 rgb(250, 243, 243);
    transform: scale(1.1);
    animation: fadeIn 1s  ease;
}
nav a.router-link-exact-active {
  color:rgb(87, 1, 1);
}
@keyframes fadeIn{
    from{opacity: 0; transform: translateY(10px);}
    to{opacity: 1; transform: translateY(0);}
}
</style>
