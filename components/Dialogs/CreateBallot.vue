<template>
  <v-dialog v-model="props.IsDialogCreateBallot" width="auto">
    <v-card
      rounded="lg"
      class="bg-grey-lighten-3"
      style="width: 90vw; max-width: 90vw"
    >
      <v-card-title class="d-flex align-center justify-space-between bg-white">
        <div class="d-flex align-center" style="gap: 12px">
          <div style="border: 1px solid #ddd; border-radius: 4px">
            <v-icon color="grey" icon="mdi-plus"></v-icon>
          </div>
          <h4>Tạo phiếu bảo trì</h4>
        </div>
        <div>
          <v-icon icon="mdi-close" @click="closeCreateBallot"></v-icon>
        </div>
      </v-card-title>
      <v-card-text class="rounded-lg pa-0 my-3 mx-3">
        <div class="d-flex justify-space-between w-100" style="gap: 8px">
          <div
            class="infomationMaintenance d-flex flex-column bg-white pa-3 rounded"
            style="flex: 1"
          >
            <h3>Thông tin bảo trì</h3>
            <div class="mt-3">
              <span style="opacity: 0.6">Địa chỉ bảo trì</span>
              <v-text-field
                class="delete_input_detail_text_field"
                variant="outlined"
                rounded="lg"
                density="compact"
              ></v-text-field>
            </div>
            <div class="align-self-end mt-2">
              <v-btn
                prepend-icon="mdi-map-marker-outline"
                color="primary"
                class="text-none"
                >Thay đổi địa chỉ</v-btn
              >
            </div>
            <div>
              <v-row
                align="start"
                no-gutters
                class="mt-1 d-flex"
                style="gap: 8px"
              >
                <v-col>
                  <p style="opacity: 0.6">Số điện thoại liên hệ bảo trì</p>
                  <v-text-field
                    class="delete_input_detail_text_field"
                    variant="outlined"
                    rounded="lg"
                    density="compact"
                  ></v-text-field>
                </v-col>
                <v-col>
                  <p style="opacity: 0.6">Độ ưu tiên</p>
                  <v-text-field
                    class="delete_input_detail_text_field"
                    variant="outlined"
                    rounded="lg"
                    density="compact"
                  ></v-text-field>
                </v-col>
              </v-row>
            </div>
          </div>
          <div class="d-flex flex-column" style="gap: 8px; flex: 1">
            <div class="infomationInfrastruction bg-white pa-3 rounded">
              <h3>Thông tin hạ tầng</h3>
              <div class="mt-3 d-flex flex-column">
                <span style="opacity: 0.6">Thông số thi công</span>
                <div class="d-flex align-center" style="gap: 8px">
                  <v-text-field
                    class="delete_input_detail_text_field"
                    variant="outlined"
                    rounded="lg"
                    density="compact"
                  ></v-text-field>
                  <v-btn
                    prepend-icon="mdi-crosshairs-gps"
                    color="primary"
                    class="text-none"
                    >Lấy Port</v-btn
                  >
                </div>
              </div>
              <div>
                <v-row
                  align="start"
                  no-gutters
                  class="mt-1 d-flex"
                  style="gap: 8px"
                >
                  <v-col>
                    <p style="opacity: 0.6">POP</p>
                    <b>HCMP584</b>
                  </v-col>
                  <v-col>
                    <p style="opacity: 0.6">Tập điểm</p>
                    <b>HCMP584.110/HO</b>
                  </v-col>
                </v-row>
              </div>
            </div>
            <div class="infomationRepresentative bg-white pa-3 rounded">
              <h3>Thông tin người đại diện</h3>
              <div class="mt-2">
                <v-row
                  align="start"
                  no-gutters
                  class="mt-1 d-flex"
                  style="gap: 8px"
                >
                  <v-col style="flex: 3">
                    <p style="opacity: 0.6">Họ tên người đại diện</p>
                    <v-text-field
                      class="delete_input_detail_text_field"
                      variant="outlined"
                      rounded="lg"
                      density="compact"
                    ></v-text-field>
                  </v-col>
                  <v-col style="flex: 2">
                    <p style="opacity: 0.6">Quan hệ với chủ hợp đồng</p>
                    <v-text-field
                      class="delete_input_detail_text_field"
                      variant="outlined"
                      rounded="lg"
                      density="compact"
                    ></v-text-field>
                  </v-col>
                  <v-col style="flex: 2">
                    <p style="opacity: 0.6">Số điện thoại</p>
                    <v-text-field
                      class="delete_input_detail_text_field"
                      variant="outlined"
                      rounded="lg"
                      density="compact"
                    ></v-text-field>
                  </v-col>
                </v-row>
              </div>
            </div>
          </div>
        </div>
        <div class="w-100 d-flex mt-3" style="gap: 8px">
          <div class="initstatus bg-white pa-3 rounded" style="flex: 3">
            <h3>Tình trạng ban đầu</h3>
            <div class="mt-3 d-flex flex-column">
              <span style="opacity: 0.6">Dịch vụ</span>
              <div
                class="d-flex align-center delete_combobox_detail_text_field"
                style="gap: 8px"
              >
                <v-combobox
                  label="Combobox"
                  :items="[
                    'California',
                    'Colorado',
                    'Florida',
                    'Georgia',
                    'Texas',
                    'Wyoming',
                  ]"
                  placeholder="Chọn dịch vụ"
                  variant="outlined"
                  density="compact"
                ></v-combobox>
                <v-btn color="primary" class="text-none">+ Thêm</v-btn>
              </div>
            </div>
            <div
              class="bg-grey-lighten-3 pa-3 mt-2 rounded-lg initstatus_detail"
            >
              <div>
                <ul
                  style="list-style-type: circle; list-style-position: inside"
                >
                  <li>Internet</li>
                </ul>
                <div class="d-flex flex-column" style="gap: 8px">
                  <div
                    class="d-flex align-center delete_combobox_detail_text_field"
                    style="gap: 8px"
                  >
                    <v-combobox
                      label="Combobox"
                      :items="[
                        'California',
                        'Colorado',
                        'Florida',
                        'Georgia',
                        'Texas',
                        'Wyoming',
                      ]"
                      placeholder="Chọn dịch vụ"
                      variant="outlined"
                      density="compact"
                      rounded="lg"
                    ></v-combobox>
                    <v-icon icon="mdi-close"></v-icon>
                  </div>
                  <div
                    class="d-flex align-center delete_combobox_detail_text_field"
                    style="gap: 8px"
                  >
                    <v-combobox
                      label="Combobox"
                      :items="[
                        'California',
                        'Colorado',
                        'Florida',
                        'Georgia',
                        'Texas',
                        'Wyoming',
                      ]"
                      placeholder="Chọn dịch vụ"
                      variant="outlined"
                      density="compact"
                      rounded="lg"
                    ></v-combobox>
                    <v-icon icon="mdi-close"></v-icon>
                  </div>
                </div>
              </div>
              <div class="mt-2">
                <ul
                  style="list-style-type: circle; list-style-position: inside"
                >
                  <li>FPT Play</li>
                </ul>
                <div class="d-flex flex-column" style="gap: 8px">
                  <div
                    class="d-flex align-center delete_combobox_detail_text_field"
                    style="gap: 8px"
                  >
                    <v-combobox
                      label="Combobox"
                      :items="[
                        'California',
                        'Colorado',
                        'Florida',
                        'Georgia',
                        'Texas',
                        'Wyoming',
                      ]"
                      placeholder="Chọn dịch vụ"
                      variant="outlined"
                      density="compact"
                      rounded="lg"
                    ></v-combobox>
                    <v-icon icon="mdi-close"></v-icon>
                  </div>
                  <div
                    class="d-flex align-center delete_combobox_detail_text_field"
                    style="gap: 8px"
                  >
                    <v-combobox
                      label="Combobox"
                      :items="[
                        'California',
                        'Colorado',
                        'Florida',
                        'Georgia',
                        'Texas',
                        'Wyoming',
                      ]"
                      placeholder="Chọn dịch vụ"
                      variant="outlined"
                      density="compact"
                      rounded="lg"
                    ></v-combobox>
                    <v-icon icon="mdi-close"></v-icon>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div
            class="infomationAssignment bg-white pa-3 rounded d-flex flex-column"
            style="flex: 2"
          >
            <h3>Thông tin thi công</h3>
            <div class="mt-2">
              <v-row
                align="start"
                no-gutters
                class="mt-1 d-flex"
                style="gap: 8px"
              >
                <v-col style="flex: 3">
                  <p style="opacity: 0.6">Trung tâm</p>
                  <b>TIN/PNC</b>
                </v-col>
                <v-col style="flex: 2">
                  <p style="opacity: 0.6">Đối tác</p>
                  <b>-</b>
                </v-col>
              </v-row>
              <v-row
                align="start"
                no-gutters
                class="mt-1 d-flex"
                style="gap: 8px"
              >
                <v-col style="flex: 3">
                  <p style="opacity: 0.6">Thời gian hẹn</p>
                  <div>
                    <ol
                      style="
                        list-style-type: circle;
                        list-style-position: inside;
                      "
                    >
                      <li style="color: #f44336">
                        06:00 - 08:00 - 25/03/2025 08:00:00
                      </li>
                      <li style="color: #4caf50">
                        06:00 - 08:00 - 25/03/2025 08:00:00
                      </li>
                    </ol>
                  </div>
                </v-col>
              </v-row>
            </div>
            <v-divider></v-divider>
            <div class="mt-2 align-self-end">
              <v-btn
                class="ml-3 text-none"
                color="light-blue-darken-3"
                style="height: 32px"
              >
                <div class="d-flex align-center" style="gap: 4px">
                  <v-icon icon="mdi-alarm"></v-icon>
                  <b>Tích hẹn</b>
                </div>
              </v-btn>
            </div>
          </div>
          <div
            class="note bg-white pa-3 rounded d-flex flex-column"
            style="flex: 2"
          >
            <h3>Ghi chú</h3>
            <v-textarea variant="outlined"></v-textarea>
          </div>
        </div>
      </v-card-text>
      <v-card-actions class="bg-white">
        <v-btn color="primary" variant="flat" class="text-none">Cập nhật</v-btn>
        <v-btn
          color="primary"
          variant="outlined"
          class="text-none"
          @click="closeCreateBallot"
          >Đóng</v-btn
        >
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
const emit = defineEmits("CloseCreateBallot");
const props = defineProps({
  IsDialogCreateBallot: {
    Type: Boolean,
    default: false,
  },
});
function closeCreateBallot() {
  emit("CloseCreateBallot");
}
</script>
