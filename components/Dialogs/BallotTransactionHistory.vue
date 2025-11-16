<template>
  <v-dialog v-model="props.IsDialogBallotTransactionHistory" width="auto">
    <v-card rounded="lg" style="width: 90vw; max-width: 90vw">
      <v-card-title class="d-flex align-center justify-space-between bg-white">
        <div class="d-flex align-center" style="gap: 12px">
          <div style="border: 1px solid #ddd; border-radius: 4px">
            <v-icon color="grey" icon="mdi-eye-outline"></v-icon>
          </div>
          <h4>Lịch sử thao tác phiếu</h4>
        </div>
        <div>
          <v-icon
            icon="mdi-close"
            @click="closeBallotTransactionHistory"
          ></v-icon>
        </div>
      </v-card-title>
      <v-divider class="my-2"></v-divider>
      <v-card-text class="rounded-lg pa-0 my-3 mx-3">
        <div class="user_debt_equipment_table rounded-lg">
          <v-data-table
            :items="dataEquipment?.BallotTransactionHis"
            :headers="headerBallotTransactionHis"
            v-model:expanded="expanded"
            item-value="EquipmentId"
            show-expand
            fixed-footer
            fixed-header
            items-per-page="10"
            :search="search"
            :loading="loading"
            density="compact"
          >
            <template
              #item.data-table-expand="{
                item,
                internalItem,
                toggleExpand,
                isExpanded,
              }"
            >
              <td v-if="item?.IsMac == 1" class="text-start">
                <v-btn
                  variant="text"
                  density="comfortable"
                  @click="toggleExpand(internalItem)"
                  class="v-data-table__expand-icon"
                  :class="{ 'v-data-table__expand-icon--active': isExpanded }"
                >
                  <v-icon>mdi-chevron-down</v-icon>
                </v-btn>
              </td>
            </template>
            <template v-slot:expanded-row="{ columns, item }">
              <tr>
                <td :colspan="columns.length">
                  <div class="user_debt_equipment_subtable">
                    <v-data-table
                      hide-header
                      :items="
                        underscore.where(
                          dataEquipment?.BallotTransactionHisDetail,
                          {
                            EquipmentId: item.EquipmentId,
                          }
                        )
                      "
                      item-value="Mac"
                      :headers="headerBallotTransactionHisDetail"
                      density="compact"
                    >
                      <template v-slot:item.EquipmentStatusUseDesc="{ item }">
                        <v-p
                          :prepend-icon="
                            item.EquipmentStatusUse == 1
                              ? 'mdi-close-circle'
                              : 'mdi-check-circle'
                          "
                          :color="
                            item.EquipmentStatusUse == 1 ? '#E25C59' : '#42C18C'
                          "
                        >
                          {{ item.EquipmentStatusUseDesc }}
                        </v-p>
                      </template>
                      <template v-slot:item.Contract="{ item }">
                        <span
                          v-if="item.Contract"
                          style="
                            font-weight: 500;
                            color: rgba(var(--v-theme-primary), 0.9);
                          "
                          @click="CommondHandle.redirectContract(item)"
                        >
                          {{ item.Contract }}
                        </span>
                        <span v-else> - </span>
                      </template>
                      <template v-slot:no-data>
                        <div
                          class="d-event-info-item d-emp-activity-item-content d-emp-activity-no-data pa-6"
                          style="background: none"
                        >
                          <span>Hệ thống không tìm thấy thông tin</span>
                        </div>
                      </template>
                    </v-data-table>
                  </div>
                </td>
              </tr>
            </template>
            <template v-slot:no-data>
              <div
                class="d-event-info-item d-emp-activity-item-content d-emp-activity-no-data pa-6"
                style="background: none"
              >
                <VIcon icon="mdi-robot-dead-outline"></VIcon>
                <span>Hệ thống không tìm thấy thông tin</span>
              </div>
            </template>
            <template v-slot:loading>
              <v-skeleton-loader type="table-row@10"></v-skeleton-loader>
            </template>
          </v-data-table>
        </div>
      </v-card-text>
      <v-divider class="mb-2"></v-divider>
      <v-card-actions class="bg-white">
        <v-btn
          color="primary"
          variant="outlined"
          class="text-none"
          @click="closeBallotTransactionHistory"
          >Đóng</v-btn
        >
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import underscore from "underscore";
const emit = defineEmits("CloseBallotTransactionHistory");
const props = defineProps({
  IsDialogBallotTransactionHistory: {
    Type: Boolean,
    default: false,
  },
});
const expanded = ref([]);
const search = ref("");
const loading = ref(true);
const dataEquipment = ref({
  BallotTransactionHis: [],
  BallotTransactionHisDetail: [],
});
const headerBallotTransactionHis = [
  { title: "", key: "data-table-expand" },
  { title: "Ngày thao tác", align: "start", key: "ProcessingDate" },
  { title: "Thao tác", key: "Processing" },
  { title: "Hệ thống", key: "System" },
  { title: "Account", key: "Account" },
  { title: "Tình trạng xử lý", key: "ProcessingStatus" },
  { title: "Nguyên nhân không thành công", key: "FailureReason" },
];
const headerBallotTransactionHisDetail = [
  { title: "Mac", key: "Mac" },
  { title: "Tình trạng thiết bị", key: "EquipmentStatusDesc" },
  { title: "Tình trạng sử dụng", key: "EquipmentStatusUseDesc" },
  { title: "Hợp đồng", key: "Contract" },
];

async function initialize() {
  loading.value = true;
  var data = {
    BallotTransactionHis: [
      {
        EquipmentId: 411,
        ProcessingDate: "16/11/2025",
        IsMac: 1,
      },
      {
        EquipmentId: 1881,
        ProcessingDate: "15/11/2025",
        IsMac: 1,
      },
      {
        EquipmentId: 4906,
        ProcessingDate: "14/11/2025",
        IsMac: 1,
      },
      {
        EquipmentId: 1101,
        ProcessingDate: "13/11/2025",
        IsMac: 1,
      },
      {
        EquipmentId: 1111,
        ProcessingDate: "12/11/2025",
        IsMac: 1,
      },
      {
        EquipmentId: 33096,
        ProcessingDate: "11/11/2025",
        IsMac: 1,
      },
      {
        EquipmentId: 1592,
        ProcessingDate: "10/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 1862,
        ProcessingDate: "09/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 952,
        ProcessingDate: "08/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 8696,
        ProcessingDate: "07/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 992,
        ProcessingDate: "06/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 282,
        ProcessingDate: "05/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 2392,
        ProcessingDate: "04/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 712,
        ProcessingDate: "03/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 36678,
        ProcessingDate: "02/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 1891,
        ProcessingDate: "01/11/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 1121,
        ProcessingDate: "31/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 1142,
        ProcessingDate: "30/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 24096,
        ProcessingDate: "29/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 421,
        ProcessingDate: "28/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 9896,
        ProcessingDate: "27/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 1131,
        ProcessingDate: "26/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 1491,
        ProcessingDate: "25/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 1452,
        ProcessingDate: "24/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 252,
        ProcessingDate: "23/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 36107,
        ProcessingDate: "22/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 272,
        ProcessingDate: "21/10/2025",
        IsMac: 0,
      },
      {
        EquipmentId: 242,
        ProcessingDate: "20/10/2025",
        IsMac: 0,
      },
    ],
    BallotTransactionHisDetail: [
      {
        EquipmentId: 4906,
        ProcessingDate: "FPT Play Box 650",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "20:BE:B4:43:B1:31",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 4906,
        ProcessingDate: "FPT Play Box 650",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "20:BE:B4:43:B2:26",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 4906,
        ProcessingDate: "FPT Play Box 650",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "FC:57:03:D0:E7:3F",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 33096,
        ProcessingDate: "Access Point AX3000CV2",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "0C8247DC8289",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 33096,
        ProcessingDate: "Access Point AX3000CV2",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "0C8247BA8789",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 411,
        ProcessingDate: "Internet Hub AX3000HV2",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "20BEB4746355",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1881,
        ProcessingDate: "Internet Hub AX3000GZV3",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "48D682805F66",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1881,
        ProcessingDate: "Internet Hub AX3000GZV3",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "48D68280CECC",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1881,
        ProcessingDate: "Internet Hub AX3000GZV3",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "48D682811096",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1101,
        ProcessingDate: "FCAM-Play 4",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "0709-P04L-A01-C05I25090007123",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1101,
        ProcessingDate: "FCAM-Play 4",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "0709-P04L-A01-C05I25090004400",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1111,
        ProcessingDate: "FCAM-IQ 4S",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "0709-I04L-A01-C05O25060019015",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1111,
        ProcessingDate: "FCAM-IQ 4S",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "0709-I04L-A01-C05O25060008943",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1111,
        ProcessingDate: "FCAM-IQ 4S",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "0709-I04L-A01-C05O25060017704",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 1111,
        ProcessingDate: "FCAM-IQ 4S",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "0709-I04L-A01-C05O25060017614",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 0,
        EquipmentStatusUseDesc: "Khả dụng",
        TypeId: 0,
        Contract: "",
        ObjId: 0,
        SupId: 0,
      },
      {
        EquipmentId: 2832,
        ProcessingDate: "FPT Play Box T550",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "D4:CF:F9:63:7E:A2",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 1,
        EquipmentStatusUseDesc: "Tồn - Chưa hoàn ứng",
        TypeId: 3,
        Contract: "BDAAC6967",
        ObjId: 1090159323,
        SupId: 1013307786,
      },
      {
        EquipmentId: 2832,
        ProcessingDate: "FPT Play Box T550",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "D4:CF:F9:63:7F:D9",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 1,
        EquipmentStatusUseDesc: "Tồn - Chưa hoàn ứng",
        TypeId: 3,
        Contract: "BDAAC5772",
        ObjId: 1089624793,
        SupId: 1013292676,
      },
      {
        EquipmentId: 2832,
        ProcessingDate: "FPT Play Box T550",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "D4:CF:F9:63:7E:95",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 1,
        EquipmentStatusUseDesc: "Tồn - Chưa hoàn ứng",
        TypeId: 3,
        Contract: "BDAAC7694",
        ObjId: 1090439843,
        SupId: 1013316856,
      },
      {
        EquipmentId: 2832,
        ProcessingDate: "FPT Play Box T550",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "D4:CF:F9:63:7F:B0",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 1,
        EquipmentStatusUseDesc: "Tồn - Chưa hoàn ứng",
        TypeId: 3,
        Contract: "BDAAC7017",
        ObjId: 1090200353,
        SupId: 1013309516,
      },
      {
        EquipmentId: 2832,
        ProcessingDate: "FPT Play Box T550",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "D4:CF:F9:63:7E:A1",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 1,
        EquipmentStatusUseDesc: "Tồn - Chưa hoàn ứng",
        TypeId: 3,
        Contract: "BDAAE0303",
        ObjId: 1091454133,
        SupId: 1013351886,
      },
      {
        EquipmentId: 411,
        ProcessingDate: "Internet Hub AX3000HV2",
        EquipmentStatus: 3,
        EquipmentStatusDesc: "Hàng mới",
        Mac: "20BEB4747578",
        RequireId: "",
        CreateDate: "",
        DateConfirm: "",
        EqType: 1,
        EquipmentStatusUse: 1,
        EquipmentStatusUseDesc: "Tồn - Chưa hoàn ứng",
        TypeId: 2,
        Contract: "SGH926071",
        ObjId: 1059575083,
        SupId: 1451770976,
      },
    ],
  };

  if (data) {
    dataEquipment.value = {
      BallotTransactionHis: underscore
        .sortBy(data.BallotTransactionHis, "IsMac")
        ?.reverse(),
      Account: "GiangLt17",
      ProcessingStatus: "Thành công",
      FailureReason: "",
      BallotTransactionHisDetail: data.BallotTransactionHisDetail,
    };
  }
  loading.value = false;
}
initialize();
function refreshDebtEquipment() {
  initialize();
}
function closeBallotTransactionHistory() {
  emit("CloseBallotTransactionHistory");
}
</script>
