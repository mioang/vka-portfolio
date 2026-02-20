<template>
  <div class="site">
    <header class="header">
      <NuxtLink to="/" class="logo">VKA</NuxtLink>
      <nav class="nav">
        <NuxtLink to="/" exact-active-class="is-active">Index</NuxtLink>
        <NuxtLink to="/about" active-class="is-active">About</NuxtLink>
        <NuxtLink to="/services" active-class="is-active">Services</NuxtLink>
      </nav>
    </header>

    <main class="main">
      <slot />
    </main>

    <footer class="footer">
      <span>Viryandi Komio Anggani</span>
      <span>© 2026</span>
    </footer>
  </div>
</template>

<style scoped>
.site {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  height: var(--nav-h);
  background: var(--bg);
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 48px;
}

.logo {
  font-weight: 700;
  font-size: 13px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--accent);
}

.nav {
  display: flex;
  gap: 36px;
}

.nav a {
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--muted);
  transition: color 0.2s;
}

.nav a:hover,
.nav a.is-active {
  color: var(--ink);
}

.main {
  flex: 1;
  padding-top: var(--nav-h);
}

.footer {
  border-top: 1px solid var(--border);
  padding: 20px 48px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 11px;
  font-weight: 400;
  letter-spacing: 0.06em;
  color: var(--muted);
}

@media (max-width: 640px) {
  .header {
    padding: 0 24px;
  }

  .nav {
    gap: 20px;
  }

  .footer {
    padding: 16px 24px;
  }
}
</style>
