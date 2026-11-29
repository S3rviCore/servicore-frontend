<script setup>
import { getUser } from '@/composables/useAuth';
import api from '@/services/api';
import { computed, onMounted, reactive, ref, watch } from 'vue';

const user = getUser();
const customers = ref([]);
const countries = ref([]);
const departaments = ref([]);
const municipalities = ref([]);
const loadingDepartaments = ref(false);
const loadingMunicipalities = ref(false);
const isLoading = ref(false);
const isSaving = ref(false);
const errorMessage = ref('');
const formError = ref('');
const editingId = ref(null);
const search = ref('');
const statusFilter = ref('');
const countryFilter = ref('');
const form = reactive({
  name: '',
  lastName: '',
  phone: '',
  email: '',
  countryId: '',
  departamentId: '',
  municipalityId: '',
  address: '',
  status: true,
});

const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

const isEditing = computed(() => editingId.value !== null && editingId.value !== undefined);
const hasCustomers = computed(() => customers.value.length > 0);
const hasFilters = computed(
  () => search.value.trim() !== '' || statusFilter.value !== '' || countryFilter.value !== ''
);

function normalize(text) {
  return String(text ?? '')
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '');
}

function fullName(item) {
  return `${item.customerName ?? ''} ${item.customerLastName ?? ''}`.trim();
}

const filteredCustomers = computed(() => {
  const term = normalize(search.value.trim());

  return customers.value.filter((item) => {
    const matchesStatus =
      !statusFilter.value ||
      (statusFilter.value === 'active' && item.status) ||
      (statusFilter.value === 'inactive' && !item.status);

    const matchesCountry = !countryFilter.value || item.country === countryFilter.value;

    const matchesSearch =
      !term ||
      normalize(fullName(item)).includes(term) ||
      normalize(item.email).includes(term) ||
      normalize(item.phone).includes(term) ||
      normalize(item.address).includes(term) ||
      String(item.customerId).includes(term);

    return matchesStatus && matchesCountry && matchesSearch;
  });
});

function clearFilters() {
  search.value = '';
  statusFilter.value = '';
  countryFilter.value = '';
}

function resetForm() {
  form.name = '';
  form.lastName = '';
  form.phone = '';
  form.email = '';
  form.countryId = '';
  form.departamentId = '';
  form.municipalityId = '';
  form.address = '';
  form.status = true;
  formError.value = '';
  editingId.value = null;
}


async function startEdit(item) {
  editingId.value = item.customerId;

  form.name = item.customerName ?? '';
  form.lastName = item.customerLastName ?? '';
  form.phone = item.phone ?? '';
  form.email = item.email ?? '';
  form.address = item.address ?? '';
  form.status = !!item.status;
  formError.value = '';

  // 1. Buscar y establecer el país
  const country = countries.value.find(
    (c) => c.name === item.country
  );

  form.countryId = country?.id ?? '';

  // 2. Cargar departamentos del país
  if (form.countryId) {
    await loadDepartaments(form.countryId);

    const departament = departaments.value.find(
      (d) => d.name === item.departament
    );

    form.departamentId = departament?.id ?? '';
  }

  if (form.departamentId) {
    await loadMunicipalities(form.departamentId);

    form.municipalityId = item.municipalityId ?? '';
  }
}


async function loadCountries() {
  try {
    const response = await api.get('/countries');
    countries.value = response.data;
  } catch (error) {
    countries.value = [];
    errorMessage.value = error.response?.data?.message || 'Error al cargar los países.';
    console.error('Error al cargar los países:', error);
  }
}

async function loadDepartaments(id) {
  loadingDepartaments.value = true;
  try {
    const response = await api.get(`/countries/${id}/departaments`);
    departaments.value = response.data;
  } catch (error) {
    departaments.value = [];
    formError.value = 'No se pudieron cargar los departamentos.';
    console.error('Error al cargar departamentos:', error);
  } finally {
    loadingDepartaments.value = false;
  }
}

async function loadMunicipalities(id) {

  loadingMunicipalities.value = true;
  try {
    const response = await api.get(`/departaments/${id}/municipalities`);
    municipalities.value = response.data;
  } catch (error) {
    municipalities.value = [];
    formError.value = 'No se pudieron cargar los municipios.';
    console.error('Error al cargar municipios:', error);
  } finally {
    loadingMunicipalities.value = false;
  }
}



watch(() => form.countryId, (value) => {
  form.departamentId = '';
  form.municipalityId = '';
  departaments.value = [];
  municipalities.value = [];
  if (value) loadDepartaments(value);
});

watch(() => form.departamentId, (value) => {
  form.municipalityId = '';
  municipalities.value = [];
  if (value) loadMunicipalities(value);
});

async function loadCustomers() {
  isLoading.value = true;
  errorMessage.value = '';

  try {
    const response = await api.get(`/customers/${user.companyId}`);
    customers.value = response.data;
  } catch (error) {
    customers.value = [];
    errorMessage.value = error.response?.data?.message || 'Error al cargar los clientes.';
    console.error('Error al cargar los clientes:', error);
  } finally {
    isLoading.value = false;
  }
}

function buildPayload() {
  return {
    companyId: user.companyId,
    name: form.name.trim(),
    lastName: form.lastName.trim(),
    phone: form.phone.trim(),
    email: form.email.trim().toLowerCase(),
    countryId: form.countryId,
    departamentId: form.departamentId || null,
    municipalityId: form.municipalityId || null,
    address: form.address.trim(),
    status: form.status,
  };
}

async function saveCustomer() {
  formError.value = '';

  if (!form.name.trim()) {
    formError.value = 'El nombre del cliente es requerido.';
    return;
  }

  if (!form.lastName.trim()) {
    formError.value = 'El apellido del cliente es requerido.';
    return;
  }

  if (!form.email.trim() || !emailPattern.test(form.email.trim())) {
    formError.value = 'Ingresa un correo válido.';
    return;
  }

  if (!form.countryId) {
    formError.value = 'Selecciona un país.';
    return;
  }

  if (!form.address.trim()) {
    formError.value = 'La dirección es requerida.';
    return;
  }

  isSaving.value = true;

  try {
    if (isEditing.value) {
      await api.put(`/customers/${editingId.value}`, buildPayload());
    } else {
      await api.post('/customers', buildPayload());
    }

    resetForm();
    await loadCustomers();
  } catch (error) {
    const data = error.response?.data;
    formError.value = data?.errors
      ? Object.values(data.errors)[0]
      : data?.message || 'No se pudo guardar el cliente.';
    console.error('Error al guardar el cliente:', error);
  } finally {
    isSaving.value = false;
  }
}

onMounted(() => {
  loadCountries();
  loadCustomers();
});

const inputClass =
  'w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100';
const selectClass =
  'w-full appearance-none rounded-xl border border-slate-200 bg-white py-3 pl-4 pr-10 text-sm outline-none transition hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100 disabled:text-slate-400';
</script>

<template>
  <div class="grid items-start gap-6 xl:grid-cols-[24rem_1fr]">
    <section class="rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
      <p class="mb-1 text-xs font-extrabold tracking-[0.2em] text-blue-600">
        {{ isEditing ? 'EDITAR CLIENTE' : 'NUEVO CLIENTE' }}
      </p>
      <h2 class="text-xl font-extrabold tracking-tight text-slate-900">
        {{ isEditing ? 'Editar cliente' : 'Agregar cliente' }}
      </h2>
      <p class="mt-1 text-sm text-slate-500">
        {{ isEditing ? 'Actualiza los datos del cliente seleccionado.' : 'Registra un cliente de tu empresa.' }}
      </p>

      <form class="mt-6 space-y-5" novalidate @submit.prevent="saveCustomer">
        <div class="grid gap-5 sm:grid-cols-2 xl:grid-cols-1 2xl:grid-cols-2">
          <div>
            <label for="customerName" class="mb-2 block text-sm font-semibold text-slate-700">Nombre</label>
            <input id="customerName" v-model="form.name" type="text" maxlength="255" placeholder="María" :disabled="isSaving" :class="inputClass" />
          </div>
          <div>
            <label for="customerLastName" class="mb-2 block text-sm font-semibold text-slate-700">Apellido</label>
            <input id="customerLastName" v-model="form.lastName" type="text" maxlength="255" placeholder="López" :disabled="isSaving" :class="inputClass" />
          </div>
        </div>

        <div>
          <label for="customerEmail" class="mb-2 block text-sm font-semibold text-slate-700">Correo electrónico</label>
          <input id="customerEmail" v-model="form.email" type="email" inputmode="email" autocapitalize="none" spellcheck="false" maxlength="255" placeholder="cliente@correo.com" :disabled="isSaving" :class="inputClass" />
        </div>

        <div>
          <div class="mb-2 flex items-center justify-between gap-3">
            <label for="customerPhone" class="text-sm font-semibold text-slate-700">Teléfono</label>
            <span class="text-xs font-medium text-slate-400">Opcional</span>
          </div>
          <input id="customerPhone" v-model="form.phone" type="tel" inputmode="tel" maxlength="16" placeholder="8888 8888" :disabled="isSaving" :class="inputClass" />
        </div>

        <fieldset class="space-y-5">
          <legend class="mb-3 flex items-center gap-2 text-sm font-bold text-slate-900">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" class="h-[18px] w-[18px] text-blue-600" aria-hidden="true"><path d="M12 21s7-6.2 7-11.5A7 7 0 0 0 5 9.5C5 14.8 12 21 12 21Z"/><circle cx="12" cy="9.5" r="2.5"/></svg>
            Ubicación
          </legend>

          <div>
            <label for="customerCountry" class="mb-2 block text-sm font-semibold text-slate-700">País</label>
            <div class="relative">
              <select id="customerCountry" v-model="form.countryId" :disabled="isSaving" :class="[selectClass, form.countryId ? 'text-slate-900' : 'text-slate-400']">
                <option value="" disabled>Selecciona un país</option>
                <option v-for="country in countries" :key="country.id" :value="country.id" class="text-slate-900">{{ country.name }}</option>
              </select>
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute right-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
            </div>
          </div>

          <div class="grid gap-5 sm:grid-cols-2 xl:grid-cols-1 2xl:grid-cols-2">
            <div>
              <label for="customerDepartament" class="mb-2 block text-sm font-semibold text-slate-700">Departamento</label>
              <div class="relative">
                <select id="customerDepartament" v-model="form.departamentId" :disabled="isSaving || !form.countryId || loadingDepartaments" :class="[selectClass, form.departamentId ? 'text-slate-900' : 'text-slate-400']">
                  <option value="" disabled>{{ loadingDepartaments ? 'Cargando...' : 'Selecciona' }}</option>
                  <option v-for="item in departaments" :key="item.id" :value="item.id" class="text-slate-900">{{ item.name }}</option>
                </select>
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute right-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
              </div>
              <p v-if="!form.countryId" class="mt-1.5 text-xs text-slate-400">Elige primero un país.</p>
            </div>

            <div>
              <label for="customerMunicipality" class="mb-2 block text-sm font-semibold text-slate-700">Municipio</label>
              <div class="relative">
                <select id="customerMunicipality" v-model="form.municipalityId" :disabled="isSaving || !form.departamentId || loadingMunicipalities" :class="[selectClass, form.municipalityId ? 'text-slate-900' : 'text-slate-400']">
                  <option value="" disabled>{{ loadingMunicipalities ? 'Cargando...' : 'Selecciona' }}</option>
                  <option v-for="item in municipalities" :key="item.id" :value="item.id" class="text-slate-900">{{ item.name }}</option>
                </select>
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute right-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
              </div>
              <p v-if="!form.departamentId" class="mt-1.5 text-xs text-slate-400">Elige primero un departamento.</p>
            </div>
          </div>

          <div>
            <div class="mb-2 flex items-center justify-between gap-3">
              <label for="customerAddress" class="text-sm font-semibold text-slate-700">Dirección</label>
              <span class="text-xs font-medium text-slate-400">{{ form.address.length }}/255</span>
            </div>
            <textarea id="customerAddress" v-model="form.address" rows="2" maxlength="255" placeholder="Barrio, calle y referencias" :disabled="isSaving" class="w-full resize-none rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100"></textarea>
          </div>
        </fieldset>

        <fieldset>
          <legend class="mb-2 block text-sm font-semibold text-slate-700">Estado</legend>
          <div class="grid grid-cols-2 gap-2 rounded-xl bg-slate-100 p-1">
            <label class="cursor-pointer rounded-lg px-3 py-2 text-center text-sm font-semibold transition focus-within:ring-2 focus-within:ring-blue-500" :class="form.status ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-500 hover:text-slate-700'">
              <input v-model="form.status" type="radio" name="customerStatus" :value="true" class="sr-only" :disabled="isSaving" />
              Activo
            </label>
            <label class="cursor-pointer rounded-lg px-3 py-2 text-center text-sm font-semibold transition focus-within:ring-2 focus-within:ring-blue-500" :class="!form.status ? 'bg-white text-slate-700 shadow-sm' : 'text-slate-500 hover:text-slate-700'">
              <input v-model="form.status" type="radio" name="customerStatus" :value="false" class="sr-only" :disabled="isSaving" />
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
            {{ isSaving ? 'Guardando...' : isEditing ? 'Guardar cambios' : 'Guardar cliente' }}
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
        <h2 class="text-lg font-bold text-slate-900">Clientes de la empresa</h2>
        <p class="text-sm text-slate-500">Administra los clientes que atiende tu empresa.</p>
      </div>

      <div class="flex flex-col gap-3 border-b border-slate-200 bg-slate-50/60 px-6 py-4 lg:flex-row lg:items-center">
        <div class="relative flex-1">
          <label for="customerSearch" class="sr-only">Buscar clientes</label>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute left-4 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
          <input
            id="customerSearch"
            v-model="search"
            type="search"
            autocomplete="off"
            placeholder="Buscar por nombre, correo, teléfono o dirección..."
            class="w-full rounded-xl border border-slate-200 bg-white py-2.5 pl-11 pr-4 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10"
          />
        </div>

        <div class="relative lg:w-44">
          <label for="customerCountryFilter" class="sr-only">Filtrar por país</label>
          <select id="customerCountryFilter" v-model="countryFilter" :class="[selectClass, 'py-2.5', countryFilter ? 'text-slate-900' : 'text-slate-500']">
            <option value="">Todos los países</option>
            <option v-for="country in countries" :key="country.id" :value="country.name" class="text-slate-900">{{ country.name }}</option>
          </select>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute right-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
        </div>

        <div class="relative lg:w-44">
          <label for="customerStatusFilter" class="sr-only">Filtrar por estado</label>
          <select id="customerStatusFilter" v-model="statusFilter" :class="[selectClass, 'py-2.5', statusFilter ? 'text-slate-900' : 'text-slate-500']">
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
        Cargando clientes...
      </div>

      <div v-else-if="errorMessage" class="px-6 py-10" role="alert">
        <div class="flex items-center justify-between gap-4 rounded-xl border border-red-200 bg-red-50 px-5 py-4 text-sm font-medium text-red-700">
          <p>{{ errorMessage }}</p>
          <button type="button" class="shrink-0 font-bold underline hover:text-red-900" @click="loadCustomers">
            Reintentar
          </button>
        </div>
      </div>

      <div v-else-if="!hasCustomers" class="px-6 py-16 text-center">
        <p class="text-base font-semibold text-slate-700">Esta empresa todavía no tiene clientes</p>
        <p class="mt-1 text-sm text-slate-500">Registra el primero con el formulario.</p>
      </div>

      <div v-else-if="filteredCustomers.length === 0" class="px-6 py-16 text-center">
        <p class="text-base font-semibold text-slate-700">No se encontraron clientes</p>
        <p class="mt-1 text-sm text-slate-500">Prueba con otra búsqueda o cambia los filtros.</p>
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
                <th scope="col" class="px-6 py-3">Cliente</th>
                <th scope="col" class="px-6 py-3">Teléfono</th>
                <th scope="col" class="px-6 py-3">Ubicación</th>
                <th scope="col" class="px-6 py-3">Estado</th>
                <th scope="col" class="px-6 py-3 text-right">Acciones</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr
                v-for="item in filteredCustomers"
                :key="item.customerId"
                class="hover:bg-slate-50"
                :class="{ 'bg-blue-50/60': item.customerId === editingId }"
              >
                <td class="px-6 py-4 text-slate-600">{{ item.customerId }}</td>
                <td class="px-6 py-4">
                  <p class="font-medium text-slate-900">{{ fullName(item) }}</p>
                  <p class="text-xs text-slate-500">{{ item.email }}</p>
                </td>
                <td class="px-6 py-4 text-slate-600">{{ item.phone || '—' }}</td>
                <td class="px-6 py-4">
                  <p class="text-slate-900">{{ item.country || '—' }}</p>
                  <p v-if="item.address" class="max-w-[14rem] truncate text-xs text-slate-500">{{ item.address }}</p>
                </td>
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
                    :aria-label="`Editar al cliente ${fullName(item)}`"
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
          Mostrando {{ filteredCustomers.length }} de {{ customers.length }} {{ customers.length === 1 ? 'cliente' : 'clientes' }}
        </p>
      </div>
    </section>
  </div>
</template>
