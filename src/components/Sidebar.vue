<template>
  <div :class="['sidebar', { collapsed: isCollapsed }]">
    <button class="toggle-btn" @click="toggleSidebar" :title="isCollapsed ? 'Mostrar sidebar' : 'Ocultar sidebar'">
      <span v-if="isCollapsed">▶</span>
      <span v-else>◀</span>
    </button>
    
    <div class="sidebar-content" v-show="!isCollapsed">
      <h2>🔍 Filtros</h2>
      
      <!-- Buscador -->
      <div class="search-box">
        <input 
          v-model="searchInput"
          type="text"
          placeholder="Buscar dispositivo..."
          class="search-input"
          @input="emitSearch"
        />
        <span class="search-icon">🔎</span>
      </div>

      <!-- Pestañas de filtros -->
      <div class="filter-tabs">
        <button 
          :class="['tab-btn', { active: activeTab === 'categories' }]"
          @click="activeTab = 'categories'"
        >
          📱 Tipos
        </button>
        <button 
          :class="['tab-btn', { active: activeTab === 'brands' }]"
          @click="activeTab = 'brands'"
        >
          🏷️ Marcas
        </button>
        <button 
          :class="['tab-btn', { active: activeTab === 'collections' }]"
          @click="activeTab = 'collections'"
        >
          ⭐ Mis Vistas
        </button>
      </div>

      <!-- Contenido de Categorías -->
      <div v-show="activeTab === 'categories'" class="tab-content">
        <h3>Tipos de dispositivo</h3>
        <button 
          v-for="category in categories" 
          :key="category.value"
          :class="['filter-btn', { active: selectedCategory === category.value }]"
          @click="selectCategory(category.value)"
        >
          <span class="filter-icon">{{ category.icon }}</span>
          <span class="filter-name">{{ category.label }}</span>
          <span class="filter-count">{{ getCategoryCount(category.value) }}</span>
        </button>
      </div>

      <!-- Contenido de Marcas -->
      <div v-show="activeTab === 'brands'" class="tab-content">
        <h3>Filtrar por marca</h3>
        <button 
          v-for="brand in brands" 
          :key="brand.value"
          :class="['filter-btn', { active: selectedBrand === brand.value }]"
          @click="selectBrand(brand.value)"
        >
          <span class="filter-icon">{{ brand.icon }}</span>
          <span class="filter-name">{{ brand.label }}</span>
          <span class="filter-count">{{ getBrandCount(brand.value) }}</span>
        </button>
      </div>

      <!-- Contenido de Colecciones -->
      <div v-show="activeTab === 'collections'" class="tab-content">
        <h3>Mis Vistas Guardadas</h3>
        
        <!-- Botón para crear nueva colección -->
        <button class="create-collection-btn" @click="startCreatingCollection">
          <span>{{ showCreateCollection ? '✕ Cancelar' : '➕ Nueva Vista' }}</span>
        </button>

        <!-- Formulario para crear colección -->
        <div v-if="showCreateCollection" class="create-collection-form">
          <input 
            v-model="newCollectionName"
            type="text"
            placeholder="Nombre de la vista (ej: Vista Principal)"
            class="collection-input"
            @keyup.enter="isManualSelection ? openDeviceSelector() : saveCurrentCollection()"
          />
          
          <!-- Opciones de creación -->
          <div class="creation-options">
            <label class="radio-option">
              <input type="radio" v-model="creationType" value="filter" />
              <span>📋 Usar filtro actual ({{ getCurrentFilteredCount() }} dispositivos)</span>
            </label>
            <label class="radio-option">
              <input type="radio" v-model="creationType" value="manual" />
              <span>✋ Selección manual</span>
            </label>
          </div>

          <!-- Botón para seleccionar dispositivos manualmente -->
          <button 
            v-if="creationType === 'manual'" 
            @click="openDeviceSelector" 
            class="select-devices-btn"
          >
            <span v-if="manuallySelectedDevices.length === 0">
              🎯 Seleccionar Dispositivos
            </span>
            <span v-else>
              ✓ {{ manuallySelectedDevices.length }} dispositivos seleccionados
            </span>
          </button>

          <p class="helper-text" v-if="creationType === 'filter'">
            Se guardarán los dispositivos actualmente filtrados
          </p>
          <p class="helper-text" v-else-if="manuallySelectedDevices.length > 0">
            {{ manuallySelectedDevices.length }} dispositivos listos para guardar
          </p>
          
          <button 
            @click="saveNewCollection" 
            class="save-collection-btn"
            :disabled="creationType === 'manual' && manuallySelectedDevices.length === 0"
          >
            💾 Guardar Vista
          </button>
        </div>

        <!-- Lista de colecciones -->
        <div class="collections-list">
          <div 
            v-for="collection in collections" 
            :key="collection.id"
            :class="['collection-item', { active: selectedCollection === collection.id }]"
          >
            <div class="collection-info" @click="loadCollection(collection.id)">
              <div class="collection-header">
                <span class="collection-name">{{ collection.name }}</span>
                <span class="collection-count">{{ collection.deviceIds.length }}</span>
              </div>
              <div class="collection-devices">
                {{ getCollectionPreview(collection) }}
              </div>
            </div>
            <div class="collection-actions">
              <button 
                class="edit-collection-btn" 
                @click.stop="editCollection(collection.id)"
                title="Editar vista"
              >
                ✏️
              </button>
              <button 
                class="delete-collection-btn" 
                @click.stop="deleteCollection(collection.id)"
                title="Eliminar vista"
              >
                🗑️
              </button>
            </div>
          </div>

          <p v-if="collections.length === 0" class="empty-message">
            No hay vistas guardadas aún. Filtra dispositivos y crea tu primera vista.
          </p>
        </div>
      </div>

      <!-- Estadísticas -->
      <div class="stats">
        <h3>Estadísticas</h3>
        <div class="stat-item">
          <span class="stat-label">Total dispositivos:</span>
          <span class="stat-value">{{ totalDevices }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">Mostrando:</span>
          <span class="stat-value">{{ filteredCount }}</span>
        </div>
        <div v-if="activeTab === 'collections' && selectedCollection" class="stat-item">
          <span class="stat-label">Vista activa:</span>
          <span class="stat-value collection-active">✓</span>
        </div>
      </div>
    </div>

    <!-- Modal de selección de dispositivos -->
    <DeviceSelector 
      v-if="showDeviceSelector"
      :devices="devices"
      :preselected-ids="manuallySelectedDevices"
      :is-editing="isEditingCollection"
      :collection-name="editingCollectionName"
      @save="handleDeviceSelection"
      @close="closeDeviceSelector"
    />
  </div>
</template>

<script>
import DeviceSelector from '../components/Deviceselector.vue'

export default {
  name: 'Sidebar',
  components: {
    DeviceSelector
  },
  props: {
    devices: {
      type: Array,
      required: true
    },
    isCollapsed: {
      type: Boolean,
      default: false
    }
  },
  data() {
    return {
      searchInput: '',
      selectedCategory: 'all',
      selectedBrand: 'all',
      selectedCollection: null,
      activeTab: 'categories',
      showCreateCollection: false,
      newCollectionName: '',
      collections: [],
      creationType: 'filter', // 'filter' o 'manual'
      manuallySelectedDevices: [],
      showDeviceSelector: false,
      isEditingCollection: false,
      editingCollectionId: null,
      editingCollectionName: '',
      categories: [
        { value: 'all', label: 'Todos', icon: '📱' },
        { value: 'mobile', label: 'Móviles', icon: '📱' },
        { value: 'tablet', label: 'Tablets', icon: '📱' },
        { value: 'laptop', label: 'Laptops', icon: '💻' },
        { value: 'desktop', label: 'Desktop', icon: '🖥️' }
      ],
      brands: [
        { value: 'all', label: 'Todas', icon: '🏷️' },
        { value: 'Apple', label: 'Apple', icon: '🍎' },
        { value: 'Samsung', label: 'Samsung', icon: '📱' },
        { value: 'Google', label: 'Google', icon: '🔵' },
        { value: 'Microsoft', label: 'Microsoft', icon: '🪟' },
        { value: 'Dell', label: 'Dell', icon: '💻' },
        { value: 'Lenovo', label: 'Lenovo', icon: '💻' },
        { value: 'HP', label: 'HP', icon: '💻' },
        { value: 'ASUS', label: 'ASUS', icon: '💻' },
        { value: 'OnePlus', label: 'OnePlus', icon: '📱' },
        { value: 'Xiaomi', label: 'Xiaomi', icon: '📱' },
        { value: 'Motorola', label: 'Motorola', icon: '📱' },
        { value: 'Amazon', label: 'Amazon', icon: '📦' },
        { value: 'Generic', label: 'Genérico', icon: '⚙️' }
      ]
    }
  },
  computed: {
    totalDevices() {
      return this.devices.length
    },
    filteredCount() {
      return this.devices.length
    },
    isManualSelection() {
      return this.creationType === 'manual'
    }
  },
  methods: {
    selectCategory(category) {
      this.selectedCategory = category
      this.selectedBrand = 'all'
      this.selectedCollection = null
      this.$emit('filter-change', { type: 'category', value: category })
    },
    selectBrand(brand) {
      this.selectedBrand = brand
      this.selectedCategory = 'all'
      this.selectedCollection = null
      this.$emit('filter-change', { type: 'brand', value: brand })
    },
    emitSearch() {
      this.$emit('search-change', this.searchInput)
    },
    getCategoryCount(category) {
      if (category === 'all') return this.devices.length
      return this.devices.filter(d => d.category === category).length
    },
    getBrandCount(brand) {
      if (brand === 'all') return this.devices.length
      return this.devices.filter(d => d.brand === brand).length
    },
    toggleSidebar() {
      this.$emit('toggle-sidebar')
    },
    
    // Nuevos métodos para creación de colecciones
    startCreatingCollection() {
      this.showCreateCollection = !this.showCreateCollection
      if (!this.showCreateCollection) {
        this.resetCreationForm()
      }
    },

    resetCreationForm() {
      this.newCollectionName = ''
      this.creationType = 'filter'
      this.manuallySelectedDevices = []
      this.isEditingCollection = false
      this.editingCollectionId = null
      this.editingCollectionName = ''
    },

    getCurrentFilteredCount() {
      if (this.selectedCategory !== 'all') {
        return this.devices.filter(d => d.category === this.selectedCategory).length
      } else if (this.selectedBrand !== 'all') {
        return this.devices.filter(d => d.brand === this.selectedBrand).length
      }
      return this.devices.length
    },

    openDeviceSelector() {
      if (this.creationType === 'manual' && !this.newCollectionName.trim()) {
        alert('Por favor, ingresa un nombre para la vista primero')
        return
      }
      this.showDeviceSelector = true
    },

    closeDeviceSelector() {
      this.showDeviceSelector = false
    },

    handleDeviceSelection(selectedIds) {
      if (this.isEditingCollection) {
        // Actualizar colección existente
        const collection = this.collections.find(c => c.id === this.editingCollectionId)
        if (collection) {
          collection.deviceIds = selectedIds
          collection.updatedAt = new Date().toISOString()
          this.saveCollectionsToStorage()
          alert(`✓ Vista "${collection.name}" actualizada con ${selectedIds.length} dispositivos`)
          
          // Si la colección editada está activa, recargarla
          if (this.selectedCollection === this.editingCollectionId) {
            this.loadCollection(this.editingCollectionId)
          }
        }
        this.resetCreationForm()
        this.showCreateCollection = false
      } else {
        // Nueva colección manual
        this.manuallySelectedDevices = selectedIds
      }
      this.closeDeviceSelector()
    },

    saveNewCollection() {
      if (!this.newCollectionName.trim()) {
        alert('Por favor, ingresa un nombre para la vista')
        return
      }

      let deviceIds = []
      
      if (this.creationType === 'manual') {
        if (this.manuallySelectedDevices.length === 0) {
          alert('Por favor, selecciona al menos un dispositivo')
          return
        }
        deviceIds = this.manuallySelectedDevices
      } else {
        // Usar filtro actual
        if (this.selectedCategory !== 'all') {
          deviceIds = this.devices
            .filter(d => d.category === this.selectedCategory)
            .map(d => d.id)
        } else if (this.selectedBrand !== 'all') {
          deviceIds = this.devices
            .filter(d => d.brand === this.selectedBrand)
            .map(d => d.id)
        } else {
          deviceIds = this.devices.map(d => d.id)
        }
      }

      const newCollection = {
        id: Date.now(),
        name: this.newCollectionName,
        deviceIds: deviceIds,
        createdAt: new Date().toISOString(),
        creationType: this.creationType
      }

      this.collections.push(newCollection)
      this.saveCollectionsToStorage()
      
      alert(`✓ Vista "${newCollection.name}" guardada con ${deviceIds.length} dispositivos`)
      
      this.resetCreationForm()
      this.showCreateCollection = false
    },

    editCollection(collectionId) {
      const collection = this.collections.find(c => c.id === collectionId)
      if (!collection) return

      this.isEditingCollection = true
      this.editingCollectionId = collectionId
      this.editingCollectionName = collection.name
      this.manuallySelectedDevices = [...collection.deviceIds]
      this.showDeviceSelector = true
    },

    loadCollection(collectionId) {
      const collection = this.collections.find(c => c.id === collectionId)
      if (!collection) return

      this.selectedCollection = collectionId
      this.selectedCategory = 'all'
      this.selectedBrand = 'all'
      
      this.$emit('filter-change', { 
        type: 'collection', 
        value: collection.deviceIds 
      })
    },

    deleteCollection(collectionId) {
      const collection = this.collections.find(c => c.id === collectionId)
      if (!collection) return

      if (confirm(`¿Estás seguro de eliminar la vista "${collection.name}"?`)) {
        this.collections = this.collections.filter(c => c.id !== collectionId)
        this.saveCollectionsToStorage()
        
        if (this.selectedCollection === collectionId) {
          this.selectedCollection = null
          this.selectCategory('all')
        }
      }
    },

    getCollectionPreview(collection) {
      const deviceNames = collection.deviceIds
        .slice(0, 3)
        .map(id => {
          const device = this.devices.find(d => d.id === id)
          return device ? device.name.split(' ').slice(0, 2).join(' ') : ''
        })
        .filter(Boolean)
      
      const preview = deviceNames.join(', ')
      return collection.deviceIds.length > 3 
        ? `${preview}...` 
        : preview
    },

    saveCollectionsToStorage() {
      localStorage.setItem('deviceCollections', JSON.stringify(this.collections))
    },

    loadCollectionsFromStorage() {
      const saved = localStorage.getItem('deviceCollections')
      if (saved) {
        try {
          this.collections = JSON.parse(saved)
        } catch (e) {
          console.error('Error loading collections:', e)
        }
      }
    }
  },
  
  mounted() {
    this.loadCollectionsFromStorage()
  }
}
</script>

<style scoped>
.sidebar {
  position: fixed;
  left: 0;
  top: 0;
  height: 100vh;
  width: 300px;
  background: white;
  border-right: 1px solid #e0e0e0;
  overflow-y: auto;
  overflow-x: visible;
  box-shadow: 2px 0 10px rgba(0,0,0,0.05);
  transition: width 0.3s ease, min-width 0.3s ease;
  z-index: 100;
}

.sidebar.collapsed {
  width: 50px;
  min-width: 50px;
  overflow: visible;
}

.toggle-btn {
  position: fixed;
  top: 20px;
  left: 290px;
  width: 40px;
  height: 80px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: 2px solid white;
  border-radius: 0 15px 15px 0;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  z-index: 1001;
  box-shadow: 3px 3px 15px rgba(0,0,0,0.2);
  transition: all 0.3s ease;
}

.sidebar.collapsed .toggle-btn {
  left: 30px;
}

.toggle-btn:hover {
  width: 45px;
  background: linear-gradient(135deg, #5568d3 0%, #653a8b 100%);
  box-shadow: 4px 4px 20px rgba(0,0,0,0.3);
}

.toggle-btn span {
  font-weight: bold;
}

.sidebar-content {
  padding: 2rem 1.5rem;
  padding-right: 1rem;
  max-width: 100%;
  overflow-x: hidden;
}

.sidebar.collapsed .sidebar-content {
  display: none;
}

.sidebar h2 {
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
  color: #333;
}

.sidebar h3 {
  font-size: 0.9rem;
  margin-bottom: 1rem;
  color: #666;
  text-transform: uppercase;
  font-weight: 600;
  letter-spacing: 0.5px;
}

/* Buscador */
.search-box {
  position: relative;
  margin-bottom: 1.5rem;
  width: 100%;
  max-width: 100%;
}

.search-input {
  width: 100%;
  max-width: 100%;
  padding: 0.75rem 2.5rem 0.75rem 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  outline: none;
  box-sizing: border-box;
}

.search-input:focus {
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.search-icon {
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  font-size: 1.2rem;
  pointer-events: none;
}

/* Pestañas */
.filter-tabs {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.tab-btn {
  flex: 1;
  padding: 0.6rem 0.5rem;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: 600;
  transition: all 0.3s ease;
  color: #666;
}

.tab-btn:hover {
  background: #f8f9ff;
  border-color: #667eea;
}

.tab-btn.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-color: #667eea;
  color: white;
}

/* Contenido de pestañas */
.tab-content {
  margin-bottom: 1.5rem;
}

.filter-btn {
  width: 100%;
  max-width: 100%;
  display: flex;
  align-items: center;
  padding: 0.75rem 1rem;
  margin-bottom: 0.5rem;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.95rem;
  box-sizing: border-box;
}

.filter-btn:hover {
  background: #f8f9ff;
  border-color: #667eea;
  transform: translateX(5px);
}

.filter-btn.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-color: #667eea;
  color: white;
}

.filter-icon {
  font-size: 1.3rem;
  margin-right: 0.75rem;
  flex-shrink: 0;
}

.filter-name {
  flex: 1;
  text-align: left;
  font-weight: 500;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.filter-count {
  background: rgba(0,0,0,0.1);
  padding: 0.25rem 0.6rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: bold;
  flex-shrink: 0;
}

.filter-btn.active .filter-count {
  background: rgba(255,255,255,0.3);
}

/* Colecciones */
.create-collection-btn {
  width: 100%;
  padding: 0.75rem;
  margin-bottom: 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.create-collection-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.create-collection-form {
  background: #f8f9ff;
  padding: 1rem;
  border-radius: 10px;
  margin-bottom: 1rem;
  border: 2px solid #e8ebff;
}

.collection-input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.9rem;
  margin-bottom: 1rem;
  outline: none;
  transition: all 0.3s ease;
}

.collection-input:focus {
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

/* Opciones de creación */
.creation-options {
  margin-bottom: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.radio-option {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.radio-option:hover {
  border-color: #667eea;
  background: #fafbff;
}

.radio-option input[type="radio"] {
  cursor: pointer;
  width: 18px;
  height: 18px;
  accent-color: #667eea;
}

.radio-option span {
  font-size: 0.9rem;
  color: #333;
}

.select-devices-btn {
  width: 100%;
  padding: 0.75rem;
  margin-bottom: 0.75rem;
  background: white;
  color: #667eea;
  border: 2px solid #667eea;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.select-devices-btn:hover {
  background: #667eea;
  color: white;
}

.helper-text {
  font-size: 0.8rem;
  color: #666;
  margin-bottom: 0.75rem;
}

.save-collection-btn {
  width: 100%;
  padding: 0.75rem;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.save-collection-btn:hover:not(:disabled) {
  background: #5568d3;
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.save-collection-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
  opacity: 0.6;
}

.collections-list {
  max-height: 300px;
  overflow-y: auto;
}

.collection-item {
  display: flex;
  align-items: stretch;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  margin-bottom: 0.75rem;
  overflow: hidden;
  transition: all 0.3s ease;
}

.collection-item:hover {
  border-color: #667eea;
  box-shadow: 0 2px 10px rgba(102, 126, 234, 0.1);
}

.collection-item.active {
  border-color: #667eea;
  background: #f8f9ff;
}

.collection-info {
  flex: 1;
  padding: 0.75rem;
  cursor: pointer;
}

.collection-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
}

.collection-name {
  font-weight: 600;
  color: #333;
  font-size: 0.95rem;
}

.collection-count {
  background: #667eea;
  color: white;
  padding: 0.2rem 0.5rem;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: bold;
}

.collection-devices {
  font-size: 0.8rem;
  color: #666;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.collection-actions {
  display: flex;
  flex-direction: column;
}

.edit-collection-btn,
.delete-collection-btn {
  width: 50px;
  background: #667eea;
  color: white;
  border: none;
  cursor: pointer;
  font-size: 1.1rem;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  flex: 1;
}

.edit-collection-btn:hover {
  background: #5568d3;
}

.delete-collection-btn {
  background: #ff4757;
}

.delete-collection-btn:hover {
  background: #e84051;
}

.empty-message {
  text-align: center;
  color: #999;
  font-size: 0.9rem;
  padding: 2rem 1rem;
  font-style: italic;
}

/* Estadísticas */
.stats {
  background: #f8f9ff;
  padding: 1.5rem;
  border-radius: 10px;
  border: 2px solid #e8ebff;
  max-width: 100%;
  box-sizing: border-box;
}

.stat-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.75rem;
  gap: 0.5rem;
}

.stat-item:last-child {
  margin-bottom: 0;
}

.stat-label {
  color: #666;
  font-size: 0.9rem;
  flex-shrink: 1;
}

.stat-value {
  font-weight: bold;
  color: #667eea;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.collection-active {
  color: #2ecc71;
}

/* Scrollbar personalizada */
.sidebar::-webkit-scrollbar,
.collections-list::-webkit-scrollbar {
  width: 8px;
}

.sidebar::-webkit-scrollbar-track,
.collections-list::-webkit-scrollbar-track {
  background: #f1f1f1;
}

.sidebar::-webkit-scrollbar-thumb,
.collections-list::-webkit-scrollbar-thumb {
  background: #667eea;
  border-radius: 10px;
}

.sidebar::-webkit-scrollbar-thumb:hover,
.collections-list::-webkit-scrollbar-thumb:hover {
  background: #5568d3;
}
</style>