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
    },
]
</script>

<template>
    <section class="bg-slate-950 text-white py-20 px-6">
        <div class="max-w-5xl mx-auto">
            <div class="text-center mb-12">
                <p class="text-pink-400 uppercase tracking-[0.3em] font-semibold text-sm">Dos días de remember</p>
                <h2 class="text-4xl md:text-5xl font-black mt-3">PROGRAMACIÓN</h2>
                <p class="text-slate-400 mt-4">Consulta los horarios y prepárate para bailar.</p>
            </div>
            <div class="grid md:grid-cols-2 gap-8">
                <div v-for="dia in dias" :key="dia.nombre"
                class="bg-gradient-to-br from-purple-950 to-slate-900 border border-purple-500/30 rounded-2xl p-6">
                    <h3 class="text-xl font-black text-pink-400 mb-6 text-center">{{ dia.nombre }}</h3>
                    <div v-for="actuacion in dia.actuaciones" :key="actuacion.hora"
                    class="flex justify-between items-center border-b border-purple-500/20 py-4">
                        <span class="text-purple-300 font-bold">{{ actuacion.hora }}</span>
                        <span class="font-semibold">{{ actuacion.artista }}</span>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>