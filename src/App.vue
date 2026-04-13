<template>
  <div id="app">

    <!-- NAVBAR -->
    <nav class="navbar">
      <div class="logo">📚 SiPerpus</div>

      <div class="menu">
        <RouterLink to="/" class="menu-item">Beranda</RouterLink>
        <RouterLink to="/katalog" class="menu-item">Katalog</RouterLink>
      </div>
    </nav>

    <!-- HALAMAN -->
    <RouterView />

  </div>
</template>

<style>
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
  background: #F8FAFC;
  color: #1E293B;
  line-height: 1.6;
}

#app {
  min-height: 100vh;
}

/* NAVBAR */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 40px;
  background: white;
  border-bottom: 1px solid #e5e7eb;
}

.logo {
  font-size: 1.5rem;   /* ukuran teks */
  font-weight: 700;
  color: #1e293b;
}

/* MENU */
.menu {
  display: flex;
  gap: 10px;
}

.menu-item {
  text-decoration: none;
  padding: 8px 14px;
  border-radius: 8px;
  color: #334155;
  font-weight: 500;
}

/* ACTIVE MENU (otomatis aktif sesuai halaman) */
.menu-item.router-link-active {
  background: #2563EB;
  color: white;
}
</style>