<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-account-circle-outline"></v-icon>
        </div>
        <h5>Thông tin đại hiện</h5>
      </div>
      <v-btn color="blue-accent-4" size="36">
        <v-icon icon="mdi-pencil"></v-icon>
      </v-btn>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2">
      <!-- Địa chỉ -->
      <div class="bg-grey-lighten-4 px-2 py-1 rounded">
        <v-row align="start" no-gutters class="mt-1">
          <v-col>
            <p style="opacity: 0.6">Họ tên</p>
            <b style="color: #333"> PHAM QUANG NGUYEN </b>
          </v-col>
        </v-row>
        <v-row align="start" no-gutters class="mt-1">
          <v-col>
            <p style="opacity: 0.6">Quan hệ với chủ hợp đồng</p>
            <b style="color: #333"> Chú </b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Số điện thoại</p>
            <b>098372720883</b>
          </v-col>
        </v-row>
      </div>
    </v-card-item>
  </v-card>
</template>

<script setup></script>
