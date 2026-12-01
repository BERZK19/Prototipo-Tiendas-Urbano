# Prototipo-Tiendas-Urbano

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tiendas Urbano — Vestuario Femenino Importado de China (HU-01 a HU-17)</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Playfair Display & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            serif: ['Playfair Display', 'serif'],
          },
          colors: {
            crema: '#FAF8F5',
            arena: '#F2EDE6',
            carbon: '#18181B',
            burdeo: '#8B2635',
            burdeoHover: '#701D2A',
            terracota: '#B55239',
            grisSuave: '#E5E0D8',
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #FAF8F5;
      color: #18181B;
    }
    /* Scrollbar editorial sutil */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #FAF8F5; }
    ::-webkit-scrollbar-thumb { background: #D4CFC7; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #A8A29E; }

    /* Slider de precio en burdeo */
    input[type="range"] {
      accent-color: #8B2635;
    }

    /* ===================================================================== */
    /* MODO VISTA MÓVIL INTERACTIVO (HU-17)                                  */
    /* ===================================================================== */
    body.mobile-mode {
      background-color: #E7E2DA;
      overflow-x: hidden;
    }
    body.mobile-mode #appViewport {
      max-width: 390px !important;
      width: 390px !important;
      margin: 1.25rem auto 2.5rem auto !important;
      border: 11px solid #18181B;
      border-radius: 40px;
      box-shadow: 0 25px 60px -12px rgba(24, 24, 27, 0.38);
      background-color: #FAF8F5;
      overflow-x: hidden !important;
      min-height: 780px;
      position: relative;
    }
    body.mobile-mode #mobileStatusBar {
      display: flex !important;
    }
    body.mobile-mode #reservationBanner,
    body.mobile-mode header {
      top: 0 !important;
    }
    body.mobile-mode .m-stack {
      flex-direction: column !important;
    }
    body.mobile-mode .m-grid-1 {
      grid-template-columns: repeat(1, minmax(0, 1fr)) !important;
    }
    body.mobile-mode .m-grid-2 {
      grid-template-columns: repeat(2, minmax(0, 1fr)) !important;
    }
    body.mobile-mode .m-full {
      width: 100% !important;
      max-width: 100% !important;
    }
    body.mobile-mode .m-hide {
      display: none !important;
    }
    body.mobile-mode .m-show {
      display: block !important;
    }
    body.mobile-mode .m-show-flex {
      display: flex !important;
    }
    body.mobile-mode .m-scroll-x {
      overflow-x: auto !important;
      white-space: nowrap !important;
      -webkit-overflow-scrolling: touch;
    }
    /* Filtros colapsables en Vista Móvil */
    body.mobile-mode #filtersAsidePanel {
      display: none !important;
    }
    body.mobile-mode #filtersAsidePanel.filters-open {
      display: block !important;
    }
    /* Ajuste limpio de Modales y Drawer del Carro dentro de 390px */
    body.mobile-mode .mobile-modal-backdrop {
      padding: 0.75rem !important;
      align-items: center !important;
      justify-content: center !important;
    }
    body.mobile-mode .mobile-modal-card {
      max-width: 368px !important;
      width: 100% !important;
      max-height: 88vh !important;
      overflow-y: auto !important;
      border-radius: 1.25rem !important;
    }
    body.mobile-mode #cartDrawerOverlay {
      justify-content: center !important;
      padding: 0.75rem !important;
    }
    body.mobile-mode .mobile-drawer-panel {
      max-width: 368px !important;
      width: 100% !important;
      height: 90vh !important;
      margin: auto !important;
      border-radius: 1.5rem !important;
      overflow: hidden !important;
    }
    body.mobile-mode .mobile-compact-pad {
      padding-left: 1rem !important;
      padding-right: 1rem !important;
    }
  </style>
</head>
<body class="font-sans antialiased min-h-screen flex flex-col bg-crema text-carbon">

  <!-- ======================================================================= -->
  <!-- BARRA SUPERIOR DE DEMO / SPRINT REVIEW (HU-15, HU-16, HU-17)            -->
  <!-- ======================================================================= -->
  <div class="bg-carbon text-crema text-xs py-2 px-4 border-b border-zinc-800 sticky top-0 z-50">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <!-- Indicador izquierdo -->
      <div class="flex items-center gap-2">
        <span class="inline-block w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
        <span class="font-semibold tracking-wide uppercase text-zinc-200">Prototipo Completo · Tiendas Urbano</span>
        <span class="hidden sm:inline text-zinc-600">|</span>
        <span class="hidden sm:inline text-zinc-400">HU-01 a HU-17 activas</span>
      </div>

      <!-- Controles derechos -->
      <div class="flex flex-wrap items-center gap-2">
        <!-- Selector de Rol en vivo (HU-16) -->
        <div class="flex items-center gap-1.5 bg-zinc-800/90 border border-zinc-700 rounded-full px-3 py-1">
          <span class="text-zinc-400">Rol (HU-16):</span>
          <select id="roleSelector" onchange="changeRole(this.value)"
            class="bg-transparent text-amber-300 font-semibold focus:outline-none cursor-pointer">
            <option value="Administrador" class="text-carbon">Administrador</option>
            <option value="Bodega" class="text-carbon">Bodega</option>
            <option value="Cliente" class="text-carbon">Cliente</option>
          </select>
        </div>

        <!-- Botón Vista Móvil (HU-17) -->
        <button id="mobileToggleBtn" onclick="toggleMobileView()"
          class="bg-zinc-800 hover:bg-zinc-700 text-crema border border-zinc-600 px-3 py-1 rounded-full font-medium transition cursor-pointer">
          📱 Vista Móvil (HU-17)
        </button>

        <!-- Botón Alertas Operativas (HU-15) -->
        <button onclick="jumpToAlerts()"
          class="bg-zinc-800 hover:bg-zinc-700 text-crema border border-zinc-600 px-3 py-1 rounded-full font-medium transition flex items-center gap-1.5 cursor-pointer">
          <span>Alertas</span>
          <span id="topAlertsBadge" class="bg-burdeo text-white text-[10px] font-bold px-1.5 py-0.2 rounded-full">0</span>
        </button>

        <!-- Botón Monitor Bodega -->
        <button onclick="openInventoryModal()"
          class="bg-zinc-800 hover:bg-zinc-700 text-crema border border-zinc-600 px-3 py-1 rounded-full font-medium transition flex items-center gap-1.5 cursor-pointer">
          <svg class="w-3.5 h-3.5 text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01"/></svg>
          <span>Monitor Bodega</span>
        </button>
      </div>
    </div>
  </div>

  <!-- Contenedor adaptable para simular smartphone (HU-17) -->
  <div id="appViewport" class="flex-1 flex flex-col transition-all duration-300">

    <!-- Barra de Estado de Smartphone (Visible solo en Vista Móvil HU-17) -->
    <div id="mobileStatusBar" class="hidden bg-carbon text-crema px-5 py-2 text-[11px] font-semibold items-center justify-between select-none">
      <span>09:41</span>
      <div class="w-16 h-3.5 bg-zinc-900 rounded-full border border-zinc-700"></div>
      <div class="flex items-center gap-1.5 text-[10px]">
        <span>5G</span>
        <span>Wi-Fi</span>
        <span>100%</span>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- BANNER ADHESIVO DE RESERVA TEMPORAL DE STOCK (HU-04)                  -->
    <!-- ===================================================================== -->
    <div id="reservationBanner" class="hidden bg-burdeo text-white py-2.5 px-4 shadow-md sticky top-[41px] z-40">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3 text-xs sm:text-sm">
        <div class="flex items-center gap-2">
          <svg class="w-4 h-4 text-amber-300 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
          <span>
            <strong>Stock reservado temporalmente (HU-04)</strong> mientras completas tu pago. Tiempo restante:
            <span id="reservationTimer" class="font-mono font-bold bg-black/25 px-2 py-0.5 rounded ml-1">10:00</span>
          </span>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="openCheckoutModal()" class="bg-white text-burdeo hover:bg-crema px-3 py-1 rounded-full text-xs font-semibold transition cursor-pointer">
            Volver al pago
          </button>
          <button onclick="cancelReservation('Reserva cancelada por el cliente. El stock fue liberado inmediatamente en bodega.')"
            class="bg-black/25 hover:bg-black/40 text-white border border-white/30 px-3 py-1 rounded-full text-xs font-medium transition cursor-pointer">
            Cancelar pago
          </button>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- HEADER EDITORIAL Y NAVEGACIÓN POR PESTAÑAS SEGÚN ROL                  -->
    <!-- ===================================================================== -->
    <header class="bg-crema/95 backdrop-blur border-b border-grisSuave sticky top-[41px] z-30">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
        <div class="flex items-center justify-between gap-4">
          <!-- Logo Editorial -->
          <a href="#" onclick="switchTab('tienda'); resetFilters(); return false;" class="flex flex-col shrink-0">
            <span class="font-serif text-xl sm:text-3xl font-bold tracking-tight text-carbon leading-none">TIENDAS URBANO</span>
            <span class="text-[10px] tracking-[0.2em] uppercase text-terracota font-medium mt-0.5">Vestuario Femenino Importado de China</span>
          </a>

          <!-- Buscador Desktop (HU-01) -->
          <div class="hidden md:flex flex-1 max-w-md relative m-hide">
            <input id="searchInput" type="text" placeholder="Buscar poleras, blazers, parkas, pantalones..."
              class="w-full bg-white border border-grisSuave rounded-full py-2 pl-10 pr-4 text-sm focus:outline-none focus:border-burdeo transition"
              oninput="handleSearchInput(this.value)" />
            <svg class="w-4 h-4 text-zinc-400 absolute left-3.5 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
          </div>

          <!-- Botón Carro de Compras (HU-03) -->
          <div class="flex items-center gap-2 shrink-0">
            <button onclick="openCartDrawer()"
              class="relative flex items-center gap-2 bg-carbon hover:bg-zinc-800 text-crema px-4 py-2.5 rounded-full text-xs sm:text-sm font-medium transition shadow-sm cursor-pointer">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"/></svg>
              <span class="hidden sm:inline m-hide">Carro</span>
              <span id="cartBadge" class="bg-burdeo text-white text-xs font-bold w-5 h-5 rounded-full flex items-center justify-center">0</span>
            </button>
          </div>
        </div>

        <!-- Buscador Móvil -->
        <div class="md:hidden mt-3 m-show">
          <div class="relative">
            <input id="searchInputMobile" type="text" placeholder="Buscar prendas..."
              class="w-full bg-white border border-grisSuave rounded-full py-2 pl-9 pr-4 text-sm focus:outline-none focus:border-burdeo"
              oninput="handleSearchInput(this.value)" />
            <svg class="w-4 h-4 text-zinc-400 absolute left-3 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
          </div>
        </div>

        <!-- Navegación Principal por Pestañas (Restringida por Rol HU-16) -->
        <nav id="mainNavTabs" class="mt-3.5 pt-3 border-t border-grisSuave/80 flex items-center gap-2 m-scroll-x" aria-label="Secciones principales">
          <button data-tab="tienda" onclick="switchTab('tienda')" class="nav-tab-btn px-4 py-1.5 rounded-full text-xs font-semibold transition cursor-pointer">
            Tienda
          </button>
          <button data-tab="cuenta" onclick="switchTab('cuenta')" class="nav-tab-btn px-4 py-1.5 rounded-full text-xs font-semibold transition cursor-pointer">
            Mi Cuenta y Pedidos
          </button>
          <button data-tab="bodega" onclick="switchTab('bodega')" class="nav-tab-btn px-4 py-1.5 rounded-full text-xs font-semibold transition cursor-pointer">
            Bodega
          </button>
          <button data-tab="admin" onclick="switchTab('admin')" class="nav-tab-btn px-4 py-1.5 rounded-full text-xs font-semibold transition cursor-pointer">
            Administración
          </button>
        </nav>
      </div>
    </header>

    <!-- ===================================================================== -->
    <!-- PESTAÑA 1: TIENDA (HU-01 CATÁLOGO Y FILTROS + HU-02 DETALLE)          -->
    <!-- ===================================================================== -->
    <div id="view-tienda" class="view-section flex-1 flex flex-col">
      <!-- Hero Editorial Compacto -->
      <section class="bg-arena border-b border-grisSuave">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-7 sm:py-9 flex flex-col md:flex-row items-start md:items-center justify-between gap-5 m-stack mobile-compact-pad">
          <div class="max-w-2xl">
            <span class="inline-block text-[11px] font-semibold uppercase tracking-widest text-burdeo mb-1.5">Importación Directa desde China · Stock Real en Santiago</span>
            <h1 class="font-serif text-2xl sm:text-4xl font-semibold text-carbon leading-tight">
              Vestuario femenino importado de China, sin quiebres de stock.
            </h1>
            <p class="text-xs sm:text-sm text-zinc-600 mt-2 leading-relaxed">
              Comercializamos poleras, blazers, pantalones, parkas, chaquetas y trajes de baño importados directamente desde China, con bodega central en Santiago y despachos a todo Chile. Reemplazamos las ventas manuales por redes sociales con stock sincronizado en vivo. Cupones: <strong class="text-burdeo">URBANO10</strong> y <strong class="text-burdeo">MUJER15</strong>.
            </p>
          </div>
          <div class="flex flex-wrap gap-2.5 text-xs text-zinc-600">
            <div class="bg-white/85 border border-grisSuave rounded-xl px-3.5 py-2 flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
              <span>Bodega Santiago sincronizada</span>
            </div>
            <div class="bg-white/85 border border-grisSuave rounded-xl px-3.5 py-2 flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-burdeo"></span>
              <span>Reserva 10 min · Pago TLS</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Catálogo + Sidebar Filtros -->
      <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-7 mobile-compact-pad">
        <!-- Botón colapsable de filtros para móvil real y Vista Móvil (HU-17) -->
        <div class="lg:hidden mb-4 m-show">
          <button id="mobileFilterToggleBtn" type="button" onclick="toggleMobileFilters()"
            class="w-full bg-white border border-grisSuave hover:border-carbon text-carbon py-3 px-4 rounded-2xl text-xs font-semibold flex items-center justify-between shadow-xs transition cursor-pointer">
            <span class="flex items-center gap-2">
              <svg class="w-4 h-4 text-burdeo" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 4a1 1 0 011-1h16a1 1 0 011 1v2.586a1 1 0 01-.293.707l-6.414 6.414a1 1 0 00-.293.707V17l-4 4v-6.586a1 1 0 00-.293-.707L3.293 7.293A1 1 0 013 6.586V4z"/></svg>
              <span>Filtrar prendas (Categoría, talla, color, stock)</span>
            </span>
            <span id="mobileFilterChevron" class="text-burdeo font-bold">Mostrar ▾</span>
          </button>
        </div>

        <div class="flex flex-col lg:flex-row gap-7 m-stack">
          <!-- Sidebar Filtros (HU-01) - Colapsable en móvil -->
          <aside id="filtersAsidePanel" class="hidden lg:block w-full lg:w-64 shrink-0 m-full">
            <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm space-y-5">
              <div class="flex items-center justify-between border-b border-grisSuave pb-3">
                <h2 class="font-serif text-lg font-semibold text-carbon">Filtros</h2>
                <button onclick="resetFilters()" class="text-xs text-burdeo hover:underline font-medium cursor-pointer">Limpiar todo</button>
              </div>

              <!-- Toggle Disponibilidad (CA-1.2) -->
              <div class="flex items-center justify-between bg-crema p-3 rounded-xl border border-grisSuave">
                <label for="inStockOnly" class="text-xs font-semibold text-carbon cursor-pointer select-none">
                  Solo con stock disponible
                </label>
                <input id="inStockOnly" type="checkbox" onchange="applyFilters()" class="w-4 h-4 accent-burdeo rounded cursor-pointer" />
              </div>

              <!-- Categoría -->
              <div>
                <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-500 mb-2">Categoría</h3>
                <div id="categoryFilters" class="flex flex-wrap lg:flex-col gap-1.5"></div>
              </div>

              <!-- Talla -->
              <div>
                <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-500 mb-2">Talla</h3>
                <div id="sizeFilters" class="grid grid-cols-4 gap-2"></div>
              </div>

              <!-- Color -->
              <div>
                <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-500 mb-2">Color</h3>
                <div id="colorFilters" class="flex flex-wrap gap-1.5"></div>
              </div>

              <!-- Precio Máximo -->
              <div>
                <div class="flex items-center justify-between mb-1.5">
                  <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Precio máximo</h3>
                  <span id="priceValueLabel" class="text-xs font-bold text-burdeo">$60.000</span>
                </div>
                <input id="priceRange" type="range" min="15000" max="60000" step="1000" value="60000"
                  oninput="updatePriceLabel(this.value); applyFilters();" class="w-full cursor-pointer" />
                <div class="flex justify-between text-[10px] text-zinc-400 mt-1">
                  <span>$15.000</span>
                  <span>$60.000</span>
                </div>
              </div>
            </div>
          </aside>

          <!-- Grilla de Prendas -->
          <section class="flex-1">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-5">
              <p id="resultsCount" class="text-sm text-zinc-600 font-medium">Mostrando 9 prendas</p>
              <span class="text-xs text-zinc-500">Precios en pesos chilenos (CLP)</span>
            </div>

            <div id="productGrid" class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-6 m-grid-1"></div>

            <!-- Estado vacío -->
            <div id="emptyState" class="hidden bg-white border border-grisSuave rounded-2xl p-10 text-center">
              <p class="font-serif text-xl text-carbon mb-2">No encontramos prendas con esos filtros</p>
              <p class="text-sm text-zinc-500 mb-4">Prueba ampliando el rango de precio o desactivando algún filtro.</p>
              <button onclick="resetFilters()" class="bg-carbon text-crema px-5 py-2 rounded-full text-sm font-medium hover:bg-zinc-800 transition cursor-pointer">
                Ver todo el catálogo
              </button>
            </div>
          </section>
        </div>
      </main>
    </div>

    <!-- ===================================================================== -->
    <!-- PESTAÑA 2: MI CUENTA Y PEDIDOS (HU-06, HU-11, HU-13)                  -->
    <!-- ===================================================================== -->
    <div id="view-cuenta" class="view-section hidden flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-6">
      <div class="flex flex-wrap items-end justify-between gap-3 border-b border-grisSuave pb-4">
        <div>
          <span class="text-xs font-semibold uppercase tracking-widest text-terracota">Área de Clienta · HU-06 / HU-11 / HU-13</span>
          <h1 class="font-serif text-3xl font-semibold text-carbon mt-1">Mi Cuenta y Pedidos</h1>
        </div>
        <button id="authToggleBtn" onclick="toggleClientSession()"
          class="bg-white border border-grisSuave hover:border-carbon text-carbon px-4 py-2 rounded-full text-xs font-semibold transition cursor-pointer">
          Cerrar Sesión
        </button>
      </div>

      <!-- Panel cuando sesión está cerrada -->
      <div id="loggedOutPanel" class="hidden bg-white border border-grisSuave rounded-2xl p-8 max-w-md mx-auto text-center space-y-4 shadow-sm">
        <h2 class="font-serif text-2xl font-semibold text-carbon">Inicia sesión en Tiendas Urbano</h2>
        <p class="text-xs text-zinc-600">Accede a tu historial de compras, direcciones guardadas y gestión de devoluciones.</p>
        <input id="loginEmailInput" type="email" value="camila.morales@correo.cl"
          class="w-full border border-grisSuave rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-burdeo" />
        <button onclick="toggleClientSession()"
          class="w-full bg-carbon hover:bg-burdeo text-white py-3 rounded-xl text-sm font-semibold transition cursor-pointer">
          Ingresar como Camila Morales
        </button>
      </div>

      <!-- Panel cuando sesión está activa -->
      <div id="loggedInPanel" class="space-y-6">
        <!-- Perfil y Direcciones Guardadas -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-5 m-grid-1">
          <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm flex items-center gap-4">
            <div class="w-12 h-12 rounded-full bg-burdeo/10 text-burdeo font-serif text-lg font-bold flex items-center justify-center shrink-0">CM</div>
            <div>
              <h2 class="font-serif text-lg font-semibold text-carbon">Camila Morales</h2>
              <p class="text-xs text-zinc-500">camila.morales@correo.cl</p>
              <span class="inline-block mt-1 text-[10px] font-semibold uppercase tracking-wider px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700">Cuenta verificada</span>
            </div>
          </div>

          <div class="md:col-span-2 bg-white border border-grisSuave rounded-2xl p-5 shadow-sm">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-500 mb-2">Direcciones guardadas</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs m-grid-1">
              <div class="bg-crema border border-grisSuave rounded-xl p-3">
                <div class="font-semibold text-carbon flex items-center justify-between">
                  <span>Casa (Principal)</span>
                  <span class="text-[10px] text-burdeo font-bold">Santiago</span>
                </div>
                <p class="text-zinc-600 mt-1">Av. Providencia 1420, Depto 604, Providencia, RM.</p>
              </div>
              <div class="bg-crema border border-grisSuave rounded-xl p-3">
                <div class="font-semibold text-carbon flex items-center justify-between">
                  <span>Oficina</span>
                  <span class="text-[10px] text-zinc-500 font-semibold">Las Condes</span>
                </div>
                <p class="text-zinc-600 mt-1">Av. Apoquindo 4500, Piso 8, Las Condes, RM.</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Historial de Pedidos -->
        <div class="bg-white border border-grisSuave rounded-2xl shadow-sm overflow-hidden">
          <div class="px-6 py-4 border-b border-grisSuave flex flex-wrap items-center justify-between gap-2 bg-arena/40">
            <h2 class="font-serif text-xl font-semibold text-carbon">Historial de Pedidos</h2>
            <span class="text-xs text-zinc-500">Cancela pedidos antes del despacho (HU-13) o solicita devoluciones (HU-11)</span>
          </div>
          <div id="clientOrdersList" class="divide-y divide-grisSuave"></div>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- PESTAÑA 3: BODEGA (HU-07, HU-08, HU-11, HU-15)                        -->
    <!-- ===================================================================== -->
    <div id="view-bodega" class="view-section hidden flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-6">
      <div class="flex flex-wrap items-end justify-between gap-3 border-b border-grisSuave pb-4">
        <div>
          <span class="text-xs font-semibold uppercase tracking-widest text-terracota">Operación Logística · HU-07 / HU-08 / HU-15</span>
          <h1 class="font-serif text-3xl font-semibold text-carbon mt-1">Panel de Bodega Central</h1>
        </div>
        <button onclick="openInventoryModal()"
          class="bg-carbon hover:bg-zinc-800 text-crema px-4 py-2 rounded-full text-xs font-semibold transition cursor-pointer">
          Ver Tabla Completa de Stock
        </button>
      </div>

      <!-- Alertas Operativas Automáticas (HU-15) -->
      <div id="bodegaAlertsAnchor" class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm space-y-3">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="font-serif text-xl font-semibold text-carbon">Alertas Operativas en Tiempo Real (HU-15)</h2>
            <p class="text-xs text-zinc-500">Detecta quiebres de stock (0 u.), stock crítico (≤ 2 u.), pedidos pendientes y devoluciones por revisar.</p>
          </div>
          <span id="bodegaAlertsCount" class="bg-burdeo/10 text-burdeo text-xs font-bold px-3 py-1 rounded-full">0 alertas</span>
        </div>
        <div id="bodegaAlertsList" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3 max-h-60 overflow-y-auto pr-1 m-grid-1"></div>
      </div>

      <!-- Listado Diario de Pedidos (HU-07) + Devoluciones (HU-11) -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 m-grid-1">
        <div class="lg:col-span-2 space-y-6">
          <!-- Listado Diario -->
          <div class="bg-white border border-grisSuave rounded-2xl shadow-sm overflow-hidden">
            <div class="px-5 py-4 border-b border-grisSuave bg-arena/40 flex items-center justify-between">
              <h2 class="font-serif text-xl font-semibold text-carbon">Listado Diario de Pedidos (HU-07)</h2>
              <span id="pendingPrepCount" class="text-xs font-semibold bg-amber-100 text-amber-800 px-2.5 py-1 rounded-full">0 por preparar</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left text-xs sm:text-sm">
                <thead class="bg-crema text-zinc-500 uppercase text-[11px] border-b border-grisSuave">
                  <tr>
                    <th class="py-3 px-4">Pedido</th>
                    <th class="py-3 px-4">Clienta / Despacho</th>
                    <th class="py-3 px-4">Prendas</th>
                    <th class="py-3 px-4">Estado</th>
                    <th class="py-3 px-4 text-right">Acción (HU-08)</th>
                  </tr>
                </thead>
                <tbody id="bodegaOrdersBody" class="divide-y divide-grisSuave"></tbody>
              </table>
            </div>
          </div>

          <!-- Gestión de Devoluciones Pendientes (HU-11) -->
          <div class="bg-white border border-grisSuave rounded-2xl shadow-sm overflow-hidden">
            <div class="px-5 py-4 border-b border-grisSuave bg-arena/40 flex items-center justify-between">
              <h2 class="font-serif text-xl font-semibold text-carbon">Devoluciones y Reingresos de Stock (HU-11)</h2>
              <span id="pendingReturnsCount" class="text-xs font-semibold bg-purple-100 text-purple-800 px-2.5 py-1 rounded-full">0 pendientes</span>
            </div>
            <div id="bodegaReturnsList" class="divide-y divide-grisSuave p-4"></div>
          </div>
        </div>

        <!-- Ajuste Manual de Inventario (HU-08) -->
        <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm space-y-4 h-fit">
          <div>
            <h2 class="font-serif text-xl font-semibold text-carbon">Ajuste Manual de Inventario (HU-08)</h2>
            <p class="text-xs text-zinc-500 mt-0.5">Registra mermas, conteos físicos o reposiciones con motivo obligatorio.</p>
          </div>
          <form id="inventoryAdjustForm" onsubmit="submitInventoryAdjustment(event)" class="space-y-3 text-xs">
            <div>
              <label class="block font-semibold text-zinc-600 mb-1">Prenda, Color y Talla</label>
              <select id="adjustVariantSelect" class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-crema focus:outline-none focus:border-burdeo"></select>
            </div>
            <div class="grid grid-cols-2 gap-2.5">
              <div>
                <label class="block font-semibold text-zinc-600 mb-1">Tipo</label>
                <select id="adjustTypeSelect" class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-crema">
                  <option value="-1">Merma / Rebaja (-)</option>
                  <option value="1">Reposición (+)</option>
                </select>
              </div>
              <div>
                <label class="block font-semibold text-zinc-600 mb-1">Unidades</label>
                <input id="adjustQtyInput" type="number" min="1" max="50" value="1" class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-crema" />
              </div>
            </div>
            <div>
              <label class="block font-semibold text-zinc-600 mb-1">Motivo obligatorio *</label>
              <input id="adjustReasonInput" type="text" required placeholder="Ej: Prenda con mancha / ingreso reposición"
                class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-white focus:outline-none focus:border-burdeo" />
            </div>
            <button type="submit" class="w-full bg-carbon hover:bg-burdeo text-white py-2.5 rounded-xl font-semibold transition cursor-pointer">
              Registrar Ajuste Auditado
            </button>
          </form>

          <div class="pt-3 border-t border-grisSuave">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-500 mb-2">Bitácora de Ajustes</h3>
            <ul id="adjustmentLogList" class="space-y-2 max-h-52 overflow-y-auto text-xs"></ul>
          </div>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- PESTAÑA 4: ADMINISTRACIÓN (HU-10, HU-12, HU-15, HU-16)                -->
    <!-- ===================================================================== -->
    <div id="view-admin" class="view-section hidden flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-8">
      <div class="flex flex-wrap items-end justify-between gap-3 border-b border-grisSuave pb-4">
        <div>
          <span class="text-xs font-semibold uppercase tracking-widest text-terracota">Gestión Comercial · HU-10 / HU-12 / HU-15 / HU-16</span>
          <h1 class="font-serif text-3xl font-semibold text-carbon mt-1">Panel de Administración</h1>
        </div>
        <div class="flex items-center gap-2">
          <select id="reportPeriodSelect" onchange="renderAdminReports()"
            class="bg-white border border-grisSuave rounded-full px-3.5 py-2 text-xs font-semibold text-carbon focus:outline-none focus:border-burdeo cursor-pointer">
            <option value="all">Período: Todo el historial</option>
            <option value="month">Período: Este mes</option>
            <option value="week">Período: Últimos 7 días</option>
            <option value="today">Período: Hoy</option>
          </select>
          <button onclick="downloadSalesCSV()"
            class="bg-burdeo hover:bg-burdeoHover text-white px-4 py-2 rounded-full text-xs font-semibold transition cursor-pointer">
            ↓ Descargar CSV (HU-12)
          </button>
        </div>
      </div>

      <!-- KPIs Reportes Comerciales (HU-12) -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 m-grid-2">
        <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm">
          <span class="text-xs text-zinc-500 font-medium">Ventas Totales (CLP)</span>
          <p id="kpiTotalSales" class="font-serif text-2xl sm:text-3xl font-bold text-carbon mt-1">$0</p>
          <span class="text-[11px] text-emerald-700 font-medium">Pedidos confirmados/despachados</span>
        </div>
        <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm">
          <span class="text-xs text-zinc-500 font-medium">Pedidos Confirmados</span>
          <p id="kpiConfirmedOrders" class="font-serif text-2xl sm:text-3xl font-bold text-carbon mt-1">0</p>
          <span class="text-[11px] text-zinc-500">Excluye cancelados</span>
        </div>
        <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm">
          <span class="text-xs text-zinc-500 font-medium">Ticket Promedio</span>
          <p id="kpiAvgTicket" class="font-serif text-2xl sm:text-3xl font-bold text-burdeo mt-1">$0</p>
          <span class="text-[11px] text-zinc-500">Promedio por compra</span>
        </div>
        <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm">
          <span class="text-xs text-zinc-500 font-medium">Tasa de Devolución</span>
          <p id="kpiReturnRate" class="font-serif text-2xl sm:text-3xl font-bold text-carbon mt-1">0%</p>
          <span class="text-[11px] text-zinc-500">Solicitudes HU-11 sobre total</span>
        </div>
      </div>

      <!-- Gráfico Ventas por Categoría (HU-12) + Alertas Resumen (HU-15) -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 m-grid-1">
        <div class="lg:col-span-2 bg-white border border-grisSuave rounded-2xl p-5 shadow-sm space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="font-serif text-xl font-semibold text-carbon">Ventas por Categoría y Prendas Destacadas (HU-12)</h2>
            <span class="text-xs text-zinc-400">Actualizado en vivo</span>
          </div>
          <div id="categorySalesChart" class="space-y-3"></div>
          <div class="pt-3 border-t border-grisSuave flex flex-wrap items-center justify-between gap-2 text-xs">
            <span class="text-zinc-500">Prenda más vendida del período:</span>
            <strong id="topSellingGarment" class="text-burdeo">—</strong>
          </div>
        </div>

        <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="font-serif text-xl font-semibold text-carbon">Alertas (HU-15)</h2>
            <button onclick="switchTab('bodega')" class="text-xs text-burdeo hover:underline font-semibold cursor-pointer">Ir a Bodega →</button>
          </div>
          <div id="adminAlertsSummary" class="space-y-2 max-h-64 overflow-y-auto pr-1 text-xs"></div>
        </div>
      </div>

      <!-- Gestión de Catálogo y Promociones (HU-10) -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 m-grid-1">
        <!-- Crear nueva prenda -->
        <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm space-y-3">
          <h2 class="font-serif text-xl font-semibold text-carbon">Nueva Prenda (HU-10)</h2>
          <form onsubmit="createNewProduct(event)" class="space-y-3 text-xs">
            <div>
              <label class="block font-semibold text-zinc-600 mb-1">Nombre de la prenda *</label>
              <input id="newProdName" type="text" required placeholder="Ej: Blazer Cruzado Arena"
                class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-crema focus:outline-none focus:border-burdeo" />
            </div>
            <div class="grid grid-cols-2 gap-2.5">
              <div>
                <label class="block font-semibold text-zinc-600 mb-1">Categoría</label>
                <select id="newProdCategory" class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-crema">
                  <option value="Poleras">Poleras</option>
                  <option value="Blazers">Blazers</option>
                  <option value="Pantalones">Pantalones</option>
                  <option value="Parkas">Parkas</option>
                  <option value="Chaquetas">Chaquetas</option>
                  <option value="Trajes de baño">Trajes de baño</option>
                </select>
              </div>
              <div>
                <label class="block font-semibold text-zinc-600 mb-1">Precio CLP *</label>
                <input id="newProdPrice" type="number" min="9990" max="150000" step="1000" value="39990" required
                  class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-crema" />
              </div>
            </div>
            <div>
              <label class="block font-semibold text-zinc-600 mb-1">Descripción breve</label>
              <input id="newProdDesc" type="text" placeholder="Ej: Diseño femenino de corte relajado..."
                class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-crema" />
            </div>
            <button type="submit" class="w-full bg-carbon hover:bg-burdeo text-white py-2.5 rounded-xl font-semibold transition cursor-pointer">
              + Publicar en Catálogo
            </button>
          </form>
        </div>

        <!-- Gestor de Cupones Promocionales (HU-10) -->
        <div class="lg:col-span-2 bg-white border border-grisSuave rounded-2xl p-5 shadow-sm space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="font-serif text-xl font-semibold text-carbon">Gestor de Cupones Promocionales (HU-10)</h2>
              <p class="text-xs text-zinc-500">Los cupones activos funcionan de inmediato en el Carro de Compras.</p>
            </div>
          </div>

          <form onsubmit="createCoupon(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 text-xs m-grid-1">
            <input id="newCouponCode" type="text" required placeholder="Código (ej: VERANO20)"
              class="border border-grisSuave rounded-xl px-3 py-2 uppercase bg-crema focus:outline-none focus:border-burdeo" />
            <input id="newCouponPct" type="number" min="5" max="60" value="20" required placeholder="% Descuento"
              class="border border-grisSuave rounded-xl px-3 py-2 bg-crema focus:outline-none focus:border-burdeo" />
            <button type="submit" class="bg-burdeo hover:bg-burdeoHover text-white py-2 px-4 rounded-xl font-semibold transition cursor-pointer">
              + Crear Cupón
            </button>
          </form>

          <div id="adminCouponsList" class="grid grid-cols-1 sm:grid-cols-2 gap-3 m-grid-1"></div>
        </div>
      </div>

      <!-- Tabla CRUD de Catálogo (HU-10) -->
      <div class="bg-white border border-grisSuave rounded-2xl shadow-sm overflow-hidden">
        <div class="px-5 py-4 border-b border-grisSuave bg-arena/40 flex flex-wrap items-center justify-between gap-2">
          <h2 class="font-serif text-xl font-semibold text-carbon">Catálogo de Prendas — Precios y Estado (HU-10)</h2>
          <span class="text-xs text-zinc-500">Edita precios en vivo o activa/pausa prendas</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left text-xs sm:text-sm">
            <thead class="bg-crema text-zinc-500 uppercase text-[11px] border-b border-grisSuave">
              <tr>
                <th class="py-3 px-4">Prenda</th>
                <th class="py-3 px-4">Categoría</th>
                <th class="py-3 px-4">Precio CLP</th>
                <th class="py-3 px-4 text-center">Stock Disp.</th>
                <th class="py-3 px-4 text-center">Estado</th>
                <th class="py-3 px-4 text-right">Acciones</th>
              </tr>
            </thead>
            <tbody id="adminProductsBody" class="divide-y divide-grisSuave"></tbody>
          </table>
        </div>
      </div>

      <!-- Matriz de Control de Permisos y Roles (HU-16) -->
      <div class="bg-white border border-grisSuave rounded-2xl p-5 shadow-sm space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="font-serif text-xl font-semibold text-carbon">Matriz de Permisos y Roles (HU-16)</h2>
            <p class="text-xs text-zinc-500">Cambia el rol en la barra superior oscura para comprobar las restricciones reales de navegación.</p>
          </div>
          <span id="adminActiveRoleTag" class="bg-carbon text-crema text-xs font-semibold px-3 py-1 rounded-full">Rol activo: Administrador</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left text-xs sm:text-sm border border-grisSuave rounded-xl overflow-hidden">
            <thead class="bg-crema text-zinc-600 uppercase text-[11px]">
              <tr>
                <th class="py-2.5 px-4">Rol del Sistema</th>
                <th class="py-2.5 px-4 text-center">Tienda y Compras</th>
                <th class="py-2.5 px-4 text-center">Mi Cuenta / Postventa</th>
                <th class="py-2.5 px-4 text-center">Bodega / Ajustes</th>
                <th class="py-2.5 px-4 text-center">Catálogo / Reportes / Roles</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-grisSuave text-xs">
              <tr>
                <td class="py-2.5 px-4 font-bold text-carbon">Administrador</td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Permitido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Permitido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Permitido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Permitido</span></td>
              </tr>
              <tr>
                <td class="py-2.5 px-4 font-bold text-carbon">Bodega</td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Consulta</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-zinc-100 text-zinc-400 font-medium">Restringido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Permitido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-zinc-100 text-zinc-400 font-medium">Restringido</span></td>
              </tr>
              <tr>
                <td class="py-2.5 px-4 font-bold text-carbon">Vendedor</td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Permitido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-zinc-100 text-zinc-400 font-medium">Restringido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-zinc-100 text-zinc-400 font-medium">Solo lectura</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-amber-50 text-amber-800 font-semibold">Catálogo y Promos</span></td>
              </tr>
              <tr>
                <td class="py-2.5 px-4 font-bold text-carbon">Cliente</td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Permitido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Permitido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-zinc-100 text-zinc-400 font-medium">Restringido</span></td>
                <td class="py-2.5 px-4 text-center"><span class="px-2 py-0.5 rounded-full bg-zinc-100 text-zinc-400 font-medium">Restringido</span></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- Footer Editorial -->
    <footer class="bg-carbon text-zinc-400 text-xs py-7 px-4 mt-auto">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 m-stack">
        <div>
          <span class="font-serif text-lg text-crema font-semibold">TIENDAS URBANO</span>
          <p class="mt-0.5">Vestuario femenino importado directamente desde China · Bodega Central Santiago · Despachos a todo Chile.</p>
        </div>
        <div class="text-center sm:text-right">
          <p>Prototipo Interactivo Completo (HU-01 a HU-17) — Diego Linco, Simone Juica, Samuel Godoy</p>
          <p class="text-zinc-500 mt-0.5">Cumplimiento Ley 21.719 · Transacciones cifradas TLS sin almacenamiento de tarjetas</p>
        </div>
      </div>
    </footer>
  </div>

  <!-- ======================================================================= -->
  <!-- MODAL 1: DETALLE DEL PRODUCTO (HU-02)                                   -->
  <!-- ======================================================================= -->
  <div id="productModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto mobile-modal-backdrop">
    <div class="bg-crema rounded-2xl max-w-3xl w-full overflow-hidden shadow-2xl border border-grisSuave my-auto mobile-modal-card">
      <div class="grid grid-cols-1 md:grid-cols-2 m-grid-1">
        <div class="relative bg-arena min-h-[240px] md:min-h-[420px]">
          <img id="modalImg" src="" alt="" class="w-full h-full object-cover" />
          <button onclick="closeProductModal()" class="md:hidden m-show-flex absolute top-3 right-3 bg-white/90 text-carbon p-2 rounded-full shadow cursor-pointer">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
          </button>
        </div>
        <div class="p-6 sm:p-7 flex flex-col justify-between bg-white">
          <div>
            <div class="flex items-start justify-between gap-2">
              <span id="modalCategory" class="text-[11px] font-semibold uppercase tracking-widest text-terracota"></span>
              <button onclick="closeProductModal()" class="hidden md:block text-zinc-400 hover:text-carbon transition cursor-pointer">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
              </button>
            </div>
            <h2 id="modalTitle" class="font-serif text-2xl font-semibold text-carbon mt-1"></h2>
            <p id="modalPrice" class="text-xl font-bold text-burdeo mt-2"></p>
            <p id="modalDesc" class="text-sm text-zinc-600 mt-3 leading-relaxed"></p>

            <!-- Selector de Color -->
            <div class="mt-5">
              <span class="text-xs font-semibold uppercase tracking-wider text-zinc-500 block mb-2">Color: <strong id="selectedColorName" class="text-carbon"></strong></span>
              <div id="modalColorOptions" class="flex flex-wrap gap-2"></div>
            </div>

            <!-- Selector de Talla (CA-2.2) -->
            <div class="mt-5">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-semibold uppercase tracking-wider text-zinc-500">Talla</span>
                <span class="text-[11px] text-zinc-400">Tallas tachadas sin stock</span>
              </div>
              <div id="modalSizeOptions" class="grid grid-cols-4 gap-2"></div>
            </div>

            <!-- Caja de Stock Real (CA-2.1) -->
            <div id="modalStockBox" class="mt-5 p-3 rounded-xl border text-xs sm:text-sm flex items-center gap-2"></div>
          </div>

          <div class="mt-6 pt-4 border-t border-grisSuave">
            <button id="addToCartBtn" onclick="addSelectedToCart()"
              class="w-full bg-carbon hover:bg-burdeo disabled:bg-zinc-300 disabled:cursor-not-allowed text-white py-3.5 rounded-xl font-semibold text-sm transition shadow-sm cursor-pointer">
              Agregar al carro de compras
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ======================================================================= -->
  <!-- DRAWER LATERAL DEL CARRO DE COMPRAS (HU-03 + HU-14)                     -->
  <!-- ======================================================================= -->
  <div id="cartDrawerOverlay" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex justify-end">
    <div class="bg-crema w-full max-w-md h-full flex flex-col shadow-2xl mobile-drawer-panel">
      <div class="p-5 bg-white border-b border-grisSuave flex items-center justify-between">
        <div>
          <h2 class="font-serif text-xl font-semibold text-carbon">Tu Carro de Compras</h2>
          <p id="cartHeaderSubtitle" class="text-xs text-zinc-500">0 artículos seleccionados</p>
        </div>
        <button onclick="closeCartDrawer()" class="p-2 text-zinc-500 hover:text-carbon rounded-full hover:bg-arena transition cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-5 space-y-3.5"></div>

      <div class="p-5 bg-white border-t border-grisSuave space-y-3.5">
        <!-- Cupón (HU-03) -->
        <div>
          <div class="flex gap-2">
            <input id="couponInput" type="text" placeholder="Cupón (URBANO10 o MUJER15)"
              class="flex-1 bg-crema border border-grisSuave rounded-xl px-3 py-2 text-xs uppercase focus:outline-none focus:border-burdeo" />
            <button onclick="applyCoupon()" class="bg-arena hover:bg-grisSuave text-carbon px-4 py-2 rounded-xl text-xs font-semibold transition cursor-pointer">
              Aplicar
            </button>
          </div>
          <p id="couponFeedback" class="text-xs mt-1 hidden"></p>
        </div>

        <!-- Selección de Despacho y Fecha Estimada (HU-14) -->
        <div>
          <label class="text-[11px] font-semibold text-zinc-500 uppercase tracking-wider block mb-1.5">Despacho y Fecha Estimada (HU-14)</label>
          <div class="grid grid-cols-3 gap-1.5">
            <button id="shipRetiro" onclick="setShipping('retiro')" class="py-2 px-2 rounded-xl border text-[11px] font-medium transition cursor-pointer">
              Retiro Tienda<br><strong>$0</strong>
            </button>
            <button id="shipSantiago" onclick="setShipping('santiago')" class="py-2 px-2 rounded-xl border text-[11px] font-medium transition cursor-pointer">
              Santiago<br><strong>$3.990</strong>
            </button>
            <button id="shipRegiones" onclick="setShipping('regiones')" class="py-2 px-2 rounded-xl border text-[11px] font-medium transition cursor-pointer">
              Regiones<br><strong>$5.990</strong>
            </button>
          </div>
          <p id="cartEtaText" class="text-[11px] text-emerald-700 font-medium mt-1.5"></p>
        </div>

        <!-- Desglose CLP -->
        <div class="space-y-1 text-sm pt-2 border-t border-grisSuave">
          <div class="flex justify-between text-zinc-600">
            <span>Subtotal</span>
            <span id="cartSubtotal">$0</span>
          </div>
          <div id="cartDiscountRow" class="hidden flex justify-between text-emerald-700 font-medium">
            <span id="cartDiscountLabel">Descuento</span>
            <span id="cartDiscount">-$0</span>
          </div>
          <div class="flex justify-between text-zinc-600">
            <span>Despacho</span>
            <span id="cartShipping">$3.990</span>
          </div>
          <div class="flex justify-between text-base font-bold text-carbon pt-2 border-t border-grisSuave">
            <span>Total Final</span>
            <span id="cartTotal" class="text-burdeo">$0</span>
          </div>
        </div>

        <button id="goToCheckoutBtn" onclick="startCheckoutReservation()"
          class="w-full bg-burdeo hover:bg-burdeoHover disabled:bg-zinc-300 disabled:cursor-not-allowed text-white py-3.5 rounded-xl font-semibold text-sm transition shadow-md cursor-pointer">
          Ir a Pagar (Reservar Stock)
        </button>
      </div>
    </div>
  </div>

  <!-- ======================================================================= -->
  <!-- MODAL 2: PASARELA DE PAGO Y CONFIRMACIÓN (HU-04, HU-05, HU-09, HU-14)   -->
  <!-- ======================================================================= -->
  <div id="checkoutModal" class="hidden fixed inset-0 z-50 bg-black/65 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto mobile-modal-backdrop">
    <div class="bg-white rounded-2xl max-w-2xl w-full overflow-hidden shadow-2xl border border-grisSuave my-auto mobile-modal-card">
      <!-- Vista 1: Formulario de Pago -->
      <div id="checkoutFormView">
        <div class="bg-carbon text-crema px-6 py-4 flex items-center justify-between">
          <div class="flex items-center gap-2.5">
            <svg class="w-5 h-5 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>
            <div>
              <h2 class="font-serif text-lg font-semibold leading-tight">Pasarela de Pago Segura (HU-05)</h2>
              <p class="text-[11px] text-zinc-400">Proveedor Autorizado · Conexión TLS 1.3</p>
            </div>
          </div>
          <button onclick="closeCheckoutModalOnly()" class="text-zinc-400 hover:text-white text-xs underline cursor-pointer">Minimizar</button>
        </div>

        <div class="p-6 space-y-4">
          <!-- Aviso de Seguridad (CA-5.1) -->
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3 flex items-start gap-2.5">
            <svg class="w-5 h-5 text-emerald-700 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
            <p class="text-xs text-emerald-900 leading-relaxed">
              <strong>Transacción cifrada mediante proveedor autorizado.</strong> Tiendas Urbano no almacena los datos de tu tarjeta bancaria.
            </p>
          </div>

          <!-- Selector Cuenta Registrada vs Invitado (HU-09) -->
          <div class="bg-crema border border-grisSuave rounded-xl p-3 space-y-2">
            <span class="text-[11px] font-semibold uppercase tracking-wider text-zinc-500 block">Modalidad de Compra (HU-09)</span>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
              <button id="modeRegisteredBtn" type="button" onclick="setCheckoutMode('registered')"
                class="py-2 px-3 rounded-lg border text-xs font-semibold transition cursor-pointer">
                Usar mi cuenta registrada
              </button>
              <button id="modeGuestBtn" type="button" onclick="setCheckoutMode('guest')"
                class="py-2 px-3 rounded-lg border text-xs font-semibold transition cursor-pointer">
                Comprar como Invitado (sin crear cuenta)
              </button>
            </div>
          </div>

          <!-- Datos del Cliente -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 m-grid-1">
            <div>
              <label class="text-xs font-semibold text-zinc-600 block mb-1">Nombre completo</label>
              <input id="checkoutName" type="text" value="Camila Morales"
                class="w-full border border-grisSuave rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:border-burdeo" />
            </div>
            <div>
              <label class="text-xs font-semibold text-zinc-600 block mb-1">Correo electrónico (comprobante)</label>
              <input id="checkoutEmail" type="email" value="camila.morales@correo.cl"
                class="w-full border border-grisSuave rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:border-burdeo" />
            </div>
            <div class="sm:col-span-2">
              <label class="text-xs font-semibold text-zinc-600 block mb-1">Dirección de despacho</label>
              <input id="checkoutAddress" type="text" value="Av. Providencia 1420, Depto 604, Santiago"
                class="w-full border border-grisSuave rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:border-burdeo" />
            </div>
          </div>

          <!-- Resumen de Despacho y Total -->
          <div class="bg-arena rounded-xl px-4 py-3 flex flex-wrap items-center justify-between gap-2">
            <div>
              <span id="checkoutShippingSummary" class="text-xs font-semibold text-zinc-700 block"></span>
              <span id="checkoutEtaSummary" class="text-[11px] text-emerald-700 font-medium"></span>
            </div>
            <div class="text-right">
              <span class="text-[11px] text-zinc-500 block">Total a pagar</span>
              <span id="checkoutTotalDisplay" class="text-xl font-bold text-burdeo">$0</span>
            </div>
          </div>

          <!-- Botones de Demo HU-04 / HU-05 -->
          <div class="flex flex-col sm:flex-row gap-3 pt-1">
            <button onclick="processPaymentSuccess()"
              class="flex-1 bg-emerald-700 hover:bg-emerald-800 text-white py-3.5 px-4 rounded-xl font-semibold text-sm transition shadow-md cursor-pointer">
              Pagar ahora (Simular Éxito)
            </button>
            <button onclick="processPaymentRejected()"
              class="sm:w-auto bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 py-3.5 px-4 rounded-xl font-semibold text-sm transition cursor-pointer">
              Simular Pago Rechazado
            </button>
          </div>
        </div>
      </div>

      <!-- Vista 2: Comprobante y Vista Previa de Correo (CA-5.2) -->
      <div id="checkoutSuccessView" class="hidden">
        <div class="bg-emerald-700 text-white px-6 py-5 text-center">
          <div class="w-12 h-12 bg-white/20 rounded-full flex items-center justify-center mx-auto mb-2">
            <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/></svg>
          </div>
          <h2 class="font-serif text-2xl font-semibold">¡Pago Confirmado con Éxito!</h2>
          <p class="text-sm text-emerald-100 mt-1">Stock descontado definitivamente y pedido enviado a Bodega.</p>
          <div class="inline-block mt-3 bg-black/25 px-4 py-1 rounded-full text-sm font-mono font-bold tracking-wider">
            Pedido <span id="orderNumberDisplay">#TU-2026-0000</span>
          </div>
        </div>

        <div class="p-6 space-y-5 max-h-[65vh] overflow-y-auto">
          <div class="border border-grisSuave rounded-2xl overflow-hidden shadow-sm">
            <div class="bg-arena px-4 py-2.5 border-b border-grisSuave flex items-center justify-between text-xs text-zinc-600">
              <span><strong>Vista previa correo enviado a:</strong> <span id="emailPreviewTo"></span></span>
              <span class="bg-emerald-100 text-emerald-800 px-2 py-0.5 rounded-full font-semibold">Enviado</span>
            </div>
            <div class="p-5 bg-white text-sm space-y-3">
              <p class="font-serif text-lg font-semibold text-carbon">TIENDAS URBANO — Comprobante de Compra</p>
              <p class="text-zinc-600 text-xs">Hola <strong id="emailPreviewName"></strong>, recibimos tu pago correctamente. Tu pedido <strong id="emailPreviewOrder"></strong> pasó a estado <span class="text-emerald-700 font-semibold">Pago Confirmado</span>.</p>
              <div id="emailPreviewItems" class="border-t border-b border-grisSuave py-3 space-y-2 text-xs"></div>
              <div class="text-xs space-y-1 text-zinc-600">
                <p><strong>Despacho:</strong> <span id="emailPreviewDelivery"></span></p>
                <p><strong>Dirección:</strong> <span id="emailPreviewAddress"></span></p>
                <p class="text-sm font-bold text-carbon pt-1">Total Pagado: <span id="emailPreviewTotal" class="text-burdeo"></span></p>
              </div>
            </div>
          </div>

          <div class="flex flex-wrap gap-3">
            <button onclick="finishOrderFlow()" class="flex-1 bg-carbon hover:bg-zinc-800 text-white py-3 rounded-xl font-semibold text-sm transition cursor-pointer">
              Volver a la tienda
            </button>
            <button onclick="finishOrderFlow(); openInventoryModal();" class="bg-arena hover:bg-grisSuave text-carbon px-4 py-3 rounded-xl font-semibold text-sm transition cursor-pointer">
              Verificar en Monitor Bodega
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ======================================================================= -->
  <!-- MODAL 3: SOLICITUD DE DEVOLUCIÓN / CAMBIO (HU-11)                       -->
  <!-- ======================================================================= -->
  <div id="returnModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4 mobile-modal-backdrop">
    <div class="bg-white rounded-2xl max-w-md w-full overflow-hidden shadow-2xl border border-grisSuave mobile-modal-card">
      <div class="bg-carbon text-crema px-5 py-4 flex items-center justify-between">
        <h2 class="font-serif text-lg font-semibold">Solicitar Devolución / Cambio (HU-11)</h2>
        <button onclick="closeReturnModal()" class="text-zinc-400 hover:text-white cursor-pointer">✕</button>
      </div>
      <form onsubmit="submitReturnRequest(event)" class="p-5 space-y-4 text-xs sm:text-sm">
        <input id="returnOrderIdInput" type="hidden" />
        <p class="text-zinc-600">Pedido seleccionado: <strong id="returnOrderLabel" class="font-mono text-carbon"></strong></p>
        <div>
          <label class="block text-xs font-semibold text-zinc-600 mb-1">Motivo de la solicitud *</label>
          <select id="returnReasonSelect" class="w-full border border-grisSuave rounded-xl px-3 py-2.5 bg-crema focus:outline-none focus:border-burdeo">
            <option value="Talla incorrecta">Talla incorrecta</option>
            <option value="Prenda con defecto">Prenda con defecto</option>
            <option value="Cambio de opinión">Cambio de opinión</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-zinc-600 mb-1">Comentarios adicionales</label>
          <textarea id="returnNotesInput" rows="2" placeholder="Indica detalles opcionales..."
            class="w-full border border-grisSuave rounded-xl px-3 py-2 bg-crema focus:outline-none focus:border-burdeo"></textarea>
        </div>
        <div class="bg-arena p-3 rounded-xl text-xs text-zinc-700">
          Tu solicitud se enviará a Bodega para validar el reingreso de las prendas y procesar tu reembolso.
        </div>
        <div class="flex justify-end gap-2">
          <button type="button" onclick="closeReturnModal()" class="px-4 py-2 rounded-xl border border-grisSuave text-zinc-700 font-semibold cursor-pointer">Cancelar</button>
          <button type="submit" class="px-4 py-2 rounded-xl bg-burdeo hover:bg-burdeoHover text-white font-semibold cursor-pointer">Enviar Solicitud</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ======================================================================= -->
  <!-- MODAL 4: MONITOR DE INVENTARIO EN BODEGA (SPRINT REVIEW)                -->
  <!-- ======================================================================= -->
  <div id="inventoryModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4 mobile-modal-backdrop">
    <div class="bg-white rounded-2xl max-w-4xl w-full max-h-[85vh] flex flex-col shadow-2xl border border-grisSuave overflow-hidden mobile-modal-card">
      <div class="bg-carbon text-crema px-6 py-4 flex items-center justify-between">
        <div>
          <h2 class="font-serif text-xl font-semibold">Monitor de Inventario en Tiempo Real (Bodega)</h2>
          <p class="text-xs text-zinc-400">Verifica stock Disponible, Reservado (HU-04) y Vendido (HU-05) por talla y color</p>
        </div>
        <button onclick="closeInventoryModal()" class="text-zinc-400 hover:text-white p-1 cursor-pointer">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div class="overflow-y-auto p-5 flex-1">
        <table class="w-full text-left border-collapse text-xs sm:text-sm">
          <thead>
            <tr class="border-b border-grisSuave text-zinc-500 uppercase text-[11px]">
              <th class="py-2.5 px-3">Prenda</th>
              <th class="py-2.5 px-3">Color</th>
              <th class="py-2.5 px-3">Talla</th>
              <th class="py-2.5 px-3 text-center">Disponible</th>
              <th class="py-2.5 px-3 text-center">Reservado (HU-04)</th>
              <th class="py-2.5 px-3 text-center">Vendido (HU-05)</th>
            </tr>
          </thead>
          <tbody id="inventoryTableBody" class="divide-y divide-grisSuave/60"></tbody>
        </table>
      </div>
    </div>
  </div>

  <!-- Contenedor de Notificaciones Toast (Sin alert() ni confirm()) -->
  <div id="toastContainer" class="fixed bottom-5 right-5 z-50 space-y-2 max-w-sm pointer-events-none"></div>

  <!-- ======================================================================= -->
  <!-- LÓGICA COMPLETA DE LA APLICACIÓN (HU-01 A HU-17)                        -->
  <!-- ======================================================================= -->
  <script>
    // Formateador de pesos chilenos (CLP)
    const formatCLP = (amount) => '$' + Math.round(amount).toLocaleString('es-CL');

    // Fallback SVG editorial elegante por si alguna imagen externa no carga
    function getFallbackSVG(title, bgHex) {
      const safeTitle = encodeURIComponent(title);
      return `data:image/svg+xml;charset=UTF-8,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='750' viewBox='0 0 600 750'%3E%3Crect width='600' height='750' fill='%23${bgHex}'/%3E%3Ctext x='50%25' y='46%25' dominant-baseline='middle' text-anchor='middle' font-family='Georgia, serif' font-size='26' fill='%2318181B'%3ETIENDAS URBANO%3C/text%3E%3Ctext x='50%25' y='54%25' dominant-baseline='middle' text-anchor='middle' font-family='sans-serif' font-size='17' fill='%2352525B'%3E${safeTitle}%3C/text%3E%3C/svg%3E`;
    }

    // Cálculo dinámico de fecha estimada en días hábiles (HU-14)
    function getEstimatedDateText(businessDays) {
      const d = new Date();
      let added = 0;
      while (added < businessDays) {
        d.setDate(d.getDate() + 1);
        if (d.getDay() !== 0 && d.getDay() !== 6) added++;
      }
      return d.toLocaleDateString('es-CL', { weekday: 'short', day: 'numeric', month: 'short' });
    }

    // =====================================================================
    // DATOS INICIALES: 9 PRENDAS EN 6 CATEGORÍAS DE VESTUARIO FEMENINO
    // =====================================================================
    const products = [
      {
        id: 'p1',
        name: 'Polera Ribbed Básica Algodón',
        category: 'Poleras',
        price: 18990,
        active: true,
        description: 'Polera femenina importada de China en algodón acanalado suave con calce entallado y cuello redondo reforzado. Stock real en bodega Santiago.',
        image: 'https://images.unsplash.com/photo-1581044777550-4cfa60707c03?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'F2EFE9',
        variants: [
          { colorName: 'Blanco', colorHex: '#FFFFFF', sizes: { S: { available: 5, reserved: 0, sold: 2 }, M: { available: 4, reserved: 0, sold: 1 }, L: { available: 3, reserved: 0, sold: 0 }, XL: { available: 2, reserved: 0, sold: 0 } } },
          { colorName: 'Negro',  colorHex: '#18181B', sizes: { S: { available: 3, reserved: 0, sold: 1 }, M: { available: 4, reserved: 0, sold: 0 }, L: { available: 0, reserved: 0, sold: 0 }, XL: { available: 1, reserved: 0, sold: 0 } } }
        ]
      },
      {
        id: 'p2',
        name: 'Polera Crop Lino Natural',
        category: 'Poleras',
        price: 21990,
        active: true,
        description: 'Polera crop importada de China en mezcla fresca de lino natural. (Temporalmente agotada para demostrar el filtro "Solo con stock disponible" CA-1.2).',
        image: 'https://images.unsplash.com/photo-1434389677669-e08b4cac3105?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'EFECE6',
        variants: [
          { colorName: 'Blanco', colorHex: '#FFFFFF', sizes: { S: { available: 0, reserved: 0, sold: 3 }, M: { available: 0, reserved: 0, sold: 2 }, L: { available: 0, reserved: 0, sold: 1 }, XL: { available: 0, reserved: 0, sold: 0 } } },
          { colorName: 'Beige',  colorHex: '#D6C7B2', sizes: { S: { available: 0, reserved: 0, sold: 1 }, M: { available: 0, reserved: 0, sold: 1 }, L: { available: 0, reserved: 0, sold: 0 }, XL: { available: 0, reserved: 0, sold: 0 } } }
        ]
      },
      {
        id: 'p3',
        name: 'Blazer Estructurado Sastrero',
        category: 'Blazers',
        price: 46990,
        active: true,
        description: 'Blazer femenino de importación directa desde China con corte sastrero, hombreras sutiles y forro interior satinado.',
        image: 'https://images.unsplash.com/photo-1591047139829-d91aecb6caea?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'EAE4DC',
        variants: [
          { colorName: 'Beige', colorHex: '#D6C7B2', sizes: { S: { available: 2, reserved: 0, sold: 1 }, M: { available: 3, reserved: 0, sold: 2 }, L: { available: 1, reserved: 0, sold: 0 }, XL: { available: 0, reserved: 0, sold: 0 } } },
          { colorName: 'Negro', colorHex: '#18181B', sizes: { S: { available: 0, reserved: 0, sold: 1 }, M: { available: 3, reserved: 0, sold: 1 }, L: { available: 2, reserved: 0, sold: 0 }, XL: { available: 1, reserved: 0, sold: 0 } } }
        ]
      },
      {
        id: 'p4',
        name: 'Blazer Oversize Burdeo',
        category: 'Blazers',
        price: 48990,
        active: true,
        description: 'Blazer oversize importado de China con doble botonadura y bolsillos con tapa en tono burdeo editorial.',
        image: 'https://images.unsplash.com/photo-1548624313-0396c75e4b1a?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'EEDEE0',
        variants: [
          { colorName: 'Burdeo', colorHex: '#8B2635', sizes: { S: { available: 3, reserved: 0, sold: 0 }, M: { available: 2, reserved: 0, sold: 1 }, L: { available: 2, reserved: 0, sold: 0 }, XL: { available: 0, reserved: 0, sold: 0 } } },
          { colorName: 'Negro',  colorHex: '#18181B', sizes: { S: { available: 2, reserved: 0, sold: 0 }, M: { available: 3, reserved: 0, sold: 0 }, L: { available: 1, reserved: 0, sold: 0 }, XL: { available: 1, reserved: 0, sold: 0 } } }
        ]
      },
      {
        id: 'p5',
        name: 'Pantalón Cargo Urbano Tiro Alto',
        category: 'Pantalones',
        price: 29990,
        active: true,
        description: 'Pantalón cargo tiro alto importado de China en gabardina de algodón con bolsillos laterales funcionales y caída cómoda.',
        image: 'https://images.unsplash.com/photo-1594633312681-425c7b97ccd1?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'E3E5DC',
        variants: [
          { colorName: 'Verde Oliva', colorHex: '#556B2F', sizes: { S: { available: 3, reserved: 0, sold: 1 }, M: { available: 4, reserved: 0, sold: 2 }, L: { available: 2, reserved: 0, sold: 0 }, XL: { available: 1, reserved: 0, sold: 0 } } },
          { colorName: 'Negro',       colorHex: '#18181B', sizes: { S: { available: 2, reserved: 0, sold: 0 }, M: { available: 0, reserved: 0, sold: 1 }, L: { available: 3, reserved: 0, sold: 0 }, XL: { available: 2, reserved: 0, sold: 0 } } }
        ]
      },
      {
        id: 'p6',
        name: 'Pantalón Wide Leg Sastrero',
        category: 'Pantalones',
        price: 34990,
        active: true,
        description: 'Pantalón wide leg femenino importado directamente desde China con pierna amplia y pinzas frontales que estilizan la figura.',
        image: 'https://images.unsplash.com/photo-1541099649105-f69ad21f3246?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'DDE3EA',
        variants: [
          { colorName: 'Beige', colorHex: '#D6C7B2', sizes: { S: { available: 3, reserved: 0, sold: 1 }, M: { available: 4, reserved: 0, sold: 0 }, L: { available: 2, reserved: 0, sold: 0 }, XL: { available: 0, reserved: 0, sold: 0 } } },
          { colorName: 'Denim', colorHex: '#3B5998', sizes: { S: { available: 2, reserved: 0, sold: 0 }, M: { available: 3, reserved: 0, sold: 1 }, L: { available: 2, reserved: 0, sold: 0 }, XL: { available: 1, reserved: 0, sold: 0 } } }
        ]
      },
      {
        id: 'p7',
        name: 'Parka Impermeable Urbana',
        category: 'Parkas',
        price: 54990,
        active: true,
        description: 'Parka térmica importada de China con tela repelente al agua, capucha ajustable, cordón en cintura y bolsillos con cierre.',
        image: 'https://images.unsplash.com/photo-1539533018447-63fcce2678e3?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'E2E4DD',
        variants: [
          { colorName: 'Verde Oliva', colorHex: '#556B2F', sizes: { S: { available: 2, reserved: 0, sold: 0 }, M: { available: 2, reserved: 0, sold: 1 }, L: { available: 0, reserved: 0, sold: 1 }, XL: { available: 1, reserved: 0, sold: 0 } } },
          { colorName: 'Negro',       colorHex: '#18181B', sizes: { S: { available: 1, reserved: 0, sold: 0 }, M: { available: 3, reserved: 0, sold: 0 }, L: { available: 2, reserved: 0, sold: 0 }, XL: { available: 1, reserved: 0, sold: 0 } } }
        ]
      },
      {
        id: 'p8',
        name: 'Chaqueta Oversize Eco-Cuero',
        category: 'Chaquetas',
        price: 44990,
        active: true,
        description: 'Chaqueta biker oversize importada de China en eco-cuero mate suave con forro interior, solapa amplia y cierres metálicos.',
        image: 'https://images.unsplash.com/photo-1551028719-00167b16eac5?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'E5E0D8',
        variants: [
          { colorName: 'Negro',  colorHex: '#18181B', sizes: { S: { available: 3, reserved: 0, sold: 1 }, M: { available: 4, reserved: 0, sold: 1 }, L: { available: 0, reserved: 0, sold: 0 }, XL: { available: 2, reserved: 0, sold: 0 } } },
          { colorName: 'Burdeo', colorHex: '#8B2635', sizes: { S: { available: 0, reserved: 0, sold: 0 }, M: { available: 2, reserved: 0, sold: 0 }, L: { available: 1, reserved: 0, sold: 0 }, XL: { available: 0, reserved: 0, sold: 0 } } }
        ]
      },
      {
        id: 'p9',
        name: 'Traje de Baño Entero Minimal',
        category: 'Trajes de baño',
        price: 27990,
        active: true,
        description: 'Traje de baño entero importado de China en lycra con protección UV50+, escote favorecedor y forro de secado rápido.',
        image: 'https://images.unsplash.com/photo-1570976447640-ac859083963f?auto=format&fit=crop&w=700&q=80',
        fallbackBg: 'F1E3E5',
        variants: [
          { colorName: 'Burdeo', colorHex: '#8B2635', sizes: { S: { available: 4, reserved: 0, sold: 1 }, M: { available: 3, reserved: 0, sold: 0 }, L: { available: 2, reserved: 0, sold: 0 }, XL: { available: 0, reserved: 0, sold: 0 } } },
          { colorName: 'Negro',  colorHex: '#18181B', sizes: { S: { available: 3, reserved: 0, sold: 0 }, M: { available: 4, reserved: 0, sold: 1 }, L: { available: 1, reserved: 0, sold: 0 }, XL: { available: 1, reserved: 0, sold: 0 } } }
        ]
      }
    ];

    // Cupones dinámicos (HU-03 y HU-10)
    let coupons = [
      { code: 'URBANO10', pct: 10, active: true },
      { code: 'MUJER15',  pct: 15, active: true }
    ];

    // Pedidos precargados (HU-06, HU-07, HU-11, HU-12, HU-13)
    let orders = [
      {
        id: '#TU-2026-4810',
        date: '04/11/2026 16:20',
        daysAgo: 5,
        customerName: 'Camila Morales',
        email: 'camila.morales@correo.cl',
        address: 'Av. Providencia 1420, Depto 604, Santiago',
        deliveryLabel: 'Envío Santiago ($3.990)',
        items: [
          { productId: 'p3', colorIdx: 0, name: 'Blazer Estructurado Sastrero', category: 'Blazers', colorName: 'Beige', size: 'M', qty: 1, price: 46990 },
          { productId: 'p1', colorIdx: 0, name: 'Polera Ribbed Básica Algodón', category: 'Poleras', colorName: 'Blanco', size: 'S', qty: 1, price: 18990 }
        ],
        subtotal: 65980,
        discount: 6598,
        shipping: 3990,
        total: 63372,
        status: 'Entregado', // Permite probar HU-11 Devolución de inmediato
        returnInfo: null
      },
      {
        id: '#TU-2026-4811',
        date: '06/11/2026 11:05',
        daysAgo: 1,
        customerName: 'Camila Morales',
        email: 'camila.morales@correo.cl',
        address: 'Retiro en Tienda Providencia',
        deliveryLabel: 'Retiro en Tienda ($0)',
        items: [
          { productId: 'p5', colorIdx: 0, name: 'Pantalón Cargo Urbano Tiro Alto', category: 'Pantalones', colorName: 'Verde Oliva', size: 'M', qty: 1, price: 29990 }
        ],
        subtotal: 29990,
        discount: 0,
        shipping: 0,
        total: 29990,
        status: 'Pago Confirmado', // Permite probar HU-13 Cancelación y HU-07/08 Bodega
        returnInfo: null
      }
    ];

    // Bitácora de Ajustes de Inventario (HU-08)
    let adjustmentLogs = [
      { date: '06/11 09:40', detail: 'Blazer Estructurado Sastrero (Beige · L): -1 u.', reason: 'Botón suelto detectado en control de calidad' }
    ];

    // Estado Global
    let activeTab = 'tienda';
    let currentRole = 'Administrador'; // Administrador | Bodega | Cliente
    let mobileViewActive = false;
    let clientLoggedIn = true;

    // Filtros (HU-01)
    let filterState = { search: '', category: 'Todas', size: null, color: null, maxPrice: 60000, inStockOnly: false };
    const categoriesList = ['Todas', 'Poleras', 'Blazers', 'Pantalones', 'Parkas', 'Chaquetas', 'Trajes de baño'];
    const sizesList = ['S', 'M', 'L', 'XL'];
    const colorsList = [
      { name: 'Negro', hex: '#18181B' },
      { name: 'Blanco', hex: '#FFFFFF' },
      { name: 'Beige', hex: '#D6C7B2' },
      { name: 'Burdeo', hex: '#8B2635' },
      { name: 'Verde Oliva', hex: '#556B2F' },
      { name: 'Denim', hex: '#3B5998' }
    ];

    // Modal Producto (HU-02)
    let activeProductId = null;
    let selectedColorIdx = 0;
    let selectedSize = null;

    // Carro, Despacho y Checkout (HU-03, HU-04, HU-05, HU-09, HU-14)
    let cart = [];
    let appliedCoupon = null;
    let shippingZone = 'santiago'; // retiro | santiago | regiones
    let checkoutMode = 'registered'; // registered | guest

    let isReserved = false;
    let reservedSnapshot = [];
    let reservationInterval = null;
    let reservationSecondsLeft = 600;

    // =====================================================================
    // NOTIFICACIONES TOAST (SIN alert() NI confirm())
    // =====================================================================
    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      const styles = {
        info: 'bg-carbon text-crema border-zinc-700',
        success: 'bg-emerald-700 text-white border-emerald-600',
        warning: 'bg-amber-600 text-white border-amber-500',
        error: 'bg-red-700 text-white border-red-600'
      };
      const toast = document.createElement('div');
      toast.className = `pointer-events-auto ${styles[type] || styles.info} border px-4 py-3 rounded-xl shadow-lg text-xs sm:text-sm font-medium transition-all duration-300`;
      toast.textContent = message;
      container.appendChild(toast);
      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => toast.remove(), 300);
      }, 3600);
    }

    // =====================================================================
    // ROLES (HU-16), PESTAÑAS Y VISTA MÓVIL (HU-17)
    // =====================================================================
    function getAllowedTabsForRole(role) {
      if (role === 'Administrador') return ['tienda', 'cuenta', 'bodega', 'admin'];
      if (role === 'Bodega') return ['tienda', 'bodega'];
      return ['tienda', 'cuenta'];
    }

    function changeRole(newRole) {
      currentRole = newRole;
      document.getElementById('roleSelector').value = newRole;
      const allowed = getAllowedTabsForRole(newRole);

      document.querySelectorAll('.nav-tab-btn').forEach(btn => {
        btn.classList.toggle('hidden', !allowed.includes(btn.dataset.tab));
      });

      if (!allowed.includes(activeTab)) {
        switchTab(allowed[0]);
      } else {
        renderAllViews();
      }
      showToast(`Rol cambiado a ${newRole} (HU-16). Menú y permisos actualizados.`, 'info');
    }

    function switchTab(tabName) {
      const allowed = getAllowedTabsForRole(currentRole);
      if (!allowed.includes(tabName)) {
        showToast(`El rol ${currentRole} no tiene acceso a esta sección (HU-16).`, 'warning');
        return;
      }
      activeTab = tabName;
      document.querySelectorAll('.view-section').forEach(sec => {
        sec.classList.toggle('hidden', sec.id !== `view-${tabName}`);
      });
      document.querySelectorAll('.nav-tab-btn').forEach(btn => {
        const isAct = btn.dataset.tab === tabName;
        btn.className = `nav-tab-btn px-4 py-1.5 rounded-full text-xs font-semibold transition cursor-pointer ${!allowed.includes(btn.dataset.tab) ? 'hidden' : ''} ${isAct ? 'bg-carbon text-crema shadow-xs' : 'bg-white text-zinc-600 border border-grisSuave hover:border-carbon'}`;
      });
      renderAllViews();
    }

    function toggleMobileView() {
      mobileViewActive = !mobileViewActive;
      document.body.classList.toggle('mobile-mode', mobileViewActive);

      // Al activar Vista Móvil, colapsamos los filtros por defecto para una vista limpia
      const filtersPanel = document.getElementById('filtersAsidePanel');
      if (mobileViewActive && filtersPanel) {
        filtersPanel.classList.remove('filters-open');
        filtersPanel.classList.add('hidden');
        const chevron = document.getElementById('mobileFilterChevron');
        if (chevron) chevron.textContent = 'Mostrar ▾';
      }

      document.getElementById('mobileToggleBtn').textContent = mobileViewActive ? '💻 Volver a Escritorio' : '📱 Vista Móvil (HU-17)';
      showToast(mobileViewActive ? 'Vista Móvil (390px) activada (HU-17).' : 'Vista Escritorio restaurada.', 'info');
    }

    function toggleMobileFilters() {
      const panel = document.getElementById('filtersAsidePanel');
      const chevron = document.getElementById('mobileFilterChevron');
      if (!panel) return;
      const isOpen = panel.classList.toggle('filters-open');
      panel.classList.toggle('hidden', !isOpen);
      if (chevron) chevron.textContent = isOpen ? 'Ocultar ▴' : 'Mostrar ▾';
    }

    function jumpToAlerts() {
      if (currentRole === 'Cliente') {
        showToast('Las alertas operativas (HU-15) están disponibles para roles Bodega o Administrador.', 'warning');
        return;
      }
      switchTab('bodega');
      document.getElementById('bodegaAlertsAnchor').scrollIntoView({ behavior: 'smooth' });
    }

    // =====================================================================
    // TIENDA Y FILTROS (HU-01)
    // =====================================================================
    function getProductTotalStock(product) {
      let total = 0;
      product.variants.forEach(v => Object.values(v.sizes).forEach(s => total += s.available));
      return total;
    }

    function renderFilterControls() {
      document.getElementById('categoryFilters').innerHTML = categoriesList.map(cat => `
        <button onclick="setCategory('${cat}')"
          class="text-left px-3 py-1.5 rounded-lg text-xs font-medium transition cursor-pointer ${filterState.category === cat ? 'bg-carbon text-crema' : 'text-zinc-600 hover:bg-arena'}">
          ${cat}
        </button>
      `).join('');

      document.getElementById('sizeFilters').innerHTML = sizesList.map(sz => `
        <button onclick="toggleSizeFilter('${sz}')"
          class="py-1.5 rounded-lg border text-xs font-semibold transition cursor-pointer ${filterState.size === sz ? 'bg-burdeo text-white border-burdeo' : 'bg-white text-carbon border-grisSuave hover:border-carbon'}">
          ${sz}
        </button>
      `).join('');

      document.getElementById('colorFilters').innerHTML = colorsList.map(c => `
        <button onclick="toggleColorFilter('${c.name}')"
          class="flex items-center gap-1.5 px-2.5 py-1 rounded-full border text-[11px] font-medium transition cursor-pointer ${filterState.color === c.name ? 'border-burdeo bg-burdeo/10 text-burdeo font-semibold' : 'border-grisSuave bg-white text-zinc-600 hover:border-zinc-400'}">
          <span class="w-3 h-3 rounded-full border border-black/15" style="background:${c.hex}"></span>
          ${c.name}
        </button>
      `).join('');
    }

    function setCategory(cat) { filterState.category = cat; renderFilterControls(); applyFilters(); }
    function toggleSizeFilter(sz) { filterState.size = filterState.size === sz ? null : sz; renderFilterControls(); applyFilters(); }
    function toggleColorFilter(col) { filterState.color = filterState.color === col ? null : col; renderFilterControls(); applyFilters(); }
    function updatePriceLabel(val) {
      filterState.maxPrice = Number(val);
      document.getElementById('priceValueLabel').textContent = formatCLP(val);
    }
    function handleSearchInput(val) {
      document.getElementById('searchInput').value = val;
      document.getElementById('searchInputMobile').value = val;
      if (activeTab !== 'tienda') switchTab('tienda');
      applyFilters();
    }

    function resetFilters() {
      filterState = { search: '', category: 'Todas', size: null, color: null, maxPrice: 60000, inStockOnly: false };
      document.getElementById('searchInput').value = '';
      document.getElementById('searchInputMobile').value = '';
      document.getElementById('priceRange').value = 60000;
      document.getElementById('priceValueLabel').textContent = '$60.000';
      document.getElementById('inStockOnly').checked = false;
      renderFilterControls();
      applyFilters();
    }

    function applyFilters() {
      filterState.search = document.getElementById('searchInput').value.trim().toLowerCase();
      filterState.inStockOnly = document.getElementById('inStockOnly').checked;

      const filtered = products.filter(p => {
        if (!p.active) return false;
        const totalStock = getProductTotalStock(p);
        if (filterState.inStockOnly && totalStock === 0) return false;
        if (filterState.category !== 'Todas' && p.category !== filterState.category) return false;
        if (p.price > filterState.maxPrice) return false;
        if (filterState.search && !(p.name.toLowerCase().includes(filterState.search) || p.category.toLowerCase().includes(filterState.search) || p.description.toLowerCase().includes(filterState.search))) return false;
        if (filterState.color && !p.variants.some(v => v.colorName === filterState.color)) return false;
        if (filterState.size) {
          const hasSz = p.variants.some(v => (!filterState.color || v.colorName === filterState.color) && v.sizes[filterState.size] && v.sizes[filterState.size].available > 0);
          if (!hasSz) return false;
        }
        return true;
      });

      document.getElementById('resultsCount').textContent = `Mostrando ${filtered.length} ${filtered.length === 1 ? 'prenda' : 'prendas'}`;
      const grid = document.getElementById('productGrid');
      const empty = document.getElementById('emptyState');

      if (filtered.length === 0) {
        grid.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }

      empty.classList.add('hidden');
      grid.innerHTML = filtered.map(p => {
        const totalStock = getProductTotalStock(p);
        const isOut = totalStock === 0;
        const swatches = p.variants.map(v => `<span class="w-3.5 h-3.5 rounded-full border border-black/20" style="background:${v.colorHex}" title="${v.colorName}"></span>`).join('');

        return `
          <article onclick="openProductModal('${p.id}')" class="group bg-white border border-grisSuave rounded-2xl overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer flex flex-col">
            <div class="relative aspect-[4/5] bg-arena overflow-hidden">
              <img src="${p.image}" alt="${p.name}" onerror="this.src='${getFallbackSVG(p.name, p.fallbackBg)}'"
                class="w-full h-full object-cover group-hover:scale-105 transition duration-500 ${isOut ? 'opacity-60 grayscale' : ''}" />
              <div class="absolute top-3 left-3">
                ${isOut
                  ? `<span class="bg-carbon text-white text-[11px] font-bold uppercase tracking-wider px-2.5 py-1 rounded-full">Agotado</span>`
                  : `<span class="bg-white/90 backdrop-blur text-carbon text-[11px] font-semibold px-2.5 py-1 rounded-full shadow-xs">Stock: ${totalStock} u.</span>`
                }
              </div>
            </div>
            <div class="p-4 flex-1 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between gap-2">
                  <span class="text-[11px] uppercase tracking-wider text-terracota font-semibold">${p.category}</span>
                  <div class="flex items-center gap-1">${swatches}</div>
                </div>
                <h3 class="font-serif text-lg font-semibold text-carbon mt-1 group-hover:text-burdeo transition">${p.name}</h3>
              </div>
              <div class="mt-3 pt-3 border-t border-grisSuave/60 flex items-center justify-between">
                <span class="text-base font-bold text-carbon">${formatCLP(p.price)}</span>
                <span class="text-xs font-semibold text-burdeo group-hover:underline">Ver detalle →</span>
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    // =====================================================================
    // DETALLE DE PRODUCTO (HU-02)
    // =====================================================================
    function findFirstAvailableSize(variant) {
      for (const sz of sizesList) {
        if (variant.sizes[sz].available > 0) return sz;
      }
      return null;
    }

    function openProductModal(productId) {
      activeProductId = productId;
      selectedColorIdx = 0;
      const product = products.find(p => p.id === productId);
      selectedSize = findFirstAvailableSize(product.variants[0]);

      const img = document.getElementById('modalImg');
      img.src = product.image;
      img.onerror = function() { this.src = getFallbackSVG(product.name, product.fallbackBg); };
      document.getElementById('modalCategory').textContent = product.category;
      document.getElementById('modalTitle').textContent = product.name;
      document.getElementById('modalPrice').textContent = formatCLP(product.price);
      document.getElementById('modalDesc').textContent = product.description;

      renderModalVariants();
      document.getElementById('productModal').classList.remove('hidden');
    }

    function renderModalVariants() {
      const product = products.find(p => p.id === activeProductId);
      const variant = product.variants[selectedColorIdx];
      document.getElementById('selectedColorName').textContent = variant.colorName;

      document.getElementById('modalColorOptions').innerHTML = product.variants.map((v, idx) => `
        <button onclick="selectModalColor(${idx})"
          class="flex items-center gap-2 px-3 py-1.5 rounded-full border text-xs font-medium transition cursor-pointer ${idx === selectedColorIdx ? 'border-burdeo bg-burdeo/10 text-burdeo font-semibold' : 'border-grisSuave text-zinc-700 hover:border-carbon'}">
          <span class="w-3.5 h-3.5 rounded-full border border-black/20" style="background:${v.colorHex}"></span>
          ${v.colorName}
        </button>
      `).join('');

      document.getElementById('modalSizeOptions').innerHTML = sizesList.map(sz => {
        const stock = variant.sizes[sz].available;
        if (stock === 0) {
          return `<button disabled title="Sin stock" class="py-2.5 rounded-xl border border-grisSuave bg-zinc-100 text-zinc-400 text-xs font-medium line-through cursor-not-allowed">${sz}</button>`;
        }
        const isSel = selectedSize === sz;
        return `
          <button onclick="selectModalSize('${sz}')"
            class="py-2.5 rounded-xl border text-xs font-semibold transition cursor-pointer ${isSel ? 'bg-carbon text-white border-carbon' : 'bg-white text-carbon border-grisSuave hover:border-carbon'}">
            ${sz}
          </button>
        `;
      }).join('');

      const stockBox = document.getElementById('modalStockBox');
      const addBtn = document.getElementById('addToCartBtn');
      if (!selectedSize || variant.sizes[selectedSize].available === 0) {
        stockBox.className = 'mt-5 p-3 rounded-xl border border-red-200 bg-red-50 text-red-800 text-xs sm:text-sm flex items-center gap-2';
        stockBox.innerHTML = `<span class="w-2 h-2 rounded-full bg-red-500"></span><span><strong>Agotado</strong> en este color. Selecciona otro color o prenda.</span>`;
        addBtn.disabled = true;
        addBtn.textContent = 'Sin stock disponible';
      } else {
        const qty = variant.sizes[selectedSize].available;
        stockBox.className = 'mt-5 p-3 rounded-xl border border-emerald-200 bg-emerald-50 text-emerald-900 text-xs sm:text-sm flex items-center gap-2';
        stockBox.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-500"></span><span>Stock real en bodega: <strong>${qty} ${qty === 1 ? 'unidad' : 'unidades'}</strong> (${variant.colorName}, talla ${selectedSize})</span>`;
        addBtn.disabled = false;
        addBtn.textContent = 'Agregar al carro de compras';
      }
    }

    function selectModalColor(idx) {
      selectedColorIdx = idx;
      const product = products.find(p => p.id === activeProductId);
      selectedSize = findFirstAvailableSize(product.variants[idx]);
      renderModalVariants();
    }
    function selectModalSize(sz) { selectedSize = sz; renderModalVariants(); }
    function closeProductModal() { document.getElementById('productModal').classList.add('hidden'); }

    // =====================================================================
    // CARRO DE COMPRAS (HU-03) Y DESPACHO (HU-14)
    // =====================================================================
    function getShippingMeta() {
      if (shippingZone === 'retiro') {
        return { cost: 0, label: 'Retiro en Tienda Providencia ($0)', eta: `Disponible desde mañana (${getEstimatedDateText(1)})` };
      }
      if (shippingZone === 'regiones') {
        return { cost: 5990, label: 'Envío Regiones ($5.990)', eta: `Llegada estimada: ${getEstimatedDateText(4)} (4 días hábiles)` };
      }
      return { cost: 3990, label: 'Envío Santiago ($3.990)', eta: `Llegada estimada: ${getEstimatedDateText(2)} (2 días hábiles)` };
    }

    function addSelectedToCart() {
      if (isReserved) {
        showToast('Tienes un pago en curso con stock reservado. Finalízalo o cancélalo primero.', 'warning');
        return;
      }
      const product = products.find(p => p.id === activeProductId);
      const variant = product.variants[selectedColorIdx];
      const maxStock = variant.sizes[selectedSize].available;

      const existing = cart.find(i => i.productId === activeProductId && i.colorIdx === selectedColorIdx && i.size === selectedSize);
      if (existing) {
        if (existing.qty >= maxStock) {
          showToast(`Solo quedan ${maxStock} unidades reales en bodega de esta combinación.`, 'warning');
          return;
        }
        existing.qty += 1;
      } else {
        cart.push({ productId: activeProductId, colorIdx: selectedColorIdx, size: selectedSize, qty: 1 });
      }
      closeProductModal();
      updateCartUI();
      showToast(`Agregado: ${product.name} (${variant.colorName}, ${selectedSize})`, 'success');
      openCartDrawer();
    }

    function openCartDrawer() {
      updateCartUI();
      document.getElementById('cartDrawerOverlay').classList.remove('hidden');
    }
    function closeCartDrawer() {
      document.getElementById('cartDrawerOverlay').classList.add('hidden');
    }

    function updateCartQty(index, delta) {
      if (isReserved) { showToast('Cancela la reserva actual para modificar cantidades.', 'warning'); return; }
      const item = cart[index];
      const product = products.find(p => p.id === item.productId);
      const maxStock = product.variants[item.colorIdx].sizes[item.size].available;
      const newQty = item.qty + delta;
      if (newQty <= 0) cart.splice(index, 1);
      else if (newQty > maxStock) { showToast(`Stock máximo alcanzado (${maxStock} u.).`, 'warning'); return; }
      else item.qty = newQty;
      updateCartUI();
    }

    function removeCartItem(index) {
      if (isReserved) { showToast('Cancela la reserva actual para eliminar prendas.', 'warning'); return; }
      cart.splice(index, 1);
      updateCartUI();
    }

    function applyCoupon() {
      const code = document.getElementById('couponInput').value.trim().toUpperCase();
      const fb = document.getElementById('couponFeedback');
      fb.classList.remove('hidden');
      const found = coupons.find(c => c.code === code && c.active);
      if (found) {
        appliedCoupon = found;
        fb.className = 'text-xs mt-1 text-emerald-700 font-medium';
        fb.textContent = `¡Cupón ${found.code} aplicado! ${found.pct}% de descuento sobre el subtotal.`;
      } else {
        appliedCoupon = null;
        fb.className = 'text-xs mt-1 text-red-600 font-medium';
        fb.textContent = 'Cupón inválido o inactivo. Prueba URBANO10 o MUJER15.';
      }
      updateCartUI();
    }

    function setShipping(zone) {
      shippingZone = zone;
      updateCartUI();
    }

    function getCartTotals() {
      let subtotal = 0;
      cart.forEach(item => {
        const p = products.find(pr => pr.id === item.productId);
        if (p) subtotal += p.price * item.qty;
      });
      const discount = appliedCoupon ? Math.round(subtotal * (appliedCoupon.pct / 100)) : 0;
      const shipping = cart.length > 0 ? getShippingMeta().cost : 0;
      const total = Math.max(0, subtotal - discount) + shipping;
      return { subtotal, discount, shipping, total };
    }

    function updateCartUI() {
      const totalItems = cart.reduce((acc, i) => acc + i.qty, 0);
      document.getElementById('cartBadge').textContent = totalItems;
      document.getElementById('cartHeaderSubtitle').textContent = `${totalItems} ${totalItems === 1 ? 'artículo seleccionado' : 'artículos seleccionados'}`;

      const shipMeta = getShippingMeta();
      document.getElementById('cartEtaText').textContent = shipMeta.eta;

      ['retiro', 'santiago', 'regiones'].forEach(z => {
        const btn = document.getElementById('ship' + z.charAt(0).toUpperCase() + z.slice(1));
        btn.className = `py-2 px-2 rounded-xl border text-[11px] font-medium transition cursor-pointer ${shippingZone === z ? 'border-burdeo bg-burdeo/10 text-burdeo font-semibold' : 'border-grisSuave bg-white text-zinc-600 hover:border-carbon'}`;
      });

      const container = document.getElementById('cartItemsContainer');
      const goBtn = document.getElementById('goToCheckoutBtn');

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-12">
            <p class="font-serif text-lg text-carbon">Tu carro está vacío</p>
            <p class="text-xs text-zinc-500 mt-1">Explora el catálogo y elige tus prendas favoritas.</p>
          </div>
        `;
        goBtn.disabled = true;
      } else {
        goBtn.disabled = false;
        container.innerHTML = cart.map((item, idx) => {
          const p = products.find(pr => pr.id === item.productId);
          const v = p.variants[item.colorIdx];
          return `
            <div class="bg-white border border-grisSuave rounded-xl p-3 flex gap-3 shadow-xs">
              <img src="${p.image}" alt="${p.name}" onerror="this.src='${getFallbackSVG(p.name, p.fallbackBg)}'"
                class="w-16 h-20 object-cover rounded-lg bg-arena shrink-0" />
              <div class="flex-1 min-w-0">
                <div class="flex justify-between items-start gap-2">
                  <h4 class="font-semibold text-sm text-carbon truncate">${p.name}</h4>
                  <button onclick="removeCartItem(${idx})" class="text-zinc-400 hover:text-red-600 text-xs cursor-pointer" title="Eliminar">✕</button>
                </div>
                <p class="text-xs text-zinc-500 mt-0.5">${v.colorName} · Talla ${item.size}</p>
                <div class="flex items-center justify-between mt-2.5">
                  <div class="flex items-center border border-grisSuave rounded-lg overflow-hidden">
                    <button onclick="updateCartQty(${idx}, -1)" class="px-2.5 py-0.5 bg-crema hover:bg-arena text-sm font-bold cursor-pointer">-</button>
                    <span class="px-2.5 text-xs font-semibold">${item.qty}</span>
                    <button onclick="updateCartQty(${idx}, 1)" class="px-2.5 py-0.5 bg-crema hover:bg-arena text-sm font-bold cursor-pointer">+</button>
                  </div>
                  <span class="text-sm font-bold text-carbon">${formatCLP(p.price * item.qty)}</span>
                </div>
              </div>
            </div>
          `;
        }).join('');
      }

      const { subtotal, discount, shipping, total } = getCartTotals();
      document.getElementById('cartSubtotal').textContent = formatCLP(subtotal);
      document.getElementById('cartShipping').textContent = formatCLP(shipping);
      document.getElementById('cartTotal').textContent = formatCLP(total);

      const discRow = document.getElementById('cartDiscountRow');
      if (discount > 0 && appliedCoupon) {
        discRow.classList.remove('hidden');
        document.getElementById('cartDiscountLabel').textContent = `Descuento (${appliedCoupon.code} -${appliedCoupon.pct}%)`;
        document.getElementById('cartDiscount').textContent = `-${formatCLP(discount)}`;
      } else {
        discRow.classList.add('hidden');
      }
    }

    // =====================================================================
    // RESERVA TEMPORAL (HU-04) + CHECKOUT (HU-05 / HU-09)
    // =====================================================================
    function setCheckoutMode(mode) {
      checkoutMode = mode;
      const isGuest = mode === 'guest';
      document.getElementById('modeRegisteredBtn').className = `py-2 px-3 rounded-lg border text-xs font-semibold transition cursor-pointer ${!isGuest ? 'bg-carbon text-crema border-carbon' : 'bg-white text-zinc-600 border-grisSuave'}`;
      document.getElementById('modeGuestBtn').className = `py-2 px-3 rounded-lg border text-xs font-semibold transition cursor-pointer ${isGuest ? 'bg-carbon text-crema border-carbon' : 'bg-white text-zinc-600 border-grisSuave'}`;

      if (isGuest) {
        document.getElementById('checkoutName').value = 'Invitada Urbano';
        document.getElementById('checkoutEmail').value = 'invitada@correo.cl';
        document.getElementById('checkoutAddress').value = 'Av. Apoquindo 4500, Las Condes, Santiago';
      } else {
        document.getElementById('checkoutName').value = 'Camila Morales';
        document.getElementById('checkoutEmail').value = 'camila.morales@correo.cl';
        document.getElementById('checkoutAddress').value = 'Av. Providencia 1420, Depto 604, Santiago';
      }
    }

    function startCheckoutReservation() {
      if (cart.length === 0) return;
      if (!isReserved) {
        for (const item of cart) {
          const p = products.find(pr => pr.id === item.productId);
          if (p.variants[item.colorIdx].sizes[item.size].available < item.qty) {
            showToast('Stock insuficiente para una de tus prendas.', 'error');
            return;
          }
        }
        reservedSnapshot = JSON.parse(JSON.stringify(cart));
        reservedSnapshot.forEach(item => {
          const p = products.find(pr => pr.id === item.productId);
          const cell = p.variants[item.colorIdx].sizes[item.size];
          cell.available -= item.qty;
          cell.reserved += item.qty;
        });

        isReserved = true;
        reservationSecondsLeft = 600;
        document.getElementById('reservationBanner').classList.remove('hidden');
        updateTimerDisplay();
        clearInterval(reservationInterval);
        reservationInterval = setInterval(() => {
          reservationSecondsLeft--;
          updateTimerDisplay();
          if (reservationSecondsLeft <= 0) {
            cancelReservation('Tiempo de reserva expirado. El stock fue liberado automáticamente.');
          }
        }, 1000);

        renderAllViews();
        showToast('Stock reservado temporalmente por 10 minutos (HU-04).', 'info');
      }

      closeCartDrawer();
      openCheckoutModal();
    }

    function updateTimerDisplay() {
      const m = String(Math.floor(reservationSecondsLeft / 60)).padStart(2, '0');
      const s = String(reservationSecondsLeft % 60).padStart(2, '0');
      document.getElementById('reservationTimer').textContent = `${m}:${s}`;
    }

    function openCheckoutModal() {
      const { total } = getCartTotals();
      const shipMeta = getShippingMeta();
      setCheckoutMode(checkoutMode);
      document.getElementById('checkoutTotalDisplay').textContent = formatCLP(total);
      document.getElementById('checkoutShippingSummary').textContent = shipMeta.label;
      document.getElementById('checkoutEtaSummary').textContent = shipMeta.eta;
      document.getElementById('checkoutFormView').classList.remove('hidden');
      document.getElementById('checkoutSuccessView').classList.add('hidden');
      document.getElementById('checkoutModal').classList.remove('hidden');
    }

    function closeCheckoutModalOnly() {
      document.getElementById('checkoutModal').classList.add('hidden');
    }

    function cancelReservation(reasonMessage) {
      if (!isReserved) return;
      reservedSnapshot.forEach(item => {
        const p = products.find(pr => pr.id === item.productId);
        const cell = p.variants[item.colorIdx].sizes[item.size];
        cell.reserved = Math.max(0, cell.reserved - item.qty);
        cell.available += item.qty;
      });
      isReserved = false;
      reservedSnapshot = [];
      clearInterval(reservationInterval);
      document.getElementById('reservationBanner').classList.add('hidden');
      document.getElementById('checkoutModal').classList.add('hidden');
      renderAllViews();
      showToast(reasonMessage, 'warning');
    }

    function processPaymentRejected() {
      cancelReservation('Pago rechazado. Reserva liberada y stock devuelto a bodega inmediatamente (HU-04).');
    }

    function processPaymentSuccess() {
      const name = document.getElementById('checkoutName').value.trim() || 'Clienta Urbano';
      const email = document.getElementById('checkoutEmail').value.trim() || 'cliente@correo.cl';
      const address = shippingZone === 'retiro'
        ? 'Retiro en Tienda Providencia'
        : (document.getElementById('checkoutAddress').value.trim() || 'Santiago, Chile');
      const totals = getCartTotals();
      const shipMeta = getShippingMeta();

      const orderItems = reservedSnapshot.map(item => {
        const p = products.find(pr => pr.id === item.productId);
        const v = p.variants[item.colorIdx];
        const cell = v.sizes[item.size];
        cell.reserved = Math.max(0, cell.reserved - item.qty);
        cell.sold += item.qty;
        return {
          productId: p.id,
          colorIdx: item.colorIdx,
          name: p.name,
          category: p.category,
          colorName: v.colorName,
          size: item.size,
          qty: item.qty,
          price: p.price
        };
      });

      const orderNumber = `#TU-2026-${Math.floor(5000 + Math.random() * 4999)}`;
      const nowStr = new Date().toLocaleString('es-CL', { day: '2-digit', month: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit' });

      const newOrder = {
        id: orderNumber,
        date: nowStr,
        daysAgo: 0,
        customerName: checkoutMode === 'guest' ? `${name} (Invitada)` : name,
        email,
        address,
        deliveryLabel: shipMeta.label,
        items: orderItems,
        subtotal: totals.subtotal,
        discount: totals.discount,
        shipping: totals.shipping,
        total: totals.total,
        status: 'Pago Confirmado',
        returnInfo: null
      };
      orders.unshift(newOrder);

      // Llenar comprobante y correo
      document.getElementById('orderNumberDisplay').textContent = orderNumber;
      document.getElementById('emailPreviewTo').textContent = email;
      document.getElementById('emailPreviewName').textContent = name;
      document.getElementById('emailPreviewOrder').textContent = orderNumber;
      document.getElementById('emailPreviewDelivery').textContent = `${shipMeta.label} · ${shipMeta.eta}`;
      document.getElementById('emailPreviewAddress').textContent = address;
      document.getElementById('emailPreviewTotal').textContent = formatCLP(totals.total);
      document.getElementById('emailPreviewItems').innerHTML = orderItems.map(i => `
        <div class="flex justify-between">
          <span>${i.qty}x ${i.name} (${i.colorName}, Talla ${i.size})</span>
          <span class="font-semibold">${formatCLP(i.price * i.qty)}</span>
        </div>
      `).join('');

      isReserved = false;
      reservedSnapshot = [];
      cart = [];
      appliedCoupon = null;
      clearInterval(reservationInterval);
      document.getElementById('reservationBanner').classList.add('hidden');
      document.getElementById('couponInput').value = '';
      document.getElementById('couponFeedback').classList.add('hidden');

      renderAllViews();
      document.getElementById('checkoutFormView').classList.add('hidden');
      document.getElementById('checkoutSuccessView').classList.remove('hidden');
      showToast(`Pedido ${orderNumber} confirmado y registrado en Bodega y Reportes.`, 'success');
    }

    function finishOrderFlow() {
      document.getElementById('checkoutModal').classList.add('hidden');
    }

    // =====================================================================
    // MI CUENTA, CANCELACIONES (HU-13) Y DEVOLUCIONES (HU-11)
    // =====================================================================
    function toggleClientSession() {
      clientLoggedIn = !clientLoggedIn;
      document.getElementById('loggedInPanel').classList.toggle('hidden', !clientLoggedIn);
      document.getElementById('loggedOutPanel').classList.toggle('hidden', clientLoggedIn);
      document.getElementById('authToggleBtn').textContent = clientLoggedIn ? 'Cerrar Sesión' : 'Iniciar Sesión';
      showToast(clientLoggedIn ? 'Sesión iniciada como Camila Morales (HU-06).' : 'Sesión cerrada correctamente.', 'info');
    }

    function getStatusPill(status) {
      const map = {
        'Pago Confirmado': 'bg-amber-100 text-amber-800',
        'Preparado': 'bg-blue-100 text-blue-800',
        'Despachado': 'bg-indigo-100 text-indigo-800',
        'Entregado': 'bg-emerald-100 text-emerald-800',
        'Cancelado': 'bg-red-100 text-red-700',
        'Devolución Solicitada': 'bg-purple-100 text-purple-800',
        'Reembolso Procesado': 'bg-teal-100 text-teal-800'
      };
      return `<span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold ${map[status] || 'bg-zinc-100 text-zinc-700'}">${status}</span>`;
    }

    function renderClientAccount() {
      const container = document.getElementById('clientOrdersList');
      if (orders.length === 0) {
        container.innerHTML = `<div class="p-8 text-center text-sm text-zinc-500">Aún no tienes pedidos registrados.</div>`;
        return;
      }

      container.innerHTML = orders.map(o => {
        let actionBtn = '';
        if (o.status === 'Pago Confirmado' || o.status === 'Preparado') {
          actionBtn = `<button onclick="cancelOrderClient('${o.id}')" class="px-3 py-1.5 rounded-xl bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 text-xs font-semibold transition cursor-pointer">Cancelar Pedido (HU-13)</button>`;
        } else if (o.status === 'Despachado' || o.status === 'Entregado') {
          actionBtn = `<button onclick="openReturnModal('${o.id}')" class="px-3 py-1.5 rounded-xl bg-burdeo/10 hover:bg-burdeo/20 text-burdeo border border-burdeo/20 text-xs font-semibold transition cursor-pointer">Solicitar Devolución / Cambio (HU-11)</button>`;
        } else if (o.returnInfo) {
          actionBtn = `<span class="text-xs text-purple-700 font-medium">Motivo: ${o.returnInfo.reason}</span>`;
        }

        return `
          <div class="p-5 flex flex-col md:flex-row md:items-center justify-between gap-4 hover:bg-crema/50 transition">
            <div class="space-y-1.5">
              <div class="flex flex-wrap items-center gap-2.5">
                <span class="font-mono font-bold text-sm text-carbon">${o.id}</span>
                ${getStatusPill(o.status)}
                <span class="text-xs text-zinc-500">${o.date}</span>
              </div>
              <div class="text-xs text-zinc-700 space-y-0.5">
                ${o.items.map(i => `<div>• ${i.qty}x <strong>${i.name}</strong> (${i.colorName}, Talla ${i.size}) — ${formatCLP(i.price * i.qty)}</div>`).join('')}
              </div>
              <div class="text-[11px] text-zinc-500">${o.deliveryLabel} · ${o.address}</div>
            </div>
            <div class="flex md:flex-col items-center md:items-end justify-between gap-2 shrink-0">
              <span class="text-base font-bold text-carbon">${formatCLP(o.total)}</span>
              ${actionBtn}
            </div>
          </div>
        `;
      }).join('');
    }

    function cancelOrderClient(orderId) {
      const ord = orders.find(o => o.id === orderId);
      if (!ord || (ord.status !== 'Pago Confirmado' && ord.status !== 'Preparado')) return;
      ord.status = 'Cancelado';
      ord.items.forEach(i => {
        const p = products.find(pr => pr.id === i.productId);
        if (p && p.variants[i.colorIdx] && p.variants[i.colorIdx].sizes[i.size]) {
          const cell = p.variants[i.colorIdx].sizes[i.size];
          cell.available += i.qty;
          cell.sold = Math.max(0, cell.sold - i.qty);
        }
      });
      renderAllViews();
      showToast(`Pedido ${orderId} cancelado. Stock devuelto automáticamente a bodega (HU-13).`, 'warning');
    }

    function openReturnModal(orderId) {
      document.getElementById('returnOrderIdInput').value = orderId;
      document.getElementById('returnOrderLabel').textContent = orderId;
      document.getElementById('returnNotesInput').value = '';
      document.getElementById('returnModal').classList.remove('hidden');
    }
    function closeReturnModal() { document.getElementById('returnModal').classList.add('hidden'); }

    function submitReturnRequest(e) {
      e.preventDefault();
      const orderId = document.getElementById('returnOrderIdInput').value;
      const reason = document.getElementById('returnReasonSelect').value;
      const notes = document.getElementById('returnNotesInput').value.trim();
      const ord = orders.find(o => o.id === orderId);
      if (ord) {
        ord.status = 'Devolución Solicitada';
        ord.returnInfo = { reason, notes, approved: false };
      }
      closeReturnModal();
      renderAllViews();
      showToast(`Devolución solicitada para ${orderId}. Visible ahora en Bodega (HU-11).`, 'info');
    }

    // =====================================================================
    // ALERTAS OPERATIVAS (HU-15) Y BODEGA (HU-07, HU-08, HU-11)
    // =====================================================================
    function computeOperationalAlerts() {
      const alerts = [];
      // 1. Quiebre y stock crítico
      products.forEach(p => {
        if (!p.active) return;
        p.variants.forEach(v => {
          sizesList.forEach(sz => {
            const avail = v.sizes[sz].available;
            if (avail === 0) {
              alerts.push({ level: 'critical', tag: 'Agotado (0 u.)', title: p.name, detail: `${v.colorName} · Talla ${sz} sin existencias.` });
            } else if (avail <= 2) {
              alerts.push({ level: 'warning', tag: `Crítico (${avail} u.)`, title: p.name, detail: `${v.colorName} · Talla ${sz} con bajo stock.` });
            }
          });
        });
      });
      // 2. Pedidos pendientes de preparación
      orders.filter(o => o.status === 'Pago Confirmado').forEach(o => {
        alerts.push({ level: 'info', tag: 'Por preparar', title: `Pedido ${o.id}`, detail: `${o.customerName} espera preparación en bodega.` });
      });
      // 3. Devoluciones pendientes
      orders.filter(o => o.status === 'Devolución Solicitada').forEach(o => {
        alerts.push({ level: 'purple', tag: 'Devolución HU-11', title: `Revisión ${o.id}`, detail: `Motivo: ${o.returnInfo?.reason || 'Solicitud cliente'}` });
      });
      return alerts;
    }

    function renderAlertCard(a) {
      const styles = {
        critical: 'bg-red-50 border-red-200 text-red-900',
        warning:  'bg-amber-50 border-amber-200 text-amber-900',
        info:     'bg-blue-50 border-blue-200 text-blue-900',
        purple:   'bg-purple-50 border-purple-200 text-purple-900'
      };
      return `
        <div class="p-3 rounded-xl border ${styles[a.level]} flex items-start justify-between gap-2">
          <div>
            <div class="text-xs font-bold">${a.title}</div>
            <div class="text-[11px] opacity-85">${a.detail}</div>
          </div>
          <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-white/80 shrink-0">${a.tag}</span>
        </div>
      `;
    }

    function renderBodegaView() {
      // Alertas (HU-15)
      const alerts = computeOperationalAlerts();
      document.getElementById('topAlertsBadge').textContent = alerts.length;
      document.getElementById('bodegaAlertsCount').textContent = `${alerts.length} alertas activas`;
      document.getElementById('bodegaAlertsList').innerHTML = alerts.map(renderAlertCard).join('');

      // Pedidos del día (HU-07)
      const validOrders = orders.filter(o => o.status !== 'Cancelado');
      const pendingPrep = validOrders.filter(o => o.status === 'Pago Confirmado' || o.status === 'Preparado').length;
      document.getElementById('pendingPrepCount').textContent = `${pendingPrep} por preparar/despachar`;

      document.getElementById('bodegaOrdersBody').innerHTML = validOrders.map(o => {
        let btn = `<span class="text-xs text-emerald-700 font-semibold">✓ Entregado</span>`;
        if (o.status === 'Pago Confirmado') {
          btn = `<button onclick="advanceOrderStatus('${o.id}', 'Preparado')" class="px-3 py-1.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-semibold transition cursor-pointer">Marcar Preparado</button>`;
        } else if (o.status === 'Preparado') {
          btn = `<button onclick="advanceOrderStatus('${o.id}', 'Despachado')" class="px-3 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition cursor-pointer">Confirmar Despacho</button>`;
        } else if (o.status === 'Despachado') {
          btn = `<button onclick="advanceOrderStatus('${o.id}', 'Entregado')" class="px-3 py-1.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-semibold transition cursor-pointer">Marcar Entregado</button>`;
        }
        return `
          <tr class="hover:bg-crema/60">
            <td class="py-3 px-4 font-mono font-bold text-carbon">${o.id}<div class="text-[10px] font-sans font-normal text-zinc-500">${o.date}</div></td>
            <td class="py-3 px-4"><div class="font-semibold text-carbon">${o.customerName}</div><div class="text-[11px] text-zinc-500">${o.deliveryLabel} · ${o.address}</div></td>
            <td class="py-3 px-4 text-xs text-zinc-700">${o.items.map(i => `${i.qty}x ${i.name} (${i.colorName}, ${i.size})`).join('<br>')}</td>
            <td class="py-3 px-4">${getStatusPill(o.status)}</td>
            <td class="py-3 px-4 text-right">${btn}</td>
          </tr>
        `;
      }).join('');

      // Devoluciones pendientes (HU-11)
      const returns = orders.filter(o => o.status === 'Devolución Solicitada' || o.status === 'Reembolso Procesado');
      const pendingRet = returns.filter(o => o.status === 'Devolución Solicitada').length;
      document.getElementById('pendingReturnsCount').textContent = `${pendingRet} pendientes`;
      const retEl = document.getElementById('bodegaReturnsList');
      if (returns.length === 0) {
        retEl.innerHTML = `<p class="text-xs text-zinc-500 py-2">No hay solicitudes de devolución registradas. Puedes crear una desde "Mi Cuenta" en un pedido Despachado.</p>`;
      } else {
        retEl.innerHTML = returns.map(o => `
          <div class="py-3 flex flex-wrap items-center justify-between gap-3">
            <div class="text-xs">
              <div class="flex items-center gap-2">
                <strong class="font-mono text-carbon">${o.id}</strong>
                ${getStatusPill(o.status)}
              </div>
              <p class="text-zinc-600 mt-0.5">Motivo: <strong>${o.returnInfo?.reason}</strong> · ${o.items.map(i => `${i.qty}x ${i.name} (${i.size})`).join(', ')}</p>
            </div>
            ${o.status === 'Devolución Solicitada'
              ? `<button onclick="approveReturnAndRestock('${o.id}')" class="px-3 py-1.5 rounded-xl bg-burdeo hover:bg-burdeoHover text-white text-xs font-semibold transition cursor-pointer">Aprobar Devolución y Reingresar Stock</button>`
              : `<span class="text-xs text-teal-700 font-semibold">✓ Stock reingresado y reembolso emitido</span>`
            }
          </div>
        `).join('');
      }

      // Selector de variantes para ajuste manual (HU-08)
      const sel = document.getElementById('adjustVariantSelect');
      const prevVal = sel.value;
      sel.innerHTML = products.flatMap(p =>
        p.variants.flatMap((v, cIdx) =>
          sizesList.map(sz => `<option value="${p.id}|${cIdx}|${sz}">${p.name} (${v.colorName} · ${sz}) — Disp: ${v.sizes[sz].available}</option>`)
        )
      ).join('');
      if (prevVal) sel.value = prevVal;

      // Bitácora de ajustes
      document.getElementById('adjustmentLogList').innerHTML = adjustmentLogs.map(l => `
        <li class="p-2.5 rounded-xl bg-crema border border-grisSuave">
          <div class="font-semibold text-carbon">${l.detail}</div>
          <div class="text-zinc-500">Motivo: ${l.reason} · ${l.date}</div>
        </li>
      `).join('');
    }

    function advanceOrderStatus(orderId, nextStatus) {
      const ord = orders.find(o => o.id === orderId);
      if (!ord) return;
      ord.status = nextStatus;
      renderAllViews();
      showToast(`Pedido ${orderId} actualizado a "${nextStatus}" (HU-08).`, 'success');
    }

    function approveReturnAndRestock(orderId) {
      const ord = orders.find(o => o.id === orderId);
      if (!ord || ord.status !== 'Devolución Solicitada') return;
      ord.status = 'Reembolso Procesado';
      if (ord.returnInfo) ord.returnInfo.approved = true;
      ord.items.forEach(i => {
        const p = products.find(pr => pr.id === i.productId);
        if (p && p.variants[i.colorIdx] && p.variants[i.colorIdx].sizes[i.size]) {
          p.variants[i.colorIdx].sizes[i.size].available += i.qty;
        }
      });
      renderAllViews();
      showToast(`Devolución ${orderId} aprobada: stock reingresado y reembolso procesado (HU-11).`, 'success');
    }

    function submitInventoryAdjustment(e) {
      e.preventDefault();
      const [pId, cIdxStr, sz] = document.getElementById('adjustVariantSelect').value.split('|');
      const cIdx = Number(cIdxStr);
      const sign = Number(document.getElementById('adjustTypeSelect').value);
      const qty = Number(document.getElementById('adjustQtyInput').value) || 1;
      const reason = document.getElementById('adjustReasonInput').value.trim();
      if (!reason) return;

      const p = products.find(pr => pr.id === pId);
      const v = p.variants[cIdx];
      v.sizes[sz].available = Math.max(0, v.sizes[sz].available + sign * qty);

      const time = new Date().toLocaleTimeString('es-CL', { hour: '2-digit', minute: '2-digit' });
      adjustmentLogs.unshift({
        date: `Hoy ${time}`,
        detail: `${p.name} (${v.colorName} · ${sz}): ${sign > 0 ? '+' : '-'}${qty} u.`,
        reason
      });
      document.getElementById('adjustReasonInput').value = '';
      renderAllViews();
      showToast('Ajuste manual de inventario registrado en bitácora (HU-08).', 'info');
    }

    // =====================================================================
    // ADMINISTRACIÓN: CATÁLOGO, CUPONES (HU-10) Y REPORTES (HU-12)
    // =====================================================================
    function renderAdminReports() {
      const period = document.getElementById('reportPeriodSelect').value;
      const filteredOrders = orders.filter(o => {
        if (period === 'today') return o.daysAgo === 0;
        if (period === 'week') return o.daysAgo <= 7;
        if (period === 'month') return o.daysAgo <= 30;
        return true;
      });

      const confirmed = filteredOrders.filter(o => o.status !== 'Cancelado');
      const totalSales = confirmed.reduce((s, o) => s + o.total, 0);
      const avgTicket = confirmed.length > 0 ? totalSales / confirmed.length : 0;
      const returnedCount = filteredOrders.filter(o => o.status === 'Devolución Solicitada' || o.status === 'Reembolso Procesado').length;
      const returnRate = filteredOrders.length > 0 ? Math.round((returnedCount / filteredOrders.length) * 100) : 0;

      document.getElementById('kpiTotalSales').textContent = formatCLP(totalSales);
      document.getElementById('kpiConfirmedOrders').textContent = confirmed.length;
      document.getElementById('kpiAvgTicket').textContent = formatCLP(avgTicket);
      document.getElementById('kpiReturnRate').textContent = `${returnRate}%`;

      // Ventas por categoría
      const catTotals = { 'Poleras': 0, 'Blazers': 0, 'Pantalones': 0, 'Parkas': 0, 'Chaquetas': 0, 'Trajes de baño': 0 };
      const garmentCounts = {};
      confirmed.forEach(o => o.items.forEach(i => {
        if (catTotals[i.category] !== undefined) catTotals[i.category] += i.price * i.qty;
        garmentCounts[i.name] = (garmentCounts[i.name] || 0) + i.qty;
      }));

      const maxVal = Math.max(1, ...Object.values(catTotals));
      document.getElementById('categorySalesChart').innerHTML = Object.entries(catTotals).map(([cat, val]) => {
        const pct = Math.round((val / maxVal) * 100);
        return `
          <div class="space-y-1">
            <div class="flex justify-between text-xs">
              <span class="font-medium text-zinc-700">${cat}</span>
              <span class="font-bold text-carbon">${formatCLP(val)}</span>
            </div>
            <div class="w-full h-2.5 bg-arena rounded-full overflow-hidden">
              <div class="h-full bg-burdeo rounded-full transition-all duration-500" style="width:${val > 0 ? Math.max(6, pct) : 0}%"></div>
            </div>
          </div>
        `;
      }).join('');

      const topEntry = Object.entries(garmentCounts).sort((a, b) => b[1] - a[1])[0];
      document.getElementById('topSellingGarment').textContent = topEntry ? `${topEntry[0]} (${topEntry[1]} u.)` : 'Sin ventas en este período';
    }

    function renderAdminView() {
      document.getElementById('adminActiveRoleTag').textContent = `Rol activo: ${currentRole}`;
      renderAdminReports();

      // Resumen alertas
      const alerts = computeOperationalAlerts();
      document.getElementById('adminAlertsSummary').innerHTML = alerts.slice(0, 8).map(renderAlertCard).join('');

      // Cupones (HU-10)
      document.getElementById('adminCouponsList').innerHTML = coupons.map((c, idx) => `
        <div class="p-3 rounded-xl bg-crema border border-grisSuave flex items-center justify-between gap-2">
          <div>
            <span class="font-mono font-bold text-sm text-carbon">${c.code}</span>
            <span class="ml-1.5 text-xs font-semibold text-burdeo">-${c.pct}%</span>
          </div>
          <button onclick="toggleCoupon(${idx})"
            class="px-3 py-1 rounded-full text-[11px] font-semibold transition cursor-pointer ${c.active ? 'bg-emerald-100 text-emerald-800' : 'bg-zinc-200 text-zinc-600'}">
            ${c.active ? 'Activo' : 'Inactivo'}
          </button>
        </div>
      `).join('');

      // Tabla CRUD Catálogo (HU-10)
      document.getElementById('adminProductsBody').innerHTML = products.map((p, idx) => {
        const stock = getProductTotalStock(p);
        return `
          <tr class="hover:bg-crema/60">
            <td class="py-3 px-4 font-semibold text-carbon">${p.name}</td>
            <td class="py-3 px-4 text-zinc-600">${p.category}</td>
            <td class="py-3 px-4">
              <div class="flex items-center gap-1.5">
                <input type="number" step="1000" min="5000" value="${p.price}" onchange="updateProductPrice(${idx}, this.value)"
                  class="w-24 border border-grisSuave rounded-lg px-2 py-1 text-xs font-bold text-burdeo bg-white focus:outline-none focus:border-burdeo" />
              </div>
            </td>
            <td class="py-3 px-4 text-center font-bold ${stock === 0 ? 'text-red-600' : 'text-carbon'}">${stock} u.</td>
            <td class="py-3 px-4 text-center">
              <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold ${p.active ? 'bg-emerald-100 text-emerald-800' : 'bg-zinc-200 text-zinc-600'}">${p.active ? 'Activo' : 'Pausado'}</span>
            </td>
            <td class="py-3 px-4 text-right space-x-1.5 whitespace-nowrap">
              <button onclick="restockProductQuick(${idx})" class="px-2.5 py-1 rounded-lg bg-arena hover:bg-grisSuave text-carbon text-xs font-semibold cursor-pointer">+2 Stock</button>
              <button onclick="toggleProductActive(${idx})" class="px-2.5 py-1 rounded-lg border border-grisSuave hover:border-carbon text-xs font-semibold cursor-pointer">${p.active ? 'Desactivar' : 'Activar'}</button>
            </td>
          </tr>
        `;
      }).join('');
    }

    function createNewProduct(e) {
      e.preventDefault();
      const name = document.getElementById('newProdName').value.trim();
      const category = document.getElementById('newProdCategory').value;
      const price = Number(document.getElementById('newProdPrice').value) || 34990;
      const desc = document.getElementById('newProdDesc').value.trim() || 'Prenda femenina importada directamente desde China, disponible en bodega Santiago.';
      if (!name) return;

      const defaultImgs = {
        'Poleras': 'https://images.unsplash.com/photo-1581044777550-4cfa60707c03?auto=format&fit=crop&w=700&q=80',
        'Blazers': 'https://images.unsplash.com/photo-1591047139829-d91aecb6caea?auto=format&fit=crop&w=700&q=80',
        'Pantalones': 'https://images.unsplash.com/photo-1594633312681-425c7b97ccd1?auto=format&fit=crop&w=700&q=80',
        'Parkas': 'https://images.unsplash.com/photo-1539533018447-63fcce2678e3?auto=format&fit=crop&w=700&q=80',
        'Chaquetas': 'https://images.unsplash.com/photo-1551028719-00167b16eac5?auto=format&fit=crop&w=700&q=80',
        'Trajes de baño': 'https://images.unsplash.com/photo-1570976447640-ac859083963f?auto=format&fit=crop&w=700&q=80'
      };

      const newId = 'p' + (products.length + 1);
      products.unshift({
        id: newId,
        name,
        category,
        price,
        active: true,
        description: desc,
        image: defaultImgs[category] || defaultImgs['Poleras'],
        fallbackBg: 'EFECE6',
        variants: [
          {
            colorName: 'Negro',
            colorHex: '#18181B',
            sizes: {
              S:  { available: 3, reserved: 0, sold: 0 },
              M:  { available: 4, reserved: 0, sold: 0 },
              L:  { available: 2, reserved: 0, sold: 0 },
              XL: { available: 1, reserved: 0, sold: 0 }
            }
          },
          {
            colorName: 'Beige',
            colorHex: '#D6C7B2',
            sizes: {
              S:  { available: 2, reserved: 0, sold: 0 },
              M:  { available: 3, reserved: 0, sold: 0 },
              L:  { available: 1, reserved: 0, sold: 0 },
              XL: { available: 0, reserved: 0, sold: 0 }
            }
          }
        ]
      });

      document.getElementById('newProdName').value = '';
      document.getElementById('newProdDesc').value = '';
      renderAllViews();
      showToast(`Prenda "${name}" publicada en el catálogo (HU-10).`, 'success');
    }

    function createCoupon(e) {
      e.preventDefault();
      const code = document.getElementById('newCouponCode').value.trim().toUpperCase();
      const pct = Number(document.getElementById('newCouponPct').value) || 10;
      if (!code) return;

      if (coupons.some(c => c.code === code)) {
        showToast(`El cupón ${code} ya existe.`, 'warning');
        return;
      }

      coupons.push({ code, pct: Math.min(60, Math.max(5, pct)), active: true });
      document.getElementById('newCouponCode').value = '';
      renderAllViews();
      showToast(`Cupón ${code} (-${pct}%) creado y activado (HU-10).`, 'success');
    }

    function toggleCoupon(idx) {
      const coupon = coupons[idx];
      if (!coupon) return;
      coupon.active = !coupon.active;
      if (!coupon.active && appliedCoupon && appliedCoupon.code === coupon.code) {
        appliedCoupon = null;
      }
      renderAllViews();
      showToast(`Cupón ${coupon.code} ${coupon.active ? 'activado' : 'desactivado'} (HU-10).`, 'info');
    }

    function updateProductPrice(idx, val) {
      const price = Number(val);
      if (!products[idx] || isNaN(price) || price < 1000) return;
      products[idx].price = price;
      renderAllViews();
      showToast(`Precio de "${products[idx].name}" actualizado a ${formatCLP(price)} (HU-10).`, 'info');
    }

    function restockProductQuick(idx) {
      const product = products[idx];
      if (!product || !product.variants[0]) return;
      product.variants[0].sizes.M.available += 2;
      renderAllViews();
      showToast(`+2 unidades agregadas a "${product.name}" (Talla M).`, 'success');
    }

    function toggleProductActive(idx) {
      const product = products[idx];
      if (!product) return;
      product.active = !product.active;
      renderAllViews();
      showToast(`"${product.name}" ${product.active ? 'activada' : 'pausada'} en el catálogo.`, 'info');
    }

    function downloadSalesCSV() {
      try {
        const headers = ['Pedido', 'Fecha', 'Clienta', 'Correo', 'Despacho', 'Estado', 'Subtotal', 'Descuento', 'Envio', 'Total'];
        const rows = orders.map(o => [
          o.id,
          o.date,
          `"${o.customerName.replace(/"/g, '""')}"`,
          o.email,
          `"${o.deliveryLabel.replace(/"/g, '""')}"`,
          o.status,
          o.subtotal,
          o.discount,
          o.shipping,
          o.total
        ].join(','));

        const csvContent = '\uFEFF' + [headers.join(','), ...rows].join('\n');
        const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const link = document.createElement('a');
        link.href = url;
        link.download = 'reporte_ventas_tiendas_urbano.csv';
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        URL.revokeObjectURL(url);
        showToast('Reporte CSV descargado correctamente (HU-12).', 'success');
      } catch (err) {
        showToast('No fue posible generar el archivo CSV.', 'error');
      }
    }

    // =====================================================================
    // MONITOR DE INVENTARIO EN BODEGA (SPRINT REVIEW)
    // =====================================================================
    function renderInventoryTable() {
      const tbody = document.getElementById('inventoryTableBody');
      if (!tbody) return;
      let rows = '';
      products.forEach(p => {
        p.variants.forEach(v => {
          sizesList.forEach(sz => {
            const cell = v.sizes[sz];
            const highlight = cell.reserved > 0 ? 'bg-amber-50' : (cell.sold > 0 ? 'bg-emerald-50/60' : '');
            rows += `
              <tr class="${highlight}">
                <td class="py-2 px-3 font-medium text-carbon">${p.name}</td>
                <td class="py-2 px-3 text-zinc-600 flex items-center gap-1.5">
                  <span class="w-2.5 h-2.5 rounded-full border border-black/20 inline-block" style="background:${v.colorHex}"></span>
                  ${v.colorName}
                </td>
                <td class="py-2 px-3 font-semibold">${sz}</td>
                <td class="py-2 px-3 text-center font-bold ${cell.available === 0 ? 'text-red-500' : 'text-carbon'}">${cell.available}</td>
                <td class="py-2 px-3 text-center font-bold ${cell.reserved > 0 ? 'text-amber-700' : 'text-zinc-300'}">${cell.reserved}</td>
                <td class="py-2 px-3 text-center font-bold ${cell.sold > 0 ? 'text-emerald-700' : 'text-zinc-300'}">${cell.sold}</td>
              </tr>
            `;
          });
        });
      });
      tbody.innerHTML = rows;
    }

    function openInventoryModal() {
      renderInventoryTable();
      document.getElementById('inventoryModal').classList.remove('hidden');
    }

    function closeInventoryModal() {
      document.getElementById('inventoryModal').classList.add('hidden');
    }

    // =====================================================================
    // SINCRONIZACIÓN GLOBAL DE VISTAS E INICIALIZACIÓN
    // =====================================================================
    function renderAllViews() {
      applyFilters();
      updateCartUI();
      renderClientAccount();
      renderBodegaView();
      renderAdminView();
      if (!document.getElementById('inventoryModal').classList.contains('hidden')) {
        renderInventoryTable();
      }
    }

    window.onload = function () {
      renderFilterControls();
      switchTab('tienda');
    };
  </script>
</body>
</html>
