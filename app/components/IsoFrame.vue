<template>
  <div ref="container" class="iso-wrap">
    <canvas ref="canvas"></canvas>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const container = ref(null)
const canvas    = ref(null)

let renderer, camera, animId
const cleanups = []

onMounted(async () => {
  const THREE = await import('three')

  const cont = container.value
  const el   = canvas.value
  const W    = cont.clientWidth
  const H    = cont.clientHeight || 260

  renderer = new THREE.WebGLRenderer({ canvas: el, antialias: true, alpha: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(W, H)
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type    = THREE.PCFSoftShadowMap

  const scene = new THREE.Scene()

  // Orthographic camera — true isometric angle
  const s      = 4.0
  const aspect = W / H
  camera = new THREE.OrthographicCamera(-s * aspect, s * aspect, s, -s, 0.1, 200)
  camera.position.set(14, 10, 14)
  camera.lookAt(0, 1.7, 0)

  // Lights
  scene.add(new THREE.AmbientLight(0xffffff, 0.55))
  const sun = new THREE.DirectionalLight(0xffffff, 1.0)
  sun.position.set(8, 14, 8)
  sun.castShadow = true
  sun.shadow.mapSize.set(1024, 1024)
  scene.add(sun)
  const fill = new THREE.DirectionalLight(0xb8f0d8, 0.28)
  fill.position.set(-6, 3, -6)
  scene.add(fill)

  // Frame group — slight Y rotation so front face isn't dead-on
  const frame = new THREE.Group()
  frame.rotation.y = -Math.PI / 10
  scene.add(frame)

  // Materials
  const concOpts = { polygonOffset: true, polygonOffsetFactor: -1, polygonOffsetUnits: -1 }
  const mkConc = () => Object.assign(
    new THREE.MeshStandardMaterial({ color: 0xc6c2b8, roughness: 0.87, metalness: 0 }),
    concOpts
  )
  const mkFnd = () => Object.assign(
    new THREE.MeshStandardMaterial({ color: 0xb2aea4, roughness: 0.95, metalness: 0 }),
    concOpts
  )

  function box(w, h, d, x, y, z, matFn = mkConc) {
    const geo  = new THREE.BoxGeometry(w, h, d)
    const mesh = new THREE.Mesh(geo, matFn())
    mesh.position.set(x, y, z)
    mesh.castShadow = mesh.receiveShadow = true
    mesh.renderOrder = 1
    mesh.add(new THREE.LineSegments(
      new THREE.EdgesGeometry(geo),
      new THREE.LineBasicMaterial({ color: 0x3a3a38 })
    ))
    frame.add(mesh)
  }

  // Shared dimensions (same as ConcreteFrame)
  const bayW = 2.2, depth = 2.2, fl = 1.65
  const cw   = 0.22, cd = 0.22, bh = 0.28, bd = 0.17
  const colH    = fl * 2 + bh / 2
  const colMidY = colH / 2
  const xBLen   = bayW - cw
  const zBLen   = depth - cd
  const colXs   = [-bayW, 0, bayW]
  const colZs   = [depth / 2, -depth / 2]
  const bayXs   = [-bayW / 2, bayW / 2]
  const floorYs = [fl, fl * 2]

  // Footings
  for (const fx of colXs) for (const fz of colZs)
    box(0.44, 0.13, 0.44, fx, 0.065, fz, mkFnd)

  // Columns
  for (const cx of colXs) for (const cz of colZs)
    box(cw, colH, cd, cx, colMidY, cz)

  // X beams
  for (const bz of colZs) for (const bx of bayXs) for (const by of floorYs)
    box(xBLen, bh, bd, bx, by, bz)

  // Z beams
  for (const cx of colXs) for (const by of floorYs)
    box(bd, bh, zBLen, cx, by, 0)

  // Render loop — slow rotation
  function animate() {
    animId = requestAnimationFrame(animate)
    frame.rotation.y += 0.002
    renderer.render(scene, camera)
  }
  animate()

  function onResize() {
    const w = cont.clientWidth
    const h = cont.clientHeight || 260
    if (!w || !h) return
    const a = w / h
    camera.left  = -s * a
    camera.right =  s * a
    camera.updateProjectionMatrix()
    renderer.setSize(w, h)
    renderer.render(scene, camera)
  }
  window.addEventListener('resize', onResize)
  cleanups.push(() => window.removeEventListener('resize', onResize))
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animId)
  renderer?.dispose()
  cleanups.forEach(fn => fn())
})
</script>

<style scoped>
.iso-wrap {
  width: 100%;
  height: 100%;
}

.iso-wrap canvas {
  display: block;
  width: 100% !important;
  height: 100% !important;
}
</style>
