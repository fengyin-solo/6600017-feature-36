<template>
  <canvas ref="canvasRef" class="w-full h-full bg-black cursor-crosshair"
    @click="onClick" @wheel.prevent="onWheel" />
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { useSkyStore } from '../store/sky'

const store = useSkyStore()
const canvasRef = ref<HTMLCanvasElement | null>(null)
let animId = 0

function convexHull(points: [number, number][]): [number, number][] {
  if (points.length < 3) return points
  const cross = (o: [number, number], a: [number, number], b: [number, number]) =>
    (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])
  const sorted = [...points].sort((a, b) => a[0] - b[0] || a[1] - b[1])
  const lower: [number, number][] = []
  for (const p of sorted) {
    while (lower.length >= 2 && cross(lower[lower.length - 2], lower[lower.length - 1], p) <= 0) lower.pop()
    lower.push(p)
  }
  const upper: [number, number][] = []
  for (let i = sorted.length - 1; i >= 0; i--) {
    const p = sorted[i]
    while (upper.length >= 2 && cross(upper[upper.length - 2], upper[upper.length - 1], p) <= 0) upper.pop()
    upper.push(p)
  }
  return lower.slice(0, -1).concat(upper.slice(0, -1))
}

function draw() {
  const canvas = canvasRef.value
  if (!canvas) { animId = requestAnimationFrame(draw); return }
  const ctx = canvas.getContext('2d')!
  const w = canvas.width = canvas.offsetWidth * 2
  const h = canvas.height = canvas.offsetHeight * 2
  const cx = w / 2, cy = h / 2
  const scale = Math.min(w, h) * store.zoom

  // background
  ctx.fillStyle = '#000814'
  ctx.fillRect(0, 0, w, h)

  // random background stars
  const rng = (seed: number) => { let s = seed; return () => { s = (s * 16807) % 2147483647; return s / 2147483647 } }
  const r = rng(42)
  for (let i = 0; i < 300; i++) {
    ctx.fillStyle = `rgba(255,255,255,${r() * 0.4})`
    ctx.beginPath()
    ctx.arc(r() * w, r() * h, r() * 1.5, 0, Math.PI * 2)
    ctx.fill()
  }

  // grid
  if (store.showGrid) {
    ctx.strokeStyle = 'rgba(100,100,200,0.15)'
    ctx.lineWidth = 1
    for (let dec = -60; dec <= 60; dec += 30) {
      ctx.beginPath()
      for (let ra = 0; ra <= 24; ra += 0.5) {
        const [x, y] = store.projectStar(ra, dec, cx, cy, scale)
        if (x < -500) continue
        ra === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y)
      }
      ctx.stroke()
    }
    for (let ra = 0; ra < 24; ra += 2) {
      ctx.beginPath()
      for (let dec = -90; dec <= 90; dec += 5) {
        const [x, y] = store.projectStar(ra, dec, cx, cy, scale)
        if (x < -500) continue
        dec === -90 ? ctx.moveTo(x, y) : ctx.lineTo(x, y)
      }
      ctx.stroke()
    }
  }

  // selected constellation area fill (convex hull)
  if (store.selectedConstellation) {
    const pts: [number, number][] = []
    for (const idx of store.selectedConstellation.stars) {
      const star = store.STARS[idx]
      const [x, y] = store.projectStar(star.ra, star.dec, cx, cy, scale)
      if (x >= -500) pts.push([x, y])
    }
    if (pts.length >= 3) {
      const hull = convexHull(pts)
      const grad = ctx.createRadialGradient(
        pts.reduce((s, p) => s + p[0], 0) / pts.length,
        pts.reduce((s, p) => s + p[1], 0) / pts.length,
        0,
        pts.reduce((s, p) => s + p[0], 0) / pts.length,
        pts.reduce((s, p) => s + p[1], 0) / pts.length,
        Math.max(...pts.map(p => Math.hypot(p[0] - cx, p[1] - cy))) + 100
      )
      grad.addColorStop(0, 'rgba(0, 220, 255, 0.18)')
      grad.addColorStop(1, 'rgba(0, 220, 255, 0.0)')
      ctx.fillStyle = grad
      ctx.beginPath()
      hull.forEach((p, i) => i === 0 ? ctx.moveTo(p[0], p[1]) : ctx.lineTo(p[0], p[1]))
      ctx.closePath()
      ctx.fill()

      // dashed border outline
      ctx.strokeStyle = 'rgba(0, 220, 255, 0.5)'
      ctx.lineWidth = 2
      ctx.setLineDash([8, 6])
      ctx.beginPath()
      hull.forEach((p, i) => i === 0 ? ctx.moveTo(p[0], p[1]) : ctx.lineTo(p[0], p[1]))
      ctx.closePath()
      ctx.stroke()
      ctx.setLineDash([])
    }
  }

  // constellation lines
  if (store.showConstLines) {
    for (const c of store.CONSTELLATIONS) {
      const isSelected = store.selectedConstellation?.name === c.name
      if (isSelected) {
        ctx.strokeStyle = 'rgba(0, 220, 255, 0.95)'
        ctx.lineWidth = 3.5
        ctx.shadowColor = 'rgba(0, 220, 255, 0.8)'
        ctx.shadowBlur = 10
      } else {
        ctx.strokeStyle = 'rgba(100,180,255,0.4)'
        ctx.lineWidth = 1.5
        ctx.shadowBlur = 0
      }
      for (const [i, j] of c.lines) {
        const s1 = store.STARS[i], s2 = store.STARS[j]
        const [x1, y1] = store.projectStar(s1.ra, s1.dec, cx, cy, scale)
        const [x2, y2] = store.projectStar(s2.ra, s2.dec, cx, cy, scale)
        if (x1 < -500 || x2 < -500) continue
        ctx.beginPath()
        ctx.moveTo(x1, y1)
        ctx.lineTo(x2, y2)
        ctx.stroke()
      }
      ctx.shadowBlur = 0
    }
  }

  // stars
  for (const star of store.STARS) {
    const [x, y] = store.projectStar(star.ra, star.dec, cx, cy, scale)
    if (x < -500 || x > w + 500 || y < -500 || y > h + 500) continue
    const radius = store.starRadius(star.mag)
    const color = store.spectralColor(star.spectral)
    const isSelectedStar = store.selectedStar?.name === star.name
    const isInSelectedConst = store.isStarInSelectedConstellation(star)

    // glow
    let glowRadius = radius * 3
    let glowAlpha = 1
    if (isSelectedStar) {
      glowRadius = radius * 7
      glowAlpha = 1
    } else if (isInSelectedConst) {
      glowRadius = radius * 4.5
      glowAlpha = 1
    }
    const glowColor = isSelectedStar
      ? 'rgba(255, 190, 60,'
      : isInSelectedConst
        ? 'rgba(0, 220, 255,'
        : color.replace(')', ',').slice(0, -1) + ','
    const gradient = ctx.createRadialGradient(x, y, 0, x, y, glowRadius)
    if (isSelectedStar || isInSelectedConst) {
      gradient.addColorStop(0, glowColor + (glowAlpha * 0.9) + ')')
      gradient.addColorStop(0.5, glowColor + (glowAlpha * 0.35) + ')')
      gradient.addColorStop(1, glowColor + '0)')
    } else {
      gradient.addColorStop(0, color)
      gradient.addColorStop(1, 'transparent')
    }
    ctx.fillStyle = gradient
    ctx.beginPath()
    ctx.arc(x, y, glowRadius, 0, Math.PI * 2)
    ctx.fill()

    // core
    if (isSelectedStar) {
      // selected single star: golden halo ring
      ctx.strokeStyle = 'rgba(255, 200, 80, 0.95)'
      ctx.lineWidth = 3
      ctx.shadowColor = 'rgba(255, 180, 50, 0.9)'
      ctx.shadowBlur = 15
      ctx.beginPath()
      ctx.arc(x, y, radius * 2.2, 0, Math.PI * 2)
      ctx.stroke()
      ctx.shadowBlur = 0
      ctx.fillStyle = '#fff4c2'
    } else if (isInSelectedConst) {
      // star inside selected constellation: cyan tinted core
      ctx.fillStyle = '#cffbff'
    } else {
      ctx.fillStyle = color
    }
    ctx.beginPath()
    ctx.arc(x, y, isSelectedStar ? radius * 1.2 : radius, 0, Math.PI * 2)
    ctx.fill()

    // label
    if (store.showLabels && (star.mag < 2.5 || isSelectedStar || isInSelectedConst)) {
      if (isSelectedStar) {
        ctx.fillStyle = 'rgba(255, 200, 80, 1)'
        ctx.font = `bold ${12 * store.zoom}px system-ui`
      } else if (isInSelectedConst) {
        ctx.fillStyle = 'rgba(120, 230, 255, 1)'
        ctx.font = `bold ${11 * store.zoom}px system-ui`
      } else {
        ctx.fillStyle = 'rgba(200,200,255,0.7)'
        ctx.font = `${10 * store.zoom}px system-ui`
      }
      ctx.fillText(star.name, x + radius + 4, y + 4)
    }
  }

  // horizon
  ctx.strokeStyle = 'rgba(0,200,100,0.3)'
  ctx.lineWidth = 2
  ctx.beginPath()
  for (let az = 0; az <= 360; az += 5) {
    const azRad = az * Math.PI / 180
    const r = (Math.PI / 2) * scale * 0.45
    const x = cx + store.panX + r * Math.sin(azRad)
    const y = cy + store.panY - r * Math.cos(azRad)
    az === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y)
  }
  ctx.closePath()
  ctx.stroke()

  // constellation labels
  if (store.showLabels) {
    for (const c of store.CONSTELLATIONS) {
      const isSelected = store.selectedConstellation?.name === c.name
      if (isSelected) {
        ctx.fillStyle = 'rgba(0, 240, 255, 1)'
        ctx.font = `bold ${15 * store.zoom}px system-ui`
        ctx.shadowColor = 'rgba(0, 220, 255, 0.9)'
        ctx.shadowBlur = 8
      } else {
        ctx.fillStyle = 'rgba(100,180,255,0.8)'
        ctx.font = `bold ${12 * store.zoom}px system-ui`
        ctx.shadowBlur = 0
      }
      const midStar = store.STARS[c.stars[0]]
      const [x, y] = store.projectStar(midStar.ra, midStar.dec, cx, cy, scale)
      if (x < -500) continue
      ctx.fillText(c.nameCn, x - 20, y - 15 * store.zoom)
      ctx.shadowBlur = 0
    }
  }

  animId = requestAnimationFrame(draw)
}

function onClick(e: MouseEvent) {
  const canvas = canvasRef.value!
  const rect = canvas.getBoundingClientRect()
  const x = (e.clientX - rect.left) * 2
  const y = (e.clientY - rect.top) * 2
  const cx = canvas.width / 2, cy = canvas.height / 2
  const scale = Math.min(canvas.width, canvas.height) * store.zoom
  store.selectStar(x, y, cx, cy, scale)
  if (store.selectedStar) {
    const c = store.findConstellationByStar(store.selectedStar)
    if (c) store.selectConstellation(c)
  } else {
    let closestLineDist = 14
    let hitConst = null
    for (const c of store.CONSTELLATIONS) {
      for (const [i, j] of c.lines) {
        const s1 = store.STARS[i], s2 = store.STARS[j]
        const [x1, y1] = store.projectStar(s1.ra, s1.dec, cx, cy, scale)
        const [x2, y2] = store.projectStar(s2.ra, s2.dec, cx, cy, scale)
        if (x1 < -500 || x2 < -500) continue
        const A = x - x1, B = y - y1, C = x2 - x1, D = y2 - y1
        const dot = A * C + B * D
        const len2 = C * C + D * D
        const t = Math.max(0, Math.min(1, len2 ? dot / len2 : 0))
        const px = x1 + t * C, py = y1 + t * D
        const d = Math.hypot(x - px, y - py)
        if (d < closestLineDist) { closestLineDist = d; hitConst = c }
      }
    }
    store.selectConstellation(hitConst)
  }
}

function onWheel(e: WheelEvent) {
  store.zoom = Math.max(0.3, Math.min(3, store.zoom + (e.deltaY > 0 ? -0.1 : 0.1)))
}

onMounted(() => draw())
onUnmounted(() => cancelAnimationFrame(animId))
</script>
