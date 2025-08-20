<script setup>
    import { ref, onMounted, watch } from 'vue'
    import { db } from './data/guitarras'
    import Guitarra from './components/Guitarra.vue'
    import Header from './components/Header.vue'
    import Footer from './components/Footer.vue'

    const guitarras = ref([])
    const carrito = ref([])
    const guitarra = ref({})

    watch(carrito, () => {
        guardarLocalStorage()
    }, {
        deep: true
    })

    onMounted(() => {
        guitarras.value = db
        guitarra.value = db[3]

        const carritoAlmacenado = localStorage.getItem('carrito')
        if(carritoAlmacenado) {
            carrito.value = JSON.parse(carritoAlmacenado)
        }
    })

    const agregarCarrito = (guitarra) => {
        const itemExiste = carrito.value.findIndex(item => item.id === guitarra.id)
        if(itemExiste >= 0) {
            carrito.value[itemExiste].cantidad++ 
        } else {
            guitarra.cantidad = 1
            carrito.value.push(guitarra)
        }
    }

    const incrementarCantidad = (id) => {
        const index = carrito.value.findIndex(item => item.id === id)
        if(carrito.value[index].cantidad >= 5) return
        carrito.value[index].cantidad++
    }

    const decrementarCantidad = (id) => {
        const index = carrito.value.findIndex(item => item.id === id)
        if(carrito.value[index].cantidad <= 1) return
        carrito.value[index].cantidad--
    }

    const eliminarItem = (id) => {
        carrito.value = carrito.value.filter(item => item.id !== id)
    }

    const vaciarCarrito = () => {
        carrito.value = []
    }

    const guardarLocalStorage = () => {
        localStorage.setItem('carrito', JSON.stringify(carrito.value))
    }

</script>

<template>

    <Header 
        v-bind:carrito="carrito"
        :guitarra="guitarra"
        @incrementar-cantidad="incrementarCantidad"
        @decrementar-cantidad="decrementarCantidad"
        @agregar-carrito="agregarCarrito"
        @eliminar-item="eliminarItem"
        @vaciar-carrito="vaciarCarrito"
    />

    <main class="container-xl mt-5">
        <h2 class="text-center">Nuestra Colección</h2>

        <div class="row mt-5">
            <Guitarra 
                v-for="guitarra in guitarras"
                v-bind:guitarra="guitarra"
                @agregar-carrito="agregarCarrito"
            />
        </div>
    </main>

    <Footer />


</template>
