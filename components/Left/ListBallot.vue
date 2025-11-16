<template>
  <div class="h-100">
    <v-card class="h-100 d-flex flex-column" elevation="8">
      <v-card-item class="py-2 px-2">
        <v-card-title class="d-flex justify-space-between align-center">
          <div>
            <h5>Danh sách phiếu</h5>
          </div>
          <div>
            <v-btn
              color="blue-darken-3"
              size="small"
              class="text-none"
              min-width="80"
              @click="CreateBallot"
            >
              + Tạo
            </v-btn>
          </div>
        </v-card-title>

        <v-card-subtitle class="mt-2 bg-grey-lighten-2 py-2 px-2 rounded">
          <v-btn-toggle
            density="compact"
            v-model="selectedBtn"
            mandatory
            color="primary"
            class="d-flex justify-center"
            style="gap: 6px"
          >
            <v-btn
              class="text-none px-3 py-2 font-weight-bold rounded"
              value="current"
            >
              Hiện tại
            </v-btn>

            <v-btn
              class="text-none px-3 py-2 font-weight-bold rounded"
              value="es"
            >
              Checklist ES
            </v-btn>

            <v-btn
              class="text-none px-3 py-2 font-weight-bold rounded"
              value="old"
            >
              Checklist cũ
            </v-btn>
          </v-btn-toggle>
        </v-card-subtitle>
      </v-card-item>
      <v-card-text class="py-1 px-2 list-ballot-card-text">
        <template
          v-for="(data, index) in props.DataListBallot"
          :key="index + data.Ballot"
        >
          <v-card
            class="ballot-item mb-2 cursor-pointer"
            elevation="2"
            @click="clickBallotHandle(data)"
          >
            <v-card-item class="pb-0 px-2">
              <v-card-title class="d-flex justify-space-between align-center">
                <div class="d-flex justify-start align-center">
                  <v-icon
                    color="grey-darken-2"
                    icon="mdi-folder"
                    size="24"
                  ></v-icon>
                  <b style="font-size: 14px">{{ data.Ballot }}</b>
                </div>
                <div class="d-flex align-center">
                  <v-btn size="x-small" variant="outlined" color="green"
                    >Lặp {{ data.RepeatCount }}</v-btn
                  >
                </div>
              </v-card-title>

              <v-card-subtitle
                class="d-flex align-center justify-space-between flex-wrap"
              >
                <v-chip size="small" color="green-accent-4" class="mt-1">
                  <b>{{ data.Status }}</b>
                </v-chip>
                <div class="mt-1 px-2">
                  <h4>{{ data.InsideAccount }}</h4>
                </div>
              </v-card-subtitle>
            </v-card-item>
            <v-divider></v-divider>
            <v-card-text class="py-1">
              <div>
                <p style="opacity: 0.6">Tình trạng sự cố</p>
                <b style="color: #333">
                  {{ data.IssueStatus }}
                </b>
              </div>
              <div>
                <p style="opacity: 0.6">Ngày tạo</p>
                <b style="color: #333">{{ data.CreatedDate }}</b>
              </div>
              <div>
                <p style="opacity: 0.6">Ngày hoàn tất</p>
                <b style="color: #333">{{ data.CompletedDate }}</b>
              </div>
            </v-card-text>
          </v-card>
        </template>
      </v-card-text>
    </v-card>
  </div>
  <DialogsCreateBallot
    :IsDialogCreateBallot="isDialogCreateBallot"
    @CloseCreateBallot="CloseCreateBallotHandle"
  />
</template>
<script setup>
const emit = defineEmits("BallotSelected");
const props = defineProps({
  DataListBallot: {
    Type: Array,
    default: () => [],
  },
});
const selectedBtn = ref("current");
const isDialogCreateBallot = ref(false);
function clickBallotHandle(data) {
  emit("BallotSelected", data);
}
function CreateBallot() {
  isDialogCreateBallot.value = !isDialogCreateBallot.value;
}
function CloseCreateBallotHandle() {
  isDialogCreateBallot.value = !isDialogCreateBallot.value;
}
</script>
