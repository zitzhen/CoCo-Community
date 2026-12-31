<template>
  <section class="ny-section" aria-label="2027 跨年倒计时">
    <!-- 收起态：顶部轻量胶囊 -->
    <div v-if="collapsed" class="ny-capsule">
      <div class="ny-capsule-left">
        <span class="ny-capsule-tag">{{ targetYear }} {{ isMidnight ? '万象更新' : '新程再启' }}</span>
        <span class="ny-capsule-sep" aria-hidden="true">/</span>
        <span class="ny-capsule-label">
          {{ isMidnight ? `${targetYear} 新年快乐！` : `距离 ${targetYear} 年 1 月 1 日 00:00 还有` }}
        </span>
        <span class="ny-capsule-time">
          {{ isMidnight ? '00:00:00' : `${dd}天 ${hh}时 ${mm}分 ${ss}秒` }}
        </span>
      </div>
      <button type="button" class="ny-toggle-btn" @click="setCollapsed(false)">
        展开
      </button>
    </div>

    <!-- 展开态：瑞士编辑秩序 · 暖纸朱印跨年模块 -->
    <div
      v-else
      ref="stageRef"
      class="ny-stage"
      :class="{ 'is-sprint': isSprint, 'is-midnight': isMidnight }"
    >
      <canvas ref="canvasRef" class="ny-canvas" aria-hidden="true"></canvas>

      <button
        type="button"
        class="ny-collapse-btn"
        title="收起跨年倒计时"
        @click="setCollapsed(true)"
      >
        收起
      </button>

      <!-- 上半部：纪年与新春祝词 -->
      <div class="ny-banner">
        <div class="ny-banner-copy">
          <div class="ny-kicker">
            <span class="ny-kicker-dot" aria-hidden="true"></span>
            <span>ZIT-COCO-COMMUNITY · NEW YEAR {{ targetYear }}</span>
          </div>
          <h2 class="ny-headline">
            <span class="ny-year">{{ targetYear }}</span>
            <span class="ny-title-cn">{{ headlineCn }}</span>
          </h2>
          <p class="ny-blessing">{{ blessingText }}</p>
        </div>

        <div class="ny-seal" aria-label="新春快乐">
          <span>新</span><span>春</span>
          <span>快</span><span>乐</span>
        </div>
      </div>

      <!-- 下半部：倒计时矩阵 / 零点庆祝 -->
      <div class="ny-dock">
        <div class="ny-dock-info">
          <div class="ny-dock-title-row">
            <h3 class="ny-dock-title">{{ dockTitle }}</h3>
            <span class="ny-dock-sub">{{ dockSub }}</span>
          </div>
          <div class="ny-progress-wrap">
            <div class="ny-progress-track">
              <div class="ny-progress-fill" :style="{ width: `${yearProgress}%` }"></div>
            </div>
            <span class="ny-progress-label">
              {{ isMidnight ? `${targetYear} · 00:00:00` : `${targetYear - 1} 已走过 ${yearProgress.toFixed(2)}%` }}
            </span>
          </div>
        </div>

        <div v-if="!isMidnight" class="ny-clock" role="timer" aria-live="polite">
          <div class="ny-unit">
            <span class="ny-digits">{{ dd }}</span>
            <span class="ny-unit-label">天</span>
          </div>
          <span class="ny-colon" aria-hidden="true">:</span>
          <div class="ny-unit">
            <span class="ny-digits">{{ hh }}</span>
            <span class="ny-unit-label">时</span>
          </div>
          <span class="ny-colon" aria-hidden="true">:</span>
          <div class="ny-unit">
            <span class="ny-digits">{{ mm }}</span>
            <span class="ny-unit-label">分</span>
          </div>
          <span class="ny-colon" aria-hidden="true">:</span>
          <div class="ny-unit is-seconds">
            <span class="ny-digits">{{ ss }}</span>
            <span class="ny-unit-label">秒</span>
          </div>
        </div>

        <div v-else class="ny-celebrate">
          <span class="ny-celebrate-badge">{{ targetYear }} · 新年快乐，万象更新</span>
          <button type="button" class="btn btn-outline ny-replay-btn" @click="launchFireworks(5)">
            重播烟花
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const COLLAPSE_KEY = 'zit-ny2027-collapsed'
const TARGET_YEAR = 2027
const TARGET_TS = new Date('2027-01-01T00:00:00+08:00').getTime()
const YEAR_START_TS = new Date('2026-01-01T00:00:00+08:00').getTime()

const targetYear = TARGET_YEAR
const collapsed = ref(false)
const remainingSec = ref(null)
const hasCelebrated = ref(false)

const stageRef = ref(null)
const canvasRef = ref(null)

let timerId = null
let animId = null
let particles = []

const isMidnight = computed(() => remainingSec.value !== null && remainingSec.value <= 0)
const isSprint = computed(
  () => remainingSec.value !== null && remainingSec.value > 0 && remainingSec.value <= 10
)

const dd = computed(() =>
  remainingSec.value === null ? '--' : String(Math.floor(remainingSec.value / 86400)).padStart(2, '0')
)
const hh = computed(() =>
  remainingSec.value === null
    ? '--'
    : String(Math.floor((remainingSec.value % 86400) / 3600)).padStart(2, '0')
)
const mm = computed(() =>
  remainingSec.value === null
    ? '--'
    : String(Math.floor((remainingSec.value % 3600) / 60)).padStart(2, '0')
)
const ss = computed(() =>
  remainingSec.value === null ? '--' : String(remainingSec.value % 60).padStart(2, '0')
)

const headlineCn = computed(() => {
  if (isMidnight.value) return '万象更新'
  if (isSprint.value) return '跨年冲刺'
  return '新程再启'
})

const blessingText = computed(() =>
  isMidnight.value
    ? `${TARGET_YEAR} 已至！愿每一位 CoCo 创作者在新的一年灵感涌动，热爱不息，创作不止。`
    : '岁序更替，华章日新。愿新的一年，热爱不息，创作不止。'
)

const dockTitle = computed(() => {
  if (isMidnight.value) return `${TARGET_YEAR} 新年快乐`
  if (isSprint.value) return '最后十秒倒计时'
  return '迎新春跨年倒计时'
})

const dockSub = computed(() =>
  isMidnight.value
    ? `已正式迈入 ${TARGET_YEAR} 年 · 感谢一路同行`
    : `距离 ${TARGET_YEAR} 年 1 月 1 日 00:00 还有`
)

const yearProgress = computed(() => {
  if (isMidnight.value) return 100
  if (remainingSec.value === null) return 99.9
  const totalSec = (TARGET_TS - YEAR_START_TS) / 1000
  const elapsed = totalSec - remainingSec.value
  return Math.min(99.99, Math.max(0, (elapsed / totalSec) * 100))
})

function setCollapsed(val) {
  collapsed.value = val
  try {
    localStorage.setItem(COLLAPSE_KEY, val ? '1' : '0')
  } catch {}
}

function updateClock() {
  const diff = Math.max(0, Math.floor((TARGET_TS - Date.now()) / 1000))
  remainingSec.value = diff
  if (diff === 0 && !hasCelebrated.value) {
    hasCelebrated.value = true
    nextTick(() => launchFireworks(5))
  }
}

function resizeCanvas() {
  const canvas = canvasRef.value
  const stage = stageRef.value
  if (!canvas || !stage) return
  const rect = stage.getBoundingClientRect()
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  canvas.width = rect.width * dpr
  canvas.height = rect.height * dpr
  const ctx = canvas.getContext('2d')
  ctx?.setTransform(dpr, 0, 0, dpr, 0, 0)
}

function spawnBurst(x, y) {
  const colors = ['#c8281e', '#e5483f', '#d4a14c', '#141413', '#ece8df']
  const count = 30
  for (let i = 0; i < count; i++) {
    const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.2
    const speed = 1.5 + Math.random() * 3.2
    particles.push({
      x,
      y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed - 0.5,
      life: 1,
      decay: 0.015 + Math.random() * 0.012,
      size: 1.8 + Math.random() * 2,
      color: colors[i % colors.length],
    })
  }
}

function tickCanvas() {
  const canvas = canvasRef.value
  const stage = stageRef.value
  if (!canvas || !stage) {
    animId = null
    return
  }
  const ctx = canvas.getContext('2d')
  const rect = stage.getBoundingClientRect()
  ctx.clearRect(0, 0, rect.width, rect.height)
  particles = particles.filter((p) => p.life > 0)

  for (const p of particles) {
    p.x += p.vx
    p.y += p.vy
    p.vy += 0.055
    p.vx *= 0.985
    p.life -= p.decay
    ctx.globalAlpha = Math.max(0, p.life)
    ctx.fillStyle = p.color
    ctx.beginPath()
    ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2)
    ctx.fill()
  }
  ctx.globalAlpha = 1

  if (particles.length > 0) {
    animId = requestAnimationFrame(tickCanvas)
  } else {
    animId = null
  }
}

function launchFireworks(rounds = 4) {
  if (typeof window === 'undefined') return
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  if (collapsed.value || !stageRef.value) return
  resizeCanvas()
  const rect = stageRef.value.getBoundingClientRect()
  for (let r = 0; r < rounds; r++) {
    setTimeout(() => {
      if (!stageRef.value) return
      spawnBurst(
        rect.width * (0.18 + Math.random() * 0.64),
        rect.height * (0.2 + Math.random() * 0.4)
      )
      if (!animId) tickCanvas()
    }, r * 260)
  }
}

onMounted(() => {
  try {
    collapsed.value = localStorage.getItem(COLLAPSE_KEY) === '1'
  } catch {}
  updateClock()
  timerId = setInterval(updateClock, 1000)
  window.addEventListener('resize', resizeCanvas)
})

onBeforeUnmount(() => {
  if (timerId) clearInterval(timerId)
  if (animId) cancelAnimationFrame(animId)
  window.removeEventListener('resize', resizeCanvas)
})
</script>

<style>
@import '@/assets/css/new-year-countdown.css';
</style>
