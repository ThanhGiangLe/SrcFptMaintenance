<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-account-cog-outline"></v-icon>
        </div>
        <h5>Thông tin phân công</h5>
      </div>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2">
      <v-row align="start" no-gutters class="mt-1">
        <v-col>
          <p style="opacity: 0.6">Đối tác của phiếu</p>
          <b>PhuongNam-11</b>
        </v-col>
        <v-col>
          <p style="opacity: 0.6">Block của phiếu</p>
          <b>Q.Binh Tan - 001</b>
        </v-col>
      </v-row>

      <v-divider class="my-2"></v-divider>

      <div class="d-flex justify-end" style="gap: 8px">
        <v-btn
          color="light-blue-darken-3"
          class="text-none"
          style="height: 32px"
        >
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-account-multiple-outline"></v-icon>
            <b>Chuyển đối tác</b>
          </div>
        </v-btn>
        <v-btn
          color="light-blue-darken-3"
          class="text-none"
          style="height: 32px"
        >
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-alarm"></v-icon>
            <b>Ưu tiên</b>
          </div>
        </v-btn>
        <v-btn
          color="light-blue-darken-3"
          class="text-none"
          style="height: 32px"
        >
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-swap-horizontal"></v-icon>
            <b>Chuyển CCO</b>
          </div>
        </v-btn>
      </div>

      <div class="bg-grey-lighten-4 px-2 py-1 rounded mt-2">
        <v-row align="start" no-gutters>
          <v-col>
            <p style="opacity: 0.6">Nhân sự chính</p>
            <h4 style="color: green">PNC11.SONHN13</h4>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Số điện thoại</p>
            <b>0387220469</b>
          </v-col>
        </v-row>
        <v-row align="start" no-gutters>
          <v-col>
            <p style="opacity: 0.6">Nhân sự thuộc đối tác</p>
            <b>PhuongNam-11</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Nhân sự thuộc block</p>
            <b>Q.Binh Tan - 001</b>
          </v-col>
        </v-row>
        <v-row align="start" no-gutters class="mt-">
          <v-col>
            <p style="opacity: 0.6">Nhân sự phụ</p>
            <ol
              style="
                list-style-type: decimal;
                list-style-position: inside;
                font-weight: bold;
              "
            >
              <li>PNV11.SONHN14 - SĐT: 0928747281</li>
              <li>PNV11.SONHN15 - SĐT: 0928747281</li>
            </ol>
          </v-col>
        </v-row>
      </div>

      <v-divider class="my-2"></v-divider>

      <div class="d-flex justify-end" style="gap: 8px">
        <v-btn color="blue-lighten-4" class="text-none" style="height: 32px">
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-eye-outline"></v-icon>
            <b>Thông tin đội trưởng</b>
          </div>
        </v-btn>
        <v-btn
          class="ml-3 text-none"
          color="blue-lighten-4"
          style="height: 32px"
        >
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-eye-outline"></v-icon>
            <b>Lịch sử phân công</b>
          </div>
        </v-btn>
        <v-btn
          class="ml-3 text-none"
          color="light-blue-darken-3"
          style="height: 32px"
        >
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-eye-outline"></v-icon>
            <b>Phân tuyến</b>
          </div>
        </v-btn>
      </div>

      <div class="w-100 d-flex flex-column pa-2">
        <div class="pl-4">
          <ol style="list-style-type: circle">
            <li>Thông tin giục tiến độ</li>
          </ol>
        </div>
        <div>
          <v-row align="start" no-gutters>
            <v-col>
              <p style="opacity: 0.6">Số lần giục</p>
              <b style="color: #f44336">1 lần</b>
            </v-col>
            <v-col>
              <p style="opacity: 0.6">Account thao tác</p>
              <b>LanPTN1.TIN</b>
            </v-col>
            <v-col>
              <p style="opacity: 0.6">Ngày thao tác</p>
              <b>02/04/2025 19:15:36</b>
            </v-col>
          </v-row>
          <v-row align="start" no-gutters>
            <v-col>
              <p style="opacity: 0.6">Nội dung</p>
              <div class="genaral_info_note-two">
                <p>
                  Sometimes you may need to perform an action when the user
                  clears an input. By using a custom Vue Event Handler , you can
                  bind a custom function that is invoked whenever the
                  v-text-field is cleared by the user. The following example
                  demonstrates how to use a a custom event handler to invoke the
                  onClear method. Sometimes you may need to perform an action
                  when the user clears an input. By using a custom Vue Event
                  Handler , you can bind a custom function that is invoked
                  whenever the v-text-field is cleared by the user. The
                  following example demonstrates how to use a a custom event
                  handler to invoke the onClear method
                </p>
              </div>
            </v-col>
          </v-row>
        </div>
      </div>

      <v-divider class="my-2"></v-divider>

      <div class="d-flex justify-end" style="gap: 8px">
        <v-btn color="blue-lighten-4" class="text-none" style="height: 32px">
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-eye-outline"></v-icon>
            <b>Lịch sử KH giục tiến độ</b>
          </div>
        </v-btn>
        <v-btn
          class="ml-3 text-none"
          color="light-blue-darken-3"
          style="height: 32px"
        >
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-fire"></v-icon>
            <b>Giục tiến độ</b>
          </div>
        </v-btn>
      </div>
    </v-card-item>
  </v-card>
</template>

<script setup></script>
