<script setup lang="ts">
import Icon from '../ui/Icon.vue'
import type { PageId } from '../../types'

defineProps<{ current: PageId; open: boolean }>()
const emit = defineEmits<{ navigate: [page: PageId] }>()

const nav: { id: PageId; label: string; icon: string }[] = [
  { id: 'dashboard', label: 'Dashboard', icon: 'home' },
  { id: 'users', label: 'User Management', icon: 'users' },
  { id: 'reports', label: 'Reports', icon: 'chart' },
  { id: 'test', label: 'Test', icon: 'chart' },
  { id: 'settings', label: 'Settings', icon: 'settings' },
  { id: 'test', label: 'Test Page', icon: 'flask' },
]
</script>

<template> 
  <aside
    class="fixed inset-y-0 left-0 z-40 flex w-64 flex-col bg-slate-900 transition-transform duration-200 lg:translate-x-0"
    :class="open ? 'translate-x-0' : '-translate-x-full'"
  >
    <!-- Logo -->
    <div class="flex h-16 items-center gap-3 border-b border-slate-800 px-6">
      <div class="flex h-9 w-9 items-center justify-center rounded-xl bg-indigo-500 text-sm font-bold text-white">
        3M
      </div>
      <span class="text-lg font-semibold text-white">3Mark</span>
    </div>

    <!-- Navigation -->
    <nav class="flex-1 space-y-1 overflow-y-auto px-3 py-5">
      <p class="px-3 pb-2 text-xs font-semibold uppercase tracking-wider text-slate-500">Menu</p>
      <button
        v-for="item in nav"
        :key="item.id"
        class="flex w-full items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-medium transition-colors"
        :class="
          current === item.id
            ? 'bg-indigo-500 text-white'
            : 'text-slate-300 hover:bg-slate-800 hover:text-white'
        "
        @click="emit('navigate', item.id)"
      >
        <Icon :name="item.icon" class="h-5 w-5" />
        {{ item.label }}
      </button>
    </nav>

    <!-- Bottom -->
    <div class="border-t border-slate-800 p-3">
      <button
        class="flex w-full items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-medium text-slate-300 transition-colors hover:bg-slate-800 hover:text-white"
      >
        <Icon name="logout" class="h-5 w-5" />
        Sign out
      </button>
    </div>
  </aside>
</template>
