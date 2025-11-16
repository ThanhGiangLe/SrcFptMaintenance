<template>
  <div class="">
    <v-card class="" elevation="8">
      <v-card-item class="pb-1 px-2">
        <v-card-title class="d-flex justify-space-between">
          <div class="d-flex justify-start align-center">
            <v-icon
              color="grey-darken-2"
              icon="mdi-star-circle-outline"
              size="large"
            ></v-icon>
            <h4>{{ props.DataCustomerInfo.Contract }}</h4>
          </div>
          <div class="d-flex align-center">
            <div class="icon_reload cursor-pointer">
              <v-icon size="small" color="" icon="mdi-sync"></v-icon>
            </div>
            <div class="icon_chevron-down ms-1 cursor-pointer">
              <v-icon size="small" color="" icon="mdi-chevron-down"></v-icon>
            </div>
          </div>
        </v-card-title>

        <v-card-subtitle
          class="d-flex align-center justify-space-between flex-wrap"
        >
          <v-chip color="red" class="mt-1">
            <b>{{ props.DataCustomerInfo.Status }}</b>
          </v-chip>
          <div class="d-flex ms-1 mt-1" style="gap: 3px">
            <v-btn
              size="x-small"
              variant="outlined"
              color="red"
              class="font-weight-bold"
              ><b>VIP 30</b></v-btn
            >
            <v-btn
              size="x-small"
              variant="outlined"
              color="red"
              class="font-weight-bold"
              ><b>HOT</b></v-btn
            >
            <v-btn
              size="x-small"
              variant="outlined"
              color="red"
              class="font-weight-bold"
              ><b>FTI</b></v-btn
            >
          </div>
        </v-card-subtitle>
      </v-card-item>
      <v-divider></v-divider>
      <v-card-text class="pt-1">
        <div>
          <p style="opacity: 0.6">Khách hàng</p>
          <h4 style="color: #1d8edc">
            {{ props.DataCustomerInfo.CustomerName }}
          </h4>
        </div>
        <div class="mt-1">
          <p style="opacity: 0.6">Tên truy cập</p>
          <b>{{ props.DataCustomerInfo.Username }}</b>
        </div>
        <div>
          <v-row align="start" no-gutters>
            <v-col>
              <p style="opacity: 0.6">Ngày tạo</p>
              <b>{{ props.DataCustomerInfo.CreatedDate }}</b>
            </v-col>
            <v-col>
              <p style="opacity: 0.6">SĐT chính chủ</p>
              <b>{{ props.DataCustomerInfo.PhoneNumber }}</b>
            </v-col>
          </v-row>
        </div>
        <div class="mt-1">
          <p style="opacity: 0.6">Địa chỉ</p>
          <b>{{ props.DataCustomerInfo.Address }}</b>
        </div>
        <div>
          <v-row align="start" no-gutters>
            <v-col>
              <p style="opacity: 0.6">Dịch vụ</p>
              <b>{{ props.DataCustomerInfo.Service }}</b>
            </v-col>
            <v-col>
              <p style="opacity: 0.6">Loại kết nối</p>
              <b>{{ props.DataCustomerInfo.ConnectionType }}</b>
            </v-col>
          </v-row>
        </div>
      </v-card-text>
      <v-divider></v-divider>
      <v-card-actions class="d-flex align-center justify-end py-0">
        <div class="action-item">
          <v-btn size="small" variant="text" class="action-btn text-none">
            <v-icon icon="mdi-wifi"></v-icon>
            <b class="action-text" style="font-size: 12px">Thông tin kết nối</b>
          </v-btn>
        </div>

        <div class="action-item">
          <v-btn size="small" variant="text" class="action-btn text-none">
            <v-icon size="26" icon="mdi-alpha-h"></v-icon>
            <b class="action-text" style="font-size: 12px"
              >Lịch sử cài đặt Hi FPT</b
            >
          </v-btn>
        </div>
      </v-card-actions>
    </v-card>
  </div>
</template>
<script setup>
const props = defineProps({
  DataCustomerInfo: {
    Type: Object,
    default: () => {},
  },
});
</script>
