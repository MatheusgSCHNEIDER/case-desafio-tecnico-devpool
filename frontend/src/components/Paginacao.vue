<script setup>

import { computed } from 'vue';

// Cria a ligação bidirecional com v-model:pagina no pai
const pagina = defineModel('pagina', { type: Number, default: 1 });
const paginacao = defineModel('paginacao', { type: Number, default: 3 });
const props = defineProps({
  totalRegistros: {
    type: Number,
    required: true
  }
});

const quantidadePagina = computed(() => {
  return Math.max(1, Math.ceil(props.totalRegistros / props.paginacao));
});



function irParaPagina(novaPagina) {
  if (novaPagina >= 1 && novaPagina <= quantidadePagina.value) {
    pagina.value = novaPagina; // Atualiza o estado no componente pai automaticamente
  }
}



</script>

<template>
    <div v-if="totalRegistros > 0" class="paginacao">
      <label for="pagina">Página: </label>
      <select class="html-select" id="pagina" v-model.number="pagina">
        <option 
        v-for="p in quantidadePagina"
        :key="p"
        :value="p">  
        {{ p }}
        </option>
      </select>
      <span> De: {{ quantidadePagina }}</span>
      <label for="paginacao" class="label-quantidade-paginacao"> Quantidade: </label>
      <select class="html-select" id="paginacao" v-model.number="paginacao">
        <option value="3">3</option>
        <option value="5">5</option>
        <option value="10">10</option>
        <option value="20">20</option>
      </select>
    </div>

</template>

<style scoped>
.paginacao {
  padding-top: 10px;
  justify-content: center;
  text-align: center; 
}

.label-quantidade-paginacao {
  justify-content: right;
  text-align: right;
  padding-left: 5%;
}
</style>