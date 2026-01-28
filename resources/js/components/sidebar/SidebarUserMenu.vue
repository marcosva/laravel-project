<script setup lang="ts">
import { computed } from 'vue'
import { router, usePage } from '@inertiajs/vue3'

type Props = {
  name?: string
  role?: string
  avatar?: string
}

const props = withDefaults(defineProps<Props>(), {
  name: 'John Smith',
  role: 'Administrator',
  avatar: 'https://i.pravatar.cc/100'
})
const page = usePage()
const user = page.props.auth.user



const logout = () => {
  router.post('/logout')
}
</script>

<template>
  <v-divider />

  <v-menu location="top">
    <template #activator="{ props: menuProps }">
      <v-list-item
        v-bind="menuProps"
        class="px-4 py-3 sidebar-user"
      >
        <template #prepend>
          <v-avatar size="40">
            <v-img :src="avatar" />
          </v-avatar>
        </template>

        <v-list-item-title class="font-weight-medium">
          {{ user.name }}
        </v-list-item-title>

        <v-list-item-subtitle class="text-caption">
          {{ user.email }}
        </v-list-item-subtitle>

        <template #append>
          <v-icon size="18">mdi-dots-vertical</v-icon>
        </template>
      </v-list-item>
    </template>

    <v-list density="compact" min-width="180">
      <v-list-item
        prepend-icon="mdi-account"
        title="Profile"
        @click="goToProfile"
      />

      <v-list-item
        prepend-icon="mdi-cog"
        title="Settings"
        @click="goToSettings"
      />

      <v-divider />

      <v-list-item
        prepend-icon="mdi-logout"
        title="Logout"
        class="text-error"
        @click="logout"
      />
    </v-list>
  </v-menu>
</template>

<style scoped>
.sidebar-user {
  cursor: pointer;
}
</style>
