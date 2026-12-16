<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
const fechaFestival = new Date('2027-07-17T18:00:00').getTime()
const tiempoRestante = ref({ dias: 0, horas: 0, minutos: 0, segundos: 0 })
let intervalo = null

const actualizarCuentaAtras = () => {
    const ahora = new Date().getTime()
    const diferencia = fechaFestival - ahora

    if (diferencia <= 0) {
        clearInterval(intervalo)
        tiempoRestante.value = { dias: 0, horas: 0, minutos: 0, segundos: 0 }
        return
    }

    tiempoRestante.value = {
        dias: Math.floor(diferencia / (1000 * 60 * 60 * 24)),
        horas: Math.floor((diferencia / (1000 * 60 * 60)) % 24),
        minutos: Math.floor((diferencia / (1000 * 60)) % 60),
        segundos: Math.floor((diferencia / 1000) % 60)
    }
}

onMounted(() => {
    actualizarCuentaAtras()
    intervalo = setInterval(actualizarCuentaAtras, 1000)
})

onUnmounted(() => { clearInterval(intervalo) })
</script>

<template>
    <section class="bg-slate-950 text-white py-16 px-4 text-center">
        <h2 class="text-3xl md:text-4xl font-black mb-3">LA CUENTA ATRÁS HA COMENZADO</h2>
        <p class="text-purple-300 mb-10">Cada vez queda menos para volver a vivir la mejor época.</p>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4 max-w-3xl mx-auto">
            <div class="bg-gradient-to-br from-purple-900 to-slate-900 rounded-2xl p-6">
                <p class="text-4xl md:text-5xl font-black text-pink-400">{{ tiempoRestante.dias }}</p>
                <p class="text-sm uppercase tracking-widest mt-2">Días</p>
            </div>
            <div class="bg-gradient-to-br from-purple-900 to-slate-900 rounded-2xl p-6">
                <p class="text-4xl md:text-5xl font-black text-pink-400">{{ tiempoRestante.horas }}</p>
                <p class="text-sm uppercase tracking-widest mt-2">Horas</p>
            </div>

            <div class="bg-gradient-to-br from-purple-900 to-slate-900 rounded-2xl p-6">
                <p class="text-4xl md:text-5xl font-black text-pink-400">{{ tiempoRestante.minutos }}</p>
                <p class="text-sm uppercase tracking-widest mt-2">Minutos</p>
            </div>
            <div class="bg-gradient-to-br from-purple-900 to-slate-900 rounded-2xl p-6">
                <p class="text-4xl md:text-5xl font-black text-pink-400">{{ tiempoRestante.segundos }}</p>
                <p class="text-sm uppercase tracking-widest mt-2">Segundos</p>
            </div>
        </div>
    </section>
</template>