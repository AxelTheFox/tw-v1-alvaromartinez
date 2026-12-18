<script setup>
import { ref } from 'vue'
const diaSeleccionado = ref(0)
const dias = [
    {
        nombre: 'SÁBADO 17 JULIO', actuaciones: [
            { hora: '18:00', artista: 'DJ SONT' },
            { hora: '20:00', artista: 'NEW LIMIT' },
            { hora: '22:00', artista: 'PASTIS & BUENRI' },
            { hora: '00:00', artista: 'PONT AERI' },
        ],
    },
    {
        nombre: 'DOMINGO 18 JULIO', actuaciones: [
            { hora: '18:00', artista: 'SISTEMA 3' },
            { hora: '20:00', artista: 'XAVI METRELLA' },
            { hora: '22:00', artista: 'DJ SKUDERO' },
            { hora: '00:00', artista: 'DJ RUBOY' },
        ],
    }
]
</script>

<template>
    <section class="bg-slate-950 text-white py-16 px-6">
        <div class="max-w-5xl mx-auto">
            <h2 class="text-4xl font-black text-center mb-10">PROGRAMACIÓN</h2>
            <!-- Pestañas de los días -->
            <div class="flex justify-center gap-4 mb-8">
                <button v-for="(dia, index) in dias" :key="dia.nombre" @click="diaSeleccionado = index" :class="diaSeleccionado === index
                ? 'bg-pink-600 text-white border-pink-600'
                : 'bg-purple-950 text-purple-300 border-purple-800 hover:bg-purple-900'"
                class="px-6 py-3 rounded-xl border font-bold transition-all duration-300 hover:scale-105"
                :aria-pressed="diaSeleccionado === index">{{ dia.nombre }}</button>
            </div>
            <!-- Programación del día seleccionado -->
            <div class="bg-purple-950 rounded-xl p-6 max-w-3xl mx-auto">
                <h3 class="text-xl font-bold text-pink-400 mb-5">{{ dias[diaSeleccionado].nombre }}</h3>
                <div v-for="actuacion in dias[diaSeleccionado].actuaciones" :key="actuacion.hora"
                class="flex justify-between border-b border-purple-800 py-3 transition-all duration-300 hover:translate-x-2">
                    <span class="text-purple-300 font-bold">{{ actuacion.hora }}</span>
                    <span class="font-semibold">{{ actuacion.artista }}</span>
                </div>
            </div>
        </div>
    </section>
</template> 