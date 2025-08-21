<template>
    <div class="register-container">
        <h2>Registro de Nombre</h2>
        <form @submit.prevent="registrarNombre" class="register-form">
            <input
                v-model="nombre"
                type="text"
                placeholder="Ingresa tu nombre"
                class="input-nombre"
                required
            />
            <button type="submit" class="btn-registrar">Registrar</button>
        </form>
        <div v-if="nombreRegistrado" class="nombre-mostrado">
            <p>¡Hola, <span class="nombre">{{ nombreRegistrado }}</span>!</p>
        </div>
    </div>
</template>

<script>
export default {
    name: "Practico1",
    data() {
        return {
            nombre: "",
            nombreRegistrado: ""
        };
    },
    methods: {
        registrarNombre() {
            this.nombreRegistrado = this.nombre;
            this.nombre = "";
        }
    }
};
</script>

<style scoped>
.register-container {
    max-width: 400px;
    margin: 40px auto;
    padding: 32px 24px;
    background: #f8fafc;
    border-radius: 16px;
    box-shadow: 0 4px 24px rgba(0,0,0,0.08);
    text-align: center;
}

h2 {
    margin-bottom: 20px;
    color: #2563eb;
}

.register-form {
    display: flex;
    gap: 12px;
    justify-content: center;
    margin-bottom: 20px;
}

.input-nombre {
    flex: 1;
    padding: 10px 14px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font-size: 16px;
}

.btn-registrar {
    background: #2563eb;
    color: #fff;
    border: none;
    padding: 10px 18px;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    transition: background 0.2s;
}

.btn-registrar:hover {
    background: #1d4ed8;
}

.nombre-mostrado {
    margin-top: 16px;
    font-size: 18px;
    color: #334155;
}

.nombre {
    font-weight: bold;
    color: #2563eb;
}
</style>