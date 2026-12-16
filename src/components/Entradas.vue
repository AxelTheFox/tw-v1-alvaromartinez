<script setup>
const entradas = [
    {
        nombre: 'GENERAL',
        precio: '35€',
        descripcion: 'Acceso a los dos días del festival.',
        ventajas: ['Acceso al recinto', 'Acceso a todos los conciertos'],
        recomendada: false,
    },
    {
        nombre: 'VIP',
        precio: '60€',
        descripcion: 'Disfruta del festival con ventajas exclusivas.',
        ventajas: ['Acceso preferente', 'Zona VIP', 'Barra exclusiva'],
        recomendada: true,
    },
    {
        nombre: 'BACKSTAGE',
        precio: '90€',
        descripcion: 'Vive una experiencia única detrás del escenario.',
        ventajas: ['Acceso preferente', 'Zona backstage', 'Zona VIP'],
        recomendada: false,
    },
]
</script>

<template>
    <section id="entradas" class="bg-slate-950 text-white py-20 px-6">
        <div class="max-w-6xl mx-auto">
            <div class="text-center mb-12">
                <p class="text-pink-400 uppercase tracking-[0.3em] font-semibold text-sm">No te quedes fuera</p>
                <h2 class="text-4xl md:text-5xl font-black mt-3">CONSIGUE TU ENTRADA</h2>
                <p class="text-slate-400 mt-4">Elige cómo quieres vivir REMEMBER FEST.</p>
            </div>
            <div class="grid md:grid-cols-3 gap-8 items-stretch">
                <article v-for="entrada in entradas" :key="entrada.nombre" :class="entrada.recomendada
                    ? 'border-2 border-pink-400 bg-gradient-to-br from-purple-900 to-slate-900 scale-105 shadow-xl shadow-pink-900/20'
                    : 'border border-purple-500/30 bg-slate-900'" class="rounded-2xl p-8 text-center flex flex-col">
                    <p v-if="entrada.recomendada" class="text-pink-400 text-sm font-bold uppercase tracking-widest mb-4">Recomendada</p>
                    <h3 class="text-2xl font-black mb-4">{{ entrada.nombre }}</h3>
                    <p class="text-5xl font-black text-pink-400 mb-4">{{ entrada.precio }}</p>
                    <p class="text-slate-300 mb-6">{{ entrada.descripcion }}</p>
                    <ul class="text-sm text-slate-300 space-y-3 mb-8"><li v-for="ventaja in entrada.ventajas" :key="ventaja">✓ {{ ventaja }}</li></ul>
                    <a href="#" class="mt-auto block rounded-full py-3 px-6 font-bold
                    bg-gradient-to-r from-pink-500 to-purple-600 hover:scale-105 focus-visible:outline-2 focus-visible:outline-offset-4
                    focus-visible:outline-white transition duration-300">ELEGIR ENTRADA</a>
                </article>
            </div>
        </div>
    </section>
</template>