<template>
  <section id="projects" class="mb-16 reveal">
    <!-- Personal Projects -->
    <h3 class="text-2xl font-bold text-neutral-800 dark:text-neutral-100 mb-8 tracking-wide">
      {{ $t('projectsPersonalTitle') }}
    </h3>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-16">
      <a
        v-for="project in personalProjects"
        :key="project.id"
        :href="project.url"
        target="_blank"
        rel="noopener noreferrer"
        class="bg-white dark:bg-neutral-800 p-6 rounded-xl shadow-md border border-neutral-100 dark:border-neutral-700 hover:shadow-xl transition-all group flex flex-col h-full cursor-pointer no-underline"
      >
        <div
          class="w-12 h-12 bg-orange-100 dark:bg-orange-900/30 rounded-lg flex items-center justify-center mb-4 group-hover:bg-orange-500 transition-colors"
        >
          <component
            :is="project.icon"
            class="w-6 h-6 text-orange-600 dark:text-orange-400 group-hover:text-white"
          />
        </div>
        <h4 class="text-xl font-bold text-neutral-800 dark:text-neutral-100 mb-2">
          {{ project.name }}
        </h4>
        <p class="text-neutral-600 dark:text-neutral-400 text-base leading-relaxed mb-4 flex-grow">
          {{ project.desc }}
        </p>
        <div class="flex flex-wrap gap-2 mt-auto">
          <span
            v-for="tech in project.tech"
            :key="tech"
            class="px-2 py-0.5 bg-neutral-100 dark:bg-neutral-700 text-neutral-600 dark:text-neutral-300 text-xs font-bold rounded uppercase tracking-wider"
            >{{ tech }}</span
          >
        </div>
        <div
          class="mt-4 pt-4 border-t border-neutral-50 dark:border-neutral-700 flex items-center justify-between text-orange-600 dark:text-orange-400 text-xs font-bold opacity-0 group-hover:opacity-100 transition-opacity"
        >
          <span>{{ locale === 'pt' ? 'Ver Projeto' : 'View Project' }}</span>
          <ExternalLink class="w-4 h-4" />
        </div>
      </a>
    </div>

    <!-- Corporate Clients -->
    <h3 class="text-2xl font-bold text-neutral-800 dark:text-neutral-100 mb-8 tracking-wide mt-12">
      {{ $t('clientsTitle') }}
    </h3>

    <!-- Um painel só, com nomes como etiquetas de mesmo tamanho (sem um card por cliente) -->
    <ul
      class="flex flex-wrap justify-center gap-2 p-6 rounded-xl border border-neutral-200 dark:border-neutral-700 bg-white dark:bg-neutral-800/50"
    >
      <li v-for="client in corporateClients" :key="client.id">
        <component
          :is="client.url ? 'a' : 'span'"
          :href="client.url || undefined"
          :target="client.url ? '_blank' : undefined"
          :rel="client.url ? 'noopener noreferrer' : undefined"
          class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full text-sm border no-underline transition-colors"
          :class="
            client.url
              ? 'text-orange-700 dark:text-orange-400 border-orange-400 dark:border-orange-600 hover:bg-orange-500 hover:text-white'
              : 'text-neutral-600 dark:text-neutral-300 border-neutral-200 dark:border-neutral-700'
          "
          :title="client.url ? 'Site no ar: abre em nova aba' : undefined"
        >
          <img
            v-if="client.logo"
            :src="`/img/clients/${client.slug}.png`"
            :alt="client.name"
            class="h-5 object-contain dark:brightness-0 dark:invert"
            loading="lazy"
          />
          {{ client.name }}
          <ExternalLink v-if="client.url" class="w-3.5 h-3.5" aria-hidden="true" />
        </component>
      </li>
    </ul>
  </section>
</template>

<script setup>
import { computed, markRaw } from 'vue'
import { Search, CloudSun, Users, ExternalLink } from 'lucide-vue-next'

const { locale } = useI18n()

const personalProjects = computed(() => [
  {
    id: 1,
    name: 'PuxaVagas',
    icon: markRaw(Search),
    url: 'https://vagas.docanto.net',
    tech: ['Vue 3', 'Vite', 'Tailwind', 'Supabase'],
    desc:
      locale.value === 'pt'
        ? 'Dashboard em tempo real que agrega oportunidades de emprego Front-end com filtros avançados de tecnologia e senioridade.'
        : 'Real-time dashboard aggregating Front-end job opportunities with advanced tech stack and seniority filters.',
  },
  {
    id: 2,
    name: 'WeatherTrip',
    icon: markRaw(CloudSun),
    url: 'https://rota.docanto.net',
    tech: ['JavaScript', 'Leaflet.js', 'Weather API'],
    desc:
      locale.value === 'pt'
        ? 'Ferramenta de planejamento de viagens que exibe a previsão do tempo ao longo da rota em um mapa interativo.'
        : 'Trip planning tool that displays weather forecasts along the route on an interactive map.',
  },
  {
    id: 3,
    name: 'Planning Poker',
    icon: markRaw(Users),
    url: 'https://poker.docanto.net',
    tech: ['Vue 3', 'Vite', 'Tailwind', 'WebSocket'],
    desc:
      locale.value === 'pt'
        ? 'Planning Poker em tempo real para times ágeis. Crie uma sala, compartilhe o link e vote com seu time.'
        : 'Real-time Planning Poker for agile teams. Create a room, share the link, and vote with your team.',
  },
])

// Clientes citados no resumo e nas experiências do próprio site (inclui os feitos via agência).
// Logos ficam em public/img/clients/<slug>.png. Com logo false aparece só o nome, sem imagem quebrada.
// Links só onde já existem no site.
const clientNames = [
  'TV Globo',
  'TIVIT',
  'Ricoh Brasil',
  'CIBC Capital Markets',
  'Teneo',
  'WisdomTree',
  'Windsor Hotéis',
  'FINK',
  'Brasas',
  'Takoda Data Centers',
  'Food Banks Canada',
  'HarperCollins',
  'Essilor',
  'Elite Musical',
  'Airstart',
  'Boys Arnold',
  'CEI Itaipu',
  'Nexocs',
  'Raphanet',
  'Persona',
  'Nibo',
  'Multiterminais',
  'Zanna Sound',
]
const clientUrls = {
  'CIBC Capital Markets': 'https://wtsiegelindex.cibccm.com/',
  Teneo: 'https://www.teneo.com',
}
const slugify = (name) =>
  name
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-|-$/g, '')

const corporateClients = computed(() =>
  clientNames.map((name, i) => ({
    id: i + 1,
    name,
    slug: slugify(name),
    logo: false,
    url: clientUrls[name],
  }))
)
</script>
