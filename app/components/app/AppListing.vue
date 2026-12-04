<template>
  <section class="app-listing">
    <div class="app-listing__container container">
      <h1 class="app-listing__title section-title">{{ title }}</h1>
      
      <div class="app-listing__list">
        <slot />
      </div>
      
      <button type="button" class="more-btn app-listing__more-btn">
        Показать всё
        <SvgIcon class="more-btn__arrow" name="arrow_down" width="62" height="92" />
      </button>
    </div>
  </section>
</template>

<script setup>
  const props = defineProps({
    title: { type: String, default: "" },
  });
</script>

<style lang="less">
  .app-listing {
    width: 100%;
    padding-top: 40px;
    padding-bottom: 80px;

    &__container {
      /* Класс container берет настройки из вашего mixins.less (max-width, padding) */
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    &__title {
      margin-top: 40px;
      margin-bottom: 60px;
      text-align: center;
    }

    &__list {
      display: flex;
      flex-wrap: wrap;
      justify-content: flex-start;
      width: 100%;
      margin-bottom: 60px;
      gap: 40px; /* Расстояние между карточками */
    }

    &__more-btn {
      margin-top: 20px;
    }
  }
</style>