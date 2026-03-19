<script setup lang="ts">
import backgroundVideo from "~/assets/video/videoDesk.MP4";
import backgroundVideoMob from "~/assets/video/videoMob.MP4";

const screenWidth = ref(0)
const isVideoLoaded = ref(false)
const isMusicStarted = ref(false)
const isEnvelopeVisible = ref(true)
const isEnvelopeOpening = ref(false)
const isStartingMusic = ref(false)
const isMusicError = ref(false)
const videoRef = ref<HTMLVideoElement | null>(null)
const vid2 = ref<HTMLVideoElement | null>(null)
const audioRef = ref<HTMLAudioElement | null>(null)
let fallbackAudio: HTMLAudioElement | null = null

const handleResize = () => {
  screenWidth.value = window.innerWidth
}

const handleVideoLoaded = () => {
  isVideoLoaded.value = true
}

const openEnvelopeAnimation = () => {
  if (isEnvelopeOpening.value) return

  isEnvelopeOpening.value = true
  window.setTimeout(() => {
    isEnvelopeVisible.value = false
  }, 2300)
}

const onSealPress = () => {
  if (isStartingMusic.value || isEnvelopeOpening.value || isMusicStarted.value) return

  isStartingMusic.value = true
  isMusicError.value = false
  openEnvelopeAnimation()

  const tryPlay = async () => {
    const primaryAudio = audioRef.value
    if (primaryAudio) {
      primaryAudio.muted = false
      primaryAudio.volume = 1
      try {
        await primaryAudio.play()
        isMusicStarted.value = true
        return
      } catch {
        // Пробуем резервный способ ниже.
      }
    }

    if (!fallbackAudio) {
      fallbackAudio = new Audio("/music/mendelson-svadebnyjj-marsh.mp3")
      fallbackAudio.loop = true
      fallbackAudio.preload = "auto"
    }

    try {
      fallbackAudio.muted = false
      fallbackAudio.volume = 1
      await fallbackAudio.play()
      isMusicStarted.value = true
    } catch {
      isMusicStarted.value = false
      isMusicError.value = true
    } finally {
      isStartingMusic.value = false
    }
  }

  void tryPlay()
}

onMounted(() => {
  handleResize()
  window.addEventListener("resize", handleResize)

  // Ждём загрузки видео
  nextTick(() => {
    const currentVideo = screenWidth.value > 1024 ? videoRef.value : vid2.value
    if (currentVideo) {
      if (currentVideo.readyState >= 3) {
        // Видео уже загружено
        isVideoLoaded.value = true
      } else {
        currentVideo.addEventListener('canplay', handleVideoLoaded, { once: true })
        currentVideo.addEventListener('loadeddata', handleVideoLoaded, { once: true })
      }
    }
  })
})

onUnmounted(() => {
  window.removeEventListener("resize", handleResize)
})
</script>
<template>
  <div class="layout">
    <div class="layout__container">
      <audio
        ref="audioRef"
        src="/music/mendelson-svadebnyjj-marsh.mp3"
        loop
        preload="auto"
      />

      <Transition name="loader-fade">
        <div
          v-if="isEnvelopeVisible"
          class="layout__music-overlay"
          :class="{ 'layout__music-overlay_open': isEnvelopeOpening }"
        >
          <div class="layout__envelope-part layout__envelope-part_top"></div>
          <div class="layout__envelope-part layout__envelope-part_bottom"></div>
          <button
            class="layout__seal-button"
            type="button"
            :disabled="isStartingMusic"
            aria-label="Открыть приглашение"
            @pointerdown.prevent="onSealPress"
          ></button>
          <p v-if="isMusicError" class="layout__music-hint">
            Не удалось включить музыку. Нажмите на печать еще раз.
          </p>
        </div>
      </Transition>

      <!-- Лоадер -->
      <Transition name="loader-fade">
        <div v-if="!isVideoLoaded" class="layout__loader">
          <div class="layout__loader-spinner"></div>
        </div>
      </Transition>

      <video
          v-if="screenWidth > 1024"
          ref="videoRef"
          class="layout__background-video"
          :src="backgroundVideo"
          autoplay
          muted
          playsinline
          loop
          preload="auto"
          @canplay="handleVideoLoaded"
          @loadeddata="handleVideoLoaded"
      ></video>
      <video
          v-else
          ref="vid2"
          class="layout__background-video"
          :src="backgroundVideoMob"
          autoplay
          muted
          playsinline
          loop
          preload="auto"
          @canplay="handleVideoLoaded"
          @loadeddata="handleVideoLoaded"
      ></video>
      <div class="content" :class="{ 'content_visible': isVideoLoaded && !isEnvelopeVisible }">
        <div class="content__container container">
          <div
              class="content__sections-wrapper"
              :class="['show']"
          >
            <slot></slot>
          </div>
        </div>
      </div>
    </div>
  </div>
</template><style lang="scss" scoped>

.layout {
  height: 100%;
  overflow: hidden;
  background-color: #000;

  &__container {
    height: 100%;
    backdrop-filter: blur(10px);
    position: relative;
    overflow: hidden;
    background-color: #000;
  }

  &__loader {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: #000;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
  }

  &__music-overlay {
    position: absolute;
    inset: 0;
    z-index: 1100;
    overflow: hidden;
    pointer-events: auto;
  }

  &__music-overlay_open {
    .layout__envelope-part_top {
      transform: translateY(-115%);
    }

    .layout__envelope-part_bottom {
      transform: translateY(115%);
    }

    .layout__seal-button {
      opacity: 0;
      transform: translate(-50%, -50%) scale(0.8);
    }
  }

  &__envelope-part {
    position: absolute;
    left: 0;
    width: 100%;
    height: 50%;
    background: linear-gradient(180deg, #f7f2e9 0%, #e5ddcf 100%);
    box-shadow: inset 0 0 0 1px rgba(40, 20, 8, 0.12);
    transition: transform 2.3s cubic-bezier(0.22, 1, 0.36, 1);
    will-change: transform;
    pointer-events: none;
  }

  &__envelope-part_top {
    top: 0;
    border-bottom: 1px solid rgba(57, 34, 20, 0.2);
    z-index: 2;
  }

  &__envelope-part_bottom {
    bottom: 0;
    border-top: 1px solid rgba(57, 34, 20, 0.2);
    background: linear-gradient(180deg, #ece3d5 0%, #ddd2c2 100%);
    z-index: 1;
  }

  &__seal-button {
    position: absolute;
    left: 50%;
    top: 50%;
    z-index: 4;
    width: 136px;
    height: 136px;
    border: 0;
    border-radius: 50%;
    background: transparent url("/icons/heart.png") center / cover no-repeat;
    cursor: pointer;
    transform: translate(-50%, -50%);
    transition: opacity 0.25s ease, transform 2.3s cubic-bezier(0.22, 1, 0.36, 1);
    pointer-events: auto;

    &:hover {
      transform: translate(-50%, -50%) scale(1.03);
    }

    &:active {
      transform: translate(-50%, -50%) scale(0.98);
    }

    &:disabled {
      cursor: progress;
    }
  }

  &__music-hint {
    position: absolute;
    left: 50%;
    top: calc(50% + 92px);
    z-index: 5;
    transform: translateX(-50%);
    margin: 0;
    padding: 6px 10px;
    border-radius: 8px;
    background: rgba(0, 0, 0, 0.45);
    color: #fff;
    font-size: 13px;
    line-height: 1.25;
    white-space: nowrap;
    pointer-events: none;
  }

  &__loader-spinner {
    width: 48px;
    height: 48px;
    border: 3px solid rgba(255, 255, 255, 0.2);
    border-top-color: #ffffff;
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }

  &__background-video {
    position: absolute;
    top: 50%;
    left: 50%;
    min-width: 100%;
    min-height: 100%;
    width: 100%;
    height: 100%;
    transform: translate(-50%, -50%);
    z-index: 0;
    object-fit: cover;
    object-position: center;
  }
}

.header {
  display: flex;
  justify-content: center;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  background-color: transparent;

  &__container {
    display: flex;
    padding: 16px 0;
    gap: 16px;
    background-color: transparent;
  }
}

.content {
  height: 100%;
  position: relative;
  z-index: 1;
  opacity: 0;
  transition: opacity 0.6s ease-in;

  &_visible {
    opacity: 1;
  }

  &__container {
    position: relative;
    height: 100%;
    padding-top: 16px;
    padding-bottom: 16px;
    @include mf-s-breakpoint{
      padding-top: 64px;
      padding-bottom: 64px;
    }


  }
  &__sections-wrapper {
    position: relative;
    perspective: 1500px;
    perspective-origin: center center;
    transform-style: preserve-3d;
    height: 100%;
    width: 100%;
    opacity: 0;
    transition: opacity 0.8s ease-out;

    &.show {
      opacity: 1;
    }
  }
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.loader-fade-enter-active,
.loader-fade-leave-active {
  transition: opacity 0.4s ease;
}

.loader-fade-enter-from,
.loader-fade-leave-to {
  opacity: 0;
}
</style>
