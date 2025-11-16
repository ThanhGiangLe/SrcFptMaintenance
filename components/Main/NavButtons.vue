<template>
  <div class="d-flex ml-1" style="gap: 16px">
    <v-btn
      v-for="(item, index) in items"
      :key="index"
      variant="outlined"
      color="primary"
      class="hover-btn"
      height="40"
    >
      <v-icon size="x-large" :icon="item.icon" class="icon"></v-icon>
      <h4 class="btn-label">{{ item.label }}</h4>
    </v-btn>
  </div>
</template>

<script setup>
const items = [
  { icon: "mdi-clipboard-text-outline", label: "Doctor T" },
  { icon: "mdi-content-save-outline", label: "Vật tư bán" },
  { icon: "mdi-bookmark-outline", label: "Chuyển phiếu cuối" },
];
</script>
