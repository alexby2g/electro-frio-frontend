<template>
  <q-page class="q-pa-md page-shell">
    <div class="row items-center justify-between q-mb-md q-col-gutter-md">
      <div>
        <div class="text-h4 text-weight-bold text-primary">Clientes</div>
        <div class="text-subtitle2 text-grey-7">Base de clientes para atenciones técnicas</div>
      </div>
      <div class="q-gutter-sm">
        <q-btn color="primary" icon="add" label="Nuevo cliente" @click="abrirCrear" />
        <q-btn color="primary" outline icon="refresh" label="Actualizar" @click="cargarClientes" />
      </div>
    </div>

    <q-card class="content-card q-mb-md">
      <q-card-section>
        <q-input v-model="buscar" outlined dense clearable debounce="400" label="Buscar cliente por nombre, teléfono o dirección" @update:model-value="cargarClientes">
          <template #prepend><q-icon name="search" /></template>
        </q-input>
      </q-card-section>
    </q-card>

    <q-banner v-if="error" class="bg-red-1 text-red q-mb-md rounded-borders">{{ error }}</q-banner>

    <q-card class="content-card">
      <q-table
        title="Listado de clientes"
        :rows="clientes"
        :columns="columns"
        row-key="id"
        :loading="loading"
        :rows-per-page-options="[10, 20, 50, 0]"
        no-data-label="No hay clientes registrados"
      >
        <template #body-cell-activo="props">
          <q-td :props="props">
            <q-chip dense :color="props.row.activo ? 'positive' : 'grey'" text-color="white">{{ props.row.activo ? 'Activo' : 'Inactivo' }}</q-chip>
          </q-td>
        </template>
        <template #body-cell-acciones="props">
          <q-td :props="props" class="table-actions">
            <ActionMenu @view="abrirVer(props.row)" @edit="abrirEditar(props.row)" @delete="eliminarCliente(props.row)" />
          </q-td>
        </template>
      </q-table>
    </q-card>

    <q-dialog v-model="dialogo" persistent>
      <q-card class="rounded-dialog" style="width: 760px; max-width: 95vw">
        <q-card-section class="bg-primary text-white">
          <div class="row items-center justify-between no-wrap">
            <div>
              <div class="text-h6">{{ tituloDialogo }}</div>
              <div class="text-caption text-blue-1">Solo datos del cliente; los equipos se registran en el módulo Equipos</div>
            </div>
            <q-btn flat round dense icon="close" v-close-popup />
          </div>
        </q-card-section>

        <q-form ref="clienteForm"><q-card-section class="row q-col-gutter-md">
          <div class="col-12 col-md-6"><q-input v-model="form.nombre" label="Nombre completo" outlined :readonly="modo === 'ver'" :rules="[v => !!v || 'El nombre es obligatorio']" /></div>
          <div class="col-12 col-md-6"><q-input v-model="form.telefono" label="Teléfono / WhatsApp" outlined :readonly="modo === 'ver'" :rules="[v => !!v || 'El teléfono es obligatorio']" /></div>
          <div class="col-12"><q-input v-model="form.direccion" label="Dirección" outlined :readonly="modo === 'ver'" :rules="[v => !!v || 'La dirección es obligatoria']" /></div>
          <div class="col-12">
            <q-banner rounded class="bg-blue-1 text-primary">
              <template #avatar><q-icon name="info" color="primary" /></template>
              Para no repetir datos, el cliente guarda solo contacto. Los equipos reales se registran en <strong>Equipos</strong> y luego se seleccionan en la atención.
            </q-banner>
          </div>
          <div class="col-12">
            <q-expansion-item
              v-model="mostrarReferenciaEquipo"
              icon="devices_other"
              label="Referencia rápida opcional"
              caption="Úsalo solo si quieres una pista rápida; el historial técnico real se maneja en Equipos"
              header-class="text-primary"
              expand-separator
            >
              <div class="row q-col-gutter-md q-pa-md">
                <div class="col-12 col-md-6">
                  <q-select v-model="form.equipo" :options="equipoReferenciaOptions" label="Equipo principal opcional" outlined use-input fill-input hide-selected input-debounce="0" new-value-mode="add-unique" :readonly="modo === 'ver'" />
                </div>
                <div class="col-12 col-md-6">
                  <q-select v-model="form.marca" :options="marcaOptions" label="Marca principal opcional" outlined use-input fill-input hide-selected input-debounce="0" new-value-mode="add-unique" :readonly="modo === 'ver'" />
                </div>
              </div>
            </q-expansion-item>
          </div>
          <div class="col-12 col-md-4"><q-toggle v-model="form.activo" label="Cliente activo" :disable="modo === 'ver'" /></div>
          <div class="col-12"><q-input v-model="form.observacion" label="Observación" outlined type="textarea" rows="3" :readonly="modo === 'ver'" /></div>
        </q-card-section></q-form>

        <q-card-actions align="right" class="q-pa-md">
          <q-btn flat label="Cerrar" color="grey-8" v-close-popup />
          <q-btn v-if="modo !== 'ver'" color="primary" icon="save" :label="modo === 'crear' ? 'Guardar cliente' : 'Actualizar cliente'" @click="guardarCliente" />
        </q-card-actions>
      </q-card>
    </q-dialog>
  </q-page>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { useQuasar } from 'quasar'
import ActionMenu from '../components/ActionMenu.vue'
import api, { extraerMensajeError } from '../services/api.js'

const $q = useQuasar()
const loading = ref(false)
const error = ref('')
const buscar = ref('')
const clientes = ref([])
const dialogo = ref(false)
const modo = ref('crear')
const clienteId = ref(null)
const mostrarReferenciaEquipo = ref(false)
const clienteForm = ref(null)

const equipoReferenciaOptions = ['Aire acondicionado', 'Refrigerador', 'Freezer', 'Cámara frigorífica', 'Vitrina refrigerada', 'Lavadora', 'Otro']
const marcaOptions = ['LG', 'Samsung', 'Mabe', 'Consul', 'Whirlpool', 'Electrolux', 'Carrier', 'York', 'Midea', 'TCL', 'Hisense', 'General Lux', 'Otro']
const formInicial = { nombre: '', telefono: '', direccion: '', equipo: '', marca: '', observacion: '', activo: true }
const form = ref({ ...formInicial })

const columns = [
  { name: 'nombre', label: 'Nombre', field: 'nombre', align: 'left', sortable: true },
  { name: 'telefono', label: 'Teléfono', field: row => row.telefono || '—', align: 'left' },
  { name: 'direccion', label: 'Dirección', field: row => row.direccion || '—', align: 'left' },
  { name: 'activo', label: 'Estado', field: 'activo', align: 'center' },
  { name: 'acciones', label: '', field: 'acciones', align: 'center' },
]

const tituloDialogo = computed(() => modo.value === 'crear' ? 'Registrar cliente' : modo.value === 'editar' ? 'Editar cliente' : 'Ver cliente')

const limpiarFormulario = () => {
  form.value = { ...formInicial }
  clienteId.value = null
  mostrarReferenciaEquipo.value = false
}

const cargarClientes = async () => {
  loading.value = true
  error.value = ''
  try {
    const response = await api.get('/clientes', { params: { buscar: buscar.value || undefined } })
    clientes.value = response.data.data || []
  } catch (err) {
    error.value = extraerMensajeError(err, 'No se pudo cargar la lista de clientes.')
  } finally {
    loading.value = false
  }
}

const abrirCrear = () => { modo.value = 'crear'; limpiarFormulario(); dialogo.value = true }
const abrirVer = cliente => {
  modo.value = 'ver'
  clienteId.value = cliente.id
  form.value = { ...cliente }
  mostrarReferenciaEquipo.value = Boolean(cliente.equipo || cliente.marca)
  dialogo.value = true
}
const abrirEditar = cliente => {
  modo.value = 'editar'
  clienteId.value = cliente.id
  form.value = { ...cliente }
  mostrarReferenciaEquipo.value = Boolean(cliente.equipo || cliente.marca)
  dialogo.value = true
}

const guardarCliente = async () => {
  const ok = await clienteForm.value?.validate()
  if (!ok) return
  if (!form.value.nombre) {
    $q.notify({ type: 'warning', message: 'El nombre del cliente es obligatorio' })
    return
  }

  try {
    if (modo.value === 'crear') await api.post('/clientes', form.value)
    else await api.put(`/clientes/${clienteId.value}`, form.value)

    $q.notify({ type: 'positive', message: modo.value === 'crear' ? 'Cliente registrado correctamente' : 'Cliente actualizado correctamente' })
    dialogo.value = false
    limpiarFormulario()
    cargarClientes()
  } catch (err) {
    $q.notify({ type: 'negative', message: extraerMensajeError(err, 'No se pudo guardar el cliente') })
  }
}

const eliminarCliente = cliente => {
  $q.dialog({ title: 'Confirmar eliminación', message: `¿Eliminar al cliente ${cliente.nombre}?`, cancel: true, persistent: true }).onOk(async () => {
    try {
      await api.delete(`/clientes/${cliente.id}`)
      $q.notify({ type: 'positive', message: 'Cliente eliminado correctamente' })
      cargarClientes()
    } catch (err) {
      $q.notify({ type: 'negative', message: extraerMensajeError(err, 'No se pudo eliminar el cliente') })
    }
  })
}

onMounted(cargarClientes)
</script>
