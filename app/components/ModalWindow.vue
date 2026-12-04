<template>
  <ClientOnly>
    <teleport to="body">
      <div v-if="isActive" class="modal-window">
        <div class="modal-window__wrapper">
          
          <!-- Кнопка закрытия вынесена за пределы (как в старом проекте) -->
          <div class="modal-window__sticky-close">
            <button
              type="button"
              title="Закрыть"
              class="modal-window__x-btn x-btn"
              @click="close"
            >
              <SvgIcon class="x-btn__icon" name="x" width="14" height="14" />
            </button>
          </div>

          <div class="modal-window__container">
            <!-- Заголовок с отрицательным отступом -->
            <h2 class="modal-window__title" v-html="title"></h2>
            
            <!-- Слот для формы -->
            <slot></slot>
          </div>
          
        </div>
      </div>
    </teleport>
  </ClientOnly>
</template>

<script setup>
  const props = defineProps({
    name: {
      type: String,
      required: true,
    },
    title: {
      type: String,
      default: "",
    },
  });

  const store = useStore();
  
  const isActive = computed(() => {
    return props.name ? store.modal[props.name] : null;
  });

  const close = () => {
    if (props.name) store.closeModal(props.name);
  };
</script>

<style lang="less">
  .modal-window {
    box-sizing: border-box;
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    padding: 90px 40px 50px;
    background: rgba(28, 27, 27, 0.4); /* Затемнение */
    backdrop-filter: blur(50px); /* Размытие фона (как в старом проекте) */
    overflow-y: auto;
    z-index: 110;

    @media @bw1020 {
      padding: 60px 20px 40px;
    }
    @media @bw768 {
      padding: 40px 15px 30px;
    }
    
    &__wrapper {
      box-sizing: border-box;
      position: relative;
      display: flex;
      flex-direction: column;
      max-width: 1210px;
      width: 100%;
      margin: auto;
      background-color: @gray; /* Серый фон, как в старом проекте */
      background-image: url("@/assets/images/noise.png"); /* Текстура шума */
      background-blend-mode: multiply; 
      background-position: 0 0;
      background-size: auto, 100% auto;
      background-repeat: repeat, repeat-y;
    }

    &__sticky-close {
      position: sticky;
      top: 0;
      align-self: flex-end;
      width: 0;
      height: 0;
    }

    /* Кнопка закрытия (вынесена вправо-вверх) */
    &__x-btn {
      position: absolute;
      top: -15px; /* Немного поднимаем над контейнером */
      right: -15px;
      z-index: 10;
      
      @media @bw768 {
        top: 10px;
        right: 10px;
      }
    }

    /* Контейнер для контента */
    &__container {
      box-sizing: border-box;
      max-width: 1040px;
      width: 100%;
      margin: 0 auto;
      padding: 0 40px 40px;

      @media @bw768 {
        padding: 40px 20px 20px;
      }
    }

    /* Заголовок (черная плашка, вылезающая вверх) */
    &__title {
      position: relative;
      margin: -40px 0 70px; /* Отрицательный отступ сверху! */
      padding: 10px 85px;
      max-width: 595px;
      width: 100%;
      background-color: @black;
      text-transform: uppercase;
      font-weight: 400;
      font-family: @font2; /* Шрифт Lora */
      font-size: 22px;
      line-height: 1.36;
      color: @white;
      letter-spacing: 0.02em;
      z-index: 1;

      @media @bw1020 {
        margin: -60px -20px 50px; /* Адаптив для средних экранов */
        max-width: 463px;
        padding: 10px 17px;
      }

      @media @bw768 {
        margin: -20px 0 40px;
        font-size: 16px;
        padding: 10px 20px;
        line-height: 19px;
      }
    }
  }

  /* Стили для самой кнопки-крестика */
  .x-btn {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 40px;
    height: 40px;
    padding: 0;
    border: none;
    border-radius: 50%;
    background-color: @black;
    cursor: pointer;
    transition: background-color 0.2s, transform 0.2s;

    &:hover {
      background-color: @red;
      transform: scale(1.1);
    }

    @media @bw768 {
      width: 30px;
      height: 30px;
    }
  }
</style>