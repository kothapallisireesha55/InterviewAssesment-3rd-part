<template>
  <div class="map-page">
    <!-- Left feature list -->
    <aside class="sidebar">
      <h3>Features in view ({{ featuresInView.length }})</h3>
      <div v-if="loading" class="muted">Loading map...</div>
      <ul class="feature-list">
        <li
          v-for="f in featuresInView"
          :key="f._id"
          class="feature-item"
          @click="selectFeatureFromList(f)"
        >
          <div class="title">{{ f.properties?.name || 'Unknown' }}</div>
          <div class="meta">
            Density: {{ f.properties?.populationDensity || 'N/A' }}
          </div>
        </li>
      </ul>
    </aside>

    <!-- Map -->
    <main class="map-container">
      <div id="map" ref="mapEl"></div>
    </main>

    <!-- Right details card -->
    <aside class="details-card" v-if="selectedFeature">
      <button class="close-btn" @click="clearSelection">✕</button>
      <h3>{{ selectedFeature.properties?.name || 'Unknown' }}</h3>
      <p>
        <strong>Population Density: </strong
        >{{
          selectedFeature.properties?.populationDensity || 'Data not available'
        }}
      </p>
      <p
        v-if="
          selectedFeature.properties &&
          Object.keys(selectedFeature.properties).length
        "
      >
        <strong>All properties:</strong>
      </p>
      <ul class="props-list">
        <li v-for="(val, key) in selectedFeature.properties" :key="key">
          <span class="prop-key">{{ key }}</span
          >: <span class="prop-val">{{ val }}</span>
        </li>
      </ul>
      <div class="actions">
        <button @click="zoomToFeature(selectedFeature)">Zoom to feature</button>
        <button @click="flashFeature(selectedFeature)">Flash highlight</button>
      </div>
    </aside>
  </div>
</template>

<script setup>
import { ref, onMounted, reactive } from 'vue';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';

// Map container ref
const mapEl = ref(null);

// GeoJSON source (real US states with boundaries). Replace with local copy if desired.
const GEOJSON_URL =
  'https://raw.githubusercontent.com/PublicaMundi/MappingAPI/master/data/geojson/us-states.json';

// Full population density lookup (50 states) - reused from earlier
const populationDensityLookup = {
  Alabama: '96.5 people/sq mi',
  Alaska: '1.2 people/sq mi',
  Arizona: '64.5 people/sq mi',
  Arkansas: '58.4 people/sq mi',
  California: '251.7 people/sq mi',
  Colorado: '56.7 people/sq mi',
  Connecticut: '742.6 people/sq mi',
  Delaware: '504.3 people/sq mi',
  Florida: '395.3 people/sq mi',
  Georgia: '172.2 people/sq mi',
  Hawaii: '214.1 people/sq mi',
  Idaho: '22.3 people/sq mi',
  Illinois: '231.6 people/sq mi',
  Indiana: '187.0 people/sq mi',
  Iowa: '55.5 people/sq mi',
  Kansas: '35.6 people/sq mi',
  Kentucky: '113.2 people/sq mi',
  Louisiana: '105.0 people/sq mi',
  Maine: '43.1 people/sq mi',
  Maryland: '608.2 people/sq mi',
  Massachusetts: '890.4 people/sq mi',
  Michigan: '174.8 people/sq mi',
  Minnesota: '71.7 people/sq mi',
  Mississippi: '63.2 people/sq mi',
  Missouri: '105.2 people/sq mi',
  Montana: '7.1 people/sq mi',
  Nebraska: '25.3 people/sq mi',
  Nevada: '29.8 people/sq mi',
  'New Hampshire': '153.0 people/sq mi',
  'New Jersey': '1200.7 people/sq mi',
  'New Mexico': '17.2 people/sq mi',
  'New York': '419.0 people/sq mi',
  'North Carolina': '204.9 people/sq mi',
  'North Dakota': '10.7 people/sq mi',
  Ohio: '287.3 people/sq mi',
  Oklahoma: '57.7 people/sq mi',
  Oregon: '44.0 people/sq mi',
  Pennsylvania: '285.3 people/sq mi',
  'Rhode Island': '1016.0 people/sq mi',
  'South Carolina': '170.0 people/sq mi',
  'South Dakota': '11.7 people/sq mi',
  Tennessee: '155.4 people/sq mi',
  Texas: '106.7 people/sq mi',
  Utah: '39.0 people/sq mi',
  Vermont: '68.0 people/sq mi',
  Virginia: '207.3 people/sq mi',
  Washington: '106.3 people/sq mi',
  'West Virginia': '77.1 people/sq mi',
  Wisconsin: '105.0 people/sq mi',
  Wyoming: '6.0 people/sq mi',
};

// Helpers to normalize property names
function normalizeName(props = {}) {
  return (
    props.name ||
    props.NAME ||
    props.STATE_NAME ||
    props.STATE ||
    props.States ||
    props.Stusps ||
    props.STUSPS ||
    props.STATE_ABBR ||
    null
  );
}
function buildPopupHtml(props = {}) {
  const name = normalizeName(props) || 'Unknown';
  const pd =
    props.populationDensity ||
    populationDensityLookup[name] ||
    'Data not available';
  return `<div style="min-width:140px"><strong>${name}</strong><br/><small>Density: ${pd}</small></div>`;
}

// Reactive UI state
const loading = ref(true);
const featuresInView = reactive([]); // array of GeoJSON Feature objects currently in view
const selectedFeature = ref(null);

let map = null;
let geoLayer = null;
let rawGeoJson = null;

// Utility: set selected feature (object must be the GeoJSON feature)
function setSelectedFeature(featureLayerOrFeature) {
  // Accept either a Leaflet layer (with feature property) or raw feature
  const feature = featureLayerOrFeature?.feature
    ? featureLayerOrFeature.feature
    : featureLayerOrFeature;
  selectedFeature.value = feature;
}

// Zoom to a feature (accepts feature or leaflet layer)
function zoomToFeature(featureOrLayer) {
  let bounds = null;
  if (featureOrLayer.getBounds) {
    bounds = featureOrLayer.getBounds();
  } else if (featureOrLayer.geometry) {
    // create a temporary L.geoJSON to get bounds
    const tmp = L.geoJSON(featureOrLayer);
    bounds = tmp.getBounds();
  }
  if (bounds && bounds.isValid && bounds.isValid()) {
    map.fitBounds(bounds.pad(0.4));
  }
}

// Flash highlight (temporary style change) for selected feature
function flashFeature(feature) {
  // find matching layer in geoLayer and apply style change
  if (!geoLayer) return;
  geoLayer.eachLayer((layer) => {
    if (!layer.feature) return;
    // crude match via feature id or name or geometry
    if (layer.feature === feature || layer.feature === selectedFeature.value) {
      const original = {
        weight: layer.options.weight || 1,
        color: layer.options.color || '#333',
        fillOpacity: layer.options.fillOpacity ?? 0.45,
      };
      layer.setStyle({ weight: 3, color: '#007bff', fillOpacity: 0.7 });
      setTimeout(() => {
        layer.setStyle(original);
      }, 600);
    }
  });
}

// Clear selection
function clearSelection() {
  selectedFeature.value = null;
}

// Select from left list click
function selectFeatureFromList(feature) {
  // feature is raw GeoJSON Feature; find layer and zoom
  // select
  selectedFeature.value = feature;
  // zoom
  zoomToFeature(feature);
  // open popup if layer exists
  if (geoLayer) {
    geoLayer.eachLayer((layer) => {
      if (layer.feature === feature && layer.openPopup) {
        // open after map moves
        setTimeout(() => layer.openPopup(), 300);
      }
    });
  }
}

// Build featuresInView by checking layer.getBounds intersects map.getBounds
function updateFeaturesInView() {
  featuresInView.splice(0, featuresInView.length); // clear array reactively
  if (!geoLayer || !map) return;
  const mapBounds = map.getBounds();
  geoLayer.eachLayer((layer) => {
    if (!layer.feature) return;
    // For polygons, layer.getBounds works; for points, we compare latlngs
    try {
      const layerBounds = layer.getBounds ? layer.getBounds() : null;
      if (layerBounds && layerBounds.isValid && layerBounds.isValid()) {
        if (mapBounds.intersects(layerBounds)) {
          // push raw feature (avoid duplicates)
          featuresInView.push(layer.feature);
        }
      } else if (layer.getLatLng) {
        const latlng = layer.getLatLng();
        if (mapBounds.contains(latlng)) featuresInView.push(layer.feature);
      }
    } catch (err) {
      // ignore layer problems
    }
  });
}

onMounted(async () => {
  if (!mapEl.value) {
    console.error('map container not found');
    return;
  }

  // Create map
  map = L.map(mapEl.value).setView([37.8, -96], 4);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; OpenStreetMap contributors',
  }).addTo(map);

  // load GeoJSON
  try {
    const r = await fetch(GEOJSON_URL);
    rawGeoJson = await r.json();
  } catch (err) {
    console.error('Failed to load geojson', err);
    loading.value = false;
    return;
  }

  // Normalize and attach populationDensity where possible
  rawGeoJson.features.forEach((f, idx) => {
    f.properties = f.properties || {};
    const nm = normalizeName(f.properties);
    if (nm && !f.properties.name) f.properties.name = nm;
    if (!f.properties.populationDensity) {
      const lookupVal = populationDensityLookup[f.properties.name];
      if (lookupVal) f.properties.populationDensity = lookupVal;
      else
        f.properties.populationDensity =
          f.properties.populationDensity || f.properties.density || null;
    }
    // create a small unique id for list keys (in case feature.id absent)
    f._id = f.id ?? `${f.properties.name ?? 'feat'}_${idx}`;
  });

  // Style function
  function style(feature) {
    return {
      color: '#333',
      weight: 1,
      fillColor: '#FFA500',
      fillOpacity: 0.45,
      interactive: true,
    };
  }

  // onEachFeature - attach handlers to each polygon
  function onEachFeature(feature, layer) {
    // bind popup
    const popupHtml = buildPopupHtml(feature.properties || {});
    layer.bindPopup(popupHtml);

    // tooltip
    if (feature.properties?.name)
      layer.bindTooltip(feature.properties.name, { direction: 'center' });

    // Ensure clicking the layer does not let the click fall through to map (so we can distinguish)
    layer.on('click', (e) => {
      // prevent map click listener from clearing selection
      L.DomEvent.stopPropagation(e);
      // set selection (raw feature)
      setSelectedFeature(layer);
      // open popup and zoom
      if (layer.openPopup) layer.openPopup();
      zoomToFeature(layer);
    });

    // Hover
    layer.on('mouseover', function () {
      this.setStyle({ weight: 2, color: '#ff6600' });
    });
    layer.on('mouseout', function () {
      this.setStyle({ weight: 1, color: '#333' });
    });
  }

  // create geoLayer and add to map
  geoLayer = L.geoJSON(rawGeoJson, {
    style,
    onEachFeature,
    interactive: true,
  }).addTo(map);

  // Fit to bounds
  try {
    const bounds = geoLayer.getBounds();
    if (bounds && bounds.isValid && bounds.isValid())
      map.fitBounds(bounds.pad(0.05));
  } catch (e) {
    /* ignore */
  }

  // Map events
  // on load -> compute features in view
  map.on('load', () => {
    updateFeaturesInView();
  });
  // on moveend -> recompute features in view
  map.on('moveend', () => {
    updateFeaturesInView();
  });

  // Clicking the map (outside features) clears selection
  map.on('click', () => {
    clearSelection();
  });

  // initial compute - some browsers don't bubble 'load' in the same way, so call once
  updateFeaturesInView();
  loading.value = false;
});
</script>

<style scoped>
.map-page {
  display: grid;
  grid-template-columns: 260px 1fr 320px;
  grid-gap: 12px;
  height: 100vh;
  align-items: stretch;
  padding: 8px;
  box-sizing: border-box;
  background: #f6f7f9;
  font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue',
    Arial;
}

/* Left sidebar */
.sidebar {
  background: #fff;
  border-radius: 8px;
  padding: 12px;
  box-shadow: 0 6px 12px rgba(20, 20, 30, 0.06);
  overflow-y: auto;
}
.sidebar h3 {
  margin: 0 0 8px 0;
  font-size: 15px;
}
.feature-list {
  list-style: none;
  padding: 0;
  margin: 0;
}
.feature-item {
  padding: 8px;
  border-radius: 6px;
  margin-bottom: 8px;
  cursor: pointer;
  transition: background 0.12s ease;
  border: 1px solid rgba(0, 0, 0, 0.04);
}
.feature-item:hover {
  background: #f3f6ff;
}
.feature-item .title {
  font-weight: 600;
  font-size: 13px;
}
.feature-item .meta {
  font-size: 12px;
  color: #666;
}

/* Map area */
.map-container {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 6px 12px rgba(20, 20, 30, 0.06);
  background: #fff;
}
#map {
  width: 100%;
  height: 100%;
}

/* Right details card */
.details-card {
  background: #fff;
  border-radius: 8px;
  padding: 12px;
  box-shadow: 0 6px 12px rgba(20, 20, 30, 0.06);
  overflow-y: auto;
  position: relative;
}
.close-btn {
  position: absolute;
  right: 10px;
  top: 8px;
  border: none;
  background: transparent;
  font-size: 16px;
  cursor: pointer;
}
.props-list {
  margin: 8px 0 0 0;
  padding: 0;
  list-style: none;
  max-height: 60vh;
  overflow: auto;
}
.props-list li {
  font-size: 13px;
  padding: 4px 0;
  border-bottom: 1px solid #f1f3f5;
}
.prop-key {
  color: #333;
  font-weight: 600;
}
.prop-val {
  color: #444;
  margin-left: 6px;
}

.actions {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}
.actions button {
  padding: 8px 10px;
  border-radius: 6px;
  border: 1px solid rgba(0, 0, 0, 0.08);
  cursor: pointer;
  background: #fff;
}

/* Responsive smaller screen -> stack */
@media (max-width: 1100px) {
  .map-page {
    grid-template-columns: 1fr;
    grid-template-rows: auto 1fr auto;
    padding: 6px;
  }
  .sidebar,
  .details-card {
    order: unset;
    width: 100%;
    max-height: 220px;
  }
  .map-container {
    height: calc(100vh - 460px);
  }
}
</style>
