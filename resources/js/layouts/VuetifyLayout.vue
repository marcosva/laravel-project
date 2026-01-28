<script setup lang="ts">
import { ref } from 'vue'
import SidebarUserMenu from '@/components/sidebar/SidebarUserMenu.vue';

const drawer = ref(true)
</script>

<template>
  <v-app theme="dark">
    <!-- SIDEBAR -->
    <v-navigation-drawer
  v-model="drawer"
  app
  permanent
  width="260"
>
  <!-- CONTENEDOR FLEX REAL -->
  <div class="d-flex flex-column h-100">

    <!-- HEADER -->
    <v-toolbar flat>
      <v-toolbar-title class="text-h6 font-weight-bold">
        My Dashboard
      </v-toolbar-title>
    </v-toolbar>

    <v-divider />

    <!-- MENU -->
    <v-list nav density="comfortable">
      <v-list-item title="Dashboard" prepend-icon="mdi-view-dashboard" />
      <v-list-item title="Users" prepend-icon="mdi-account-group" />
      <v-list-item title="Settings" prepend-icon="mdi-cog" />
    </v-list>

    <!-- ESTE ES EL TRUCO -->
    <div class="mt-auto">
      <SidebarUserMenu />
    </div>

  </div>
</v-navigation-drawer>

    <!-- TOP BAR -->
    <v-app-bar app elevation="0">
      <v-app-bar-nav-icon @click="drawer = !drawer" />
      <v-toolbar-title>Dashboard</v-toolbar-title>

      <v-spacer />

      <v-btn icon>
        <v-icon>mdi-bell-outline</v-icon>
      </v-btn>

      <v-btn icon>
        <v-icon>mdi-account-circle</v-icon>
      </v-btn>
    </v-app-bar>

    <!-- MAIN CONTENT -->
    <v-main>
      <v-container fluid class="pa-6">
        <slot />
      </v-container>
    </v-main>
  </v-app>
</template>

<style scoped>
.v-navigation-drawer {
  border-right: 1px solid rgba(255, 255, 255, 0.08);
}
</style>
