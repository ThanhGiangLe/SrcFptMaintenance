<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-archive-outline"></v-icon>
        </div>
        <h5>Thông tin vật tư</h5>
      </div>
      <v-btn color="blue-accent-4" size="36">
        <v-icon icon="mdi-pencil"></v-icon>
      </v-btn>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2" style="gap: 8px">
      <div class="d-flex" style="gap: 12px">
        <div style="flex: 1">
          <ul style="list-style-type: circle; list-style-position: inside">
            <li>Vật tư sử dụng</li>
          </ul>
          <v-data-table
            v-model:items-per-page="itemsPerPage"
            :headers="headersUseMaterials"
            :items="useMaterials"
            :items-length="totalItems"
            :loading="loading"
            item-value="name"
            fixed-header
            density="comfortable"
            class="table-fixed-rows custom-header-data-table rounded-lg"
          ></v-data-table>
        </div>
        <div style="flex: 1">
          <ul style="list-style-type: circle; list-style-position: inside">
            <li>Vật tư thu hồi</li>
          </ul>
          <v-data-table
            v-model:items-per-page="itemsPerPage"
            :headers="headersRecallMaterials"
            :items="recallMaterials"
            :items-length="totalItems"
            :loading="loading"
            item-value="name"
            fixed-header
            density="comfortable"
            class="table-fixed-rows custom-header-data-table rounded-lg"
          ></v-data-table>
        </div>
      </div>
    </v-card-item>

    <v-divider class="mt-2"></v-divider>
    <v-card-actions class="align-self-end">
      <v-btn
        color="blue-lighten-4"
        class="text-none"
        variant="flat"
        style="height: 32px"
      >
        <div class="d-flex align-center" style="gap: 4px">
          <v-icon icon="mdi-eye-outline"></v-icon>
          <b>Lịch sử vật tư</b>
        </div>
      </v-btn>
      <v-btn
        color="blue-lighten-4"
        class="text-none"
        variant="flat"
        style="height: 32px"
      >
        <div class="d-flex align-center" style="gap: 4px">
          <v-icon icon="mdi-eye-outline"></v-icon>
          <b>Thông tin hoàng ứng</b>
        </div>
      </v-btn>
      <v-btn
        color="blue-lighten-4"
        class="text-none"
        variant="flat"
        style="height: 32px"
      >
        <div class="d-flex align-center" style="gap: 4px">
          <v-icon icon="mdi-eye-outline"></v-icon>
          <b>Thông tin thu hồi</b>
        </div>
      </v-btn>
      <v-btn
        color="blue-lighten-4"
        class="text-none"
        variant="flat"
        style="height: 32px"
      >
        <div class="d-flex align-center" style="gap: 4px">
          <v-icon icon="mdi-eye-outline"></v-icon>
          <b>Danh sách vật tư tạm ứng</b>
        </div>
      </v-btn>
    </v-card-actions>
  </v-card>
</template>

<script setup>
const useMaterials = [
  {
    Material: "Interner Hub AC1000C V2",
    Function: "Modem",
    Quantity: 1,
    Mac: "04B6BE7E1926",
  },
  {
    Material: "Nguồn FTTH 12V-1.5A",
    Function: "Vật tư thu hồi khác",
    Quantity: 1,
    Mac: "",
  },
  {
    Material: "Cap 5",
    Function: "Vật tư IPTV",
    Quantity: 1,
    Mac: "",
  },
  {
    Material: "Interner Hub AC1000C V2",
    Function: "Modem",
    Quantity: 1,
    Mac: "04B6BE7E1926",
  },
  {
    Material: "Nguồn FTTH 12V-1.5A",
    Function: "Vật tư thu hồi khác",
    Quantity: 1,
    Mac: "",
  },
  {
    Material: "Cap 5",
    Function: "Vật tư IPTV",
    Quantity: 1,
    Mac: "",
  },
  {
    Material: "Interner Hub AC1000C V2",
    Function: "Modem",
    Quantity: 1,
    Mac: "04B6BE7E1926",
  },
  {
    Material: "Nguồn FTTH 12V-1.5A",
    Function: "Vật tư thu hồi khác",
    Quantity: 1,
    Mac: "",
  },
  {
    Material: "Cap 5",
    Function: "Vật tư IPTV",
    Quantity: 1,
    Mac: "",
  },
  {
    Material: "Interner Hub AC1000C V2",
    Function: "Modem",
    Quantity: 1,
    Mac: "04B6BE7E1926",
  },
  {
    Material: "Nguồn FTTH 12V-1.5A",
    Function: "Vật tư thu hồi khác",
    Quantity: 1,
    Mac: "",
  },
  {
    Material: "Cap 5",
    Function: "Vật tư IPTV",
    Quantity: 1,
    Mac: "",
  },
];

const recallMaterials = [
  {
    Material: "1 Core 1G SW-B",
    Quantity: 1,
    Mac: "",
    Reason: "",
  },
  {
    Material: "Internet Hub AC12000C V2 ",
    Quantity: 1,
    Mac: "04B6BE7E1926",
    Reason: "Không liên hệ được khách hàng",
  },
];

const itemsPerPage = ref(5);
const headersUseMaterials = ref([
  { title: "Vật tư", key: "Material", align: "start" },
  { title: "Chức năng", key: "Function", align: "start" },
  { title: "Số lượng", key: "Quantity", align: "start" },
  { title: "Mac", key: "Mac", align: "start" },
]);
const headersRecallMaterials = ref([
  { title: "Vật tư", key: "Material", align: "start" },
  { title: "Số lượng", key: "Quantity", align: "start" },
  { title: "Mac", key: "Mac", align: "start" },
  { title: "Nguyên nhân không thu hồi", key: "Reason", align: "start" },
]);
const loading = ref(false);
const totalItems = ref(0);
</script>
