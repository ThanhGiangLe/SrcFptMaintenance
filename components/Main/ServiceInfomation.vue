<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-wifi"></v-icon>
        </div>
        <div>
          <h5>Thông tin dịch vụ</h5>
          <p style="opacity: 0.6; font-size: 12px">
            Nguyên nhân lỗi, Hướng xử lý
          </p>
        </div>
      </div>
      <v-btn color="blue-accent-4" size="36">
        <v-icon icon="mdi-pencil"></v-icon>
      </v-btn>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2" style="gap: 8px">
      <div>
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
      <div>
        <ul
          style="
            list-style-type: circle;
            list-style-position: inside;
            margin-left: 4px;
          "
        >
          <li>Ghi chú nguyên nhân</li>
        </ul>
        <div class="d-flex align-center my-2" style="gap: 8px">
          <v-text-field
            class="delete_input_detail_text_field"
            label="Thêm ghi chú mới"
            variant="outlined"
            rounded="lg"
            density="compact"
          ></v-text-field>
          <v-icon
            size="x-large"
            icon="mdi-send-variant"
            color="primary"
          ></v-icon>
        </div>
        <div>
          <div class="genaral_info_note-two">
            <p>
              <b>NhanHTT9</b> (20/12/2025 09:00:12): không xem được VoD - xử lý
              Ok
            </p>
          </div>
          <a href="" style="text-decoration: none; color: blue">Xem chi tiết</a>
        </div>
      </div>
    </v-card-item>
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

<style scoped>
.delete_input_detail_text_field .v-input__details {
  display: none !important;
}
</style>
