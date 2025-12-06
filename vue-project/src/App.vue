<script setup>
import { ref } from 'vue';
import html2canvas from 'html2canvas'; // Import the library

const gridRef = ref(null); // Create a reference for the HTML element

const myFav = ref([
  { id: 1, name: '1. Dragon Quest Dai', img:'../public/daiManga.jpg' },
  { id: 2, name: '2. Hoshin Engi', img: '../public/hoshinEngiManga.jpg' },
  { id: 3, name: '3. Toriko', img: '../public/torikoManga.jpg' },
  { id: 4, name: '4. Saint Seiya', img: '../public/seiyaManga.jpg' },
  { id: 5, name: '5. Katekyo Hitman Reborn', img: '../public/hitmanRebornManga.jpg' },
  { id: 6, name: '6. Beet The Vandel Buster', img: '../public/boukenOuBeetManga.jpg' },
  { id: 7, name: '7. Rurouni Kenshin', img: '../public/rurouniKenshinManga.jpg' },
  { id: 8, name: '8. One Piece', img: '../public/onePieceManga.jpg' },
  { id: 9, name: '9. Naruto', img: '../public/narutoManga.jpg' },
]);

// The Download Function
const downloadGrid = async () => {
  if (gridRef.value) {
    const canvas = await html2canvas(gridRef.value, { useCORS: true });
    const link = document.createElement('a');
    link.download = 'my-3x3.png';
    link.href = canvas.toDataURL();
    link.click();
  }
};
</script>

<template>
  <div class="wrapper">
    <button @click="downloadGrid" class="btn">📸 Download</button>

    <div ref="gridRef" class="grid-container">
      <div v-for="anime in myFav" :key="anime.id" class="card">
        <img :src="anime.img" :alt="anime.name" crossorigin="anonymous">
        <div class="overlay">{{ anime.name }}</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 1. The Wrapper for the whole area (Button + Grid) */
.wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 20px;
}

/* 2. The Download Button styling */
.btn {
  margin-bottom: 20px;
  padding: 10px 20px;
  background-color: #1DA1F2; /* Twitter Blue */
  color: white;
  border: none;
  border-radius: 20px;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s;
  font-family: sans-serif;
}

.btn:hover {
  transform: scale(1.05);
}

/* 3. The Grid Container */
.grid-container {
  display: grid;
  /* Still 3 columns! */
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  max-width: 500px; 
  margin: 0 auto;
  background: white; /* Important for the screenshot border */
  padding: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1); /* Optional: Adds a nice shadow */
}

/* 4. The Individual Manga Card */
.card {
  position: relative;
  aspect-ratio: 2 / 3; 
  overflow: hidden;
  cursor: pointer;
  border-radius: 4px;
}

/* 5. The Image itself */
.card img {
  width: 100%;
  height: 100%;
  object-fit: cover; /* Ensures it fills the 2/3 box perfectly */
  display: block;
}

/* 6. The Text Overlay */
.overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 6px;
  text-align: center;
  font-weight: bold;
  font-size: 0.85rem;
  font-family: sans-serif;
}
</style>