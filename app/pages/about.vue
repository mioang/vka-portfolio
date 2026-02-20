<template>
  <section class="about">
    <div class="about-inner">

      <div class="page-header">
        <span class="section-index">02</span>
        <h2 class="section-title">About<span class="title-dot">.</span></h2>
      </div>

      <div class="rule"></div>

      <div class="about-grid">

        <div class="bio-col">
          <span class="col-label">Biography</span>
          <p class="bio-text">
            Viryandi Komio Anggani is a structural engineer based in Jakarta, Indonesia, specialising in the analysis and design of buildings and civil infrastructure. Every project is approached with rigorous technical thinking — from load assessment through to detailed structural documentation.
          </p>
          <p class="bio-text">
            With a strong foundation in both reinforced concrete and steel structures, the work balances structural integrity with efficiency, ensuring that every solution is safe, economical, and buildable.
          </p>
          <p class="bio-text">
            Available for project-based engagements, design consultations, and long-term collaborations across residential, commercial, and industrial sectors.
          </p>
        </div>

        <div class="info-col">
          <div class="info-item" v-for="item in info" :key="item.label">
            <span class="info-label">{{ item.label }}</span>
            <span class="info-value">{{ item.value }}</span>
          </div>
        </div>

      </div>

      <div class="rule"></div>

      <!-- Education & Experience -->
      <div class="timeline-grid">

        <div class="timeline-col">
          <span class="col-label">Education</span>
          <div class="timeline-list">
            <div class="timeline-item" v-for="item in education" :key="item.degree">
              <div class="timeline-meta">
                <span class="timeline-year">{{ item.year }}</span>
              </div>
              <div class="timeline-body">
                <h4 class="timeline-title">{{ item.degree }}</h4>
                <span class="timeline-sub">{{ item.institution }}</span>
                <p v-if="item.note" class="timeline-note">{{ item.note }}</p>
              </div>
            </div>
          </div>
        </div>

        <div class="timeline-col">
          <span class="col-label">Experience</span>
          <div class="timeline-list">
            <div class="timeline-item" v-for="item in experience" :key="item.role">
              <div class="timeline-meta">
                <span class="timeline-year">{{ item.year }}</span>
              </div>
              <div class="timeline-body">
                <h4 class="timeline-title">{{ item.role }}</h4>
                <span class="timeline-sub">{{ item.company }}</span>
                <p v-if="item.note" class="timeline-note">{{ item.note }}</p>
              </div>
            </div>
          </div>
        </div>

      </div>

      <div class="rule"></div>

      <div class="skills-section">
        <span class="col-label">Expertise</span>
        <div class="skills-grid">
          <span class="skill-tag" v-for="skill in skills" :key="skill">{{ skill }}</span>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
const info = [
  { label: 'Discipline', value: 'Structural Engineering' },
  { label: 'Location', value: 'Jakarta, Indonesia' },
  { label: 'Available for', value: 'Freelance & Consultation' },
  { label: 'Languages', value: 'Indonesian, English, Chinese' },
  { label: 'Status', value: 'Open for projects & Collaborations.' },
]

const education = [
    {
    year: '2021 – 2022',
    degree: 'Msc Civil Engineering',
    institution: 'University of Exeter',
    note: 'Graduated with distinction.Msc Academic Awards (Top of Class)',
  },
  {
    year: '2015 – 2018',
    degree: 'B.Eng(Hons). Civil Engineering',
    institution: 'Xi an Jiaotong Liverpool University',
    note: '-',
  },
]

const experience = [
  {
    year: '2024 – Present',
    role: 'Structural Engineer',
    company: 'PT Kovan Berjaya Altaindo',
    note: 'Structural analysis and design for residential and commercial projects across Jakarta and surrounding regions.',
  },
  {
    year: '2022 – 2023',
    role: 'Graduate Bridge Engineer ',
    company: 'WSP In the UK',
    note: 'Bridge inspections in accordance with CAFA frameworks, level 0-2 bridge assessment in Wales and England. Digitalized site inspection note taking using Fulcrum app. ',
  },
  {
    year: '2018-2021',
    role: 'Civil Site Engineer',
    company: 'PT Kovan Berjaya Altaindo',
    note: 'Assisted in quality control and scheduling during construction.',
  },
]

const skills = [
  'Structural Analysis',
  'Reinforced Concrete Design',
  'Steel Structure Design',
  'Foundation Design',
  'Finite Element Analysis',
  'Seismic Design',
  'AutoCAD / Revit',
  'Technical Reporting',
]
</script>

<style scoped>
.about {
  padding: 80px 48px;
  min-height: calc(100vh - var(--nav-h));
}

.about-inner {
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

/* Bio grid */
.about-grid {
  display: grid;
  grid-template-columns: 3fr 2fr;
  gap: 80px;
}

.col-label {
  display: block;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 24px;
}

.bio-text {
  font-size: 16px;
  line-height: 1.8;
  color: var(--ink);
  margin-bottom: 20px;
}

.bio-text:last-child {
  margin-bottom: 0;
}

/* Info list */
.info-col {
  display: flex;
  flex-direction: column;
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: 5px;
  padding: 20px 0;
  border-bottom: 1px solid var(--border);
}

.info-item:first-child {
  border-top: 1px solid var(--border);
}

.info-label {
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--muted);
}

.info-value {
  font-size: 15px;
  font-weight: 500;
  color: var(--ink);
}

/* Timeline */
.timeline-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
}

.timeline-list {
  display: flex;
  flex-direction: column;
}

.timeline-item {
  display: grid;
  grid-template-columns: 100px 1fr;
  gap: 24px;
  padding: 24px 0;
  border-bottom: 1px solid var(--border);
}

.timeline-item:first-child {
  border-top: 1px solid var(--border);
}

.timeline-year {
  font-size: 11px;
  font-weight: 500;
  color: var(--accent);
  letter-spacing: 0.06em;
  padding-top: 3px;
  white-space: nowrap;
}

.timeline-title {
  font-size: 16px;
  font-weight: 600;
  letter-spacing: -0.01em;
  margin-bottom: 5px;
}

.timeline-sub {
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--muted);
}

.timeline-note {
  font-size: 14px;
  line-height: 1.7;
  color: var(--muted);
  margin-top: 10px;
}

/* Skills */
.skills-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.skill-tag {
  display: inline-flex;
  padding: 9px 18px;
  border: 1px solid var(--border);
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.05em;
  cursor: default;
  transition: background 0.2s, color 0.2s, border-color 0.2s;
}

.skill-tag:hover {
  background: var(--ink);
  color: var(--bg);
  border-color: var(--ink);
}

/* Mobile */
@media (max-width: 768px) {
  .about {
    padding: 60px 24px;
  }

  .about-grid,
  .timeline-grid {
    grid-template-columns: 1fr;
    gap: 48px;
  }

  .timeline-item {
    grid-template-columns: 1fr;
    gap: 8px;
  }
}
</style>
