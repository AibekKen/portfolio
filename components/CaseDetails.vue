<template>
  <dialog
    ref="dialog"
    class="case-dialog fixed inset-0 m-0 h-dvh max-h-none w-screen max-w-none overflow-hidden bg-ink/75 p-0 backdrop:bg-transparent"
    aria-labelledby="case-dialog-title"
    @cancel.prevent="emit('close')"
    @click.self="emit('close')"
    @keydown.left="step(-1)"
    @keydown.right="step(1)"
  >
    <div class="pointer-events-none flex h-full items-end justify-center lg:items-center lg:p-6">
      <div class="case-panel pointer-events-auto relative max-h-[94dvh] w-full overflow-y-auto overscroll-contain rounded-t-[28px] bg-white text-ink lg:grid lg:h-[min(46rem,92dvh)] lg:max-w-6xl lg:grid-cols-[1fr_1.05fr] lg:overflow-hidden lg:rounded-[28px]">
        <button
          type="button"
          class="sticky left-full top-4 z-30 -mb-11 mr-4 flex h-11 w-11 items-center justify-center rounded-full bg-white text-ink shadow-md transition-colors hover:bg-slate-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-cobalt-600 lg:absolute lg:left-auto lg:right-5 lg:top-5 lg:m-0 lg:bg-slate-100 lg:shadow-none lg:hover:bg-slate-200"
          :aria-label="t('cases.aria.close')"
          @click="emit('close')"
        >
          <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" aria-hidden="true">
            <path d="M6 6l12 12M18 6L6 18" />
          </svg>
        </button>

        <figure :class="['flex min-w-0 flex-col', item.tone.surface]">
          <div :class="['relative flex flex-1 items-center justify-center pb-4 lg:min-h-0 lg:pt-6', item.device === 'laptop' ? 'px-4 pt-20 lg:px-9' : 'px-4 pt-8']">
            <DeviceLaptop v-if="item.device === 'laptop'" class="case-laptop w-full max-w-xl" :screens="item.images" :active="active" />
            <DevicePhone v-else class="case-phone" :screens="item.images" :active="active" />
            <button
              v-for="direction in ([-1, 1] as const)"
              :key="direction"
              type="button"
              :class="[
                'absolute top-1/2 z-10 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full bg-white text-ink shadow-md transition-transform duration-150 active:scale-95 focus:outline-none focus-visible:ring-2 focus-visible:ring-cobalt-600 focus-visible:ring-offset-2',
                direction < 0 ? 'left-4' : 'right-4',
                // On narrow screens the arrows would cover the laptop; the captions below switch it
                item.device === 'laptop' && 'max-lg:hidden',
              ]"
              :aria-label="t(direction < 0 ? 'cases.aria.previousScreenshot' : 'cases.aria.nextScreenshot')"
              @click="step(direction)"
            >
              <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path :d="direction < 0 ? 'M15 6l-6 6 6 6' : 'M9 6l6 6-6 6'" />
              </svg>
            </button>
          </div>
          <figcaption class="sr-only" aria-live="polite">{{ item.images[active]?.caption }} {{ active + 1 }} / {{ item.images.length }}</figcaption>
          <div class="flex flex-wrap justify-center gap-1.5 px-4 pb-6">
            <button
              v-for="(image, index) in item.images"
              :key="image.src"
              type="button"
              :class="[
                'min-h-9 rounded-full px-3.5 text-[0.8rem] font-semibold transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-current',
                index === active ? item.tone.button : 'hover:bg-black/10',
              ]"
              :aria-label="t('cases.aria.showScreenshot', { caption: image.caption })"
              :aria-pressed="index === active"
              @click="active = index"
            >
              {{ image.caption }}
            </button>
          </div>
        </figure>

        <div class="p-6 pb-10 md:p-10 lg:overflow-y-auto lg:overscroll-contain">
          <p class="eyebrow lg:pr-14">{{ item.tag }}</p>
          <h2 id="case-dialog-title" class="mt-3 text-2xl font-extrabold leading-tight tracking-tight md:text-[2.1rem] lg:pr-10 lg:text-[2.1rem]">
            {{ item.title }}
          </h2>
          <p class="mt-4 text-base leading-relaxed text-slate-600 md:text-lg">
            {{ item.description }}
          </p>

          <dl class="mt-7 border-t border-slate-200">
            <div v-for="metric in item.metrics" :key="metric.label" class="grid grid-cols-[7.5rem_1fr] items-baseline gap-4 border-b border-slate-200 py-3 md:grid-cols-[9rem_1fr]">
              <dt class="font-extrabold tracking-tight text-ink">{{ metric.value }}</dt>
              <dd class="text-[0.95rem] text-slate-600">{{ metric.label }}</dd>
            </div>
          </dl>

          <ul class="mt-7 space-y-3">
            <li v-for="point in item.points" :key="point" class="flex items-start gap-3 text-base text-slate-700">
              <svg class="mt-1 h-4 w-4 shrink-0 text-cobalt-600" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="m5 12 5 5L20 7" />
              </svg>
              {{ point }}
            </li>
          </ul>

          <a
            v-if="item.link"
            :href="item.link"
            target="_blank"
            rel="noopener"
            class="mt-8 inline-flex min-h-12 items-center gap-2 rounded-full bg-gold-400 px-6 font-bold text-ink hover:bg-gold-300 focus:outline-none focus-visible:ring-2 focus-visible:ring-cobalt-600 focus-visible:ring-offset-2"
          >
            {{ t('ai.projects.jasyr.link') }}
            <span aria-hidden="true">↗</span>
          </a>
        </div>
      </div>
    </div>
  </dialog>
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import type { CaseText } from './CasesSection.vue'

const props = defineProps<{
  item: CaseText & {
    device: 'phone' | 'laptop'
    link: string
    tone: { surface: string; button: string }
  }
}>()
const emit = defineEmits<{ close: [] }>()

const { t } = useI18n()
const dialog = ref<HTMLDialogElement | null>(null)
const active = ref(0)
let scrollY = 0

const step = (direction: number) => {
  active.value = (active.value + direction + props.item.images.length) % props.item.images.length
}

// Fixing the body keeps the page from scrolling behind the dialog on iOS
const lockedBody = { position: 'fixed', left: '0', right: '0', width: '100%', overflow: 'hidden' }

onMounted(() => {
  scrollY = window.scrollY
  Object.assign(document.body.style, lockedBody, { top: `-${scrollY}px` })
  dialog.value?.showModal()
})

onBeforeUnmount(() => {
  for (const property of [...Object.keys(lockedBody), 'top']) {
    document.body.style.removeProperty(property)
  }

  window.scrollTo({ top: scrollY, behavior: 'instant' })
})
</script>

<style scoped>
/* The phone is sized by the free height so the whole screen is visible */
.case-phone {
  width: min(15rem, 58vw);
}

@media (min-width: 1024px) {
  .case-phone {
    width: min(17.5rem, calc((92dvh - 9.5rem) / 2.2));
  }
}

.case-phone :deep(.phone-image),
.case-laptop :deep(.laptop-image) {
  transition-duration: 260ms;
}

/* Desktop screenshots are wider than the default laptop display */
.case-laptop :deep(.laptop-screen) {
  aspect-ratio: 16 / 8.4;
}

.case-laptop :deep(.laptop-lid) {
  margin: 0 3cqw;
}
</style>
