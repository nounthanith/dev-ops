<script setup lang="ts">
import Icon from '../ui/Icon.vue'

const stats = [
  { label: 'Total Users', value: '12,840', change: '+12.5%', up: true, icon: 'users', color: 'bg-indigo-500' },
  { label: 'Revenue', value: '$84,290', change: '+8.2%', up: true, icon: 'money', color: 'bg-emerald-500' },
  { label: 'Orders', value: '3,461', change: '-2.4%', up: false, icon: 'cart', color: 'bg-amber-500' },
  { label: 'Growth', value: '24.8%', change: '+4.1%', up: true, icon: 'trending', color: 'bg-sky-500' },
]

const months = [
  { label: 'Jan', value: 42, amount: 32 },
  { label: 'Feb', value: 55, amount: 41 },
  { label: 'Mar', value: 48, amount: 36 },
  { label: 'Apr', value: 62, amount: 47 },
  { label: 'May', value: 70, amount: 53 },
  { label: 'Jun', value: 58, amount: 44 },
  { label: 'Jul', value: 75, amount: 57 },
  { label: 'Aug', value: 82, amount: 62 },
  { label: 'Sep', value: 68, amount: 51 },
  { label: 'Oct', value: 90, amount: 68 },
  { label: 'Nov', value: 86, amount: 65 },
  { label: 'Dec', value: 100, amount: 76 },
]

const activity = [
  { icon: 'users', color: 'bg-indigo-500', text: 'New user Olivia Brooks registered', time: '2 min ago' },
  { icon: 'money', color: 'bg-emerald-500', text: 'Payment of $249 received', time: '18 min ago' },
  { icon: 'cart', color: 'bg-amber-500', text: 'New order #1042 placed', time: '1 hr ago' },
  { icon: 'mail', color: 'bg-sky-500', text: 'Newsletter sent to 4,120 subscribers', time: '3 hrs ago' },
  { icon: 'user', color: 'bg-rose-500', text: 'Ethan Kim updated his profile', time: 'Yesterday' },
]
</script>

<template>
  <div class="space-y-6">
    <!-- Stat cards -->
    <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-4">
      <div
        v-for="s in stats"
        :key="s.label"
        class="rounded-2xl border border-slate-200/60 bg-white p-5 shadow-sm"
      >
        <div class="flex items-center justify-between">
          <div
            :class="['flex h-11 w-11 items-center justify-center rounded-xl text-white', s.color]"
          >
            <Icon :name="s.icon" class="h-5 w-5" />
          </div>
          <span
            :class="[
              'inline-flex rounded-full px-2 py-0.5 text-xs font-semibold',
              s.up ? 'bg-emerald-50 text-emerald-600' : 'bg-rose-50 text-rose-600',
            ]"
          >
            {{ s.change }}
          </span>
        </div>
        <p class="mt-4 text-2xl font-bold text-slate-800">{{ s.value }}</p>
        <p class="text-sm text-slate-400">{{ s.label }}</p>
      </div>
    </div>

    <!-- Chart + activity -->
    <div class="grid grid-cols-1 gap-6 lg:grid-cols-3">
      <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm lg:col-span-2">
        <div class="flex items-center justify-between">
          <h2 class="text-base font-semibold text-slate-800">Revenue Overview</h2>
          <span class="text-xs text-slate-400">Last 12 months</span>
        </div>
        <div class="mt-6">
          <div class="flex h-48 items-end gap-2 sm:gap-3">
            <div v-for="m in months" :key="m.label" class="flex h-full flex-1 items-end">
              <div
                class="w-full rounded-t-md bg-indigo-500 transition-colors hover:bg-indigo-400"
                :style="{ height: m.value + '%' }"
                :title="`${m.label}: $${m.amount}k`"
              ></div>
            </div>
          </div>
          <div class="mt-2 flex gap-2 sm:gap-3">
            <span
              v-for="m in months"
              :key="m.label"
              class="flex-1 text-center text-[10px] font-medium text-slate-400"
            >
              {{ m.label }}
            </span>
          </div>
        </div>
      </div>

      <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm">
        <h2 class="text-base font-semibold text-slate-800">Recent Activity</h2>
        <ul class="mt-4 space-y-4">
          <li v-for="(a, i) in activity" :key="i" class="flex items-start gap-3">
            <span
              :class="['mt-0.5 flex h-8 w-8 shrink-0 items-center justify-center rounded-lg text-white', a.color]"
            >
              <Icon :name="a.icon" class="h-4 w-4" />
            </span>
            <div>
              <p class="text-sm text-slate-700">{{ a.text }}</p>
              <p class="text-xs text-slate-400">{{ a.time }}</p>
            </div>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>
