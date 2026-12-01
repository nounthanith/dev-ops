<script setup lang="ts">
import { ref } from 'vue'
import Sidebar from './components/layout/Sidebar.vue'
import Navbar from './components/layout/Navbar.vue'
import DashboardPage from './components/pages/DashboardPage.vue'
import UsersPage from './components/pages/UsersPage.vue'
import ReportsPage from './components/pages/ReportsPage.vue'
import SettingsPage from './components/pages/SettingsPage.vue'
import TestPage from './components/pages/TestPage.vue'
import type { PageId } from './types'

const page = ref<PageId>('dashboard')
const sidebarOpen = ref(false)

function navigate(p: PageId) {
  page.value = p
  sidebarOpen.value = false
}
</script>

<template>
  <div class="min-h-screen bg-slate-100 text-slate-800">
    <!-- Mobile sidebar overlay -->
    <div
      v-if="sidebarOpen"
      class="fixed inset-0 z-30 bg-slate-900/50 lg:hidden"
      @click="sidebarOpen = false"
    ></div>

    <Sidebar :current="page" :open="sidebarOpen" @navigate="navigate" />

    <div class="flex min-h-screen flex-col lg:pl-64">
      <Navbar :page="page" @toggle-sidebar="sidebarOpen = !sidebarOpen" />

      <main class="flex-1 p-4 sm:p-6 lg:p-8">
        <DashboardPage v-if="page === 'dashboard'" />
        <UsersPage v-else-if="page === 'users'" />
        <ReportsPage v-else-if="page === 'reports'" />
        <TestPage v-else-if="page === 'test'" />
        <SettingsPage v-else />
      </main>

      <footer class="border-t border-slate-200 bg-white px-8 py-4 text-center text-xs text-slate-400">
        3Mark Dashboard — built with Vue 3 + Tailwind CSS
      </footer>
    </div>
  </div>
</template>
