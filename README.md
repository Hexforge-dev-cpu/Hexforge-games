<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hexforge Games | Indie Game Publishing & Digital Storefront</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Space Grotesk & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        obsidian: {
                            950: '#07090e',
                            900: '#0c1017',
                            850: '#111622',
                            800: '#161d2c',
                            700: '#212b40',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #07090e;
            color: #f1f5f9;
            overflow-x: hidden;
        }
        /* Custom subtle hex grid background */
        .hex-bg {
            background-image: radial-gradient(rgba(6, 182, 212, 0.08) 1px, transparent 1px);
            background-size: 24px 24px;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0c1017;
        }
        ::-webkit-scrollbar-thumb {
            background: #212b40;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #06b6d4;
        }
        .glass-panel {
            background: rgba(17, 22, 34, 0.85);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.07);
        }
        @keyframes pulseGlow {
            0%, 100% { opacity: 0.7; }
            50% { opacity: 1; }
        }
        .live-dot {
            animation: pulseGlow 2s infinite ease-in-out;
        }
    </style>
</head>
<body class="hex-bg min-h-screen flex flex-col antialiased selection:bg-cyan-500/30 selection:text-cyan-200">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-[100] flex flex-col gap-2 pointer-events-none"></div>

    <!-- Top Navigation Bar -->
    <header class="sticky top-0 z-40 glass-panel border-b border-slate-800/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
            <!-- Brand Logo -->
            <button onclick="switchView('storefront')" class="flex items-center gap-3 group text-left focus:outline-none">
                <div class="relative w-10 h-10 flex items-center justify-center">
                    <svg viewBox="0 0 100 100" class="w-10 h-10 text-cyan-400 drop-shadow-[0_0_10px_rgba(6,182,212,0.5)] transition-transform duration-300 group-hover:rotate-12">
                        <polygon points="50 3, 93 28, 93 72, 50 97, 7 72, 7 28" fill="rgba(6,182,212,0.12)" stroke="currentColor" stroke-width="6"/>
                        <polygon points="50 22, 74 36, 74 64, 50 78, 26 64, 26 36" fill="none" stroke="#10b981" stroke-width="4"/>
                        <circle cx="50" cy="50" r="8" fill="#f59e0b"/>
                    </svg>
                </div>
                <div>
                    <span class="font-display font-bold text-xl tracking-tight text-white flex items-center gap-1.5">
                        HEXFORGE <span class="text-cyan-400">GAMES</span>
                    </span>
                    <span class="block text-[10px] font-mono uppercase tracking-widest text-slate-400 -mt-1">Independent Forge &amp; Hub</span>
                </div>
            </button>

            <!-- Center Quick Stats Pill (Desktop) -->
            <div class="hidden md:flex items-center gap-6 px-4 py-1.5 rounded-full bg-obsidian-900/90 border border-slate-800 text-xs font-mono">
                <div class="flex items-center gap-2 text-emerald-400">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 live-dot"></span>
                    <span id="nav-online-count">0</span> ONLINE
                </div>
                <div class="h-3 w-px bg-slate-800"></div>
                <div class="text-slate-400">
                    <span id="nav-games-count" class="text-white font-semibold">0</span> TITLES PUBLISHED
                </div>
            </div>

            <!-- Right Actions -->
            <div class="flex items-center gap-2 sm:gap-3">
                <button onclick="switchView('storefront')" id="nav-btn-store" class="px-3.5 py-2 rounded-xl text-sm font-medium bg-cyan-500/15 text-cyan-300 border border-cyan-500/30 transition hover:bg-cyan-500/25 flex items-center gap-2">
                    <i data-lucide="gamepad-2" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">Storefront</span>
                </button>
                <button onclick="handleAdminNavClick()" id="nav-btn-admin" class="px-3.5 py-2 rounded-xl text-sm font-medium bg-obsidian-800 text-slate-200 border border-slate-700/80 transition hover:border-amber-500/50 hover:text-amber-300 flex items-center gap-2">
                    <i data-lucide="shield-lock" class="w-4 h-4 text-amber-400"></i>
                    <span>Admin</span>
                    <span id="admin-unlocked-badge" class="hidden w-2 h-2 rounded-full bg-emerald-400" title="Admin Session Unlocked"></span>
                </button>
            </div>
        </div>
    </header>

    <!-- MAIN CONTENT AREA -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- ==================== VIEW 1: STOREFRONT ==================== -->
        <section id="view-storefront" class="space-y-8">
            
            <!-- Featured Hero Showcase -->
            <div id="hero-showcase" class="relative rounded-3xl overflow-hidden border border-slate-800/90 bg-obsidian-900 shadow-2xl">
                <!-- Populated dynamically by JS -->
            </div>

            <!-- Search, Filter & Sort Controls -->
            <div class="glass-panel rounded-2xl p-4 flex flex-col lg:flex-row items-stretch lg:items-center justify-between gap-4">
                <!-- Search Input -->
                <div class="relative flex-1 max-w-md">
                    <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                    <input type="text" id="search-input" oninput="renderCatalog()" placeholder="Search games, tags, or release builds..." 
                        class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-cyan-500 transition">
                </div>

                <!-- Genre Pills -->
                <div class="flex items-center gap-1.5 overflow-x-auto pb-1 lg:pb-0 no-scrollbar" id="genre-filters">
                    <!-- Populated via JS -->
                </div>

                <!-- Sort & Release Type Filter -->
                <div class="flex items-center gap-2 shrink-0">
                    <select id="type-filter" onchange="renderCatalog()" class="px-3 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-xs sm:text-sm text-slate-200 focus:outline-none focus:border-cyan-500">
                        <option value="all">All Builds (Files &amp; Web)</option>
                        <option value="files">Downloadable Files Only</option>
                        <option value="web">Web / No-File Games</option>
                    </select>
                    <select id="sort-select" onchange="renderCatalog()" class="px-3 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-xs sm:text-sm text-slate-200 focus:outline-none focus:border-cyan-500">
                        <option value="newest">Newest Releases</option>
                        <option value="players">Most Played (Live)</option>
                        <option value="rating">Highest Rated</option>
                    </select>
                </div>
            </div>

            <!-- Catalog Section Header -->
            <div class="flex items-center justify-between">
                <div>
                    <h2 class="font-display text-2xl font-bold text-white flex items-center gap-2.5">
                        <span class="w-2 h-6 rounded-full bg-cyan-400"></span>
                        Published Releases
                    </h2>
                    <p class="text-sm text-slate-400 mt-0.5">Download standalone binaries, mod kits, or launch instant browser editions.</p>
                </div>
                <span id="catalog-count-label" class="text-xs font-mono text-slate-400 bg-obsidian-900 px-3 py-1.5 rounded-lg border border-slate-800">Showing 0 titles</span>
            </div>

            <!-- Games Grid -->
            <div id="games-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Game Cards injected by JS -->
            </div>

            <!-- Empty State -->
            <div id="empty-catalog" class="hidden glass-panel rounded-3xl p-12 text-center space-y-3">
                <div class="w-14 h-14 rounded-2xl bg-slate-800/80 text-slate-400 flex items-center justify-center mx-auto">
                    <i data-lucide="radar" class="w-7 h-7"></i>
                </div>
                <h3 class="font-display text-lg font-bold text-white">No matching titles found</h3>
                <p class="text-sm text-slate-400 max-w-md mx-auto">Try adjusting your genre filter, release type filter, or search query.</p>
                <button onclick="resetFilters()" class="mt-2 px-4 py-2 rounded-xl bg-cyan-500/20 text-cyan-300 border border-cyan-500/40 text-sm font-medium hover:bg-cyan-500/30 transition">
                    Reset Filters
                </button>
            </div>
        </section>

        <!-- ==================== VIEW 2: ADMIN DASHBOARD ==================== -->
        <section id="view-admin" class="hidden space-y-8">
            <!-- Admin Header Banner -->
            <div class="glass-panel rounded-3xl p-6 sm:p-8 border border-amber-500/25 flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
                <div>
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/15 border border-amber-500/30 text-amber-300 text-xs font-mono mb-2">
                        <i data-lucide="shield-check" class="w-3.5 h-3.5"></i> HEXFORGE DEVELOPER CONSOLE
                    </div>
                    <h1 class="font-display text-2xl sm:text-3xl font-bold text-white">Studio Publishing &amp; Build Manager</h1>
                    <p class="text-sm text-slate-400 mt-1">Deploy new titles, attach downloadable archives, manage browser games, and moderate community reviews.</p>
                </div>
                <div class="flex flex-wrap items-center gap-2.5">
                    <button onclick="openChangePasswordModal()" class="px-3.5 py-2 rounded-xl bg-obsidian-800 hover:bg-obsidian-700 text-slate-200 border border-slate-700 text-xs font-medium flex items-center gap-2 transition">
                        <i data-lucide="key-round" class="w-3.5 h-3.5 text-amber-400"></i> Change Password
                    </button>
                    <button onclick="confirmClearCatalog()" class="px-3.5 py-2 rounded-xl bg-rose-500/10 hover:bg-rose-500/20 text-rose-300 border border-rose-500/30 text-xs font-medium flex items-center gap-2 transition">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> Clear All Games
                    </button>
                    <button onclick="lockAdminSession()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-medium flex items-center gap-2 transition">
                        <i data-lucide="lock" class="w-3.5 h-3.5"></i> Lock Console
                    </button>
                </div>
            </div>

            <!-- Analytics KPI Row -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-4" id="admin-analytics-grid">
                <!-- Populated by JS -->
            </div>

            <!-- Admin Main Two-Column Grid -->
            <div class="grid grid-cols-1 xl:grid-cols-12 gap-8 items-start">
                
                <!-- Left: Publish New Game Form (7 cols) -->
                <div class="xl:col-span-7 glass-panel rounded-3xl p-6 sm:p-8 border border-slate-800">
                    <div class="flex items-center justify-between mb-6">
                        <h2 class="font-display text-xl font-bold text-white flex items-center gap-2.5">
                            <i data-lucide="upload-cloud" class="w-5 h-5 text-cyan-400"></i>
                            Publish New Game / Build
                        </h2>
                        <span class="text-xs font-mono text-slate-400">Instant Storefront Sync</span>
                    </div>

                    <form id="publish-game-form" onsubmit="handlePublishGame(event)" class="space-y-5">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-medium text-slate-300 mb-1.5">Game Title *</label>
                                <input type="text" id="pub-title" required placeholder="e.g., Cyber Drift 2099" 
                                    class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm text-white focus:outline-none focus:border-cyan-500">
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-slate-300 mb-1.5">Genre *</label>
                                <select id="pub-genre" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm text-white focus:outline-none focus:border-cyan-500">
                                    <option value="Action">Action</option>
                                    <option value="RPG">RPG</option>
                                    <option value="Strategy">Strategy</option>
                                    <option value="Indie">Indie</option>
                                    <option value="Tools/Assets">Tools/Assets</option>
                                </select>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-medium text-slate-300 mb-1.5">Tagline / Short Pitch *</label>
                            <input type="text" id="pub-tagline" required placeholder="High-octane synthwave hover-combat across neon megastructures." 
                                class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm text-white focus:outline-none focus:border-cyan-500">
                        </div>

                        <div>
                            <label class="block text-xs font-medium text-slate-300 mb-1.5">Full Description &amp; Patch Notes *</label>
                            <textarea id="pub-description" rows="3" required placeholder="Describe gameplay mechanics, controls, features, and what's included in this release..." 
                                class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm text-white focus:outline-none focus:border-cyan-500"></textarea>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div>
                                <label class="block text-xs font-medium text-slate-300 mb-1.5">Version Tag</label>
                                <input type="text" id="pub-version" value="v1.0.0" required 
                                    class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm font-mono text-white focus:outline-none focus:border-cyan-500">
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-slate-300 mb-1.5">Initial Active Players</label>
                                <input type="number" id="pub-players" value="42" min="0" 
                                    class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm font-mono text-white focus:outline-none focus:border-cyan-500">
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-slate-300 mb-1.5">Cover Theme Accent</label>
                                <select id="pub-theme" class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm text-white focus:outline-none focus:border-cyan-500">
                                    <option value="cyan">Cyber Cyan</option>
                                    <option value="emerald">Matrix Emerald</option>
                                    <option value="amber">Solar Amber</option>
                                    <option value="purple">Void Violet</option>
                                    <option value="rose">Crimson Pulse</option>
                                </select>
                            </div>
                        </div>

                        <!-- Custom Cover Upload -->
                        <div class="p-4 rounded-2xl bg-obsidian-950/80 border border-slate-800/90 space-y-2">
                            <div class="flex items-center justify-between">
                                <label class="text-xs font-medium text-slate-300 flex items-center gap-2">
                                    <i data-lucide="image" class="w-4 h-4 text-cyan-400"></i>
                                    Custom Cover Art (Optional — auto-generates geometric art if left blank)
                                </label>
                                <span id="cover-upload-status" class="text-[11px] font-mono text-slate-500">Default Procedural Cover</span>
                            </div>
                            <input type="file" id="pub-cover-file" accept="image/*" onchange="handleCoverImageSelect(event)"
                                class="block w-full text-xs text-slate-400 file:mr-4 file:py-2 file:px-3.5 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-cyan-500/15 file:text-cyan-300 hover:file:bg-cyan-500/25 cursor-pointer">
                        </div>

                        <!-- Release Distribution Mode Toggle -->
                        <div class="p-4 rounded-2xl bg-obsidian-950/80 border border-slate-800/90 space-y-4">
                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                                <div>
                                    <label class="text-xs font-semibold uppercase tracking-wider text-slate-200">Distribution &amp; File Attachments</label>
                                    <p class="text-xs text-slate-400">Choose whether this game includes downloadable files or runs as a file-free browser/cloud title.</p>
                                </div>
                                <div class="flex rounded-xl bg-obsidian-900 p-1 border border-slate-800 shrink-0">
                                    <button type="button" id="mode-files-btn" onclick="setPublishMode('files')" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-cyan-500 text-obsidian-950 font-semibold transition">
                                        Downloadable Files
                                    </button>
                                    <button type="button" id="mode-web-btn" onclick="setPublishMode('web')" class="px-3 py-1.5 rounded-lg text-xs font-medium text-slate-400 hover:text-white transition">
                                        No Files (Web / Cloud)
                                    </button>
                                </div>
                            </div>

                            <!-- File Builder Area (Visible when mode === 'files') -->
                            <div id="publish-files-section" class="space-y-3 pt-2 border-t border-slate-800/80">
                                <!-- Upload Real Local Files -->
                                <div>
                                    <label class="block text-xs text-slate-400 mb-1">Attach Real Local File(s) from your device:</label>
                                    <input type="file" id="pub-real-files" multiple onchange="handleLocalFilesAttached(event)"
                                        class="block w-full text-xs text-slate-400 file:mr-4 file:py-2 file:px-3.5 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-emerald-500/15 file:text-emerald-300 hover:file:bg-emerald-500/25 cursor-pointer">
                                </div>

                                <!-- Or Add Custom Package Entry -->
                                <div class="pt-2">
                                    <span class="block text-xs text-slate-400 mb-1.5">Or generate a virtual release package (e.g., Windows Build, OST, Mod Kit):</span>
                                    <div class="grid grid-cols-1 sm:grid-cols-12 gap-2">
                                        <input type="text" id="draft-file-name" placeholder="Filename (e.g. Game_Win64.zip)" class="sm:col-span-5 px-3 py-2 rounded-xl bg-obsidian-900 border border-slate-800 text-xs text-white">
                                        <input type="text" id="draft-file-platform" placeholder="Platform (e.g. Windows / Mac)" class="sm:col-span-3 px-3 py-2 rounded-xl bg-obsidian-900 border border-slate-800 text-xs text-white">
                                        <input type="text" id="draft-file-size" placeholder="Size (e.g. 240 MB)" class="sm:col-span-2 px-3 py-2 rounded-xl bg-obsidian-900 border border-slate-800 text-xs text-white">
                                        <button type="button" onclick="addDraftCustomFile()" class="sm:col-span-2 px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-cyan-300 text-xs font-semibold transition flex items-center justify-center gap-1">
                                            <i data-lucide="plus" class="w-3.5 h-3.5"></i> Add
                                        </button>
                                    </div>
                                </div>

                                <!-- Staged Files List -->
                                <div id="staged-files-list" class="space-y-2 pt-1">
                                    <!-- Staged files rendered here -->
                                </div>
                            </div>

                            <!-- Web / Non-File Info Area (Visible when mode === 'web') -->
                            <div id="publish-web-section" class="hidden pt-2 border-t border-slate-800/80 space-y-2">
                                <div class="flex items-center gap-2 text-xs text-emerald-400">
                                    <i data-lucide="globe" class="w-4 h-4"></i>
                                    <span>Browser-Native / Zero-Install Title configured.</span>
                                </div>
                                <div>
                                    <label class="block text-xs text-slate-400 mb-1">Built-in Playable Mini-Engine Mode:</label>
                                    <select id="pub-playable-type" class="w-full px-3 py-2 rounded-xl bg-obsidian-900 border border-slate-800 text-xs text-white">
                                        <option value="hex-breaker">Hex Breaker Arcade (Interactive Canvas Game)</option>
                                        <option value="cyber-reflex">Cyber Reflex Grid (Interactive Speed Mini-Game)</option>
                                        <option value="cloud-stream">Cloud Session Simulator (Live Lobby Join)</option>
                                    </select>
                                </div>
                            </div>
                        </div>

                        <div class="flex items-center justify-between pt-2">
                            <label class="flex items-center gap-2 text-xs text-slate-300 cursor-pointer">
                                <input type="checkbox" id="pub-featured" class="rounded bg-obsidian-950 border-slate-700 text-cyan-500 focus:ring-0">
                                <span>Set as Featured Hero Showcase Game</span>
                            </label>
                            <button type="submit" class="px-6 py-3 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 hover:from-cyan-400 hover:to-emerald-400 text-obsidian-950 font-bold text-sm shadow-lg shadow-cyan-500/20 transition flex items-center gap-2">
                                <i data-lucide="rocket" class="w-4 h-4"></i> Publish to Storefront
                            </button>
                        </div>
                    </form>
                </div>

                <!-- Right: Manage Existing Catalog & Moderation (5 cols) -->
                <div class="xl:col-span-5 space-y-6">
                    <div class="glass-panel rounded-3xl p-6 border border-slate-800">
                        <h2 class="font-display text-lg font-bold text-white flex items-center gap-2 mb-4">
                            <i data-lucide="layers" class="w-5 h-5 text-emerald-400"></i>
                            Catalog Management &amp; File Control
                        </h2>
                        <div id="admin-games-list" class="space-y-3 max-h-[680px] overflow-y-auto pr-1">
                            <!-- Admin game items injected by JS -->
                        </div>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-800/80 bg-obsidian-950/90 mt-16 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
            <div class="flex items-center gap-2">
                <span class="font-display font-bold text-slate-300">HEXFORGE GAMES</span>
                <span>•</span>
                <span>Independent Digital Distribution &amp; Web Arcade</span>
            </div>
            <div class="font-mono">
                All builds verified • LocalStorage Persistence Active
            </div>
        </div>
    </footer>

    <!-- ==================== MODAL 1: GAME DETAIL, DOWNLOADS & REVIEWS ==================== -->
    <div id="game-detail-modal" class="fixed inset-0 z-50 hidden bg-obsidian-950/85 backdrop-blur-md overflow-y-auto p-3 sm:p-6">
        <div class="max-w-4xl mx-auto my-4 glass-panel rounded-3xl border border-slate-700/80 shadow-2xl overflow-hidden animate-[fadeIn_0.2s_ease-out]">
            <!-- Modal Header Banner -->
            <div id="modal-hero-banner" class="relative h-56 sm:h-72 w-full overflow-hidden">
                <!-- Populated dynamically -->
            </div>

            <!-- Modal Body -->
            <div class="p-5 sm:p-8 space-y-8">
                <!-- Title, Metadata & Live Player Session Bar -->
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-6 border-b border-slate-800">
                    <div>
                        <div class="flex flex-wrap items-center gap-2 mb-2" id="modal-badges">
                            <!-- Badges -->
                        </div>
                        <h2 id="modal-title" class="font-display text-2xl sm:text-3xl font-bold text-white">Game Title</h2>
                        <p id="modal-tagline" class="text-sm text-slate-300 mt-1">Tagline</p>
                    </div>

                    <!-- Live Player Count & Join/Play CTA -->
                    <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 shrink-0">
                        <div class="px-4 py-2.5 rounded-2xl bg-obsidian-950 border border-slate-800 flex items-center gap-3">
                            <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 live-dot"></span>
                            <div>
                                <div class="text-xs text-slate-400">Active Players</div>
                                <div class="font-mono font-bold text-emerald-400 text-base" id="modal-player-count">0</div>
                            </div>
                        </div>
                        <button id="modal-play-btn" onclick="handleLaunchOrJoinGame()" class="px-5 py-3 rounded-2xl bg-emerald-500 hover:bg-emerald-400 text-obsidian-950 font-bold text-sm shadow-lg shadow-emerald-500/20 transition flex items-center justify-center gap-2">
                            <i data-lucide="play" class="w-4 h-4 fill-current"></i>
                            <span id="modal-play-btn-text">Play Now</span>
                        </button>
                    </div>
                </div>

                <!-- Interactive Web Mini-Game Container (Shown when user launches a browser game) -->
                <div id="web-game-player-box" class="hidden rounded-2xl bg-obsidian-950 border border-cyan-500/40 p-4 space-y-3">
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-2 text-cyan-300 text-sm font-display font-bold">
                            <i data-lucide="cpu" class="w-4 h-4"></i>
                            <span id="mini-game-title">HEXFORGE WEB RUNTIME</span>
                        </div>
                        <div class="flex items-center gap-3">
                            <span class="font-mono text-xs text-amber-400">SCORE: <strong id="mini-game-score">0</strong></span>
                            <button onclick="closeMiniGame()" class="text-xs px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300">Close Runtime</button>
                        </div>
                    </div>
                    <div class="relative rounded-xl overflow-hidden bg-obsidian-900 border border-slate-800 flex flex-col items-center justify-center">
                        <canvas id="mini-game-canvas" class="w-full h-64 block cursor-pointer"></canvas>
                        <div id="mini-game-instructions" class="text-[11px] font-mono text-slate-400 py-2 px-3 text-center bg-obsidian-950 w-full border-t border-slate-800">
                            Click or tap targets inside the arena to score points!
                        </div>
                    </div>
                </div>

                <!-- Description & Specs Grid -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="md:col-span-2 space-y-4">
                        <h3 class="font-display font-bold text-lg text-white">About This Release</h3>
                        <p id="modal-description" class="text-sm text-slate-300 leading-relaxed whitespace-pre-line"></p>
                    </div>
                    <div class="rounded-2xl bg-obsidian-950/90 border border-slate-800 p-4 space-y-3 text-xs">
                        <h4 class="font-display font-bold text-sm text-slate-200 uppercase tracking-wider">Release Telemetry</h4>
                        <div class="flex justify-between py-1.5 border-b border-slate-800/80">
                            <span class="text-slate-400">Developer</span>
                            <span class="text-white font-medium" id="modal-developer">Hexforge Studios</span>
                        </div>
                        <div class="flex justify-between py-1.5 border-b border-slate-800/80">
                            <span class="text-slate-400">Version</span>
                            <span class="font-mono text-cyan-300" id="modal-version">v1.0.0</span>
                        </div>
                        <div class="flex justify-between py-1.5 border-b border-slate-800/80">
                            <span class="text-slate-400">Total Downloads</span>
                            <span class="font-mono text-white" id="modal-downloads">0</span>
                        </div>
                        <div class="flex justify-between py-1.5">
                            <span class="text-slate-400">Distribution</span>
                            <span class="text-emerald-400 font-medium" id="modal-dist-type">Files Included</span>
                        </div>
                    </div>
                </div>

                <!-- DOWNLOADS & ATTACHED FILES SECTION -->
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <h3 class="font-display font-bold text-lg text-white flex items-center gap-2">
                            <i data-lucide="hard-drive-download" class="w-5 h-5 text-cyan-400"></i>
                            Downloads &amp; Attached Packages
                        </h3>
                        <span id="modal-files-count" class="text-xs font-mono text-slate-400">0 files</span>
                    </div>
                    
                    <div id="modal-files-container" class="space-y-2.5">
                        <!-- Dynamically populated with either downloadable files OR "No files required / Browser Edition" banner -->
                    </div>
                </div>

                <!-- RATINGS, REVIEWS & COMMUNITY COMMENTS -->
                <div class="pt-6 border-t border-slate-800 space-y-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div>
                            <h3 class="font-display font-bold text-lg text-white flex items-center gap-2">
                                <i data-lucide="message-square-quote" class="w-5 h-5 text-amber-400"></i>
                                Player Reviews &amp; Comments
                            </h3>
                            <p class="text-xs text-slate-400">Verified player feedback and community discussion</p>
                        </div>
                        <!-- Rating Summary Pill -->
                        <div class="flex items-center gap-3 px-4 py-2 rounded-2xl bg-obsidian-950 border border-slate-800">
                            <div class="text-2xl font-display font-bold text-amber-400" id="modal-avg-rating">5.0</div>
                            <div>
                                <div class="flex items-center text-amber-400 text-xs" id="modal-stars-display">★★★★★</div>
                                <div class="text-[11px] text-slate-400" id="modal-review-count">0 reviews</div>
                            </div>
                        </div>
                    </div>

                    <!-- Submit Review / Comment Form -->
                    <form onsubmit="handleAddReview(event)" class="rounded-2xl bg-obsidian-950/90 border border-slate-800 p-4 sm:p-5 space-y-4">
                        <div class="text-xs font-semibold uppercase tracking-wider text-slate-300">Leave a Review or Comment</div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-[11px] text-slate-400 mb-1">Player Handle *</label>
                                <input type="text" id="review-author" required placeholder="e.g., NeonValkyrie" 
                                    class="w-full px-3.5 py-2 rounded-xl bg-obsidian-900 border border-slate-800 text-sm text-white focus:outline-none focus:border-cyan-500">
                            </div>
                            <div>
                                <label class="block text-[11px] text-slate-400 mb-1">Rating *</label>
                                <div class="flex items-center gap-1.5" id="star-rating-selector">
                                    <button type="button" onclick="setReviewStars(1)" data-star="1" class="star-btn p-1.5 rounded-lg bg-obsidian-900 border border-slate-800 text-amber-400 hover:scale-105 transition">★</button>
                                    <button type="button" onclick="setReviewStars(2)" data-star="2" class="star-btn p-1.5 rounded-lg bg-obsidian-900 border border-slate-800 text-amber-400 hover:scale-105 transition">★</button>
                                    <button type="button" onclick="setReviewStars(3)" data-star="3" class="star-btn p-1.5 rounded-lg bg-obsidian-900 border border-slate-800 text-amber-400 hover:scale-105 transition">★</button>
                                    <button type="button" onclick="setReviewStars(4)" data-star="4" class="star-btn p-1.5 rounded-lg bg-obsidian-900 border border-slate-800 text-amber-400 hover:scale-105 transition">★</button>
                                    <button type="button" onclick="setReviewStars(5)" data-star="5" class="star-btn p-1.5 rounded-lg bg-amber-500/20 border border-amber-500/50 text-amber-400 hover:scale-105 transition">★</button>
                                    <span id="selected-star-label" class="text-xs font-mono text-slate-400 ml-2">5 / 5 Stars</span>
                                </div>
                            </div>
                        </div>
                        <div>
                            <textarea id="review-text" rows="2" required placeholder="Share your thoughts on gameplay, performance, or builds..." 
                                class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-900 border border-slate-800 text-sm text-white focus:outline-none focus:border-cyan-500"></textarea>
                        </div>
                        <div class="flex justify-end">
                            <button type="submit" class="px-5 py-2 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-obsidian-950 font-bold text-xs transition flex items-center gap-1.5">
                                <i data-lucide="send" class="w-3.5 h-3.5"></i> Post Review
                            </button>
                        </div>
                    </form>

                    <!-- Reviews List -->
                    <div id="modal-reviews-list" class="space-y-3">
                        <!-- Reviews injected via JS -->
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL 2: ADMIN PASSWORD GATE ==================== -->
    <div id="admin-login-modal" class="fixed inset-0 z-50 hidden bg-obsidian-950/90 backdrop-blur-md flex items-center justify-center p-4">
        <div class="max-w-md w-full glass-panel rounded-3xl p-6 sm:p-8 border border-amber-500/30 shadow-2xl space-y-5">
            <div class="flex items-center justify-between">
                <div class="w-12 h-12 rounded-2xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400">
                    <i data-lucide="shield-alert" class="w-6 h-6"></i>
                </div>
                <button onclick="closeAdminLoginModal()" class="p-2 rounded-xl text-slate-400 hover:text-white hover:bg-slate-800 transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div>
                <h2 class="font-display text-2xl font-bold text-white">Admin Console Access</h2>
                <p class="text-xs text-slate-400 mt-1">Enter the studio passphrase to manage builds, files, and storefront listings.</p>
            </div>
            <form onsubmit="handleAdminLogin(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-medium text-slate-300 mb-1.5">Studio Password</label>
                    <input type="password" id="admin-password-input" required placeholder="••••••••••••" 
                        class="w-full px-4 py-3 rounded-xl bg-obsidian-950 border border-slate-700 text-sm text-white font-mono focus:outline-none focus:border-amber-400">
                    <p id="admin-login-error" class="hidden text-xs text-rose-400 mt-1.5">Invalid admin password. Please try again.</p>
                </div>
                <div class="p-3 rounded-xl bg-obsidian-900/90 border border-slate-800 flex items-center justify-between text-xs">
                    <span class="text-slate-400">Demo Default Password:</span>
                    <code class="font-mono text-amber-300 bg-amber-500/10 px-2 py-0.5 rounded select-all">hexforge2026</code>
                </div>
                <button type="submit" class="w-full py-3 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-obsidian-950 font-bold text-sm shadow-lg shadow-amber-500/20 transition">
                    Unlock Admin Portal
                </button>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL 3: CHANGE ADMIN PASSWORD ==================== -->
    <div id="change-password-modal" class="fixed inset-0 z-50 hidden bg-obsidian-950/90 backdrop-blur-md flex items-center justify-center p-4">
        <div class="max-w-md w-full glass-panel rounded-3xl p-6 border border-slate-700 space-y-4">
            <div class="flex items-center justify-between">
                <h3 class="font-display text-lg font-bold text-white">Update Admin Password</h3>
                <button onclick="closeChangePasswordModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>
            <form onsubmit="handleUpdateAdminPassword(event)" class="space-y-4">
                <div>
                    <label class="block text-xs text-slate-400 mb-1">New Admin Password (min 4 chars)</label>
                    <input type="text" id="new-admin-pass" minlength="4" required placeholder="Enter new password" 
                        class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-950 border border-slate-800 text-sm font-mono text-white focus:outline-none focus:border-cyan-500">
                </div>
                <div class="flex justify-end gap-2">
                    <button type="button" onclick="closeChangePasswordModal()" class="px-4 py-2 rounded-xl bg-slate-800 text-xs text-slate-300">Cancel</button>
                    <button type="submit" class="px-4 py-2 rounded-xl bg-cyan-500 text-obsidian-950 font-bold text-xs">Save Password</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL 4: ADMIN ADD FILE TO EXISTING GAME ==================== -->
    <div id="admin-add-file-modal" class="fixed inset-0 z-50 hidden bg-obsidian-950/90 backdrop-blur-md flex items-center justify-center p-4">
        <div class="max-w-md w-full glass-panel rounded-3xl p-6 border border-slate-700 space-y-4">
            <div class="flex items-center justify-between">
                <h3 class="font-display text-lg font-bold text-white">Attach File to Game</h3>
                <button onclick="closeAdminAddFileModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>
            <p class="text-xs text-slate-400">Adding file to: <strong id="add-file-target-title" class="text-cyan-300"></strong></p>
            <form onsubmit="handleAdminAppendFile(event)" class="space-y-3">
                <input type="hidden" id="add-file-game-id">
                <div>
                    <label class="block text-xs text-slate-400 mb-1">Upload Real Local File (Optional):</label>
                    <input type="file" id="append-real-file" onchange="handleAppendLocalFileSelect(event)"
                        class="block w-full text-xs text-slate-400 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:bg-cyan-500/20 file:text-cyan-300">
                </div>
                <div>
                    <label class="block text-xs text-slate-400 mb-1">Display File Name *</label>
                    <input type="text" id="append-file-name" required placeholder="e.g., Patch_v1.5_Linux.tar.gz" 
                        class="w-full px-3.5 py-2 rounded-xl bg-obsidian-950 border border-slate-800 text-xs text-white">
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <div>
                        <label class="block text-xs text-slate-400 mb-1">Platform / Tag *</label>
                        <input type="text" id="append-file-platform" required placeholder="Linux / Bonus" 
                            class="w-full px-3.5 py-2 rounded-xl bg-obsidian-950 border border-slate-800 text-xs text-white">
                    </div>
                    <div>
                        <label class="block text-xs text-slate-400 mb-1">File Size *</label>
                        <input type="text" id="append-file-size" required placeholder="185 MB" 
                            class="w-full px-3.5 py-2 rounded-xl bg-obsidian-950 border border-slate-800 text-xs text-white">
                    </div>
                </div>
                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" onclick="closeAdminAddFileModal()" class="px-4 py-2 rounded-xl bg-slate-800 text-xs text-slate-300">Cancel</button>
                    <button type="submit" class="px-4 py-2 rounded-xl bg-emerald-500 text-obsidian-950 font-bold text-xs">Attach File</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // =========================================================================
        // 1. STATE & EMPTY INITIAL CATALOG
        // =========================================================================
        const STORAGE_KEY_GAMES = 'hexforge_games_catalog_v2';
        const STORAGE_KEY_PASS  = 'hexforge_admin_pass_v1';
        const DEFAULT_ADMIN_PASS = 'hexforge2026';

        const THEME_PALETTES = {
            cyan:    { from: '#083344', via: '#0e7490', to: '#06b6d4', badge: 'bg-cyan-500/20 text-cyan-300 border-cyan-500/30', hex: '#22d3ee' },
            emerald: { from: '#022c22', via: '#047857', to: '#10b981', badge: 'bg-emerald-500/20 text-emerald-300 border-emerald-500/30', hex: '#34d399' },
            amber:   { from: '#451a03', via: '#b45309', to: '#f59e0b', badge: 'bg-amber-500/20 text-amber-300 border-amber-500/30', hex: '#fbbf24' },
            purple:  { from: '#2e1065', via: '#6d28d9', to: '#a855f7', badge: 'bg-purple-500/20 text-purple-300 border-purple-500/30', hex: '#c084fc' },
            rose:    { from: '#4c0519', via: '#be123c', to: '#f43f5e', badge: 'bg-rose-500/20 text-rose-300 border-rose-500/30', hex: '#fb7185' }
        };

        const DEFAULT_GAMES = [];

        // Application Runtime State
        let games = [];
        let adminPassword = DEFAULT_ADMIN_PASS;
        let isAdminUnlocked = false;
        let selectedGenre = 'All';
        let activeModalGameId = null;
        let selectedReviewStars = 5;

        // Publish Form Draft State
        let publishMode = 'files'; // 'files' or 'web'
        let stagedFiles = [];
        let stagedCoverDataUrl = null;
        let pendingAppendFileDataUrl = null;

        // Mini-game Canvas State
        let miniGameLoopId = null;
        let miniGameScore = 0;
        let miniGameTargets = [];

        // =========================================================================
        // 2. INITIALIZATION & PERSISTENCE
        // =========================================================================
        function initApp() {
            try {
                const savedPass = localStorage.getItem(STORAGE_KEY_PASS);
                if (savedPass) adminPassword = savedPass;

                const savedGames = localStorage.getItem(STORAGE_KEY_GAMES);
                if (savedGames) {
                    games = JSON.parse(savedGames);
                } else {
                    games = [];
                    saveGames();
                }
            } catch (e) {
                console.error('Storage initialization error:', e);
                games = [];
            }

            renderGenreFilters();
            renderAllStorefront();
            renderStagedFiles();
            lucide.createIcons();

            // Simulate subtle organic live player count fluctuations every 8 seconds
            setInterval(() => {
                if (games.length === 0) return;
                const randomIdx = Math.floor(Math.random() * games.length);
                const delta = Math.floor(Math.random() * 5) - 2; // -2 to +2
                games[randomIdx].activePlayers = Math.max(0, games[randomIdx].activePlayers + delta);
                updateNavbarStats();
                if (activeModalGameId === games[randomIdx].id) {
                    const el = document.getElementById('modal-player-count');
                    if (el) el.textContent = games[randomIdx].activePlayers.toLocaleString();
                }
            }, 8000);
        }

        function saveGames() {
            try {
                localStorage.setItem(STORAGE_KEY_GAMES, JSON.stringify(games));
            } catch (e) {
                showToast('Storage quota warning: Large binary files were saved in session memory.', 'amber');
            }
            updateNavbarStats();
        }

        function updateNavbarStats() {
            const totalOnline = games.reduce((sum, g) => sum + (Number(g.activePlayers) || 0), 0);
            document.getElementById('nav-online-count').textContent = totalOnline.toLocaleString();
            document.getElementById('nav-games-count').textContent = games.length;
        }

        // =========================================================================
        // 3. PROCEDURAL COVER ART GENERATOR (SVG)
        // =========================================================================
        function generateCoverMarkup(game, heightClass = 'h-48') {
            if (game.coverImage) {
                return `
                    <div class="relative ${heightClass} w-full overflow-hidden bg-obsidian-900">
                        <img src="${game.coverImage}" alt="${escapeHtml(game.title)}" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105">
                        <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950 via-obsidian-950/30 to-transparent"></div>
                    </div>
                `;
            }

            const pal = THEME_PALETTES[game.theme] || THEME_PALETTES.cyan;
            // Deterministic seed from title
            let seed = 0;
            for (let i = 0; i < game.title.length; i++) seed += game.title.charCodeAt(i);
            const rot = (seed % 60) - 30;

            return `
                <div class="relative ${heightClass} w-full overflow-hidden select-none" style="background: linear-gradient(135deg, ${pal.from} 0%, #090d16 65%, ${pal.via}55 100%);">
                    <svg viewBox="0 0 400 220" preserveAspectRatio="xMidYMid slice" class="w-full h-full opacity-80 transition-transform duration-500 group-hover:scale-105">
                        <defs>
                            <pattern id="hex-${game.id}" width="40" height="34.6" patternUnits="userSpaceOnUse">
                                <polygon points="20,1 39,11 39,31 20,41 1,31 1,11" fill="none" stroke="${pal.hex}" stroke-opacity="0.14" stroke-width="1"/>
                            </pattern>
                        </defs>
                        <rect width="400" height="220" fill="url(#hex-${game.id})" />
                        <g transform="translate(295, 110) rotate(${rot})">
                            <polygon points="0,-78 68,-39 68,39 0,78 -68,39 -68,-39" fill="none" stroke="${pal.hex}" stroke-opacity="0.35" stroke-width="2.5"/>
                            <polygon points="0,-52 45,-26 45,26 0,52 -45,26 -45,-26" fill="${pal.hex}" fill-opacity="0.12" stroke="${pal.hex}" stroke-opacity="0.6" stroke-width="1.5"/>
                            <circle cx="0" cy="0" r="14" fill="${pal.hex}" fill-opacity="0.45"/>
                        </g>
                        <line x1="0" y1="190" x2="400" y2="155" stroke="${pal.hex}" stroke-opacity="0.25" stroke-width="1.5"/>
                    </svg>
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950 via-obsidian-950/25 to-transparent"></div>
                </div>
            `;
        }

        // =========================================================================
        // 4. STOREFRONT RENDERING (HERO + CATALOG)
        // =========================================================================
        function renderAllStorefront() {
            updateNavbarStats();
            renderHeroShowcase();
            renderCatalog();
        }

        function renderHeroShowcase() {
            const container = document.getElementById('hero-showcase');
            if (games.length === 0) {
                container.innerHTML = `
                    <div class="relative p-8 sm:p-12 flex flex-col md:flex-row items-center justify-between gap-8 overflow-hidden" style="background: linear-gradient(135deg, #082032 0%, #090d16 65%, #0e749033 100%);">
                        <div class="space-y-4 max-w-2xl relative z-10">
                            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-mono font-bold uppercase tracking-wider bg-cyan-500/15 text-cyan-300 border border-cyan-500/30">
                                <i data-lucide="hexagon" class="w-3.5 h-3.5"></i> HEXFORGE PUBLISHING PLATFORM
                            </div>
                            <h1 class="font-display text-3xl sm:text-4xl font-bold text-white tracking-tight">
                                Your Indie Game Storefront is Ready
                            </h1>
                            <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                                No games are currently published in the catalog. Open the Admin Console to deploy your first downloadable game build or browser-native title.
                            </p>
                            <div class="pt-1">
                                <button onclick="handleAdminNavClick()" class="px-6 py-3 rounded-2xl bg-gradient-to-r from-cyan-500 to-emerald-500 hover:from-cyan-400 hover:to-emerald-400 text-obsidian-950 font-bold text-sm shadow-lg shadow-cyan-500/20 transition inline-flex items-center gap-2">
                                    <i data-lucide="shield-lock" class="w-4 h-4"></i>
                                    Publish Your First Game
                                </button>
                            </div>
                        </div>
                        <div class="hidden sm:flex items-center justify-center shrink-0 relative z-10 pr-4">
                            <svg viewBox="0 0 160 160" class="w-36 h-36 text-cyan-400/80 drop-shadow-[0_0_24px_rgba(6,182,212,0.3)]">
                                <polygon points="80 8, 144 45, 144 115, 80 152, 16 115, 16 45" fill="rgba(6,182,212,0.08)" stroke="currentColor" stroke-width="3"/>
                                <polygon points="80 34, 120 57, 120 103, 80 126, 40 103, 40 57" fill="none" stroke="#10b981" stroke-width="2" stroke-dasharray="6 4"/>
                                <circle cx="80" cy="80" r="10" fill="#f59e0b"/>
                            </svg>
                        </div>
                    </div>
                `;
                lucide.createIcons();
                return;
            }
            const featured = games.find(g => g.featured) || games[0];
            const pal = THEME_PALETTES[featured.theme] || THEME_PALETTES.cyan;
            const avgRating = calculateAvgRating(featured);

            container.innerHTML = `
                <div class="grid grid-cols-1 lg:grid-cols-12">
                    <div class="lg:col-span-7 p-6 sm:p-10 flex flex-col justify-between space-y-6 relative z-10">
                        <div class="space-y-4">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="px-3 py-1 rounded-full text-xs font-mono font-bold uppercase tracking-wider bg-amber-500/20 text-amber-300 border border-amber-500/40 flex items-center gap-1.5">
                                    <i data-lucide="sparkles" class="w-3.5 h-3.5"></i> FEATURED RELEASE
                                </span>
                                <span class="px-2.5 py-1 rounded-full text-xs font-medium border ${pal.badge}">${escapeHtml(featured.genre)}</span>
                                <span class="px-2.5 py-1 rounded-full text-xs font-mono bg-obsidian-950/90 text-slate-300 border border-slate-800">${escapeHtml(featured.version)}</span>
                            </div>

                            <h1 class="font-display text-3xl sm:text-5xl font-bold text-white tracking-tight leading-tight">
                                ${escapeHtml(featured.title)}
                            </h1>
                            <p class="text-slate-300 text-sm sm:text-base max-w-2xl leading-relaxed">
                                ${escapeHtml(featured.tagline)}
                            </p>
                        </div>

                        <div class="flex flex-wrap items-center gap-4 pt-2">
                            <button onclick="openGameModal('${featured.id}')" class="px-6 py-3.5 rounded-2xl bg-gradient-to-r from-cyan-500 to-emerald-500 hover:from-cyan-400 hover:to-emerald-400 text-obsidian-950 font-bold text-sm shadow-lg shadow-cyan-500/25 transition flex items-center gap-2">
                                <i data-lucide="${featured.hasFiles ? 'download' : 'play'}" class="w-4 h-4"></i>
                                ${featured.hasFiles ? `Download Build (${featured.files.length} ${featured.files.length === 1 ? 'File' : 'Files'})` : 'Launch Browser Edition'}
                            </button>
                            <button onclick="openGameModal('${featured.id}')" class="px-5 py-3.5 rounded-2xl bg-obsidian-800/90 hover:bg-obsidian-700 text-white border border-slate-700 text-sm font-medium transition">
                                View Details &amp; Reviews
                            </button>
                        </div>

                        <div class="flex flex-wrap items-center gap-6 pt-4 border-t border-slate-800/80 text-xs font-mono text-slate-400">
                            <div class="flex items-center gap-2 text-emerald-400">
                                <span class="w-2 h-2 rounded-full bg-emerald-400 live-dot"></span>
                                <span>${featured.activePlayers.toLocaleString()} Playing Now</span>
                            </div>
                            <div class="flex items-center gap-1.5 text-amber-400">
                                <span>★ ${avgRating}</span>
                                <span class="text-slate-500">(${featured.reviews.length} reviews)</span>
                            </div>
                            <div>
                                ${featured.hasFiles ? `<span class="text-cyan-300">${featured.downloads.toLocaleString()} Downloads</span>` : '<span class="text-emerald-300">Instant Web Play • 0 MB</span>'}
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-5 relative min-h-[240px] lg:min-h-full">
                        ${generateCoverMarkup(featured, 'h-full min-h-[260px]')}
                    </div>
                </div>
            `;
            lucide.createIcons();
        }

        function renderGenreFilters() {
            const genres = ['All', 'Action', 'RPG', 'Strategy', 'Indie', 'Tools/Assets'];
            const container = document.getElementById('genre-filters');
            container.innerHTML = genres.map(g => {
                const active = selectedGenre === g;
                return `
                    <button onclick="selectGenre('${g}')" class="px-3.5 py-2 rounded-xl text-xs font-medium whitespace-nowrap transition ${
                        active 
                        ? 'bg-cyan-500 text-obsidian-950 font-bold shadow-md shadow-cyan-500/20' 
                        : 'bg-obsidian-950 text-slate-400 hover:text-white border border-slate-800'
                    }">
                        ${g}
                    </button>
                `;
            }).join('');
        }

        function selectGenre(genre) {
            selectedGenre = genre;
            renderGenreFilters();
            renderCatalog();
        }

        function resetFilters() {
            selectedGenre = 'All';
            document.getElementById('search-input').value = '';
            document.getElementById('type-filter').value = 'all';
            document.getElementById('sort-select').value = 'newest';
            renderGenreFilters();
            renderCatalog();
        }

        function renderCatalog() {
            const query = document.getElementById('search-input').value.trim().toLowerCase();
            const typeFilter = document.getElementById('type-filter').value;
            const sortBy = document.getElementById('sort-select').value;

            let filtered = games.filter(g => {
                const matchesGenre = selectedGenre === 'All' || g.genre === selectedGenre;
                const matchesType = typeFilter === 'all' || (typeFilter === 'files' && g.hasFiles) || (typeFilter === 'web' && !g.hasFiles);
                const matchesSearch = !query || 
                    g.title.toLowerCase().includes(query) || 
                    g.tagline.toLowerCase().includes(query) || 
                    g.genre.toLowerCase().includes(query) ||
                    g.files.some(f => f.name.toLowerCase().includes(query));
                return matchesGenre && matchesType && matchesSearch;
            });

            // Sort
            filtered.sort((a, b) => {
                if (sortBy === 'players') return b.activePlayers - a.activePlayers;
                if (sortBy === 'rating') return parseFloat(calculateAvgRating(b)) - parseFloat(calculateAvgRating(a));
                return (b.createdAt || 0) - (a.createdAt || 0);
            });

            const grid = document.getElementById('games-grid');
            const empty = document.getElementById('empty-catalog');
            document.getElementById('catalog-count-label').textContent = `Showing ${filtered.length} ${filtered.length === 1 ? 'title' : 'titles'}`;

            if (games.length === 0) {
                grid.innerHTML = '';
                empty.classList.remove('hidden');
                empty.innerHTML = `
                    <div class="w-14 h-14 rounded-2xl bg-cyan-500/15 border border-cyan-500/30 text-cyan-400 flex items-center justify-center mx-auto">
                        <i data-lucide="package-plus" class="w-7 h-7"></i>
                    </div>
                    <h3 class="font-display text-lg font-bold text-white">No games published yet</h3>
                    <p class="text-sm text-slate-400 max-w-md mx-auto">The storefront catalog is currently empty. Log into the Admin Portal to publish games, upload builds, or launch browser editions.</p>
                    <button onclick="handleAdminNavClick()" class="mt-2 px-5 py-2.5 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-obsidian-950 font-bold text-sm transition inline-flex items-center gap-2">
                        <i data-lucide="shield-lock" class="w-4 h-4"></i> Open Admin Portal
                    </button>
                `;
                lucide.createIcons();
                return;
            }

            if (filtered.length === 0) {
                grid.innerHTML = '';
                empty.classList.remove('hidden');
                empty.innerHTML = `
                    <div class="w-14 h-14 rounded-2xl bg-slate-800/80 text-slate-400 flex items-center justify-center mx-auto">
                        <i data-lucide="radar" class="w-7 h-7"></i>
                    </div>
                    <h3 class="font-display text-lg font-bold text-white">No matching titles found</h3>
                    <p class="text-sm text-slate-400 max-w-md mx-auto">Try adjusting your genre filter, release type filter, or search query.</p>
                    <button onclick="resetFilters()" class="mt-2 px-4 py-2 rounded-xl bg-cyan-500/20 text-cyan-300 border border-cyan-500/40 text-sm font-medium hover:bg-cyan-500/30 transition">
                        Reset Filters
                    </button>
                `;
                lucide.createIcons();
                return;
            }

            empty.classList.add('hidden');
            grid.innerHTML = filtered.map(game => {
                const pal = THEME_PALETTES[game.theme] || THEME_PALETTES.cyan;
                const avgRating = calculateAvgRating(game);
                const fileBadge = game.hasFiles 
                    ? `<span class="px-2.5 py-1 rounded-lg bg-cyan-500/15 border border-cyan-500/30 text-cyan-300 text-[11px] font-mono flex items-center gap-1">
                         <i data-lucide="package" class="w-3 h-3"></i> ${game.files.length} ${game.files.length === 1 ? 'File' : 'Files'}
                       </span>`
                    : `<span class="px-2.5 py-1 rounded-lg bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-[11px] font-mono flex items-center gap-1">
                         <i data-lucide="globe" class="w-3 h-3"></i> Web / No File
                       </span>`;

                return `
                    <article onclick="openGameModal('${game.id}')" class="group cursor-pointer rounded-3xl glass-panel border border-slate-800/90 hover:border-cyan-500/50 overflow-hidden flex flex-col justify-between transition-all duration-300 hover:-translate-y-1 hover:shadow-xl hover:shadow-cyan-950/30">
                        <div>
                            <!-- Cover Image / Procedural Art -->
                            <div class="relative">
                                ${generateCoverMarkup(game, 'h-48')}
                                <!-- Top Overlay Badges -->
                                <div class="absolute top-3 left-3 right-3 flex items-center justify-between gap-2">
                                    <span class="px-2.5 py-1 rounded-lg text-xs font-semibold backdrop-blur-md border ${pal.badge}">
                                        ${escapeHtml(game.genre)}
                                    </span>
                                    <span class="px-2.5 py-1 rounded-lg bg-obsidian-950/85 backdrop-blur-md border border-slate-800 text-[11px] font-mono text-emerald-400 flex items-center gap-1.5">
                                        <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 live-dot"></span>
                                        ${game.activePlayers} online
                                    </span>
                                </div>
                                <!-- Bottom Version Tag -->
                                <div class="absolute bottom-3 left-3 flex items-center gap-2">
                                    <span class="px-2 py-0.5 rounded bg-obsidian-950/90 border border-slate-800 text-[11px] font-mono text-slate-300">
                                        ${escapeHtml(game.version)}
                                    </span>
                                    ${fileBadge}
                                </div>
                            </div>

                            <!-- Card Body -->
                            <div class="p-5 space-y-2.5">
                                <div class="flex items-start justify-between gap-2">
                                    <h3 class="font-display text-xl font-bold text-white group-hover:text-cyan-300 transition line-clamp-1">
                                        ${escapeHtml(game.title)}
                                    </h3>
                                    <div class="flex items-center gap-1 text-amber-400 text-xs font-mono shrink-0 bg-amber-500/10 px-2 py-1 rounded-lg border border-amber-500/20">
                                        <span>★</span>
                                        <span class="font-bold">${avgRating}</span>
                                    </div>
                                </div>
                                <p class="text-xs text-slate-400 line-clamp-2 leading-relaxed">
                                    ${escapeHtml(game.tagline)}
                                </p>
                            </div>
                        </div>

                        <!-- Card Footer -->
                        <div class="px-5 py-3.5 bg-obsidian-950/60 border-t border-slate-800/80 flex items-center justify-between text-xs">
                            <span class="text-slate-400 flex items-center gap-1.5">
                                <i data-lucide="message-square" class="w-3.5 h-3.5 text-slate-500"></i>
                                ${game.reviews.length} ${game.reviews.length === 1 ? 'review' : 'reviews'}
                            </span>
                            <span class="font-semibold text-cyan-400 group-hover:translate-x-0.5 transition-transform flex items-center gap-1">
                                ${game.hasFiles ? 'Download & Info' : 'Play & Info'}
                                <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                            </span>
                        </div>
                    </article>
                `;
            }).join('');

            lucide.createIcons();
        }

        // =========================================================================
        // 5. GAME DETAIL MODAL, REAL FILE DOWNLOADS & REVIEWS
        // =========================================================================
        function openGameModal(gameId) {
            const game = games.find(g => g.id === gameId);
            if (!game) return;
            activeModalGameId = gameId;

            // Close any running mini-game from previous modal
            closeMiniGame();

            const pal = THEME_PALETTES[game.theme] || THEME_PALETTES.cyan;
            const modal = document.getElementById('game-detail-modal');

            // Banner
            document.getElementById('modal-hero-banner').innerHTML = `
                ${generateCoverMarkup(game, 'h-full')}
                <button onclick="closeGameModal()" class="absolute top-4 right-4 p-2.5 rounded-2xl bg-obsidian-950/85 hover:bg-obsidian-800 text-white border border-slate-700 backdrop-blur-md transition z-20">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            `;

            // Badges
            document.getElementById('modal-badges').innerHTML = `
                <span class="px-3 py-1 rounded-full text-xs font-semibold border ${pal.badge}">${escapeHtml(game.genre)}</span>
                <span class="px-3 py-1 rounded-full text-xs font-mono bg-obsidian-950 text-slate-300 border border-slate-800">${escapeHtml(game.version)}</span>
                ${game.hasFiles 
                    ? `<span class="px-3 py-1 rounded-full text-xs font-mono bg-cyan-500/15 text-cyan-300 border border-cyan-500/30">Downloadable Build</span>`
                    : `<span class="px-3 py-1 rounded-full text-xs font-mono bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">Instant Web / No Files</span>`
                }
            `;

            document.getElementById('modal-title').textContent = game.title;
            document.getElementById('modal-tagline').textContent = game.tagline;
            document.getElementById('modal-description').textContent = game.description;
            document.getElementById('modal-developer').textContent = game.developer || 'Hexforge Studios';
            document.getElementById('modal-version').textContent = game.version;
            document.getElementById('modal-downloads').textContent = game.downloads.toLocaleString();
            document.getElementById('modal-player-count').textContent = game.activePlayers.toLocaleString();
            document.getElementById('modal-dist-type').textContent = game.hasFiles ? `${game.files.length} Attached File(s)` : 'Browser / Cloud Edition';

            const playBtnText = document.getElementById('modal-play-btn-text');
            playBtnText.textContent = game.hasFiles ? 'Join Live Lobby (+1 Player)' : 'Play Browser Edition';

            // Files Section
            renderModalFiles(game);

            // Reviews Section
            setReviewStars(5);
            renderModalReviews(game);

            modal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
            lucide.createIcons();
        }

        function closeGameModal() {
            closeMiniGame();
            document.getElementById('game-detail-modal').classList.add('hidden');
            document.body.style.overflow = '';
            activeModalGameId = null;
        }

        function renderModalFiles(game) {
            const container = document.getElementById('modal-files-container');
            const countLabel = document.getElementById('modal-files-count');

            if (!game.hasFiles || !game.files || game.files.length === 0) {
                countLabel.textContent = '0 files (Web / Non-File Title)';
                container.innerHTML = `
                    <div class="rounded-2xl bg-emerald-500/10 border border-emerald-500/25 p-5 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                        <div class="flex items-start gap-3.5">
                            <div class="p-2.5 rounded-xl bg-emerald-500/20 text-emerald-300 shrink-0">
                                <i data-lucide="cloud-lightning" class="w-5 h-5"></i>
                            </div>
                            <div>
                                <h4 class="font-display font-bold text-sm text-emerald-200">No Download Required — Instant Cloud &amp; Browser Edition</h4>
                                <p class="text-xs text-emerald-300/80 mt-0.5">This title has no standalone archive files. Launch directly in the Hexforge Web Runtime above.</p>
                            </div>
                        </div>
                        <button onclick="handleLaunchOrJoinGame()" class="px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-obsidian-950 font-bold text-xs shrink-0 transition">
                            Launch Now
                        </button>
                    </div>
                `;
                return;
            }

            countLabel.textContent = `${game.files.length} ${game.files.length === 1 ? 'package' : 'packages'} available`;
            container.innerHTML = game.files.map(file => `
                <div class="rounded-2xl bg-obsidian-950/90 border border-slate-800 hover:border-cyan-500/40 p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 transition">
                    <div class="flex items-center gap-3.5 min-w-0">
                        <div class="w-10 h-10 rounded-xl bg-cyan-500/15 border border-cyan-500/30 text-cyan-300 flex items-center justify-center shrink-0">
                            <i data-lucide="file-archive" class="w-5 h-5"></i>
                        </div>
                        <div class="min-w-0">
                            <div class="font-mono text-sm font-semibold text-white truncate">${escapeHtml(file.name)}</div>
                            <div class="flex items-center gap-2 text-xs text-slate-400 mt-0.5">
                                <span class="text-cyan-300">${escapeHtml(file.platform)}</span>
                                <span>•</span>
                                <span class="font-mono">${escapeHtml(file.size)}</span>
                                ${file.dataUrl ? '<span class="px-1.5 py-0.2 rounded bg-emerald-500/15 text-emerald-300 text-[10px] font-mono">Uploaded Binary</span>' : '<span class="px-1.5 py-0.2 rounded bg-slate-800 text-slate-400 text-[10px] font-mono">Verified Build</span>'}
                            </div>
                        </div>
                    </div>
                    <button onclick="downloadGameFile('${game.id}', '${file.id}')" class="px-4 py-2.5 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-obsidian-950 font-bold text-xs transition flex items-center justify-center gap-2 shrink-0 shadow-md shadow-cyan-500/15">
                        <i data-lucide="download" class="w-4 h-4"></i>
                        Download
                    </button>
                </div>
            `).join('');
        }

        // Generates a real downloadable file via Blob or triggers uploaded DataURL download
        function downloadGameFile(gameId, fileId) {
            const game = games.find(g => g.id === gameId);
            if (!game) return;
            const file = game.files.find(f => f.id === fileId);
            if (!file) return;

            // Increment download counter
            game.downloads = (Number(game.downloads) || 0) + 1;
            saveGames();
            document.getElementById('modal-downloads').textContent = game.downloads.toLocaleString();
            renderAllStorefront();

            // Trigger real browser file download
            const link = document.createElement('a');
            if (file.dataUrl) {
                link.href = file.dataUrl;
            } else {
                const manifestContent = [
                    `====================================================`,
                    `HEXFORGE GAMES - OFFICIAL RELEASE PACKAGE MANIFEST`,
                    `====================================================`,
                    `Title:       ${game.title}`,
                    `Version:     ${game.version}`,
                    `Genre:       ${game.genre}`,
                    `Package:     ${file.name}`,
                    `Platform:    ${file.platform}`,
                    `Listed Size: ${file.size}`,
                    `Timestamp:   ${new Date().toISOString()}`,
                    `----------------------------------------------------`,
                    `Description:`,
                    `${game.description}`,
                    `----------------------------------------------------`,
                    `Thank you for downloading from Hexforge Games!`
                ].join('\n');
                const blob = new Blob([manifestContent], { type: 'text/plain;charset=utf-8' });
                link.href = URL.createObjectURL(blob);
            }

            link.download = file.name;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);

            showToast(`Downloading ${file.name}...`, 'cyan');
        }

        // =========================================================================
        // 6. INTERACTIVE WEB MINI-GAME RUNTIME & LIVE SESSION JOIN
        // =========================================================================
        function handleLaunchOrJoinGame() {
            const game = games.find(g => g.id === activeModalGameId);
            if (!game) return;

            // Increment active player count
            game.activePlayers = (Number(game.activePlayers) || 0) + 1;
            saveGames();
            document.getElementById('modal-player-count').textContent = game.activePlayers.toLocaleString();
            renderAllStorefront();

            if (!game.hasFiles) {
                startWebMiniGame(game);
            } else {
                showToast(`Joined active ${game.title} telemetry session! (+1 Active Player)`, 'emerald');
            }
        }

        function startWebMiniGame(game) {
            const box = document.getElementById('web-game-player-box');
            const canvas = document.getElementById('mini-game-canvas');
            const titleEl = document.getElementById('mini-game-title');
            const scoreEl = document.getElementById('mini-game-score');
            const instrEl = document.getElementById('mini-game-instructions');

            box.classList.remove('hidden');
            titleEl.textContent = `${game.title.toUpperCase()} — LIVE WEB RUNTIME`;
            miniGameScore = 0;
            scoreEl.textContent = '0';

            // Size canvas cleanly
            canvas.width = canvas.parentElement.clientWidth || 640;
            canvas.height = 256;
            const ctx = canvas.getContext('2d');

            const mode = game.playableType || 'hex-breaker';
            instrEl.textContent = mode === 'cyber-reflex'
                ? 'CYBER REFLEX MODE: Click or tap the glowing amber neural nodes before they decay!'
                : 'HEX BREAKER ARCADE: Click or tap the drifting cyan energy hexagons to shatter them!';

            // Spawn targets
            miniGameTargets = [];
            for (let i = 0; i < 6; i++) {
                miniGameTargets.push(spawnTarget(canvas.width, canvas.height, mode));
            }

            const handleCanvasTap = (e) => {
                const rect = canvas.getBoundingClientRect();
                const clientX = e.touches ? e.touches[0].clientX : e.clientX;
                const clientY = e.touches ? e.touches[0].clientY : e.clientY;
                const x = (clientX - rect.left) * (canvas.width / rect.width);
                const y = (clientY - rect.top) * (canvas.height / rect.height);

                for (let i = miniGameTargets.length - 1; i >= 0; i--) {
                    const t = miniGameTargets[i];
                    const dist = Math.hypot(x - t.x, y - t.y);
                    if (dist <= t.r + 8) {
                        miniGameScore += 100;
                        scoreEl.textContent = miniGameScore.toLocaleString();
                        miniGameTargets[i] = spawnTarget(canvas.width, canvas.height, mode);
                        break;
                    }
                }
            };

            canvas.onclick = handleCanvasTap;
            canvas.ontouchstart = (e) => { e.preventDefault(); handleCanvasTap(e); };

            if (miniGameLoopId) cancelAnimationFrame(miniGameLoopId);

            function loop() {
                ctx.fillStyle = '#090d16';
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                // Subtle grid
                ctx.strokeStyle = 'rgba(6, 182, 212, 0.08)';
                ctx.lineWidth = 1;
                for (let gx = 0; gx < canvas.width; gx += 32) {
                    ctx.beginPath(); ctx.moveTo(gx, 0); ctx.lineTo(gx, canvas.height); ctx.stroke();
                }

                miniGameTargets.forEach(t => {
                    t.x += t.vx;
                    t.y += t.vy;
                    if (t.x < t.r || t.x > canvas.width - t.r) t.vx *= -1;
                    if (t.y < t.r || t.y > canvas.height - t.r) t.vy *= -1;

                    // Draw Hexagon Target
                    ctx.save();
                    ctx.translate(t.x, t.y);
                    ctx.beginPath();
                    for (let s = 0; s < 6; s++) {
                        const ang = (Math.PI / 3) * s;
                        const px = Math.cos(ang) * t.r;
                        const py = Math.sin(ang) * t.r;
                        if (s === 0) ctx.moveTo(px, py);
                        else ctx.lineTo(px, py);
                    }
                    ctx.closePath();
                    ctx.fillStyle = mode === 'cyber-reflex' ? 'rgba(245, 158, 11, 0.25)' : 'rgba(6, 182, 212, 0.25)';
                    ctx.fill();
                    ctx.lineWidth = 2.5;
                    ctx.strokeStyle = mode === 'cyber-reflex' ? '#fbbf24' : '#22d3ee';
                    ctx.stroke();

                    ctx.fillStyle = '#ffffff';
                    ctx.beginPath();
                    ctx.arc(0, 0, 4, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.restore();
                });

                miniGameLoopId = requestAnimationFrame(loop);
            }
            loop();
        }

        function spawnTarget(w, h, mode) {
            const speed = mode === 'cyber-reflex' ? 2.6 : 1.6;
            return {
                x: 40 + Math.random() * (w - 80),
                y: 40 + Math.random() * (h - 80),
                r: 22,
                vx: (Math.random() - 0.5) * speed * 2,
                vy: (Math.random() - 0.5) * speed * 2
            };
        }

        function closeMiniGame() {
            if (miniGameLoopId) {
                cancelAnimationFrame(miniGameLoopId);
                miniGameLoopId = null;
            }
            const box = document.getElementById('web-game-player-box');
            if (box) box.classList.add('hidden');
        }

        // =========================================================================
        // 7. RATINGS, REVIEWS & COMMENTS SYSTEM
        // =========================================================================
        function calculateAvgRating(game) {
            if (!game.reviews || game.reviews.length === 0) return '0.0';
            const sum = game.reviews.reduce((acc, r) => acc + Number(r.rating), 0);
            return (sum / game.reviews.length).toFixed(1);
        }

        function setReviewStars(count) {
            selectedReviewStars = count;
            document.getElementById('selected-star-label').textContent = `${count} / 5 Stars`;
            document.querySelectorAll('.star-btn').forEach(btn => {
                const val = Number(btn.dataset.star);
                if (val <= count) {
                    btn.classList.add('bg-amber-500/20', 'border-amber-500/50', 'text-amber-400');
                    btn.classList.remove('text-slate-600');
                } else {
                    btn.classList.remove('bg-amber-500/20', 'border-amber-500/50', 'text-amber-400');
                    btn.classList.add('text-slate-600');
                }
            });
        }

        function handleAddReview(e) {
            e.preventDefault();
            const game = games.find(g => g.id === activeModalGameId);
            if (!game) return;

            const author = document.getElementById('review-author').value.trim();
            const text = document.getElementById('review-text').value.trim();
            if (!author || !text) return;

            game.reviews.unshift({
                id: 'rev-' + Date.now(),
                author,
                rating: selectedReviewStars,
                text,
                date: 'Just now',
                likes: 0
            });

            saveGames();
            document.getElementById('review-text').value = '';
            renderModalReviews(game);
            renderAllStorefront();
            showToast('Review published! Thank you for your feedback.', 'emerald');
        }

        function likeReview(reviewId) {
            const game = games.find(g => g.id === activeModalGameId);
            if (!game) return;
            const rev = game.reviews.find(r => r.id === reviewId);
            if (rev) {
                rev.likes = (rev.likes || 0) + 1;
                saveGames();
                renderModalReviews(game);
            }
        }

        function renderModalReviews(game) {
            const avg = calculateAvgRating(game);
            document.getElementById('modal-avg-rating').textContent = avg;
            document.getElementById('modal-review-count').textContent = `${game.reviews.length} ${game.reviews.length === 1 ? 'review' : 'reviews'}`;
            const fullStars = Math.round(parseFloat(avg));
            document.getElementById('modal-stars-display').textContent = '★'.repeat(fullStars) + '☆'.repeat(5 - fullStars);

            const list = document.getElementById('modal-reviews-list');
            if (!game.reviews || game.reviews.length === 0) {
                list.innerHTML = `<div class="text-center py-6 text-xs text-slate-500">No reviews yet. Be the first player to rate this release!</div>`;
                return;
            }

            list.innerHTML = game.reviews.map(rev => `
                <div class="rounded-2xl bg-obsidian-950/70 border border-slate-800/80 p-4 space-y-2">
                    <div class="flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2.5">
                            <div class="w-7 h-7 rounded-lg bg-cyan-500/20 border border-cyan-500/30 text-cyan-300 font-display font-bold text-xs flex items-center justify-center uppercase">
                                ${escapeHtml(rev.author.slice(0, 2))}
                            </div>
                            <div>
                                <span class="text-xs font-bold text-white">${escapeHtml(rev.author)}</span>
                                <span class="text-[11px] text-slate-500 ml-2">${escapeHtml(rev.date)}</span>
                            </div>
                        </div>
                        <div class="text-amber-400 text-xs tracking-wider">
                            ${'★'.repeat(rev.rating)}${'☆'.repeat(5 - rev.rating)}
                        </div>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">${escapeHtml(rev.text)}</p>
                    <div class="flex items-center justify-end">
                        <button onclick="likeReview('${rev.id}')" class="text-[11px] text-slate-400 hover:text-cyan-300 flex items-center gap-1 px-2 py-1 rounded-lg bg-obsidian-900 border border-slate-800 transition">
                            <i data-lucide="thumbs-up" class="w-3 h-3"></i> Helpful (${rev.likes || 0})
                        </button>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        // =========================================================================
        // 8. ADMIN AUTHENTICATION & VIEW ROUTING
        // =========================================================================
        function switchView(viewName) {
            const storeView = document.getElementById('view-storefront');
            const adminView = document.getElementById('view-admin');
            const btnStore = document.getElementById('nav-btn-store');
            const btnAdmin = document.getElementById('nav-btn-admin');

            if (viewName === 'admin') {
                if (!isAdminUnlocked) {
                    openAdminLoginModal();
                    return;
                }
                storeView.classList.add('hidden');
                adminView.classList.remove('hidden');
                btnAdmin.classList.add('border-amber-500/60', 'bg-amber-500/15', 'text-amber-300');
                btnStore.classList.remove('bg-cyan-500/15', 'text-cyan-300', 'border-cyan-500/30');
                renderAdminDashboard();
            } else {
                adminView.classList.add('hidden');
                storeView.classList.remove('hidden');
                btnStore.classList.add('bg-cyan-500/15', 'text-cyan-300', 'border-cyan-500/30');
                btnAdmin.classList.remove('border-amber-500/60', 'bg-amber-500/15', 'text-amber-300');
                renderAllStorefront();
            }
            lucide.createIcons();
        }

        function handleAdminNavClick() {
            if (isAdminUnlocked) {
                switchView('admin');
            } else {
                openAdminLoginModal();
            }
        }

        function openAdminLoginModal() {
            document.getElementById('admin-password-input').value = '';
            document.getElementById('admin-login-error').classList.add('hidden');
            document.getElementById('admin-login-modal').classList.remove('hidden');
            setTimeout(() => document.getElementById('admin-password-input').focus(), 100);
        }

        function closeAdminLoginModal() {
            document.getElementById('admin-login-modal').classList.add('hidden');
        }

        function handleAdminLogin(e) {
            e.preventDefault();
            const entered = document.getElementById('admin-password-input').value;
            if (entered === adminPassword) {
                isAdminUnlocked = true;
                document.getElementById('admin-unlocked-badge').classList.remove('hidden');
                closeAdminLoginModal();
                showToast('Admin Console Unlocked!', 'amber');
                switchView('admin');
            } else {
                document.getElementById('admin-login-error').classList.remove('hidden');
            }
        }

        function lockAdminSession() {
            isAdminUnlocked = false;
            document.getElementById('admin-unlocked-badge').classList.add('hidden');
            showToast('Admin Console locked.', 'cyan');
            switchView('storefront');
        }

        function openChangePasswordModal() {
            document.getElementById('new-admin-pass').value = '';
            document.getElementById('change-password-modal').classList.remove('hidden');
        }

        function closeChangePasswordModal() {
            document.getElementById('change-password-modal').classList.add('hidden');
        }

        function handleUpdateAdminPassword(e) {
            e.preventDefault();
            const newPass = document.getElementById('new-admin-pass').value.trim();
            if (newPass.length < 4) return;
            adminPassword = newPass;
            localStorage.setItem(STORAGE_KEY_PASS, adminPassword);
            closeChangePasswordModal();
            showToast('Studio admin password updated!', 'emerald');
        }

        // =========================================================================
        // 9. ADMIN DASHBOARD: PUBLISHING, FILE ATTACHMENTS & MANAGEMENT
        // =========================================================================
        function renderAdminDashboard() {
            // Analytics KPIs
            const totalGames = games.length;
            const totalDownloads = games.reduce((sum, g) => sum + (Number(g.downloads) || 0), 0);
            const totalPlayers = games.reduce((sum, g) => sum + (Number(g.activePlayers) || 0), 0);
            const ratedGames = games.filter(g => g.reviews && g.reviews.length > 0);
            const avgGlobalRating = ratedGames.length 
                ? (ratedGames.reduce((sum, g) => sum + parseFloat(calculateAvgRating(g)), 0) / ratedGames.length).toFixed(2)
                : '0.00';

            document.getElementById('admin-analytics-grid').innerHTML = `
                <div class="glass-panel rounded-2xl p-4 border border-slate-800">
                    <div class="text-xs text-slate-400">Published Titles</div>
                    <div class="font-display text-2xl font-bold text-white mt-1">${totalGames}</div>
                    <div class="text-[11px] font-mono text-cyan-400 mt-1">${games.filter(g => g.hasFiles).length} File Builds • ${games.filter(g => !g.hasFiles).length} Web</div>
                </div>
                <div class="glass-panel rounded-2xl p-4 border border-slate-800">
                    <div class="text-xs text-slate-400">Total Downloads</div>
                    <div class="font-display text-2xl font-bold text-cyan-300 mt-1">${totalDownloads.toLocaleString()}</div>
                    <div class="text-[11px] font-mono text-slate-500 mt-1">Across all archives</div>
                </div>
                <div class="glass-panel rounded-2xl p-4 border border-slate-800">
                    <div class="text-xs text-slate-400">Active Players Now</div>
                    <div class="font-display text-2xl font-bold text-emerald-400 mt-1">${totalPlayers.toLocaleString()}</div>
                    <div class="text-[11px] font-mono text-emerald-500/80 mt-1">Live telemetry</div>
                </div>
                <div class="glass-panel rounded-2xl p-4 border border-slate-800">
                    <div class="text-xs text-slate-400">Studio Avg Rating</div>
                    <div class="font-display text-2xl font-bold text-amber-400 mt-1">★ ${avgGlobalRating}</div>
                    <div class="text-[11px] font-mono text-slate-500 mt-1">Community score</div>
                </div>
            `;

            // Existing Catalog List
            const list = document.getElementById('admin-games-list');
            if (games.length === 0) {
                list.innerHTML = `
                    <div class="rounded-2xl bg-obsidian-950/70 border border-slate-800/80 p-8 text-center space-y-2">
                        <div class="w-10 h-10 rounded-xl bg-slate-800/80 text-slate-400 flex items-center justify-center mx-auto">
                            <i data-lucide="folder-open" class="w-5 h-5"></i>
                        </div>
                        <div class="text-sm font-display font-bold text-slate-300">No Games in Catalog</div>
                        <p class="text-xs text-slate-500">Use the publisher form on the left to add your first game release.</p>
                    </div>
                `;
                lucide.createIcons();
                return;
            }
            list.innerHTML = games.map(g => `
                <div class="rounded-2xl bg-obsidian-950/90 border border-slate-800 p-4 space-y-3">
                    <div class="flex items-start justify-between gap-2">
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="font-display font-bold text-sm text-white">${escapeHtml(g.title)}</span>
                                ${g.featured ? '<span class="px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 text-[10px] font-mono">FEATURED</span>' : ''}
                            </div>
                            <div class="text-[11px] font-mono text-slate-400 mt-0.5">
                                ${escapeHtml(g.genre)} • ${escapeHtml(g.version)} • ${g.hasFiles ? `${g.files.length} file(s)` : 'Web/No-File'}
                            </div>
                        </div>
                        <div class="flex items-center gap-1">
                            <button onclick="toggleFeaturedGame('${g.id}')" title="Set as Featured Hero" class="p-1.5 rounded-lg bg-obsidian-900 hover:bg-amber-500/20 text-slate-400 hover:text-amber-300 border border-slate-800 transition">
                                <i data-lucide="star" class="w-3.5 h-3.5"></i>
                            </button>
                            <button onclick="deleteGame('${g.id}')" title="Delete Game" class="p-1.5 rounded-lg bg-obsidian-900 hover:bg-rose-500/20 text-slate-400 hover:text-rose-400 border border-slate-800 transition">
                                <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Quick Live Player Adjust & File Management -->
                    <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-slate-800/80 text-xs">
                        <div class="flex items-center gap-1.5">
                            <span class="text-slate-400">Players:</span>
                            <button onclick="adjustAdminPlayers('${g.id}', -10)" class="px-2 py-0.5 rounded bg-obsidian-900 border border-slate-800 text-slate-300 hover:text-white">-10</button>
                            <span class="font-mono text-emerald-400 font-bold px-1">${g.activePlayers}</span>
                            <button onclick="adjustAdminPlayers('${g.id}', 10)" class="px-2 py-0.5 rounded bg-obsidian-900 border border-slate-800 text-slate-300 hover:text-white">+10</button>
                        </div>
                        <button onclick="openAdminAddFileModal('${g.id}')" class="px-2.5 py-1 rounded-lg bg-cyan-500/15 hover:bg-cyan-500/25 text-cyan-300 border border-cyan-500/30 font-medium flex items-center gap-1 transition">
                            <i data-lucide="file-plus" class="w-3 h-3"></i> + Attach File
                        </button>
                    </div>

                    <!-- Attached Files Mini-List -->
                    ${g.files && g.files.length > 0 ? `
                        <div class="space-y-1 pt-1">
                            ${g.files.map(f => `
                                <div class="flex items-center justify-between text-[11px] font-mono bg-obsidian-900 px-2.5 py-1.5 rounded-lg border border-slate-800/80">
                                    <span class="text-slate-300 truncate max-w-[200px]">${escapeHtml(f.name)}</span>
                                    <button onclick="removeFileFromGame('${g.id}', '${f.id}')" class="text-rose-400 hover:text-rose-300 ml-2">Remove</button>
                                </div>
                            `).join('')}
                        </div>
                    ` : ''}
                </div>
            `).join('');
            lucide.createIcons();
        }

        function confirmClearCatalog() {
            games = [];
            saveGames();
            renderAdminDashboard();
            renderAllStorefront();
            showToast('All games removed from the storefront catalog.', 'cyan');
        }

        function setPublishMode(mode) {
            publishMode = mode;
            const btnFiles = document.getElementById('mode-files-btn');
            const btnWeb = document.getElementById('mode-web-btn');
            const secFiles = document.getElementById('publish-files-section');
            const secWeb = document.getElementById('publish-web-section');

            if (mode === 'files') {
                btnFiles.className = 'px-3 py-1.5 rounded-lg text-xs font-medium bg-cyan-500 text-obsidian-950 font-semibold transition';
                btnWeb.className = 'px-3 py-1.5 rounded-lg text-xs font-medium text-slate-400 hover:text-white transition';
                secFiles.classList.remove('hidden');
                secWeb.classList.add('hidden');
            } else {
                btnWeb.className = 'px-3 py-1.5 rounded-lg text-xs font-medium bg-emerald-500 text-obsidian-950 font-semibold transition';
                btnFiles.className = 'px-3 py-1.5 rounded-lg text-xs font-medium text-slate-400 hover:text-white transition';
                secWeb.classList.remove('hidden');
                secFiles.classList.add('hidden');
            }
        }

        function handleCoverImageSelect(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                stagedCoverDataUrl = reader.result;
                document.getElementById('cover-upload-status').textContent = `Loaded: ${file.name}`;
                document.getElementById('cover-upload-status').classList.add('text-emerald-400');
            };
            reader.readAsDataURL(file);
        }

        function handleLocalFilesAttached(e) {
            const fileList = Array.from(e.target.files);
            fileList.forEach(file => {
                const sizeMB = file.size > 1024 * 1024 
                    ? `${(file.size / (1024 * 1024)).toFixed(2)} MB` 
                    : `${Math.max(1, Math.round(file.size / 1024))} KB`;

                const reader = new FileReader();
                reader.onload = () => {
                    stagedFiles.push({
                        id: 'f-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                        name: file.name,
                        platform: 'Uploaded File',
                        size: sizeMB,
                        dataUrl: file.size <= 3 * 1024 * 1024 ? reader.result : null // Store binary up to 3MB cleanly in localStorage
                    });
                    renderStagedFiles();
                };
                reader.readAsDataURL(file);
            });
        }

        function addDraftCustomFile() {
            const nameInput = document.getElementById('draft-file-name');
            const platInput = document.getElementById('draft-file-platform');
            const sizeInput = document.getElementById('draft-file-size');

            const name = nameInput.value.trim();
            if (!name) {
                showToast('Please enter a file name first.', 'amber');
                return;
            }

            stagedFiles.push({
                id: 'f-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                name,
                platform: platInput.value.trim() || 'Windows / Mac',
                size: sizeInput.value.trim() || '128 MB',
                dataUrl: null
            });

            nameInput.value = '';
            platInput.value = '';
            sizeInput.value = '';
            renderStagedFiles();
        }

        function removeStagedFile(id) {
            stagedFiles = stagedFiles.filter(f => f.id !== id);
            renderStagedFiles();
        }

        function renderStagedFiles() {
            const container = document.getElementById('staged-files-list');
            if (stagedFiles.length === 0) {
                container.innerHTML = `<div class="text-[11px] font-mono text-slate-500 italic">No files staged yet. Add local files or virtual release packages above.</div>`;
                return;
            }
            container.innerHTML = stagedFiles.map(f => `
                <div class="flex items-center justify-between px-3 py-2 rounded-xl bg-obsidian-900 border border-slate-800 text-xs">
                    <div class="flex items-center gap-2 min-w-0">
                        <i data-lucide="file-check" class="w-4 h-4 text-emerald-400 shrink-0"></i>
                        <span class="font-mono text-white truncate">${escapeHtml(f.name)}</span>
                        <span class="text-slate-400 shrink-0">(${escapeHtml(f.platform)} • ${escapeHtml(f.size)})</span>
                    </div>
                    <button type="button" onclick="removeStagedFile('${f.id}')" class="text-rose-400 hover:text-rose-300 text-xs ml-2">Remove</button>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function handlePublishGame(e) {
            e.preventDefault();

            const title = document.getElementById('pub-title').value.trim();
            const genre = document.getElementById('pub-genre').value;
            const tagline = document.getElementById('pub-tagline').value.trim();
            const description = document.getElementById('pub-description').value.trim();
            const version = document.getElementById('pub-version').value.trim() || 'v1.0.0';
            const players = parseInt(document.getElementById('pub-players').value, 10) || 1;
            const theme = document.getElementById('pub-theme').value;
            const featured = document.getElementById('pub-featured').checked;
            const playableType = document.getElementById('pub-playable-type').value;

            const hasFiles = publishMode === 'files';
            let finalFiles = [];
            if (hasFiles) {
                finalFiles = stagedFiles.length > 0 
                    ? [...stagedFiles] 
                    : [{ id: 'f-' + Date.now(), name: `${title.replace(/\s+/g, '_')}_${version}_Build.zip`, platform: 'Windows / Mac', size: '310 MB', dataUrl: null }];
            }

            if (featured) {
                games.forEach(g => g.featured = false);
            }

            const newGame = {
                id: 'game-' + Date.now(),
                title,
                tagline,
                description,
                genre,
                developer: 'Hexforge Studios',
                version,
                theme,
                coverImage: stagedCoverDataUrl,
                featured,
                hasFiles,
                playableType: hasFiles ? null : playableType,
                activePlayers: players,
                downloads: 0,
                createdAt: Date.now(),
                files: finalFiles,
                reviews: []
            };

            games.unshift(newGame);
            saveGames();

            // Reset Form
            document.getElementById('publish-game-form').reset();
            stagedFiles = [];
            stagedCoverDataUrl = null;
            document.getElementById('cover-upload-status').textContent = 'Default Procedural Cover';
            document.getElementById('cover-upload-status').classList.remove('text-emerald-400');
            setPublishMode('files');
            renderStagedFiles();
            renderAdminDashboard();
            renderAllStorefront();

            showToast(`"${title}" is now live on Hexforge Games!`, 'emerald');
        }

        function toggleFeaturedGame(gameId) {
            games.forEach(g => g.featured = (g.id === gameId));
            saveGames();
            renderAdminDashboard();
            renderAllStorefront();
            showToast('Updated Featured Hero Showcase!', 'amber');
        }

        function adjustAdminPlayers(gameId, delta) {
            const game = games.find(g => g.id === gameId);
            if (!game) return;
            game.activePlayers = Math.max(0, (Number(game.activePlayers) || 0) + delta);
            saveGames();
            renderAdminDashboard();
            renderAllStorefront();
        }

        function deleteGame(gameId) {
            games = games.filter(g => g.id !== gameId);
            saveGames();
            renderAdminDashboard();
            renderAllStorefront();
            showToast('Game removed from storefront.', 'rose');
        }

        function removeFileFromGame(gameId, fileId) {
            const game = games.find(g => g.id === gameId);
            if (!game) return;
            game.files = game.files.filter(f => f.id !== fileId);
            if (game.files.length === 0) game.hasFiles = false;
            saveGames();
            renderAdminDashboard();
            renderAllStorefront();
            showToast('File removed from release.', 'cyan');
        }

        function openAdminAddFileModal(gameId) {
            const game = games.find(g => g.id === gameId);
            if (!game) return;
            pendingAppendFileDataUrl = null;
            document.getElementById('add-file-game-id').value = gameId;
            document.getElementById('add-file-target-title').textContent = game.title;
            document.getElementById('append-file-name').value = '';
            document.getElementById('append-file-platform').value = '';
            document.getElementById('append-file-size').value = '';
            document.getElementById('append-real-file').value = '';
            document.getElementById('admin-add-file-modal').classList.remove('hidden');
        }

        function closeAdminAddFileModal() {
            document.getElementById('admin-add-file-modal').classList.add('hidden');
        }

        function handleAppendLocalFileSelect(e) {
            const file = e.target.files[0];
            if (!file) return;
            document.getElementById('append-file-name').value = file.name;
            document.getElementById('append-file-platform').value = 'Uploaded File';
            document.getElementById('append-file-size').value = file.size > 1024 * 1024
                ? `${(file.size / (1024 * 1024)).toFixed(2)} MB`
                : `${Math.max(1, Math.round(file.size / 1024))} KB`;

            const reader = new FileReader();
            reader.onload = () => {
                if (file.size <= 3 * 1024 * 1024) pendingAppendFileDataUrl = reader.result;
            };
            reader.readAsDataURL(file);
        }

        function handleAdminAppendFile(e) {
            e.preventDefault();
            const gameId = document.getElementById('add-file-game-id').value;
            const game = games.find(g => g.id === gameId);
            if (!game) return;

            const name = document.getElementById('append-file-name').value.trim();
            const platform = document.getElementById('append-file-platform').value.trim();
            const size = document.getElementById('append-file-size').value.trim();

            game.hasFiles = true;
            game.files.push({
                id: 'f-' + Date.now(),
                name,
                platform,
                size,
                dataUrl: pendingAppendFileDataUrl
            });

            saveGames();
            closeAdminAddFileModal();
            renderAdminDashboard();
            renderAllStorefront();
            showToast(`Attached ${name} to ${game.title}!`, 'emerald');
        }

        function confirmResetDemoData() {
            games = JSON.parse(JSON.stringify(DEFAULT_GAMES));
            saveGames();
            renderAdminDashboard();
            renderAllStorefront();
            showToast('Storefront catalog restored to default demo state.', 'cyan');
        }

        // =========================================================================
        // 10. UTILITIES & TOAST NOTIFICATIONS
        // =========================================================================
        function escapeHtml(str) {
            if (!str) return '';
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function showToast(message, accent = 'cyan') {
            const container = document.getElementById('toast-container');
            const colors = {
                cyan: 'border-cyan-500/50 bg-obsidian-900 text-cyan-200',
                emerald: 'border-emerald-500/50 bg-obsidian-900 text-emerald-200',
                amber: 'border-amber-500/50 bg-obsidian-900 text-amber-200',
                rose: 'border-rose-500/50 bg-obsidian-900 text-rose-200'
            };

            const toast = document.createElement('div');
            toast.className = `pointer-events-auto px-4 py-3 rounded-2xl border shadow-xl backdrop-blur-md text-xs font-medium flex items-center gap-2.5 transition-all duration-300 ${colors[accent] || colors.cyan}`;
            toast.innerHTML = `<span class="w-2 h-2 rounded-full bg-current"></span><span>${escapeHtml(message)}</span>`;
            container.appendChild(toast);

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(8px)';
                setTimeout(() => toast.remove(), 300);
            }, 3400);
        }

        // Close modals on Escape key
        window.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                closeGameModal();
                closeAdminLoginModal();
                closeChangePasswordModal();
                closeAdminAddFileModal();
            }
        });

        window.onload = initApp;
    </script>
</body>
</html>
