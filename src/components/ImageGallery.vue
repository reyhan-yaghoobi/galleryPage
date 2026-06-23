<script setup>
import {computed, onMounted, ref} from "vue";


const images = ref([])

const columns = computed(function () {
  const cols = [[], [], []]

  images.value.forEach(function (img, index) {
    const colIndex = Math.floor(index / 5) % 3
    cols[colIndex].push(img)
  })
  return cols
})


const loading = ref(false)

const shimmerCount = ref(15)

const shimmerHeights = ref([])

function generateShimmerHeights() {
  for (let i = 0; i < shimmerCount.value; i++) {
    const height = getHeight()
    shimmerHeights.value.push(height)
  }
}

const colors = [
  "7c73e6",
  "FFD6A5",
  "f70776",
  "ff6f3c",
  "9BF6FF",
  "A0C4FF",
  "BDB2FF",
  "FFC6FF",
  "c24d2c",
  "00ad7c",
  "843b62",
  "45969b",
]

const captions = [
  "Travel",
  "sky",
  "Art",
  "Technology",
  "photography",
  "Reyhan",
  "sea",
]

const fonts = [
  "bitter",
  "cairo",
  "comfortaa",
  "cookie",
  "dosis",
  "gotham",
  "lobster",
  "marhey",
  "pacifico",
  "poppins",
  "quicksand",
  "qwigley",
  'satisfy',
  "ubuntu"
]

function createRandom(length) {
  return (Math.floor(Math.random() * length).toString())
}

function getHeight() {
  return Math.floor(Math.random() * 400) + 300
}

function isMoreTwenyPrecentChance() {
  return Math.random() > 0.2
}

async function getImages() {
  try {

    const height = getHeight()
    const bg = isMoreTwenyPrecentChance() ? colors[createRandom(colors.length)] : null
    const txt = isMoreTwenyPrecentChance() ? captions[createRandom(captions.length)] : null
    const fontFamily = isMoreTwenyPrecentChance() ? fonts[createRandom(fonts.length)] : null

    let url = `https://dummyjson.com/image/400x${height}`

    if (bg !== null) {
      url += `/${bg}/ffffff`
    }

    const parameters = []

    if (txt !== null) {
      parameters.push(`text=${txt}`)
    }

    if (fontFamily !== null) {
      parameters.push(`fontFamily=${fontFamily}`)
    }

    if (parameters.length !== 0) {
      url += `?${parameters.join("&")}`
    }

    const response = await fetch(url)
    const blob = await response.blob()

    return {
      url: URL.createObjectURL(blob),
    }
  } catch (error) {
    console.log(error)
  }
}

async function loadImages() {
  loading.value = true

  try {
    const promises = []

    for (let i = 0; i < 15; i++) {
      promises.push(getImages());
    }

    const res = await Promise.all(promises)

    images.value = [...images.value, ...res]
  } finally {
    loading.value = false
  }
}

onMounted(function () {
  generateShimmerHeights()

  loadImages()

  const observer = new IntersectionObserver(function (entries) {
    if (entries[0].isIntersecting) {
      loadImages()
    }
  },{
    rootMargin:"700px"
  })

  observer.observe(document.querySelector('.gallery__button-wrapper'))
})

</script>

<template>
  <div class="gallery">
    <h1 class="gallery__title">Image Gallery</h1>

    <div class="gallery__grid">
      <div class="gallery__col" v-for="(col, colIndex) in columns" :key="colIndex">

        <div v-for="(image, index) in col" :key="index" class="gallery__item">
          <div class="gallery__image-wrapper">
            <img :src="image.url" :alt="image.url" class="gallery__image"/>
          </div>
        </div>

        <div
            v-if="loading"
            v-for="(index) in shimmerCount"
            :key="index"
            class="gallery__item"
        >

          <div class="gallery__image-wrapper shimmer animate" :style="{ height: shimmerHeights[index] + 'px' }"></div>
        </div>

      </div>

    </div>

    <div class="gallery__button-wrapper">
    </div>
  </div>

</template>

