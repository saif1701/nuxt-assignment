<template>
	<div class="h-screen mx-4 flex items-center justify-center">
		<div class="flex w-full flex-col items-center justify-center gap-5 p-5 border-2 border-black rounded-2xl">
			<h1 class="text-2xl font-bold uppercase">Multi-Step Form</h1>
			<div class="flex w-full gap-3" v-if="step < 5">
				<button v-for="s in steps" :disabled="s > step" :class="{ active: s <= step }" :key="s"
					@click="goToIdPage(s)"
					class="border rounded bg-blue p-3 leading-none flex-1 disabled:bg-white-500">{{ s
					}}</button>
			</div>

			<div v-if="step === 1" class="w-full">
				<input type="text" placeholder="Name" class="border p-3 rounded flex-1 w-full"
					v-model="formData.name" />
				<p v-if="errors.name" class="text-red-500 text-sm pt-2 text-2xl">{{ errors.name }}</p>
			</div>
			<div v-if="step === 2" class="w-full">
				<input type="text" placeholder="Email" class="border p-3 rounded flex-1 w-full"
					v-model="formData.email" />
				<p v-if="errors.email" class="text-red-500 text-sm pt-2 text-2xl">{{ errors.email }}</p>
			</div>
			<div v-if="step === 3" class="w-full">
				<input type="number" placeholder="Age" class="border p-3 rounded flex-1 w-full"
					v-model="formData.age" />
				<p v-if="errors.age" class="text-red-500 text-sm pt-2 text-2xl">{{ errors.age }}</p>
			</div>
			<div v-if="step === 4" class="w-full">
				<textarea name="review" class="border p-3 rounded flex-1 w-full" rows="3"
					v-model="formData.review"></textarea>
				<p v-if="errors.review" class="text-red-500 text-sm pt-2 text-2xl">{{ errors.review }}</p>
			</div>

			<div v-if="step === 5" class="w-full">
				<h2 class="text-xl font-bold mb-4">Review Your Information</h2>
				<p><strong>Name:</strong> {{ formData.name }}</p>
				<p><strong>Email:</strong> {{ formData.email }}</p>
				<p><strong>Age:</strong> {{ formData.age }}</p>
				<p><strong>Review:</strong> {{ formData.review }}</p>
			</div>

			<div class="flex justify-between w-full">
				<button v-if="step > 1" class="border p-3 rounded" @click="prev">Back</button>
				<button v-if="step < 5" class="border p-3 rounded" @click="next">Next</button>
				<button v-if="step === 5" class="border p-3 rounded" @click="submit">Submit</button>
			</div>

		</div>
	</div>
</template>

<script setup>
import { useRoute, useRouter } from 'vue-router';
import { computed } from 'vue';
const route = useRoute();
const router = useRouter();


const formData = reactive({
	name: '',
	email: '',
	age: '',
	review: ''
});

const errors = reactive({
	name: '',
	email: '',
	age: '',
	review: ''
})
// const stepEnable = ref(1);
watch(formData, () => {
	// console.log(formData);
	localStorage.setItem('formData', JSON.stringify(formData));
}, {
	deep: true
})
const steps = [1, 2, 3, 4];
const step = computed(() => {
	return parseInt(route.query.step) || 1;
});

console.log(step.value);


onMounted(() => {
	const savedData = localStorage.getItem('formData');
	if (savedData) {
		Object.assign(formData, JSON.parse(savedData));
	}
})

const goToIdPage = (id) => {
	router.push(`/form?step=${id}`);
};

const next = () => {
	if (!validateStep()) {
		return
	}
	if (step.value < 5) {
		goToIdPage(step.value + 1);
		console.log('Next step', steps.includes(step.value));
	}
};

const prev = () => {
	if (step.value > 1) {
		goToIdPage(step.value - 1);
	}
};

/* -----------------------
   Validation per step
------------------------ */
const validateStep = () => {
	errors.name = errors.email = errors.age = errors.review = ''
	if (step.value === 1) {

		if (!formData.name.trim()) {
			errors.name = 'Name is required'
			return false
		}
		return true;
	}
	if (step.value === 2) {
		if (!formData.email.trim()) {
			errors.email = 'Email is required'
			return false
		}

		if (!/^\S+@\S+\.\S+$/.test(formData.email)) {
			errors.email = 'Email is not valid'
			return false
		}

		return true
	}
	if (step.value === 3) {
		const age = Number(formData.age)

		if (!formData.age) {
			errors.age = 'Age is required'
			return false
		}
		if (age < 0) {
			errors.age = 'Age must be a positive number'
			return false
		}
		return true
	}
	if (step.value === 4) {
		if (!formData.review.trim()) {
			errors.review = 'Review is required'
			return false
		}
		return true
	}
}

const submit = () => {
	// if (!validateStep()) return;
	console.log('Form submitted:', formData);
	alert('Form submitted successfully!');
	localStorage.removeItem('formData');
	formData.name = '';
	formData.email = '';
	formData.age = '';
	formData.review = '';
	goToIdPage(1);


}
</script>

<style scoped>
button {
	background-color: #ddd;
}

button:disabled {
	cursor: not-allowed;
	opacity: 0.6;
}
</style>