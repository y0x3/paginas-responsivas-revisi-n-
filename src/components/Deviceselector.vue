<template>
  <div class="modal-overlay" @click.self="close">
    <div class="modal-container">
      <div class="modal-header">
        <h2>
          {{ isEditing ? `✏️ Editar: ${collectionName}` : '🎯 Seleccionar Dispositivos' }}
        </h2>
        <button class="close-btn" @click="close">✕</button>
      </div>

      <div class="modal-toolbar">
        <div class="search-box">
          <input 
            v-model="searchQuery"
            type="text"
            placeholder="Buscar dispositivo..."
            class="search-input"
          />
          <span class="search-icon">🔎</span>
        </div>

        <div class="quick-filters">
          <button 
            v-for="category in quickFilters" 
            :key="category.value"
            :class="['quick-filter-btn', { active: quickFilter === category.value }]"
            @click="toggleQuickFilter(category.value)"
          >
            {{ category.icon }} {{ category.label }}
          </button>
        </div>

        <div class="selection-actions">
          <button @click="selectAll" class="action-btn">
            ✓ Seleccionar Todos ({{ filteredDevices.length }})
          </button>
          <button @click="deselectAll" class="action-btn">
            ✕ Deseleccionar Todos
          </button>
          <button 
            v-if="selectedDevices.length > 0"
            @click="invertSelection" 
            class="action-btn"
          >
            🔄 Invertir Selección
          </button>
        </div>
      </div>

      <div class="modal-body">
        <div class="devices-grid">
          <div 
            v-for="device in filteredDevices" 
            :key="device.id"
            :class="['device-card', { selected: isSelected(device.id) }]"
            @click="toggleDevice(device.id)"
          >
            <div class="device-checkbox">
              <input 
                type="checkbox" 
                :checked="isSelected(device.id)"
                @click.stop
                @change="toggleDevice(device.id)"
              />
            </div>
            <div class="device-info">
              <div class="device-name">{{ device.name }}</div>
              <div class="device-meta">
                <span class="device-brand">{{ getBrandIcon(device.brand) }} {{ device.brand }}</span>
                <span class="device-category">{{ getCategoryIcon(device.category) }} {{ getCategoryName(device.category) }}</span>
              </div>
              <div class="device-size">{{ device.width }} × {{ device.height }}px</div>
            </div>
          </div>
        </div>

        <div v-if="filteredDevices.length === 0" class="empty-state">
          <p>😕 No se encontraron dispositivos</p>
          <p>Intenta con otro término de búsqueda o filtro</p>
        </div>
      </div>

      <div class="modal-footer">
        <div class="selection-info">
          <strong>{{ selectedDevices.length }}</strong> dispositivos seleccionados
        </div>
        <div class="footer-actions">
          <button @click="close" class="cancel-btn">Cancelar</button>
          <button 
            @click="save" 
            class="save-btn"
            :disabled="selectedDevices.length === 0"
          >
            💾 Guardar Selección
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DeviceSelector',
  props: {
    devices: {
      type: Array,
      required: true
    },
    preselectedIds: {
      type: Array,
      default: () => []
    },
    isEditing: {
      type: Boolean,
      default: false
    },
    collectionName: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      selectedDevices: [...this.preselectedIds],
      searchQuery: '',
      quickFilter: 'all',
      quickFilters: [
        { value: 'all', label: 'Todos', icon: '📱' },
        { value: 'mobile', label: 'Móviles', icon: '📱' },
        { value: 'tablet', label: 'Tablets', icon: '📱' },
        { value: 'laptop', label: 'Laptops', icon: '💻' },
        { value: 'desktop', label: 'Desktop', icon: '🖥️' }
      ]
    }
  },
  computed: {
    filteredDevices() {
      let filtered = this.devices

      // Filtrar por categoría
      if (this.quickFilter !== 'all') {
        filtered = filtered.filter(d => d.category === this.quickFilter)
      }

      // Filtrar por búsqueda
      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase()
        filtered = filtered.filter(device => {
          const searchableText = `${device.name} ${device.brand} ${device.category}`.toLowerCase()
          return searchableText.includes(query)
        })
      }

      return filtered
    }
  },
  methods: {
    isSelected(deviceId) {
      return this.selectedDevices.includes(deviceId)
    },

    toggleDevice(deviceId) {
      const index = this.selectedDevices.indexOf(deviceId)
      if (index > -1) {
        this.selectedDevices.splice(index, 1)
      } else {
        this.selectedDevices.push(deviceId)
      }
    },

    selectAll() {
      const allIds = this.filteredDevices.map(d => d.id)
      allIds.forEach(id => {
        if (!this.selectedDevices.includes(id)) {
          this.selectedDevices.push(id)
        }
      })
    },

    deselectAll() {
      const filteredIds = this.filteredDevices.map(d => d.id)
      this.selectedDevices = this.selectedDevices.filter(id => !filteredIds.includes(id))
    },

    invertSelection() {
      const filteredIds = this.filteredDevices.map(d => d.id)
      filteredIds.forEach(id => {
        const index = this.selectedDevices.indexOf(id)
        if (index > -1) {
          this.selectedDevices.splice(index, 1)
        } else {
          this.selectedDevices.push(id)
        }
      })
    },

    toggleQuickFilter(value) {
      this.quickFilter = this.quickFilter === value ? 'all' : value
    },

    getBrandIcon(brand) {
      const icons = {
        'Apple': '🍎',
        'Samsung': '📱',
        'Google': '🔵',
        'Microsoft': '🪟',
        'Dell': '💻',
        'Lenovo': '💻',
        'HP': '💻',
        'ASUS': '💻',
        'OnePlus': '📱',
        'Xiaomi': '📱',
        'Motorola': '📱',
        'Amazon': '📦',
        'Generic': '⚙️'
      }
      return icons[brand] || '📱'
    },

    getCategoryIcon(category) {
      const icons = {
        'mobile': '📱',
        'tablet': '📱',
        'laptop': '💻',
        'desktop': '🖥️'
      }
      return icons[category] || '📱'
    },

    getCategoryName(category) {
      const names = {
        'mobile': 'Móvil',
        'tablet': 'Tablet',
        'laptop': 'Laptop',
        'desktop': 'Desktop'
      }
      return names[category] || category
    },

    save() {
      if (this.selectedDevices.length === 0) {
        alert('Por favor, selecciona al menos un dispositivo')
        return
      }
      this.$emit('save', this.selectedDevices)
    },

    close() {
      this.$emit('close')
    }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 1rem;
  backdrop-filter: blur(4px);
}

.modal-container {
  background: white;
  border-radius: 20px;
  width: 100%;
  max-width: 1200px;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: modalSlideIn 0.3s ease;
}

@keyframes modalSlideIn {
  from {
    opacity: 0;
    transform: translateY(-50px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  border-bottom: 2px solid #e0e0e0;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 20px 20px 0 0;
}

.modal-header h2 {
  margin: 0;
  font-size: 1.5rem;
}

.close-btn {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: none;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.close-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: rotate(90deg);
}

.modal-toolbar {
  padding: 1.5rem 2rem;
  border-bottom: 2px solid #e0e0e0;
  background: #f8f9ff;
}

.search-box {
  position: relative;
  margin-bottom: 1rem;
}

.search-input {
  width: 100%;
  padding: 0.75rem 2.5rem 0.75rem 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  font-size: 1rem;
  transition: all 0.3s ease;
  outline: none;
}

.search-input:focus {
  border-color: #667eea;
  box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
}

.search-icon {
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  font-size: 1.2rem;
  pointer-events: none;
}

.quick-filters {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
  flex-wrap: wrap;
}

.quick-filter-btn {
  padding: 0.6rem 1.2rem;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 25px;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 600;
  transition: all 0.3s ease;
  color: #666;
}

.quick-filter-btn:hover {
  border-color: #667eea;
  background: #f8f9ff;
}

.quick-filter-btn.active {
  background: #667eea;
  border-color: #667eea;
  color: white;
}

.selection-actions {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.action-btn {
  padding: 0.6rem 1rem;
  background: white;
  border: 2px solid #667eea;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: 600;
  color: #667eea;
  transition: all 0.3s ease;
}

.action-btn:hover {
  background: #667eea;
  color: white;
  transform: translateY(-2px);
}

.modal-body {
  flex: 1;
  overflow-y: auto;
  padding: 1.5rem 2rem;
}

.devices-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1rem;
}

.device-card {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 1rem;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.device-card:hover {
  border-color: #667eea;
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.15);
}

.device-card.selected {
  border-color: #667eea;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.1) 0%, rgba(118, 75, 162, 0.1) 100%);
}

.device-checkbox {
  flex-shrink: 0;
}

.device-checkbox input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
  accent-color: #667eea;
}

.device-info {
  flex: 1;
  min-width: 0;
}

.device-name {
  font-weight: 600;
  font-size: 0.95rem;
  color: #333;
  margin-bottom: 0.5rem;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.device-meta {
  display: flex;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
}

.device-brand,
.device-category {
  font-size: 0.8rem;
  color: #666;
  background: #f0f0f0;
  padding: 0.25rem 0.6rem;
  border-radius: 12px;
}

.device-size {
  font-size: 0.8rem;
  color: #999;
  font-family: 'Courier New', monospace;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  color: #999;
}

.empty-state p:first-child {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
}

.modal-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  border-top: 2px solid #e0e0e0;
  background: #f8f9ff;
  border-radius: 0 0 20px 20px;
}

.selection-info {
  font-size: 1rem;
  color: #666;
}

.selection-info strong {
  color: #667eea;
  font-size: 1.2rem;
}

.footer-actions {
  display: flex;
  gap: 1rem;
}

.cancel-btn,
.save-btn {
  padding: 0.75rem 2rem;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.cancel-btn {
  background: white;
  color: #666;
  border: 2px solid #e0e0e0;
}

.cancel-btn:hover {
  background: #f5f5f5;
  border-color: #999;
}

.save-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.save-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.save-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
  opacity: 0.6;
}

/* Scrollbar */
.modal-body::-webkit-scrollbar {
  width: 10px;
}

.modal-body::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 10px;
}

.modal-body::-webkit-scrollbar-thumb {
  background: #667eea;
  border-radius: 10px;
}

.modal-body::-webkit-scrollbar-thumb:hover {
  background: #5568d3;
}

/* Responsive */
@media (max-width: 768px) {
  .modal-container {
    max-width: 100%;
    max-height: 100vh;
    border-radius: 0;
  }

  .modal-header {
    border-radius: 0;
  }

  .modal-footer {
    border-radius: 0;
    flex-direction: column;
    gap: 1rem;
  }

  .footer-actions {
    width: 100%;
    flex-direction: column;
  }

  .cancel-btn,
  .save-btn {
    width: 100%;
  }

  .devices-grid {
    grid-template-columns: 1fr;
  }
}
</style>