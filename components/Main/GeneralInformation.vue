<template>
  <v-card class="d-flex flex-column" elevation="8">
    <v-card-title class="d-flex justify-space-between align-center">
      <div class="d-flex align-center" style="gap: 12px">
        <div style="border: 1px solid #ccc" class="rounded">
          <v-icon icon="mdi-menu"></v-icon>
        </div>
        <div>
          <h5>Thông tin chung</h5>
          <div class="d-flex flex-wrap" style="gap: 6px">
            <v-chip color="light-blue-accent-4" class="mt-1">
              <b>Lặp: 99</b>
            </v-chip>
            <v-chip color="green-accent-4" class="mt-1">
              <b>7 ngày sau BT</b>
            </v-chip>
            <v-chip color="orange-accent-4" class="mt-1">
              <b>7 ngày sau TK</b>
            </v-chip>
            <v-chip color="purple-accent-4" class="mt-1">
              <b>7 ngày sau SWAP</b>
            </v-chip>
            <v-chip color="amber-accent-4" class="mt-1">
              <b>Tồn TK chưa xử lý</b>
            </v-chip>
          </div>
        </div>
      </div>
    </v-card-title>

    <v-divider></v-divider>

    <v-card-item class="py-2 px-2">
      <!-- Địa chỉ -->
      <div class="bg-grey-lighten-4 px-2 py-1 rounded">
        <div>
          <p style="opacity: 0.6">Địa chỉ</p>
          <b style="color: #333">
            Lô D1, T.17 P.D1.17.12, BCC Safira Khang Điền, Võ Chí Công, Phường
            Phú Hữu, TP.Thủ Đức, Hồ Chí Minh
          </b>
        </div>
        <v-row align="start" no-gutters class="mt-1">
          <v-col>
            <p style="opacity: 0.6">Số điện thoại liên hệ</p>
            <b>01383483820</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Ngày liên hệ cuối</p>
            <b>22/02/2025 18:02:00</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Số lần liên hệ KH</p>
            <b>1 lần</b>
          </v-col>
        </v-row>
      </div>

      <div class="bg-grey-lighten-4 px-2 py-1 rounded mt-2">
        <v-row align="start" no-gutters>
          <v-col>
            <p style="opacity: 0.6">Ngày tạo</p>
            <b>21/03/2025 10:31:29</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Account tạo</p>
            <b>Phuongnam.TrangPH</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Trung tâm</p>
            <b>TIN/PNC</b>
          </v-col>
        </v-row>
        <v-row align="start" no-gutters class="mt-1">
          <v-col>
            <p style="opacity: 0.6">Loại bảo trì</p>
            <b>Support</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Nguồn tạo</p>
            <b>Inside</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Chi tiết nguồn</p>
            <b>-</b>
          </v-col>
        </v-row>
      </div>

      <div class="bg-grey-lighten-4 px-2 py-1 rounded mt-2">
        <v-row align="start" no-gutters>
          <v-col>
            <p style="opacity: 0.6">Tình trạng phiếu</p>
            <v-chip color="green-accent-4" class="mt-1">
              Đã xử lý hoàn tất qua phone
            </v-chip>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Tồn giờ</p>
            <b style="color: #d50000">-1 giờ</b>
          </v-col>
        </v-row>
        <v-row align="start" no-gutters class="mt-1">
          <v-col>
            <p style="opacity: 0.6">Account cập nhật cuối</p>
            <b>Phuongnam.TrangPH</b>
          </v-col>
          <v-col>
            <p style="opacity: 0.6">Ngày cập nhật</p>
            <b>21/03/2025 10:30:29</b>
          </v-col>
        </v-row>
      </div>
    </v-card-item>

    <v-divider></v-divider>

    <div class="w-100 d-flex flex-column pa-2">
      <div class="align-self-end">
        <v-btn
          color="blue-lighten-4"
          class="text-none"
          style="height: 32px"
          @click="OpenDialogBallotTransactionHistory"
        >
          <div class="d-flex align-center" style="gap: 4px">
            <v-icon icon="mdi-eye-outline"></v-icon>
            <b>Lịch sử thao tác phiếu</b>
          </div>
        </v-btn>
      </div>
      <div class="pl-6">
        <ol style="list-style-type: circle">
          <li>Biên bản nghiệm thu:</li>
          <li>Ghi chú</li>
        </ol>
      </div>
      <div class="d-flex align-center my-2" style="gap: 8px">
        <v-text-field
          class="delete_input_detail_text_field"
          label="Thêm ghi chú mới"
          variant="outlined"
          rounded="lg"
          density="compact"
        ></v-text-field>
        <v-icon size="x-large" icon="mdi-send-variant" color="primary"></v-icon>
      </div>
      <div>
        <div class="genaral_info_note-three">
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
  <DialogsBallotTransactionHistory
    :IsDialogBallotTransactionHistory="isDialogBallotTransactionHistory"
    @CloseBallotTransactionHistory="CloseDialogBallotTransactionHistoryHandle"
  />
</template>

<script setup>
const isDialogBallotTransactionHistory = ref(false);
function OpenDialogBallotTransactionHistory() {
  isDialogBallotTransactionHistory.value =
    !isDialogBallotTransactionHistory.value;
}
function CloseDialogBallotTransactionHistoryHandle() {
  isDialogBallotTransactionHistory.value =
    !isDialogBallotTransactionHistory.value;
}
</script>
