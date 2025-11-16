<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-map-marker-outline"></v-icon>
        </div>
        <h5>Thông tin hạ tầng</h5>
      </div>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2">
      <!-- Địa chỉ -->
      <div class="bg-grey-lighten-4 px-2 py-1 rounded">
        <v-row align="start" no-gutters class="mt-1">
          <v-col>
            <p style="opacity: 0.6">POP</p>
            <b style="color: #333"> HCMP630 </b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Tập điểm</p>
            <b>HCMP630.0118/HO</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Thông số thi công</p>
            <b>HCMP630.0118/HO/10/10-G</b>
          </v-col>
        </v-row>
      </div>
    </v-card-item>

    <v-card-actions class="align-self-end">
      <v-btn
        prepend-icon="mdi-crosshairs-gps"
        variant="tonal"
        class="text-none"
        color="blue-accent-4"
        >Lấy Port</v-btn
      >
    </v-card-actions>
  </v-card>
</template>

<script setup></script>
