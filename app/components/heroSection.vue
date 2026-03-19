<script setup lang="ts">
import {storeToRefs} from "pinia";
import useStore from "~/store";

const {currentPage} = storeToRefs(useStore())
</script>
<template>
  <div class="hero" :class="{ 'hero_visible': currentPage === 0 }">
    <div class="hero__container">
      <div class="hero__container-top">
        <span class="hero__pretitle hero__pretitle_step-1">Вы приглашены</span>
        <span class="hero__pretitle hero__pretitle_small hero__pretitle_step-2">на главную свадьбу 2026 года</span>
      </div>
      <div class="hero__container-center hero__block-step-3">
        <AnimatedTitle
          :show="currentPage === 0"
          class="hero__title"
          :appear="true"
          text="Даниил"
        />

        <AnimatedTitle
          :show="currentPage === 0"
          class="hero__title hero__title_small"
          :appear="true"
          text="&"
        />

        <AnimatedTitle
          :show="currentPage === 0"
          class="hero__title"
          :appear="true"
          text="Екатерина"
        />
      </div>
      <div class="hero__container-bottom hero__block-step-4">
        15 <span>Августа</span> 2026
      </div>
    </div>
  </div>
</template>
<style lang="scss" scoped>
.hero {

  &__container {
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    pointer-events: none;

    &-top {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    &-center {
      margin-top: 64px;
      display: flex;
      flex-direction: column;
      gap: 16px;
      align-items: center;
      opacity: 0;
      transform: translateY(14px);
      transition: opacity 0.55s ease, transform 0.55s ease;
    }

    &-bottom {
      margin-top: 64px;
      text-align: center;
      opacity: 0;
      transform: translateY(14px);
      transition: opacity 0.55s ease, transform 0.55s ease;
    }
  }

  &__pretitle {
    @include font(32px, 36px, 400);
    text-align: center;
    opacity: 0;
    transform: translateY(14px);
    transition: opacity 0.55s ease, transform 0.55s ease;

    &_small {
      @include font(24px, 28px, 400);
    }
  }

  &__title {
    @include titleFont();


    &_small {
      @include titleFontSmall();
    }
  }

  &_visible {
    .hero__pretitle_step-1 {
      opacity: 1;
      transform: translateY(0);
      transition-delay: 0.1s;
    }

    .hero__pretitle_step-2 {
      opacity: 1;
      transform: translateY(0);
      transition-delay: 0.5s;
    }

    .hero__block-step-3 {
      opacity: 1;
      transform: translateY(0);
      transition-delay: 0.9s;
    }

    .hero__block-step-4 {
      opacity: 1;
      transform: translateY(0);
      transition-delay: 1.3s;
    }
  }
}
</style>