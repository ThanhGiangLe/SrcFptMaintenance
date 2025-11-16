<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-credit-card-settings-outline"></v-icon>
        </div>
        <div class="">
          <h5>Thông tin thanh toán</h5>
          <p style="opacity: 0.6; font-size: 12px">
            Các khoản phí, phí phụ trợ...
          </p>
        </div>
      </div>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2">
      <div>
        <ul style="list-style-type: circle; list-style-position: inside">
          <li>Các khoản phí</li>
        </ul>
      </div>
      <div>
        <v-row align="end" no-gutters class="mt-1">
          <v-col>Trả trước Internet </v-col>
          <v-col class="d-flex justify-end"> 200.000 đ </v-col>
        </v-row>
        <v-row align="end" no-gutters class="mt-2">
          <v-col>Trả trước IPTV </v-col>
          <v-col class="d-flex justify-end text-red"> 200.000 đ </v-col>
        </v-row>
        <v-row align="end" no-gutters class="mt-2">
          <v-col>Phí khởi tạo dịch vụ Camera-FCAM-Play 3 </v-col>
          <v-col class="d-flex justify-end text-red"> 200.000 đ </v-col>
        </v-row>
        <v-row align="end" no-gutters class="mt-2">
          <v-col>Modem G96GR6M </v-col>
          <v-col class="d-flex justify-end text-red"> 200.000 đ </v-col>
        </v-row>
        <v-row align="end" no-gutters class="mt-2">
          <v-col>Phí dây lan </v-col>
          <v-col class="d-flex justify-end"> 200.000 đ </v-col>
        </v-row>
      </div>
      <div class="mt-4">
        <ul style="list-style-type: circle; list-style-position: inside">
          <li>Tổng tiền</li>
        </ul>
      </div>
      <div style="border: 1px solid #ccc" class="pa-2 rounded">
        <v-row align="end" no-gutters class="">
          <v-col><b>Đã thanh toán</b></v-col>
          <v-col class="d-flex justify-end text-green"> 200.000 đ </v-col>
        </v-row>
        <v-row align="end" no-gutters class="mt-2">
          <v-col><b>Chưa thanh toán</b></v-col>
          <v-col class="d-flex justify-end text-red"> 200.000 đ </v-col>
        </v-row>
      </div>
      <div style="border: 1px solid #ccc" class="mt-2 pa-2 rounded">
        <v-row align="center" no-gutters class="">
          <v-col
            ><p>Tình trạng thanh toán</p>
            <h3 class="text-red">Chưa thanh toán</h3></v-col
          >
          <v-col class="d-flex justify-end">
            <v-icon
              icon="mdi-file-document-outline"
              size="42"
              color="grey"
            ></v-icon>
          </v-col>
        </v-row>
      </div>
    </v-card-item>
  </v-card>
</template>

<script setup></script>
