<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-note-text-outline"></v-icon>
        </div>
        <h5>Ghi nhận ban đầu</h5>
      </div>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2">
      <div class="pl-6">
        <ol style="list-style-type: circle">
          <li>Tình trạng sự cố ban đầu</li>
        </ol>
      </div>
      <!-- Địa chỉ -->
      <div class="bg-grey-lighten-4 px-2 py-1 rounded">
        <div>
          <h5 style="color: #2962ff">Internet</h5>
          <ol style="list-style-type: decimal; list-style-position: inside">
            <li>Không xem được VoD</li>
            <li>Không xem được các kênh truyền hình</li>
          </ol>
        </div>
        <div>
          <h5 style="color: #2962ff">FPT Play</h5>
          <ol style="list-style-type: decimal; list-style-position: inside">
            <li>Không xem được VoD</li>
            <li>Không xem được các kênh truyền hình</li>
          </ol>
        </div>
      </div>

      <div class="bg-grey-lighten-4 px-2 py-1 rounded mt-2">
        <v-row align="start" no-gutters>
          <v-col>
            <p style="opacity: 0.6">Ngày tạo</p>
            <div>
              <ol style="list-style-type: circle; list-style-position: inside">
                <li style="color: #f44336">
                  06:00 - 08:00 - 25/03/2025 08:00:00
                </li>
                <li style="color: #4caf50">
                  06:00 - 08:00 - 25/03/2025 08:00:00
                </li>
              </ol>
            </div>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Số lần hẹn</p>
            <b>1 lần</b>
          </v-col>
        </v-row>
      </div>
    </v-card-item>

    <v-divider></v-divider>

    <div class="w-100 d-flex flex-column pa-2">
      <div class="align-self-end">
        <v-btn color="blue-lighten-4" class="text-none" style="height: 32px">
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-eye-outline"></v-icon>
            <b>Lịch sử hẹn</b>
          </div>
        </v-btn>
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
      <div class="pl-4">
        <ol style="list-style-type: circle">
          <li>Ghi chú ban đầu</li>
        </ol>
      </div>
      <div class="mt-2">
        <div class="genaral_info_note-two">
          <p>
            Sometimes you may need to perform an action when the user clears an
            input. By using a custom Vue Event Handler , you can bind a custom
            function that is invoked whenever the v-text-field is cleared by the
            user. The following example demonstrates how to use a a custom event
            handler to invoke the onClear method. Sometimes you may need to
            perform an action when the user clears an input. By using a custom
            Vue Event Handler , you can bind a custom function that is invoked
            whenever the v-text-field is cleared by the user. The following
            example demonstrates how to use a a custom event handler to invoke
            the onClear method
          </p>
        </div>
        <a href="" style="text-decoration: none; color: blue">Xem chi tiết</a>
      </div>
    </div>
  </v-card>
</template>

<script setup></script>
