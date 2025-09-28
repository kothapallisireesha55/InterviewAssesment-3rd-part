<template>
  <div class="app">
    <!-- Map Section -->
    <MapContainer @feature-selected="handleFeatureSelected" />

    <!-- Info Section -->
    <div class="info-cards" v-if="selectedFeature">
      <h2>Feature Details</h2>
      <div class="card">
        <p><strong>Name:</strong> {{ selectedFeature.name }}</p>
        <p>
          <strong>Population Density:</strong>
          {{ selectedFeature.populationDensity }}
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import MapContainer from './components/MapContainer.vue';

// Reactive state for selected feature
const selectedFeature = ref(null);

// Handle event emitted from MapContainer
function handleFeatureSelected(featureProps) {
  selectedFeature.value = featureProps;
}
</script>

<style>
.app {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

#map {
  flex: 1;
}

.info-cards {
  padding: 16px;
  background: #f8f9fa;
  border-top: 1px solid #ddd;
}

.card {
  background: white;
  border-radius: 8px;
  padding: 12px 16px;
  margin-top: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
</style>
