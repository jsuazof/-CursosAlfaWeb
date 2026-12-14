<template>
  <div>
    <v-app-bar density="compact">
      <v-app-bar-title>Cursos Alfaweb </v-app-bar-title>
      <v-icon>mdi-school</v-icon>
      <v-btn class="ms-4">Cursos <v-icon>mdi-account-school</v-icon> </v-btn>
      <v-spacer></v-spacer>
      <v-btn to="/register" variant="outlined" color="orange-darken-4"
        >Registrarse <v-icon class="ms-2">mdi-account-plus</v-icon></v-btn
      >
      <v-btn to="/login" class="ms-2" color="indigo-darken-1"
        >Iniciar sesion <v-icon class="ms-2">mdi-login-variant</v-icon></v-btn
      >
      
      <v-app-bar-nav-icon @click.stop="drawer = !drawer"></v-app-bar-nav-icon>
    </v-app-bar>
    <!-- NAVIGATOR DRAWER -->
    <v-navigation-drawer location="right" temporary v-model="drawer">
      <template #prepend>
        <v-list-item title="Logged In" lines="two">
          <template #prepend>
            <v-avatar />
          </template>
        </v-list-item>
      </template>

      <v-divider></v-divider>

      <v-list density="compact">
        <v-list-item to="/dashboard" prepend-icon="mdi-cog" title="Administración">
        </v-list-item>
        <v-list-item @click="cerrarSesion" prepend-icon="mdi-logout-variant" title="Cerrar Sesión">
        </v-list-item>
      </v-list>
    </v-navigation-drawer>
    <!-- END NAVIGATOR DRAWER -->
  </div>
</template>

<script>
import { mapActions, mapState } from "vuex";
export default {
  data: () => ({
    drawer: false,
    group: null,
    
  }),
  methods:{
    ...mapActions(["cerrar_Sesion"]),
    async cerrarSesion(){
      await this.cerrar_Sesion()
      alert("sesion cerrada con éxito")
      this.$router.push("/")
    }
  },
  computed:{
    ...mapState(["user"]),
  },
  watch: {
    group() {
      this.drawer = false;
    },
  },
};
</script>

<style>
</style>