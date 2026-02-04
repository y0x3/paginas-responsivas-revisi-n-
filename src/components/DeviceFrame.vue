<template>
  <div class="device-frame">
    <div class="device-header">
      <div class="device-info">
        <h3 class="device-name">{{ device.name }}</h3>
        <div class="device-specs">
          <span class="spec-badge">{{ device.width }}x{{ device.height }}</span>
          <span class="spec-badge brand">{{ device.brand }}</span>
        </div>
      </div>
      <div class="device-category-badge" :class="device.category">
        {{ getCategoryIcon(device.category) }}
      </div>
    </div>

    <div class="device-screen-container" :style="containerStyle">
      <div 
        class="device-screen"
        :style="getScreenStyle"
      >
        <iframe 
          :src="websiteUrl"
          :title="`${device.name} preview`"
          class="device-iframe"
          sandbox="allow-scripts allow-same-origin allow-forms"
          loading="lazy"
        ></iframe>
        <div class="loading-overlay" v-if="isLoading">
          <div class="spinner"></div>
        </div>
      </div>
    </div>

    <div class="device-footer">
      <button class="action-btn" @click="openInNewTab" title="Abrir en nueva pestaña">
        🔗
      </button>
      <button class="action-btn" @click="refreshFrame" title="Recargar">
        🔄
      </button>
      <!-- Solo mostrar el botón de rotar en móviles y tablets -->
      <button 
        v-if="device.category === 'mobile' || device.category === 'tablet'"
        class="action-btn" 
        @click="toggleOrientation" 
        title="Rotar"
      >
        🔄
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DeviceFrame',
  props: {
    device: {
      type: Object,
      required: true
    },
    websiteUrl: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      isLoading: true,
      isLandscape: false
    }
  },
  computed: {
    getScreenStyle() {
      const scale = this.calculateScale()
      const width = this.isLandscape ? this.device.height : this.device.width
      const height = this.isLandscape ? this.device.width : this.device.height
      
      return {
        width: `${width}px`,
        height: `${height}px`,
        transform: `scale(${scale})`,
        transformOrigin: 'top center'
      }
    },
    containerStyle() {
      const scale = this.calculateScale()
      const width = this.isLandscape ? this.device.height : this.device.width
      const height = this.isLandscape ? this.device.width : this.device.height
      
      // Calcular la altura real que ocupará el iframe escalado
      const scaledHeight = height * scale
      
      return {
        height: `${scaledHeight + 40}px`, // +40px para padding
        minHeight: 'unset'
      }
    }
  },
  methods: {
    calculateScale() {
      const width = this.isLandscape ? this.device.height : this.device.width
      const height = this.isLandscape ? this.device.width : this.device.height
      
      // Espacio disponible en el contenedor (dejando padding)
      let maxContainerWidth, maxContainerHeight
      
      switch(this.device.category) {
        case 'mobile':
          maxContainerWidth = 280
          maxContainerHeight = 550
          break
        case 'tablet':
          maxContainerWidth = 400
          maxContainerHeight = 550
          break
        case 'laptop':
          maxContainerWidth = 600
          maxContainerHeight = 400
          break
        case 'desktop':
          maxContainerWidth = 650
          maxContainerHeight = 420
          break
        default:
          maxContainerWidth = 350
          maxContainerHeight = 450
      }
      
      // Calcular escala para que quepa en el contenedor
      const scaleWidth = maxContainerWidth / width
      const scaleHeight = maxContainerHeight / height
      
      // Usar la menor escala para que quepa todo
      const scale = Math.min(scaleWidth, scaleHeight, 0.95)
      
      return scale
    },
    getCategoryIcon(category) {
      const icons = {
        mobile: '📱',
        tablet: '📱',
        laptop: '💻',
        desktop: '🖥️'
      }
      return icons[category] || '📱'
    },
    openInNewTab() {
      window.open(this.websiteUrl, '_blank')
    },
    refreshFrame() {
      const iframe = this.$el.querySelector('iframe')
      if (iframe) {
        this.isLoading = true
        iframe.src = iframe.src
      }
    },
    toggleOrientation() {
      this.isLandscape = !this.isLandscape
    }
  },
  mounted() {
    const iframe = this.$el.querySelector('iframe')
    if (iframe) {
      iframe.addEventListener('load', () => {
        this.isLoading = false
      })
    }
  }
}
</script>

<style scoped>
.device-frame {
  background: white;
  border-radius: 15px;
  padding: 1.5rem;
  box-shadow: 0 4px 15px rgba(0,0,0,0.08);
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  height: fit-content;
}

.device-frame:hover {
  box-shadow: 0 8px 25px rgba(0,0,0,0.12);
  transform: translateY(-5px);
}

.device-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.device-info {
  flex: 1;
}

.device-name {
  font-size: 1.1rem;
  font-weight: 600;
  color: #333;
  margin-bottom: 0.5rem;
}

.device-specs {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.spec-badge {
  background: #f0f0f0;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  color: #666;
  font-weight: 500;
}

.spec-badge.brand {
  background: #e8ebff;
  color: #667eea;
}

.device-category-badge {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
}

.device-category-badge.mobile {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.device-category-badge.tablet {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.device-category-badge.laptop {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
}

.device-category-badge.desktop {
  background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
}

.device-screen-container {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 1rem;
  overflow: visible;
}

.device-screen {
  position: relative;
  border: 8px solid #333;
  border-radius: 20px;
  background: white;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  overflow: hidden;
  flex-shrink: 0;
}

.device-iframe {
  width: 100%;
  height: 100%;
  border: none;
  display: block;
  background: white;
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(255,255,255,0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.device-footer {
  display: flex;
  gap: 0.5rem;
  justify-content: center;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #f0f0f0;
}

.action-btn {
  width: 40px;
  height: 40px;
  border: none;
  background: #f8f9ff;
  border-radius: 10px;
  font-size: 1.2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.action-btn:hover {
  background: #667eea;
  transform: scale(1.1);
}

.action-btn:active {
  transform: scale(0.95);
}
</style>