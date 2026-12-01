<script setup lang="ts">
defineProps<{ name: string }>()

const icons: Record<string, string> = {
  home: '<path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.5V21h14V9.5"/><path d="M9.5 21v-6h5v6"/>',
  users: '<circle cx="9" cy="8" r="3.2"/><path d="M2.8 20.5c.6-3.7 3.1-5.8 6.2-5.8s5.6 2.1 6.2 5.8"/><path d="M15.5 4.9a3.2 3.2 0 0 1 0 6.2"/><path d="M17 14.9c2.1.8 3.5 2.6 4 5.6"/>',
  user: '<circle cx="12" cy="8" r="3.5"/><path d="M4.5 20.5c.8-4 3.8-6.2 7.5-6.2s6.7 2.2 7.5 6.2"/>',
  chart: '<path d="M5 20v-6"/><path d="M10 20V9"/><path d="M15 20V4"/><path d="M3 21h18"/>',
  settings:
    '<circle cx="12" cy="12" r="3"/><path d="M12 2.5v3M12 18.5v3M2.5 12h3M18.5 12h3M5 5l2 2M17 17l2 2M19 5l-2 2M7 17l-2 2"/>',
  bell: '<path d="M6 9.5a6 6 0 0 1 12 0c0 4.6 1.9 5.5 1.9 5.5H4.1S6 14.1 6 9.5"/><path d="M10 19a2.2 2.2 0 0 0 4 0"/>',
  search: '<circle cx="11" cy="11" r="6.5"/><path d="m20 20-3.9-3.9"/>',
  plus: '<path d="M12 5v14M5 12h14"/>',
  edit: '<path d="m15 5 4 4L8 20H4v-4L15 5z"/><path d="m13 7 4 4"/>',
  trash: '<path d="M4 7h16"/><path d="M9 7V4.5h6V7"/><path d="m6.5 7 .9 13h9.2l.9-13"/>',
  logout: '<path d="M9.5 21H4V3h5.5"/><path d="m15.5 16.5 5-4.5-5-4.5"/><path d="M20 12H10"/>',
  menu: '<path d="M4 6h16M4 12h16M4 18h16"/>',
  close: '<path d="m6 6 12 12M18 6 6 18"/>',
  money:
    '<circle cx="12" cy="12" r="8.5"/><path d="M12 7.2v9.6"/><path d="M14.8 9.5c-.5-.9-1.6-1.4-2.8-1.4-1.5 0-2.7.8-2.7 2s1.2 1.7 2.7 2 2.8.9 2.8 2c0 1.2-1.3 2-2.8 2-1.2 0-2.3-.5-2.8-1.4"/>',
  cart: '<circle cx="9.5" cy="20" r="1.3"/><circle cx="17" cy="20" r="1.3"/><path d="M2.5 3.5h2.3l2.6 11h10.8l2.4-8H6.3"/>',
  trending: '<path d="m3 17 6-6 4 4 8-8"/><path d="M15 7h6v6"/>',
  check: '<path d="m4.5 12.5 5 5L20 6.5"/>',
  mail: '<rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3.5 7 8.5 6 8.5-6"/>',
  calendar: '<rect x="3.5" y="5" width="17" height="15.5" rx="2"/><path d="M8 3v4M16 3v4M3.5 10.5h17"/>',
  clock: '<circle cx="12" cy="12" r="8.5"/><path d="M12 7.5V12l3 2"/>',
  flask: '<path d="M9 3h6"/><path d="M10 3v6.3L4.6 18a2.4 2.4 0 0 0 2.1 3.6h10.6a2.4 2.4 0 0 0 2.1-3.6L14 9.3V3"/><path d="M7.3 14.5h9.4"/>',
}
</script>

<template>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    fill="none"
    viewBox="0 0 24 24"
    stroke-width="1.8"
    stroke="currentColor"
    stroke-linecap="round"
    stroke-linejoin="round"
    v-html="icons[name]"
  />
</template>
