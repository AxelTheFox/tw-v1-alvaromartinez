<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
const fechaFestival = new Date('2027-07-17T18:00:00').getTime()
const tiempo = ref({ dias: 0, horas: 0, minutos: 0, segundos: 0 })
let intervalo

const actualizarCuentaAtras = () => {
    const diferencia = fechaFestival - new Date().getTime()
    if (diferencia <= 0) {
        clearInterval(intervalo)
        return
    }

    tiempo.value.dias = Math.floor(diferencia / (1000 * 60 * 60 * 24))
    tiempo.value.horas = Math.floor(diferencia / (1000 * 60 * 60) % 24)
    tiempo.value.minutos = Math.floor(diferencia / (1000 * 60) % 60)
    tiempo.value.segundos = Math.floor(diferencia / 1000 % 60)
}

onMounted(() => {
    actualizarCuentaAtras()
    intervalo = setInterval(actualizarCuentaAtras, 1000)
})

onUnmounted(() => clearInterval(intervalo))
</script>

<template>
    <section class="bg-slate-950 text-white text-center py-16 px-4">
        <h2 class="text-3xl font-black mb-3">LA CUENTA ATRÁS HA COMENZADO</h2>
        <p class="text-purple-300 mb-8">Cada vez queda menos para volver a vivir la mejor época.</p>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4 max-w-3xl mx-auto">
            <div v-for="(valor, nombre) in tiempo" :key="nombre" class="bg-purple-950 rounded-xl p-6">
                <p class="text-4xl font-black text-pink-400">{{ valor }}</p>
                <p class="capitalize mt-2">{{ nombre }}</p>
            </div>
        </div>
    </section>
</template>