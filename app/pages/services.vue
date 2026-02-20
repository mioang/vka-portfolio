<template>
  <section class="services">
    <div class="services-inner">

      <div class="page-header">
        <span class="section-index">03</span>
        <h2 class="section-title">Services<span class="title-dot">.</span></h2>
      </div>

      <div class="rule"></div>

      <Transition name="view" mode="out-in">

        <!-- ── LIST VIEW ─────────────────────────────────────────────── -->
        <div v-if="!active" key="list">
          <ul class="services-list">
            <li
              v-for="(service, i) in services"
              :key="service.name"
              class="service-item"
              @click="open(service)"
            >
              <span class="service-num">{{ String(i + 1).padStart(2, '0') }}</span>
              <div class="service-body">
                <h3 class="service-name">{{ service.name }}</h3>
                <p class="service-desc">{{ service.desc }}</p>
              </div>
              <div class="service-right">
                <span class="service-price">{{ service.price }}</span>
                <ul class="service-tags">
                  <li v-for="item in service.items" :key="item.name">{{ item.name }}</li>
                </ul>
              </div>
              <span class="service-arrow">→</span>
            </li>
          </ul>

          <div class="rule"></div>

          <div class="cta-row">
            <p class="cta-heading">Have a project in mind?</p>
            <a href="https://wa.me/6281293214496" target="_blank" rel="noopener noreferrer" class="cta-link">
              Get in touch <span class="arrow">→</span>
            </a>
          </div>
        </div>

        <!-- ── DETAIL VIEW ────────────────────────────────────────────── -->
        <div v-else key="detail" class="detail-view">

          <button class="back-btn" @click="close">← Services</button>

          <div class="detail-layout">

            <!-- Left: large title + sub-item list -->
            <div class="detail-left">
              <h2 class="detail-title">{{ active.name }}</h2>
              <ul class="item-list">
                <li
                  v-for="(item, i) in active.items"
                  :key="item.name"
                  class="item-row"
                  :class="{ 'is-active': selected === item }"
                  @click="selected = item"
                >
                  <span class="item-num">{{ String(i + 1).padStart(2, '0') }}</span>
                  <span class="item-name">{{ item.name }}</span>
                  <span class="item-arr">→</span>
                </li>
              </ul>
            </div>

            <!-- Right: description panel -->
            <div class="detail-right">
              <Transition name="desc" mode="out-in">
                <div v-if="selected" :key="selected.name" class="desc-panel">
                  <span class="desc-label">{{ selected.name }}</span>
                  <p class="desc-text">{{ selected.desc }}</p>
                </div>
                <div v-else key="overview" class="desc-panel">
                  <p class="desc-text muted">{{ active.desc }}</p>
                  <span class="desc-hint">Select an item on the left.</span>
                </div>
              </Transition>
            </div>

          </div>
        </div>

      </Transition>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const active   = ref(null)
const selected = ref(null)

function open(service) {
  active.value   = service
  selected.value = null
}

function close() {
  active.value   = null
  selected.value = null
}

const services = [
  {
    name: 'Structural Analysis & Design',
    price: 'IDR 30.000 / m²',
    desc: 'Comprehensive structural analysis and design for buildings and infrastructure — covering load calculations, member sizing, and full structural documentation.',
    items: [
      {
        name: 'Concrete Design',
        desc: 'Reinforced concrete member design in accordance with SNI and ACI standards, covering beams, columns, slabs, and walls. Includes detailing and preparation of reinforcement drawings.',
      },
      {
        name: 'Steel Design',
        desc: 'Structural steel member design and connection design per SNI and AISC standards. Covers rolled sections, built-up members, and bolted or welded connections.',
      },
      {
        name: 'Load Analysis',
        desc: 'Systematic determination of dead, live, wind, and seismic loads in accordance with applicable codes. Includes load path tracing and load combination assessment.',
      },
      {
        name: 'Structural Drawings',
        desc: 'Production of comprehensive structural drawing sets — framing plans, sections, details, and schedules — ready for construction and permit submission.',
      },
    ],
  },
  {
    name: 'Structural Inspection & Assessment',
    price: 'Call for quote',
    desc: 'On-site inspection and technical evaluation of existing structures, identifying deficiencies and providing actionable recommendations for repair or retrofit.',
    items: [
      {
        name: 'Condition Assessment',
        desc: 'Visual and instrument-assisted inspection of structural elements to evaluate their current condition, identifying signs of distress, deterioration, or non-compliance.',
      },
      {
        name: 'Damage Evaluation',
        desc: 'Technical assessment of structural damage following incidents such as earthquakes, overloading, or construction defects — with classification of severity and urgency.',
      },
      {
        name: 'Retrofit Design',
        desc: 'Engineering design of structural retrofits and strengthening measures, including section enlargement, steel jacketing, post-installed anchorage, and base isolation.',
      },
      {
        name: 'Reporting',
        desc: 'Preparation of formal technical inspection reports with findings, photographic documentation, structural calculations, and prioritised recommendations.',
      },
    ],
  },
  {
    name: 'Engineering Consultation',
    price: 'Call for quote',
    desc: 'Technical advisory for developers, architects, and contractors — from early-stage feasibility through to construction support and peer review.',
    items: [
      {
        name: 'Feasibility Study',
        desc: 'Preliminary structural assessment of proposed schemes to establish viability, identify constraints, and inform project planning and budgeting at an early stage.',
      },
      {
        name: 'Peer Review',
        desc: 'Independent review of structural designs and calculations prepared by others, verifying compliance with applicable codes and engineering standards.',
      },
      {
        name: 'Construction Support',
        desc: 'Technical assistance during construction — responding to site queries, reviewing shop drawings, and conducting periodic site visits to verify structural intent.',
      },
      {
        name: 'Code Compliance',
        desc: 'Assessment and documentation of structural designs for compliance with Indonesian national standards (SNI) and relevant international codes.',
      },
    ],
  },
]
</script>

<style scoped>
.services {
  padding: 80px 48px;
  min-height: calc(100vh - var(--nav-h));
}

.services-inner {
  max-width: 1200px;
  margin: 0 auto;
}

/* Header */
.page-header {
  display: flex;
  align-items: baseline;
  gap: 20px;
  margin-bottom: 28px;
}

.section-index {
  font-size: 11px;
  font-weight: 600;
  color: var(--accent);
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.section-title {
  font-size: clamp(40px, 6vw, 80px);
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1;
}

.title-dot {
  color: var(--accent);
}

.rule {
  width: 100%;
  height: 1px;
  background: var(--border);
  margin: 48px 0;
}

/* ── LIST VIEW ──────────────────────────────────────────────────── */
.services-list {
  list-style: none;
}

.service-item {
  display: grid;
  grid-template-columns: 56px 1fr auto 32px;
  gap: 40px;
  align-items: start;
  padding: 40px 0;
  border-bottom: 1px solid var(--border);
  cursor: pointer;
}

.service-item:first-child {
  border-top: 1px solid var(--border);
}

.service-item:hover .service-name {
  color: var(--accent);
}

.service-item:hover .service-arrow {
  transform: translateX(4px);
  color: var(--accent);
}

.service-num {
  font-size: 11px;
  font-weight: 500;
  color: var(--muted);
  letter-spacing: 0.12em;
  padding-top: 6px;
}

.service-name {
  font-size: clamp(22px, 3vw, 36px);
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 14px;
  transition: color 0.2s;
}

.service-desc {
  font-size: 15px;
  line-height: 1.75;
  color: var(--muted);
  max-width: 520px;
}

.service-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 16px;
  padding-top: 6px;
}

.service-price {
  font-size: 13px;
  font-weight: 600;
  color: var(--ink);
  letter-spacing: 0.03em;
  white-space: nowrap;
}

.service-tags {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
  align-items: flex-end;
}

.service-tags li {
  font-size: 11px;
  font-weight: 500;
  color: var(--muted);
  letter-spacing: 0.07em;
  white-space: nowrap;
}

.service-arrow {
  font-size: 16px;
  color: var(--muted);
  padding-top: 4px;
  align-self: center;
  transition: transform 0.2s, color 0.2s;
}

/* CTA */
.cta-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0 40px;
}

.cta-heading {
  font-size: clamp(24px, 3.5vw, 44px);
  font-weight: 700;
  letter-spacing: -0.02em;
}

.cta-link {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--ink);
  border-bottom: 1px solid var(--ink);
  padding-bottom: 2px;
  transition: color 0.2s, border-color 0.2s;
}

.cta-link:hover {
  color: var(--accent);
  border-color: var(--accent);
}

.arrow {
  display: inline-block;
  transition: transform 0.2s;
}

.cta-link:hover .arrow {
  transform: translateX(4px);
}

/* ── DETAIL VIEW ────────────────────────────────────────────────── */
.back-btn {
  background: none;
  border: none;
  padding: 0;
  font-family: inherit;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
  cursor: pointer;
  transition: color 0.2s;
  margin-bottom: 48px;
  display: block;
}

.back-btn:hover {
  color: var(--ink);
}

.detail-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: start;
}

.detail-title {
  font-size: clamp(28px, 4vw, 56px);
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.05;
  margin-bottom: 48px;
}

.item-list {
  list-style: none;
}

.item-row {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 20px 0;
  border-bottom: 1px solid var(--border);
  cursor: pointer;
}

.item-row:first-child {
  border-top: 1px solid var(--border);
}

.item-num {
  font-size: 11px;
  font-weight: 500;
  color: var(--muted);
  letter-spacing: 0.1em;
  flex-shrink: 0;
}

.item-name {
  font-size: 18px;
  font-weight: 600;
  letter-spacing: -0.01em;
  flex: 1;
  transition: color 0.2s;
}

.item-arr {
  font-size: 14px;
  color: var(--muted);
  transition: transform 0.2s, color 0.2s;
}

.item-row:hover .item-name,
.item-row.is-active .item-name {
  color: var(--accent);
}

.item-row:hover .item-arr,
.item-row.is-active .item-arr {
  transform: translateX(4px);
  color: var(--accent);
}

/* Description panel */
.detail-right {
  position: sticky;
  top: calc(var(--nav-h) + 40px);
}

.desc-panel {
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding-top: 8px;
}

.desc-label {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--accent);
}

.desc-text {
  font-size: 16px;
  line-height: 1.85;
  color: var(--ink);
}

.desc-text.muted {
  color: var(--muted);
}

.desc-hint {
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--border);
}

/* ── Transitions ─────────────────────────────────────────────────── */
.view-enter-active,
.view-leave-active {
  transition: opacity 0.22s ease, transform 0.22s ease;
}

.view-enter-from {
  opacity: 0;
  transform: translateX(20px);
}

.view-leave-to {
  opacity: 0;
  transform: translateX(-20px);
}

.desc-enter-active,
.desc-leave-active {
  transition: opacity 0.18s ease, transform 0.18s ease;
}

.desc-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.desc-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* ── Mobile ──────────────────────────────────────────────────────── */
@media (max-width: 768px) {
  .services {
    padding: 60px 24px;
  }

  .service-item {
    grid-template-columns: 40px 1fr;
    grid-template-rows: auto auto;
    gap: 0 20px;
  }

  .service-right {
    grid-column: 2;
    align-items: flex-start;
    padding-top: 10px;
    gap: 0;
  }

  .service-price {
    font-size: 12px;
  }

  .service-tags,
  .service-arrow {
    display: none;
  }

  .cta-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 24px;
  }

  .detail-layout {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .detail-right {
    position: static;
  }

  .detail-title {
    margin-bottom: 32px;
  }

  .item-name {
    font-size: 15px;
  }
}
</style>
