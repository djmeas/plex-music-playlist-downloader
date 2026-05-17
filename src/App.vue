<template>
  <div id="app">
    <nav class="top-nav" role="navigation" aria-label="Main">
      <div class="nav-inner">
        <router-link to="/" class="logo">
          <span class="logo-icon">
            <svg viewBox="0 0 32 32" width="28" height="28" fill="none" xmlns="http://www.w3.org/2000/svg">
              <rect width="32" height="32" rx="8" fill="#E5A00D"/>
              <path d="M9 10h14v2H9zM9 15h10v2H9zM9 20h6v2H9z" fill="#191A1C"/>
            </svg>
          </span>
          <span class="logo-wordmark">plex<span class="logo-muted">downloader</span></span>
        </router-link>

        <div class="nav-pills">
          <router-link to="/" class="pill" active-class="pill-active" exact-active-class="pill-active">
            <Library class="pill-icon" /> Playlists
          </router-link>
        </div>
      </div>
    </nav>

    <main class="page-content">
      <router-view />
    </main>
  </div>
</template>

<script>
import { Library } from 'lucide-vue-next'
export default {
  name: 'App',
  components: { Library }
}
</script>

<style>
html, body, #app {
  overflow-x: hidden;
}

/* ─── Plex Design Tokens ─── */
:root {
  --plex-bg: #1A1D24;
  --plex-bg-elevated: #24272E;
  --plex-bg-glass: rgba(36, 39, 46, 0.72);
  --plex-surface: #2E323A;
  --plex-border: rgba(255,255,255,0.07);
  --plex-text: #FFFFFF;
  --plex-text-secondary: #A0A5B1;
  --plex-text-muted: #6B7280;
  --plex-accent: #E5A00D;
  --plex-accent-hover: #F5B020;
  --plex-success: #22C55E;
  --plex-error: #EF4444;
  --plex-radius-sm: 10px;
  --plex-radius-md: 14px;
  --plex-radius-lg: 22px;
  --plex-radius-xl: 28px;
  --plex-shadow-sm: 0 1px 2px rgba(0,0,0,0.25);
  --plex-shadow-md: 0 8px 24px rgba(0,0,0,0.35);
  --plex-shadow-lg: 0 16px 40px rgba(0,0,0,0.45);
}

/* ─── Global Reset ─── */
*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  background: var(--plex-bg);
  color: var(--plex-text);
  min-height: 100vh;
  line-height: 1.5;
}

#app {
  min-height: 100vh;
}

/* ─── Top Navigation ─── */
.top-nav {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(26, 29, 36, 0.82);
  backdrop-filter: saturate(140%) blur(20px);
  -webkit-backdrop-filter: saturate(140%) blur(20px);
  border-bottom: 1px solid var(--plex-border);
}

.nav-inner {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 40px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
  flex-shrink: 0;
}

.logo-wordmark {
  font-size: 1.25rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: var(--plex-text);
}

.logo-muted {
  font-weight: 500;
  color: var(--plex-text-secondary);
}

.nav-pills {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  border-radius: var(--plex-radius-lg);
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--plex-text-secondary);
  background: transparent;
  text-decoration: none;
  transition: all 0.2s ease;
  border: 1px solid transparent;
}

.pill:hover {
  color: var(--plex-text);
  background: rgba(255,255,255,0.06);
}

.pill-active {
  color: var(--plex-text);
  background: rgba(255,255,255,0.10);
  border-color: var(--plex-border);
}

.pill-icon {
  width: 18px;
  height: 18px;
}

/* ─── Page Content ─── */
.page-content {
  max-width: 1440px;
  margin: 0 auto;
  padding: 32px 40px 80px;
}

/* ─── Shared Components ─── */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 24px;
  border: none;
  border-radius: var(--plex-radius-lg);
  font-family: inherit;
  font-size: 0.95rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-primary {
  background: var(--plex-accent);
  color: #191A1C;
  box-shadow: 0 4px 14px rgba(229, 160, 13, 0.25);
}

.btn-primary:hover:not(:disabled) {
  background: var(--plex-accent-hover);
  transform: translateY(-1px);
  box-shadow: 0 6px 20px rgba(229, 160, 13, 0.35);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-ghost {
  background: rgba(255,255,255,0.08);
  color: var(--plex-text);
  border: 1px solid var(--plex-border);
}

.btn-ghost:hover:not(:disabled) {
  background: rgba(255,255,255,0.14);
  border-color: rgba(255,255,255,0.14);
}

.btn-ghost:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.btn-sm {
  padding: 8px 14px;
  font-size: 0.85rem;
  border-radius: var(--plex-radius-md);
}

.card {
  background: var(--plex-bg-elevated);
  border: 1px solid var(--plex-border);
  border-radius: var(--plex-radius-xl);
  padding: 28px;
  box-shadow: var(--plex-shadow-md);
}

.form-input {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid var(--plex-border);
  border-radius: var(--plex-radius-md);
  font-family: inherit;
  font-size: 0.95rem;
  background: var(--plex-bg);
  color: var(--plex-text);
  transition: all 0.2s ease;
}

.form-input:focus {
  outline: none;
  border-color: var(--plex-accent);
  box-shadow: 0 0 0 3px rgba(229, 160, 13, 0.15);
}

.form-input::placeholder {
  color: var(--plex-text-muted);
}

.status-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 10px 16px;
  border-radius: var(--plex-radius-md);
  font-size: 0.9rem;
  font-weight: 600;
}

.status-success {
  background: rgba(34, 197, 94, 0.12);
  color: var(--plex-success);
  border: 1px solid rgba(34, 197, 94, 0.2);
}

.status-error {
  background: rgba(239, 68, 68, 0.12);
  color: var(--plex-error);
  border: 1px solid rgba(239, 68, 68, 0.2);
}

/* ─── Animations ─── */
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}

/* ─── Responsive ─── */
@media (max-width: 768px) {
  .nav-inner {
    padding: 0 20px;
    height: 56px;
  }
  .logo-wordmark {
    font-size: 1.05rem;
  }
  .page-content {
    padding: 20px 20px 60px;
  }
}
</style>
