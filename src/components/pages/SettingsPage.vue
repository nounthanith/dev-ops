<script setup lang="ts">
import { ref } from 'vue'
import Icon from '../ui/Icon.vue'

const inputCls =
  'w-full rounded-lg border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-700 placeholder-slate-400 outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100'

const profile = ref({
  name: 'Sophia Chen',
  email: 'sophia@3mark.io',
  bio: 'Product admin at 3Mark. I love building clean dashboards.',
})

const saved = ref(false)

function saveProfile() {
  saved.value = true
  setTimeout(() => (saved.value = false), 2000)
}

const prefs = ref([
  { label: 'Email notifications', desc: 'Get emails about account activity.', on: true },
  { label: 'Push notifications', desc: 'Alerts sent to your devices.', on: false },
  { label: 'Monthly report', desc: 'Receive a performance summary each month.', on: true },
])
</script>

<template>
  <div class="grid grid-cols-1 gap-6 lg:grid-cols-3">
    <!-- Profile -->
    <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm lg:col-span-2">
      <h2 class="text-base font-semibold text-slate-800">Profile</h2>
      <p class="mt-1 text-sm text-slate-400">Update your personal information.</p>

      <div class="mt-6 space-y-5">
        <div class="flex items-center gap-4">
          <div
            class="flex h-16 w-16 items-center justify-center rounded-full bg-indigo-500 text-lg font-semibold text-white"
          >
            SC
          </div>
          <button
            class="rounded-lg border border-slate-200 px-3.5 py-2 text-sm font-medium text-slate-600 transition-colors hover:bg-slate-50"
          >
            Change photo
          </button>
        </div>

        <div class="grid grid-cols-1 gap-5 sm:grid-cols-2">
          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Full name</label>
            <input v-model="profile.name" type="text" :class="inputCls" />
          </div>
          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Email</label>
            <input v-model="profile.email" type="email" :class="inputCls" />
          </div>
        </div>

        <div>
          <label class="mb-1.5 block text-sm font-medium text-slate-700">Bio</label>
          <textarea v-model="profile.bio" rows="3" :class="inputCls"></textarea>
        </div>

        <div class="flex justify-end">
          <button
            class="inline-flex items-center gap-2 rounded-lg px-4 py-2.5 text-sm font-medium text-white transition-colors"
            :class="saved ? 'bg-emerald-500' : 'bg-indigo-500 hover:bg-indigo-600'"
            @click="saveProfile"
          >
            <Icon v-if="saved" name="check" class="h-4 w-4" />
            {{ saved ? 'Saved!' : 'Save Changes' }}
          </button>
        </div>
      </div>
    </div>

    <!-- Preferences -->
    <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm">
      <h2 class="text-base font-semibold text-slate-800">Preferences</h2>
      <p class="mt-1 text-sm text-slate-400">Choose what you want to hear about.</p>

      <div class="mt-6 space-y-5">
        <div v-for="(pref, i) in prefs" :key="pref.label" class="flex items-start justify-between gap-4">
          <div>
            <p class="text-sm font-medium text-slate-800">{{ pref.label }}</p>
            <p class="text-xs text-slate-400">{{ pref.desc }}</p>
          </div>
          <button
            class="relative h-6 w-11 shrink-0 rounded-full transition-colors"
            :class="pref.on ? 'bg-indigo-500' : 'bg-slate-200'"
            role="switch"
            :aria-checked="pref.on"
            @click="prefs[i].on = !prefs[i].on"
          >
            <span
              class="absolute top-0.5 h-5 w-5 rounded-full bg-white shadow transition-transform"
              :class="pref.on ? 'translate-x-5.5 left-0.5' : 'left-0.5'"
            ></span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
