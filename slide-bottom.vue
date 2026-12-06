<template>
  <footer v-if="$frontmatter.layout !== 'cover'" class="slide-footer">
    <span class="footer-left">Felix Liebelt · Hendrik Richter</span>
    <span class="footer-center">Laserauftragschweißen von Schiffspropellern</span>
    <span class="footer-right"><SlideCurrentNo /> / <SlidesTotal /></span>
  </footer>
</template>
