<template>
  <div class="playlist-viewer">
    <!-- Loading -->
    <div v-if="loading" class="loading-block">
      <div class="spinner-ring"></div>
      <p>Loading playlist…</p>
    </div>

    <!-- Error -->
    <div v-else-if="error" class="error-block">
      <AlertCircle class="error-icon" />
      <p class="error-text">{{ error }}</p>
      <button @click="loadPlaylist" class="btn btn-primary">Retry</button>
    </div>

    <!-- Content -->
    <div v-else-if="playlist" class="content">
      <!-- Hero header -->
      <header class="header-hero">
        <router-link to="/" class="back-pill">
          <ArrowLeft class="back-icon" />
          Back
        </router-link>

        <div class="header-layout">
          <div class="header-art" :style="heroGradient">
            <Music class="header-art-icon" />
          </div>

          <div class="header-meta">
            <h1 class="header-title">{{ playlist.title }}</h1>
            <p v-if="playlist.summary" class="header-summary">{{ playlist.summary }}</p>
            <div class="header-badges">
              <span class="pill-badge">{{ playlist.items.length }} tracks</span>
              <span class="pill-badge">{{ totalDurationFormatted }}</span>
              <span class="pill-badge accent">~{{ estimatedZipSize }}</span>
            </div>
          </div>
        </div>
      </header>

      <!-- Download panel -->
      <div class="download-panel card">
        <div class="panel-row">
          <div class="panel-field">
            <label for="filename" class="field-label">Filename</label>
            <input
              id="filename"
              v-model="downloadConfig.filename"
              type="text"
              placeholder="My Playlist"
              class="form-input"
            />
          </div>

          <button
            @click="downloadPlaylistAsZip"
            :disabled="downloading"
            class="btn btn-primary download-action"
          >
            <Download class="icon" />
            {{ downloadProgressText }}
          </button>
        </div>
      </div>

      <!-- Tracks -->
      <div class="tracks-wrap">
        <div class="tracks-header">
          <h2 class="tracks-title">Tracks</h2>
          <span class="tracks-count">{{ playlist.items.length }}</span>
        </div>

        <div class="tracks-list">
          <div
            v-for="(track, index) in playlist.items"
            :key="track.ratingKey"
            class="track-row"
          >
            <span class="track-num">{{ index + 1 }}</span>

            <div class="track-info">
              <div class="track-name">{{ track.title }}</div>
              <div class="track-details">{{ track.artist }} · {{ track.album }}</div>
            </div>

            <span class="track-time">{{ formatDuration(track.duration) }}</span>

            <button
              @click="downloadSingleTrack(track)"
              :disabled="downloading || downloadingTracks.has(track.ratingKey)"
              class="btn btn-ghost btn-sm track-dl"
              :title="downloadingTracks.has(track.ratingKey) ? 'Downloading…' : 'Download track'"
            >
              <Loader2 v-if="downloadingTracks.has(track.ratingKey)" class="icon spinning" />
              <Download v-else class="icon" />
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, onMounted, computed } from 'vue'
import { useRoute } from 'vue-router'
import { PlexAPI } from '../services/plexApi'
import JSZip from 'jszip'
import { saveAs } from 'file-saver'
import {
  ArrowLeft, Download, Loader2, Music, AlertCircle
} from 'lucide-vue-next'

export default {
  name: 'PlaylistViewer',
  components: { ArrowLeft, Download, Loader2, Music, AlertCircle },
  props: { id: { type: String, required: true } },
  setup(props) {
    const route = useRoute()
    const loading = ref(true)
    const downloading = ref(false)
    const downloadChunkProgress = ref({ current: 0, total: 1 })
    const downloadingTracks = ref(new Set())
    const error = ref(null)
    const playlist = ref(null)

    const downloadConfig = reactive({ filename: '' })

    const plexConfig = {
      url: localStorage.getItem('plexUrl'),
      token: localStorage.getItem('plexToken')
    }

    const heroGradient = computed(() => {
      const h = 25 + ((props.id?.length || 0) * 15) % 30
      return {
        background: `linear-gradient(135deg, hsl(${h}, 70%, 55%) 0%, hsl(${h + 15}, 60%, 35%) 100%)`
      }
    })

    const totalDuration = computed(() => {
      if (!playlist.value?.items) return 0
      return playlist.value.items.reduce((t, tr) => t + (tr.duration || 0), 0)
    })

    const totalDurationFormatted = computed(() => {
      const m = Math.round(totalDuration.value / 60000)
      if (m < 60) return `${m} min`
      return `${Math.floor(m / 60)}h ${m % 60}m`
    })

    const downloadProgressText = computed(() => {
      if (!downloading.value) return 'Download Playlist'
      const { current, total } = downloadChunkProgress.value
      return total > 1 ? `ZIP ${current}/${total}` : 'Creating ZIP…'
    })

    const estimatedZipSize = computed(() => {
      if (!playlist.value?.items) return 'Unknown'
      const est = { mp3: 5, flac: 25, m4a: 8, aac: 6, ogg: 4, wav: 30 }
      let total = 0
      playlist.value.items.forEach(t => {
        const c = t.media?.container || 'mp3'
        total += (est[c] || est.mp3) * 1024 * 1024
      })
      total *= 1.03
      if (total > 1024 ** 3) return `${(total / 1024 ** 3).toFixed(1)} GB`
      if (total > 1024 ** 2) return `${(total / 1024 ** 2).toFixed(1)} MB`
      return `${(total / 1024).toFixed(1)} KB`
    })

    const loadPlaylist = async () => {
      loading.value = true
      error.value = null
      try {
        const plex = new PlexAPI(plexConfig.url, plexConfig.token)
        const data = await plex.getPlaylistDetails(props.id)
        playlist.value = data
        if (!downloadConfig.filename) {
          downloadConfig.filename = data.title.replace(/[^a-zA-Z0-9\s]/g, '')
        }
      } catch (err) {
        error.value = err.message
      } finally {
        loading.value = false
      }
    }

    const formatDuration = (ms) => {
      if (!ms) return '--:--'
      const s = Math.floor(ms / 1000)
      const m = Math.floor(s / 60)
      const sec = s % 60
      return `${m}:${sec.toString().padStart(2, '0')}`
    }

    const downloadSingleTrack = async (track) => {
      if (downloadingTracks.value.has(track.ratingKey)) return
      downloadingTracks.value.add(track.ratingKey)
      try {
        const plex = new PlexAPI(plexConfig.url, plexConfig.token)
        const { blob, filename } = await plex.downloadTrack(track)
        saveAs(blob, filename)
      } catch (err) {
        console.error('Failed to download track:', err)
        alert(`Failed to download "${track.title}": ${err.message}`)
      } finally {
        downloadingTracks.value.delete(track.ratingKey)
      }
    }

    const CHUNK_SIZE = 25

    const downloadPlaylistAsZip = async () => {
      downloading.value = true
      const base = downloadConfig.filename || playlist.value.title
      const tracks = playlist.value.items
      const totalChunks = Math.ceil(tracks.length / CHUNK_SIZE)
      try {
        const plex = new PlexAPI(plexConfig.url, plexConfig.token)
        for (let i = 0; i < totalChunks; i++) {
          downloadChunkProgress.value = { current: i + 1, total: totalChunks }
          const start = i * CHUNK_SIZE
          const slice = tracks.slice(start, Math.min(start + CHUNK_SIZE, tracks.length))
          const zip = new JSZip()
          const folder = zip.folder(base)
          for (let j = 0; j < slice.length; j++) {
            const track = slice[j]
            try {
              const { blob } = await plex.downloadTrack(track)
              const fn = `${(start + j + 1).toString().padStart(3, '0')} - ${track.artist} - ${track.title}.${track.media?.container || 'mp3'}`
              folder.file(fn, blob)
            } catch (e) {
              console.warn(`Failed: ${track.title}`, e)
            }
          }
          const blob = await zip.generateAsync({ type: 'blob' })
          const fn = totalChunks > 1 ? `${base} - Part ${i + 1} of ${totalChunks}.zip` : `${base}.zip`
          saveAs(blob, fn)
          if (i < totalChunks - 1) await new Promise(r => setTimeout(r, 500))
        }
        alert(totalChunks > 1 ? `Done! ${totalChunks} ZIPs downloaded.` : 'ZIP download complete!')
      } catch (err) {
        console.error('ZIP failed:', err)
        alert(`Failed: ${err.message}`)
      } finally {
        downloading.value = false
      }
    }

    onMounted(loadPlaylist)

    return {
      loading, downloading, downloadChunkProgress, downloadProgressText,
      downloadingTracks, error, playlist, downloadConfig,
      loadPlaylist, formatDuration, downloadSingleTrack, downloadPlaylistAsZip,
      totalDurationFormatted, estimatedZipSize, heroGradient
    }
  }
}
</script>

<style scoped>
.playlist-viewer {
  max-width: 1000px;
  margin: 0 auto;
  overflow-x: hidden;
}

/* ─── Loading / Error ─── */
.loading-block,
.error-block {
  text-align: center;
  padding: 80px 0;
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
.error-icon {
  width: 40px;
  height: 40px;
  color: var(--plex-error);
  margin-bottom: 12px;
}
.error-text {
  color: var(--plex-text);
  margin-bottom: 16px;
}

/* ─── Header Hero ─── */
.header-hero {
  position: relative;
  border-radius: var(--plex-radius-xl);
  overflow: hidden;
  margin-bottom: 24px;
  padding: 40px;
  background: linear-gradient(135deg, #2E1A0F 0%, #1A1D24 55%, #1A1D24 100%);
}
.header-hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 70% 50% at 85% 15%, rgba(229, 160, 13, 0.14) 0%, transparent 60%);
  pointer-events: none;
}

.back-pill {
  position: relative;
  z-index: 1;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  border-radius: var(--plex-radius-lg);
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--plex-text-secondary);
  background: rgba(255,255,255,0.06);
  border: 1px solid var(--plex-border);
  text-decoration: none;
  margin-bottom: 24px;
  transition: all 0.2s ease;
}
.back-pill:hover {
  color: var(--plex-text);
  background: rgba(255,255,255,0.10);
}
.back-icon {
  width: 16px;
  height: 16px;
}

.header-layout {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: flex-end;
  gap: 24px;
}

.header-art {
  width: 140px;
  height: 140px;
  border-radius: var(--plex-radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-shadow: var(--plex-shadow-lg);
}
.header-art-icon {
  width: 48px;
  height: 48px;
  color: rgba(255,255,255,0.9);
}

.header-meta {
  flex: 1;
  min-width: 0;
}

.header-title {
  font-size: 2.4rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  line-height: 1.15;
  margin-bottom: 8px;
  color: var(--plex-text);
  word-break: break-word;
}

.header-summary {
  font-size: 1rem;
  color: var(--plex-text-secondary);
  line-height: 1.5;
  margin-bottom: 16px;
  max-width: 560px;
  word-break: break-word;
}

.header-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.pill-badge {
  display: inline-flex;
  align-items: center;
  padding: 6px 14px;
  border-radius: var(--plex-radius-lg);
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--plex-text-secondary);
  background: rgba(255,255,255,0.06);
  border: 1px solid var(--plex-border);
}
.pill-badge.accent {
  color: var(--plex-accent);
  background: rgba(229, 160, 13, 0.10);
  border-color: rgba(229, 160, 13, 0.2);
}

/* ─── Download Panel ─── */
.download-panel {
  margin-bottom: 32px;
}
.panel-row {
  display: flex;
  align-items: flex-end;
  gap: 16px;
  flex-wrap: wrap;
}
.panel-field {
  flex: 1;
  min-width: 0;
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
.download-action {
  flex-shrink: 0;
  white-space: nowrap;
}

/* ─── Tracks ─── */
.tracks-wrap {
  margin-bottom: 40px;
}
.tracks-header {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin-bottom: 16px;
}
.tracks-title {
  font-size: 1.25rem;
  font-weight: 700;
}
.tracks-count {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--plex-text-muted);
}

.tracks-list {
  display: grid;
  gap: 6px;
}

.track-row {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 12px 14px;
  border-radius: var(--plex-radius-md);
  transition: all 0.15s ease;
  border: 1px solid transparent;
  min-width: 0;
}
.track-row:hover {
  background: var(--plex-bg-elevated);
  border-color: var(--plex-border);
}

.track-num {
  width: 32px;
  text-align: right;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--plex-text-muted);
  flex-shrink: 0;
}

.track-info {
  flex: 1;
  min-width: 0;
}
.track-name {
  font-weight: 600;
  font-size: 0.95rem;
  color: var(--plex-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-bottom: 2px;
}
.track-details {
  font-size: 0.82rem;
  color: var(--plex-text-muted);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.track-time {
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--plex-text-muted);
  flex-shrink: 0;
  min-width: 44px;
  text-align: right;
}

.track-dl {
  flex-shrink: 0;
  opacity: 0;
  transition: opacity 0.15s ease;
}
.track-row:hover .track-dl {
  opacity: 1;
}

/* ─── Icons ─── */
.icon {
  width: 16px;
  height: 16px;
}
.spinning {
  animation: spin 1s linear infinite;
}

/* ─── Responsive ─── */
@media (max-width: 768px) {
  .header-hero {
    padding: 24px;
  }
  .header-layout {
    flex-direction: column;
    align-items: flex-start;
  }
  .header-art {
    width: 100px;
    height: 100px;
  }
  .header-title {
    font-size: 1.7rem;
  }
  .panel-row {
    flex-direction: column;
    align-items: stretch;
  }
  .download-action {
    width: 100%;
  }
  .track-dl {
    opacity: 1;
  }
}
</style>
