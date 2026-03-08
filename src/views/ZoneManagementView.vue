<script setup>
import { computed, ref } from 'vue'
import Fuse from 'fuse.js'
import {
  ArrowsRightLeftIcon,
  ChevronDownIcon,
  PlusIcon,
  TruckIcon,
  UserIcon,
} from '@heroicons/vue/24/solid'
import SearchInput from '@/components/SearchInput.vue'

const zones = ref([
  {
    id: 1,
    name: 'Edificio A',
    description: 'Área administrativa principal',
    type: 'pedestrian',
    roles: ['Administrador', 'Directivo'],
    enabled: true,
  },
  {
    id: 2,
    name: 'Edificio B',
    description: 'Departamento de operaciones',
    type: 'mixed',
    roles: ['Administrador', 'Empleado', 'Auxiliar'],
    enabled: true,
  },
  {
    id: 3,
    name: 'Edificio C',
    description: 'Centro de desarrollo tecnológico',
    type: 'pedestrian',
    roles: ['Administrador', 'Empleado'],
    enabled: true,
  },
  {
    id: 4,
    name: 'Edificio D',
    description: 'Área de recursos humanos',
    type: 'pedestrian',
    roles: ['Administrador'],
    enabled: false,
  },
  {
    id: 5,
    name: 'Estacionamiento Norte',
    description: 'Zona de estacionamiento vehicular norte',
    type: 'vehicular',
    roles: ['Administrador', 'Directivo', 'Empleado'],
    enabled: true,
  },
  {
    id: 6,
    name: 'Estacionamiento Sur',
    description: 'Zona de estacionamiento vehicular sur',
    type: 'vehicular',
    roles: ['Visitante', 'Empleado'],
    enabled: true,
  },
])

const typeLabels = {
  pedestrian: 'Peatonal',
  vehicular: 'Vehicular',
  mixed: 'Mixta',
}

const typeClasses = {
  pedestrian: 'bg-green-100 text-green-700',
  vehicular: 'bg-orange-100 text-orange-700',
  mixed: 'bg-purple-100 text-purple-700',
}

const typeIcons = {
  pedestrian: UserIcon,
  vehicular: TruckIcon,
  mixed: ArrowsRightLeftIcon,
}

const search = ref('')
const activeTypeFilter = ref('all')
const activeRoleFilter = ref('all')
const activeStatusFilter = ref(null) // null = all | 'active' | 'inactive'
const openDropdownId = ref(null)
const openFilterDropdown = ref(null) // null | 'type' | 'role'

const typeFilters = [
  { key: 'all', label: 'Todos' },
  { key: 'pedestrian', label: 'Peatonal' },
  { key: 'vehicular', label: 'Vehicular' },
  { key: 'mixed', label: 'Mixta' },
]

const fuse = new Fuse(zones.value, { keys: ['name', 'description'], threshold: 0.4 })

const allRoles = computed(() => {
  const roles = new Set()
  zones.value.forEach((z) => z.roles.forEach((r) => roles.add(r)))
  return Array.from(roles).sort()
})

const filteredZones = computed(() => {
  const cleanSearch = search.value.trim()
  let results = cleanSearch.length > 0 ? fuse.search(cleanSearch).map((r) => r.item) : zones.value

  if (activeTypeFilter.value !== 'all') {
    results = results.filter((z) => z.type === activeTypeFilter.value)
  }
  if (activeRoleFilter.value !== 'all') {
    results = results.filter((z) => z.roles.includes(activeRoleFilter.value))
  }
  if (activeStatusFilter.value !== null) {
    results = results.filter((z) => z.enabled === (activeStatusFilter.value === 'active'))
  }

  return results
})

const activeZones = computed(() => zones.value.filter((z) => z.enabled).length)
const inactiveZones = computed(() => zones.value.filter((z) => !z.enabled).length)

function setStatus(zone, enabled) {
  zone.enabled = enabled
  openDropdownId.value = null
}
</script>

<template>
  <div class="flex flex-col gap-6 size-full">
    <!-- Main content card -->
    <div class="bg-white shadow-sm rounded-4xl overflow-hidden">
      <!-- Filter bar -->
      <div class="px-6 pt-4 pb-3 border-b border-gray-100 flex flex-col gap-3">
        <!-- Row 1: search + add button -->
        <div class="flex items-center gap-3">
          <search-input v-model="search" placeholder="Buscar zona..." class="flex-1" />
          <div class="flex flex-row items-center gap-2">
            <!-- Tipo dropdown -->
            <div class="relative" @click.stop>
              <button
                class="inline-flex items-center gap-1.5 px-3 py-1.5 text-sm font-medium rounded-full border transition-colors"
                :class="
                  activeTypeFilter !== 'all'
                    ? 'border-brand-secondary bg-brand-secondary/5 text-brand-secondary'
                    : 'border-gray-200 text-gray-600 hover:bg-gray-100'
                "
                @click="openFilterDropdown = openFilterDropdown === 'type' ? null : 'type'"
              >
                Tipo<span v-if="activeTypeFilter !== 'all'"
                  >: {{ typeLabels[activeTypeFilter] }}</span
                >
                <chevron-down-icon class="size-3.5" />
              </button>
              <div
                v-if="openFilterDropdown === 'type'"
                class="absolute left-0 top-full mt-1 z-10 bg-white rounded-xl shadow-lg border border-gray-100 py-1 min-w-36"
              >
                <button
                  v-for="filter in typeFilters"
                  :key="filter.key"
                  class="w-full text-left px-3 py-1.5 text-sm hover:bg-gray-50 flex items-center gap-2"
                  :class="
                    activeTypeFilter === filter.key
                      ? 'text-brand-secondary font-medium'
                      : 'text-gray-600'
                  "
                  @click="
                    () => {
                      activeTypeFilter = filter.key
                      openFilterDropdown = null
                    }
                  "
                >
                  <span
                    class="size-1.5 rounded-full"
                    :class="activeTypeFilter === filter.key ? 'bg-brand-secondary' : 'bg-gray-200'"
                  />
                  {{ filter.label }}
                </button>
              </div>
            </div>

            <!-- Rol dropdown -->
            <div class="relative" @click.stop>
              <button
                class="inline-flex items-center gap-1.5 px-3 py-1.5 text-sm font-medium rounded-full border transition-colors"
                :class="
                  activeRoleFilter !== 'all'
                    ? 'border-brand-secondary bg-brand-secondary/5 text-brand-secondary'
                    : 'border-gray-200 text-gray-600 hover:bg-gray-100'
                "
                @click="openFilterDropdown = openFilterDropdown === 'role' ? null : 'role'"
              >
                Rol<span v-if="activeRoleFilter !== 'all'">: {{ activeRoleFilter }}</span>
                <chevron-down-icon class="size-3.5" />
              </button>
              <div
                v-if="openFilterDropdown === 'role'"
                class="absolute left-0 top-full mt-1 z-10 bg-white rounded-xl shadow-lg border border-gray-100 py-1 min-w-44"
              >
                <button
                  class="w-full text-left px-3 py-1.5 text-sm hover:bg-gray-50 flex items-center gap-2"
                  :class="
                    activeRoleFilter === 'all'
                      ? 'text-brand-secondary font-medium'
                      : 'text-gray-600'
                  "
                  @click="
                    () => {
                      activeRoleFilter = 'all'
                      openFilterDropdown = null
                    }
                  "
                >
                  <span
                    class="size-1.5 rounded-full"
                    :class="activeRoleFilter === 'all' ? 'bg-brand-secondary' : 'bg-gray-200'"
                  />
                  Todos
                </button>
                <button
                  v-for="role in allRoles"
                  :key="role"
                  class="w-full text-left px-3 py-1.5 text-sm hover:bg-gray-50 flex items-center gap-2"
                  :class="
                    activeRoleFilter === role ? 'text-brand-secondary font-medium' : 'text-gray-600'
                  "
                  @click="
                    () => {
                      activeRoleFilter = role
                      openFilterDropdown = null
                    }
                  "
                >
                  <span
                    class="size-1.5 rounded-full"
                    :class="activeRoleFilter === role ? 'bg-brand-secondary' : 'bg-gray-200'"
                  />
                  {{ role }}
                </button>
              </div>
            </div>

            <!-- Estatus: Activo toggle -->
            <button
              class="inline-flex items-center gap-2 px-3 py-1.5 text-sm font-medium rounded-full border transition-colors"
              :class="
                activeStatusFilter === 'active'
                  ? 'border-green-300 bg-green-50 text-green-700'
                  : 'border-gray-200 text-gray-500 hover:bg-gray-100'
              "
              @click="activeStatusFilter = activeStatusFilter === 'active' ? null : 'active'"
            >
              <span class="size-1.5 rounded-full bg-green-500" />
              Activo
              <span class="text-xs font-bold tabular-nums">{{ activeZones }}</span>
            </button>

            <!-- Estatus: Inactivo toggle -->
            <button
              class="inline-flex items-center gap-2 px-3 py-1.5 text-sm font-medium rounded-full border transition-colors"
              :class="
                activeStatusFilter === 'inactive'
                  ? 'border-gray-400 bg-gray-100 text-gray-700'
                  : 'border-gray-200 text-gray-500 hover:bg-gray-100'
              "
              @click="activeStatusFilter = activeStatusFilter === 'inactive' ? null : 'inactive'"
            >
              <span class="size-1.5 rounded-full bg-gray-400" />
              Inactivo
              <span class="text-xs font-bold tabular-nums">{{ inactiveZones }}</span>
            </button>
          </div>
          <button
            class="flex items-center gap-2 bg-brand-secondary hover:bg-brand-secondary-hover text-white text-sm font-medium px-4 py-2 rounded-4xl transition-colors shrink-0"
          >
            <plus-icon class="size-4" />
            Agregar Zona
          </button>
        </div>
      </div>

      <!-- Data grid -->
      <div class="min-h-0 overflow-auto">
        <!-- Header row -->
        <div class="grid grid-cols-[38%_15%_32%_15%] bg-brand-primary-700 py-5">
          <div class="px-6 text-xs font-semibold text-white uppercase tracking-wider">
            Zona
          </div>
          <div class="px-6 text-xs font-semibold text-white uppercase tracking-wider">
            Tipo
          </div>
          <div class="px-6 text-xs font-semibold text-white uppercase tracking-wider">
            Roles con Acceso
          </div>
          <div class="px-6 text-xs font-semibold text-white uppercase tracking-wider">
            Estatus
          </div>
        </div>

        <!-- Data rows -->
        <div
          v-for="zone in filteredZones"
          :key="zone.id"
          class="grid grid-cols-[38%_15%_32%_15%] border-b border-gray-100 hover:bg-gray-50 transition-colors cursor-pointer items-center"
        >
          <!-- Zone name + description -->
          <div class="px-6 py-4">
            <p class="text-sm font-medium text-gray-900">{{ zone.name }}</p>
            <p class="text-xs text-gray-400 mt-0.5">{{ zone.description }}</p>
          </div>

          <!-- Type badge -->
          <div class="px-6 py-4">
            <span
              class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium"
              :class="typeClasses[zone.type]"
            >
              <component :is="typeIcons[zone.type]" class="size-3" />
              {{ typeLabels[zone.type] }}
            </span>
          </div>

          <!-- Role badges (max 2 + overflow pill) -->
          <div class="px-6 py-4">
            <div class="flex flex-wrap gap-1.5">
              <span
                v-for="role in zone.roles.slice(0, 2)"
                :key="role"
                class="inline-block px-2 py-0.5 rounded-full text-xs font-medium bg-blue-50 text-blue-600"
              >
                {{ role }}
              </span>
              <button
                v-if="zone.roles.length > 2"
                class="inline-block px-2 py-0.5 rounded-full text-xs font-medium bg-gray-100 text-gray-500 hover:bg-gray-200 transition-colors cursor-pointer"
              >
                +{{ zone.roles.length - 2 }} más
              </button>
            </div>
          </div>

          <!-- Status pill with dropdown -->
          <div class="px-6 py-4 w-full" @click.stop>
            <div class="relative inline-block w-full">
              <button
                class="inline-flex justify-between items-center px-3 py-1 rounded-full text-xs font-medium transition-colors w-full min-w-fit"
                :class="zone.enabled ? 'bg-green-100 text-green-700' : 'bg-gray-100 text-gray-500'"
                @click="openDropdownId = openDropdownId === zone.id ? null : zone.id"
              >
                <span
                  class="size-1.5 rounded-full shrink-0"
                  :class="zone.enabled ? 'bg-green-500' : 'bg-gray-400'"
                />
                {{ zone.enabled ? 'Activo' : 'Inactivo' }}
                <chevron-down-icon class="size-3 shrink-0" />
              </button>
              <div
                v-if="openDropdownId === zone.id"
                class="absolute left-0 top-full mt-1 z-10 bg-white rounded-xl shadow-lg border border-gray-100 py-1 min-w-28"
              >
                <button
                  class="w-full text-left px-3 py-1.5 text-xs font-medium text-green-700 hover:bg-green-50 flex items-center gap-2"
                  @click="setStatus(zone, true)"
                >
                  <span class="size-1.5 rounded-full bg-green-500" /> Activo
                </button>
                <button
                  class="w-full text-left px-3 py-1.5 text-xs font-medium text-gray-500 hover:bg-gray-50 flex items-center gap-2"
                  @click="setStatus(zone, false)"
                >
                  <span class="size-1.5 rounded-full bg-gray-400" /> Inactivo
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Empty state -->
        <div v-if="filteredZones.length === 0" class="px-6 py-12 text-center text-sm text-gray-400">
          No se encontraron zonas
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
