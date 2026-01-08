<template>
	<h1>id : {{ id }}</h1>
</template>

<script setup>
const { id } = useRoute().params;
</script>