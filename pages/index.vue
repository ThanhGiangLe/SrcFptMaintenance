<template>
  <div id="root">
    <div class="h-100 d-flex flex-column mt-2 ml-2" style="gap: 5px; flex: 1">
      <div>
        <LeftCustomerInfo :DataCustomerInfo="dataCustomerInfo" />
      </div>
      <div style="flex: 1; min-height: 0">
        <LeftListBallot
          :DataListBallot="dataListBallot"
          @BallotSelected="BallotSelectedHandle"
        />
      </div>
    </div>
    <div class="mt-2 ml-2" style="flex: 3.5">
      <MainBallotDetail :DataBallotSelected="dataBallotSelected" />
    </div>
  </div>
</template>
<script setup>
const dataCustomerInfo = ref({
  Contract: "SGAAS3123",
  Status: "Đã chấm dứt hợp đồng",
  CustomerName: "CÔNG TY TNHH YIN MOBILE ENTERTAINMENT",
  Username: "sgfdl-220929-2796",
  CreatedDate: "04/11/2025 21:57:00",
  PhoneNumber: "0368555123",
  Address:
    "Lô D1, T17, P.D1.17.12, BCC Safira Khang Điền, Võ Chí Công, Phường Phú Hữu, TP. Thủ Đức. Hồ Chí Minh",
  Service: "FTTH - Supper80",
  ConnectionType: "PON",
});

const dataListBallot = ref([
  {
    Ballot: "BT.SGABK5421.2503161605-1",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-2",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-3",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-4",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-5",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-6",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-7",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-8",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-9",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
  {
    Ballot: "BT.SGABK5421.2503161605-10",
    Status: "Đã xử lý hoàn tất qua phone",
    InsideAccount: "PNC01.THINHNH45",
    IssueStatus: "Tín hiệu tốt, truy cập net chậm hoặc chập chờn",
    CreatedDate: "02/03/2025 13:22:56",
    CompletedDate: "03/03/2025 10:22:56",
    RepeatCount: 99,
  },
]);
const dataBallotSelected = ref(null);

function BallotSelectedHandle(data) {
  dataBallotSelected.value = data;
}
</script>
