<script setup>
import { ref, onMounted, computed } from 'vue';
import MapComponent from './components/Map.vue';

const signalements = ref([]);
const filtreStatut = ref('tous');

const newSignalement = ref({
  titre: '',
  description: '',
  latitude: 48.8566,
  longitude: 2.3522,
  status: 'ouvert'
});

/* =============================
   FETCH SIGNALEMENTS
============================= */
const fetchSignalements = async () => {
  try {
    const res = await fetch('http://127.0.0.1:8000/api/signalements');
    signalements.value = await res.json();
  } catch (e) {
    console.error(e);
  }
};

/* =============================
   CREATION
============================= */
const handleSubmit = async () => {
  try {
    const res = await fetch('http://127.0.0.1:8000/api/signalements', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(newSignalement.value)
    });

    if (res.ok) {
      await fetchSignalements();

      newSignalement.value = {
        titre: '',
        description: '',
        latitude: 48.8566,
        longitude: 2.3522,
        status: 'ouvert'
      };
    }

  } catch (e) {
    console.error(e);
  }
};

/* =============================
   UPDATE STATUS ⭐ CORRIGÉ
============================= */
const updateStatus = async (event, signalement) => {
  try {
    const newStatus = event.target.value;

    await fetch(`http://127.0.0.1:8000/api/signalements/${signalement.id}`, {
      method: 'PATCH',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        status: newStatus
      })
    });

    await fetchSignalements();

  } catch (e) {
    console.error(e);
  }
};

/* =============================
   DELETE
============================= */
const deleteSignalement = async (signalement) => {
  if (!confirm(`Supprimer "${signalement.titre}" ?`)) return;

  try {
    await fetch(
      `http://127.0.0.1:8000/api/signalements/${signalement.id}`,
      { method: 'DELETE' }
    );

    await fetchSignalements();

  } catch (e) {
    console.error(e);
  }
};

/* =============================
   FILTRE
============================= */
const signalementsFiltres = computed(() => {
  if (filtreStatut.value === 'tous') return signalements.value;

  return signalements.value.filter(
    s => s.status === filtreStatut.value
  );
});

onMounted(fetchSignalements);
</script>

<template>
  
  <div class="container">

    <h1>Civic Tracker</h1>

    <!-- FORM -->
    <form @submit.prevent="handleSubmit" class="card">
      <h2>Ajouter un signalement</h2>

      <input v-model="newSignalement.titre" placeholder="Titre" required />
      <textarea v-model="newSignalement.description" placeholder="Description" required />

      <div class="coords">
        <input type="number" step="any" v-model="newSignalement.latitude" placeholder="Latitude" />
        <input type="number" step="any" v-model="newSignalement.longitude" placeholder="Longitude" />
      </div>

      <button type="submit">Signaler</button>
    </form>

    <hr>

    <h2>Carte</h2>
    <MapComponent :signalements="signalements" />

    <hr>

    <h2>Liste des signalements</h2>

    <div class="filters">
      <button @click="filtreStatut='tous'">Tous</button>
      <button @click="filtreStatut='ouvert'">Ouverts</button>
      <button @click="filtreStatut='en cours'">En cours</button>
      <button @click="filtreStatut='résolu'">Résolus</button>
    </div>

    <ul>
      <li v-for="s in signalementsFiltres" :key="s.id">

        <strong>{{ s.titre }}</strong>

        <div class="actions">
          <select :value="s.status" @change="updateStatus($event, s)">
            <option value="ouvert">Ouvert</option>
            <option value="en cours">En cours</option>
            <option value="résolu">Résolu</option>
          </select>

          <button class="delete" @click="deleteSignalement(s)">
            Supprimer
          </button>
        </div>

        <p>{{ s.description }}</p>

      </li>
    </ul>

  </div>
</template>

<style>
.container{
  font-family:sans-serif;
  padding:20px;
  background:#f4f6f9;
}

.card{
  background:white;
  padding:20px;
  border-radius:10px;
  margin-bottom:20px;
}

input, textarea{
  width:100%;
  padding:8px;
  margin-bottom:10px;
}

button{
  padding:8px 15px;
  border:none;
  background:#3498db;
  color:white;
  border-radius:6px;
  cursor:pointer;
}

.filters button{
  margin-right:10px;
}

.actions{
  display:flex;
  gap:10px;
}

.delete{
  background:#e74c3c;
}
</style>