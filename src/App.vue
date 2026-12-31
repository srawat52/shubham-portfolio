<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import CommandPalette from './components/CommandPalette.vue'
import EngineeringLab from './components/EngineeringLab.vue'
import {
  careerTimeline,
  heroConsoleModes,
  heroStats,
  impactCards,
  profile,
  skillCategories,
} from './data/portfolioData'

const activeConsoleId = ref('ai')
const activeCareerId = ref(careerTimeline[0].id)
const activeSkillFilter = ref('all')
const cmdOpen = ref(false)
const scrollProgress = ref(0)
const toastMessage = ref('')
let toastTimer = null

const activeConsole = computed(
  () => heroConsoleModes.find((m) => m.id === activeConsoleId.value) || heroConsoleModes[0]
)

const activeRole = computed(
  () => careerTimeline.find((r) => r.id === activeCareerId.value) || careerTimeline[0]
)

const visibleSkillCategories = computed(() => {
  if (activeSkillFilter.value === 'all') return skillCategories
  return skillCategories.filter((c) => c.id === activeSkillFilter.value)
})

const paletteCommands = [
  { id: 'nav-impact', label: 'Jump to Signature Impact', group: 'Navigate', hint: '01', action: () => scrollTo('#impact') },
  { id: 'nav-lab', label: 'Open Interactive Engineering Lab', group: 'Navigate', hint: '02', action: () => scrollTo('#lab') },
  { id: 'nav-career', label: 'Inspect 9+ Year Career Trajectory', group: 'Navigate', hint: '03', action: () => scrollTo('#career') },
  { id: 'nav-stack', label: 'Explore Technical Capability Matrix', group: 'Navigate', hint: '04', action: () => scrollTo('#stack') },
  { id: 'nav-contact', label: 'Go to Executive Contact Desk', group: 'Navigate', hint: '05', action: () => scrollTo('#contact') },
  { id: 'act-resume', label: 'Download 1-Page PDF Resume', group: 'Action', hint: 'PDF', keywords: 'cv download', action: () => window.open(profile.resumeUrl, '_blank', 'noopener') },
  { id: 'act-email', label: `Copy Email (${profile.email})`, group: 'Contact', hint: 'COPY', keywords: 'mail', action: () => copyText(profile.email, 'Email copied to clipboard') },
  { id: 'act-phone', label: `Copy Phone (${profile.phoneDisplay})`, group: 'Contact', hint: 'COPY', keywords: 'call', action: () => copyText(profile.phone, 'Phone number copied') },
  { id: 'act-linkedin', label: 'Open LinkedIn Profile', group: 'Social', hint: 'LINK', action: () => window.open(profile.linkedin, '_blank', 'noopener') },
]

function showToast(msg) {
  toastMessage.value = msg
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toastMessage.value = ''
  }, 2600)
}

async function copyText(text, message) {
  try {
    await navigator.clipboard.writeText(text)
    showToast(message)
  } catch {
    showToast(text)
  }
}

function scrollTo(selector) {
  const el = document.querySelector(selector)
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

function handleCommand(cmd) {
  cmdOpen.value = false
  cmd.action()
}

function onGlobalKeydown(e) {
  if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'k') {
    e.preventDefault()
    cmdOpen.value = !cmdOpen.value
  }
}

function onScroll() {
  const doc = document.documentElement
  const total = doc.scrollHeight - doc.clientHeight
  scrollProgress.value = total > 0 ? Math.min(100, Math.round((window.scrollY / total) * 100)) : 0
}

onMounted(() => {
  window.addEventListener('keydown', onGlobalKeydown)
  window.addEventListener('scroll', onScroll, { passive: true })
  onScroll()
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onGlobalKeydown)
  window.removeEventListener('scroll', onScroll)
  if (toastTimer) clearTimeout(toastTimer)
})
</script>

<template>
  <div id="top" class="page">
    <div class="ambient-grid" aria-hidden="true"></div>
    <div class="ambient-orb orb-1" aria-hidden="true"></div>
    <div class="ambient-orb orb-2" aria-hidden="true"></div>

    <!-- Floating Navigation -->
    <header class="topbar">
      <div class="scroll-line" :style="{ width: scrollProgress + '%' }" aria-hidden="true"></div>
      <div class="shell topbar-inner">
        <a href="#top" class="brand">
          <span class="brand-mark">SR</span>
          <span class="brand-copy">
            <strong>Shubham Rawat</strong>
            <span>Senior Full-Stack · Fintech &amp; AI</span>
          </span>
        </a>

        <nav class="nav-links" aria-label="Primary navigation">
          <a href="#impact">Impact</a>
          <a href="#lab">Systems Lab</a>
          <a href="#career">Experience</a>
          <a href="#stack">Capabilities</a>
          <a href="#contact">Contact</a>
        </nav>

        <div class="topbar-actions">
          <button
            type="button"
            class="cmd-trigger"
            aria-label="Open quick command palette"
            @click="cmdOpen = true"
          >
            <span>Quick Jump</span>
            <kbd>Ctrl K</kbd>
          </button>
          <a :href="profile.resumeUrl" target="_blank" rel="noreferrer" class="btn btn-primary btn-sm">
            Resume PDF ↗
          </a>
        </div>
      </div>
    </header>

    <main>
      <!-- HERO SECTION -->
      <section class="hero shell" aria-label="Introduction">
        <div class="hero-grid">
          <div class="hero-copy">
            <div class="status-pill">
              <span class="live-dot" aria-hidden="true"></span>
              <span>9+ YEARS IN FINTECH · GURUGRAM, INDIA · OPEN TO HIGH-IMPACT ROLES</span>
            </div>

            <h1>
              Architecting resilient<br />
              <em>full-stack platforms</em> &amp;<br />
              grounded AI systems.
            </h1>

            <p class="hero-lead">
              Senior Software Engineer at <strong>Morningstar</strong> with nearly a decade of experience unifying
              multi-product <strong>Vue 3 &amp; TypeScript</strong> component ecosystems, scaling low-latency
              <strong>C# / .NET &amp; Node.js APIs</strong>, and prototyping grounded
              <strong>Amazon Bedrock + MCP</strong> AI architectures.
            </p>

            <div class="hero-cta">
              <a href="#lab" class="btn btn-primary">Explore Interactive Systems Lab ↓</a>
              <a :href="profile.resumeUrl" target="_blank" rel="noreferrer" class="btn btn-ghost">
                Download 1-Page Resume
              </a>
              <a :href="profile.linkedin" target="_blank" rel="noreferrer" class="btn btn-ghost">
                LinkedIn ↗
              </a>
            </div>
          </div>

          <!-- Interactive Live Architecture Console -->
          <div class="console-card" aria-label="Interactive engineering architecture preview">
            <div class="console-header">
              <div class="console-dots" aria-hidden="true">
                <span></span><span></span><span></span>
              </div>
              <span class="console-title">shubham.architecture // {{ activeConsole.status }}</span>
              <span class="console-badge">{{ activeConsole.badge }}</span>
            </div>

            <div class="console-tabs" role="tablist" aria-label="Architecture pillars">
              <button
                v-for="mode in heroConsoleModes"
                :key="mode.id"
                type="button"
                role="tab"
                :aria-selected="activeConsoleId === mode.id"
                :class="['console-tab', { active: activeConsoleId === mode.id }]"
                @click="activeConsoleId = mode.id"
              >
                {{ mode.label }}
              </button>
            </div>

            <p class="console-summary">{{ activeConsole.summary }}</p>

            <div class="console-steps">
              <div v-for="(step, idx) in activeConsole.steps" :key="step.name" class="console-step">
                <div class="step-index">0{{ idx + 1 }}</div>
                <div class="step-body">
                  <strong>{{ step.name }}</strong>
                  <span>{{ step.detail }}</span>
                </div>
                <span class="step-metric">{{ step.metric }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Verified KPI Telemetry Strip -->
        <div class="kpi-strip" aria-label="Verified career metrics">
          <div v-for="stat in heroStats" :key="stat.label" class="kpi-cell">
            <strong class="tabular">{{ stat.value }}</strong>
            <span class="kpi-label">{{ stat.label }}</span>
            <span class="kpi-sub">{{ stat.sub }}</span>
          </div>
        </div>
      </section>

      <!-- SIGNATURE IMPACT BENTO GRID -->
      <section id="impact" class="section shell" aria-labelledby="impact-heading">
        <div class="section-header">
          <div>
            <p class="section-kicker">01 / SIGNATURE ENGINEERING IMPACT</p>
            <h2 id="impact-heading">Built for scale, <em>engineered for clarity.</em></h2>
          </div>
          <p class="section-sub">
            From unifying multi-product UI libraries to designing cost-aware GenAI blueprints and hardening production APIs.
          </p>
        </div>

        <div class="bento-grid">
          <article
            v-for="card in impactCards"
            :key="card.id"
            :class="['bento-card', card.span, `accent-${card.accent}`]"
          >
            <p class="card-kicker">{{ card.kicker }}</p>
            <h3>{{ card.title }}</h3>
            <p class="card-desc">{{ card.description }}</p>

            <ul class="card-list">
              <li v-for="item in card.highlights" :key="item">{{ item }}</li>
            </ul>

            <div class="tag-row">
              <span v-for="tag in card.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
          </article>
        </div>
      </section>

      <!-- INTERACTIVE ENGINEERING LAB -->
      <EngineeringLab />

      <!-- CAREER TRAJECTORY -->
      <section id="career" class="section shell" aria-labelledby="career-heading">
        <div class="section-header">
          <div>
            <p class="section-kicker">03 / CAREER TRAJECTORY (2017 – PRESENT)</p>
            <h2 id="career-heading">Nearly a decade of <em>continuous ownership.</em></h2>
          </div>
          <p class="section-sub">
            Progressed from Intern to Senior Software Engineer across AdviserLogic and Morningstar, leading architecture, migrations, and AI R&amp;D.
          </p>
        </div>

        <div class="career-layout">
          <div class="career-rail" role="tablist" aria-label="Career roles">
            <button
              v-for="item in careerTimeline"
              :key="item.id"
              type="button"
              role="tab"
              :aria-selected="activeCareerId === item.id"
              :class="['career-tab', { active: activeCareerId === item.id }]"
              @click="activeCareerId = item.id"
            >
              <div class="career-tab-top">
                <span class="mono-label">{{ item.period }}</span>
                <span class="duration-chip">{{ item.duration }}</span>
              </div>
              <strong>{{ item.role }}</strong>
              <span class="career-company">{{ item.company }}</span>
            </button>

            <div class="edu-card">
              <span class="mono-label">EDUCATION // 2013 – 2017</span>
              <strong>Bachelor of Computer Science</strong>
              <span>Graphic Era Hill University, Dehradun</span>
            </div>
          </div>

          <article class="career-detail" role="tabpanel">
            <div class="career-detail-head">
              <div>
                <span class="pill pill-emerald">{{ activeRole.badge }}</span>
                <h3>{{ activeRole.role }}</h3>
                <p class="career-meta">
                  <strong>{{ activeRole.company }}</strong>
                  <span v-if="activeRole.subtitle"> · {{ activeRole.subtitle }}</span>
                  <span> · {{ activeRole.location }}</span>
                </p>
              </div>
              <span class="career-period-pill tabular">{{ activeRole.period }}</span>
            </div>

            <p class="career-summary">{{ activeRole.summary }}</p>

            <ul class="career-bullets">
              <li v-for="bullet in activeRole.bullets" :key="bullet">{{ bullet }}</li>
            </ul>

            <div class="tag-row">
              <span v-for="tech in activeRole.stack" :key="tech" class="tag">{{ tech }}</span>
            </div>
          </article>
        </div>
      </section>

      <!-- TECHNICAL CAPABILITY MATRIX -->
      <section id="stack" class="section shell" aria-labelledby="stack-heading">
        <div class="section-header">
          <div>
            <p class="section-kicker">04 / TECHNICAL CAPABILITY MATRIX</p>
            <h2 id="stack-heading">Depth across the stack, <em>rigor in execution.</em></h2>
          </div>

          <div class="filter-bar" role="group" aria-label="Filter technical skills">
            <button
              type="button"
              :class="['filter-pill', { active: activeSkillFilter === 'all' }]"
              @click="activeSkillFilter = 'all'"
            >
              All Domains
            </button>
            <button
              v-for="cat in skillCategories"
              :key="cat.id"
              type="button"
              :class="['filter-pill', { active: activeSkillFilter === cat.id }]"
              @click="activeSkillFilter = cat.id"
            >
              {{ cat.title.split(' ')[0] }}
            </button>
          </div>
        </div>

        <div class="matrix-grid">
          <article v-for="cat in visibleSkillCategories" :key="cat.id" class="matrix-card">
            <span class="mono-label">{{ cat.eyebrow }}</span>
            <h3>{{ cat.title }}</h3>
            <div class="skill-chips">
              <span v-for="skill in cat.items" :key="skill" class="skill-chip">{{ skill }}</span>
            </div>
          </article>
        </div>
      </section>

      <!-- EXECUTIVE CONTACT DESK -->
      <section id="contact" class="section shell contact-section" aria-labelledby="contact-heading">
        <div class="contact-card">
          <div class="contact-left">
            <p class="section-kicker">05 / LET’S BUILD SOMETHING REMARKABLE</p>
            <h2 id="contact-heading">
              Looking for a senior engineer who bridges <em>UI craft, backend scale &amp; applied AI?</em>
            </h2>
            <p class="contact-lead">
              Available for Staff / Senior Full-Stack Engineering, Frontend Architecture, and Applied AI platform roles
              across fintech and high-ambition product teams.
            </p>
            <div class="contact-actions">
              <a :href="`mailto:${profile.email}`" class="btn btn-primary">Send an Email ↗</a>
              <a :href="profile.resumeUrl" target="_blank" rel="noreferrer" class="btn btn-ghost">
                Download Resume PDF
              </a>
              <a :href="profile.linkedin" target="_blank" rel="noreferrer" class="btn btn-ghost">
                Connect on LinkedIn ↗
              </a>
            </div>
          </div>

          <div class="contact-right">
            <div class="contact-row">
              <div>
                <span class="mono-label">DIRECT EMAIL</span>
                <strong>{{ profile.email }}</strong>
              </div>
              <button
                type="button"
                class="copy-btn"
                @click="copyText(profile.email, 'Email copied to clipboard')"
              >
                Copy
              </button>
            </div>

            <div class="contact-row">
              <div>
                <span class="mono-label">PHONE</span>
                <strong class="tabular">{{ profile.phoneDisplay }}</strong>
              </div>
              <button
                type="button"
                class="copy-btn"
                @click="copyText(profile.phone, 'Phone number copied')"
              >
                Copy
              </button>
            </div>

            <div class="contact-row">
              <div>
                <span class="mono-label">LOCATION</span>
                <strong>{{ profile.location }}</strong>
              </div>
              <span class="pill pill-emerald">IST (UTC+5:30)</span>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer shell">
      <span>© {{ new Date().getFullYear() }} Shubham Rawat · Built with Vue 3 &amp; Vite</span>
      <div class="footer-links">
        <button type="button" class="link-btn" @click="cmdOpen = true">Press Ctrl+K</button>
        <a :href="profile.linkedin" target="_blank" rel="noreferrer">LinkedIn</a>
        <a :href="profile.resumeUrl" target="_blank" rel="noreferrer">Resume PDF</a>
      </div>
    </footer>

    <CommandPalette :open="cmdOpen" :commands="paletteCommands" @close="cmdOpen = false" @execute="handleCommand" />

    <div v-if="toastMessage" class="toast" role="status" aria-live="polite">
      <span class="live-dot" aria-hidden="true"></span>
      <span>{{ toastMessage }}</span>
    </div>
  </div>
</template>
