<template>
  <svg viewBox="0 0 430 330" class="w-full h-auto select-none" role="img" aria-label="Vereinfachte Sicherheitszonen auf einem Propellerblatt">
    <rect x="4" y="4" width="422" height="322" rx="12" fill="#F3F6F8" stroke="#D2DDE4" stroke-width="1.5" />

    <text x="215" y="30" text-anchor="middle" style="font-size: 13.5px; font-weight: 700;" fill="#002D4C">Sicherheitszonen am Propellerblatt</text>
    <text x="215" y="47" text-anchor="middle" style="font-size: 11px;" fill="#354B5C">Schweißerlaubnis richtet sich nach der mechanischen Belastung</text>

    <!-- Single clean Propeller Blade -->
    <g transform="translate(28, 60)">
      <!-- Zone C outer green -->
      <path d="M 76 206 C 52 152, 44 68, 76 18 C 102 -8, 152 -6, 174 24 C 202 74, 192 154, 168 206 Z"
            fill="#009682" fill-opacity="0.28" stroke="#005A50" stroke-width="2" />

      <!-- Zone B middle blue -->
      <path d="M 76 206 C 60 160, 52 108, 60 72 L 184 72 C 192 108, 184 160, 168 206 Z"
            fill="#0C537E" fill-opacity="0.28" />

      <!-- Zone A root red -->
      <path d="M 88 206 C 78 174, 74 140, 80 116 L 164 116 C 170 140, 166 174, 156 206 Z"
            fill="#C82829" fill-opacity="0.82" stroke="#C82829" stroke-width="1.5" />

      <!-- Hub base -->
      <rect x="64" y="206" width="116" height="22" rx="4" fill="#DAE1E6" stroke="#425A6C" stroke-width="1.5" />
      <text x="122" y="221" text-anchor="middle" style="font-size: 10.5px; font-weight: 700;" fill="#002D4C">Propellernabe</text>

      <!-- Labels on blade -->
      <text x="122" y="166" text-anchor="middle" style="font-size: 12.5px; font-weight: 800;" fill="#FFFFFF">Blattwurzel</text>
      <text x="122" y="182" text-anchor="middle" style="font-size: 10px;" fill="#FFE5E5">Tabuzone</text>

      <text x="122" y="98" text-anchor="middle" style="font-size: 12px; font-weight: 700;" fill="#002D4C">Blattmitte</text>
      <text x="122" y="44" text-anchor="middle" style="font-size: 12px; font-weight: 700;" fill="#005A50">Außenbereich</text>

      <!-- Right-side Callouts -->
      <line x1="176" y1="36" x2="212" y2="36" stroke="#005A50" stroke-width="1.5" />
      <text x="218" y="34" style="font-size: 12px; font-weight: 700;" fill="#005A50">Zulässig</text>
      <text x="218" y="49" style="font-size: 10.5px;" fill="#354B5C">Geringe Zugspannung</text>

      <line x1="186" y1="94" x2="212" y2="94" stroke="#0C537E" stroke-width="1.5" />
      <text x="218" y="92" style="font-size: 12px; font-weight: 700;" fill="#0C537E">Sondergenehmigung</text>
      <text x="218" y="107" style="font-size: 10.5px;" fill="#354B5C">Möglichst vermeiden</text>

      <line x1="168" y1="168" x2="212" y2="168" stroke="#C82829" stroke-width="1.5" />
      <text x="218" y="166" style="font-size: 12px; font-weight: 700;" fill="#C82829">Schweißen verboten</text>
      <text x="218" y="181" style="font-size: 10.5px;" fill="#354B5C">Maximale Biege- und Zuglast</text>
    </g>

    <!-- Bottom Rule -->
    <rect x="20" y="294" width="390" height="22" rx="6" fill="#002D4C" />
    <text x="215" y="309" text-anchor="middle" style="font-size: 10.5px; font-weight: 600;" fill="#FFFFFF">Jede Reparaturnaht wird so streng geprüft wie die Blattwurzel</text>
  </svg>
</template>
