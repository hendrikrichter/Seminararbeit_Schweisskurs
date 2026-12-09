<script setup lang="ts">
defineProps<{
  section: string
  title: string
  source?: string
  page?: number | string
  total?: number | string
}>()
</script>

<template>
  <div class="w-full h-full flex flex-col justify-between bg-white px-11 pt-6 pb-4 text-[#002d4c] relative overflow-hidden">
    <!-- Top Header -->
    <header class="shrink-0">
      <div class="flex items-center gap-2 text-[11.5px] font-bold uppercase tracking-[0.07em] text-[#005a50] mb-1">
        <span class="inline-block w-3 h-1.5 rounded-sm bg-[#009682]"></span>
        <span>{{ section }}</span>
      </div>
      <h1 class="!text-[20.5px] !leading-[1.2] font-bold text-[#002d4c] !m-0 pb-2.5 border-b-[2px] border-[#009682]">
        {{ title }}
      </h1>
    </header>

    <!-- Main Content -->
    <main class="flex-1 min-h-0 flex flex-col justify-center py-2.5 overflow-hidden">
      <slot />
    </main>

    <!-- Footer -->
    <footer class="shrink-0 flex items-center justify-between pt-2 border-t border-[#dae1e6] text-[11px] text-[#354b5c]">
      <div class="truncate max-w-[78%]">
        <span v-if="source">{{ source }}</span>
      </div>
      <div class="flex items-center gap-3 shrink-0">
        <span v-if="page" class="font-semibold text-[#002d4c] tabular-nums">
          {{ page }}<span v-if="total" class="text-[#354b5c] font-normal"> / {{ total }}</span>
        </span>
        <img src="/images/kit-logo.svg" alt="KIT" class="h-[17px] w-auto" />
      </div>
    </footer>
  </div>
</template>
