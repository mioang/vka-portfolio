<template>
  <section class="home">
    <div class="home-inner">

      <div class="home-top">
        <span class="tag">Structural Engineer</span>
        <span class="index-num">01</span>
      </div>

      <div class="home-hero">
        <div class="hero-name">
          <div class="accent-dot"></div>
          <h1>
            <span class="name-line">Viryandi</span>
            <span class="name-line accent">Komio</span>
            <span class="name-line">Anggani</span>
          </h1>
        </div>

        <div class="hero-frame">
          <ClientOnly>
            <ConcreteFrame />
          </ClientOnly>
        </div>

        <div class="hero-mobile-frame">
          <ClientOnly>
            <IsoFrame />
          </ClientOnly>
        </div>

        <div class="hero-tagline">
          <p>Designing structures that<br>stand with clarity, precision,<br>and purpose.</p>
          <div class="tagline-links">
            <NuxtLink to="/about" class="nav-cta">About →</NuxtLink>
            <NuxtLink to="/services" class="nav-cta">Services →</NuxtLink>
          </div>
        </div>
      </div>

      <div class="home-footer">
        <div class="rule"></div>
        <div class="bottom-row">
          <span class="location">Jakarta, Indonesia · 2026</span>
          <NuxtLink to="/services" class="cta">
            Explore Work <span class="arrow">→</span>
          </NuxtLink>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
.home {
  min-height: calc(100vh - var(--nav-h));
  padding: 0 48px;
  display: flex;
  align-items: stretch;
}

.home-inner {
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 56px 0 40px;
}

/* Top row */
.home-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.tag {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--accent);
}

.index-num {
  font-size: 11px;
  font-weight: 400;
  color: var(--muted);
  letter-spacing: 0.1em;
}

/* Hero */
.home-hero {
  flex: 1;
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: stretch;
  gap: 0;
}

.hero-name {
  position: relative;
  align-self: center;
}

.hero-frame {
  align-self: stretch;
  min-height: 320px;
}

.accent-dot {
  position: absolute;
  top: -12px;
  left: 0;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--accent);
}

.hero-tagline {
  align-self: center;
  padding-bottom: 6px;
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.hero-name h1 {
  display: flex;
  flex-direction: column;
  font-size: clamp(40px, 6.5vw, 96px);
  font-weight: 700;
  line-height: 0.92;
  letter-spacing: -0.03em;
}

.name-line {
  display: block;
}

.name-line.accent {
  color: var(--accent);
}

.hero-tagline p {
  font-size: 18px;
  font-weight: 300;
  line-height: 1.7;
  color: var(--muted);
}

.tagline-links {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.nav-cta {
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--muted);
  transition: color 0.2s;
}

.nav-cta:hover {
  color: var(--ink);
}

/* Footer row */
.rule {
  width: 100%;
  height: 1px;
  background: var(--border);
  margin-bottom: 24px;
}

.bottom-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.location {
  font-size: 11px;
  font-weight: 400;
  color: var(--muted);
  letter-spacing: 0.08em;
}

.cta {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--ink);
  transition: color 0.2s;
}

.cta:hover {
  color: var(--accent);
}

.arrow {
  display: inline-block;
  transition: transform 0.2s;
}

.cta:hover .arrow {
  transform: translateX(4px);
}

.hero-mobile-frame {
  display: none;
}

/* Mobile */
@media (max-width: 768px) {
  .home {
    padding: 0 24px;
  }

  .home-hero {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .hero-frame {
    display: none;
  }

  .hero-mobile-frame {
    display: block;
    height: 260px;
  }

  .hero-name h1 {
    font-size: clamp(52px, 14vw, 96px);
  }

  .hero-tagline p {
    font-size: 16px;
  }
}
</style>
