<script setup lang="ts">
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

const products = [
  { name: 'Wireless Headphones', sales: 1240, revenue: '$38,420', trend: '+18%', up: true },
  { name: 'Smart Watch', sales: 980, revenue: '$29,400', trend: '+12%', up: true },
  { name: 'Bluetooth Speaker', sales: 754, revenue: '$18,100', trend: '-4%', up: false },
  { name: 'USB-C Hub', sales: 512, revenue: '$9,860', trend: '+6%', up: true },
  { name: 'Phone Case', sales: 388, revenue: '$5,240', trend: '-2%', up: false },
]

const traffic = [
  { source: 'Direct', value: 42 },
  { source: 'Social media', value: 28 },
  { source: 'Search', value: 18 },
  { source: 'Referral', value: 12 },
]
</script>

<template>
  <div class="space-y-6">
    <!-- Revenue chart -->
    <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm">
      <div class="flex items-center justify-between">
        <h2 class="text-base font-semibold text-slate-800">Monthly Revenue</h2>
        <span class="text-xs text-slate-400">2025</span>
      </div>
      <div class="mt-6">
        <div class="flex h-56 items-end gap-2 sm:gap-3">
          <div v-for="m in months" :key="m.label" class="flex h-full flex-1 items-end">
            <div
              class="w-full rounded-t-md bg-emerald-500/90 transition-colors hover:bg-emerald-400"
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

    <div class="grid grid-cols-1 gap-6 lg:grid-cols-3">
      <!-- Top products -->
      <div class="overflow-hidden rounded-2xl border border-slate-200/60 bg-white shadow-sm lg:col-span-2">
        <div class="px-6 pt-6">
          <h2 class="text-base font-semibold text-slate-800">Top Products</h2>
        </div>
        <div class="mt-4 overflow-x-auto">
          <table class="w-full text-left text-sm">
            <thead class="bg-slate-50 text-xs uppercase tracking-wide text-slate-500">
              <tr>
                <th class="px-6 py-3 font-semibold">Product</th>
                <th class="px-6 py-3 font-semibold">Sales</th>
                <th class="px-6 py-3 font-semibold">Revenue</th>
                <th class="px-6 py-3 text-right font-semibold">Trend</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr v-for="p in products" :key="p.name" class="hover:bg-slate-50/60">
                <td class="px-6 py-3.5 font-medium text-slate-800">{{ p.name }}</td>
                <td class="px-6 py-3.5 text-slate-500">{{ p.sales.toLocaleString() }}</td>
                <td class="px-6 py-3.5 text-slate-500">{{ p.revenue }}</td>
                <td class="px-6 py-3.5 text-right">
                  <span
                    :class="[
                      'inline-flex rounded-full px-2 py-0.5 text-xs font-semibold',
                      p.up ? 'bg-emerald-50 text-emerald-600' : 'bg-rose-50 text-rose-600',
                    ]"
                  >
                    {{ p.trend }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Traffic sources -->
      <div class="rounded-2xl border border-slate-200/60 bg-white p-6 shadow-sm">
        <h2 class="text-base font-semibold text-slate-800">Traffic Sources</h2>
        <div class="mt-5 space-y-5">
          <div v-for="t in traffic" :key="t.source">
            <div class="mb-1.5 flex items-center justify-between text-sm">
              <span class="text-slate-600">{{ t.source }}</span>
              <span class="font-medium text-slate-800">{{ t.value }}%</span>
            </div>
            <div class="h-2 rounded-full bg-slate-100">
              <div
                class="h-2 rounded-full bg-indigo-500"
                :style="{ width: t.value + '%' }"
              ></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
