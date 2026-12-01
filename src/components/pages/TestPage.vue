<script setup lang="ts">
import { ref } from 'vue'
import Icon from '../ui/Icon.vue'

const inputCls =
  'w-full rounded-lg border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-700 placeholder-slate-400 outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100'

// --- interactive state to test ---
const clicks = ref(0)
const text = ref('')
const flavor = ref('Chocolate')
const size = ref('Medium')
const toppings = ref<string[]>(['Sprinkles'])
const toggle = ref(true)
const toast = ref(false)

const badges = [
  { label: 'Active', cls: 'bg-emerald-50 text-emerald-700' },
  { label: 'Pending', cls: 'bg-amber-50 text-amber-700' },
  { label: 'Error', cls: 'bg-rose-50 text-rose-700' },
  { label: 'Admin', cls: 'bg-purple-50 text-purple-700' },
  { label: 'Editor', cls: 'bg-sky-50 text-sky-700' },
  { label: 'Inactive', cls: 'bg-slate-100 text-slate-600' },
]

const alerts = [
  { title: 'Info', msg: 'Heads up! This is an info message.', cls: 'border-sky-200 bg-sky-50 text-sky-800' },
  { title: 'Success', msg: 'Everything worked as expected.', cls: 'border-emerald-200 bg-emerald-50 text-emerald-800' },
  { title: 'Warning', msg: 'Something might need your attention.', cls: 'border-amber-200 bg-amber-50 text-amber-800' },
  { title: 'Error', msg: 'Something went wrong. Please try again.', cls: 'border-rose-200 bg-rose-50 text-rose-800' },
]

const progress = [
  { label: 'CPU usage', value: 72, color: 'bg-indigo-500' },
  { label: 'Memory', value: 48, color: 'bg-emerald-500' },
  { label: 'Disk space', value: 86, color: 'bg-amber-500' },
]

function fireToast() {
  toast.value = true
  setTimeout(() => (toast.value = false), 2200)
}
</script>

<template>
  <div class="space-y-6">
    <!-- Buttons & badges -->
    <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm">
      <h2 class="text-base font-semibold text-slate-800">Buttons</h2>
      <p class="mt-1 text-sm text-slate-400">Different variants, sizes and states.</p>
      <div class="mt-4 flex flex-wrap items-center gap-3">
        <button class="rounded-lg bg-indigo-500 px-4 py-2.5 text-sm font-medium text-white transition-colors hover:bg-indigo-600">Primary</button>
        <button class="rounded-lg bg-slate-200 px-4 py-2.5 text-sm font-medium text-slate-700 transition-colors hover:bg-slate-300">Secondary</button>
        <button class="rounded-lg bg-emerald-500 px-4 py-2.5 text-sm font-medium text-white transition-colors hover:bg-emerald-600">Success</button>
        <button class="rounded-lg bg-rose-500 px-4 py-2.5 text-sm font-medium text-white transition-colors hover:bg-rose-600">Danger</button>
        <button class="rounded-lg border border-slate-200 px-4 py-2.5 text-sm font-medium text-slate-700 transition-colors hover:bg-slate-50">Outline</button>
        <button disabled class="cursor-not-allowed rounded-lg bg-indigo-500 px-4 py-2.5 text-sm font-medium text-white opacity-40">Disabled</button>
        <button class="inline-flex items-center gap-2 rounded-lg bg-indigo-500 px-4 py-2.5 text-sm font-medium text-white transition-colors hover:bg-indigo-600">
          <Icon name="plus" class="h-4 w-4" />
          With Icon
        </button>
        <button class="rounded-lg px-3 py-1.5 text-xs font-medium text-indigo-600 transition-colors hover:bg-indigo-50">Small</button>
      </div>

      <h2 class="mt-6 text-base font-semibold text-slate-800">Badges</h2>
      <div class="mt-3 flex flex-wrap gap-2">
        <span v-for="b in badges" :key="b.label" :class="['inline-flex rounded-full px-2.5 py-1 text-xs font-medium', b.cls]">
          {{ b.label }}
        </span>
      </div>
    </div>

    <div class="grid grid-cols-1 gap-6 lg:grid-cols-2">
      <!-- Form controls -->
      <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm">
        <h2 class="text-base font-semibold text-slate-800">Form Controls</h2>
        <p class="mt-1 text-sm text-slate-400">Inputs, select, checkbox, radio and toggle.</p>

        <div class="mt-5 space-y-5">
          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Text input (live echo)</label>
            <input v-model="text" type="text" placeholder="Type something..." :class="inputCls" />
            <p class="mt-1.5 text-xs text-slate-400">
              You typed:
              <span class="font-medium text-slate-600">{{ text || 'nothing yet' }}</span>
            </p>
          </div>

          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Select — favorite flavor: {{ flavor }}</label>
            <select v-model="flavor" :class="inputCls">
              <option>Chocolate</option>
              <option>Vanilla</option>
              <option>Strawberry</option>
            </select>
          </div>

          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Checkboxes</label>
            <div class="flex flex-wrap gap-4">
              <label v-for="t in ['Sprinkles', 'Cream', 'Nuts']" :key="t" class="flex cursor-pointer items-center gap-2 text-sm text-slate-600">
                <input v-model="toppings" type="checkbox" :value="t" class="h-4 w-4 rounded accent-indigo-500" />
                {{ t }}
              </label>
            </div>
            <p class="mt-1.5 text-xs text-slate-400">Selected: {{ toppings.length ? toppings.join(', ') : 'none' }}</p>
          </div>

          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Radio — size: {{ size }}</label>
            <div class="flex flex-wrap gap-4">
              <label v-for="s in ['Small', 'Medium', 'Large']" :key="s" class="flex cursor-pointer items-center gap-2 text-sm text-slate-600">
                <input v-model="size" type="radio" :value="s" class="h-4 w-4 accent-indigo-500" />
                {{ s }}
              </label>
            </div>
          </div>

          <div class="flex items-center justify-between">
            <div>
              <p class="text-sm font-medium text-slate-700">Toggle switch</p>
              <p class="text-xs text-slate-400">State: <span :class="toggle ? 'text-emerald-600' : 'text-slate-500'">{{ toggle ? 'ON' : 'OFF' }}</span></p>
            </div>
            <button
              role="switch"
              :aria-checked="toggle"
              class="relative h-6 w-11 shrink-0 rounded-full transition-colors"
              :class="toggle ? 'bg-indigo-500' : 'bg-slate-200'"
              @click="toggle = !toggle"
            >
              <span
                class="absolute left-0.5 top-0.5 h-5 w-5 rounded-full bg-white shadow transition-transform"
                :class="toggle ? 'translate-x-5' : ''"
              ></span>
            </button>
          </div>
        </div>
      </div>

      <!-- Alerts -->
      <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm">
        <h2 class="text-base font-semibold text-slate-800">Alerts</h2>
        <p class="mt-1 text-sm text-slate-400">Info, success, warning and error styles.</p>
        <div class="mt-5 space-y-3">
          <div v-for="a in alerts" :key="a.title" :class="['rounded-xl border p-4 text-sm', a.cls]">
            <p class="font-semibold">{{ a.title }}</p>
            <p class="mt-0.5 opacity-90">{{ a.msg }}</p>
          </div>
        </div>
      </div>
    </div>

    <div class="grid grid-cols-1 gap-6 lg:grid-cols-3">
      <!-- Interactive -->
      <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm">
        <h2 class="text-base font-semibold text-slate-800">Interactive State</h2>
        <p class="mt-1 text-sm text-slate-400">Counter and toast events.</p>

        <div class="mt-5 flex items-center justify-between">
          <div>
            <p class="text-3xl font-bold text-slate-800">{{ clicks }}</p>
            <p class="text-xs text-slate-400">Clicks counted</p>
          </div>
          <div class="flex gap-2">
            <button
              class="h-10 w-10 rounded-lg bg-slate-200 text-lg font-semibold text-slate-600 transition-colors hover:bg-slate-300"
              @click="clicks--"
            >
              −
            </button>
            <button
              class="h-10 w-10 rounded-lg bg-indigo-500 text-lg font-semibold text-white transition-colors hover:bg-indigo-600"
              @click="clicks++"
            >
              +
            </button>
          </div>
        </div>

        <button
          class="mt-5 w-full rounded-lg bg-slate-900 px-4 py-2.5 text-sm font-medium text-white transition-colors hover:bg-slate-800"
          @click="fireToast"
        >
          Show Toast
        </button>
      </div>

      <!-- Progress bars -->
      <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm lg:col-span-2">
        <h2 class="text-base font-semibold text-slate-800">Progress Bars</h2>
        <p class="mt-1 text-sm text-slate-400">Static progress indicators.</p>
        <div class="mt-6 space-y-6">
          <div v-for="p in progress" :key="p.label">
            <div class="mb-1.5 flex items-center justify-between text-sm">
              <span class="text-slate-600">{{ p.label }}</span>
              <span class="font-medium text-slate-800">{{ p.value }}%</span>
            </div>
            <div class="h-2.5 rounded-full bg-slate-100">
              <div :class="['h-2.5 rounded-full', p.color]" :style="{ width: p.value + '%' }"></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Toast -->
    <Transition name="toast">
      <div
        v-if="toast"
        class="fixed bottom-6 right-6 z-50 flex items-center gap-2.5 rounded-xl bg-slate-900 px-4 py-3 text-sm text-white shadow-lg"
      >
        <Icon name="check" class="h-4 w-4 text-emerald-400" />
        Toast fired successfully!
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.toast-enter-active,
.toast-leave-active {
  transition: all 0.25s ease;
}
.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateY(8px);
}
</style>
