<template>
  <div class="app">
    <header class="header">
      <h1>📱 Responsividad de tu Página</h1>
      <div class="url-input-container">
        <input 
          v-model="websiteUrl" 
          type="url" 
          placeholder="Ingresa la URL de tu sitio (ej: https://google.com)"
          class="url-input"
          @keyup.enter="loadWebsite"
        />
        <button @click="loadWebsite" class="load-btn">Cargar</button>
      </div>
    </header>

    <div class="main-container" :class="{ 'sidebar-collapsed': isSidebarCollapsed }">
      <Sidebar 
        :devices="devices"
        :is-collapsed="isSidebarCollapsed"
        @filter-change="handleFilterChange"
        @search-change="handleSearchChange"
        @toggle-sidebar="toggleSidebar"
      />
      
      <DeviceGrid 
        :devices="filteredDevices"
        :website-url="currentUrl"
        :is-sidebar-collapsed="isSidebarCollapsed"
      />
    </div>
  </div>
</template>

<script>
import Sidebar from './components/Sidebar.vue'
import DeviceGrid from './components/DeviceGrid.vue'

export default {
  name: 'App',
  components: {
    Sidebar,
    DeviceGrid
  },
  data() {
    return {
      websiteUrl: '',
      currentUrl: '',
      filterType: 'category', // 'category', 'brand', 'collection'
      filterValue: 'all',
      collectionDeviceIds: [],
      searchQuery: '',
      isSidebarCollapsed: false,
      devices: [
        // === MÓVILES APPLE ===
        { id: 1, name: 'iPhone SE (2020/2022)', width: 375, height: 667, category: 'mobile', brand: 'Apple' },
        { id: 2, name: 'iPhone 12/13 Mini', width: 375, height: 812, category: 'mobile', brand: 'Apple' },
        { id: 3, name: 'iPhone 12/13/14', width: 390, height: 844, category: 'mobile', brand: 'Apple' },
        { id: 4, name: 'iPhone 12/13 Pro Max', width: 428, height: 926, category: 'mobile', brand: 'Apple' },
        { id: 5, name: 'iPhone 14 Plus', width: 428, height: 926, category: 'mobile', brand: 'Apple' },
        { id: 6, name: 'iPhone 14 Pro', width: 393, height: 852, category: 'mobile', brand: 'Apple' },
        { id: 7, name: 'iPhone 14 Pro Max', width: 430, height: 932, category: 'mobile', brand: 'Apple' },
        { id: 8, name: 'iPhone 15', width: 393, height: 852, category: 'mobile', brand: 'Apple' },
        { id: 9, name: 'iPhone 15 Plus', width: 430, height: 932, category: 'mobile', brand: 'Apple' },
        { id: 10, name: 'iPhone 15 Pro', width: 393, height: 852, category: 'mobile', brand: 'Apple' },
        { id: 11, name: 'iPhone 15 Pro Max', width: 430, height: 932, category: 'mobile', brand: 'Apple' },

        // === MÓVILES SAMSUNG ===
        { id: 12, name: 'Samsung Galaxy S21', width: 360, height: 800, category: 'mobile', brand: 'Samsung' },
        { id: 13, name: 'Samsung Galaxy S21+', width: 384, height: 854, category: 'mobile', brand: 'Samsung' },
        { id: 14, name: 'Samsung Galaxy S21 Ultra', width: 412, height: 915, category: 'mobile', brand: 'Samsung' },
        { id: 15, name: 'Samsung Galaxy S22', width: 360, height: 780, category: 'mobile', brand: 'Samsung' },
        { id: 16, name: 'Samsung Galaxy S22+', width: 384, height: 854, category: 'mobile', brand: 'Samsung' },
        { id: 17, name: 'Samsung Galaxy S22 Ultra', width: 412, height: 919, category: 'mobile', brand: 'Samsung' },
        { id: 18, name: 'Samsung Galaxy S23', width: 360, height: 780, category: 'mobile', brand: 'Samsung' },
        { id: 19, name: 'Samsung Galaxy S23+', width: 384, height: 854, category: 'mobile', brand: 'Samsung' },
        { id: 20, name: 'Samsung Galaxy S23 Ultra', width: 412, height: 919, category: 'mobile', brand: 'Samsung' },
        { id: 21, name: 'Samsung Galaxy A52', width: 360, height: 800, category: 'mobile', brand: 'Samsung' },
        { id: 22, name: 'Samsung Galaxy A53', width: 360, height: 800, category: 'mobile', brand: 'Samsung' },
        { id: 23, name: 'Samsung Galaxy Z Fold 4', width: 344, height: 882, category: 'mobile', brand: 'Samsung' },
        { id: 24, name: 'Samsung Galaxy Z Flip 4', width: 360, height: 748, category: 'mobile', brand: 'Samsung' },

        // === MÓVILES GOOGLE ===
        { id: 25, name: 'Google Pixel 6', width: 412, height: 915, category: 'mobile', brand: 'Google' },
        { id: 26, name: 'Google Pixel 6 Pro', width: 412, height: 892, category: 'mobile', brand: 'Google' },
        { id: 27, name: 'Google Pixel 7', width: 412, height: 915, category: 'mobile', brand: 'Google' },
        { id: 28, name: 'Google Pixel 7 Pro', width: 412, height: 892, category: 'mobile', brand: 'Google' },
        { id: 29, name: 'Google Pixel 8', width: 412, height: 915, category: 'mobile', brand: 'Google' },
        { id: 30, name: 'Google Pixel 8 Pro', width: 412, height: 892, category: 'mobile', brand: 'Google' },

        // === OTROS MÓVILES ===
        { id: 31, name: 'OnePlus 9', width: 412, height: 919, category: 'mobile', brand: 'OnePlus' },
        { id: 32, name: 'OnePlus 10 Pro', width: 412, height: 919, category: 'mobile', brand: 'OnePlus' },
        { id: 33, name: 'Xiaomi Mi 11', width: 393, height: 873, category: 'mobile', brand: 'Xiaomi' },
        { id: 34, name: 'Xiaomi 12', width: 393, height: 873, category: 'mobile', brand: 'Xiaomi' },
        { id: 35, name: 'Motorola Edge 30', width: 412, height: 919, category: 'mobile', brand: 'Motorola' },

        // === TABLETS APPLE ===
        { id: 36, name: 'iPad Mini (6th gen)', width: 744, height: 1133, category: 'tablet', brand: 'Apple' },
        { id: 37, name: 'iPad (9th/10th gen)', width: 810, height: 1080, category: 'tablet', brand: 'Apple' },
        { id: 38, name: 'iPad Air (4th/5th gen)', width: 820, height: 1180, category: 'tablet', brand: 'Apple' },
        { id: 39, name: 'iPad Pro 11" (2021/2022)', width: 834, height: 1194, category: 'tablet', brand: 'Apple' },
        { id: 40, name: 'iPad Pro 12.9" (2021/2022)', width: 1024, height: 1366, category: 'tablet', brand: 'Apple' },

        // === TABLETS SAMSUNG ===
        { id: 41, name: 'Samsung Galaxy Tab S7', width: 753, height: 1037, category: 'tablet', brand: 'Samsung' },
        { id: 42, name: 'Samsung Galaxy Tab S8', width: 800, height: 1280, category: 'tablet', brand: 'Samsung' },
        { id: 43, name: 'Samsung Galaxy Tab S8+', width: 800, height: 1280, category: 'tablet', brand: 'Samsung' },
        { id: 44, name: 'Samsung Galaxy Tab S8 Ultra', width: 960, height: 1848, category: 'tablet', brand: 'Samsung' },

        // === OTROS TABLETS ===
        { id: 45, name: 'Surface Pro 7', width: 912, height: 1368, category: 'tablet', brand: 'Microsoft' },
        { id: 46, name: 'Surface Pro 8', width: 880, height: 1368, category: 'tablet', brand: 'Microsoft' },
        { id: 47, name: 'Surface Pro 9', width: 880, height: 1368, category: 'tablet', brand: 'Microsoft' },
        { id: 48, name: 'Kindle Fire HD 10', width: 800, height: 1280, category: 'tablet', brand: 'Amazon' },

        // === LAPTOPS ===
        { id: 49, name: 'MacBook Air 13" M1/M2', width: 1440, height: 900, category: 'laptop', brand: 'Apple' },
        { id: 50, name: 'MacBook Pro 14" M1/M2', width: 1512, height: 982, category: 'laptop', brand: 'Apple' },
        { id: 51, name: 'MacBook Pro 16" M1/M2', width: 1728, height: 1117, category: 'laptop', brand: 'Apple' },
        { id: 52, name: 'Dell XPS 13', width: 1920, height: 1200, category: 'laptop', brand: 'Dell' },
        { id: 53, name: 'Dell XPS 15', width: 1920, height: 1200, category: 'laptop', brand: 'Dell' },
        { id: 54, name: 'Lenovo ThinkPad X1', width: 1920, height: 1080, category: 'laptop', brand: 'Lenovo' },
        { id: 55, name: 'HP Spectre x360', width: 1920, height: 1080, category: 'laptop', brand: 'HP' },
        { id: 56, name: 'ASUS ZenBook', width: 1920, height: 1080, category: 'laptop', brand: 'ASUS' },
        { id: 57, name: 'Microsoft Surface Laptop 4', width: 1536, height: 1024, category: 'laptop', brand: 'Microsoft' },
        { id: 58, name: 'Chromebook Standard', width: 1366, height: 768, category: 'laptop', brand: 'Generic' },

        // === DESKTOP/MONITORES ===
        { id: 59, name: 'Monitor HD 1080p', width: 1920, height: 1080, category: 'desktop', brand: 'Generic' },
        { id: 60, name: 'Monitor Full HD+', width: 2048, height: 1152, category: 'desktop', brand: 'Generic' },
        { id: 61, name: 'Monitor 2K QHD', width: 2560, height: 1440, category: 'desktop', brand: 'Generic' },
        { id: 62, name: 'Monitor 2K WQHD', width: 2560, height: 1600, category: 'desktop', brand: 'Generic' },
        { id: 63, name: 'Monitor Ultrawide 21:9', width: 3440, height: 1440, category: 'desktop', brand: 'Generic' },
        { id: 64, name: 'Monitor Ultrawide 32:9', width: 3840, height: 1080, category: 'desktop', brand: 'Generic' },
        { id: 65, name: 'Monitor 4K UHD', width: 3840, height: 2160, category: 'desktop', brand: 'Generic' },
        { id: 66, name: 'Monitor 5K', width: 5120, height: 2880, category: 'desktop', brand: 'Generic' },
        { id: 67, name: 'iMac 24" M1', width: 2240, height: 1260, category: 'desktop', brand: 'Apple' },
        { id: 68, name: 'Studio Display', width: 2560, height: 1440, category: 'desktop', brand: 'Apple' },
      ]
    }
  },
  computed: {
    filteredDevices() {
      let filtered = this.devices

      // Aplicar filtro por tipo (category, brand, collection)
      if (this.filterType === 'category' && this.filterValue !== 'all') {
        filtered = filtered.filter(device => device.category === this.filterValue)
      } else if (this.filterType === 'brand' && this.filterValue !== 'all') {
        filtered = filtered.filter(device => device.brand === this.filterValue)
      } else if (this.filterType === 'collection') {
        filtered = filtered.filter(device => this.collectionDeviceIds.includes(device.id))
      }

      // Filtrar por búsqueda
      if (this.searchQuery) {
        filtered = this.fuzzySearch(filtered, this.searchQuery)
      }

      return filtered
    }
  },
  methods: {
    loadWebsite() {
      if (this.websiteUrl) {
        let url = this.websiteUrl.trim()
        if (!url.startsWith('http://') && !url.startsWith('https://')) {
          url = 'https://' + url
        }
        this.currentUrl = url
      }
    },
    handleFilterChange(filter) {
      this.filterType = filter.type
      
      if (filter.type === 'collection') {
        this.collectionDeviceIds = filter.value
        this.filterValue = null
      } else {
        this.filterValue = filter.value
        this.collectionDeviceIds = []
      }
    },
    handleSearchChange(query) {
      this.searchQuery = query
    },
    toggleSidebar() {
      this.isSidebarCollapsed = !this.isSidebarCollapsed
    },
    
    fuzzySearch(devices, query) {
      const queryLower = query.toLowerCase().trim()
      
      if (!queryLower) return devices
      
      const searchTerms = queryLower.split(/\s+/).filter(term => term.length > 0)
      
      return devices.filter(device => {
        const searchableText = `${device.name} ${device.brand} ${device.category}`.toLowerCase()
        
        const allTermsMatch = searchTerms.every(term => searchableText.includes(term))
        
        if (allTermsMatch) return true
        
        const deviceWords = searchableText.split(/[\s\/\-]+/)
        const matchCount = searchTerms.filter(term => 
          deviceWords.some(word => word.includes(term) || term.includes(word))
        ).length
        
        const matchPercentage = matchCount / searchTerms.length
        if (matchPercentage >= 0.7) return true
        
        const nameWords = device.name.toLowerCase().split(/[\s\/\-]+/)
        const queryWords = queryLower.split(/[\s\/\-]+/)
        
        const wordMatches = queryWords.filter(qWord => 
          nameWords.some(nWord => 
            nWord.includes(qWord) || qWord.includes(nWord) || this.isSimilar(qWord, nWord)
          )
        ).length
        
        return (wordMatches / queryWords.length) >= 0.6
      })
    },
    
    isSimilar(word1, word2) {
      if (!isNaN(word1) && !isNaN(word2)) {
        return word1 === word2
      }
      
      if (word1.length >= 3 && word2.length >= 3) {
        return word1.includes(word2) || word2.includes(word1)
      }
      
      return false
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: #f5f5f5;
}

.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.header h1 {
  font-size: 2rem;
  margin-bottom: 1.5rem;
  text-align: center;
}

.url-input-container {
  max-width: 800px;
  margin: 0 auto;
  display: flex;
  gap: 1rem;
}

.url-input {
  flex: 1;
  padding: 1rem 1.5rem;
  border: none;
  border-radius: 50px;
  font-size: 1rem;
  outline: none;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.load-btn {
  padding: 1rem 2.5rem;
  background: white;
  color: #667eea;
  border: none;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.load-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.15);
}

.main-container {
  display: flex;
  flex: 1;
  overflow: hidden;
  margin-left: 300px;
  transition: margin-left 0.3s ease;
}

.main-container.sidebar-collapsed {
  margin-left: 50px;
}
</style>