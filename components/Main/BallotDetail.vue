<template>
  <div class="h-100 mr-2">
    <v-sheet elevation="4" class="rounded">
      <v-tabs v-model="tab" color="primary">
        <v-tab
          v-for="(item, index) in listBollotSelect"
          :key="item.id"
          :value="item.id"
          class="d-flex align-center"
        >
          <div class="d-flex align-center mr-3" style="gap: 4px">
            <v-icon icon="mdi-folder" size="24"></v-icon>
            <b>{{ item.label }}</b>
          </div>
          <v-icon
            icon="mdi-close-circle"
            @click.stop="removeTab(item.id)"
          ></v-icon>
        </v-tab>
      </v-tabs>
    </v-sheet>
    <div class="mt-3">
      <MainNavButtons />
      <div class="main-infomation" style="gap: 8px">
        <div class="d-flex" style="gap: 8px">
          <div class="d-flex flex-column" style="gap: 8px">
            <MainGeneralInformation />
            <MainInfrastructionInfomation />
            <MainRepresentativeInfomation />
          </div>
          <div class="d-flex flex-column" style="gap: 8px">
            <MainInitialRecord />
            <MainAssignmentInformation />
          </div>
        </div>
        <div class="d-flex flex-column" style="gap: 8px">
          <MainMaterialInfomation />
          <MainServiceInfomation />
        </div>
        <div class="d-flex" style="gap: 8px">
          <div style="flex: 3">
            <MainMaintenanceInfomation />
          </div>
          <div style="flex: 2">
            <MainPaymentInfomation />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
const props = defineProps({
  DataBallotSelected: {
    Type: Object,
    default: () => {},
  },
});

const { DataBallotSelected } = toRefs(props);

const tab = ref(null);

const listBollotSelect = ref([]);

watch(
  [DataBallotSelected],
  ([newDataBallotSelected]) => {
    if (!newDataBallotSelected || !newDataBallotSelected.Ballot) return;
    if (
      !listBollotSelect.value.some((b) => b.id == newDataBallotSelected?.Ballot)
    ) {
      listBollotSelect.value.push({
        id: newDataBallotSelected?.Ballot,
        label: newDataBallotSelected?.Ballot,
        content: newDataBallotSelected,
      });
      tab.value = newDataBallotSelected.Ballot;
    }
  },
  {
    immediate: true,
    deep: true,
  }
);

function removeTab(id) {
  const index = listBollotSelect.value.findIndex((i) => i.id === id);
  if (index !== -1) {
    listBollotSelect.value.splice(index, 1);
    if (listBollotSelect.value.length > 0) {
      tab.value = listBollotSelect.value[listBollotSelect.value.length - 1].id;
    } else {
      tab.value = null;
    }
  }
}
</script>
