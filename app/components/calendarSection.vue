<script setup lang="ts">
import useStore from "~/store";
import {storeToRefs} from "pinia";

const { currentPage } = storeToRefs(useStore())
</script>
<template>
  <div class="calendar">
    <AnimatedTitle 
      :show="currentPage === 5" 
      class="calendar__title"
      text="Даты"
    />
    <div class="calendar__container">
      <Calendar />
    </div>
    <div class="calendar__events">
      <p class="calendar__event">
        14.08 - Церемония бракосочетания в ЗАГСе Петроградского района
      </p>
      <a
        class="calendar__address"
        href="https://yandex.ru/maps/?text=%D0%91%D0%BE%D0%BB%D1%8C%D1%88%D0%B0%D1%8F%20%D0%9C%D0%BE%D0%BD%D0%B5%D1%82%D0%BD%D0%B0%D1%8F%20%D1%83%D0%BB%D0%B8%D1%86%D0%B0%2017-19"
        target="_blank"
        rel="noopener noreferrer"
      >
        <span class="calendar__address-text">
          <svg class="calendar__icon" viewBox="0 0 64 64" aria-hidden="true">
            <path
              fill="currentColor"
              d="M32,0C18.746,0,8,10.746,8,24c0,5.219,1.711,10.008,4.555,13.93c0.051,0.094,0.059,0.199,0.117,0.289l16,24
              C29.414,63.332,30.664,64,32,64s2.586-0.668,3.328-1.781l16-24c0.059-0.09,0.066-0.195,0.117-0.289C54.289,34.008,56,29.219,56,24
              C56,10.746,45.254,0,32,0z M32,32c-4.418,0-8-3.582-8-8s3.582-8,8-8s8,3.582,8,8S36.418,32,32,32z"
            />
          </svg>
          Большая Монетная улица 17-19
        </span>
      </a>

      <p class="calendar__event">
        15.08 - Банкет в Усадьбе Таменгонт
      </p>
      <a
        class="calendar__address"
        href="https://yandex.ru/maps/?text=%D0%A6%D0%B5%D0%BD%D1%82%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F%20%D1%83%D0%BB.%2C%2039%D0%91%2C%20%D0%B4.%20%D0%A2%D0%B0%D0%BC%D0%B5%D0%BD%D0%B3%D0%BE%D0%BD%D1%82"
        target="_blank"
        rel="noopener noreferrer"
      >
        <span class="calendar__address-text">
          <svg class="calendar__icon" viewBox="0 0 64 64" aria-hidden="true">
            <path
              fill="currentColor"
              d="M32,0C18.746,0,8,10.746,8,24c0,5.219,1.711,10.008,4.555,13.93c0.051,0.094,0.059,0.199,0.117,0.289l16,24
              C29.414,63.332,30.664,64,32,64s2.586-0.668,3.328-1.781l16-24c0.059-0.09,0.066-0.195,0.117-0.289C54.289,34.008,56,29.219,56,24
              C56,10.746,45.254,0,32,0z M32,32c-4.418,0-8-3.582-8-8s3.582-8,8-8s8,3.582,8,8S36.418,32,32,32z"
            />
          </svg>
          Центральная ул., 39Б, д. Таменгонт
        </span>
      </a>
    </div>
  </div>
</template>
<style lang="scss" scoped>
.calendar {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 24px;
  padding: 16px;
  @include mf-s-breakpoint {
    gap: 48px;
    padding: 32px;
  }

  &__title {
    @include titleFont();
  }

  &__container {
    width: 100%;
    display: flex;
    justify-content: center;
  }

  &__events {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    text-align: center;
    max-width: 720px;
  }

  &__event {
    @include font(16px, 24px, 500);
    color: white;
    @include mf-s-breakpoint {
      @include font(20px, 28px, 500);
    }
  }

  &__address {
    @include font(14px, 20px, 500);
    display: inline-flex;
    color: white;
    text-decoration: underline;
    text-underline-offset: 3px;
    @include mf-s-breakpoint {
      @include font(18px, 24px, 500);
    }
  }

  &__address-text {
    display: inline-flex;
    align-items: center;
  }

  &__icon {
    width: 14px;
    height: 14px;
    margin-right: 8px;
    flex-shrink: 0;
  }
}
</style>