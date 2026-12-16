<script setup>
const artistas = [
    { nombre: 'PONT AERI', estilo: 'Makina · Remember' },
    { nombre: 'XAVI METRALLA', estilo: 'Makina · Hard Dance' },
    { nombre: 'PASTIS & BUENRI', estilo: 'Makina · Remember' },
    { nombre: 'SISTEMA 3', estilo: 'Dance · Makina' },
    { nombre: 'NEW LIMIT', estilo: 'Eurodance · 90s' },
]
</script>

<template>
    <section class="bg-slate-950 text-white py-16 px-6">
        <div class="max-w-5xl mx-auto">
            <div class="text-center mb-10">
                <p class="text-pink-400 uppercase font-semibold text-sm">Los protagonistas</p>
                <h2 class="text-4xl font-black mt-3">CARTEL DE ARTISTAS</h2>
                <p class="text-slate-400 mt-4">Las leyendas vuelven a la pista.</p>
            </div>
            <div class="grid sm:grid-cols-2 md:grid-cols-3 gap-5">
                <article v-for="artista in artistas" :key="artista.nombre"
                class="bg-purple-950 border border-purple-500/30 rounded-xl p-6 text-center hover:border-pink-400 transition">
                    <h3 class="text-lg font-bold mb-2">{{ artista.nombre }}</h3>
                    <p class="text-sm text-purple-300">{{ artista.estilo }}</p>
                </article>
            </div>
        </div>
    </section>
</template>
