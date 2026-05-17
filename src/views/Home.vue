<template>
  <div class="home">
    <!-- Hero + Connection (always side-by-side) -->
    <div class="top-section">
      <section class="hero">
        <div class="hero-backdrop">
          <div class="hero-gradient"></div>
          <div class="hero-noise"></div>
        </div>

        <div class="hero-equalizer">
          <svg class="eq-svg" viewBox="0 0 170 100" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg">
            <rect class="eq-bar" x="2"   y="30" width="4" height="70" rx="2" />
            <rect class="eq-bar" x="9"   y="22" width="4" height="78" rx="2" />
            <rect class="eq-bar" x="16"  y="38" width="4" height="62" rx="2" />
            <rect class="eq-bar" x="23"  y="15" width="4" height="85" rx="2" />
            <rect class="eq-bar" x="30"  y="42" width="4" height="58" rx="2" />
            <rect class="eq-bar" x="37"  y="10" width="4" height="90" rx="2" />
            <rect class="eq-bar" x="44"  y="28" width="4" height="72" rx="2" />
            <rect class="eq-bar" x="51"  y="45" width="4" height="55" rx="2" />
            <rect class="eq-bar" x="58"  y="18" width="4" height="82" rx="2" />
            <rect class="eq-bar" x="65"  y="35" width="4" height="65" rx="2" />
            <rect class="eq-bar" x="72"  y="8"  width="4" height="92" rx="2" />
            <rect class="eq-bar" x="79"  y="48" width="4" height="52" rx="2" />
            <rect class="eq-bar" x="86"  y="25" width="4" height="75" rx="2" />
            <rect class="eq-bar" x="93"  y="40" width="4" height="60" rx="2" />
            <rect class="eq-bar" x="100" y="12" width="4" height="88" rx="2" />
            <rect class="eq-bar" x="107" y="32" width="4" height="68" rx="2" />
            <rect class="eq-bar" x="114" y="50" width="4" height="50" rx="2" />
            <rect class="eq-bar" x="121" y="20" width="4" height="80" rx="2" />
            <rect class="eq-bar" x="128" y="44" width="4" height="56" rx="2" />
            <rect class="eq-bar" x="135" y="6"  width="4" height="94" rx="2" />
            <rect class="eq-bar" x="142" y="36" width="4" height="64" rx="2" />
            <rect class="eq-bar" x="149" y="26" width="4" height="74" rx="2" />
            <rect class="eq-bar" x="156" y="52" width="4" height="48" rx="2" />
            <rect class="eq-bar" x="163" y="16" width="4" height="84" rx="2" />
          </svg>
        </div>

        <div class="hero-inner">
          <h1 class="hero-title">Your playlists.<br>Downloaded.</h1>
          <p class="hero-lead">Connect to your local Plex server and download your music playlists quickly.</p>
        </div>
      </section>

      <section class="connection-wrap">
        <div class="card connection-card">
          <div class="card-head">
            <h2 class="card-head-title">
              <Server class="card-head-icon" />
              Plex Server
            </h2>
          </div>

          <div class="form-stack">
            <div class="field">
              <label for="plexUrl" class="field-label">Local Plex Server URL</label>
              <input
                id="plexUrl"
                v-model="plexConfig.url"
                type="text"
                placeholder="http://192.168.1.100:32400"
                class="form-input"
              />
            </div>

            <div class="field">
              <label for="plexToken" class="field-label">Plex Token</label>
              <input
                id="plexToken"
                v-model="plexConfig.token"
                type="password"
                placeholder="Your Plex token"
                class="form-input"
              />
              <span class="field-hint">
                Find it in Plex Web → Settings → General → Advanced
              </span>
            </div>
          </div>

          <button
            @click="testConnection"
            :disabled="!plexConfig.url || !plexConfig.token || connecting"
            class="btn btn-primary btn-full"
          >
            <Loader2 v-if="connecting" class="icon spinning" />
            <span v-else>Connect</span>
          </button>

          <div v-if="connectionStatus" class="status-badge" :class="'status-' + connectionStatus.type">
            <CheckCircle2 v-if="connectionStatus.type === 'success'" class="icon-sm" />
            <AlertCircle v-else class="icon-sm" />
            {{ connectionStatus.message }}
          </div>
        </div>
      </section>
    </div>

    <!-- Playlists -->
    <section v-if="isConnected" class="playlists-section" style="animation: fadeInUp 0.5s ease both;">
      <div class="section-bar">
        <h2 class="section-title">Music Playlists</h2>
        <div class="section-actions">
          <button @click="clearCache" class="btn btn-ghost btn-sm" title="Clear cache">
            <Trash2 class="icon-sm" />
          </button>
          <button
            @click="loadPlaylists(true)"
            :disabled="loadingPlaylists"
            class="btn btn-ghost btn-sm"
            title="Refresh"
          >
            <Loader2 v-if="loadingPlaylists" class="icon-sm spinning" />
            <RefreshCw v-else class="icon-sm" />
          </button>
        </div>
      </div>

      <div v-if="loadingPlaylists" class="loading-block">
        <div class="spinner-ring"></div>
        <p>Loading playlists…</p>
      </div>

      <div v-else>
        <div v-if="cacheStatus" class="cache-chip">
          <Clock class="icon-xs" />
          {{ cacheStatus }}
        </div>

        <div v-if="playlists.length === 0" class="empty-block">
          <Music class="empty-icon" />
          <p>No music playlists found on your Plex server.</p>
        </div>

        <div v-else class="playlist-grid">
          <div
            v-for="playlist in playlists"
            :key="playlist.ratingKey"
            class="playlist-tile"
            @click="viewPlaylist(playlist.ratingKey)"
          >
            <div class="tile-art">
              <div class="art-gradient" :style="artGradient(playlist.ratingKey)"></div>
              <Music class="art-icon" />
            </div>
            <div class="tile-body">
              <h3 class="tile-title">{{ playlist.title }}</h3>
              <p class="tile-meta">{{ playlist.leafCount }} tracks · {{ playlist.libraryName }}</p>
            </div>
            <ChevronRight class="tile-chevron" />
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import { ref, reactive, nextTick } from 'vue'
import { useRouter } from 'vue-router'
import { PlexAPI } from '../services/plexApi'
import {
  Trash2, RefreshCw, Loader2, Music, ChevronRight,
  Server, CheckCircle2, AlertCircle, Clock
} from 'lucide-vue-next'

export default {
  name: 'Home',
  components: {
    Trash2, RefreshCw, Loader2, Music, ChevronRight,
    Server, CheckCircle2, AlertCircle, Clock
  },
  setup() {
    const router = useRouter()
    const connecting = ref(false)
    const isConnected = ref(false)
    const loadingPlaylists = ref(false)
    const playlists = ref([])
    const connectionStatus = ref(null)
    const cacheStatus = ref(null)

    const plexConfig = reactive({
      url: localStorage.getItem('plexUrl') || '',
      token: localStorage.getItem('plexToken') || ''
    })

    const artGradient = (key) => {
      // Deterministic pseudo-random warm gradients
      const hues = [25, 35, 15, 45, 30, 20, 40, 28]
      const h = hues[key.length % hues.length]
      return {
        background: `linear-gradient(135deg, hsl(${h}, 70%, 55%) 0%, hsl(${h + 15}, 60%, 35%) 100%)`
      }
    }

    const loadPlaylists = async (forceRefresh = false) => {
      loadingPlaylists.value = true
      cacheStatus.value = null
      try {
        if (!forceRefresh) {
          const cached = localStorage.getItem('plexPlaylistsCache')
          const ts = localStorage.getItem('plexPlaylistsCacheTimestamp')
          if (cached && ts) {
            const age = Date.now() - parseInt(ts)
            if (age < 30 * 60 * 1000) {
              playlists.value = JSON.parse(cached)
              cacheStatus.value = `Cached · ${Math.round(age / 60000)} min ago`
              loadingPlaylists.value = false
              return
            }
          }
        }
        const plex = new PlexAPI(plexConfig.url, plexConfig.token)
        const data = await plex.getMusicPlaylists()
        playlists.value = [...data]
        localStorage.setItem('plexPlaylistsCache', JSON.stringify(data))
        localStorage.setItem('plexPlaylistsCacheTimestamp', Date.now().toString())
        cacheStatus.value = 'Fresh from server'
        await nextTick()
      } catch (err) {
        console.error('Failed to load playlists:', err)
        const cached = localStorage.getItem('plexPlaylistsCache')
        if (cached) {
          playlists.value = JSON.parse(cached)
          cacheStatus.value = 'Loaded from cache (fallback)'
        }
      } finally {
        loadingPlaylists.value = false
      }
    }

    const testConnection = async () => {
      connecting.value = true
      connectionStatus.value = null
      try {
        const plex = new PlexAPI(plexConfig.url, plexConfig.token)
        await plex.testConnection()
        localStorage.setItem('plexUrl', plexConfig.url)
        localStorage.setItem('plexToken', plexConfig.token)
        connectionStatus.value = { type: 'success', message: 'Connected!' }
        isConnected.value = true
        await loadPlaylists()
      } catch (err) {
        connectionStatus.value = { type: 'error', message: err.message }
        isConnected.value = false
      } finally {
        connecting.value = false
      }
    }

    const clearCache = () => {
      localStorage.removeItem('plexPlaylistsCache')
      localStorage.removeItem('plexPlaylistsCacheTimestamp')
      cacheStatus.value = 'Cache cleared'
      playlists.value = []
    }

    const viewPlaylist = (id) => router.push(`/playlist/${id}`)

    if (plexConfig.url && plexConfig.token) testConnection()

    return {
      plexConfig, connecting, isConnected, loadingPlaylists,
      playlists, connectionStatus, cacheStatus,
      testConnection, loadPlaylists, clearCache, viewPlaylist, artGradient
    }
  }
}
</script>

<style scoped>
.home {
  max-width: 1200px;
  margin: 0 auto;
}

/* ─── Top Section (Hero + Form side-by-side) ─── */
.top-section {
  display: flex;
  gap: 24px;
  align-items: stretch;
  margin-bottom: 32px;
}

/* ─── Hero ─── */
.hero {
  position: relative;
  border-radius: var(--plex-radius-xl);
  overflow: hidden;
  flex: 1;
  display: flex;
  align-items: flex-end;
  min-height: 320px;
}

.hero-backdrop {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #2E1A0F 0%, #1A1D24 60%, #1A1D24 100%);
}

.hero-gradient {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 80% 60% at 80% 20%, rgba(229, 160, 13, 0.18) 0%, transparent 60%);
}

.hero-noise {
  position: absolute;
  inset: 0;
  opacity: 0.04;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}

.hero-inner {
  position: relative;
  padding: 48px 40px;
  max-width: 640px;
}

.hero-title {
  font-size: 3rem;
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.03em;
  margin-bottom: 12px;
  color: var(--plex-text);
}

.hero-lead {
  font-size: 1.1rem;
  color: var(--plex-text-secondary);
  line-height: 1.5;
  max-width: 480px;
}

/* ─── Equalizer ─── */
.hero-equalizer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 55%;
  opacity: 0.12;
  transition: opacity 0.3s ease;
  pointer-events: none;
  overflow: hidden;
}
.hero:hover .hero-equalizer {
  opacity: 0.35;
}

.eq-svg {
  display: block;
  width: 100%;
  height: 100%;
}

.eq-bar {
  transform-origin: bottom;
  transform: scaleY(0.08);
  transition: transform 0.4s ease;
}

/* Warm → Cool spectrum (left to right) */
.eq-bar:nth-child(1)  { fill: #F59E0B; }
.eq-bar:nth-child(2)  { fill: #FBBF24; }
.eq-bar:nth-child(3)  { fill: #E5A00D; }
.eq-bar:nth-child(4)  { fill: #D97706; }
.eq-bar:nth-child(5)  { fill: #F97316; }
.eq-bar:nth-child(6)  { fill: #EA580C; }
.eq-bar:nth-child(7)  { fill: #10B981; }
.eq-bar:nth-child(8)  { fill: #34D399; }
.eq-bar:nth-child(9)  { fill: #059669; }
.eq-bar:nth-child(10) { fill: #14B8A6; }
.eq-bar:nth-child(11) { fill: #06B6D4; }
.eq-bar:nth-child(12) { fill: #22D3EE; }
.eq-bar:nth-child(13) { fill: #3B82F6; }
.eq-bar:nth-child(14) { fill: #60A5FA; }
.eq-bar:nth-child(15) { fill: #2563EB; }
.eq-bar:nth-child(16) { fill: #6366F1; }
.eq-bar:nth-child(17) { fill: #818CF8; }
.eq-bar:nth-child(18) { fill: #8B5CF6; }
.eq-bar:nth-child(19) { fill: #A78BFA; }
.eq-bar:nth-child(20) { fill: #A855F7; }
.eq-bar:nth-child(21) { fill: #C084FC; }
.eq-bar:nth-child(22) { fill: #D946EF; }
.eq-bar:nth-child(23) { fill: #EC4899; }
.eq-bar:nth-child(24) { fill: #F472B6; }

.hero:hover .eq-bar {
  animation: eqGrow 0.3s linear infinite alternate;
}
.hero:hover .eq-bar:nth-child(1)  { animation-delay: 0.00s; }
.hero:hover .eq-bar:nth-child(2)  { animation-delay: 0.04s; }
.hero:hover .eq-bar:nth-child(3)  { animation-delay: 0.08s; }
.hero:hover .eq-bar:nth-child(4)  { animation-delay: 0.12s; }
.hero:hover .eq-bar:nth-child(5)  { animation-delay: 0.16s; }
.hero:hover .eq-bar:nth-child(6)  { animation-delay: 0.20s; }
.hero:hover .eq-bar:nth-child(7)  { animation-delay: 0.24s; }
.hero:hover .eq-bar:nth-child(8)  { animation-delay: 0.28s; }
.hero:hover .eq-bar:nth-child(9)  { animation-delay: 0.32s; }
.hero:hover .eq-bar:nth-child(10) { animation-delay: 0.36s; }
.hero:hover .eq-bar:nth-child(11) { animation-delay: 0.40s; }
.hero:hover .eq-bar:nth-child(12) { animation-delay: 0.44s; }
.hero:hover .eq-bar:nth-child(13) { animation-delay: 0.48s; }
.hero:hover .eq-bar:nth-child(14) { animation-delay: 0.52s; }
.hero:hover .eq-bar:nth-child(15) { animation-delay: 0.56s; }
.hero:hover .eq-bar:nth-child(16) { animation-delay: 0.60s; }
.hero:hover .eq-bar:nth-child(17) { animation-delay: 0.64s; }
.hero:hover .eq-bar:nth-child(18) { animation-delay: 0.68s; }
.hero:hover .eq-bar:nth-child(19) { animation-delay: 0.72s; }
.hero:hover .eq-bar:nth-child(20) { animation-delay: 0.76s; }
.hero:hover .eq-bar:nth-child(21) { animation-delay: 0.80s; }
.hero:hover .eq-bar:nth-child(22) { animation-delay: 0.84s; }
.hero:hover .eq-bar:nth-child(23) { animation-delay: 0.88s; }
.hero:hover .eq-bar:nth-child(24) { animation-delay: 0.92s; }

@keyframes eqGrow {
  0%   { transform: scaleY(0.08); }
  100% { transform: scaleY(1.0); }
}

/* ─── Connection Card ─── */
.connection-wrap {
  width: 380px;
  flex-shrink: 0;
}
.connection-card {
  height: 100%;
  display: flex;
  flex-direction: column;
  transition: all 0.3s ease;
}
.connection-wrap.connected {
  max-width: 520px;
  width: 100%;
  margin-bottom: 40px;
}

.connection-card {
  height: 100%;
  display: flex;
  flex-direction: column;
  transition: all 0.3s ease;
}

.card-head {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 24px;
}

.card-head-title {
  font-size: 1.15rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 10px;
}

.card-head-icon {
  width: 20px;
  height: 20px;
  color: var(--plex-accent);
}

.form-stack {
  display: grid;
  gap: 18px;
  margin-bottom: 20px;
}

.field-label {
  display: block;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--plex-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.04em;
  margin-bottom: 6px;
}

.field-hint {
  display: block;
  margin-top: 6px;
  font-size: 0.8rem;
  color: var(--plex-text-muted);
}

.btn-full {
  width: 100%;
}

.status-badge {
  margin-top: 16px;
}

/* ─── Playlists Section ─── */
.section-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.section-title {
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -0.01em;
}

.section-actions {
  display: flex;
  gap: 8px;
}

.loading-block {
  text-align: center;
  padding: 60px 0;
  color: var(--plex-text-secondary);
}

.spinner-ring {
  width: 48px;
  height: 48px;
  border: 3px solid rgba(255,255,255,0.1);
  border-top-color: var(--plex-accent);
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 16px;
}

.cache-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border-radius: var(--plex-radius-lg);
  font-size: 0.8rem;
  font-weight: 500;
  color: var(--plex-text-muted);
  background: var(--plex-bg-elevated);
  border: 1px solid var(--plex-border);
  margin-bottom: 16px;
}

.empty-block {
  text-align: center;
  padding: 60px 0;
  color: var(--plex-text-secondary);
}
.empty-icon {
  width: 48px;
  height: 48px;
  margin-bottom: 12px;
  opacity: 0.35;
}

/* ─── Playlist Grid ─── */
.playlist-grid {
  display: grid;
  gap: 12px;
}

.playlist-tile {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 14px 18px;
  background: var(--plex-bg-elevated);
  border: 1px solid var(--plex-border);
  border-radius: var(--plex-radius-lg);
  cursor: pointer;
  transition: all 0.2s ease;
}

.playlist-tile:hover {
  background: var(--plex-surface);
  border-color: rgba(255,255,255,0.12);
  transform: translateY(-1px);
  box-shadow: var(--plex-shadow-md);
}

.tile-art {
  width: 52px;
  height: 52px;
  border-radius: var(--plex-radius-sm);
  position: relative;
  overflow: hidden;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.art-gradient {
  position: absolute;
  inset: 0;
}

.art-icon {
  position: relative;
  width: 22px;
  height: 22px;
  color: rgba(255,255,255,0.9);
}

.tile-body {
  flex: 1;
  min-width: 0;
}

.tile-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--plex-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-bottom: 2px;
}

.tile-meta {
  font-size: 0.85rem;
  color: var(--plex-text-muted);
}

.tile-chevron {
  width: 18px;
  height: 18px;
  color: var(--plex-text-muted);
  flex-shrink: 0;
  transition: transform 0.2s ease, color 0.2s ease;
}

.playlist-tile:hover .tile-chevron {
  color: var(--plex-accent);
  transform: translateX(3px);
}

/* ─── Icons ─── */
.icon-sm { width: 16px; height: 16px; }
.icon-xs { width: 14px; height: 14px; }
.spinning { animation: spin 1s linear infinite; }

/* ─── Responsive ─── */
@media (max-width: 768px) {
  .top-section {
    flex-direction: column;
  }
  .connection-wrap {
    width: 100%;
  }
  .hero-title { font-size: 2.2rem; }
  .hero-inner { padding: 32px 24px; }
  .section-title { font-size: 1.25rem; }
}
</style>