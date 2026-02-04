<template>
  <div class="device-grid-container">
    <div v-if="!websiteUrl" class="empty-state">
      <div class="empty-icon">🌐</div>
      <h2>Ingresa una URL para comenzar</h2>
      <p>Escribe la dirección de tu sitio web arriba y presiona "Cargar" para ver cómo se ve en diferentes dispositivos</p>
    </div>

    <div v-else-if="devices.length === 0" class="empty-state">
      <div class="empty-icon">🔍</div>
      <h2>No se encontraron dispositivos</h2>
      <p>Intenta con otros filtros o términos de búsqueda</p>
    </div>

    <div v-else :class="gridClass">
      <DeviceFrame 
        v-for="device in devices"
        :key="device.id"
        :device="device"
        :website-url="websiteUrl"
      />
    </div>
  </div>
</template>

<script>
import DeviceFrame from './DeviceFrame.vue'

export default {
  name: 'DeviceGrid',
  components: {
    DeviceFrame
  },
  props: {
    devices: {
      type: Array,
      required: true
    },
    websiteUrl: {
      type: String,
      default: ''
    },
    selectedCategory: {
      type: String,
      default: 'all'
    },
    isSidebarCollapsed: {
      type: Boolean,
      default: false
    }
  },
  computed: {
    gridClass() {
      // Ajustar columnas según la categoría seleccionada
      if (this.selectedCategory === 'laptop' || this.selectedCategory === 'desktop') {
        return 'device-grid-large'
      }
      return 'device-grid'
    }
  }
}
</script>

<style scoped>
.device-grid-container {
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden; /* Prevenir scroll horizontal */
  padding: 2rem;
  padding-left: 5rem;
  background: #f5f5f5;
  width: 100%;
  max-width: 100%;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  text-align: center;
  color: #999;
}

.empty-icon {
  font-size: 5rem;
  margin-bottom: 1rem;
  opacity: 0.5;
}

.empty-state h2 {
  font-size: 1.8rem;
  color: #666;
  margin-bottom: 0.5rem;
}

.empty-state p {
  font-size: 1.1rem;
  max-width: 500px;
  line-height: 1.6;
}

.device-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(400px, 100%), 1fr));
  gap: 2rem;
  padding-bottom: 2rem;
  align-items: start;
  width: 100%;
  max-width: 100%;
}

.device-grid-large {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  padding-bottom: 2rem;
  align-items: start;
  max-width: min(1200px, 100%);
  margin: 0 auto;
  width: 100%;
}

/* Asegurar que los items del grid no se salgan */
.device-grid > *,
.device-grid-large > * {
  max-width: 100%;
  overflow: hidden;
  box-sizing: border-box;
}

/* Responsive */
@media (max-width: 768px) {
  .device-grid-container {
    padding: 1rem;
  }
  
  .device-grid,
  .device-grid-large {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
}

@media (min-width: 1400px) {
  .device-grid {
    grid-template-columns: repeat(auto-fill, minmax(min(450px, 100%), 1fr));
  }
  
  .device-grid-large {
    max-width: min(1400px, 100%);
  }
}

@media (min-width: 1800px) {
  .device-grid {
    grid-template-columns: repeat(auto-fill, minmax(min(500px, 100%), 1fr));
  }
  
  .device-grid-large {
    max-width: min(1600px, 100%);
  }
}

/* Scrollbar personalizada */
.device-grid-container::-webkit-scrollbar {
  width: 10px;
}

.device-grid-container::-webkit-scrollbar-track {
  background: #f1f1f1;
}

.device-grid-container::-webkit-scrollbar-thumb {
  background: #667eea;
  border-radius: 10px;
}

.device-grid-container::-webkit-scrollbar-thumb:hover {
  background: #5568d3;
}
</style>