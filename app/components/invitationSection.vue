<script setup lang="ts">
import { storeToRefs } from "pinia";
import useStore from "~/store";
import SectionText from "~/components/SectionText.vue";

const { currentPage } = storeToRefs(useStore());
</script>

<template>
  <div class="invitation">
    <span class="invitation__title">
      <AnimatedTitle
        :show="currentPage === 1"
        class="invitation__title"
        text="Дорогие друзья!"
      />
    </span>
    <SectionText>
      <p>
        Мы счастливы разделить с вами радость неповторимого для нас дня,
        дня нашей свадьбы.
      </p>
      <p>
        Приглашаем вас присоединиться и украсить праздник своим присутствием.
      </p>
    </SectionText>
    <img
      class="invitation__image"
      src="/we5.webp"
      alt="Пара"
      loading="lazy"
    />
  </div>
</template>

<style lang="scss" scoped>
.invitation {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 18px;
  padding: 16px;

  @include mf-s-breakpoint {
    gap: 40px;
    padding: 32px;
  }

  &__title {
    @include titleFont();
    text-align: center;
  }

  &__image {
    width: min(720px);
    border-radius: 16px;
    object-fit: cover;
  }
}
</style>

