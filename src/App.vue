<script setup>
import { ref, onMounted, watch } from "vue";
import maplibregl from "maplibre-gl";

const lat = ref(0);
const lng = ref(0);
const mapContainer = ref(null);
let map = null;
let marker = null;

const updateMarker = (lngVal, latVal) => {
  if (!map) return;

  // Update marker or create if doesn't exist
  if (marker) {
    marker.setLngLat([lngVal, latVal]);
  } else {
    marker = new maplibregl.Marker().setLngLat([lngVal, latVal]).addTo(map);
  }

  // Fly to location
  map.flyTo({
    center: [lngVal, latVal],
    zoom: 12,
  });
};

const onMapClick = (e) => {
  const { lng: clickedLng, lat: clickedLat } = e.lngLat;
  lat.value = clickedLat;
  lng.value = clickedLng;
  updateMarker(clickedLng, clickedLat);
};

const onInputChange = () => {
  updateMarker(Number(lng.value), Number(lat.value));
};

onMounted(() => {
  map = new maplibregl.Map({
    container: mapContainer.value,
    style: "https://demotiles.maplibre.org/style.json", // Free demo style
    center: [0, 0],
    zoom: 1,
  });

  map.on("click", onMapClick);

  // Initial marker if lat/lng are set (optional, currently 0,0)
  updateMarker(lng.value, lat.value);
});
</script>

<template>
  <div style="display: flex; height: 100vh; flex-direction: column">
    <div style="padding: 10px; background: #f0f0f0">
      <label>
        Latitude:
        <input type="number" v-model="lat" @change="onInputChange" step="any" />
      </label>
      <label style="margin-left: 10px">
        Longitude:
        <input type="number" v-model="lng" @change="onInputChange" step="any" />
      </label>
    </div>
    <div ref="mapContainer" style="flex: 1; width: 100%"></div>
  </div>
</template>

<style>
body {
  margin: 0;
  padding: 0;
}
</style>
