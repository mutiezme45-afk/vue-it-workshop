<template>
  <v-app>
    <v-app-bar color="primary" dark elevation="2">
      <v-toolbar-title>IT Training Workshop</v-toolbar-title>
      <v-spacer></v-spacer>
      <v-btn icon @click="toggleTheme">
        <v-icon>{{
          theme.global.current.value.dark
            ? "mdi-white-balance-sunny"
            : "mdi-moon-waning-crescent"
        }}</v-icon>
      </v-btn>
    </v-app-bar>
    <v-main class="bg-grey-lighten-4">
      <router-view />
    </v-main>
  </v-app>
</template>
<script setup lang="ts">
import { useTheme } from "vuetify";
const theme = useTheme();

function toggleTheme() {
  theme.global.name.value = theme.global.current.value.dark ? "light" : "dark";
}
</script>

<style>
html, body { font-family: 'Sarabun', sans-serif; }
</style>