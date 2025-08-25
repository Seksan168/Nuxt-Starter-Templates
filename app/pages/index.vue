<template>
    <navbar/>
<h1 class="bg-blue-500 text-white p-4 rounded">
    Hello dev  be ready to build One-aiilab Web Application  </h1>
</template>
<script lang="ts">
import { defineComponent } from 'vue';
import Navbar from '../components/navbar.vue';

export default defineComponent({
  name: 'IndexPage',
  components: {
    Navbar
  }
});
</script>