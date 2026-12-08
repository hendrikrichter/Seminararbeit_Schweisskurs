<template>
  <!-- KIT Top-Right Brand Mark & Section Breadcrumb on content slides -->
  <header v-if="$frontmatter.layout !== 'cover'" class="kit-header">
    <div v-if="$frontmatter.section" class="kit-breadcrumb">
      <span class="kit-breadcrumb-dot"></span>
      {{ $frontmatter.section }}
    </div>
    <div v-else></div>
    <div class="kit-logo" aria-label="Karlsruher Institut für Technologie">
      <svg width="56" height="24" viewBox="0 0 112 48" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M0 10L10 0H26V48H0V10Z" fill="#009682"/>
        <text x="34" y="34" font-family="Arial, sans-serif" font-weight="800" font-size="32" fill="#002D4C" letter-spacing="1">KIT</text>
      </svg>
    </div>
  </header>

  <!-- KIT Footer matching KIT Folienmaster.pptx -->
  <footer v-if="$frontmatter.layout !== 'cover'" class="slide-footer">
    <span class="footer-left">07.12.2026 · Hendrik Richter &amp; Felix Liebelt</span>
    <span class="footer-center">Instandsetzung von Schiffspropellern mittels Laserauftragsschweißen</span>
    <span class="footer-right"><SlideCurrentNo /> / <SlidesTotal /></span>
  </footer>
</template>
