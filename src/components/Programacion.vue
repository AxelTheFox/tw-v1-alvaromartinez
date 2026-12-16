<script setup>
const dias = [
    {
        nombre: 'SÁBADO 17 JULIO',
        actuaciones: [
            { hora: '18:00', artista: 'DJ SONT' },
            { hora: '20:00', artista: 'NEW LIMIT' },
            { hora: '22:00', artista: 'PASTIS & BUENRI' },
            { hora: '00:00', artista: 'PONT AERI' },
        ],
    },
    {
        nombre: 'DOMINGO 18 JULIO',
        actuaciones: [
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
            <div class="grid md:grid-cols-2 gap-6">
                <div v-for="dia in dias" :key="dia.nombre" class="bg-purple-950 rounded-xl p-6">
                    <h3 class="text-xl font-bold text-pink-400 mb-5">{{ dia.nombre }}</h3>
                    <div v-for="actuacion in dia.actuaciones" :key="actuacion.hora" class="flex justify-between border-b border-purple-800 py-3">
                        <span class="text-purple-300 font-bold">{{ actuacion.hora }}</span>
                        <span class="font-semibold">{{ actuacion.artista }}</span>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>