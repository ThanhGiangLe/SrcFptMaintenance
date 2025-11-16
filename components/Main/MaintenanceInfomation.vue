<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-hammer-screwdriver"></v-icon>
        </div>
        <h5>Thông tin bảo trì</h5>
      </div>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2">
      <div class="d-flex flex-column" style="gap: 6px">
        <div>
          <ul style="list-style-type: circle; list-style-position: inside">
            <li>Thông tin ưu tiên & nguyên nhân</li>
          </ul>
        </div>
        <div class="delete_combobox_detail_text_field">
          <p style="opacity: 0.6">Độ ưu tiên</p>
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
            variant="outlined"
            density="compact"
          ></v-combobox>
        </div>
        <div class="delete_combobox_detail_text_field">
          <p style="opacity: 0.6">Nguyên nhân chưa cài đặt Hi FPT</p>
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
            variant="outlined"
            density="compact"
          ></v-combobox>
        </div>
        <div class="delete_combobox_detail_text_field">
          <p style="opacity: 0.6">Nguyên nhân sử dụng măng xông</p>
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
            variant="outlined"
            density="compact"
          ></v-combobox>
        </div>
      </div>
      <div class="mt-3">
        <div>
          <ul style="list-style-type: circle; list-style-position: inside">
            <li>Thông tin kết nối</li>
          </ul>
        </div>
        <div>
          <v-row align="start" no-gutters class="mt-1 d-flex" style="gap: 8px">
            <v-col>
              <p style="opacity: 0.6">Mối nối đầu</p>
              <v-text-field
                class="delete_input_detail_text_field"
                variant="outlined"
                rounded="lg"
                density="compact"
              ></v-text-field>
            </v-col>
            <v-col>
              <p style="opacity: 0.6">Mối nối cuối</p>
              <v-text-field
                class="delete_input_detail_text_field"
                variant="outlined"
                rounded="lg"
                density="compact"
              ></v-text-field>
            </v-col>
            <v-col>
              <p style="opacity: 0.6">Chiều dài mối nối đầu & cuối</p>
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
      <div class="mt-3">
        <div>
          <ul style="list-style-type: circle; list-style-position: inside">
            <li>Thông tin sơ đồ dàn core</li>
          </ul>
        </div>
        <div>
          <p style="opacity: 0.6">Sơ đồ dàn core</p>
          <div class="d-flex align-center" style="gap: 6px">
            <v-text-field
              class="delete_input_detail_text_field"
              variant="outlined"
              rounded="lg"
              density="compact"
            ></v-text-field>
            <v-btn
              color="blue-accent-4"
              class="text-none"
              prepend-icon="mdi-cloud-upload-outline"
              >Chọn
            </v-btn>
            <v-btn
              color="blue-lighten-4"
              class="text-none"
              prepend-icon="mdi-eye-outline"
              >Xem
            </v-btn>
          </div>
        </div>
      </div>
      <div class="mt-3">
        <div>
          <ul style="list-style-type: circle; list-style-position: inside">
            <li>Kết quả xử lý</li>
          </ul>
        </div>
        <div class="delete_combobox_detail_text_field">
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
            variant="outlined"
            density="compact"
          ></v-combobox>
        </div>
      </div>
    </v-card-item>

    <v-card-actions class="align-self-end mt-3">
      <v-btn
        color="blue-accent-4"
        class="text-none"
        prepend-icon="mdi-cloud-upload-outline"
        variant="flat"
        >Cập nhật
      </v-btn>
    </v-card-actions>
  </v-card>
</template>

<script setup></script>
