<script setup lang="ts">
import { computed, reactive, ref } from 'vue'
import Icon from '../ui/Icon.vue'
import { users as seedUsers } from '../../data/users'
import { initials, avatarColor } from '../../utils/avatar'
import type { Role, User } from '../../types'

const inputCls =
  'w-full rounded-lg border border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm text-slate-700 placeholder-slate-400 outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100'

const users = ref<User[]>(seedUsers)
const search = ref('')
const statusFilter = ref<'All' | User['status']>('All')
const roleFilter = ref<'All' | Role>('All')

const filtered = computed(() =>
  users.value.filter((u) => {
    const q = search.value.toLowerCase()
    const matchQuery =
      !q || u.name.toLowerCase().includes(q) || u.email.toLowerCase().includes(q)
    const matchStatus = statusFilter.value === 'All' || u.status === statusFilter.value
    const matchRole = roleFilter.value === 'All' || u.role === roleFilter.value
    return matchQuery && matchStatus && matchRole
  }),
)

const roleClass: Record<Role, string> = {
  Admin: 'bg-purple-50 text-purple-700',
  Editor: 'bg-sky-50 text-sky-700',
  Viewer: 'bg-slate-100 text-slate-600',
}

function formatDate(iso: string): string {
  return new Date(iso + 'T00:00:00').toLocaleDateString('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric',
  })
}

function toggleStatus(u: User) {
  u.status = u.status === 'Active' ? 'Inactive' : 'Active'
}

// ---- Add / Edit modal ----
const modalOpen = ref(false)
const editingId = ref<number | null>(null)
const form = reactive({ name: '', email: '', role: 'Viewer' as Role })
const formError = ref('')

function openAdd() {
  editingId.value = null
  form.name = ''
  form.email = ''
  form.role = 'Viewer'
  formError.value = ''
  modalOpen.value = true
}

function openEdit(u: User) {
  editingId.value = u.id
  form.name = u.name
  form.email = u.email
  form.role = u.role
  formError.value = ''
  modalOpen.value = true
}

function save() {
  if (!form.name.trim() || !form.email.trim()) {
    formError.value = 'Name and email are required.'
    return
  }
  if (editingId.value === null) {
    users.value.push({
      id: Date.now(),
      name: form.name.trim(),
      email: form.email.trim(),
      role: form.role,
      status: 'Active',
      joined: new Date().toISOString().slice(0, 10),
    })
  } else {
    const u = users.value.find((x) => x.id === editingId.value)
    if (u) {
      u.name = form.name.trim()
      u.email = form.email.trim()
      u.role = form.role
    }
  }
  modalOpen.value = false
}

function remove(u: User) {
  if (window.confirm(`Delete ${u.name}?`)) {
    users.value = users.value.filter((x) => x.id !== u.id)
  }
}
</script>

<template>
  <div class="space-y-4">
    <!-- Toolbar -->
    <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
      <div class="flex flex-1 flex-col gap-3 sm:flex-row">
        <div class="relative flex-1 sm:max-w-xs">
          <Icon
            name="search"
            class="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400"
          />
          <input
            v-model="search"
            type="text"
            placeholder="Search name or email..."
            class="w-full rounded-lg border border-slate-200 bg-white py-2.5 pl-9 pr-3 text-sm text-slate-700 placeholder-slate-400 outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100"
          />
        </div>
        <select v-model="statusFilter" class="rounded-lg border border-slate-200 bg-white px-3 py-2.5 text-sm text-slate-700 outline-none focus:border-indigo-400">
          <option value="All">All statuses</option>
          <option value="Active">Active</option>
          <option value="Inactive">Inactive</option>
        </select>
        <select v-model="roleFilter" class="rounded-lg border border-slate-200 bg-white px-3 py-2.5 text-sm text-slate-700 outline-none focus:border-indigo-400">
          <option value="All">All roles</option>
          <option value="Admin">Admin</option>
          <option value="Editor">Editor</option>
          <option value="Viewer">Viewer</option>
        </select>
      </div>
      <button
        class="inline-flex items-center justify-center gap-2 rounded-lg bg-indigo-500 px-4 py-2.5 text-sm font-medium text-white transition-colors hover:bg-indigo-600"
        @click="openAdd"
      >
        <Icon name="plus" class="h-4 w-4" />
        Add User
      </button>
    </div>

    <!-- Table -->
    <div class="overflow-hidden rounded-2xl border border-slate-200/60 bg-white shadow-sm">
      <div class="overflow-x-auto">
        <table class="w-full text-left text-sm">
          <thead class="bg-slate-50 text-xs uppercase tracking-wide text-slate-500">
            <tr>
              <th class="px-6 py-3.5 font-semibold">User</th>
              <th class="px-6 py-3.5 font-semibold">Role</th>
              <th class="px-6 py-3.5 font-semibold">Status</th>
              <th class="px-6 py-3.5 font-semibold">Joined</th>
              <th class="px-6 py-3.5 text-right font-semibold">Actions</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="u in filtered" :key="u.id" class="transition-colors hover:bg-slate-50/60">
              <td class="px-6 py-4">
                <div class="flex items-center gap-3">
                  <span
                    :class="[
                      'flex h-9 w-9 shrink-0 items-center justify-center rounded-full text-xs font-semibold text-white',
                      avatarColor(u.name),
                    ]"
                  >
                    {{ initials(u.name) }}
                  </span>
                  <div>
                    <p class="font-medium text-slate-800">{{ u.name }}</p>
                    <p class="text-xs text-slate-400">{{ u.email }}</p>
                  </div>
                </div>
              </td>
              <td class="px-6 py-4">
                <span :class="['inline-flex rounded-full px-2.5 py-1 text-xs font-medium', roleClass[u.role]]">
                  {{ u.role }}
                </span>
              </td>
              <td class="px-6 py-4">
                <button
                  class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-1 text-xs font-medium transition-colors"
                  :class="
                    u.status === 'Active'
                      ? 'bg-emerald-50 text-emerald-700 hover:bg-emerald-100'
                      : 'bg-slate-100 text-slate-500 hover:bg-slate-200'
                  "
                  :title="'Click to toggle status'"
                  @click="toggleStatus(u)"
                >
                  <span
                    :class="['h-1.5 w-1.5 rounded-full', u.status === 'Active' ? 'bg-emerald-500' : 'bg-slate-400']"
                  ></span>
                  {{ u.status }}
                </button>
              </td>
              <td class="px-6 py-4 text-slate-500">{{ formatDate(u.joined) }}</td>
              <td class="px-6 py-4">
                <div class="flex justify-end gap-1">
                  <button
                    class="rounded-lg p-2 text-slate-400 transition-colors hover:bg-slate-100 hover:text-indigo-600"
                    title="Edit"
                    @click="openEdit(u)"
                  >
                    <Icon name="edit" class="h-4 w-4" />
                  </button>
                  <button
                    class="rounded-lg p-2 text-slate-400 transition-colors hover:bg-rose-50 hover:text-rose-600"
                    title="Delete"
                    @click="remove(u)"
                  >
                    <Icon name="trash" class="h-4 w-4" />
                  </button>
                </div>
              </td>
            </tr>
            <tr v-if="filtered.length === 0">
              <td colspan="5" class="px-6 py-12 text-center text-slate-400">No users found.</td>
            </tr>
          </tbody>
        </table>
      </div>
      <div class="border-t border-slate-100 bg-slate-50/50 px-6 py-3 text-xs text-slate-500">
        Showing {{ filtered.length }} of {{ users.length }} users
      </div>
    </div>

    <!-- Add / Edit modal -->
    <div v-if="modalOpen" class="fixed inset-0 z-50 flex items-center justify-center p-4">
      <div class="absolute inset-0 bg-slate-900/50" @click="modalOpen = false"></div>
      <div class="relative w-full max-w-md rounded-2xl bg-white p-6 shadow-xl">
        <div class="flex items-center justify-between">
          <h3 class="text-lg font-semibold text-slate-800">
            {{ editingId === null ? 'Add User' : 'Edit User' }}
          </h3>
          <button class="rounded-lg p-1.5 text-slate-400 hover:bg-slate-100" @click="modalOpen = false">
            <Icon name="close" class="h-4 w-4" />
          </button>
        </div>

        <form class="mt-5 space-y-4" @submit.prevent="save">
          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Full name</label>
            <input v-model="form.name" type="text" placeholder="John Doe" :class="inputCls" />
          </div>
          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Email</label>
            <input v-model="form.email" type="email" placeholder="john@example.com" :class="inputCls" />
          </div>
          <div>
            <label class="mb-1.5 block text-sm font-medium text-slate-700">Role</label>
            <select v-model="form.role" :class="inputCls">
              <option value="Admin">Admin</option>
              <option value="Editor">Editor</option>
              <option value="Viewer">Viewer</option>
            </select>
          </div>
          <p v-if="formError" class="text-sm text-rose-600">{{ formError }}</p>

          <div class="flex justify-end gap-3 pt-2">
            <button
              type="button"
              class="rounded-lg px-4 py-2.5 text-sm font-medium text-slate-600 transition-colors hover:bg-slate-100"
              @click="modalOpen = false"
            >
              Cancel
            </button>
            <button
              type="submit"
              class="rounded-lg bg-indigo-500 px-4 py-2.5 text-sm font-medium text-white transition-colors hover:bg-indigo-600"
            >
              {{ editingId === null ? 'Add User' : 'Save Changes' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
