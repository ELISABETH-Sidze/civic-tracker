<template>
  <div id="map" class="map-container"></div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, watch, ref } from 'vue';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';

// On crée une icône personnalisée pour éviter TOUS les problèmes de chemin
const markerIcon = L.icon({
  iconUrl: '/images/marker-icon.png',
  shadowUrl: '/images/marker-shadow.png',
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
  shadowSize: [41, 41]
});

// Pour envoyer les coordonnées au parent
const emit = defineEmits(['map-clicked']);

const props = defineProps({
  signalements: Array,
});

let map = null;
const markers = ref([]);
let clickMarker = null; // Pour le marqueur de sélection

onMounted(() => {
  map = L.map('map').setView([48.8566, 2.3522], 13);
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
  }).addTo(map);

  // --- FONCTIONNALITÉ PRINCIPALE : CLIQUER POUR PLACER UN MARQUEUR ---
  map.on('click', function(e) {
    const { lat, lng } = e.latlng;
    
    // Si un marqueur de sélection existe déjà, on le supprime
    if (clickMarker) {
      map.removeLayer(clickMarker);
    }
    
    // On ajoute le nouveau marqueur à l'endroit cliqué
    clickMarker = L.marker([lat, lng], { icon: markerIcon }).addTo(map);
    
    // On envoie les coordonnées au composant parent (App.vue)
    emit('map-clicked', { latitude: lat, longitude: lng });
  });
});

// Fonction pour mettre à jour les marqueurs des signalements
const updateMarkers = () => {
  // On efface les anciens marqueurs
  markers.value.forEach(marker => map.removeLayer(marker));
  markers.value = [];

  // On ajoute les nouveaux
  props.signalements.forEach(signalement => {
    const marker = L.marker([signalement.latitude, signalement.longitude], { icon: markerIcon })
      .addTo(map)
      .bindPopup(`<b>${signalement.titre}</b><br>${signalement.description}<br><i>Status: ${signalement.status}</i>`);
    markers.value.push(marker);
  });

  // On centre la carte sur les marqueurs
  if (markers.value.length > 0) {
    const group = new L.featureGroup(markers.value);
    map.fitBounds(group.getBounds().pad(0.1));
  }
};

// On surveille les changements de signalements
watch(() => props.signalements, updateMarkers, { deep: true });

// Nettoyage
onBeforeUnmount(() => {
  if (map) {
    map.remove();
  }
});
</script>

<style scoped>
.map-container {
  height: 500px;
  width: 100%;
  border-radius: 8px;
  border: 1px solid #ddd;
  cursor: crosshair;
}
</style>