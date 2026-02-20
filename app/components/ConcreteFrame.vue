<template>
  <div ref="container" class="frame-wrap">
    <canvas ref="canvas"></canvas>

    <Transition name="label">
      <span v-if="phaseLabel" :key="phaseLabel" class="phase-label">{{ phaseLabel }}</span>
    </Transition>

    <div class="carousel">
      <button class="arrow-btn" @click="prev" aria-label="Previous">←</button>
      <span class="mode-label">{{ mode === 'concrete' ? 'Reinforced Concrete' : 'Structural Steel' }}</span>
      <button class="arrow-btn" @click="next" aria-label="Next">→</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const container  = ref(null)
const canvas     = ref(null)
const phaseLabel = ref('')
const mode       = ref('concrete')

const ALL_PHASE_NAMES = {
  concrete: [
    'Footing Reinforcement',
    'Footing Concrete',
    'Column Reinforcement',
    'Column Concrete',
    'Beam Reinforcement',
    'Beam Concrete',
    'Secondary Beam Reinforcement',
    'Secondary Beam Concrete',
  ],
  steel: [
    'Base Plate Installation',
    'Column Erection',
    'First Floor Beams',
    'Roof Beams',
    'First Floor Secondary Beams',
    'Roof Secondary Beams',
  ],
}

let renderer, scene, camera, frameGroup, clock, animId, THREE_REF
const cleanups = []
const phases   = []   // mutable — rebuilt on mode switch

let dragging = false, prevX = 0, prevY = 0

// ── Frame dimensions (shared) ───────────────────────────────────────────────
const bayW = 2.2, depth = 2.2, fl = 1.65
const cw   = 0.22, cd = 0.22, bh = 0.28, bd = 0.17
const R    = 0.030

const colH    = fl * 2 + bh / 2
const colMidY = colH / 2
const xBLen   = bayW - cw
const zBLen   = depth - cd

const colXs   = [-bayW, 0, bayW]
const colZs   = [depth / 2, -depth / 2]
const bayXs   = [-bayW / 2, bayW / 2]
const floorYs = [fl, fl * 2]

// ── Animation constants ──────────────────────────────────────────────────────
const PHASE_DUR = 1.4
const PAUSE     = 4.0
const DROP      = 4.5

function easeOut(t) { return 1 - Math.pow(1 - t, 3) }

// ── Frame clear ──────────────────────────────────────────────────────────────
function clearFrame() {
  if (!frameGroup) return
  frameGroup.traverse(obj => {
    if (obj.isMesh || obj.isLine) {
      obj.geometry?.dispose()
      obj.material?.dispose()
    }
  })
  frameGroup.clear()
  phases.length = 0
}

// ────────────────────────────────────────────────────────────────────────────
// CONCRETE BUILDERS
// ────────────────────────────────────────────────────────────────────────────
function buildConcrete(THREE) {
  const concOpts = { polygonOffset: true, polygonOffsetFactor: -1, polygonOffsetUnits: -1 }
  const mkConc = () => Object.assign(new THREE.MeshStandardMaterial({ color: 0xc6c2b8, roughness: 0.87, metalness: 0 }), concOpts)
  const mkFnd  = () => Object.assign(new THREE.MeshStandardMaterial({ color: 0xb2aea4, roughness: 0.95, metalness: 0 }), concOpts)
  const mkRbar = () => new THREE.MeshStandardMaterial({ color: 0x787870, roughness: 0.40, metalness: 0.70 })

  function bar(w, h, d, x, y, z) {
    const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mkRbar())
    m.position.set(x, y, z); m.userData.finalY = y; m.visible = false
    return m
  }

  function conc(w, h, d, x, y, z, matFn = mkConc) {
    const geo = new THREE.BoxGeometry(w, h, d)
    const m   = new THREE.Mesh(geo, matFn())
    m.renderOrder = 1; m.position.set(x, y, z); m.userData.finalY = y
    m.castShadow = m.receiveShadow = true; m.visible = false
    const el = new THREE.LineSegments(new THREE.EdgesGeometry(geo), new THREE.LineBasicMaterial({ color: 0x3a3a38 }))
    el.renderOrder = 1; m.add(el)
    return m
  }

  function addPhase(meshes) { meshes.forEach(m => frameGroup.add(m)); phases.push(meshes) }

  // Phase 0 — Footing reinforcement
  { const p = []
    for (const fx of colXs) for (const fz of colZs) {
      const y = 0.04
      for (const dz of [-0.13, 0.13]) p.push(bar(0.36, R, R, fx, y, fz + dz))
      for (const dx of [-0.13, 0.13]) p.push(bar(R, R, 0.36, fx + dx, y, fz))
      for (const [dx, dz] of [[-0.07,-0.07],[-0.07,0.07],[0.07,-0.07],[0.07,0.07]])
        p.push(bar(R, 0.28, R, fx + dx, 0.14, fz + dz))
    }
    addPhase(p) }

  // Phase 1 — Footing concrete
  { const p = []
    for (const fx of colXs) for (const fz of colZs)
      p.push(conc(0.44, 0.13, 0.44, fx, 0.065, fz, mkFnd))
    addPhase(p) }

  // Phase 2 — Column reinforcement
  { const p = []
    for (const cx of colXs) for (const cz of colZs) {
      for (const [dx, dz] of [[-0.07,-0.07],[-0.07,0.07],[0.07,-0.07],[0.07,0.07]])
        p.push(bar(R, colH, R, cx + dx, colMidY, cz + dz))
      for (const y of [0.4, 1.1, 1.65, 2.3, 3.0]) {
        p.push(bar(0.16, R, R, cx, y, cz - 0.08)); p.push(bar(0.16, R, R, cx, y, cz + 0.08))
        p.push(bar(R, R, 0.16, cx - 0.08, y, cz)); p.push(bar(R, R, 0.16, cx + 0.08, y, cz))
      }
    }
    addPhase(p) }

  // Phase 3 — Column concrete
  { const p = []
    for (const cx of colXs) for (const cz of colZs) p.push(conc(cw, colH, cd, cx, colMidY, cz))
    addPhase(p) }

  // Phase 4 — Beam reinforcement (X)
  { const p = []
    for (const bz of colZs) for (const bx of bayXs) for (const by of floorYs) {
      const yBot = by - bh/2 + 0.04, yTop = by + bh/2 - 0.04
      for (const dz of [-0.055, 0.055]) {
        p.push(bar(xBLen, R, R, bx, yBot, bz + dz)); p.push(bar(xBLen, R, R, bx, yTop, bz + dz))
      }
      for (const dx of [bx - 0.6, bx, bx + 0.6]) {
        p.push(bar(R, bh - 0.08, R, dx, by, bz - 0.055)); p.push(bar(R, bh - 0.08, R, dx, by, bz + 0.055))
        p.push(bar(R, R, 0.13, dx, yBot, bz));              p.push(bar(R, R, 0.13, dx, yTop, bz))
      }
    }
    addPhase(p) }

  // Phase 5 — Beam concrete (X)
  { const p = []
    for (const bz of colZs) for (const bx of bayXs) for (const by of floorYs)
      p.push(conc(xBLen, bh, bd, bx, by, bz))
    addPhase(p) }

  // Phase 6 — Secondary beam reinforcement (Z)
  { const p = []
    for (const cx of colXs) for (const by of floorYs) {
      const yBot = by - bh/2 + 0.04, yTop = by + bh/2 - 0.04
      for (const dx of [-0.055, 0.055]) {
        p.push(bar(R, R, zBLen, cx + dx, yBot, 0)); p.push(bar(R, R, zBLen, cx + dx, yTop, 0))
      }
      for (const dz of [-0.6, 0, 0.6]) {
        p.push(bar(0.13, R, R, cx, yBot, dz));             p.push(bar(0.13, R, R, cx, yTop, dz))
        p.push(bar(R, bh - 0.08, R, cx - 0.055, by, dz)); p.push(bar(R, bh - 0.08, R, cx + 0.055, by, dz))
      }
    }
    addPhase(p) }

  // Phase 7 — Secondary beam concrete (Z)
  { const p = []
    for (const cx of colXs) for (const by of floorYs) p.push(conc(bd, bh, zBLen, cx, by, 0))
    addPhase(p) }
}

// ────────────────────────────────────────────────────────────────────────────
// STEEL BUILDERS
// ────────────────────────────────────────────────────────────────────────────
function buildSteel(THREE) {
  const mkSteel = () => new THREE.MeshStandardMaterial({ color: 0xb83232, roughness: 0.35, metalness: 0.75 })
  const mkPlate = () => new THREE.MeshStandardMaterial({ color: 0x8c2020, roughness: 0.40, metalness: 0.78 })
  const edgeColor = 0x3a1010

  function sm(w, h, d, x, y, z, matFn = mkSteel) {
    const geo = new THREE.BoxGeometry(w, h, d)
    const m   = new THREE.Mesh(geo, matFn())
    m.position.set(x, y, z); m.userData.finalY = y
    m.castShadow = m.receiveShadow = true; m.visible = false
    m.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo), new THREE.LineBasicMaterial({ color: edgeColor })))
    return m
  }

  function addPhase(meshes) { meshes.forEach(m => frameGroup.add(m)); phases.push(meshes) }

  // H-column: two flanges (Bf wide in X) + web, axis = Y
  // Section oriented so flanges face front/back (Z direction)
  function hColumn(cx, cz) {
    const Bf = 0.20, D = 0.22, tf = 0.026, tw = 0.014
    return [
      sm(Bf, colH, tf,        cx, colMidY, cz - D/2 + tf/2),  // front flange
      sm(Bf, colH, tf,        cx, colMidY, cz + D/2 - tf/2),  // back flange
      sm(tw, colH, D - 2*tf,  cx, colMidY, cz),               // web
    ]
  }

  // I-beam running in X: flanges in Z, web thin in Z
  function iBeamX(bx, by, bz) {
    const d = 0.26, bf = 0.15, tf = 0.022, tw = 0.013
    return [
      sm(xBLen, tf,        bf, bx, by + d/2 - tf/2, bz),  // top flange
      sm(xBLen, tf,        bf, bx, by - d/2 + tf/2, bz),  // bot flange
      sm(xBLen, d - 2*tf,  tw, bx, by,               bz),  // web
    ]
  }

  // I-beam running in Z (secondary): flanges in X, web thin in X
  function iBeamZ(cx, by) {
    const d = 0.21, bf = 0.13, tf = 0.019, tw = 0.011
    return [
      sm(bf, tf,        zBLen, cx, by + d/2 - tf/2, 0),  // top flange
      sm(bf, tf,        zBLen, cx, by - d/2 + tf/2, 0),  // bot flange
      sm(tw, d - 2*tf,  zBLen, cx, by,               0),  // web
    ]
  }

  // Phase 0 — Base plates + anchor bolts
  { const p = []
    for (const fx of colXs) for (const fz of colZs) {
      p.push(sm(0.34, 0.020, 0.34, fx, 0.010, fz, mkPlate))  // plate
      for (const [dx, dz] of [[-0.12,-0.12],[-0.12,0.12],[0.12,-0.12],[0.12,0.12]])
        p.push(sm(0.018, 0.065, 0.018, fx + dx, 0.032, fz + dz, mkPlate))  // anchor bolt
    }
    addPhase(p) }

  // Phase 1 — H-columns (all 6)
  { const p = []
    for (const cx of colXs) for (const cz of colZs) p.push(...hColumn(cx, cz))
    addPhase(p) }

  // Phase 2 — First floor beams (X, fl level)
  { const p = []
    for (const bz of colZs) for (const bx of bayXs) p.push(...iBeamX(bx, fl, bz))
    addPhase(p) }

  // Phase 3 — Roof beams (X, fl*2 level)
  { const p = []
    for (const bz of colZs) for (const bx of bayXs) p.push(...iBeamX(bx, fl * 2, bz))
    addPhase(p) }

  // Phase 4 — First floor secondary beams (Z, fl level)
  { const p = []
    for (const cx of colXs) p.push(...iBeamZ(cx, fl))
    addPhase(p) }

  // Phase 5 — Roof secondary beams (Z, fl*2 level)
  { const p = []
    for (const cx of colXs) p.push(...iBeamZ(cx, fl * 2))
    addPhase(p) }
}

// ── Mode switch ──────────────────────────────────────────────────────────────
const MODES = ['concrete', 'steel']

function switchTo(newMode) {
  if (!THREE_REF || newMode === mode.value) return
  mode.value = newMode
  phaseLabel.value = ''
  clearFrame()
  if (newMode === 'concrete') buildConcrete(THREE_REF)
  else                        buildSteel(THREE_REF)
  clock.start()
}

function prev() {
  const i = MODES.indexOf(mode.value)
  switchTo(MODES[(i - 1 + MODES.length) % MODES.length])
}

function next() {
  const i = MODES.indexOf(mode.value)
  switchTo(MODES[(i + 1) % MODES.length])
}

// ── Mount ────────────────────────────────────────────────────────────────────
onMounted(async () => {
  const THREE = await import('three')
  THREE_REF = THREE

  const cont = container.value
  const el   = canvas.value
  const W    = cont.clientWidth
  const H    = cont.clientHeight

  renderer = new THREE.WebGLRenderer({ canvas: el, antialias: true, alpha: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(W, H)
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type    = THREE.PCFSoftShadowMap

  scene  = new THREE.Scene()
  clock  = new THREE.Clock()
  camera = new THREE.PerspectiveCamera(28, W / H, 0.1, 100)
  camera.position.set(0, 2.0, 14)
  camera.lookAt(0, 1.7, 0)

  scene.add(new THREE.AmbientLight(0xffffff, 0.50))
  const sun = new THREE.DirectionalLight(0xffffff, 1.05)
  sun.position.set(6, 10, 8); sun.castShadow = true
  sun.shadow.mapSize.set(1024, 1024); scene.add(sun)
  const fill = new THREE.DirectionalLight(0xb8f0d8, 0.26)
  fill.position.set(-5, 2, -5); scene.add(fill)

  frameGroup = new THREE.Group()
  frameGroup.rotation.y = Math.PI / 5
  frameGroup.rotation.x = 0.08
  scene.add(frameGroup)

  buildConcrete(THREE)

  // ── Render loop ────────────────────────────────────────────────────────────
  function animate() {
    animId = requestAnimationFrame(animate)
    if (!dragging) frameGroup.rotation.y += 0.002

    const names  = ALL_PHASE_NAMES[mode.value]
    const TOTAL  = phases.length * PHASE_DUR + PAUSE
    const t      = clock.getElapsedTime() % TOTAL
    const inPause  = t >= phases.length * PHASE_DUR
    const curPhase = inPause ? phases.length : Math.floor(t / PHASE_DUR)
    const progress = inPause ? 1 : easeOut((t % PHASE_DUR) / PHASE_DUR)

    phaseLabel.value = (!inPause && names[curPhase]) ? names[curPhase] : ''

    phases.forEach((meshes, i) => {
      if (i < curPhase) {
        for (const m of meshes) { m.visible = true; m.position.y = m.userData.finalY }
      } else if (i === curPhase) {
        for (const m of meshes) { m.visible = true; m.position.y = m.userData.finalY + DROP * (1 - progress) }
      } else {
        for (const m of meshes) { m.visible = false }
      }
    })

    renderer.render(scene, camera)
  }
  animate()

  // ── Drag ──────────────────────────────────────────────────────────────────
  function startDrag(x, y) { dragging = true; prevX = x; prevY = y; el.style.cursor = 'grabbing' }
  function moveDrag(x, y) {
    if (!dragging) return
    frameGroup.rotation.y += (x - prevX) * 0.011
    frameGroup.rotation.x  = Math.max(-Math.PI / 3, Math.min(Math.PI / 3, frameGroup.rotation.x + (y - prevY) * 0.009))
    prevX = x; prevY = y
  }
  function endDrag() { dragging = false; el.style.cursor = 'grab' }

  const onMouseDown  = e => startDrag(e.clientX, e.clientY)
  const onMouseMove  = e => moveDrag(e.clientX, e.clientY)
  const onMouseUp    = () => endDrag()
  const onTouchStart = e => startDrag(e.touches[0].clientX, e.touches[0].clientY)
  const onTouchMove  = e => { e.preventDefault(); moveDrag(e.touches[0].clientX, e.touches[0].clientY) }
  const onTouchEnd   = () => endDrag()

  el.addEventListener('mousedown',  onMouseDown)
  el.addEventListener('touchstart', onTouchStart, { passive: false })
  el.addEventListener('touchmove',  onTouchMove,  { passive: false })
  el.addEventListener('touchend',   onTouchEnd)
  window.addEventListener('mousemove', onMouseMove)
  window.addEventListener('mouseup',   onMouseUp)
  el.style.cursor = 'grab'

  // ── Resize ────────────────────────────────────────────────────────────────
  function onResize() {
    const w = cont.clientWidth, h = cont.clientHeight
    if (!w || !h) return
    renderer.setSize(w, h); camera.aspect = w / h; camera.updateProjectionMatrix()
  }
  window.addEventListener('resize', onResize)

  cleanups.push(
    () => el.removeEventListener('mousedown',     onMouseDown),
    () => el.removeEventListener('touchstart',    onTouchStart),
    () => el.removeEventListener('touchmove',     onTouchMove),
    () => el.removeEventListener('touchend',      onTouchEnd),
    () => window.removeEventListener('mousemove', onMouseMove),
    () => window.removeEventListener('mouseup',   onMouseUp),
    () => window.removeEventListener('resize',    onResize),
  )
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animId)
  clearFrame()
  renderer?.dispose()
  cleanups.forEach(fn => fn())
})
</script>

<style scoped>
.frame-wrap {
  position: relative;
  width: 100%;
  height: 100%;
  min-height: 320px;
}

.frame-wrap canvas {
  display: block;
  width: 100% !important;
  height: 100% !important;
}

/* Phase label */
.phase-label {
  position: absolute;
  bottom: 44px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--muted);
  pointer-events: none;
  white-space: nowrap;
}

.label-enter-active,
.label-leave-active { transition: opacity 0.3s; }
.label-enter-from,
.label-leave-to     { opacity: 0; }

/* Carousel toggle */
.carousel {
  position: absolute;
  bottom: 16px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  align-items: center;
  gap: 12px;
  pointer-events: all;
}

.arrow-btn {
  background: none;
  border: none;
  padding: 0;
  font-family: inherit;
  font-size: 14px;
  color: var(--muted);
  cursor: pointer;
  transition: color 0.2s;
  line-height: 1;
}

.arrow-btn:hover {
  color: var(--ink);
}

.mode-label {
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--ink);
  white-space: nowrap;
  pointer-events: none;
}
</style>
