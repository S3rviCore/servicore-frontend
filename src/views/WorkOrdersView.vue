<script setup>
import { getUser } from '@/composables/useAuth';
import api from '@/services/api';
import { computed, onMounted, onUnmounted, reactive, ref, watch } from 'vue';

const user = getUser();
const orders = ref([]);
const normalizedOrders = ref([]);
const customers = ref([]);
const services = ref([]);
const priorities = ref([]);
const statuses = ref([]);
const technicians = ref([]);
const users = ref([]);
const countries = ref([]);
const departaments = ref([]);
const municipalities = ref([]);

const isLoading = ref(false);
const isSaving = ref(false);
const loadError = ref('');
const formError = ref('');
const moveError = ref('');
const modalIsOpen = ref(false);
const editingId = ref(null);
const search = ref('');
const priorityFilter = ref('');
const draggingId = ref(null);
const overColumn = ref(null);
const movingId = ref(null);

const newCustomerMode = ref(false);
const isSavingCustomer = ref(false);
const customerError = ref('');
const loadingDepartaments = ref(false);
const loadingMunicipalities = ref(false);

const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

const technicianRoles = [
  { value: 'LEAD_TECHNICIAN', label: 'Técnico principal' },
  { value: 'ASSISTANT_TECHNICIAN', label: 'Técnico auxiliar' },
];

const roleLabel = (value) => technicianRoles.find((r) => r.value === value)?.label ?? value;

const form = reactive({
  customerId: '',
  serviceId: '',
  programmedDate: '',
  serviceAddress: '',
  problemDescription: '',
  priorityId: '',
  workOrderStatusId: '',
  technicians: [],
});

const newCustomer = reactive({
  name: '',
  lastName: '',
  email: '',
  phone: '',
  countryId: '',
  departamentId: '',
  municipalityId: '',
  address: '',
});

const columnStyles = [
  { dot: 'bg-slate-400', header: 'text-slate-700' },
  { dot: 'bg-blue-500', header: 'text-blue-700' },
  { dot: 'bg-amber-500', header: 'text-amber-700' },
  { dot: 'bg-emerald-500', header: 'text-emerald-700' },
  { dot: 'bg-red-400', header: 'text-red-700' },
  { dot: 'bg-indigo-500', header: 'text-indigo-700' },
];

const priorityStyles = [
  'bg-slate-100 text-slate-600',
  'bg-blue-50 text-blue-700',
  'bg-amber-50 text-amber-700',
  'bg-red-50 text-red-700',
];

const isEditing = computed(() => editingId.value !== null);
const hasFilters = computed(() => search.value.trim() !== '' || priorityFilter.value !== '');
const activeTechnicians = computed(() => technicians.value.filter((t) => t.status !== false));

function normalize(text) {
  return String(text ?? '')
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '');
}

function apiMessage(error, fallback) {
  const data = error.response?.data;
  return data?.errors ? Object.values(data.errors)[0] : data?.message || fallback;
}

function initials(name) {
  return String(name ?? '?')
    .split(/\s+/)
    .filter(Boolean)
    .slice(0, 2)
    .map((word) => word[0])
    .join('')
    .toUpperCase();
}

function formatDate(value) {
  if (!value) return '—';
  return new Date(value).toLocaleString('es-NI', {
    day: '2-digit',
    month: 'short',
    hour: '2-digit',
    minute: '2-digit',
  });
}

function customerFullName(c) {
  return `${c.customerName ?? c.name ?? ''} ${c.customerLastName ?? c.lastName ?? ''}`.trim();
}

function technicianName(t) {
  const direct = `${t.name ?? t.technicianName ?? ''} ${t.lastName ?? ''}`.trim();
  if (direct) return direct;
  const u = users.value.find((x) => x.id === t.userId);
  return u ? `${u.name} ${u.lastName}`.trim() : `Técnico #${t.id}`;
}

const customerOptions = computed(() =>
  customers.value.map((c) => ({ id: c.customerId ?? c.id, name: customerFullName(c), address: c.address }))
);

const serviceOptions = computed(() =>
  services.value.map((s) => ({ id: s.serviceId ?? s.id, name: s.serviceName ?? s.name }))
);

const technicianOptions = computed(() =>
  activeTechnicians.value.map((t) => ({ id: t.id, name: technicianName(t) }))
);

function priorityName(id) {
  return priorities.value.find((p) => p.id === id)?.name;
}

function priorityStyle(id) {
  const index = priorities.value.findIndex((p) => p.id === id);
  return priorityStyles[Math.min(Math.max(index, 0), priorityStyles.length - 1)];
}

function toOrder(raw) {
  const technicianList = (raw.technicians ?? []).map((t) => {
    const id = t.technicianId ?? t.id;
    return {
      id,
      name: t.technicianName ?? t.name ?? technicianOptions.value.find((o) => o.id === id)?.name ?? '?',
      role: t.technicianRole ?? t.role,
    };
  });

  const customerId = raw.customerId;
  const fullName = raw.customerName
    ? `${raw.customerName} ${raw.customerLastName ?? ''}`.trim()
    : customerOptions.value.find((c) => c.id === customerId)?.name ?? '—';

  return {
    id: raw.id ?? raw.workOrderId,
    customerId,
    serviceId: raw.serviceId,
    customerName: fullName,
    serviceName: raw.serviceName ?? serviceOptions.value.find((s) => s.id === raw.serviceId)?.name ?? '—',
    serviceAddress: raw.serviceAddress ?? '',
    problemDescription: raw.problemDescription ?? '',
    programmedDate: raw.programmedDate,
    priorityId: raw.priorityId ?? priorities.value.find((p) => p.name === raw.priorityName || p.name === raw.priority)?.id,
    statusId: raw.workOrderStatusId ?? raw.statusId ?? statuses.value.find((s) => s.name === raw.workOrderStatusName || s.name === raw.status)?.id,
    technicians: technicianList,
  };
}

const filteredOrders = computed(() => {
  const term = normalize(search.value.trim());

  return normalizedOrders.value.filter((order) => {
    const matchesPriority = !priorityFilter.value || order.priorityId === priorityFilter.value;
    const matchesSearch =
      !term ||
      String(order.id).includes(term) ||
      normalize(order.customerName).includes(term) ||
      normalize(order.serviceName).includes(term) ||
      normalize(order.serviceAddress).includes(term) ||
      normalize(order.problemDescription).includes(term);

    return matchesPriority && matchesSearch;
  });
});

const columns = computed(() =>
  statuses.value.map((status, index) => ({
    ...status,
    ...columnStyles[index % columnStyles.length],
    orders: filteredOrders.value.filter((order) => order.statusId === status.id),
  }))
);

function rebuildOrders() {
  normalizedOrders.value = orders.value.map(toOrder);
}

function clearFilters() {
  search.value = '';
  priorityFilter.value = '';
}

async function loadList(url, target, label, mapper = (item) => item) {
  try {
    const response = await api.get(url);
    target.value = response.data.map(mapper);
  } catch (error) {
    target.value = [];
    loadError.value = apiMessage(error, `Error al cargar ${label}.`);
    console.error(`Error al cargar ${label}:`, error);
  }
}

async function loadCustomers() {
  await loadList(`/customers/${user.companyId}`, customers, 'los clientes');
}

async function loadOrders() {
  await loadList(`/work-orders/${user.companyId}`, orders, 'las órdenes');
  rebuildOrders();
}

async function loadAll() {
  isLoading.value = true;
  loadError.value = '';

  await Promise.all([
    loadList(`/services/${user.companyId}`, services, 'los servicios'),
    loadList('/priorities', priorities, 'las prioridades', (p) => ({
      id: p.id ?? p.priorityId,
      name: p.name ?? p.priorityName,
    })),
    loadList('/work-order-statuses', statuses, 'los estados', (s) => ({
      id: s.id ?? s.workOrderStatusId ?? s.statusId,
      name: s.name ?? s.workOrderStatusName ?? s.statusName,
    })),
    loadList(`/technicians/${user.companyId}`, technicians, 'los técnicos'),
    loadList(`/users?companyId=${user.companyId}`, users, 'los usuarios'),
    loadCustomers(),
    loadList('/countries', countries, 'los países'),
  ]);

  await loadOrders();
  isLoading.value = false;
}

async function loadDepartaments(id) {
  loadingDepartaments.value = true;
  try {
    const response = await api.get(`/countries/${id}/departaments`);
    departaments.value = response.data;
  } catch (error) {
    departaments.value = [];
    customerError.value = 'No se pudieron cargar los departamentos.';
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
    customerError.value = 'No se pudieron cargar los municipios.';
    console.error('Error al cargar municipios:', error);
  } finally {
    loadingMunicipalities.value = false;
  }
}

watch(() => newCustomer.countryId, (value) => {
  newCustomer.departamentId = '';
  newCustomer.municipalityId = '';
  departaments.value = [];
  municipalities.value = [];
  if (value) loadDepartaments(value);
});

watch(() => newCustomer.departamentId, (value) => {
  newCustomer.municipalityId = '';
  municipalities.value = [];
  if (value) loadMunicipalities(value);
});

async function moveOrder(orderId, statusId) {
  const order = normalizedOrders.value.find((o) => o.id === orderId);
  if (!order || order.statusId === statusId || movingId.value === orderId) return;

  const previous = order.statusId;
  order.statusId = statusId;
  movingId.value = orderId;
  moveError.value = '';

  try {
    await api.patch(
      `/work-orders/${orderId}/status`,
      { workOrderStatusId: statusId },
      { params: { companyId: user.companyId } }
    );
  } catch (error) {
    order.statusId = previous;
    moveError.value = apiMessage(error, 'No se pudo cambiar el estado de la orden.');
    console.error('Error al mover la orden:', error);
  } finally {
    movingId.value = null;
  }
}

function onDragStart(event, order) {
  draggingId.value = order.id;
  event.dataTransfer.effectAllowed = 'move';
  event.dataTransfer.setData('text/plain', String(order.id));
}

function onDragEnd() {
  draggingId.value = null;
  overColumn.value = null;
}

function onDragOver(statusId) {
  if (draggingId.value !== null) overColumn.value = statusId;
}

function onDragLeave(event, statusId) {
  if (event.currentTarget.contains(event.relatedTarget)) return;
  if (overColumn.value === statusId) overColumn.value = null;
}

function onDrop(statusId) {
  if (draggingId.value !== null) moveOrder(draggingId.value, statusId);
  draggingId.value = null;
  overColumn.value = null;
}

function resetNewCustomer() {
  newCustomer.name = '';
  newCustomer.lastName = '';
  newCustomer.email = '';
  newCustomer.phone = '';
  newCustomer.countryId = '';
  newCustomer.departamentId = '';
  newCustomer.municipalityId = '';
  newCustomer.address = '';
  customerError.value = '';
}

function resetForm() {
  form.customerId = '';
  form.serviceId = '';
  form.programmedDate = '';
  form.serviceAddress = '';
  form.problemDescription = '';
  form.priorityId = '';
  form.workOrderStatusId = statuses.value[0]?.id ?? '';
  form.technicians = [];
  formError.value = '';
  newCustomerMode.value = false;
  resetNewCustomer();
}

function openCreate(statusId) {
  editingId.value = null;
  resetForm();
  if (statusId) form.workOrderStatusId = statusId;
  modalIsOpen.value = true;
}

function openEdit(order) {
  editingId.value = order.id;
  resetForm();
  form.customerId = order.customerId;
  form.serviceId = order.serviceId;
  form.programmedDate = order.programmedDate ? String(order.programmedDate).slice(0, 16) : '';
  form.serviceAddress = order.serviceAddress;
  form.problemDescription = order.problemDescription;
  form.priorityId = order.priorityId;
  form.workOrderStatusId = order.statusId;
  form.technicians = order.technicians.map((t) => ({
    id: t.id,
    name: t.name,
    role: t.role ?? 'ASSISTANT_TECHNICIAN',
  }));
  modalIsOpen.value = true;
}

function closeModal() {
  modalIsOpen.value = false;
  editingId.value = null;
  resetForm();
}

function onCustomerChange() {
  if (form.serviceAddress.trim()) return;
  const customer = customerOptions.value.find((c) => c.id === form.customerId);
  if (customer?.address) form.serviceAddress = customer.address;
}

function toggleNewCustomer() {
  newCustomerMode.value = !newCustomerMode.value;
  customerError.value = '';
}

async function saveNewCustomer() {
  customerError.value = '';

  if (!newCustomer.name.trim() || !newCustomer.lastName.trim()) {
    customerError.value = 'Ingresa nombre y apellido del cliente.';
    return;
  }
  if (!emailPattern.test(newCustomer.email.trim())) {
    customerError.value = 'Ingresa un correo válido.';
    return;
  }
  if (!newCustomer.countryId || !newCustomer.departamentId || !newCustomer.municipalityId) {
    customerError.value = 'Selecciona país, departamento y municipio.';
    return;
  }
  if (!newCustomer.address.trim()) {
    customerError.value = 'La dirección del cliente es requerida.';
    return;
  }

  isSavingCustomer.value = true;

  try {
    const response = await api.post('/customers', {
      companyId: user.companyId,
      name: newCustomer.name.trim(),
      lastName: newCustomer.lastName.trim(),
      phone: newCustomer.phone.trim(),
      email: newCustomer.email.trim().toLowerCase(),
      countryId: newCustomer.countryId,
      departamentId: newCustomer.departamentId,
      municipalityId: newCustomer.municipalityId,
      address: newCustomer.address.trim(),
      status: true,
    });

    await loadCustomers();

    const createdId = response.data.customerId ?? response.data.id;
    form.customerId = createdId;
    if (!form.serviceAddress.trim()) form.serviceAddress = newCustomer.address.trim();

    newCustomerMode.value = false;
    resetNewCustomer();
  } catch (error) {
    customerError.value = apiMessage(error, 'No se pudo crear el cliente.');
    console.error('Error al crear el cliente:', error);
  } finally {
    isSavingCustomer.value = false;
  }
}

function isSelected(id) {
  return form.technicians.some((t) => t.id === id);
}

function toggleTechnician(option) {
  const index = form.technicians.findIndex((t) => t.id === option.id);

  if (index !== -1) {
    const wasLead = form.technicians[index].role === 'LEAD_TECHNICIAN';
    form.technicians.splice(index, 1);
    if (wasLead && form.technicians.length > 0) {
      form.technicians[0].role = 'LEAD_TECHNICIAN';
    }
    return;
  }

  const hasLead = form.technicians.some((t) => t.role === 'LEAD_TECHNICIAN');
  form.technicians.push({
    id: option.id,
    name: option.name,
    role: hasLead ? 'ASSISTANT_TECHNICIAN' : 'LEAD_TECHNICIAN',
  });
}

function setRole(id, role) {
  if (role === 'LEAD_TECHNICIAN') {
    form.technicians.forEach((t) => {
      if (t.role === 'LEAD_TECHNICIAN') t.role = 'ASSISTANT_TECHNICIAN';
    });
  }
  const tech = form.technicians.find((t) => t.id === id);
  if (tech) tech.role = role;
}

async function saveOrder() {
  formError.value = '';

  if (newCustomerMode.value) return (formError.value = 'Guarda el cliente nuevo o cancela su registro.');
  if (!form.customerId) return (formError.value = 'Selecciona un cliente.');
  if (!form.serviceId) return (formError.value = 'Selecciona un servicio.');
  if (!form.programmedDate) return (formError.value = 'Ingresa la fecha y hora programada.');
  if (!form.serviceAddress.trim()) return (formError.value = 'La dirección del servicio es requerida.');
  if (!form.problemDescription.trim()) return (formError.value = 'Describe el problema.');
  if (!form.priorityId) return (formError.value = 'Selecciona una prioridad.');
  if (!form.workOrderStatusId) return (formError.value = 'Selecciona un estado.');
  if (form.technicians.length === 0) return (formError.value = 'Asigna al menos un técnico.');
  if (!form.technicians.some((t) => t.role === 'LEAD_TECHNICIAN')) {
    return (formError.value = 'La orden debe tener un técnico principal.');
  }

  isSaving.value = true;

  const payload = {
    companyId: user.companyId,
    customerId: form.customerId,
    serviceId: form.serviceId,
    programmedDate: form.programmedDate,
    serviceAddress: form.serviceAddress.trim(),
    problemDescription: form.problemDescription.trim(),
    priorityId: form.priorityId,
    workOrderStatusId: form.workOrderStatusId,
    technicians: form.technicians.map((t) => ({
      technicianId: t.id,
      technicianRole: t.role,
    })),
  };

  try {
    if (isEditing.value) {
      await api.put(`/work-orders/${editingId.value}`, payload);
    } else {
      await api.post('/work-orders', payload);
    }

    closeModal();
    await loadOrders();
  } catch (error) {
    formError.value = apiMessage(error, 'No se pudo guardar la orden.');
    console.error('Error al guardar la orden:', error);
  } finally {
    isSaving.value = false;
  }
}

function handleKeydown(event) {
  if (event.key === 'Escape' && modalIsOpen.value) closeModal();
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
  loadAll();
});

onUnmounted(() => window.removeEventListener('keydown', handleKeydown));

const inputClass =
  'w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100';
const selectClass =
  'w-full appearance-none rounded-xl border border-slate-200 bg-white py-3 pl-4 pr-10 text-sm outline-none transition hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100 disabled:text-slate-400';
const chevron =
  'pointer-events-none absolute right-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400';
</script>

<template>
  <div class="space-y-5">
    <section class="rounded-3xl border border-slate-200 bg-white shadow-sm">
      <div class="flex flex-col gap-4 border-b border-slate-200 px-6 py-5 lg:flex-row lg:items-center lg:justify-between">
        <div>
          <h2 class="text-lg font-bold text-slate-900">Órdenes de trabajo</h2>
          <p class="text-sm text-slate-500">Arrastra las tarjetas entre columnas para cambiar su estado.</p>
        </div>

        <button
          type="button"
          :disabled="isLoading || statuses.length === 0"
          class="inline-flex items-center justify-center gap-2 rounded-xl bg-gradient-to-r from-blue-600 to-blue-700 px-5 py-3 text-sm font-semibold text-white shadow-lg shadow-blue-600/25 transition hover:-translate-y-0.5 hover:from-blue-700 hover:to-blue-800 focus:outline-none focus-visible:ring-4 focus-visible:ring-blue-500/30 disabled:cursor-not-allowed disabled:opacity-60 disabled:hover:translate-y-0 motion-reduce:transition-none motion-reduce:hover:translate-y-0"
          @click="openCreate()"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" class="h-4 w-4" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
          Nueva orden
        </button>
      </div>

      <div class="flex flex-col gap-3 bg-slate-50/60 px-6 py-4 md:flex-row md:items-center">
        <div class="relative flex-1">
          <label for="orderSearch" class="sr-only">Buscar órdenes</label>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute left-4 top-1/2 h-4 w-4 -translate-y-1/2 text-slate-400" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
          <input
            id="orderSearch"
            v-model="search"
            type="search"
            autocomplete="off"
            placeholder="Buscar por número, cliente, servicio o dirección..."
            class="w-full rounded-xl border border-slate-200 bg-white py-2.5 pl-11 pr-4 text-sm text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10"
          />
        </div>

        <div class="relative md:w-52">
          <label for="orderPriorityFilter" class="sr-only">Filtrar por prioridad</label>
          <select id="orderPriorityFilter" v-model="priorityFilter" :class="[selectClass, 'py-2.5', priorityFilter ? 'text-slate-900' : 'text-slate-500']">
            <option value="">Todas las prioridades</option>
            <option v-for="p in priorities" :key="p.id" :value="p.id" class="text-slate-900">{{ p.name }}</option>
          </select>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="chevron" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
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
    </section>

    <p v-if="moveError" role="alert" class="rounded-xl border border-red-200 bg-red-50 px-4 py-3 text-sm font-medium text-red-700">{{ moveError }}</p>

    <div v-if="isLoading" class="rounded-3xl border border-slate-200 bg-white px-6 py-16 text-center text-sm text-slate-500 shadow-sm" role="status">
      Cargando órdenes...
    </div>

    <div v-else-if="loadError" class="rounded-3xl border border-slate-200 bg-white px-6 py-10 shadow-sm" role="alert">
      <div class="flex items-center justify-between gap-4 rounded-xl border border-red-200 bg-red-50 px-5 py-4 text-sm font-medium text-red-700">
        <p>{{ loadError }}</p>
        <button type="button" class="shrink-0 font-bold underline hover:text-red-900" @click="loadAll">Reintentar</button>
      </div>
    </div>

    <div v-else-if="statuses.length === 0" class="rounded-3xl border border-slate-200 bg-white px-6 py-16 text-center shadow-sm">
      <p class="text-base font-semibold text-slate-700">No hay estados de orden configurados</p>
      <p class="mt-1 text-sm text-slate-500">Agrega los estados en la base de datos para ver el tablero.</p>
    </div>

    <div v-else class="flex items-start gap-4 overflow-x-auto pb-4 pt-4">
      <section
        v-for="column in columns"
        :key="column.id"
        class="flex w-72 shrink-0 flex-col rounded-3xl border bg-slate-100/70 transition"
        :class="overColumn === column.id ? 'border-blue-400 bg-blue-50/70 ring-4 ring-blue-500/10' : 'border-slate-200'"
        :aria-label="`Columna ${column.name}`"
        @dragover.prevent="onDragOver(column.id)"
        @dragleave="onDragLeave($event, column.id)"
        @drop.prevent="onDrop(column.id)"
      >
        <header class="flex items-center justify-between gap-2 px-4 pb-2 pt-4">
          <div class="flex items-center gap-2">
            <span class="h-2.5 w-2.5 rounded-full" :class="column.dot" aria-hidden="true"></span>
            <h3 class="text-sm font-bold" :class="column.header">{{ column.name }}</h3>
            <span class="rounded-full bg-white px-2 py-0.5 text-xs font-semibold text-slate-500 shadow-sm">{{ column.orders.length }}</span>
          </div>
          <button
            type="button"
            class="grid h-7 w-7 place-items-center rounded-lg text-slate-400 transition hover:bg-white hover:text-blue-600 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
            :aria-label="`Nueva orden en ${column.name}`"
            @click="openCreate(column.id)"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" class="h-4 w-4" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
          </button>
        </header>

        <div class="flex min-h-[8rem] flex-col gap-3 p-3 pt-1">
          <article
            v-for="order in column.orders"
            :key="order.id"
            draggable="true"
            class="cursor-grab rounded-2xl border border-slate-200 bg-white p-4 shadow-sm transition hover:border-blue-200 hover:shadow-md active:cursor-grabbing"
            :class="{ 'opacity-40': draggingId === order.id, 'opacity-70': movingId === order.id }"
            @dragstart="onDragStart($event, order)"
            @dragend="onDragEnd"
          >
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-bold text-slate-400">#{{ order.id }}</span>
              <span v-if="priorityName(order.priorityId)" class="rounded-full px-2.5 py-0.5 text-xs font-semibold" :class="priorityStyle(order.priorityId)">
                {{ priorityName(order.priorityId) }}
              </span>
            </div>

            <h4 class="mt-2 text-sm font-bold leading-5 text-slate-900">{{ order.serviceName }}</h4>
            <p class="mt-0.5 text-xs font-medium text-slate-600">{{ order.customerName }}</p>
            <p class="mt-2 line-clamp-2 text-xs leading-5 text-slate-500">{{ order.problemDescription }}</p>

            <div class="mt-3 flex items-center gap-1.5 text-xs text-slate-500">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" class="h-3.5 w-3.5 shrink-0" aria-hidden="true"><rect x="3" y="5" width="18" height="16" rx="2.5"/><path d="M16 3v4M8 3v4M3 11h18"/></svg>
              {{ formatDate(order.programmedDate) }}
            </div>

            <div class="mt-3 flex items-center justify-between gap-2 border-t border-slate-100 pt-3">
              <div class="flex -space-x-2">
                <span
                  v-for="t in order.technicians.slice(0, 4)"
                  :key="t.id"
                  class="grid h-7 w-7 place-items-center rounded-full border-2 border-white text-[0.65rem] font-bold text-white"
                  :class="t.role === 'LEAD_TECHNICIAN' ? 'bg-blue-700' : 'bg-blue-500'"
                  :title="`${t.name}${t.role ? ' · ' + roleLabel(t.role) : ''}`"
                >
                  {{ initials(t.name) }}
                </span>
                <span
                  v-if="order.technicians.length > 4"
                  class="grid h-7 w-7 place-items-center rounded-full border-2 border-white bg-slate-200 text-[0.65rem] font-bold text-slate-600"
                >
                  +{{ order.technicians.length - 4 }}
                </span>
              </div>

              <button
                type="button"
                class="inline-flex items-center gap-1 rounded-lg border border-slate-200 bg-white px-2.5 py-1 text-xs font-semibold text-slate-700 transition hover:border-blue-200 hover:bg-blue-50 hover:text-blue-700 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
                :aria-label="`Editar la orden ${order.id}`"
                @click="openEdit(order)"
              >
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" class="h-3.5 w-3.5" aria-hidden="true"><path d="M12 20h9M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>
                Editar
              </button>
            </div>

            <div class="mt-3">
              <label :for="`move-${order.id}`" class="sr-only">Mover la orden {{ order.id }} a otro estado</label>
              <select
                :id="`move-${order.id}`"
                :value="order.statusId"
                :disabled="movingId === order.id"
                class="w-full rounded-lg border border-slate-200 bg-slate-50 px-2 py-1.5 text-xs text-slate-600 outline-none transition hover:border-slate-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20"
                @change="moveOrder(order.id, Number($event.target.value))"
              >
                <option v-for="s in statuses" :key="s.id" :value="s.id">Mover a: {{ s.name }}</option>
              </select>
            </div>
          </article>

          <div
            v-if="column.orders.length === 0"
            class="grid place-items-center rounded-2xl border-2 border-dashed border-slate-200 px-3 py-8 text-center text-xs text-slate-400"
          >
            {{ hasFilters ? 'Sin resultados' : 'Suelta una orden aquí' }}
          </div>
        </div>
      </section>
    </div>
  </div>

  <Teleport to="body">
    <div
      v-if="modalIsOpen"
      class="fixed inset-0 z-50 flex items-start justify-center overflow-y-auto bg-slate-900/50 p-4 backdrop-blur-sm sm:items-center"
      @click.self="closeModal"
    >
      <div
        role="dialog"
        aria-modal="true"
        aria-labelledby="order-modal-title"
        class="my-auto w-full max-w-2xl rounded-3xl border border-white/80 bg-white p-6 shadow-[0_24px_80px_-28px_rgba(22,65,130,0.4)] sm:p-8"
      >
        <div class="mb-6 flex items-start justify-between gap-4">
          <div>
            <p class="mb-1 text-xs font-extrabold tracking-[0.2em] text-blue-600">
              {{ isEditing ? `EDITAR ORDEN #${editingId}` : 'NUEVA ORDEN' }}
            </p>
            <h2 id="order-modal-title" class="text-2xl font-extrabold tracking-tight text-slate-900">
              {{ isEditing ? 'Editar orden de trabajo' : 'Crear orden de trabajo' }}
            </h2>
            <p class="mt-1 text-sm text-slate-500">
              {{ isEditing ? 'Si cambias el estado, la tarjeta se moverá a esa columna.' : 'Si el cliente no existe, puedes registrarlo aquí mismo.' }}
            </p>
          </div>
          <button
            type="button"
            class="grid h-9 w-9 shrink-0 place-items-center rounded-lg text-slate-400 transition hover:bg-slate-100 hover:text-slate-700 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
            aria-label="Cerrar"
            @click="closeModal"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" class="h-5 w-5" aria-hidden="true"><path d="M6 6l12 12M18 6 6 18"/></svg>
          </button>
        </div>

        <form class="space-y-5" novalidate @submit.prevent="saveOrder">
          <div>
            <div class="mb-2 flex items-center justify-between gap-3">
              <label for="orderCustomer" class="text-sm font-semibold text-slate-700">Cliente</label>
              <button
                type="button"
                class="rounded text-xs font-bold text-blue-600 transition hover:text-blue-800 hover:underline focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
                :aria-expanded="newCustomerMode"
                aria-controls="newCustomerPanel"
                @click="toggleNewCustomer"
              >
                {{ newCustomerMode ? 'Cancelar cliente nuevo' : '¿Cliente nuevo? Registrarlo' }}
              </button>
            </div>

            <div class="relative">
              <select
                id="orderCustomer"
                v-model="form.customerId"
                :disabled="newCustomerMode || isSaving"
                :class="[selectClass, form.customerId ? 'text-slate-900' : 'text-slate-400']"
                @change="onCustomerChange"
              >
                <option value="" disabled>Selecciona un cliente</option>
                <option v-for="c in customerOptions" :key="c.id" :value="c.id" class="text-slate-900">{{ c.name }}</option>
              </select>
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="chevron" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
            </div>

            <div v-if="newCustomerMode" id="newCustomerPanel" class="mt-4 space-y-4 rounded-2xl border border-blue-100 bg-blue-50/50 p-4">
              <p class="text-sm font-bold text-slate-900">Datos del cliente nuevo</p>

              <div class="grid gap-4 sm:grid-cols-2">
                <div>
                  <label for="ncName" class="mb-1.5 block text-xs font-semibold text-slate-700">Nombre</label>
                  <input id="ncName" v-model="newCustomer.name" type="text" maxlength="255" :disabled="isSavingCustomer" :class="inputClass" />
                </div>
                <div>
                  <label for="ncLastName" class="mb-1.5 block text-xs font-semibold text-slate-700">Apellido</label>
                  <input id="ncLastName" v-model="newCustomer.lastName" type="text" maxlength="255" :disabled="isSavingCustomer" :class="inputClass" />
                </div>
              </div>

              <div class="grid gap-4 sm:grid-cols-2">
                <div>
                  <label for="ncEmail" class="mb-1.5 block text-xs font-semibold text-slate-700">Correo</label>
                  <input id="ncEmail" v-model="newCustomer.email" type="email" inputmode="email" autocapitalize="none" spellcheck="false" :disabled="isSavingCustomer" :class="inputClass" />
                </div>
                <div>
                  <label for="ncPhone" class="mb-1.5 block text-xs font-semibold text-slate-700">Teléfono (opcional)</label>
                  <input id="ncPhone" v-model="newCustomer.phone" type="tel" inputmode="tel" maxlength="16" :disabled="isSavingCustomer" :class="inputClass" />
                </div>
              </div>

              <div class="grid gap-4 sm:grid-cols-3">
                <div>
                  <label for="ncCountry" class="mb-1.5 block text-xs font-semibold text-slate-700">País</label>
                  <div class="relative">
                    <select id="ncCountry" v-model="newCustomer.countryId" :disabled="isSavingCustomer" :class="[selectClass, newCustomer.countryId ? 'text-slate-900' : 'text-slate-400']">
                      <option value="" disabled>Selecciona</option>
                      <option v-for="c in countries" :key="c.id" :value="c.id" class="text-slate-900">{{ c.name }}</option>
                    </select>
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="chevron" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
                  </div>
                </div>
                <div>
                  <label for="ncDepartament" class="mb-1.5 block text-xs font-semibold text-slate-700">Departamento</label>
                  <div class="relative">
                    <select id="ncDepartament" v-model="newCustomer.departamentId" :disabled="isSavingCustomer || !newCustomer.countryId || loadingDepartaments" :class="[selectClass, newCustomer.departamentId ? 'text-slate-900' : 'text-slate-400']">
                      <option value="" disabled>{{ loadingDepartaments ? 'Cargando...' : 'Selecciona' }}</option>
                      <option v-for="d in departaments" :key="d.id" :value="d.id" class="text-slate-900">{{ d.name }}</option>
                    </select>
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="chevron" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
                  </div>
                </div>
                <div>
                  <label for="ncMunicipality" class="mb-1.5 block text-xs font-semibold text-slate-700">Municipio</label>
                  <div class="relative">
                    <select id="ncMunicipality" v-model="newCustomer.municipalityId" :disabled="isSavingCustomer || !newCustomer.departamentId || loadingMunicipalities" :class="[selectClass, newCustomer.municipalityId ? 'text-slate-900' : 'text-slate-400']">
                      <option value="" disabled>{{ loadingMunicipalities ? 'Cargando...' : 'Selecciona' }}</option>
                      <option v-for="m in municipalities" :key="m.id" :value="m.id" class="text-slate-900">{{ m.name }}</option>
                    </select>
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="chevron" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
                  </div>
                </div>
              </div>

              <div>
                <label for="ncAddress" class="mb-1.5 block text-xs font-semibold text-slate-700">Dirección</label>
                <input id="ncAddress" v-model="newCustomer.address" type="text" maxlength="255" placeholder="Barrio, calle y referencias" :disabled="isSavingCustomer" :class="inputClass" />
              </div>

              <p v-if="customerError" role="alert" class="rounded-xl border border-red-200 bg-red-50 px-4 py-3 text-sm font-medium text-red-700">{{ customerError }}</p>

              <button
                type="button"
                :disabled="isSavingCustomer"
                class="inline-flex items-center justify-center rounded-xl bg-blue-600 px-5 py-2.5 text-sm font-semibold text-white transition hover:bg-blue-700 focus:outline-none focus-visible:ring-4 focus-visible:ring-blue-500/30 disabled:cursor-not-allowed disabled:opacity-70"
                @click="saveNewCustomer"
              >
                {{ isSavingCustomer ? 'Guardando cliente...' : 'Guardar y seleccionar cliente' }}
              </button>
            </div>
          </div>

          <div class="grid gap-5 sm:grid-cols-2">
            <div>
              <label for="orderService" class="mb-2 block text-sm font-semibold text-slate-700">Servicio</label>
              <div class="relative">
                <select id="orderService" v-model="form.serviceId" :disabled="isSaving" :class="[selectClass, form.serviceId ? 'text-slate-900' : 'text-slate-400']">
                  <option value="" disabled>Selecciona un servicio</option>
                  <option v-for="s in serviceOptions" :key="s.id" :value="s.id" class="text-slate-900">{{ s.name }}</option>
                </select>
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="chevron" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
              </div>
            </div>

            <div>
              <label for="orderDate" class="mb-2 block text-sm font-semibold text-slate-700">Fecha y hora</label>
              <input id="orderDate" v-model="form.programmedDate" type="datetime-local" :disabled="isSaving" :class="inputClass" />
            </div>
          </div>

          <div class="grid gap-5 sm:grid-cols-2">
            <div>
              <label for="orderPriority" class="mb-2 block text-sm font-semibold text-slate-700">Prioridad</label>
              <div class="relative">
                <select id="orderPriority" v-model="form.priorityId" :disabled="isSaving" :class="[selectClass, form.priorityId ? 'text-slate-900' : 'text-slate-400']">
                  <option value="" disabled>Selecciona</option>
                  <option v-for="p in priorities" :key="p.id" :value="p.id" class="text-slate-900">{{ p.name }}</option>
                </select>
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="chevron" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
              </div>
            </div>

            <div>
              <label for="orderStatus" class="mb-2 block text-sm font-semibold text-slate-700">Estado</label>
              <div class="relative">
                <select id="orderStatus" v-model="form.workOrderStatusId" :disabled="isSaving" :class="[selectClass, 'text-slate-900']">
                  <option v-for="s in statuses" :key="s.id" :value="s.id">{{ s.name }}</option>
                </select>
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" :class="chevron" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
              </div>
            </div>
          </div>

          <div>
            <div class="mb-2 flex items-center justify-between gap-3">
              <label for="orderAddress" class="text-sm font-semibold text-slate-700">Dirección del servicio</label>
              <span class="text-xs font-medium text-slate-400">{{ form.serviceAddress.length }}/255</span>
            </div>
            <input id="orderAddress" v-model="form.serviceAddress" type="text" maxlength="255" placeholder="Barrio, calle y referencias" :disabled="isSaving" :class="inputClass" />
          </div>

          <div>
            <label for="orderProblem" class="mb-2 block text-sm font-semibold text-slate-700">Descripción del problema</label>
            <textarea
              id="orderProblem"
              v-model="form.problemDescription"
              rows="3"
              placeholder="Describe lo que el cliente reporta"
              :disabled="isSaving"
              class="w-full resize-none rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 hover:border-slate-300 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 disabled:cursor-not-allowed disabled:bg-slate-100"
            ></textarea>
          </div>

          <fieldset>
            <legend class="mb-2 block text-sm font-semibold text-slate-700">Técnicos asignados</legend>
            <p v-if="technicianOptions.length === 0" class="rounded-xl border border-dashed border-slate-200 px-4 py-3 text-sm text-slate-500">
              No hay técnicos activos. Confírmalos primero en la sección Técnicos.
            </p>

            <template v-else>
              <div class="flex flex-wrap gap-2">
                <button
                  v-for="t in technicianOptions"
                  :key="t.id"
                  type="button"
                  :disabled="isSaving"
                  :aria-pressed="isSelected(t.id)"
                  class="inline-flex items-center gap-2 rounded-full border px-3 py-1.5 text-sm font-medium transition focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:cursor-not-allowed disabled:opacity-60"
                  :class="isSelected(t.id)
                    ? 'border-blue-600 bg-blue-600 text-white'
                    : 'border-slate-200 bg-white text-slate-700 hover:border-blue-200 hover:bg-blue-50'"
                  @click="toggleTechnician(t)"
                >
                  <span
                    class="grid h-5 w-5 place-items-center rounded-full text-[0.6rem] font-bold"
                    :class="isSelected(t.id) ? 'bg-white/20' : 'bg-slate-100 text-slate-600'"
                  >
                    {{ initials(t.name) }}
                  </span>
                  {{ t.name }}
                </button>
              </div>

              <ul v-if="form.technicians.length" class="mt-4 space-y-2">
                <li
                  v-for="sel in form.technicians"
                  :key="sel.id"
                  class="flex items-center justify-between gap-3 rounded-xl border border-slate-200 bg-slate-50/60 px-4 py-2.5"
                >
                  <span class="truncate text-sm font-medium text-slate-900">{{ sel.name }}</span>
                  <div class="flex shrink-0 items-center gap-2">
                    <div class="relative w-44">
                      <label :for="`role-${sel.id}`" class="sr-only">Rol del técnico</label>
                      <select
                        :id="`role-${sel.id}`"
                        :value="sel.role"
                        :disabled="isSaving"
                        class="w-full appearance-none rounded-lg border border-slate-200 bg-white py-1.5 pl-3 pr-8 text-xs font-semibold text-slate-700 outline-none transition focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20"
                        @change="setRole(sel.id, $event.target.value)"
                      >
                        <option v-for="r in technicianRoles" :key="r.value" :value="r.value">{{ r.label }}</option>
                      </select>
                      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="pointer-events-none absolute right-2.5 top-1/2 h-3.5 w-3.5 -translate-y-1/2 text-slate-400" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>
                    </div>
                    <button
                      type="button"
                      :disabled="isSaving"
                      class="grid h-7 w-7 place-items-center rounded-lg text-slate-400 transition hover:bg-white hover:text-red-600 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
                      :aria-label="`Quitar a ${sel.name}`"
                      @click="toggleTechnician(sel)"
                    >
                      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" class="h-4 w-4" aria-hidden="true"><path d="M6 6l12 12M18 6 6 18"/></svg>
                    </button>
                  </div>
                </li>
              </ul>
            </template>
          </fieldset>

          <p v-if="formError" role="alert" class="rounded-xl border border-red-200 bg-red-50 px-4 py-3 text-sm font-medium text-red-700">{{ formError }}</p>

          <div class="flex flex-col-reverse gap-3 pt-2 sm:flex-row sm:justify-end">
            <button
              type="button"
              :disabled="isSaving"
              class="rounded-xl border border-slate-200 bg-white px-6 py-3 font-semibold text-slate-700 transition hover:border-slate-300 hover:bg-slate-50 focus:outline-none focus-visible:ring-4 focus-visible:ring-blue-500/20 disabled:opacity-60"
              @click="closeModal"
            >
              Cancelar
            </button>
            <button
              type="submit"
              :disabled="isSaving"
              class="rounded-xl bg-gradient-to-r from-blue-600 to-blue-700 px-6 py-3 font-semibold text-white shadow-lg shadow-blue-600/25 transition hover:-translate-y-0.5 hover:from-blue-700 hover:to-blue-800 focus:outline-none focus-visible:ring-4 focus-visible:ring-blue-500/30 disabled:cursor-not-allowed disabled:opacity-70 disabled:hover:translate-y-0 motion-reduce:transition-none motion-reduce:hover:translate-y-0"
            >
              {{ isSaving ? 'Guardando...' : isEditing ? 'Guardar cambios' : 'Crear orden' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </Teleport>
</template>
