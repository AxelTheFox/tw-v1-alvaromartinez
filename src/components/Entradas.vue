<script setup>
const entradas = [
    {
        nombre: 'GENERAL',
        precio: '35€',
        ventajas: ['Acceso al recinto', 'Todos los conciertos'],
        recomendada: false,
    },
    {
        nombre: 'VIP',
        precio: '60€',
        ventajas: ['Acceso preferente', 'Zona VIP', 'Barra exclusiva'],
        recomendada: true,
    },
    {
        nombre: 'BACKSTAGE',
        precio: '90€',
        ventajas: ['Acceso preferente', 'Zona backstage', 'Zona VIP'],
        recomendada: false,
    },
]
</script>

<template>
    <section id="entradas" class="bg-slate-950 text-white py-16 px-6">
        <div class="max-w-6xl mx-auto">
            <h2 class="text-4xl font-black text-center mb-10">CONSIGUE TU ENTRADA</h2>
            <div class="grid md:grid-cols-3 gap-6">
                <article v-for="entrada in entradas" :key="entrada.nombre"
                :class="entrada.recomendada ? 'border-pink-400 bg-purple-950 scale-105' : 'border-purple-800 bg-slate-900'"
                class="border-2 rounded-xl p-6 text-center transition-all duration-300 ease-in-out hover:-translate-y-2 hover:shadow-xl">
                    <p v-if="entrada.recomendada" class="text-pink-400 font-bold mb-3">RECOMENDADA</p>
                    <h3 class="text-2xl font-bold mb-3">{{ entrada.nombre }}</h3>
                    <p class="text-4xl font-black text-pink-400 mb-5">{{ entrada.precio }}</p>
                    <ul class="text-slate-300 text-sm space-y-3 mb-6"><li v-for="ventaja in entrada.ventajas" :key="ventaja">✓ {{ ventaja }}</li></ul>
                    <a href="#" class="inline-block bg-pink-600 hover:bg-purple-600 hover:scale-105 rounded-full px-6 py-3 font-bold transition-all duration-300 ease-in-out">
                    ELEGIR ENTRADA</a>
                </article>
            </div>
        </div>
    </section>
</template>