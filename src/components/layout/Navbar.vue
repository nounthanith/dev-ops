<script setup lang="ts">
import Icon from '../ui/Icon.vue'
import { initials } from '../../utils/avatar'
import type { PageId } from '../../types'

defineProps<{ page: PageId }>()
const emit = defineEmits<{ 'toggle-sidebar': [] }>()

const titles: Record<PageId, string> = {
  dashboard: 'Dashboard', 
  users: 'User Management',
  reports: 'Reports',
  settings: 'Settings',
  test: 'Test Page'
}
</script>

<template>
  <header class="sticky top-0 z-20 border-b border-slate-200 bg-white">
    <div class="flex h-16 items-center gap-3 px-4 sm:px-6 lg:px-8">
      <!-- Mobile menu button -->
      <button
        class="rounded-lg p-2 text-slate-500 hover:bg-slate-100 lg:hidden"
        @click="emit('toggle-sidebar')"
      >
        <Icon name="menu" class="h-5 w-5" />
      </button>

      <h1 class="text-lg font-semibold text-slate-800">{{ titles[page] }}</h1>

      <div class="ml-auto flex items-center gap-2 sm:gap-3">
        <!-- Search -->
        <div class="relative hidden md:block">
          <Icon
            name="search"
            class="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400"
          />
          <input
            type="text"
            placeholder="Search..."
            class="w-56 rounded-lg border border-slate-200 bg-slate-50 py-2 pl-9 pr-3 text-sm text-slate-700 placeholder-slate-400 outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100"
          />
        </div>

        <!-- Notifications -->
        <button class="relative rounded-lg p-2 text-slate-500 hover:bg-slate-100">
          <Icon name="bell" class="h-5 w-5" />
          <span class="absolute right-1.5 top-1.5 h-2 w-2 rounded-full bg-rose-500 ring-2 ring-white"></span>
        </button>

        <!-- Current user -->
        <div class="flex items-center gap-3 border-l border-slate-200 pl-3">
          <div
            class="flex h-9 w-9 items-center justify-center rounded-full bg-indigo-500 text-xs font-semibold text-white"
          >
            {{ initials('Sophia Chen') }}
          </div>
          <div class="hidden leading-tight sm:block">
            <p class="text-sm font-medium text-slate-800">Sophia Chen</p>
            <p class="text-xs text-slate-400">Admin</p>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>
