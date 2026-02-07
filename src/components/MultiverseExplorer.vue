<script setup>
import { ref } from "vue";
const exploradorID = "EXP-C137-RICK";
const naveModelo = "Crucero Intergaláctico v2.4"

const nombreUniverso = ref("Dimension C-137");
const nivelPeligro = ref(85);
const energia = ref(100);
const msjIa = ref('<span class="text-warning fw-bold">⚠️ ADVERTENCIA:</span> Detectada radiación de cronotrones en el sector.');

const escudos = ref(50);
const imgDestino = ref("https://custom.swcombine.com/static/8/632-large-1675095606.png")

const mochila = ref([
    { id: 1, nombre: "Pistola de Portales" },
    { id: 2, nombre: "Cristales de Isotopo" },
    { id: 3, nombre: "Caja de Meeseeks" }
])

const coordenadas = ref("");
const saltoCoordenadas = () => {
    alert(`Saltando a las coordenadas: ${coordenadas.value}`);
}
</script>
<template>
    <div class="container my-5 p-4 bg-dark text-light rounded border border-primary shadow-lg">
        <h1 class="text-center mb-4 text-info">🌌 Portal de Viajes Multiversales</h1>

        <div class="row g-4">

            <section class="col-md-6" v-once>
                <div class="card bg-secondary text-white h-100 p-3">
                    <h3>👤 Datos del Recluta</h3>
                    <p><strong>ID:</strong> {{ exploradorID }}</p>
                    <p><strong>Nave:</strong> {{ naveModelo }}</p>
                </div>
            </section>

            <section class="col-md-6">
                <div class="card bg-secondary text-white h-100 p-3">
                    <h3>🌎 Universo Actual</h3>
                    <p>Nombre: <strong>{{ nombreUniverso.toUpperCase() }}</strong></p>
                    <p>Nivel de Peligrosidad: <span class="badge bg-danger">{{ nivelPeligro }}</span></p>
                    <p>Energía post-salto: <span class="text-warning">{{ energia - 15 }}%</span></p>
                </div>
            </section>

            <section class="col-12">
                <div class="alert alert-dark border-info" role="alert">
                    <div v-html="msjIa"></div>
                </div>
            </section>

            <section class="col-md-7">
                <div class="p-3 border rounded border-secondary">
                    <h3>🕹️ Consola de Control</h3>
                    <div class="d-flex align-items-center gap-3 mb-3">
                        <button @click="escudos--" class="btn btn-outline-danger">-</button>
                        <span class="fs-4">Escudos: {{ escudos }}%</span>
                        <button @click="escudos++" class="btn btn-outline-success">+</button>
                    </div>

                    <div v-if="escudos < 20" class="alert alert-danger animate__animated animate__flash">
                        🔥 ¡ALERTA CRÍTICA! Escudos por debajo del nivel de seguridad.
                    </div>

                    <div v-show="escudos > 0" class="text-success small">
                        🧬 Sincronización de ADN activa.
                    </div>

                    <img :src="imgDestino" alt="Destino"
                        class="img-fluid w-75 d-block mx-auto rounded mt-3 border border-info shadow">
                </div>
            </section>

            <section class="col-md-5">
                <div class="p-3 border rounded border-secondary h-100">
                    <h3>🎒 Inventario de Supervivencia</h3>
                    <ul class="list-group">
                        <li v-for="(item, index) in mochila" :key="item.id"
                            class="list-group-item bg-dark text-white border-secondary">
                            <span class="text-info">#{{ index }}</span> - {{ item.nombre }}
                        </li>
                    </ul>
                </div>
            </section>

            <section class="col-12 mt-4">
                <form @submit.prevent="saltoCoordenadas" class="input-group">
                    <span class="input-group-text bg-info text-dark">Coordenadas</span>
                    <input type="text" v-model.trim="coordenadas" placeholder="Ingrese destino..."
                        class="form-control bg-dark text-white border-info">
                    <button type="submit" class="btn btn-info">Iniciar Salto</button>
                </form>
                <p class="mt-2 small text-muted">Input limpio: "{{ coordenadas }}"</p>
            </section>

        </div>
    </div>
</template>
<style scoped>
.container {
    font-family: 'Courier New', Courier, monospace;
}

@keyframes flash {
    from {
        opacity: 1;
    }

    to {
        opacity: 0.5;
    }
}

.animate__flash {
    animation: flash 0.5s infinite alternate;
}
</style>