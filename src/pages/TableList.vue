<template>
  <div class="row">
     <!--Calendar-->
     <div class="col-12">
      <card :class="calendar">
        <div class="calendar">
          <span>Tanggal</span>
          <div class="calendar-obj">
            <a href="#">
              <i class="ti-calendar">{{ calendar }}</i>
            </a>
          </div>
        </div>
        <Calendar />
      </card>
    </div> 
    <!--Table-->
    <div class="col-12">
      <card :title="table1.title" :subTitle="table1.subTitle">
        <div slot="raw-content" class="table-responsive">
          <paper-table :data="table1.data" :columns="table1.columns">
          </paper-table>
          <br>
          <br>
          <div>
            <p-button class="button">
              <p>Update</p>
            </p-button>
          </div>
        </div>
      </card>
    </div>

  </div>
</template>

<script>
import { Button } from "@/components";
import { Calendar } from "@/components";
import { PaperTable } from "@/components";
const tableColumns = ["No", "Jenis Pakan", "Stok Awal", "Stok Dipakai", "Sisa Stok"];
const tableData = [
  {
    "no": 1,
    "jenis pakan": "Konsentrat",
    "stok awal": "$36.738",
    "stok dipakai": "Niger",
    "sisa stok": "Oud-Turnhout",
  },
  {
    "no": 2,
    "jenis pakan": "Jagung giling",
    "stok awal": "$36.738",
    "stok dipakai": "Niger",
    "sisa stok": "Oud-Turnhout",
  },
  {
    "no": 3,
    "jenis pakan": "Bekatul (Ayam)",
    "stok awal": "$36.738",
    "stok dipakai": "Niger",
    "sisa stok": "Oud-Turnhout",
  },
  {
   "no": 4,
    "jenis pakan": "Eceng gondok",
    "stok awal": "$36.738",
    "stok dipakai": "Niger",
    "sisa stok": "Oud-Turnhout",
  },
  {
   "no": 5,
    "jenis pakan": "Pur 511",
    "stok awal": "$36.738",
    "stok dipakai": "Niger",
    "sisa stok": "Oud-Turnhout",
  },
  {
    "no": 6,
    "jenis pakan": "Bekatul (Kalkun)",
    "stok awal": "$36.738",
    "stok dipakai": "Niger",
    "sisa stok": "Oud-Turnhout",
  },
];

export default {
  "name" : "table-list",
  components: {
    Button,
    Calendar,
    PaperTable
  },
  methods: {
      showMsg() {
        console.log("halo");
      }
  },
  data() {
    return {
      //calendar:{$calendarOptions},
      table1: {
        title: "Stok pakan",
        subTitle: "Here is a subtitle for this table",
        columns: [...tableColumns],
        data: [...tableData],
      }
    };
  },
};
</script>
<style></style>
