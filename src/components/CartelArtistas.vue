<script setup>
const artistas = [
    { nombre: 'PONT AERI', estilo: 'Makina · Remember' },
    { nombre: 'XAVI METRALLA', estilo: 'Makina · Hard Dance' },
    { nombre: 'PASTIS & BUENRI', estilo: 'Makina · Remember' },
    { nombre: 'SISTEMA 3', estilo: 'Dance · Makina' },
    { nombre: 'NEW LIMIT', estilo: 'Eurodance · 90s' },
    { nombre: 'DJ SONT', estilo: 'Remember · Makina' },
    { nombre: 'DJ SKUDERO', estilo: 'Makina · Hard Dance' },
    { nombre: 'DJ RUBOY', estilo: 'Makina · Remember' },
]
</script>

<template>
    <section class="bg-slate-950 text-white py-20 px-6">
        <div class="max-w-6xl mx-auto">
            <div class="text-center mb-12">
                <p class="text-pink-400 uppercase tracking-[0.3em] font-semibold text-sm">Los protagonistas</p>
                <h2 class="text-4xl md:text-5xl font-black mt-3">CARTEL DE ARTISTAS</h2>
                <p class="text-slate-400 mt-4">Las leyendas que marcaron una época vuelven a la pista.</p>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <article v-for="artista in artistas" :key="artista.nombre"
                class="bg-gradient-to-br from-purple-900 to-slate-900 border border-purple-500/30 rounded-2xl
                p-8 text-center hover:-translate-y-2 hover:border-pink-400 transition duration-300">
                    <h3 class="text-xl font-black text-white mb-3">{{ artista.nombre }}</h3>
                    <p class="text-sm text-purple-300">{{ artista.estilo }}</p>
                </article>
            </div>
        </div>
    </section>
</template>