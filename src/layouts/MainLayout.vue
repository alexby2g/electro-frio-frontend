<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated class="main-header">
      <q-toolbar class="q-px-md main-toolbar">
        <q-btn flat dense round icon="menu" class="text-white" @click="toggleLeftDrawer" />

        <q-toolbar-title class="row items-center no-wrap">
          <q-avatar size="42px" class="brand-avatar q-mr-sm">
            <img :src="logoElectroFrio" alt="Electro Frío" class="brand-logo-img">
          </q-avatar>
          <div>
            <div class="text-weight-bold text-h6">Electro Frío</div>
            <div class="text-caption text-blue-1 gt-xs">Sistema de gestión técnica</div>
          </div>
        </q-toolbar-title>

        <q-chip class="system-chip gt-xs" icon="verified_user">
          Sistema Técnico
        </q-chip>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above bordered class="main-drawer" :width="285">
      <div class="drawer-header q-pa-md">
        <div class="row items-center no-wrap">
          <q-avatar size="58px" class="brand-avatar q-mr-md">
            <img :src="logoElectroFrio" alt="Electro Frío" class="brand-logo-img">
          </q-avatar>
          <div>
            <div class="text-h6 text-weight-bold">Electro Frío</div>
            <div class="text-caption">Servicios técnicos</div>
          </div>
        </div>
      </div>

      <q-scroll-area class="drawer-scroll">
        <q-list padding class="drawer-menu">
          <template v-for="group in menuGroups" :key="group.title">
            <q-item-label header class="menu-section-title">{{ group.title }}</q-item-label>
            <q-item
              v-for="item in group.items"
              :key="item.to"
              clickable
              v-ripple
              :to="item.to"
              :exact="item.exact"
              active-class="menu-active"
              class="drawer-menu-item"
            >
              <q-item-section avatar>
                <q-icon :name="item.icon" />
              </q-item-section>
              <q-item-section>
                <q-item-label>{{ item.label }}</q-item-label>
                <q-item-label v-if="item.caption" caption>{{ item.caption }}</q-item-label>
              </q-item-section>
            </q-item>
            <q-separator spaced inset />
          </template>
        </q-list>
      </q-scroll-area>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
import logoElectroFrio from '../assets/electrofrio-logo.png'

const leftDrawerOpen = ref(false)

const menuGroups = [
  {
    title: 'Operación diaria',
    items: [
      { label: 'Dashboard', caption: 'Resumen general', icon: 'dashboard', to: '/', exact: true },
      { label: 'Clientes', caption: 'Datos y contactos', icon: 'groups', to: '/clientes' },
      { label: 'Equipos', caption: 'Historial por equipo', icon: 'devices_other', to: '/equipos' },
      { label: 'Citas', caption: 'Atenciones técnicas', icon: 'event_available', to: '/citas' },
      { label: 'Pagos', caption: 'Cobros y métodos', icon: 'payments', to: '/pagos' },
    ],
  },
  {
    title: 'Catálogos',
    items: [
      { label: 'Servicios', caption: 'Precios base', icon: 'build', to: '/servicios' },
      { label: 'Técnicos', caption: 'Equipo de trabajo', icon: 'engineering', to: '/tecnicos' },
    ],
  },
]

const toggleLeftDrawer = () => {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
