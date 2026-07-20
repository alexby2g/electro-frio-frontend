<template>
  <q-page class="login-page flex flex-center q-pa-md">
    <div class="login-shell row no-wrap">
      <section class="login-brand column justify-between q-pa-xl gt-sm">
        <div>
          <q-avatar size="86px" class="login-logo q-mb-lg">
            <img :src="logoElectroFrio" alt="Electro Frío" />
          </q-avatar>
          <div class="text-h3 text-weight-bold">Electro Frío</div>
          <div class="text-h6 text-blue-1 q-mt-sm"
            >Sistema profesional de gestión técnica</div
          >
        </div>

        <div class="text-body1 text-blue-1">
          Clientes, equipos, atenciones, pagos y expedientes técnicos en un solo
          lugar.
        </div>
      </section>

      <q-card flat class="login-card q-pa-lg q-pa-md-xl">
        <q-card-section class="q-pb-sm">
          <div class="row items-center q-mb-md lt-md">
            <q-avatar size="58px" class="login-logo q-mr-md">
              <img :src="logoElectroFrio" alt="Electro Frío" />
            </q-avatar>
            <div>
              <div class="text-h5 text-weight-bold text-primary"
                >Electro Frío</div
              >
              <div class="text-caption text-grey-7"
                >Sistema de gestión técnica</div
              >
            </div>
          </div>

          <div class="text-h4 text-weight-bold text-blue-grey-10"
            >Iniciar sesión</div
          >
          <div class="text-body1 text-grey-7 q-mt-sm">
            Ingresa con tu usuario autorizado para continuar.
          </div>
        </q-card-section>

        <q-form class="q-gutter-md" @submit.prevent="iniciarSesion">
          <q-card-section>
            <q-banner
              v-if="mensajeError"
              rounded
              class="bg-red-1 text-negative q-mb-lg"
            >
              <template #avatar
                ><q-icon name="error_outline" color="negative"
              /></template>
              {{ mensajeError }}
            </q-banner>

            <q-input
              v-model.trim="form.email"
              outlined
              type="email"
              label="Correo electrónico"
              autocomplete="username"
              :disable="cargando"
              :rules="[
                valor => Boolean(valor) || 'El correo es obligatorio',
                valor => /.+@.+\..+/.test(valor) || 'Ingresa un correo válido'
              ]"
            >
              <template #prepend><q-icon name="alternate_email" /></template>
            </q-input>

            <q-input
              v-model="form.password"
              outlined
              :type="mostrarPassword ? 'text' : 'password'"
              label="Contraseña"
              autocomplete="current-password"
              :disable="cargando"
              :rules="[
                valor => Boolean(valor) || 'La contraseña es obligatoria'
              ]"
            >
              <template #prepend><q-icon name="lock_outline" /></template>
              <template #append>
                <q-icon
                  :name="mostrarPassword ? 'visibility_off' : 'visibility'"
                  class="cursor-pointer"
                  @click="mostrarPassword = !mostrarPassword"
                />
              </template>
            </q-input>

            <q-btn
              unelevated
              no-caps
              size="lg"
              color="primary"
              icon="login"
              label="Ingresar al sistema"
              type="submit"
              class="full-width q-mt-sm"
              :loading="cargando"
            />

            <div class="login-help q-pa-md q-mt-lg">
              <div class="text-weight-medium text-primary"
                >Acceso inicial de Laragon</div
              >
              <div class="text-caption text-grey-8 q-mt-xs">
                Usuario: admin@electrofrio.bo · Clave: Cambiar123!
              </div>
            </div>
          </q-card-section>
        </q-form>
      </q-card>
    </div>
  </q-page>
</template>

<script setup>
import { reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import api, { extraerMensajeError } from '../services/api.js'
import { guardarSesion } from '../services/auth.js'
import logoElectroFrio from '../assets/electrofrio-logo.png'

const route = useRoute()
const router = useRouter()

const form = reactive({
  email: 'admin@electrofrio.bo',
  password: ''
})

const cargando = ref(false)
const mensajeError = ref('')
const mostrarPassword = ref(false)

const iniciarSesion = async () => {
  cargando.value = true
  mensajeError.value = ''

  try {
    const response = await api.post('/auth/login', {
      email: form.email,
      password: form.password,
      dispositivo: 'electrofrio-web'
    })

    guardarSesion(response.data)

    const destino =
      typeof route.query.redirect === 'string' ? route.query.redirect : '/'
    await router.replace(destino)
  } catch (error) {
    mensajeError.value = extraerMensajeError(
      error,
      'No se pudo iniciar sesión. Verifica que Laravel esté encendido en Laragon.'
    )
  } finally {
    cargando.value = false
  }
}
</script>

<style scoped>
.login-page {
  min-height: 100vh;
  background:
    radial-gradient(
      circle at 15% 20%,
      rgba(38, 198, 218, 0.32),
      transparent 34%
    ),
    linear-gradient(135deg, #e9f7fb 0%, #edf4fb 48%, #dcecf7 100%);
}

.login-shell {
  width: min(1060px, 100%);
  min-height: 610px;
  overflow: hidden;
  border-radius: 28px;
  background: white;
  box-shadow: 0 26px 70px rgba(13, 71, 104, 0.2);
}

.login-brand {
  width: 48%;
  color: white;
  background: linear-gradient(145deg, #0d4770 0%, #156aa2 55%, #08a7bd 100%);
}

.login-card {
  width: 52%;
  align-self: center;
}

.login-logo {
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.25);
}

.login-help {
  border: 1px solid #bbdefb;
  border-radius: 12px;
  background: #eef7ff;
}

@media (max-width: 1023px) {
  .login-shell {
    width: min(560px, 100%);
    min-height: auto;
  }

  .login-card {
    width: 100%;
  }
}
</style>
