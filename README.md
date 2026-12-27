<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>The Smith — Penn Quarter (105) | 2027 Attendance Tracker</title>

  <!-- Google Fonts: Playfair Display (Editorial Serif) & Inter (Clean Sans UI) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            serif: ['Playfair Display', 'Georgia', 'serif'],
          },
          colors: {
            obsidian: {
              950: '#0D1017',
              900: '#141923',
              800: '#1E2533',
              700: '#2A3346',
            },
            brass: {
              50: '#F8F1E3',
              100: '#F2E5CB',
              200: '#E5CA94',
              400: '#CBA358',
              500: '#B48A3E',
              600: '#96702E',
              700: '#765622',
            },
            alabaster: '#F7F8FA',
            cardborder: '#DCE2EC',
          },
          boxShadow: {
            'executive': '0 1px 3px 0 rgba(20, 25, 35, 0.05), 0 1px 2px -1px rgba(20, 25, 35, 0.03)',
            'popover': '0 14px 34px -4px rgba(20, 25, 35, 0.24), 0 4px 12px -2px rgba(20, 25, 35, 0.12)',
          }
        }
      }
    };
  </script>

  <style>
    /* Custom Scrollbars & Sticky Column Refinements */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }

    .sidebar-scroll::-webkit-scrollbar-thumb {
      background: #2A3346;
    }
    .sidebar-scroll::-webkit-scrollbar-thumb:hover {
      background: #475569;
    }

    .matrix-scroll-container {
      scrollbar-gutter: stable;
    }

    /* Sticky Month Column on Individual Matrix */
    .sticky-col-left {
      position: sticky;
      left: 0;
      z-index: 15;
    }

    /* Subtle Diagonal Hatching for Invalid 2027 Calendar Dates */
    .invalid-date-cell {
      background-color: #F1F5F9;
      background-image: repeating-linear-gradient(
        -45deg,
        #F1F5F9,
        #F1F5F9 4px,
        #E2E8F0 4px,
        #E2E8F0 5px
      );
    }

    /* Print Stylesheet for Single-Page Landscape Executive & Individual Reports */
    @media print {
      @page {
        size: landscape;
        margin: 0.35in;
      }
      body {
        background: #FFFFFF !important;
        color: #0F172A !important;
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }
      .no-print {
        display: none !important;
      }
      .print-only {
        display: block !important;
      }
      .print-full-width {
        margin-left: 0 !important;
        padding: 0 !important;
        max-width: 100% !important;
      }
      .print-shadow-none {
        box-shadow: none !important;
        border: 1px solid #CBD5E1 !important;
      }
      .matrix-scroll-container {
        overflow: visible !important;
      }
      .print-overflow-visible {
        overflow: visible !important;
      }
      table {
        font-size: 8.5px !important;
      }
      th, td {
        padding: 2.5px 3.5px !important;
      }
    }
  </style>
</head>
<body class="bg-alabaster text-slate-800 font-sans antialiased selection:bg-brass-100 selection:text-obsidian-900">

  <!-- Mobile Top Header (Hidden on Large Desktop where Sidebar is Fixed) -->
  <header class="lg:hidden bg-obsidian-900 text-white border-b border-brass-500/40 sticky top-0 z-30 px-4 py-3 flex items-center justify-between no-print">
    <div class="flex items-center gap-2.5">
      <button onclick="toggleMobileSidebar()" class="p-2 rounded-lg bg-obsidian-800 text-slate-200 hover:text-white" aria-label="Toggle Roster Sidebar">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5"/></svg>
      </button>
      <div>
        <div class="font-serif font-bold tracking-wide text-sm text-white uppercase">The Smith</div>
        <div class="text-[10px] text-brass-400 tracking-wider uppercase font-semibold">Penn Quarter (105) &bull; 2027</div>
      </div>
    </div>
    <button onclick="openAddEmployeeModal()" class="inline-flex items-center gap-1 px-3 py-1.5 rounded-lg bg-brass-500 text-obsidian-950 font-bold text-xs shadow-sm">
      <span>+ Add Employee</span>
    </button>
  </header>

  <!-- Mobile Sidebar Backdrop -->
  <div id="mobile-sidebar-backdrop" onclick="toggleMobileSidebar()" class="hidden fixed inset-0 z-30 bg-obsidian-950/60 backdrop-blur-xs lg:hidden no-print"></div>

  <!-- ===================================================================== -->
  <!-- DEEP CHARCOAL / OBSIDIAN LEFT SIDEBAR (#141923)                       -->
  <!-- ===================================================================== -->
  <aside id="app-sidebar" class="fixed inset-y-0 left-0 z-40 w-80 bg-obsidian-900 text-white border-r border-obsidian-800 flex flex-col transform -translate-x-full lg:translate-x-0 transition-transform duration-200 ease-out no-print">
    
    <!-- Brand Identity Header -->
    <div class="px-5 py-5 border-b border-obsidian-800 bg-obsidian-950/50">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-brass-400 to-brass-600 flex items-center justify-center text-obsidian-950 font-serif font-extrabold text-lg shadow-inner border border-brass-200/40 shrink-0">
            TS
          </div>
          <div>
            <h1 class="font-serif font-bold tracking-wider text-base text-white uppercase leading-tight">
              The Smith
            </h1>
            <p class="text-[11px] font-semibold tracking-wider uppercase text-brass-400 mt-0.5">
              Penn Quarter (105) &bull; 2027
            </p>
          </div>
        </div>
        <button onclick="toggleMobileSidebar()" class="lg:hidden p-1.5 rounded-lg text-slate-400 hover:text-white">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <!-- Executive Summary Dashboard Navigation Button -->
      <button
        id="sidebar-btn-dashboard"
        onclick="switchView('dashboard'); closeMobileSidebarOnSelect();"
        class="mt-4 w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold tracking-wide transition-all cursor-pointer bg-brass-500 text-obsidian-950 shadow-sm"
      >
        <span class="flex items-center gap-2.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 013 19.875v-6.75zM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V8.625zM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V4.125z"/></svg>
          Executive Summary
        </span>
        <span class="text-[10px] uppercase px-1.5 py-0.5 rounded bg-obsidian-950/15 font-extrabold">2027</span>
      </button>
    </div>

    <!-- Roster Header + Prominent "+ Add Employee" Button -->
    <div class="px-4 pt-4 pb-3 border-b border-obsidian-800 space-y-3">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-1.5">
          <span class="text-[11px] font-extrabold uppercase tracking-wider text-slate-300">Team Roster</span>
          <span id="sidebar-roster-count-badge" class="px-2 py-0.5 rounded-full bg-obsidian-800 text-brass-400 font-bold text-[11px] border border-brass-500/30">73</span>
        </div>
        <button
          onclick="openAddEmployeeModal()"
          class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg bg-brass-500 hover:bg-brass-400 active:bg-brass-600 text-obsidian-950 font-bold text-[11px] transition shadow-xs cursor-pointer"
        >
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15"/></svg>
          Add Employee
        </button>
      </div>

      <!-- Live Search Input -->
      <div class="relative">
        <svg class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-5.197-5.197m0 0A7.5 7.5 0 105.196 5.196a7.5 7.5 0 0010.607 10.607z"/></svg>
        <input
          type="text"
          id="sidebar-search-input"
          placeholder="Search name, role, or ID..."
          oninput="renderSidebarRoster()"
          class="w-full pl-9 pr-3 py-2 text-xs bg-obsidian-800 text-white placeholder-slate-400 border border-obsidian-700 rounded-xl focus:outline-none focus:border-brass-500 focus:ring-2 focus:ring-brass-500/20 transition"
        />
      </div>
    </div>

    <!-- Scrollable Team Member List -->
    <div id="sidebar-roster-list" class="flex-1 overflow-y-auto sidebar-scroll divide-y divide-obsidian-800/70">
      <!-- Populated dynamically via JS -->
    </div>

    <!-- Sidebar Footer Legend -->
    <div class="px-4 py-3 bg-obsidian-950/60 border-t border-obsidian-800 text-[11px] text-slate-400 flex items-center justify-between">
      <span>L: 0.5pt &bull; CO: 1pt &bull; NCNS: 3pt</span>
      <span class="text-brass-400 font-semibold">Store 105</span>
    </div>
  </aside>

  <!-- ===================================================================== -->
  <!-- MAIN ALABASTER WORKSPACE (#F7F8FA)                                    -->
  <!-- ===================================================================== -->
  <div class="lg:pl-80 min-h-screen flex flex-col print-full-width">

    <!-- Top Utility Bar (Desktop & Tablet) -->
    <div class="bg-white border-b border-cardborder sticky top-0 z-20 px-4 sm:px-6 lg:px-8 py-3.5 no-print">
      <div class="max-w-[1440px] mx-auto flex flex-wrap items-center justify-between gap-3">
        
        <!-- Dynamic Page Context, Live Cloud Sync Pill & No-Account Manager Name Tag -->
        <div class="flex items-center gap-2.5 flex-wrap">
          <h2 id="topbar-page-title" class="font-serif font-bold text-lg sm:text-xl text-obsidian-900">
            2027 Executive Attendance Summary
          </h2>

          <!-- Live Cloud Sync Status Pill -->
          <span id="save-status-pill" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200/80 transition-all">
            <span id="save-status-dot" class="w-2 h-2 rounded-full bg-amber-500 animate-pulse"></span>
            <span id="save-status-text">Connecting to Cloud...</span>
          </span>

          <!-- Multi-User Shared Access Badge & Optional Manager Name (No Google Account Needed) -->
          <div id="auth-status-container" class="inline-flex items-center gap-1.5">
            <span id="manager-identity-badge" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-alabaster text-slate-700 border border-cardborder" title="Instant multi-user access — no Google account required">
              <svg class="w-3.5 h-3.5 text-brass-600" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z"/></svg>
              <span id="manager-display-name">Shared Store Access</span>
            </span>

            <button
              id="set-name-btn"
              onclick="toggleManagerNameEditor(true)"
              class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-white hover:bg-slate-50 text-slate-700 border border-cardborder transition cursor-pointer"
              title="Optionally set your manager name to label your edits (no login required)"
            >
              Set Name
            </button>

            <form id="manager-name-form" onsubmit="saveManagerName(event)" class="hidden inline-flex items-center gap-1">
              <input
                type="text"
                id="manager-name-input"
                placeholder="Your name..."
                maxlength="40"
                class="w-32 px-2.5 py-0.5 text-[11px] bg-white border border-brass-500 rounded-full focus:outline-none focus:ring-2 focus:ring-brass-500/20"
              />
              <button type="submit" class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-obsidian-900 text-brass-400 hover:bg-obsidian-800 cursor-pointer">Save</button>
              <button type="button" onclick="toggleManagerNameEditor(false)" class="px-1.5 py-0.5 rounded-full text-[11px] text-slate-500 hover:text-slate-800 cursor-pointer">Cancel</button>
            </form>
          </div>
        </div>

        <!-- Header Action Buttons -->
        <div class="flex flex-wrap items-center gap-2">
          <button
            onclick="openQuickLogModal()"
            class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-brass-500 hover:bg-brass-400 active:bg-brass-600 text-obsidian-950 font-bold text-xs transition shadow-xs cursor-pointer"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15"/></svg>
            Log Incident
          </button>

          <button
            onclick="exportActiveCSV()"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-white hover:bg-slate-50 text-slate-700 border border-cardborder font-semibold text-xs transition cursor-pointer"
          >
            <svg class="w-4 h-4 text-emerald-600" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5M16.5 12L12 16.5m0 0L7.5 12m4.5 4.5V3"/></svg>
            Export CSV
          </button>

          <button
            onclick="exportBackupJSON()"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-white hover:bg-slate-50 text-slate-700 border border-cardborder font-semibold text-xs transition cursor-pointer"
          >
            Backup JSON
          </button>

          <label class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-white hover:bg-slate-50 text-slate-700 border border-cardborder font-semibold text-xs transition cursor-pointer">
            Restore JSON
            <input type="file" id="json-import-input" accept=".json" class="hidden" onchange="importBackupJSON(event)" />
          </label>

          <button
            onclick="printReport()"
            class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-obsidian-900 hover:bg-obsidian-800 text-white font-semibold text-xs transition shadow-xs cursor-pointer"
          >
            <svg class="w-4 h-4 text-brass-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6.72 13.829c-.24.03-.48.062-.72.096m.72-.096a42.415 42.415 0 0110.56 0m-10.56 0L6.34 18m10.94-4.171c.24.03.48.062.72.096m-.72-.096L17.66 18m0 0l.229 2.523a1.125 1.125 0 01-1.12 1.227H7.231c-.662 0-1.18-.568-1.12-1.227L6.34 18m11.318 0h1.091A2.25 2.25 0 0021 15.75V9.456c0-1.081-.768-2.015-1.837-2.175a48.055 48.055 0 00-1.913-.247M6.34 18H5.25A2.25 2.25 0 013 15.75V9.456c0-1.081.768-2.015 1.837-2.175a48.041 48.041 0 011.913-.247m10.5 0a48.536 48.536 0 00-10.5 0m10.5 0V3.375c0-.621-.504-1.125-1.125-1.125h-8.25c-.621 0-1.125.504-1.125 1.125v3.659M18 10.5h.008v.008H18V10.5zm-3 0h.008v.008H15V10.5z"/></svg>
            Print Report
          </button>
        </div>
      </div>

      <!-- Subtle Shared Audit Trail Banner (Last Edited By & Device ID) -->
      <div class="max-w-[1440px] mx-auto mt-2 pt-2 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-[11px] text-slate-500">
        <div class="flex items-center gap-2 flex-wrap">
          <span class="font-semibold text-slate-600">Shared Store Channel:</span>
          <code class="px-1.5 py-0.5 rounded bg-alabaster border border-cardborder text-obsidian-900 font-mono text-[10px]">stores/pq105_2027</code>
          <span class="text-emerald-700 font-medium">Open Multi-User Access (No Login Required)</span>
          <span id="last-updated-by-label" class="text-slate-500">Initializing real-time sync...</span>
        </div>
        <div class="flex items-center gap-2">
          <span>Session UID:</span>
          <code id="session-uid-display" class="px-1.5 py-0.5 rounded bg-alabaster border border-cardborder text-slate-600 font-mono text-[10px]">connecting...</code>
        </div>
      </div>
    </div>

    <!-- Print-Only Executive Letterhead -->
    <div class="hidden print-only mb-4 pb-3 border-b-2 border-obsidian-900">
      <div class="flex items-center justify-between">
        <div>
          <h1 class="font-serif font-bold text-lg uppercase tracking-wider text-obsidian-900">The Smith &bull; Penn Quarter (105)</h1>
          <p class="text-xs text-slate-600" id="print-subtitle">2027 Annual Attendance &amp; Punctuality Report</p>
        </div>
        <div class="text-right text-xs text-slate-500">
          <p id="print-date-stamp"></p>
          <p>Standing Rules: Perfect (0) | Good Standing (1&ndash;4) | Review Needed (5+) | Action Required (NCNS &gt; 0)</p>
        </div>
      </div>
    </div>

    <!-- Workspace Content Container -->
    <main class="flex-1 px-4 sm:px-6 lg:px-8 py-6">
      <div class="max-w-[1440px] mx-auto">

        <!-- =============================================================== -->
        <!-- VIEW A: EXECUTIVE SUMMARY DASHBOARD                             -->
        <!-- =============================================================== -->
        <section id="view-dashboard" class="space-y-6">

          <!-- 5 Executive KPI Cards -->
          <div class="grid grid-cols-2 sm:grid-cols-3 xl:grid-cols-5 gap-4" id="dashboard-kpi-grid">
            <!-- Populated dynamically via JS -->
          </div>

          <!-- Interactive 2027 Monthly Incident Breakdown SVG Stacked Bar Chart -->
          <div class="bg-white rounded-2xl border border-cardborder shadow-executive p-5 print-shadow-none">
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-4">
              <div>
                <h3 class="font-serif font-bold text-base sm:text-lg text-obsidian-900">2027 Monthly Incident Breakdown</h3>
                <p class="text-xs text-slate-500">Stacked monthly totals across Late (L), Called Out (CO), and No Call / No Show (NCNS)</p>
              </div>
              <div class="flex flex-wrap items-center gap-4 text-xs font-semibold">
                <span class="inline-flex items-center gap-1.5 text-slate-700"><span class="w-3 h-3 rounded-xs bg-amber-500"></span>Late (L)</span>
                <span class="inline-flex items-center gap-1.5 text-slate-700"><span class="w-3 h-3 rounded-xs bg-blue-600"></span>Called Out (CO)</span>
                <span class="inline-flex items-center gap-1.5 text-slate-700"><span class="w-3 h-3 rounded-xs bg-rose-600"></span>NCNS</span>
              </div>
            </div>

            <div class="relative w-full" id="svg-chart-wrapper">
              <!-- Populated dynamically with clean responsive SVG -->
            </div>
          </div>

          <!-- Team Roster Summary Table Card -->
          <div class="bg-white rounded-2xl border border-cardborder shadow-executive overflow-hidden print-shadow-none">
            
            <!-- Toolbar: Filter Pills + "+ Add Employee" CTA + Search -->
            <div class="p-4 sm:p-5 border-b border-cardborder flex flex-col xl:flex-row xl:items-center xl:justify-between gap-3.5 no-print">
              <!-- Standing Filter Pills -->
              <div class="flex flex-wrap items-center gap-1.5" id="standing-filter-pills">
                <!-- Populated dynamically via JS -->
              </div>

              <!-- Right Toolbar Actions -->
              <div class="flex flex-wrap items-center gap-2.5">
                <div class="relative flex-1 sm:w-64">
                  <svg class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-5.197-5.197m0 0A7.5 7.5 0 105.196 5.196a7.5 7.5 0 0010.607 10.607z"/></svg>
                  <input
                    type="text"
                    id="table-search-input"
                    placeholder="Filter team members..."
                    oninput="renderDashboardTable()"
                    class="w-full pl-9 pr-3 py-2 text-xs bg-alabaster border border-cardborder rounded-xl focus:bg-white focus:outline-none focus:border-brass-500 focus:ring-2 focus:ring-brass-500/15 transition"
                  />
                </div>

                <button
                  onclick="openAddEmployeeModal()"
                  class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-obsidian-900 hover:bg-obsidian-800 text-brass-400 font-bold text-xs transition shadow-xs cursor-pointer shrink-0"
                >
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15"/></svg>
                  + Add Employee
                </button>
              </div>
            </div>

            <!-- Sortable 73+ Employee Directory Table -->
            <div class="overflow-x-auto print-overflow-visible">
              <table class="w-full text-left border-collapse">
                <thead>
                  <tr class="bg-obsidian-900 text-slate-200 text-[11px] uppercase tracking-wider font-semibold">
                    <th class="py-3.5 px-4 w-12 text-center">#</th>
                    <th class="py-3.5 px-4 cursor-pointer hover:text-brass-400 transition select-none" onclick="setSort('name')">
                      <div class="flex items-center gap-1">Team Member <span id="sort-ind-name" class="text-brass-400">&uarr;</span></div>
                    </th>
                    <th class="py-3.5 px-3 cursor-pointer hover:text-brass-400 transition select-none" onclick="setSort('role')">
                      <div class="flex items-center gap-1">Role / Station <span id="sort-ind-role" class="text-brass-400"></span></div>
                    </th>
                    <th class="py-3.5 px-3 text-center cursor-pointer hover:text-brass-400 transition select-none" onclick="setSort('late')">
                      <div class="inline-flex items-center gap-1">Late <span id="sort-ind-late" class="text-brass-400"></span></div>
                    </th>
                    <th class="py-3.5 px-3 text-center cursor-pointer hover:text-brass-400 transition select-none" onclick="setSort('co')">
                      <div class="inline-flex items-center gap-1">Called Out <span id="sort-ind-co" class="text-brass-400"></span></div>
                    </th>
                    <th class="py-3.5 px-3 text-center cursor-pointer hover:text-brass-400 transition select-none" onclick="setSort('ncns')">
                      <div class="inline-flex items-center gap-1">NCNS <span id="sort-ind-ncns" class="text-brass-400"></span></div>
                    </th>
                    <th class="py-3.5 px-3 text-center cursor-pointer hover:text-brass-400 transition select-none" onclick="setSort('total')">
                      <div class="inline-flex items-center gap-1">Total Incidents <span id="sort-ind-total" class="text-brass-400"></span></div>
                    </th>
                    <th class="py-3.5 px-4 cursor-pointer hover:text-brass-400 transition select-none" onclick="setSort('standing')">
                      <div class="flex items-center gap-1">Standing <span id="sort-ind-standing" class="text-brass-400"></span></div>
                    </th>
                  </tr>
                </thead>
                <tbody id="dashboard-table-body" class="divide-y divide-slate-100 text-xs sm:text-sm">
                  <!-- Populated dynamically via JS -->
                </tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- =============================================================== -->
        <!-- VIEW B: INDIVIDUAL EMPLOYEE 12-MONTH × 31-DAY MATRIX            -->
        <!-- =============================================================== -->
        <section id="view-individual" class="hidden space-y-5">

          <!-- Individual Employee Header Card -->
          <div class="bg-white rounded-2xl border border-cardborder shadow-executive p-4 sm:p-5 print-shadow-none">
            <div class="flex flex-col xl:flex-row xl:items-center xl:justify-between gap-4">
              
              <!-- Employee Navigation & Profile Details -->
              <div class="flex flex-wrap items-center gap-3">
                <button
                  onclick="switchView('dashboard')"
                  class="no-print inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-alabaster hover:bg-slate-200/70 text-slate-700 border border-cardborder font-semibold text-xs transition cursor-pointer"
                >
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M10.5 19.5L3 12m0 0l7.5-7.5M3 12h18"/></svg>
                  Summary
                </button>

                <div class="flex items-center gap-1.5">
                  <button onclick="navigateEmployee(-1)" title="Previous Employee" class="no-print p-2 rounded-xl border border-cardborder hover:bg-slate-50 text-slate-600 transition cursor-pointer">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15.75 19.5L8.25 12l7.5-7.5"/></svg>
                  </button>

                  <div class="relative">
                    <select id="employee-select-dropdown" onchange="selectEmployeeByIndex(Number(this.value))" class="appearance-none bg-obsidian-900 text-white font-serif font-bold text-sm sm:text-base pl-4 pr-10 py-2 rounded-xl border border-brass-500/40 focus:outline-none focus:ring-2 focus:ring-brass-500 cursor-pointer">
                      <!-- Populated dynamically via JS -->
                    </select>
                    <svg class="w-4 h-4 text-brass-400 absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none no-print" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5"/></svg>
                  </div>

                  <button onclick="navigateEmployee(1)" title="Next Employee" class="no-print p-2 rounded-xl border border-cardborder hover:bg-slate-50 text-slate-600 transition cursor-pointer">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8.25 4.5l7.5 7.5-7.5 7.5"/></svg>
                  </button>
                </div>

                <!-- Optional Role / POS ID Badges -->
                <div id="ind-meta-badges" class="flex flex-wrap items-center gap-2"></div>
              </div>

              <!-- Individual Actions (including subtle Remove Employee) -->
              <div class="flex flex-wrap items-center gap-2 no-print">
                <button
                  onclick="openQuickLogModal(state.selectedEmployeeIdx)"
                  class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-brass-500 hover:bg-brass-400 text-obsidian-950 font-bold text-xs transition shadow-xs cursor-pointer"
                >
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15"/></svg>
                  Log Incident
                </button>

                <button
                  onclick="openRemoveEmployeeModal()"
                  class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-white hover:bg-rose-50 text-slate-500 hover:text-rose-700 border border-cardborder hover:border-rose-200 font-semibold text-xs transition cursor-pointer"
                  title="Remove employee from roster"
                >
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0"/></svg>
                  Remove Employee
                </button>
              </div>
            </div>

            <!-- Employee KPI Summary Strip (Late, Called Out, NCNS, Annual Total, Standing Badge) -->
            <div class="mt-4 pt-4 border-t border-slate-100 grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3" id="individual-kpi-strip">
              <!-- Populated dynamically via JS -->
            </div>
          </div>

          <!-- Interactive Legend Bar -->
          <div class="bg-white rounded-xl border border-cardborder px-4 py-2.5 flex flex-wrap items-center justify-between gap-3 text-xs no-print">
            <div class="flex items-center gap-2 text-slate-600 font-medium">
              <span class="inline-flex items-center justify-center w-5 h-5 rounded-full bg-brass-50 text-brass-700 border border-brass-200 font-bold text-[11px]">i</span>
              <span>Click any valid 2027 date cell to assign <strong>L</strong>, <strong>CO</strong>, <strong>NCNS</strong>, or add a shift note.</span>
            </div>
            <div class="flex flex-wrap items-center gap-3">
              <span class="inline-flex items-center gap-1.5 font-semibold text-amber-800"><span class="px-1.5 py-0.5 rounded bg-amber-100 border border-amber-300 text-[10px] font-bold">L</span> Late</span>
              <span class="inline-flex items-center gap-1.5 font-semibold text-blue-800"><span class="px-1.5 py-0.5 rounded bg-blue-100 border border-blue-300 text-[10px] font-bold">CO</span> Called Out</span>
              <span class="inline-flex items-center gap-1.5 font-semibold text-rose-800"><span class="px-1.5 py-0.5 rounded bg-rose-100 border border-rose-300 text-[10px] font-bold">NCNS</span> No Call / No Show</span>
              <span class="inline-flex items-center gap-1.5 text-slate-400"><span class="w-4 h-4 rounded invalid-date-cell border border-slate-200 inline-block"></span> Non-Calendar Day</span>
            </div>
          </div>

          <!-- 12-Month × 31-Day Matrix Card -->
          <div class="bg-white rounded-2xl border border-cardborder shadow-executive overflow-hidden print-shadow-none">
            <div class="overflow-x-auto matrix-scroll-container">
              <table class="w-full border-collapse text-xs" id="individual-matrix-table">
                <!-- Populated dynamically via JS -->
              </table>
            </div>
          </div>

        </section>
      </div>
    </main>
  </div>

  <!-- ===================================================================== -->
  <!-- FLOATING CELL QUICK-PICKER POPOVER                                    -->
  <!-- ===================================================================== -->
  <div id="cell-popover" class="hidden fixed z-50 w-64 rounded-2xl bg-white border border-cardborder shadow-popover p-3.5 text-xs">
    <div class="flex items-center justify-between pb-2 mb-2.5 border-b border-slate-100">
      <div>
        <div class="font-serif font-bold text-obsidian-900 text-sm" id="popover-date-label">January 1, 2027</div>
        <div class="text-[11px] text-slate-500" id="popover-emp-label">Employee Name</div>
      </div>
      <button onclick="closeCellPopover()" class="p-1 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>

    <div class="space-y-1.5 mb-3">
      <button onclick="applyCellCode('')" class="w-full flex items-center justify-between px-3 py-2 rounded-xl border border-slate-200 hover:bg-slate-50 font-semibold text-slate-700 transition cursor-pointer">
        <span>Clear / Present</span>
        <span class="text-[11px] text-slate-400">Reset</span>
      </button>

      <button onclick="applyCellCode('L')" class="w-full flex items-center justify-between px-3 py-2 rounded-xl border border-amber-200 bg-amber-50/60 hover:bg-amber-100/80 font-semibold text-amber-900 transition cursor-pointer">
        <span class="flex items-center gap-2"><span class="px-1.5 py-0.5 rounded bg-amber-200/80 text-amber-950 font-bold text-[10px]">L</span> Late</span>
        <span class="text-[11px] font-bold text-amber-700">0.5 pt</span>
      </button>

      <button onclick="applyCellCode('CO')" class="w-full flex items-center justify-between px-3 py-2 rounded-xl border border-blue-200 bg-blue-50/60 hover:bg-blue-100/80 font-semibold text-blue-900 transition cursor-pointer">
        <span class="flex items-center gap-2"><span class="px-1.5 py-0.5 rounded bg-blue-200/80 text-blue-950 font-bold text-[10px]">CO</span> Called Out</span>
        <span class="text-[11px] font-bold text-blue-700">1.0 pt</span>
      </button>

      <button onclick="applyCellCode('NCNS')" class="w-full flex items-center justify-between px-3 py-2 rounded-xl border border-rose-200 bg-rose-50/60 hover:bg-rose-100/80 font-semibold text-rose-900 transition cursor-pointer">
        <span class="flex items-center gap-2"><span class="px-1.5 py-0.5 rounded bg-rose-200/80 text-rose-950 font-bold text-[10px]">NCNS</span> No Call / No Show</span>
        <span class="text-[11px] font-bold text-rose-700">3.0 pts</span>
      </button>
    </div>

    <div>
      <label class="block text-[11px] font-semibold text-slate-600 mb-1">Optional Shift Note</label>
      <div class="flex gap-1.5">
        <input type="text" id="popover-day-note" placeholder="e.g., 15m late, AM shift..." class="flex-1 px-2.5 py-1.5 text-xs border border-slate-200 rounded-lg focus:outline-none focus:border-brass-500" />
        <button onclick="savePopoverDayNote()" class="px-2.5 py-1.5 rounded-lg bg-obsidian-900 text-white font-semibold text-[11px] hover:bg-obsidian-800 cursor-pointer">Save</button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- ADD EMPLOYEE MODAL DIALOG                                             -->
  <!-- ===================================================================== -->
  <div id="add-employee-modal" class="hidden fixed inset-0 z-50 bg-obsidian-950/65 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl border border-cardborder shadow-2xl max-w-md w-full overflow-hidden">
      <div class="bg-obsidian-900 px-5 py-4 border-b border-brass-500/40 flex items-center justify-between">
        <div>
          <h3 class="font-serif font-bold text-white text-base">Add New Team Member</h3>
          <p class="text-xs text-brass-400">The Smith &bull; Penn Quarter (105) &mdash; 2027 Roster</p>
        </div>
        <button onclick="closeAddEmployeeModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-obsidian-800 transition cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <form onsubmit="submitAddEmployee(event)" class="p-5 space-y-4 text-sm">
        <!-- Full Name (Required, Auto-focus) -->
        <div>
          <label for="new-emp-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
            Full Name <span class="text-rose-600">*</span>
          </label>
          <input
            type="text"
            id="new-emp-name"
            required
            placeholder="e.g., Jordan Vance"
            oninput="clearAddEmployeeError()"
            class="w-full px-3.5 py-2.5 bg-white border border-slate-300 rounded-xl text-sm font-medium text-obsidian-900 focus:outline-none focus:border-brass-500 focus:ring-2 focus:ring-brass-500/20"
          />
          <p id="add-emp-error" class="hidden mt-1.5 text-xs font-semibold text-rose-600 flex items-center gap-1">
            <!-- Inline duplicate / validation feedback -->
          </p>
        </div>

        <!-- Optional Role / Station & Optional Employee ID / POS # -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="new-emp-role" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">
              Role / Station <span class="text-[10px] font-normal text-slate-400">(Optional)</span>
            </label>
            <input
              type="text"
              id="new-emp-role"
              list="station-suggestions"
              placeholder="e.g., Server, Bartender"
              class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs sm:text-sm text-obsidian-900 focus:outline-none focus:border-brass-500 focus:ring-2 focus:ring-brass-500/20"
            />
            <datalist id="station-suggestions">
              <option value="Server"></option>
              <option value="Bartender"></option>
              <option value="Line Cook"></option>
              <option value="Prep Cook"></option>
              <option value="Host"></option>
              <option value="Busser"></option>
              <option value="Food Runner"></option>
              <option value="Dishwasher"></option>
              <option value="Manager"></option>
            </datalist>
          </div>

          <div>
            <label for="new-emp-pos" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">
              Employee ID / POS # <span class="text-[10px] font-normal text-slate-400">(Optional)</span>
            </label>
            <input
              type="text"
              id="new-emp-pos"
              placeholder="e.g., 5048"
              class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs sm:text-sm text-obsidian-900 focus:outline-none focus:border-brass-500 focus:ring-2 focus:ring-brass-500/20"
            />
          </div>
        </div>

        <!-- Checkbox: Open employee's 2027 attendance sheet immediately after adding -->
        <label class="flex items-start gap-2.5 p-3 rounded-xl bg-brass-50/80 border border-brass-200/80 cursor-pointer select-none">
          <input
            type="checkbox"
            id="new-emp-open-immediately"
            checked
            class="mt-0.5 w-4 h-4 rounded accent-brass-600 cursor-pointer"
          />
          <span class="text-xs font-semibold text-obsidian-900 leading-snug">
            Open employee's 2027 attendance sheet immediately after adding
          </span>
        </label>

        <div class="pt-2 flex items-center justify-end gap-2.5 border-t border-slate-100">
          <button type="button" onclick="closeAddEmployeeModal()" class="px-4 py-2 rounded-xl border border-slate-200 text-slate-600 font-semibold text-xs sm:text-sm hover:bg-slate-50 cursor-pointer">
            Cancel
          </button>
          <button type="submit" class="px-5 py-2 rounded-xl bg-brass-500 hover:bg-brass-400 text-obsidian-950 font-bold text-xs sm:text-sm shadow-xs transition cursor-pointer">
            Add to 2027 Roster
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- REMOVE EMPLOYEE CONFIRMATION MODAL                                    -->
  <!-- ===================================================================== -->
  <div id="remove-employee-modal" class="hidden fixed inset-0 z-50 bg-obsidian-950/65 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl border border-cardborder shadow-2xl max-w-sm w-full p-5">
      <div class="flex items-center gap-3 text-rose-600 mb-3">
        <div class="w-10 h-10 rounded-full bg-rose-100 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126zM12 15.75h.007v.008H12v-.008z"/></svg>
        </div>
        <div>
          <h4 class="font-serif font-bold text-obsidian-900 text-base">Remove Team Member?</h4>
          <p class="text-xs font-semibold text-rose-600" id="remove-emp-target-name">Employee Name</p>
        </div>
      </div>
      <p class="text-xs text-slate-600 leading-relaxed mb-4">
        This will remove the employee and their 2027 attendance log from the shared store roster across all devices. You can download a JSON backup beforehand if you wish to archive their record.
      </p>
      <div class="flex justify-end gap-2">
        <button onclick="closeRemoveEmployeeModal()" class="px-3.5 py-2 rounded-xl border border-slate-200 text-slate-700 font-semibold text-xs hover:bg-slate-50 cursor-pointer">
          Cancel
        </button>
        <button onclick="confirmRemoveEmployee()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs shadow-xs cursor-pointer">
          Remove Employee
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- QUICK LOG INCIDENT MODAL                                              -->
  <!-- ===================================================================== -->
  <div id="quick-log-modal" class="hidden fixed inset-0 z-50 bg-obsidian-950/65 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl border border-cardborder shadow-2xl max-w-md w-full overflow-hidden">
      <div class="bg-obsidian-900 px-5 py-4 border-b border-brass-500/40 flex items-center justify-between">
        <div>
          <h3 class="font-serif font-bold text-white text-base">Log Attendance Incident</h3>
          <p class="text-xs text-brass-400">The Smith &bull; Penn Quarter (105) &mdash; 2027</p>
        </div>
        <button onclick="closeQuickLogModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-obsidian-800 transition cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <form onsubmit="submitQuickLog(event)" class="p-5 space-y-4 text-sm">
        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Team Member</label>
          <input
            type="text"
            id="modal-emp-search"
            placeholder="Filter roster..."
            oninput="filterModalEmployeeOptions()"
            class="w-full px-3 py-1.5 mb-1.5 text-xs bg-alabaster border border-cardborder rounded-lg focus:bg-white focus:outline-none focus:border-brass-500"
          />
          <select id="modal-emp-select" required class="w-full px-3 py-2.5 bg-white border border-slate-300 rounded-xl text-sm font-medium text-obsidian-900 focus:outline-none focus:border-brass-500 focus:ring-2 focus:ring-brass-500/20">
            <!-- Populated dynamically via JS -->
          </select>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Shift Date (2027)</label>
          <input
            type="date"
            id="modal-date-input"
            min="2027-01-01"
            max="2027-12-31"
            required
            class="w-full px-3 py-2.5 bg-white border border-slate-300 rounded-xl text-sm font-medium text-obsidian-900 focus:outline-none focus:border-brass-500 focus:ring-2 focus:ring-brass-500/20"
          />
        </div>

        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Incident Classification</label>
          <div class="grid grid-cols-3 gap-2.5">
            <label class="cursor-pointer">
              <input type="radio" name="incidentCode" value="L" class="peer sr-only" checked />
              <div class="p-3 rounded-xl border-2 border-slate-200 peer-checked:border-amber-500 peer-checked:bg-amber-50 text-center transition">
                <div class="font-serif font-extrabold text-amber-700 text-base">L</div>
                <div class="text-[11px] font-semibold text-slate-700">Late</div>
                <div class="text-[10px] text-slate-500 mt-0.5">0.5 pt</div>
              </div>
            </label>

            <label class="cursor-pointer">
              <input type="radio" name="incidentCode" value="CO" class="peer sr-only" />
              <div class="p-3 rounded-xl border-2 border-slate-200 peer-checked:border-blue-600 peer-checked:bg-blue-50 text-center transition">
                <div class="font-serif font-extrabold text-blue-700 text-base">CO</div>
                <div class="text-[11px] font-semibold text-slate-700">Called Out</div>
                <div class="text-[10px] text-slate-500 mt-0.5">1.0 pt</div>
              </div>
            </label>

            <label class="cursor-pointer">
              <input type="radio" name="incidentCode" value="NCNS" class="peer sr-only" />
              <div class="p-3 rounded-xl border-2 border-slate-200 peer-checked:border-rose-600 peer-checked:bg-rose-50 text-center transition">
                <div class="font-serif font-extrabold text-rose-700 text-base">NCNS</div>
                <div class="text-[11px] font-semibold text-slate-700">No Call/Show</div>
                <div class="text-[10px] text-slate-500 mt-0.5">3.0 pts</div>
              </div>
            </label>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Manager Note (Optional)</label>
          <textarea
            id="modal-note-input"
            rows="2"
            placeholder="e.g., Called 2 hours prior to dinner shift..."
            class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs sm:text-sm focus:outline-none focus:border-brass-500 focus:ring-2 focus:ring-brass-500/20"
          ></textarea>
        </div>

        <div class="pt-2 flex items-center justify-end gap-2.5 border-t border-slate-100">
          <button type="button" onclick="closeQuickLogModal()" class="px-4 py-2 rounded-xl border border-slate-200 text-slate-600 font-semibold text-xs sm:text-sm hover:bg-slate-50 cursor-pointer">
            Cancel
          </button>
          <button type="submit" class="px-5 py-2 rounded-xl bg-brass-500 hover:bg-brass-400 text-obsidian-950 font-bold text-xs sm:text-sm shadow-xs transition cursor-pointer">
            Save Incident
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- ===================================================================== -->
  <!-- REAL-TIME MULTI-USER CLOUD SYNC (NO GOOGLE ACCOUNT REQUIRED)          -->
  <!-- ===================================================================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import {
      getAuth,
      signInAnonymously,
      signInWithCustomToken,
      onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
      getFirestore,
      doc,
      getDoc,
      setDoc,
      updateDoc,
      onSnapshot,
      deleteField,
      FieldPath,
      serverTimestamp
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // 1. EXACT 73 PRELOADED TEAM MEMBERS FOR 2027
    const INITIAL_ROSTER_2027 = [
      "Aakriti Gupta", "Aaron Johnson", "Aissata Diarre", "Alejandro Mollo", "Alfredo Jurado",
      "Allie Garza", "Allynne Yates", "Andrea Alvarado", "Angie Terrell", "Betania Hernandez Fuentes",
      "Breyannah Reid", "Brianna Grier", "Bryan Mayorga Ramos", "Caleb Clark", "Carlos Andrade",
      "Chara Fennell", "Chris Fowler", "Claudia Fitall", "Cristina Castillo", "Delonte Staten",
      "Denisa Portillo", "Dina Andrade", "Emmy Jean Francois", "Felipe Henao", "Floridalma Ordonez",
      "Gabriela Hernandez", "Glenda Martinez", "Grace MacKinnon", "Jalen Jones", "Jamese Bell",
      "Jana Tayengco", "John Floyd", "Jose Canales", "Josue Bautista", "Juan Molina Hernandez",
      "Junior Azzab", "Justin Bell", "Karen Escalera-Chavez", "Karla Amaya", "Kayla Broady",
      "Kaylynne Clarke", "Kelli Burton", "Kevin Proctor", "Kristy Edwards", "Laura Kaplan",
      "Leticia Ordonez Ramos", "Lilly Biederman", "Marcela Portillo", "Mario Polanco", "Matthew Beltre",
      "Musashi Williams", "Nathaly Vazquez Rodriguez", "Nery Castro", "Noel (5022) Hernandez", "Oscar Almaraz",
      "Paulina Suira", "Rodrigue / 5015 Aplogan", "Rosa Alvarenga", "Rosa Lopez", "Samer Chiavello",
      "Santos Escobar", "Sara Perrone-Rinaldi", "Shaina Hollomon", "Skye Miller", "Terika Green",
      "Tiana James", "Tinsae Abebe", "Travon Munson", "Vanessa Velasquez", "Wilson Mejia",
      "Xiomara Flores", "Yeison Chavez", "Yuris Cruz Alvarez"
    ];

    // 2. 2027 CALENDAR METADATA (NON-LEAP YEAR: FEB = 28 DAYS)
    const MONTHS_2027 = [
      { index: 0, name: "January",   short: "Jan", days: 31 },
      { index: 1, name: "February",  short: "Feb", days: 28 },
      { index: 2, name: "March",     short: "Mar", days: 31 },
      { index: 3, name: "April",     short: "Apr", days: 30 },
      { index: 4, name: "May",       short: "May", days: 31 },
      { index: 5, name: "June",      short: "Jun", days: 30 },
      { index: 6, name: "July",      short: "Jul", days: 31 },
      { index: 7, name: "August",    short: "Aug", days: 31 },
      { index: 8, name: "September", short: "Sep", days: 30 },
      { index: 9, name: "October",   short: "Oct", days: 31 },
      { index: 10, name: "November", short: "Nov", days: 30 },
      { index: 11, name: "December", short: "Dec", days: 31 }
    ];

    // 3. FIREBASE CONFIGURATION & INITIALIZATION
    const appId = typeof __app_id !== "undefined" ? __app_id : "the-smith-pq105-2027";
    const firebaseConfig = typeof __firebase_config !== "undefined"
      ? JSON.parse(__firebase_config)
      : {
          apiKey: "YOUR_FIREBASE_API_KEY",
          authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
          projectId: "YOUR_PROJECT_ID",
          storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
          messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
          appId: "YOUR_FIREBASE_APP_ID"
        };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    // Shared public Firestore document path: /artifacts/{appId}/public/data/stores/pq105_2027
    const storeDocRef = doc(db, "artifacts", appId, "public", "data", "stores", "pq105_2027");

    // 4. APPLICATION STATE
    let state = {
      view: "dashboard", // 'dashboard' | 'individual'
      selectedEmployeeIdx: 0,
      standingFilter: "all", // 'all' | 'perfect' | 'good' | 'review' | 'ncns'
      sortBy: "name", // 'name' | 'role' | 'late' | 'co' | 'ncns' | 'total' | 'standing'
      sortDir: "asc",
      roster: [],
      records: {},
      activePopover: null,
      user: null,
      managerName: "", // Optional display name set by any manager (no Google account needed)
      unsubscribeStore: null
    };
    window.state = state;

    // 5. SYNC STATUS & OPTIONAL MANAGER NAME TAG (NO ACCOUNT REQUIRED)
    function setSyncStatus(mode, labelText) {
      const pill = document.getElementById("save-status-pill");
      const dot = document.getElementById("save-status-dot");
      const text = document.getElementById("save-status-text");
      if (!pill || !dot || !text) return;

      text.textContent = labelText;

      if (mode === "synced") {
        pill.className = "inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200/80 transition-all";
        dot.className = "w-2 h-2 rounded-full bg-emerald-500";
      } else if (mode === "syncing") {
        pill.className = "inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-amber-50 text-amber-800 border border-amber-200/80 transition-all";
        dot.className = "w-2 h-2 rounded-full bg-amber-500 animate-pulse";
      } else {
        pill.className = "inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-rose-50 text-rose-700 border border-rose-200/80 transition-all";
        dot.className = "w-2 h-2 rounded-full bg-rose-500";
      }
    }

    function getCurrentEditorLabel() {
      if (state.managerName && state.managerName.trim().length > 0) {
        return state.managerName.trim();
      }
      if (state.user) {
        return `Shared Store Access (Device ${state.user.uid.slice(0, 6)})`;
      }
      return "Store 105 Manager";
    }

    function updateAuthUI(user) {
      const nameEl = document.getElementById("manager-display-name");
      const uidEl = document.getElementById("session-uid-display");
      const setNameBtn = document.getElementById("set-name-btn");

      if (!user) {
        if (nameEl) nameEl.textContent = "Connecting...";
        if (uidEl) uidEl.textContent = "connecting...";
        return;
      }

      // Display full session UID for multi-user discoverability
      if (uidEl) uidEl.textContent = user.uid;

      if (state.managerName) {
        if (nameEl) nameEl.textContent = state.managerName;
        if (setNameBtn) setNameBtn.textContent = "Change Name";
      } else {
        if (nameEl) nameEl.textContent = "Shared Store Access";
        if (setNameBtn) setNameBtn.textContent = "Set Name";
      }
    }

    window.toggleManagerNameEditor = function (show) {
      const form = document.getElementById("manager-name-form");
      const btn = document.getElementById("set-name-btn");
      const input = document.getElementById("manager-name-input");
      if (!form || !btn || !input) return;

      if (show) {
        input.value = state.managerName || "";
        btn.classList.add("hidden");
        form.classList.remove("hidden");
        setTimeout(() => input.focus(), 20);
      } else {
        form.classList.add("hidden");
        btn.classList.remove("hidden");
      }
    };

    window.saveManagerName = function (event) {
      event.preventDefault();
      const input = document.getElementById("manager-name-input");
      const cleaned = (input?.value || "").replace(/\s+/g, " ").trim();
      state.managerName = cleaned;
      toggleManagerNameEditor(false);
      updateAuthUI(state.user);

      if (cleaned) {
        showToast(`Edits will be labeled as "${cleaned}"`, "success");
      } else {
        showToast("Cleared manager name — using Shared Store Access", "info");
      }
    };

    // 6. AUTOMATIC ANONYMOUS AUTHENTICATION (NO GOOGLE ACCOUNT NEEDED)
    async function initAuthAndRealtimeSync() {
      setSyncStatus("syncing", "Connecting to Cloud...");

      // Pre-populate local memory with 73 employees immediately so first paint is instant
      if (state.roster.length === 0) {
        state.roster = INITIAL_ROSTER_2027.map((name) => ({ name, role: "", posId: "" }));
        sortRosterAlphabetically();
        state.roster.forEach((emp) => ensureRecordForEmployee(emp.name));
        renderSidebarRoster();
        renderDashboard();
      }

      // Sign in automatically before any Firestore queries (Rule 3)
      try {
        if (typeof __initial_auth_token !== "undefined" && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error("Automatic session auth error:", err);
        setSyncStatus("error", "Cloud Connection Issue");
        return;
      }

      onAuthStateChanged(auth, async (user) => {
        if (!user) return;
        state.user = user;
        updateAuthUI(user);
        await attachRealtimeStoreListener(user);
      });
    }

    // 7. FIRESTORE REAL-TIME LISTENER & 2027 SEEDING
    async function attachRealtimeStoreListener(user) {
      if (!user) return;

      if (state.unsubscribeStore) {
        state.unsubscribeStore();
        state.unsubscribeStore = null;
      }

      setSyncStatus("syncing", "Syncing Store 105 (2027)...");

      // Ensure 2027 document exists; seed with the exact 73 preloaded team members if new
      try {
        const initialSnap = await getDoc(storeDocRef);
        if (!initialSnap.exists()) {
          const seedRoster = INITIAL_ROSTER_2027
            .map((name) => ({ name, role: "", posId: "" }))
            .sort((a, b) => a.name.localeCompare(b.name, undefined, { sensitivity: "base" }));

          const seedRecords = {};
          seedRoster.forEach((emp) => {
            seedRecords[emp.name] = { days: {}, monthNotes: {} };
          });

          await setDoc(storeDocRef, {
            store: "The Smith — Penn Quarter (105)",
            year: 2027,
            roster: seedRoster,
            records: seedRecords,
            updatedAt: serverTimestamp(),
            updatedBy: getCurrentEditorLabel()
          });
        }
      } catch (seedErr) {
        console.error("Error checking/seeding 2027 store document:", seedErr);
      }

      // Subscribe to real-time updates across all devices
      state.unsubscribeStore = onSnapshot(
        storeDocRef,
        (docSnap) => {
          if (!docSnap.exists()) return;
          const data = docSnap.data();

          // Preserve currently selected employee by name across remote updates
          const prevSelectedName = state.roster[state.selectedEmployeeIdx]?.name || null;

          if (Array.isArray(data.roster)) {
            state.roster = data.roster
              .map((item) =>
                typeof item === "string"
                  ? { name: item.trim(), role: "", posId: "" }
                  : {
                      name: String(item.name || "").trim(),
                      role: String(item.role || "").trim(),
                      posId: String(item.posId || "").trim()
                    }
              )
              .filter((e) => e.name.length > 0);
          }

          sortRosterAlphabetically();

          const incomingRecords = data.records && typeof data.records === "object" ? data.records : {};
          state.records = {};
          state.roster.forEach((emp) => {
            const rec = incomingRecords[emp.name] || {};
            state.records[emp.name] = {
              days: rec.days && typeof rec.days === "object" ? rec.days : {},
              monthNotes: rec.monthNotes && typeof rec.monthNotes === "object" ? rec.monthNotes : {}
            };
          });

          // Restore selected index if employee still exists
          if (prevSelectedName) {
            const foundIdx = state.roster.findIndex((e) => e.name === prevSelectedName);
            if (foundIdx !== -1) {
              state.selectedEmployeeIdx = foundIdx;
            } else if (state.selectedEmployeeIdx >= state.roster.length) {
              state.selectedEmployeeIdx = Math.max(0, state.roster.length - 1);
            }
          }

          // Update sync status pill & last updated by audit line
          const syncTime = data.updatedAt?.toDate ? data.updatedAt.toDate() : new Date();
          const timeFormatted = syncTime.toLocaleTimeString("en-US", {
            hour: "numeric",
            minute: "2-digit",
            second: "2-digit"
          });
          setSyncStatus("synced", `Live Cloud Sync • Synced ${timeFormatted}`);

          const updatedByEl = document.getElementById("last-updated-by-label");
          if (updatedByEl) {
            const byWho = data.updatedBy ? ` by ${data.updatedBy}` : "";
            updatedByEl.textContent = `• Last synced ${timeFormatted}${byWho}`;
          }

          // Re-render active UI
          renderSidebarRoster();
          if (state.view === "dashboard") {
            renderDashboard();
          } else {
            if (state.roster.length === 0) {
              switchView("dashboard");
            } else {
              const currentEmp = state.roster[state.selectedEmployeeIdx];
              document.getElementById("topbar-page-title").textContent = `${currentEmp.name} — 2027 Sheet`;
              renderIndividualSheet();
            }
          }
        },
        (err) => {
          console.error("Firestore onSnapshot error:", err);
          setSyncStatus("error", "Offline / Sync Interrupted");
          showToast("Real-time connection interrupted. Retrying...", "error");
        }
      );
    }

    // 8. ROSTER HELPERS
    function sortRosterAlphabetically() {
      state.roster.sort((a, b) => a.name.localeCompare(b.name, undefined, { sensitivity: "base" }));
    }

    function ensureRecordForEmployee(name) {
      if (!state.records[name]) {
        state.records[name] = { days: {}, monthNotes: {} };
      } else {
        if (!state.records[name].days) state.records[name].days = {};
        if (!state.records[name].monthNotes) state.records[name].monthNotes = {};
      }
    }

    // Safely build a Firestore FieldPath instance for employee names containing dots or slashes
    function buildRecordFieldPath(empName, subSection, leafKey = null) {
      const segments = ["records", empName, subSection];
      if (leafKey !== null) segments.push(leafKey);
      return new FieldPath(...segments);
    }

    // 9. ANALYTICS & STANDING COMPUTATIONS
    function getEmployeeMetrics(empName) {
      const rec = state.records[empName] || { days: {}, monthNotes: {} };
      let late = 0, co = 0, ncns = 0;

      Object.values(rec.days).forEach((entry) => {
        if (!entry || !entry.code) return;
        if (entry.code === "L") late++;
        else if (entry.code === "CO") co++;
        else if (entry.code === "NCNS") ncns++;
      });

      const total = late + co + ncns;
      const points = Number((late * 0.5 + co * 1.0 + ncns * 3.0).toFixed(1));

      let standingKey = "perfect";
      let standingRank = 0;
      let standingLabel = "Perfect Attendance";
      let badgeHtml = `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200"><span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>Perfect Attendance</span>`;

      if (ncns > 0) {
        standingKey = "ncns";
        standingRank = 3;
        standingLabel = "Action Required";
        badgeHtml = `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-rose-50 text-rose-700 border border-rose-200"><span class="w-1.5 h-1.5 rounded-full bg-rose-600"></span>Action Required (NCNS)</span>`;
      } else if (total >= 5) {
        standingKey = "review";
        standingRank = 2;
        standingLabel = "Review Needed";
        badgeHtml = `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-amber-50 text-amber-800 border border-amber-200"><span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>Review Needed (5+)</span>`;
      } else if (total >= 1) {
        standingKey = "good";
        standingRank = 1;
        standingLabel = "Good Standing";
        badgeHtml = `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold bg-sky-50 text-sky-700 border border-sky-200"><span class="w-1.5 h-1.5 rounded-full bg-sky-500"></span>Good Standing</span>`;
      }

      return { late, co, ncns, total, points, standingKey, standingRank, standingLabel, badgeHtml };
    }

    function getGlobalAnalytics() {
      let totalLate = 0, totalCO = 0, totalNCNS = 0, perfectCount = 0;
      const monthlyL = Array(12).fill(0);
      const monthlyCO = Array(12).fill(0);
      const monthlyNCNS = Array(12).fill(0);

      state.roster.forEach((emp) => {
        const m = getEmployeeMetrics(emp.name);
        totalLate += m.late;
        totalCO += m.co;
        totalNCNS += m.ncns;
        if (m.total === 0) perfectCount++;

        const daysObj = state.records[emp.name]?.days || {};
        Object.entries(daysObj).forEach(([key, val]) => {
          if (!val || !val.code) return;
          const mIdx = parseInt(key.split("-")[0], 10);
          if (mIdx >= 0 && mIdx < 12) {
            if (val.code === "L") monthlyL[mIdx]++;
            else if (val.code === "CO") monthlyCO[mIdx]++;
            else if (val.code === "NCNS") monthlyNCNS[mIdx]++;
          }
        });
      });

      const rosterCount = state.roster.length;
      const totalIncidents = totalLate + totalCO + totalNCNS;
      const perfectPct = rosterCount > 0 ? Math.round((perfectCount / rosterCount) * 100) : 100;

      return {
        rosterCount,
        totalLate,
        totalCO,
        totalNCNS,
        totalIncidents,
        perfectCount,
        perfectPct,
        monthlyL,
        monthlyCO,
        monthlyNCNS
      };
    }

    // 10. VIEW NAVIGATION & MOBILE SIDEBAR
    window.toggleMobileSidebar = function () {
      const sb = document.getElementById("app-sidebar");
      const bd = document.getElementById("mobile-sidebar-backdrop");
      const isClosed = sb.classList.contains("-translate-x-full");
      if (isClosed) {
        sb.classList.remove("-translate-x-full");
        bd.classList.remove("hidden");
      } else {
        sb.classList.add("-translate-x-full");
        bd.classList.add("hidden");
      }
    };

    window.closeMobileSidebarOnSelect = function () {
      const sb = document.getElementById("app-sidebar");
      const bd = document.getElementById("mobile-sidebar-backdrop");
      if (!sb.classList.contains("-translate-x-full")) {
        sb.classList.add("-translate-x-full");
        bd.classList.add("hidden");
      }
    };

    window.switchView = function (targetView) {
      state.view = targetView;
      closeCellPopover();

      const dashSec = document.getElementById("view-dashboard");
      const indSec = document.getElementById("view-individual");
      const sbDashBtn = document.getElementById("sidebar-btn-dashboard");
      const topTitle = document.getElementById("topbar-page-title");

      if (targetView === "dashboard") {
        dashSec.classList.remove("hidden");
        indSec.classList.add("hidden");
        sbDashBtn.className = "mt-4 w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold tracking-wide transition-all cursor-pointer bg-brass-500 text-obsidian-950 shadow-sm";
        topTitle.textContent = "2027 Executive Attendance Summary";
        document.getElementById("print-subtitle").textContent = `2027 Executive Attendance Summary — All ${state.roster.length} Team Members`;
        renderDashboard();
      } else {
        if (state.roster.length === 0) {
          switchView("dashboard");
          return;
        }
        if (state.selectedEmployeeIdx >= state.roster.length) {
          state.selectedEmployeeIdx = 0;
        }
        dashSec.classList.add("hidden");
        indSec.classList.remove("hidden");
        sbDashBtn.className = "mt-4 w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl text-xs font-bold tracking-wide transition-all cursor-pointer bg-obsidian-800 hover:bg-obsidian-700 text-slate-200 border border-obsidian-700";

        const emp = state.roster[state.selectedEmployeeIdx];
        topTitle.textContent = `${emp.name} — 2027 Sheet`;
        document.getElementById("print-subtitle").textContent = `2027 Individual Attendance Record — ${emp.name}${emp.role ? ` (${emp.role})` : ""}`;
        renderIndividualSheet();
      }

      renderSidebarRoster();
    };

    window.openEmployeeSheet = function (idx) {
      state.selectedEmployeeIdx = idx;
      switchView("individual");
      closeMobileSidebarOnSelect();
      window.scrollTo({ top: 0, behavior: "smooth" });
    };

    window.selectEmployeeByIndex = function (idx) {
      state.selectedEmployeeIdx = idx;
      const emp = state.roster[idx];
      document.getElementById("topbar-page-title").textContent = `${emp.name} — 2027 Sheet`;
      document.getElementById("print-subtitle").textContent = `2027 Individual Attendance Record — ${emp.name}${emp.role ? ` (${emp.role})` : ""}`;
      renderIndividualSheet();
      renderSidebarRoster();
    };

    window.navigateEmployee = function (delta) {
      const len = state.roster.length;
      if (len === 0) return;
      state.selectedEmployeeIdx = (state.selectedEmployeeIdx + delta + len) % len;
      selectEmployeeByIndex(state.selectedEmployeeIdx);
    };

    // 11. RENDER LEFT SIDEBAR ROSTER
    window.renderSidebarRoster = function () {
      const container = document.getElementById("sidebar-roster-list");
      const countBadge = document.getElementById("sidebar-roster-count-badge");
      if (countBadge) countBadge.textContent = String(state.roster.length);

      const query = (document.getElementById("sidebar-search-input")?.value || "").trim().toLowerCase();

      const filtered = state.roster
        .map((emp, idx) => ({ emp, idx }))
        .filter(({ emp }) => {
          if (!query) return true;
          return (
            emp.name.toLowerCase().includes(query) ||
            emp.role.toLowerCase().includes(query) ||
            emp.posId.toLowerCase().includes(query)
          );
        });

      if (filtered.length === 0) {
        container.innerHTML = `<div class="p-6 text-center text-xs text-slate-400">No team members match "${escapeHtml(query)}"</div>`;
        return;
      }

      container.innerHTML = filtered.map(({ emp, idx }) => {
        const m = getEmployeeMetrics(emp.name);
        const isActive = state.view === "individual" && state.selectedEmployeeIdx === idx;

        let pillClass = "bg-slate-700 text-slate-300";
        if (m.standingKey === "ncns") pillClass = "bg-rose-600 text-white";
        else if (m.standingKey === "review") pillClass = "bg-amber-500 text-obsidian-950";
        else if (m.standingKey === "good") pillClass = "bg-sky-500 text-obsidian-950";

        const subtitleParts = [];
        if (emp.role) subtitleParts.push(emp.role);
        if (emp.posId) subtitleParts.push(`#${emp.posId}`);
        const subtitle = subtitleParts.join(" • ");

        return `
          <button
            onclick="openEmployeeSheet(${idx})"
            class="w-full text-left px-4 py-2.5 flex items-center justify-between gap-2.5 transition cursor-pointer ${
              isActive
                ? "bg-obsidian-800 border-l-4 border-brass-500 text-white"
                : "hover:bg-obsidian-800/60 text-slate-300"
            }"
          >
            <div class="flex items-start gap-2.5 min-w-0">
              <span class="text-[11px] font-mono text-slate-500 mt-0.5 w-5 shrink-0">${String(idx + 1).padStart(2, "0")}</span>
              <div class="min-w-0">
                <div class="truncate text-xs ${isActive ? "font-bold text-brass-400" : "font-medium text-slate-100"}">
                  ${escapeHtml(emp.name)}
                </div>
                ${subtitle ? `<div class="truncate text-[10px] text-slate-400 mt-0.5">${escapeHtml(subtitle)}</div>` : ""}
              </div>
            </div>
            <div class="shrink-0">
              ${m.total > 0
                ? `<span class="inline-flex items-center justify-center min-w-[22px] px-1.5 py-0.5 rounded-full text-[10px] font-extrabold ${pillClass}" title="${m.total} incident(s) — ${m.standingLabel}">${m.total}</span>`
                : `<span class="w-2 h-2 rounded-full bg-emerald-500/70 inline-block" title="Perfect Attendance"></span>`}
            </div>
          </button>
        `;
      }).join("");
    };

    // 12. RENDER VIEW A: EXECUTIVE SUMMARY DASHBOARD
    function renderDashboard() {
      renderDashboardKPIs();
      renderMonthlySVGChart();
      renderStandingFilterPills();
      renderDashboardTable();
    }

    function renderDashboardKPIs() {
      const stats = getGlobalAnalytics();
      const kpis = [
        {
          label: "Total Late (L)",
          value: stats.totalLate,
          sub: `${(stats.totalLate * 0.5).toFixed(1)} points accrued`,
          accent: "border-amber-500",
          valClass: "text-amber-600"
        },
        {
          label: "Total Called Out (CO)",
          value: stats.totalCO,
          sub: `${stats.totalCO.toFixed(1)} points accrued`,
          accent: "border-blue-600",
          valClass: "text-blue-600"
        },
        {
          label: "Total NCNS",
          value: stats.totalNCNS,
          sub: `${(stats.totalNCNS * 3.0).toFixed(1)} points accrued`,
          accent: "border-rose-600",
          valClass: "text-rose-600"
        },
        {
          label: "Total Team Incidents",
          value: stats.totalIncidents,
          sub: "2027 YTD Combined",
          accent: "border-brass-500",
          valClass: "text-obsidian-900"
        },
        {
          label: "Perfect Attendance",
          value: `${stats.perfectCount} / ${stats.rosterCount}`,
          sub: `${stats.perfectPct}% of active roster`,
          accent: "border-emerald-500",
          valClass: "text-emerald-600"
        }
      ];

      document.getElementById("dashboard-kpi-grid").innerHTML = kpis.map((k) => `
        <div class="bg-white rounded-2xl border border-cardborder border-t-4 ${k.accent} shadow-executive p-4 print-shadow-none">
          <div class="text-[11px] font-bold uppercase tracking-wider text-slate-500">${k.label}</div>
          <div class="font-serif font-extrabold text-2xl sm:text-3xl mt-1 ${k.valClass}">${k.value}</div>
          <div class="text-[11px] text-slate-400 mt-1 font-medium">${k.sub}</div>
        </div>
      `).join("");
    }

    function renderMonthlySVGChart() {
      const stats = getGlobalAnalytics();
      const wrapper = document.getElementById("svg-chart-wrapper");
      if (!wrapper) return;

      const totals = MONTHS_2027.map((_, i) => stats.monthlyL[i] + stats.monthlyCO[i] + stats.monthlyNCNS[i]);
      const rawMax = Math.max(...totals, 4);
      const yMax = Math.ceil(rawMax / 2) * 2;

      const svgW = 960;
      const svgH = 220;
      const padL = 36;
      const padR = 16;
      const padT = 18;
      const padB = 30;
      const chartW = svgW - padL - padR;
      const chartH = svgH - padT - padB;
      const colStep = chartW / 12;
      const barW = 34;

      let gridSvg = "";
      for (let step = 0; step <= 4; step++) {
        const val = Math.round((yMax / 4) * step);
        const y = padT + chartH - (chartH * (val / yMax));
        gridSvg += `
          <line x1="${padL}" y1="${y}" x2="${svgW - padR}" y2="${y}" stroke="#E2E8F0" stroke-dasharray="${step === 0 ? "0" : "4 4"}" stroke-width="1" />
          <text x="${padL - 8}" y="${y + 4}" text-anchor="end" fill="#64748B" font-size="11" font-family="Inter, sans-serif">${val}</text>
        `;
      }

      let barsSvg = "";
      MONTHS_2027.forEach((m, i) => {
        const lCount = stats.monthlyL[i];
        const coCount = stats.monthlyCO[i];
        const ncnsCount = stats.monthlyNCNS[i];
        const tot = lCount + coCount + ncnsCount;

        const cx = padL + i * colStep + colStep / 2;
        const x = cx - barW / 2;

        const hL = (lCount / yMax) * chartH;
        const hCO = (coCount / yMax) * chartH;
        const hNCNS = (ncnsCount / yMax) * chartH;

        const yL = padT + chartH - hL;
        const yCO = yL - hCO;
        const yNCNS = yCO - hNCNS;

        barsSvg += `
          <g class="group cursor-pointer" onmouseenter="showChartTooltip(event, ${i})" onmouseleave="hideChartTooltip()">
            <rect x="${cx - colStep / 2 + 4}" y="${padT}" width="${colStep - 8}" height="${chartH}" rx="6" fill="#F8F1E3" opacity="0" class="group-hover:opacity-80 transition-opacity" />
            ${lCount > 0 ? `<rect x="${x}" y="${yL}" width="${barW}" height="${hL}" fill="#F59E0B" rx="2" />` : ""}
            ${coCount > 0 ? `<rect x="${x}" y="${yCO}" width="${barW}" height="${hCO}" fill="#2563EB" rx="2" />` : ""}
            ${ncnsCount > 0 ? `<rect x="${x}" y="${yNCNS}" width="${barW}" height="${hNCNS}" fill="#E11D48" rx="2" />` : ""}
            ${tot > 0 ? `<text x="${cx}" y="${yNCNS - 6}" text-anchor="middle" fill="#141923" font-size="11" font-weight="700" font-family="Inter, sans-serif">${tot}</text>` : ""}
            <text x="${cx}" y="${svgH - 8}" text-anchor="middle" fill="#475569" font-size="11" font-weight="600" font-family="Inter, sans-serif">${m.short}</text>
          </g>
        `;
      });

      wrapper.innerHTML = `
        <svg viewBox="0 0 ${svgW} ${svgH}" class="w-full h-48 sm:h-56 overflow-visible select-none">
          ${gridSvg}
          ${barsSvg}
        </svg>
        <div id="svg-chart-tooltip" class="hidden pointer-events-none absolute z-30 bg-obsidian-900 text-white text-xs rounded-xl px-3.5 py-2.5 shadow-popover border border-brass-500/40 min-w-[165px]"></div>
      `;
    }

    window.showChartTooltip = function (event, monthIdx) {
      const stats = getGlobalAnalytics();
      const tooltip = document.getElementById("svg-chart-tooltip");
      const wrapper = document.getElementById("svg-chart-wrapper");
      if (!tooltip || !wrapper) return;

      const mName = MONTHS_2027[monthIdx].name;
      const l = stats.monthlyL[monthIdx];
      const co = stats.monthlyCO[monthIdx];
      const ncns = stats.monthlyNCNS[monthIdx];
      const tot = l + co + ncns;

      tooltip.innerHTML = `
        <div class="font-serif font-bold text-brass-400 text-sm mb-1">${mName} 2027</div>
        <div class="space-y-0.5 text-[11px]">
          <div class="flex justify-between gap-4"><span class="text-amber-300">Late (L):</span><span class="font-bold">${l}</span></div>
          <div class="flex justify-between gap-4"><span class="text-blue-300">Called Out (CO):</span><span class="font-bold">${co}</span></div>
          <div class="flex justify-between gap-4"><span class="text-rose-300">NCNS:</span><span class="font-bold">${ncns}</span></div>
          <div class="pt-1 mt-1 border-t border-obsidian-700 flex justify-between gap-4 font-bold text-white">
            <span>Total Incidents:</span><span>${tot}</span>
          </div>
        </div>
      `;

      tooltip.classList.remove("hidden");
      const wrapRect = wrapper.getBoundingClientRect();
      let left = event.clientX - wrapRect.left + 12;
      let top = event.clientY - wrapRect.top - 24;
      if (left + 175 > wrapRect.width) left = Math.max(8, event.clientX - wrapRect.left - 180);
      if (top < 0) top = 8;

      tooltip.style.left = `${left}px`;
      tooltip.style.top = `${top}px`;
    };

    window.hideChartTooltip = function () {
      const tooltip = document.getElementById("svg-chart-tooltip");
      if (tooltip) tooltip.classList.add("hidden");
    };

    function renderStandingFilterPills() {
      const counts = { all: state.roster.length, perfect: 0, good: 0, review: 0, ncns: 0 };
      state.roster.forEach((emp) => {
        const m = getEmployeeMetrics(emp.name);
        counts[m.standingKey]++;
      });

      const pills = [
        { key: "all", label: `All Team Members (${counts.all})` },
        { key: "perfect", label: `Perfect Attendance (${counts.perfect})` },
        { key: "good", label: `Good Standing (${counts.good})` },
        { key: "review", label: `Review Needed (${counts.review})` },
        { key: "ncns", label: `Action Required (${counts.ncns})` }
      ];

      document.getElementById("standing-filter-pills").innerHTML = pills.map((p) => {
        const active = state.standingFilter === p.key;
        return `
          <button
            onclick="setStandingFilter('${p.key}')"
            class="px-3 py-1.5 rounded-full text-xs font-semibold transition cursor-pointer ${
              active
                ? "bg-obsidian-900 text-brass-400 shadow-xs"
                : "bg-alabaster text-slate-600 border border-cardborder hover:bg-slate-200/70"
            }"
          >
            ${p.label}
          </button>
        `;
      }).join("");
    }

    window.setStandingFilter = function (key) {
      state.standingFilter = key;
      renderStandingFilterPills();
      renderDashboardTable();
    };

    window.setSort = function (column) {
      if (state.sortBy === column) {
        state.sortDir = state.sortDir === "asc" ? "desc" : "asc";
      } else {
        state.sortBy = column;
        state.sortDir = column === "name" || column === "role" ? "asc" : "desc";
      }
      renderDashboardTable();
    };

    window.renderDashboardTable = function () {
      const searchQ = (document.getElementById("table-search-input")?.value || "").trim().toLowerCase();

      ["name", "role", "late", "co", "ncns", "total", "standing"].forEach((col) => {
        const el = document.getElementById(`sort-ind-${col}`);
        if (el) {
          el.textContent = state.sortBy === col ? (state.sortDir === "asc" ? "↑" : "↓") : "";
        }
      });

      let rows = state.roster.map((emp, idx) => ({
        emp,
        idx,
        metrics: getEmployeeMetrics(emp.name)
      }));

      if (state.standingFilter !== "all") {
        rows = rows.filter((r) => r.metrics.standingKey === state.standingFilter);
      }

      if (searchQ) {
        rows = rows.filter((r) =>
          r.emp.name.toLowerCase().includes(searchQ) ||
          r.emp.role.toLowerCase().includes(searchQ) ||
          r.emp.posId.toLowerCase().includes(searchQ)
        );
      }

      rows.sort((a, b) => {
        let cmp = 0;
        if (state.sortBy === "name") {
          cmp = a.emp.name.localeCompare(b.emp.name);
        } else if (state.sortBy === "role") {
          cmp = (a.emp.role || "zzz").localeCompare(b.emp.role || "zzz");
          if (cmp === 0) cmp = a.emp.name.localeCompare(b.emp.name);
        } else if (state.sortBy === "standing") {
          cmp = a.metrics.standingRank - b.metrics.standingRank;
          if (cmp === 0) cmp = a.emp.name.localeCompare(b.emp.name);
        } else {
          cmp = a.metrics[state.sortBy] - b.metrics[state.sortBy];
          if (cmp === 0) cmp = a.emp.name.localeCompare(b.emp.name);
        }
        return state.sortDir === "asc" ? cmp : -cmp;
      });

      const tbody = document.getElementById("dashboard-table-body");
      if (rows.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="8" class="py-10 text-center text-sm text-slate-400">
              No team members match the current filter criteria.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = rows.map(({ emp, idx, metrics }) => `
        <tr onclick="openEmployeeSheet(${idx})" class="hover:bg-brass-50/60 transition cursor-pointer group">
          <td class="py-3 px-4 text-center font-mono text-xs text-slate-400">${idx + 1}</td>
          <td class="py-3 px-4">
            <div class="flex items-center gap-2">
              <span class="font-semibold text-obsidian-900 group-hover:text-brass-600 transition">${escapeHtml(emp.name)}</span>
              ${emp.posId ? `<span class="text-[10px] font-mono px-1.5 py-0.5 rounded bg-slate-100 text-slate-500">#${escapeHtml(emp.posId)}</span>` : ""}
            </div>
          </td>
          <td class="py-3 px-3 text-xs text-slate-500">
            ${emp.role ? `<span class="px-2 py-0.5 rounded-md bg-alabaster border border-cardborder font-medium text-slate-700">${escapeHtml(emp.role)}</span>` : `<span class="text-slate-300">&mdash;</span>`}
          </td>
          <td class="py-3 px-3 text-center">
            ${metrics.late > 0
              ? `<span class="inline-block min-w-[26px] px-2 py-0.5 rounded-md bg-amber-100 text-amber-800 font-bold text-xs">${metrics.late}</span>`
              : `<span class="text-slate-300">0</span>`}
          </td>
          <td class="py-3 px-3 text-center">
            ${metrics.co > 0
              ? `<span class="inline-block min-w-[26px] px-2 py-0.5 rounded-md bg-blue-100 text-blue-800 font-bold text-xs">${metrics.co}</span>`
              : `<span class="text-slate-300">0</span>`}
          </td>
          <td class="py-3 px-3 text-center">
            ${metrics.ncns > 0
              ? `<span class="inline-block min-w-[26px] px-2 py-0.5 rounded-md bg-rose-100 text-rose-800 font-bold text-xs">${metrics.ncns}</span>`
              : `<span class="text-slate-300">0</span>`}
          </td>
          <td class="py-3 px-3 text-center font-bold text-obsidian-900">${metrics.total}</td>
          <td class="py-3 px-4">${metrics.badgeHtml}</td>
        </tr>
      `).join("");
    };

    // 13. RENDER VIEW B: INDIVIDUAL EMPLOYEE 12-MONTH × 31-DAY MATRIX
    function renderIndividualSheet() {
      const idx = state.selectedEmployeeIdx;
      const emp = state.roster[idx];
      if (!emp) return;

      ensureRecordForEmployee(emp.name);
      const empRec = state.records[emp.name];
      const metrics = getEmployeeMetrics(emp.name);

      const selectEl = document.getElementById("employee-select-dropdown");
      selectEl.innerHTML = state.roster.map((item, i) => `
        <option value="${i}" ${i === idx ? "selected" : ""}>${i + 1}. ${escapeHtml(item.name)}</option>
      `).join("");

      const metaBadges = [];
      if (emp.role) {
        metaBadges.push(`<span class="px-2.5 py-1 rounded-lg bg-brass-50 text-brass-700 border border-brass-200 text-xs font-semibold">${escapeHtml(emp.role)}</span>`);
      }
      if (emp.posId) {
        metaBadges.push(`<span class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600 font-mono text-xs font-semibold">POS #${escapeHtml(emp.posId)}</span>`);
      }
      metaBadges.push(`<span class="text-xs text-slate-400 font-medium">${idx + 1} of ${state.roster.length}</span>`);
      document.getElementById("ind-meta-badges").innerHTML = metaBadges.join("");

      document.getElementById("individual-kpi-strip").innerHTML = `
        <div class="p-3 rounded-xl bg-alabaster border border-cardborder">
          <div class="text-[10px] font-bold uppercase tracking-wider text-slate-500">Late (L)</div>
          <div class="font-serif font-extrabold text-xl text-amber-600 mt-0.5">${metrics.late}</div>
        </div>
        <div class="p-3 rounded-xl bg-alabaster border border-cardborder">
          <div class="text-[10px] font-bold uppercase tracking-wider text-slate-500">Called Out (CO)</div>
          <div class="font-serif font-extrabold text-xl text-blue-600 mt-0.5">${metrics.co}</div>
        </div>
        <div class="p-3 rounded-xl bg-alabaster border border-cardborder">
          <div class="text-[10px] font-bold uppercase tracking-wider text-slate-500">No Call / No Show</div>
          <div class="font-serif font-extrabold text-xl text-rose-600 mt-0.5">${metrics.ncns}</div>
        </div>
        <div class="p-3 rounded-xl bg-alabaster border border-cardborder">
          <div class="text-[10px] font-bold uppercase tracking-wider text-slate-500">Annual Total</div>
          <div class="font-serif font-extrabold text-xl text-obsidian-900 mt-0.5">${metrics.total} <span class="text-xs font-sans font-semibold text-slate-400">(${metrics.points.toFixed(1)} pts)</span></div>
        </div>
        <div class="p-3 rounded-xl bg-alabaster border border-cardborder flex flex-col justify-center">
          <div class="text-[10px] font-bold uppercase tracking-wider text-slate-500 mb-1">2027 Standing</div>
          <div>${metrics.badgeHtml}</div>
        </div>
      `;

      let dayHeaders = "";
      for (let d = 1; d <= 31; d++) {
        dayHeaders += `<th class="py-2.5 px-1 text-center font-mono text-[11px] font-semibold text-slate-300 border-l border-obsidian-800 min-w-[29px]">${d}</th>`;
      }

      let html = `
        <thead>
          <tr class="bg-obsidian-900 text-white text-[11px] uppercase tracking-wider">
            <th class="sticky-col-left bg-obsidian-900 py-3 px-3.5 text-left font-bold min-w-[105px] border-r border-obsidian-700">Month</th>
            ${dayHeaders}
            <th class="py-3 px-2 text-center font-bold bg-obsidian-800 border-l border-obsidian-700 min-w-[40px]" title="Late">L</th>
            <th class="py-3 px-2 text-center font-bold bg-obsidian-800 border-l border-obsidian-700 min-w-[40px]" title="Called Out">CO</th>
            <th class="py-3 px-2 text-center font-bold bg-obsidian-800 border-l border-obsidian-700 min-w-[48px]" title="No Call No Show">NCNS</th>
            <th class="py-3 px-2 text-center font-bold bg-obsidian-800 border-l border-obsidian-700 min-w-[44px]" title="Row Total">Tot</th>
            <th class="py-3 px-3 text-left font-bold bg-obsidian-800 border-l border-obsidian-700 min-w-[210px]">Monthly Manager Notes</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-slate-200">
      `;

      let sumL = 0, sumCO = 0, sumNCNS = 0, sumTot = 0;

      MONTHS_2027.forEach((m) => {
        let mL = 0, mCO = 0, mNCNS = 0;
        let dayCells = "";

        for (let d = 1; d <= 31; d++) {
          if (d > m.days) {
            dayCells += `<td class="invalid-date-cell border-l border-slate-200/80 h-9"></td>`;
          } else {
            const key = `${m.index}-${d}`;
            const cellData = empRec.days[key];
            const code = cellData?.code || "";
            const note = cellData?.note || "";

            if (code === "L") mL++;
            else if (code === "CO") mCO++;
            else if (code === "NCNS") mNCNS++;

            let cellStyle = "bg-white hover:bg-brass-50 text-slate-400";
            let badgeText = "";
            if (code === "L") {
              cellStyle = "bg-amber-100 hover:bg-amber-200/80 text-amber-900 font-extrabold";
              badgeText = "L";
            } else if (code === "CO") {
              cellStyle = "bg-blue-100 hover:bg-blue-200/80 text-blue-900 font-extrabold";
              badgeText = "CO";
            } else if (code === "NCNS") {
              cellStyle = "bg-rose-100 hover:bg-rose-200/80 text-rose-900 font-extrabold";
              badgeText = "NC";
            }

            const titleAttr = `${m.name} ${d}, 2027${code ? ` — ${code}` : ""}${note ? ` | Note: ${note}` : ""}`;

            dayCells += `
              <td
                onclick="openCellPopover(event, ${m.index}, ${d})"
                title="${escapeHtml(titleAttr)}"
                class="relative border-l border-slate-200/80 h-9 text-center cursor-pointer select-none transition-colors ${cellStyle}"
              >
                <span class="text-[10px] tracking-tighter">${badgeText}</span>
                ${note ? `<span class="absolute top-0.5 right-0.5 w-1.5 h-1.5 rounded-full bg-obsidian-900"></span>` : ""}
              </td>
            `;
          }
        }

        const mTot = mL + mCO + mNCNS;
        sumL += mL;
        sumCO += mCO;
        sumNCNS += mNCNS;
        sumTot += mTot;

        const mNote = empRec.monthNotes[String(m.index)] || "";

        html += `
          <tr class="group hover:bg-slate-50/50">
            <td class="sticky-col-left bg-white group-hover:bg-slate-50 py-2 px-3.5 font-serif font-bold text-obsidian-900 border-r border-slate-200">
              ${m.name}
            </td>
            ${dayCells}
            <td class="py-2 px-2 text-center font-semibold border-l border-slate-200 ${mL > 0 ? "text-amber-700 bg-amber-50/40" : "text-slate-300"}">${mL}</td>
            <td class="py-2 px-2 text-center font-semibold border-l border-slate-200 ${mCO > 0 ? "text-blue-700 bg-blue-50/40" : "text-slate-300"}">${mCO}</td>
            <td class="py-2 px-2 text-center font-semibold border-l border-slate-200 ${mNCNS > 0 ? "text-rose-700 bg-rose-50/40" : "text-slate-300"}">${mNCNS}</td>
            <td class="py-2 px-2 text-center font-bold border-l border-slate-200 text-obsidian-900 bg-slate-50/60">${mTot}</td>
            <td class="py-1.5 px-2.5 border-l border-slate-200 bg-white">
              <input
                type="text"
                value="${escapeHtml(mNote)}"
                placeholder="Add ${m.short} note..."
                onchange="updateMonthNote(${m.index}, this.value)"
                class="w-full px-2 py-1 text-xs text-slate-700 bg-transparent hover:bg-alabaster focus:bg-white border border-transparent focus:border-brass-500 rounded-md focus:outline-none transition"
              />
            </td>
          </tr>
        `;
      });

      html += `
        </tbody>
        <tfoot>
          <tr class="bg-obsidian-900 text-white font-serif font-bold text-xs">
            <td class="sticky-col-left bg-obsidian-900 py-3 px-3.5 uppercase tracking-wider text-brass-400 border-r border-obsidian-700">Annual Total</td>
            <td colspan="31" class="py-3 px-4 text-right text-slate-400 font-sans font-normal text-[11px] border-l border-obsidian-800">
              2027 Full-Year Rollup &mdash; ${escapeHtml(emp.name)}
            </td>
            <td class="py-3 px-2 text-center text-amber-400 border-l border-obsidian-700 font-sans">${sumL}</td>
            <td class="py-3 px-2 text-center text-blue-400 border-l border-obsidian-700 font-sans">${sumCO}</td>
            <td class="py-3 px-2 text-center text-rose-400 border-l border-obsidian-700 font-sans">${sumNCNS}</td>
            <td class="py-3 px-2 text-center text-white border-l border-obsidian-700 font-sans">${sumTot}</td>
            <td class="py-3 px-3 text-brass-400 font-sans font-normal text-[11px] border-l border-obsidian-700">${metrics.points.toFixed(1)} Total Points</td>
          </tr>
        </tfoot>
      `;

      document.getElementById("individual-matrix-table").innerHTML = html;
    }

    // 14. ATOMIC FIRESTORE UPDATES FOR MULTI-USER CONCURRENCY
    window.updateMonthNote = async function (monthIdx, value) {
      if (!state.user) return;
      const emp = state.roster[state.selectedEmployeeIdx];
      if (!emp) return;

      const trimmed = value.trim();
      setSyncStatus("syncing", "Saving note to cloud...");

      try {
        await updateDoc(
          storeDocRef,
          buildRecordFieldPath(emp.name, "monthNotes", String(monthIdx)),
          trimmed ? trimmed : deleteField(),
          "updatedAt",
          serverTimestamp(),
          "updatedBy",
          getCurrentEditorLabel()
        );
        showToast(`Saved ${MONTHS_2027[monthIdx].name} note for ${emp.name}`, "success");
      } catch (err) {
        console.error("Failed to save month note:", err);
        setSyncStatus("error", "Sync Failed");
        showToast("Failed to save note to cloud. Check connection.", "error");
      }
    };

    // 15. ADD EMPLOYEE & REMOVE EMPLOYEE WORKFLOWS (SHARED CLOUD)
    window.openAddEmployeeModal = function () {
      const modal = document.getElementById("add-employee-modal");
      const nameInput = document.getElementById("new-emp-name");
      document.getElementById("new-emp-role").value = "";
      document.getElementById("new-emp-pos").value = "";
      document.getElementById("new-emp-open-immediately").checked = true;
      nameInput.value = "";
      clearAddEmployeeError();

      modal.classList.remove("hidden");
      setTimeout(() => nameInput.focus(), 40);
    };

    window.closeAddEmployeeModal = function () {
      document.getElementById("add-employee-modal").classList.add("hidden");
    };

    window.clearAddEmployeeError = function () {
      const errEl = document.getElementById("add-emp-error");
      if (errEl) {
        errEl.classList.add("hidden");
        errEl.textContent = "";
      }
    };

    window.submitAddEmployee = async function (event) {
      event.preventDefault();
      if (!state.user) {
        showToast("Connecting to cloud session, please try again...", "info");
        return;
      }

      const nameInput = document.getElementById("new-emp-name");
      const roleInput = document.getElementById("new-emp-role");
      const posInput = document.getElementById("new-emp-pos");
      const openImmediately = document.getElementById("new-emp-open-immediately").checked;
      const errEl = document.getElementById("add-emp-error");

      const cleanName = nameInput.value.replace(/\s+/g, " ").trim();
      const cleanRole = roleInput.value.replace(/\s+/g, " ").trim();
      const cleanPos = posInput.value.replace(/\s+/g, " ").trim();

      if (!cleanName) {
        errEl.textContent = "Please enter the employee's full name.";
        errEl.classList.remove("hidden");
        nameInput.focus();
        return;
      }

      const duplicate = state.roster.some(
        (emp) => emp.name.toLowerCase() === cleanName.toLowerCase()
      );
      if (duplicate) {
        errEl.textContent = `"${cleanName}" is already on the 2027 Penn Quarter roster.`;
        errEl.classList.remove("hidden");
        nameInput.focus();
        nameInput.select();
        return;
      }

      setSyncStatus("syncing", "Adding employee to cloud...");

      try {
        // Read latest roster array to avoid clobbering simultaneous roster additions
        const snap = await getDoc(storeDocRef);
        const latestRoster = snap.exists() && Array.isArray(snap.data().roster)
          ? [...snap.data().roster]
          : [...state.roster];

        if (latestRoster.some((e) => String(e.name || e).toLowerCase() === cleanName.toLowerCase())) {
          errEl.textContent = `"${cleanName}" was just added by another manager.`;
          errEl.classList.remove("hidden");
          return;
        }

        latestRoster.push({ name: cleanName, role: cleanRole, posId: cleanPos });
        latestRoster.sort((a, b) =>
          String(a.name || a).localeCompare(String(b.name || b), undefined, { sensitivity: "base" })
        );

        await updateDoc(
          storeDocRef,
          "roster",
          latestRoster,
          "records",
          {
            ...(snap.exists() && snap.data().records ? snap.data().records : state.records),
            [cleanName]: { days: {}, monthNotes: {} }
          },
          "updatedAt",
          serverTimestamp(),
          "updatedBy",
          getCurrentEditorLabel()
        );

        closeAddEmployeeModal();
        closeMobileSidebarOnSelect();

        if (openImmediately) {
          const newIdx = latestRoster.findIndex((e) => (e.name || e) === cleanName);
          if (newIdx !== -1) {
            state.selectedEmployeeIdx = newIdx;
            switchView("individual");
          }
        }

        showToast(`Added ${cleanName} to the shared 2027 roster`, "success");
      } catch (err) {
        console.error("Error adding employee:", err);
        setSyncStatus("error", "Sync Failed");
        showToast("Could not add employee. Please check your connection.", "error");
      }
    };

    window.openRemoveEmployeeModal = function () {
      const emp = state.roster[state.selectedEmployeeIdx];
      if (!emp) return;
      document.getElementById("remove-emp-target-name").textContent = emp.name;
      document.getElementById("remove-employee-modal").classList.remove("hidden");
    };

    window.closeRemoveEmployeeModal = function () {
      document.getElementById("remove-employee-modal").classList.add("hidden");
    };

    window.confirmRemoveEmployee = async function () {
      if (!state.user) return;
      const idx = state.selectedEmployeeIdx;
      const emp = state.roster[idx];
      if (!emp) return;

      const removedName = emp.name;
      setSyncStatus("syncing", "Removing employee...");

      try {
        const snap = await getDoc(storeDocRef);
        const latestRoster = snap.exists() && Array.isArray(snap.data().roster)
          ? snap.data().roster.filter((e) => String(e.name || e) !== removedName)
          : state.roster.filter((e) => e.name !== removedName);

        const latestRecords = snap.exists() && snap.data().records
          ? { ...snap.data().records }
          : { ...state.records };
        delete latestRecords[removedName];

        await updateDoc(storeDocRef, {
          roster: latestRoster,
          records: latestRecords,
          updatedAt: serverTimestamp(),
          updatedBy: getCurrentEditorLabel()
        });

        closeRemoveEmployeeModal();
        state.selectedEmployeeIdx = Math.max(0, Math.min(idx, latestRoster.length - 1));
        switchView("dashboard");
        showToast(`Removed ${removedName} from the shared roster`, "info");
      } catch (err) {
        console.error("Error removing employee:", err);
        setSyncStatus("error", "Sync Failed");
        showToast("Failed to remove employee. Please try again.", "error");
      }
    };

    // 16. CELL POPOVER LOGIC (ATOMIC FIELDPATH FIRESTORE WRITES)
    window.openCellPopover = function (event, monthIdx, day) {
      event.stopPropagation();
      const emp = state.roster[state.selectedEmployeeIdx];
      if (!emp) return;

      const key = `${monthIdx}-${day}`;
      const existing = state.records[emp.name]?.days?.[key] || { code: "", note: "" };

      state.activePopover = { empName: emp.name, monthIdx, day };

      document.getElementById("popover-date-label").textContent = `${MONTHS_2027[monthIdx].name} ${day}, 2027`;
      document.getElementById("popover-emp-label").textContent = emp.name;
      document.getElementById("popover-day-note").value = existing.note || "";

      const pop = document.getElementById("cell-popover");
      pop.classList.remove("hidden");

      const rect = event.currentTarget.getBoundingClientRect();
      const popWidth = 256;
      const popHeight = 290;

      let left = rect.left + rect.width / 2 - popWidth / 2;
      let top = rect.bottom + 8;

      if (left < 12) left = 12;
      if (left + popWidth > window.innerWidth - 12) left = window.innerWidth - popWidth - 12;
      if (top + popHeight > window.innerHeight - 12) {
        top = Math.max(12, rect.top - popHeight - 8);
      }

      pop.style.left = `${left}px`;
      pop.style.top = `${top}px`;
    };

    window.closeCellPopover = function () {
      const pop = document.getElementById("cell-popover");
      if (pop) pop.classList.add("hidden");
      state.activePopover = null;
    };

    window.applyCellCode = async function (code) {
      if (!state.activePopover || !state.user) return;
      const { empName, monthIdx, day } = state.activePopover;
      const key = `${monthIdx}-${day}`;
      const noteVal = document.getElementById("popover-day-note").value.trim();

      closeCellPopover();
      setSyncStatus("syncing", "Syncing cell...");

      try {
        const fieldValue = !code && !noteVal ? deleteField() : { code, note: noteVal };
        await updateDoc(
          storeDocRef,
          buildRecordFieldPath(empName, "days", key),
          fieldValue,
          "updatedAt",
          serverTimestamp(),
          "updatedBy",
          getCurrentEditorLabel()
        );

        const label = code ? `Marked ${code}` : "Cleared entry";
        showToast(`${label} on ${MONTHS_2027[monthIdx].short} ${day} for ${empName}`, "success");
      } catch (err) {
        console.error("Failed to update cell:", err);
        setSyncStatus("error", "Sync Failed");
        showToast("Failed to sync cell update. Please retry.", "error");
      }
    };

    window.savePopoverDayNote = async function () {
      if (!state.activePopover || !state.user) return;
      const { empName, monthIdx, day } = state.activePopover;
      const key = `${monthIdx}-${day}`;
      const existingCode = state.records[empName]?.days?.[key]?.code || "";
      const noteVal = document.getElementById("popover-day-note").value.trim();

      closeCellPopover();
      setSyncStatus("syncing", "Saving shift note...");

      try {
        const fieldValue = !existingCode && !noteVal ? deleteField() : { code: existingCode, note: noteVal };
        await updateDoc(
          storeDocRef,
          buildRecordFieldPath(empName, "days", key),
          fieldValue,
          "updatedAt",
          serverTimestamp(),
          "updatedBy",
          getCurrentEditorLabel()
        );

        showToast(`Saved shift note for ${MONTHS_2027[monthIdx].short} ${day}`, "success");
      } catch (err) {
        console.error("Failed to save day note:", err);
        setSyncStatus("error", "Sync Failed");
        showToast("Failed to sync shift note.", "error");
      }
    };

    // 17. QUICK LOG INCIDENT MODAL (ATOMIC FIRESTORE UPDATE)
    window.openQuickLogModal = function (preselectedEmpIdx = null) {
      if (state.roster.length === 0) {
        showToast("Add an employee to the roster first.", "error");
        return;
      }
      const modal = document.getElementById("quick-log-modal");
      document.getElementById("modal-emp-search").value = "";
      const targetIdx = preselectedEmpIdx !== null ? preselectedEmpIdx : state.selectedEmployeeIdx;
      filterModalEmployeeOptions(targetIdx);

      const now = new Date();
      let defaultDate = "2027-01-01";
      if (now.getFullYear() === 2027) {
        const mm = String(now.getMonth() + 1).padStart(2, "0");
        const dd = String(now.getDate()).padStart(2, "0");
        defaultDate = `2027-${mm}-${dd}`;
      }
      document.getElementById("modal-date-input").value = defaultDate;
      document.getElementById("modal-note-input").value = "";

      modal.classList.remove("hidden");
    };

    window.closeQuickLogModal = function () {
      document.getElementById("quick-log-modal").classList.add("hidden");
    };

    window.filterModalEmployeeOptions = function (forceSelectedIdx = null) {
      const q = (document.getElementById("modal-emp-search").value || "").trim().toLowerCase();
      const selectEl = document.getElementById("modal-emp-select");
      const currentVal = forceSelectedIdx !== null ? forceSelectedIdx : Number(selectEl.value);

      const matches = state.roster
        .map((emp, idx) => ({ emp, idx }))
        .filter(({ emp }) => emp.name.toLowerCase().includes(q) || emp.role.toLowerCase().includes(q));

      selectEl.innerHTML = matches.map(({ emp, idx }) => `
        <option value="${idx}" ${idx === currentVal ? "selected" : ""}>${idx + 1}. ${escapeHtml(emp.name)}${emp.role ? ` (${escapeHtml(emp.role)})` : ""}</option>
      `).join("");
    };

    window.submitQuickLog = async function (event) {
      event.preventDefault();
      if (!state.user) return;

      const empIdx = Number(document.getElementById("modal-emp-select").value);
      const emp = state.roster[empIdx];
      const dateStr = document.getElementById("modal-date-input").value;
      const code = document.querySelector('input[name="incidentCode"]:checked')?.value || "L";
      const note = document.getElementById("modal-note-input").value.trim();

      if (!emp || !dateStr) return;

      const parts = dateStr.split("-");
      const monthIdx = parseInt(parts[1], 10) - 1;
      const day = parseInt(parts[2], 10);
      const key = `${monthIdx}-${day}`;

      closeQuickLogModal();
      setSyncStatus("syncing", "Logging incident to cloud...");

      try {
        const updateArgs = [
          storeDocRef,
          buildRecordFieldPath(emp.name, "days", key),
          { code, note }
        ];

        if (note) {
          const stamp = `[${MONTHS_2027[monthIdx].short} ${day} - ${code}] ${note}`;
          const prevMonthNote = state.records[emp.name]?.monthNotes?.[String(monthIdx)] || "";
          const combinedNote = prevMonthNote ? `${prevMonthNote}; ${stamp}` : stamp;
          updateArgs.push(
            buildRecordFieldPath(emp.name, "monthNotes", String(monthIdx)),
            combinedNote
          );
        }

        updateArgs.push(
          "updatedAt",
          serverTimestamp(),
          "updatedBy",
          getCurrentEditorLabel()
        );

        await updateDoc(...updateArgs);

        if (state.view === "individual") {
          state.selectedEmployeeIdx = empIdx;
        }

        showToast(`Logged ${code} for ${emp.name} (${MONTHS_2027[monthIdx].short} ${day}, 2027)`, "success");
      } catch (err) {
        console.error("Failed to log incident:", err);
        setSyncStatus("error", "Sync Failed");
        showToast("Failed to save incident to cloud. Please try again.", "error");
      }
    };

    // 18. CSV EXPORT & JSON BACKUP / RESTORE (SHARED CLOUD)
    window.exportActiveCSV = function () {
      if (state.view === "individual" && state.roster[state.selectedEmployeeIdx]) {
        exportIndividualCSV();
      } else {
        exportSummaryCSV();
      }
    };

    function exportSummaryCSV() {
      const headers = ["#", "Team Member", "Role / Station", "Employee ID / POS #", "Late (L)", "Called Out (CO)", "NCNS", "Total Incidents", "Points", "Standing"];
      const lines = [headers.join(",")];

      state.roster.forEach((emp, idx) => {
        const m = getEmployeeMetrics(emp.name);
        lines.push([
          idx + 1,
          `"${emp.name.replace(/"/g, '""')}"`,
          `"${(emp.role || "").replace(/"/g, '""')}"`,
          `"${(emp.posId || "").replace(/"/g, '""')}"`,
          m.late,
          m.co,
          m.ncns,
          m.total,
          m.points.toFixed(1),
          `"${m.standingLabel}"`
        ].join(","));
      });

      downloadBlob(lines.join("\n"), `The_Smith_PQ105_2027_Summary_${state.roster.length}_Staff.csv`, "text/csv;charset=utf-8;");
      showToast(`Exported ${state.roster.length}-Employee Summary CSV`, "success");
    }

    function exportIndividualCSV() {
      const emp = state.roster[state.selectedEmployeeIdx];
      if (!emp) return;
      const empRec = state.records[emp.name] || { days: {}, monthNotes: {} };

      const dayCols = Array.from({ length: 31 }, (_, i) => String(i + 1));
      const headers = ["Month", ...dayCols, "Late (L)", "Called Out (CO)", "NCNS", "Total", "Points", "Manager Notes"];
      const lines = [headers.join(",")];

      MONTHS_2027.forEach((m) => {
        let mL = 0, mCO = 0, mNCNS = 0;
        const cells = [];

        for (let d = 1; d <= 31; d++) {
          if (d > m.days) {
            cells.push("N/A");
          } else {
            const code = empRec.days[`${m.index}-${d}`]?.code || "";
            if (code === "L") mL++;
            else if (code === "CO") mCO++;
            else if (code === "NCNS") mNCNS++;
            cells.push(code);
          }
        }

        const tot = mL + mCO + mNCNS;
        const pts = (mL * 0.5 + mCO * 1.0 + mNCNS * 3.0).toFixed(1);
        const note = (empRec.monthNotes[String(m.index)] || "").replace(/"/g, '""');

        lines.push([m.name, ...cells, mL, mCO, mNCNS, tot, pts, `"${note}"`].join(","));
      });

      const safeName = emp.name.replace(/[^a-zA-Z0-9_-]/g, "_");
      downloadBlob(lines.join("\n"), `The_Smith_PQ105_2027_${safeName}.csv`, "text/csv;charset=utf-8;");
      showToast(`Exported 2027 CSV sheet for ${emp.name}`, "success");
    }

    window.exportBackupJSON = function () {
      const payload = {
        store: "The Smith — Penn Quarter (105)",
        year: 2027,
        exportedAt: new Date().toISOString(),
        exportedBy: getCurrentEditorLabel(),
        rosterCount: state.roster.length,
        roster: state.roster,
        records: state.records
      };
      downloadBlob(JSON.stringify(payload, null, 2), "The_Smith_PQ105_2027_Attendance_Backup.json", "application/json");
      showToast("JSON Backup downloaded", "success");
    };

    window.importBackupJSON = function (event) {
      const file = event.target.files?.[0];
      if (!file || !state.user) return;

      const reader = new FileReader();
      reader.onload = async (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          if (!parsed || typeof parsed !== "object" || !parsed.records) {
            throw new Error("Invalid backup file structure.");
          }

          setSyncStatus("syncing", "Restoring backup to cloud...");

          let restoredRoster = [];
          if (Array.isArray(parsed.roster) && parsed.roster.length > 0) {
            restoredRoster = parsed.roster
              .map((item) =>
                typeof item === "string"
                  ? { name: item.trim(), role: "", posId: "" }
                  : {
                      name: String(item.name || "").trim(),
                      role: String(item.role || "").trim(),
                      posId: String(item.posId || "").trim()
                    }
              )
              .filter((emp) => emp.name.length > 0);
          } else {
            restoredRoster = [...state.roster];
            const existingNames = new Set(restoredRoster.map((r) => r.name.toLowerCase()));
            Object.keys(parsed.records).forEach((recName) => {
              if (!existingNames.has(recName.toLowerCase())) {
                restoredRoster.push({ name: recName, role: "", posId: "" });
              }
            });
          }

          restoredRoster.sort((a, b) => a.name.localeCompare(b.name, undefined, { sensitivity: "base" }));

          const restoredRecords = {};
          restoredRoster.forEach((emp) => {
            const incoming = parsed.records[emp.name];
            restoredRecords[emp.name] = {
              days: incoming?.days || {},
              monthNotes: incoming?.monthNotes || {}
            };
          });

          await setDoc(storeDocRef, {
            store: "The Smith — Penn Quarter (105)",
            year: 2027,
            roster: restoredRoster,
            records: restoredRecords,
            updatedAt: serverTimestamp(),
            updatedBy: `${getCurrentEditorLabel()} (JSON Restore)`
          });

          state.selectedEmployeeIdx = 0;
          showToast(`Cloud backup restored (${restoredRoster.length} team members)`, "success");
        } catch (err) {
          console.error("Restore JSON error:", err);
          setSyncStatus("error", "Restore Failed");
          showToast("Invalid JSON backup file selected.", "error");
        }
        event.target.value = "";
      };
      reader.readAsText(file);
    };

    function downloadBlob(content, filename, mimeType) {
      const blob = new Blob([content], { type: mimeType });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    // 18B. PRINT REPORT HANDLER (SUPPORTS BOTH STANDALONE & SANDBOXED PREVIEW)
    window.printReport = function () {
      closeCellPopover();

      const stampEl = document.getElementById("print-date-stamp");
      if (stampEl) {
        stampEl.textContent = `Generated: ${new Date().toLocaleDateString("en-US", {
          month: "short", day: "numeric", year: "numeric"
        })}`;
      }

      let beforePrintFired = false;
      const onBeforePrint = () => {
        beforePrintFired = true;
      };
      window.addEventListener("beforeprint", onBeforePrint, { once: true });

      try {
        window.print();
      } catch (e) {
        // Fallback window below handles sandboxed environments
      }

      setTimeout(() => {
        window.removeEventListener("beforeprint", onBeforePrint);
        if (beforePrintFired) return;

        const mainEl = document.querySelector("main");
        const letterheadEl = document.querySelector(".print-only");
        if (!mainEl) return;

        const clonedMain = mainEl.cloneNode(true);
        const origInputs = mainEl.querySelectorAll("input");
        const cloneInputs = clonedMain.querySelectorAll("input");
        origInputs.forEach((inp, i) => {
          if (cloneInputs[i]) {
            cloneInputs[i].setAttribute("value", inp.value);
          }
        });

        const printableHtml = `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>The Smith — Penn Quarter (105) | 2027 Attendance Report</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"><\/script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            serif: ['Playfair Display', 'Georgia', 'serif'],
          },
          colors: {
            obsidian: { 950: '#0D1017', 900: '#141923', 800: '#1E2533', 700: '#2A3346' },
            brass: { 50: '#F8F1E3', 100: '#F2E5CB', 200: '#E5CA94', 400: '#CBA358', 500: '#B48A3E', 600: '#96702E', 700: '#765622' },
            alabaster: '#F7F8FA',
            cardborder: '#DCE2EC',
          }
        }
      }
    };
  <\/script>
  <style>
    @page { size: landscape; margin: 0.35in; }
    body {
      background: #FFFFFF;
      color: #0F172A;
      font-family: 'Inter', system-ui, sans-serif;
      -webkit-print-color-adjust: exact !important;
      print-color-adjust: exact !important;
      padding: 16px;
    }
    .no-print { display: none !important; }
    .print-only { display: block !important; }
    .matrix-scroll-container, .print-overflow-visible { overflow: visible !important; }
    .invalid-date-cell {
      background-color: #F1F5F9;
      background-image: repeating-linear-gradient(-45deg, #F1F5F9, #F1F5F9 4px, #E2E8F0 4px, #E2E8F0 5px);
    }
    table { font-size: 8.5px !important; }
    th, td { padding: 2.5px 3.5px !important; }
    @media print {
      .print-toolbar { display: none !important; }
      body { padding: 0; }
    }
  </style>
</head>
<body>
  <div class="print-toolbar mb-4 p-3 rounded-xl bg-obsidian-900 text-white flex items-center justify-between">
    <div class="text-xs">
      <span class="font-serif font-bold text-brass-400 text-sm">Print-Ready Report View</span>
      <span class="ml-2 text-slate-300">Landscape orientation is pre-configured for single-page formatting.</span>
    </div>
    <button onclick="window.print()" class="px-4 py-1.5 rounded-lg bg-brass-500 text-obsidian-950 font-bold text-xs cursor-pointer">
      Print / Save as PDF
    </button>
  </div>
  ${letterheadEl ? letterheadEl.outerHTML : ""}
  ${clonedMain.innerHTML}
  <script>
    window.onload = function () {
      setTimeout(function () { window.print(); }, 450);
    };
  <\/script>
</body>
</html>`;

        const blob = new Blob([printableHtml], { type: "text/html;charset=utf-8" });
        const blobUrl = URL.createObjectURL(blob);
        const printTab = window.open(blobUrl, "_blank");

        if (printTab) {
          showToast("Opened print-ready report in a new tab", "success");
        } else {
          showToast("Pop-up blocked — allow pop-ups or open the deployed link to print", "info");
        }
      }, 250);
    };

    // 19. GLOBAL CLICK / ESCAPE LISTENERS & TOASTS
    document.addEventListener("click", (e) => {
      const popover = document.getElementById("cell-popover");
      if (popover && !popover.classList.contains("hidden") && !popover.contains(e.target)) {
        closeCellPopover();
      }
    });

    document.addEventListener("keydown", (e) => {
      if (e.key === "Escape") {
        closeCellPopover();
        closeAddEmployeeModal();
        closeRemoveEmployeeModal();
        closeQuickLogModal();
        toggleManagerNameEditor(false);
      }
    });

    function showToast(message, type = "info") {
      const container = document.getElementById("toast-container");
      const toast = document.createElement("div");

      const borderColors = {
        success: "border-emerald-500",
        error: "border-rose-500",
        info: "border-brass-500"
      };

      toast.className = `pointer-events-auto bg-obsidian-900 text-white text-xs font-medium px-4 py-3 rounded-xl shadow-lg border-l-4 ${borderColors[type] || borderColors.info} flex items-center gap-2.5 transition-all duration-300`;
      toast.innerHTML = `<span>${escapeHtml(message)}</span>`;

      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = "0";
        toast.style.transform = "translateY(8px)";
        setTimeout(() => toast.remove(), 300);
      }, 3000);
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    // 20. BOOTSTRAP APPLICATION
    window.addEventListener("DOMContentLoaded", () => {
      document.getElementById("print-date-stamp").textContent = `Generated: ${new Date().toLocaleDateString("en-US", {
        month: "short", day: "numeric", year: "numeric"
      })}`;
      initAuthAndRealtimeSync();
    });
  </script>
</body>
</html>
