<script setup>
import { getUser } from '@/composables/useAuth';
import api from '@/services/api';
import { computed, onMounted, reactive, ref } from 'vue';

const user = getUser();
const services = ref([]);
const isLoading = ref(false);
const isSaving = ref(false);
const errorMessage = ref('');
const formError = ref('');
const editingId = ref(null);
const search = ref('');
const statusFilter = ref('');
const form = reactive({
  name: '',
  description: '',
  basePrice: '',
  estimatedTimeMinutes: '',
  status: true,
});

const isEditing = computed(() => editingId.value !== null && editingId.value !== undefined);
const hasServices = computed(() => services.value.length > 0);
const hasFilters = computed(() => search.value.trim() !== '' || statusFilter.value !== '');

function normalize(text) {
  return String(text ?? '')
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '');
}

function formatPrice(value) {
  const number = Number(value);
  if (value === null || value === undefined || Number.isNaN(number)) return '—';
  return number.toLocaleString('es-NI', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
}

function formatTime(minutes) {
  const total = Number(minutes);
  if (!total || Number.isNaN(total)) return '—';
  const hours = Math.floor(total / 60);
  const rest = total % 60;
  if (hours === 0) return `${rest} min`;
  return rest === 0 ? `${hours} h` : `${hours} h ${rest} min`;
}

const filteredServices = computed(() => {
  const term = normalize(search.value.trim());

  return services.value.filter((item) => {
    const matchesStatus =
      !statusFilter.value ||
      (statusFilter.value === 'active' && item.status) ||
      (statusFilter.value === 'inactive' && !item.status);

    const matchesSearch =
      !term ||
      normalize(item.serviceName).includes(term) ||
      normalize(item.serviceDescription).includes(term) ||
      String(item.serviceId).includes(term);

    return matchesStatus && matchesSearch;
  });
});

function clearFilters() {
  search.value = '';
  statusFilter.value = '';
}

function resetForm() {
  form.name = '';
  form.description = '';
  form.basePrice = '';
  form.estimatedTimeMinutes = '';
  form.status = true;
  formError.value = '';
  editingId.value = null;
}

function startEdit(item) {
  editingId.value = item.serviceId;
  form.name = item.serviceName ?? '';
  form.description = item.serviceDescription ?? '';
  form.basePrice = item.basePrice ?? '';
  form.estimatedTimeMinutes = item.estimatedTimeMinutes ?? '';
  form.status = !!item.status;
  formError.value = '';
}

function buildPayload() {
  return {
    companyId: user.companyId,
    name: form.name.trim(),
    description: form.description.trim(),
    basePrice: Number(form.basePrice),
    estimatedTimeMinutes: Number(form.estimatedTimeMinutes),
    status: form.status,
  };
}

async function loadServices() {
  isLoading.value = true;
  errorMessage.value = '';

  try {
    const response = await api.get(`/services/${user.companyId}`);
    services.value = response.data;
  } catch (error) {
    services.value = [];
    errorMessage.value = error.response?.data?.message || 'Error al cargar los servicios.';
    console.error('Error al cargar los servicios:', error);
  } finally {
    isLoading.value = false;
  }
}

async function saveService() {
  formError.value = '';

  if (!form.name.trim()) {
    formError.value = 'El nombre del servicio es requerido.';
    return;
  }

  if (!form.description.trim()) {
    formError.value = 'La descripción del servicio es requerida.';
    return;
  }

  if (form.basePrice === '' || Number.isNaN(Number(form.basePrice)) || Number(form.basePrice) <= 0) {
    formError.value = 'Ingresa un precio base mayor a 0.';
    return;
  }

  const minutes = Number(form.estimatedTimeMinutes);
  if (form.estimatedTimeMinutes === '' || !Number.isInteger(minutes) || minutes <= 0) {
    formError.value = 'Ingresa un tiempo estimado en minutos (número entero mayor a 0).';
    return;
  }

  isSaving.value = true;

  try {
    if (isEditing.value) {
      await api.put(`/services/${user.companyId}/${editingId.value}`, buildPayload());
    } else {
      await api.post('/services', buildPayload());
    }

    resetForm();
    await loadServices();
  } catch (error) {
    const data = error.response?.data;
    formError.value = data?.errors
      ? Object.values(data.errors)[0]
      : data?.message || 'No se pudo guardar el servicio.';
    console.error('Error al guardar el servicio:', error);
  } finally {
    isSaving.value = false;
  }
}

onMounted(loadServices);
</script>

<template>
  <div class="grid items-start gap-6 lg:grid-cols-[22rem_1fr]">
    <section class="rounded-3xl border border-slate-200 bg-white p-6 shadow-sm lg:sticky lg:top-24">
      <p class="mb-1 text-xs font-extrabold tracking-[0.2em] text-blue-600">
        {{ isEditing ? 'EDITAR SERVICIO' : 'NUEVO SERVICIO' }}
      </p>
      <h2 class="text-xl font-extrabold tracking-tight text-slate-900">
        {{ isEditing ? 'Editar servicio' : 'Agregar servicio' }}
      </h2>
      <p class="mt-1 text-sm text-slate-500">
        {{ isEditing ? 'Actualiza los datos del servicio seleccionado.' : 'Registra un servicio que ofrece tu empresa.' }}
      </p>

      <form class="mt-6 space-y-5" novalidate @submit.prevent="saveService">
        <div>
          <label for="serviceName" class="mb-2 block text-sm font-semibold text-slate-700">Nombre</label>
          <input
            id="serviceName"
            v-model="form.name"
            type="text"
            maxlength="255"
            placeholder="Mantenimiento de aire acondicionado"
            :disabled="isSaving"
            class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100"
          />
        </div>

        <div>
          <div class="mb-2 flex items-center justify-between gap-3">
            <label for="serviceDescription" class="text-sm font-semibold text-slate-700">Descripción</label>
            <span class="text-xs font-medium text-slate-400">{{ form.description.length }}/255</span>
          </div>
          <textarea
            id="serviceDescription"
            v-model="form.description"
            rows="3"
            maxlength="255"
            placeholder="Limpieza y revisión general del equipo"
            :disabled="isSaving"
            class="w-full resize-none rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100"
          ></textarea>
        </div>

        <div class="grid gap-5 sm:grid-cols-2 lg:grid-cols-1 xl:grid-cols-2">
          <div>
            <label for="servicePrice" class="mb-2 block text-sm font-semibold text-slate-700">Precio base</label>
            <input
              id="servicePrice"
              v-model="form.basePrice"
              type="number"
              inputmode="decimal"
              min="0"
              step="0.01"
              placeholder="0.00"
              :disabled="isSaving"
              class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100"
            />
          </div>

          <div>
            <label for="serviceTime" class="mb-2 block text-sm font-semibold text-slate-700">Tiempo (minutos)</label>
            <input
              id="serviceTime"
              v-model="form.estimatedTimeMinutes"
              type="number"
              inputmode="numeric"
              min="1"
              step="1"
              placeholder="60"
              :disabled="isSaving"
              class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100"
            />
          </div>
        </div>

        <fieldset>
          <legend class="mb-2 block text-sm font-semibold text-slate-700">Estado</legend>
          <div class="grid grid-cols-2 gap-2 rounded-xl bg-slate-100 p-1">
            <label
              class="cursor-pointer rounded-lg px-3 py-2 text-center text-sm font-semibold transition focus-within:ring-2 focus-within:ring-blue-500"
              :class="form.status ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
            >
              <input v-model="form.status" type="radio" name="serviceStatus" :value="true" class="sr-only" :disabled="isSaving" />
              Activo
            </label>
            <label
              class="cursor-pointer rounded-lg px-3 py-2 text-center text-sm font-semibold transition focus-within:ring-2 focus-within:ring-blue-500"
              :class="!form.status ? 'bg-white text-slate-700 shadow-sm' : 'text-slate-500 hover:text-slate-700'"
            >
              <input v-model="form.status" type="radio" name="serviceStatus" :value="false" class="sr-only" :disabled="isSaving" />
              Inactivo
            </label>
          </div>
        </fieldset>

        <p v-if="formError" role="alert" class="rounded-xl border border-red-200 bg-red-50 px-4 py-3 text-sm font-medium text-red-700">{{ formError }}</p>

        <div class="flex flex-col gap-3">
          <button
            type="submit"
            :disabled="isSaving"
            class="inline-flex items-center justify-center gap-2 rounded-xl bg-gradient-to-r from-blue-600 to-blue-700 px-5 py-3 text-sm font-semibold text-white shadow-lg shadow-blue-600/25 transition hover:-translate-y-0.5 hover:from-blue-700 hover:to-blue-800 focus:outline-none focus-visible:ring-4 focus-visible:ring-blue-500/30 disabled:cursor-not-allowed disabled:opacity-70 disabled:hover:translate-y-0 motion-reduce:transition-none motion-reduce:hover:translate-y-0"
          >
            <svg v-if="!isEditing && !isSaving" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" class="h-4 w-4" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
            {{ isSaving ? 'Guardando...' : isEditing ? 'Guardar cambios' : 'Guardar servicio' }}
          </button>

          <button
            v-if="isEditing"
            type="button"
            :disabled="isSaving"
            class="rounded-xl border border-slate-200 bg-white px-5 py-3 text-sm font-semibold text-slate-700 transition hover:border-slate-300 hover:bg-slate-50 focus:outline-none focus-visible:ring-4 focus-visible:ring-blue-500/20 disabled:cursor-not-allowed disabled:opacity-60"
            @click="resetForm"
          >
            Cancelar edición
          </button>
        </div>
      </form>
    </section>

    <section class="rounded-3xl border border-slate-200 bg-white shadow-sm">
      <div class="border-b border-slate-200 px-6 py-5">
        <h2 class="text-lg font-bold text-slate-900">Servicios de la empresa</h2>
        <p class="text-sm text-slate-500">Administra el catálogo de servicios que ofrece tu empresa.</p>
      </div>

      <div class="flex flex-col gap-3 border-b border-slate-200 bg-slate-50/60 px-6 py-4 md:flex-row md:items-center">
        <div class="relative flex-1">
          <label for="serviceSearch" class="sr-only">Buscar servicios</label>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute left-4 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
          <input
            id="serviceSearch"
            v-model="search"
            type="search"
            autocomplete="off"
            placeholder="Buscar por nombre o descripción..."
            class="w-full rounded-xl border border-slate-200 bg-white py-2.5 pl-11 pr-4 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10"
          />
        </div>

        <div class="relative md:w-56">
          <label for="serviceStatusFilter" class="sr-only">Filtrar por estado</label>
          <select
            id="serviceStatusFilter"
            v-model="statusFilter"
            class="w-full appearance-none rounded-xl border border-slate-200 bg-white py-2.5 pl-4 pr-10 text-sm outline-none transition hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10"
            :class="statusFilter ? 'text-slate-900' : 'text-slate-500'"
          >
            <option value="">Todos los estados</option>
            <option value="active" class="text-slate-900">Activos</option>
            <option value="inactive" class="text-slate-900">Inactivos</option>
          </select>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute right-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
        </div>

        <button
          v-if="hasFilters"
          type="button"
          class="rounded-xl px-3 py-2.5 text-sm font-semibold text-blue-600 transition hover:bg-blue-50 hover:text-blue-800 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
          @click="clearFilters"
        >
          Limpiar filtros
        </button>
      </div>

      <div v-if="isLoading" class="px-6 py-16 text-center text-sm text-slate-500" role="status">
        Cargando servicios...
      </div>

      <div v-else-if="errorMessage" class="px-6 py-10" role="alert">
        <div class="flex items-center justify-between gap-4 rounded-xl border border-red-200 bg-red-50 px-5 py-4 text-sm font-medium text-red-700">
          <p>{{ errorMessage }}</p>
          <button type="button" class="shrink-0 font-bold underline hover:text-red-900" @click="loadServices">
            Reintentar
          </button>
        </div>
      </div>

      <div v-else-if="!hasServices" class="px-6 py-16 text-center">
        <p class="text-base font-semibold text-slate-700">Esta empresa todavía no tiene servicios</p>
        <p class="mt-1 text-sm text-slate-500">Registra el primero con el formulario.</p>
      </div>

      <div v-else-if="filteredServices.length === 0" class="px-6 py-16 text-center">
        <p class="text-base font-semibold text-slate-700">No se encontraron servicios</p>
        <p class="mt-1 text-sm text-slate-500">Prueba con otra búsqueda o cambia el filtro.</p>
        <button
          type="button"
          class="mt-4 rounded-xl border border-slate-200 bg-white px-4 py-2 text-sm font-semibold text-slate-700 transition hover:bg-slate-50 focus:outline-none focus-visible:ring-4 focus-visible:ring-blue-500/20"
          @click="clearFilters"
        >
          Limpiar filtros
        </button>
      </div>

      <div v-else>
        <div class="overflow-x-auto">
          <table class="w-full text-left text-sm">
            <thead class="bg-slate-50 text-xs font-bold uppercase tracking-wider text-slate-500">
              <tr>
                <th scope="col" class="px-6 py-3">Id</th>
                <th scope="col" class="px-6 py-3">Servicio</th>
                <th scope="col" class="px-6 py-3">Precio base</th>
                <th scope="col" class="px-6 py-3">Tiempo</th>
                <th scope="col" class="px-6 py-3">Estado</th>
                <th scope="col" class="px-6 py-3 text-right">Acciones</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr
                v-for="item in filteredServices"
                :key="item.serviceId"
                class="hover:bg-slate-50"
                :class="{ 'bg-blue-50/60': item.serviceId === editingId }"
              >
                <td class="px-6 py-4 text-slate-600">{{ item.serviceId }}</td>
                <td class="px-6 py-4">
                  <p class="font-medium text-slate-900">{{ item.serviceName }}</p>
                  <p v-if="item.serviceDescription" class="max-w-xs truncate text-xs text-slate-500">{{ item.serviceDescription }}</p>
                </td>
                <td class="px-6 py-4 font-medium text-slate-900">{{ formatPrice(item.basePrice) }}</td>
                <td class="px-6 py-4 text-slate-600">{{ formatTime(item.estimatedTimeMinutes) }}</td>
                <td class="px-6 py-4">
                  <span
                    class="rounded-full px-3 py-1 text-xs font-semibold"
                    :class="item.status ? 'bg-emerald-50 text-emerald-700' : 'bg-slate-100 text-slate-600'"
                  >
                    {{ item.status ? 'Activo' : 'Inactivo' }}
                  </span>
                </td>
                <td class="px-6 py-4 text-right">
                  <button
                    type="button"
                    class="inline-flex items-center gap-1.5 rounded-lg border border-slate-200 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 transition hover:border-blue-200 hover:bg-blue-50 hover:text-blue-700 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
                    :aria-label="`Editar el servicio ${item.serviceName}`"
                    @click="startEdit(item)"
                  >
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" class="h-4 w-4" aria-hidden="true"><path d="M12 20h9M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>
                    Editar
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="border-t border-slate-100 px-6 py-3 text-xs text-slate-500" role="status">
          Mostrando {{ filteredServices.length }} de {{ services.length }} {{ services.length === 1 ? 'servicio' : 'servicios' }}
        </p>
      </div>
    </section>
  </div>
</template>
