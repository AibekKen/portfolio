<template>
  <section id="cases-dev" class="bg-slate-50 pb-16 pt-12 md:pb-24 md:pt-16">
    <div class="section-container">
      <div class="grid gap-6 lg:grid-cols-[1fr_0.8fr] lg:items-end lg:gap-16">
        <h2 class="text-3xl font-extrabold tracking-tight text-ink md:text-5xl">
          {{ t('cases.title') }}
        </h2>
        <p class="text-base leading-relaxed text-slate-600 md:text-lg">
          {{ t('cases.subtitle') }}
        </p>
      </div>

      <!-- Swipeable row on phones, an uneven grid from tablets up -->
      <ul class="cases-scroll -mx-4 mt-10 flex snap-x snap-mandatory scroll-px-4 gap-4 overflow-x-auto overscroll-x-contain px-4 md:mx-0 md:mt-14 md:grid md:grid-cols-2 md:overflow-visible md:px-0 lg:grid-cols-12">
        <li
          v-for="item in cases"
          :key="item.key"
          :class="[
            'case-tile group relative flex h-[32rem] w-[84vw] max-w-sm shrink-0 snap-start flex-col overflow-hidden rounded-[28px] p-7 md:w-auto md:max-w-none md:p-8 lg:h-[31rem] lg:p-10',
            item.wide ? 'case-tile-wide lg:col-span-7' : 'lg:col-span-5',
            item.tone.surface,
          ]"
        >
          <div :class="item.wide && 'lg:flex lg:h-full lg:w-[46%] lg:flex-col'">
            <p :class="['text-xs font-bold uppercase tracking-[0.18em]', item.tone.tag]">{{ item.tag }}</p>
            <h3 :id="`case-${item.key}`" :class="['mt-3 text-2xl font-extrabold leading-tight tracking-tight', item.wide && 'lg:text-[1.75rem]']">
              {{ item.title }}
            </h3>
            <ul v-if="item.wide" class="mt-6 hidden space-y-2.5 lg:block">
              <li v-for="point in item.cardPoints" :key="point" class="flex items-start gap-3 text-base">
                <svg :class="['mt-1 h-4 w-4 shrink-0', item.tone.check]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <path d="m5 12 5 5L20 7" />
                </svg>
                {{ point }}
              </li>
            </ul>
            <!-- The ::after layer makes the whole tile clickable -->
            <button
              :id="`case-${item.key}-open`"
              type="button"
              :class="['mt-5 inline-flex min-h-11 items-center gap-2 self-start rounded-full px-5 text-sm font-bold after:absolute after:inset-0 after:z-20 after:content-[\'\'] focus:outline-none', item.wide && 'lg:mt-auto', item.tone.button]"
              :aria-labelledby="`case-${item.key}-open case-${item.key}`"
              aria-haspopup="dialog"
              @click="openCase(item)"
            >
              {{ t('cases.details') }}
              <span class="transition-transform duration-300 group-hover:translate-x-1" aria-hidden="true">→</span>
            </button>
          </div>

          <div :class="['case-stage', `case-stage-${item.device}`]" aria-hidden="true">
            <DeviceLaptop v-if="item.device === 'laptop'" :screens="[item.images[0]!]" />
            <template v-else>
              <DevicePhone v-if="item.wide" class="case-phone-back" :screens="[item.images[1]!]" />
              <DevicePhone class="case-phone-front" :screens="[item.images[item.cover]!]" />
            </template>
          </div>
        </li>
      </ul>
    </div>

    <Teleport to="body">
      <Transition name="case-dialog" @after-leave="returnFocus">
        <CaseDetails v-if="activeCase" :key="activeCase.key" :item="activeCase" @close="activeCase = null" />
      </Transition>
    </Teleport>
  </section>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

export type CaseText = {
  tag: string
  title: string
  description: string
  metrics: { value: string; label: string }[]
  points: string[]
  cardPoints: string[]
  images: { src: string; alt: string; caption: string }[]
}

const { t, tm } = useI18n()

// Each case owns one colour: the tile and its dialog share it.
const setups = [
  {
    key: 'goodDeal',
    device: 'phone',
    wide: true,
    cover: 0,
    link: '',
    tone: { surface: 'bg-[#CF2B20] text-white', tag: 'text-white/85', check: 'text-gold-300', button: 'bg-white text-ink' },
  },
  {
    key: 'courier',
    device: 'phone',
    wide: false,
    cover: 4,
    link: '',
    tone: { surface: 'bg-gold-300 text-ink', tag: 'text-ink/75', check: 'text-ink', button: 'bg-ink text-white' },
  },
  {
    key: 'jasyr',
    device: 'phone',
    wide: false,
    cover: 2,
    link: 'https://jasyr.app',
    tone: { surface: 'bg-cobalt-900 text-white', tag: 'text-gold-300', check: 'text-gold-300', button: 'bg-white text-ink' },
  },
  {
    key: 'monitoring',
    device: 'laptop',
    wide: true,
    cover: 0,
    link: '',
    tone: { surface: 'bg-[#D5E3FF] text-ink', tag: 'text-cobalt-700', check: 'text-cobalt-700', button: 'bg-cobalt-700 text-white' },
  },
] as const

const cases = computed(() => setups.map((setup) => ({ ...setup, ...(tm(`cases.${setup.key}`) as CaseText) })))
type Case = (typeof cases.value)[number]
const activeCase = ref<Case | null>(null)
let openedKey = ''

const openCase = (item: Case) => {
  openedKey = item.key
  activeCase.value = item
}

// The page stays inert until the dialog has left, so focus can only go back afterwards
const returnFocus = () => {
  document.getElementById(`case-${openedKey}-open`)?.focus({ preventScroll: true })
}
</script>

<style scoped>
.cases-scroll {
  scrollbar-width: none;
}

.cases-scroll::-webkit-scrollbar {
  display: none;
}

.case-tile:has(button:focus-visible) {
  outline: 3px solid #0b5ae6;
  outline-offset: 3px;
}

.case-stage {
  position: relative;
  flex: 1;
  margin-top: 1.75rem;
  transition: transform 500ms cubic-bezier(0.16, 1, 0.3, 1);
}

.case-stage > * {
  position: absolute;
}

/* Devices are cropped by the bottom edge of the tile */
.case-phone-front {
  left: 50%;
  top: 0;
  width: 14.5rem;
  margin-left: -7.25rem;
}

.case-phone-back {
  display: none;
}

.case-stage-laptop > * {
  left: -4%;
  top: 0.5rem;
  width: 44rem;
}

@media (hover: hover) {
  .case-tile:hover .case-stage {
    transform: translateY(-10px);
  }
}

@media (min-width: 1024px) {
  .case-tile-wide .case-stage {
    position: absolute;
    inset: 0 0 0 46%;
    margin: 0;
  }

  .case-tile-wide .case-phone-front {
    left: auto;
    right: 1.75rem;
    top: 3rem;
    width: 13.5rem;
    margin: 0;
  }

  .case-tile-wide .case-stage-laptop > * {
    left: 1rem;
    top: 3.5rem;
    width: 46rem;
  }
}

/* The second phone needs the full container width to stay clear of the text */
@media (min-width: 1280px) {
  .case-tile-wide .case-phone-front {
    width: 15rem;
  }

  .case-tile-wide .case-phone-back {
    display: block;
    right: 10.5rem;
    top: 11rem;
    width: 12.5rem;
  }
}

.case-dialog-enter-active,
.case-dialog-leave-active {
  transition: opacity 220ms ease-out;
}

.case-dialog-enter-active :deep(.case-panel),
.case-dialog-leave-active :deep(.case-panel) {
  transition: transform 320ms cubic-bezier(0.16, 1, 0.3, 1);
}

.case-dialog-leave-active {
  transition-duration: 150ms;
}

.case-dialog-enter-from,
.case-dialog-leave-to {
  opacity: 0;
}

.case-dialog-enter-from :deep(.case-panel) {
  transform: translateY(28px);
}

@media (prefers-reduced-motion: reduce) {
  .case-stage,
  .case-dialog-enter-active :deep(.case-panel) {
    transition: none;
  }

  .case-tile:hover .case-stage,
  .case-dialog-enter-from :deep(.case-panel) {
    transform: none;
  }
}
</style>
