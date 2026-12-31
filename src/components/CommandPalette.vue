<script setup>
import { computed, nextTick, ref, watch } from 'vue'

const props = defineProps({
  open: { type: Boolean, default: false },
  commands: { type: Array, required: true },
})

const emit = defineEmits(['close', 'execute'])

const query = ref('')
const inputRef = ref(null)
const activeIdx = ref(0)

const filtered = computed(() => {
  const q = query.value.trim().toLowerCase()
  if (!q) return props.commands
  return props.commands.filter(
    (c) =>
      c.label.toLowerCase().includes(q) ||
      c.group.toLowerCase().includes(q) ||
      (c.keywords && c.keywords.toLowerCase().includes(q))
  )
})

watch(
  () => props.open,
  async (val) => {
    if (val) {
      query.value = ''
      activeIdx.value = 0
      await nextTick()
      inputRef.value?.focus()
    }
  }
)

watch(query, () => {
  activeIdx.value = 0
})

function onKeydown(e) {
  if (!props.open) return
  if (e.key === 'Escape') {
    emit('close')
  } else if (e.key === 'ArrowDown') {
    e.preventDefault()
    activeIdx.value = (activeIdx.value + 1) % Math.max(filtered.value.length, 1)
  } else if (e.key === 'ArrowUp') {
    e.preventDefault()
    activeIdx.value =
      (activeIdx.value - 1 + Math.max(filtered.value.length, 1)) % Math.max(filtered.value.length, 1)
  } else if (e.key === 'Enter' && filtered.value[activeIdx.value]) {
    e.preventDefault()
    emit('execute', filtered.value[activeIdx.value])
  }
}
</script>

<template>
  <Teleport to="body">
    <div
      v-if="open"
      class="cmd-backdrop"
      role="dialog"
      aria-modal="true"
      aria-label="Quick command palette"
      @click.self="emit('close')"
      @keydown="onKeydown"
    >
      <div class="cmd-modal">
        <div class="cmd-input-row">
          <span class="cmd-icon" aria-hidden="true">⌘</span>
          <input
            ref="inputRef"
            v-model="query"
            type="text"
            placeholder="Jump to section, copy contact, or download resume..."
            aria-label="Search commands"
          />
          <button type="button" class="cmd-esc" @click="emit('close')">ESC</button>
        </div>

        <div class="cmd-list" role="listbox">
          <button
            v-for="(cmd, idx) in filtered"
            :key="cmd.id"
            type="button"
            role="option"
            :aria-selected="idx === activeIdx"
            :class="['cmd-item', { active: idx === activeIdx }]"
            @mouseenter="activeIdx = idx"
            @click="emit('execute', cmd)"
          >
            <div>
              <span class="cmd-item-label">{{ cmd.label }}</span>
              <span class="cmd-item-group">{{ cmd.group }}</span>
            </div>
            <span class="cmd-shortcut">{{ cmd.hint }}</span>
          </button>

          <p v-if="!filtered.length" class="cmd-empty">No matching actions found.</p>
        </div>
      </div>
    </div>
  </Teleport>
</template>
