<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Data Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <h2>Data Suhu (°C)</h2>

      <ion-spinner v-if="loading"></ion-spinner>

      <table v-else border="1" width="100%">
        <thead>
          <tr>
            <th>Waktu</th>
            <th>Suhu (°C)</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(row, i) in weatherData" :key="i">
            <td>{{ row.time }}</td>
            <td>{{ row.temp }}</td>
          </tr>
        </tbody>
      </table>

    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { defineComponent, ref, onMounted } from 'vue';
import axios from "axios";


import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonSpinner } from '@ionic/vue';

export default defineComponent({
  name: "HomePage",
  components: { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonSpinner },

  setup() {
    const weatherData = ref<{ time: string; temp: number }[]>([]);
    const loading = ref(true);

    const getWeather = async () => {
      try {
        const url =
          "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

        const res = await axios.get(url);

        const times = res.data.hourly.time;
        const temps = res.data.hourly.temperature_2m;

        weatherData.value = times.map((t: string, i: number) => ({
          time: t,
          temp: temps[i]
        }));

      } catch (e) {
        console.error("Error:", e);
      } finally {
        loading.value = false;
      }
    };

    onMounted(getWeather);

    return { weatherData, loading };
  }
});
</script>

<style>
table {
  border-collapse: collapse;
  margin-top: 10px;
}

th, td {
  padding: 8px;
  font-size: 14px;
}
</style>
