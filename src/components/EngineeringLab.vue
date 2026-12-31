<script setup>
import { computed, onBeforeUnmount, ref } from 'vue'
import { architectureNodes, llmModels } from '../data/portfolioData'

const activeTab = ref('architecture')

const selectedNodeId = ref('facts')
const traceMode = ref('cold')
const isTracing = ref(false)
let traceTimer = null

const selectedNode = computed(
  () => architectureNodes.find((n) => n.id === selectedNodeId.value) || architectureNodes[0]
)

const warmPathIds = new Set(['client', 'gateway', 'cache'])

function runTrace(mode) {
  if (traceTimer) clearInterval(traceTimer)
  traceMode.value = mode
  isTracing.value = true
  const path = mode === 'warm' ? ['client', 'gateway', 'cache'] : architectureNodes.map((n) => n.id)
  let idx = 0
  selectedNodeId.value = path[0]

  traceTimer = setInterval(() => {
    idx += 1
    if (idx >= path.length) {
      clearInterval(traceTimer)
      traceTimer = null
      isTracing.value = false
      return
    }
    selectedNodeId.value = path[idx]
  }, 620)
}

onBeforeUnmount(() => {
  if (traceTimer) clearInterval(traceTimer)
})

const requestVolumeK = ref(50)
const promptProfile = ref('standard')

const modelEstimates = computed(() => {
  const list = llmModels.map((m) => {
    const rate = promptProfile.value === 'standard' ? m.standardPer1k : m.largePer1k
    const total = rate * requestVolumeK.value
    const perReq = rate / 1000
    return { ...m, total, perReq }
  })
  const maxTotal = Math.max(...list.map((m) => m.total), 1)
  return list.map((m) => ({
    ...m,
    widthPct: Math.max(8, Math.round((m.total / maxTotal) * 100)),
  }))
})

const savingsRatio = computed(() => {
  const nova = modelEstimates.value[0]?.total || 1
  const frontier = modelEstimates.value[2]?.total || 1
  return Math.round((1 - nova / frontier) * 100)
})

const uiDensity = ref('comfortable')
const uiHost = ref('wealth')
const uiState = ref('ready')

const hostThemes = {
  wealth: { label: 'Wealthcraft Portal', accent: '#10b981', badge: 'ADVISOR WORKSPACE' },
  au: { label: 'Investor Web Platform', accent: '#38bdf8', badge: 'RETAIL ANALYTICS' },
  premium: { label: 'Premium Research Suite', accent: '#a78bfa', badge: 'INSTITUTIONAL' },
}

const currentHost = computed(() => hostThemes[uiHost.value])

const sampleConfigJson = computed(() =>
  JSON.stringify(
    {
      component: 'PortfolioAllocationCard',
      stateless: true,
      hostTheme: uiHost.value,
      density: uiDensity.value,
      viewState: uiState.value,
      dataSource: 'injected-props-only',
    },
    null,
    2
  )
)

const sampleRows = [
  { asset: 'Global Equities', weight: '54.2%', delta: '+2.4%', tone: 'up' },
  { asset: 'Fixed Income', weight: '28.6%', delta: '+0.6%', tone: 'up' },
  { asset: 'Alternatives & Cash', weight: '17.2%', delta: '-0.8%', tone: 'neutral' },
]

function formatCurrency(val) {
  return val >= 1000
    ? `$${val.toLocaleString('en-US', { maximumFractionDigits: 0 })}`
    : `$${val.toFixed(2)}`
}
</script>

<template>
  <section id="lab" class="section lab-section shell" aria-labelledby="lab-heading">
    <div class="section-header">
      <div>
        <p class="section-kicker">02 / INTERACTIVE ENGINEERING LAB</p>
        <h2 id="lab-heading">Don’t just read the resume. <em>Inspect the systems.</em></h2>
      </div>
      <p class="section-sub">
        Interactive sandboxes inspired by real architectural blueprints, cost benchmarks, and stateless UI patterns I’ve designed.
      </p>
    </div>

    <div class="lab-shell">
      <div class="lab-tabs" role="tablist" aria-label="Engineering lab demos">
        <button
          type="button"
          role="tab"
          :aria-selected="activeTab === 'architecture'"
          :class="['lab-tab', { active: activeTab === 'architecture' }]"
          @click="activeTab = 'architecture'"
        >
          <span class="tab-index">01</span>
          <span>AI &amp; MCP Architecture Blueprint</span>
        </button>
        <button
          type="button"
          role="tab"
          :aria-selected="activeTab === 'cost'"
          :class="['lab-tab', { active: activeTab === 'cost' }]"
          @click="activeTab = 'cost'"
        >
          <span class="tab-index">02</span>
          <span>LLM Unit Economics Modeler</span>
        </button>
        <button
          type="button"
          role="tab"
          :aria-selected="activeTab === 'ui'"
          :class="['lab-tab', { active: activeTab === 'ui' }]"
          @click="activeTab = 'ui'"
        >
          <span class="tab-index">03</span>
          <span>Stateless UI Configurator</span>
        </button>
      </div>

      <div v-if="activeTab === 'architecture'" class="lab-panel" role="tabpanel">
        <div class="lab-toolbar">
          <div class="lab-toolbar-copy">
            <span class="pill pill-indigo">PROPOSED ARCHITECTURE &amp; POC</span>
            <span class="toolbar-note">Click any stage or simulate a cold/cached request trace.</span>
          </div>
          <div class="lab-toolbar-actions">
            <button type="button" class="mini-btn mini-btn-accent" :disabled="isTracing" @click="runTrace('cold')">
              ▶ Trace Cold AI Path
            </button>
            <button type="button" class="mini-btn" :disabled="isTracing" @click="runTrace('warm')">
              ⚡ Trace HybridCache Hit
            </button>
          </div>
        </div>

        <div class="arch-layout">
          <div class="arch-nodes" aria-label="Pipeline stages">
            <button
              v-for="node in architectureNodes"
              :key="node.id"
              type="button"
              :class="[
                'arch-node',
                {
                  active: selectedNodeId === node.id,
                  dimmed: traceMode === 'warm' && isTracing && !warmPathIds.has(node.id),
                },
              ]"
              @click="selectedNodeId = node.id"
            >
              <div class="arch-node-top">
                <span class="mono-step">{{ node.step }}</span>
                <span class="node-layer">{{ node.layer }}</span>
              </div>
              <strong>{{ node.name }}</strong>
              <span class="node-tech">{{ node.tech }}</span>
            </button>
          </div>

          <aside class="arch-inspector" aria-live="polite">
            <div class="inspector-head">
              <span class="mono-label">NODE INSPECTOR // STAGE {{ selectedNode.step }}</span>
              <span class="pill pill-emerald">{{ selectedNode.layer }}</span>
            </div>
            <h3>{{ selectedNode.name }}</h3>
            <p class="inspector-tech">{{ selectedNode.tech }}</p>
            <p class="inspector-summary">{{ selectedNode.summary }}</p>

            <div class="inspector-block">
              <span class="block-label">ARCHITECTURAL RATIONALE</span>
              <p>{{ selectedNode.decision }}</p>
            </div>
            <div class="inspector-block">
              <span class="block-label">RESILIENCE &amp; FALLBACK</span>
              <p>{{ selectedNode.fallback }}</p>
            </div>
          </aside>
        </div>
      </div>

      <div v-else-if="activeTab === 'cost'" class="lab-panel" role="tabpanel">
        <div class="lab-toolbar">
          <div class="lab-toolbar-copy">
            <span class="pill pill-amber">ILLUSTRATIVE BENCHMARK MODEL</span>
            <span class="toolbar-note">Based on per-request token cost evaluations conducted during AI architecture design.</span>
          </div>
          <div class="segmented" role="group" aria-label="Prompt context size">
            <button
              type="button"
              :class="{ active: promptProfile === 'standard' }"
              @click="promptProfile = 'standard'"
            >
              Standard Prompt (~2.7K tok)
            </button>
            <button
              type="button"
              :class="{ active: promptProfile === 'large' }"
              @click="promptProfile = 'large'"
            >
              Large Context (~20K tok)
            </button>
          </div>
        </div>

        <div class="cost-controls">
          <div class="slider-header">
            <label for="volume-slider">Monthly Request Volume</label>
            <strong class="tabular">{{ requestVolumeK }},000 requests</strong>
          </div>
          <input
            id="volume-slider"
            v-model.number="requestVolumeK"
            type="range"
            min="1"
            max="100"
            step="1"
            class="range-input"
          />
          <div class="slider-ticks mono-label">
            <span>1K</span>
            <span>25K</span>
            <span>50K</span>
            <span>75K</span>
            <span>100K</span>
          </div>
        </div>

        <div class="cost-bars">
          <div v-for="model in modelEstimates" :key="model.id" class="cost-row">
            <div class="cost-row-top">
              <div>
                <strong>{{ model.name }}</strong>
                <span class="cost-tier">{{ model.tier }}</span>
              </div>
              <div class="cost-figures tabular">
                <span class="cost-total">{{ formatCurrency(model.total) }}</span>
                <span class="cost-per-req">${{ model.perReq.toFixed(5) }} / req</span>
              </div>
            </div>
            <div class="bar-track" aria-hidden="true">
              <div class="bar-fill" :style="{ width: model.widthPct + '%', background: model.color }"></div>
            </div>
            <p class="cost-note">{{ model.note }}</p>
          </div>
        </div>

        <div class="cost-takeaway">
          <span class="takeaway-badge">UNIT ECONOMICS INSIGHT</span>
          <p>
            Pairing <strong>deterministic salience ranking</strong> + <strong>HybridCache</strong> with a right-sized model
            like Amazon Nova Lite reduces estimated spend by up to <strong class="tabular">~{{ savingsRatio }}%</strong>
            versus routing every request to frontier models.
          </p>
        </div>
      </div>

      <div v-else class="lab-panel" role="tabpanel">
        <div class="lab-toolbar">
          <div class="lab-toolbar-copy">
            <span class="pill pill-emerald">BUILD ONCE, REUSE EVERYWHERE</span>
            <span class="toolbar-note">Live demonstration of how one stateless Vue 3 component adapts across host platforms.</span>
          </div>
        </div>

        <div class="ui-lab-grid">
          <div class="ui-controls">
            <div class="control-group">
              <span class="block-label">HOST PLATFORM THEME</span>
              <div class="control-pills">
                <button
                  v-for="(meta, key) in hostThemes"
                  :key="key"
                  type="button"
                  :class="['ctrl-pill', { active: uiHost === key }]"
                  @click="uiHost = key"
                >
                  {{ meta.label }}
                </button>
              </div>
            </div>

            <div class="control-group">
              <span class="block-label">LAYOUT DENSITY</span>
              <div class="control-pills">
                <button
                  v-for="d in ['compact', 'comfortable', 'executive']"
                  :key="d"
                  type="button"
                  :class="['ctrl-pill', { active: uiDensity === d }]"
                  @click="uiDensity = d"
                >
                  {{ d }}
                </button>
              </div>
            </div>

            <div class="control-group">
              <span class="block-label">COMPONENT STATE</span>
              <div class="control-pills">
                <button
                  v-for="s in ['ready', 'loading', 'empty']"
                  :key="s"
                  type="button"
                  :class="['ctrl-pill', { active: uiState === s }]"
                  @click="uiState = s"
                >
                  {{ s }}
                </button>
              </div>
            </div>

            <div class="config-preview">
              <span class="block-label">INJECTED CONFIG CONTRACT (JSON)</span>
              <pre><code>{{ sampleConfigJson }}</code></pre>
            </div>
          </div>

          <div class="ui-stage">
            <div class="mock-card" :class="[`density-${uiDensity}`]" :style="{ '--host-accent': currentHost.accent }">
              <div class="mock-card-head">
                <div>
                  <span class="mock-badge">{{ currentHost.badge }}</span>
                  <h4>Asset Allocation Snapshot</h4>
                </div>
                <span class="mock-tag">STATELESS VUE 3</span>
              </div>

              <div v-if="uiState === 'loading'" class="mock-skeleton">
                <div class="skel-bar w-80"></div>
                <div class="skel-bar w-60"></div>
                <div class="skel-bar w-90"></div>
              </div>

              <div v-else-if="uiState === 'empty'" class="mock-empty">
                <strong>No holdings injected</strong>
                <p>Stateless empty-state slot rendered automatically via host config.</p>
              </div>

              <div v-else class="mock-rows">
                <div v-for="row in sampleRows" :key="row.asset" class="mock-row">
                  <span>{{ row.asset }}</span>
                  <div class="mock-metrics tabular">
                    <strong>{{ row.weight }}</strong>
                    <span :class="['mock-delta', row.tone]">{{ row.delta }}</span>
                  </div>
                </div>
              </div>

              <div class="mock-card-foot">
                <span>Props-driven · Zero internal API coupling</span>
                <span class="mock-host-label">{{ currentHost.label }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
