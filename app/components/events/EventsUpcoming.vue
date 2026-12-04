<template>
  <section class="events-upcoming">
    <div class="events-upcoming__wrapper">
      <div class="events-upcoming__container">
        <h2 class="events-upcoming__title section-title">Мероприятия</h2>

        <TheSwiper
          :component="EventCard"
          :list="list"
          class="events-upcoming__swiper"
        />

        <a href="#" class="events-upcoming__link link">Смотреть все</a>
      </div>
    </div>
  </section>
</template>

<script setup>
  import { EventCard } from "#components";

  const list = ref([]);
  const URL = `${useRequestURL().origin}/json/events.json`;

  const { data } = await useAsyncData(`events-upcoming`, () => {
    return $fetch(URL);
  });
  
  if (data?.value) list.value = data.value;
</script>

<style lang="less">
  .events-upcoming {
    
    &__container {
      .container(); 
    }
    &__title {
      margin-bottom: 40px; 
    }
    &__link {
      display: block;
      margin-top: 40px; 
      text-align: right; 
      font-weight: 600;
      color: @black;
      text-decoration: none;
      
      &:hover {
        color: @red; 
      }
    }
  }
</style>