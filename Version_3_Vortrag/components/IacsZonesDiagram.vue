<template>
  <svg viewBox="0 0 580 348" class="w-full h-auto select-none" role="img" aria-label="Beanspruchungszonen A, B und C nach IACS UR W24 für Low-Skew und High-Skew Propeller">
    <rect x="4" y="4" width="572" height="340" rx="12" fill="#F3F6F8" stroke="#C9D5DE" stroke-width="1.5" />

    <!-- LEFT: Conventional Low-Skew Blade -->
    <g transform="translate(20, 16)">
      <text x="122" y="18" text-anchor="middle" style="font-size: 13px; font-weight: 700;" fill="#002D4C">Konventionell (Low-Skew ≤ 25°)</text>
      <text x="122" y="34" text-anchor="middle" style="font-size: 10.5px;" fill="#354B5C">Druckseite: Zugspannung an der Blattwurzel</text>

      <!-- Blade shape (Zone C outer green base) -->
      <path d="M 76 266 C 52 210, 42 120, 74 66 C 98 38, 152 40, 174 72 C 202 122, 192 210, 168 266 Z"
            fill="#009682" fill-opacity="0.24" stroke="#005A50" stroke-width="2" />

      <!-- Zone B middle band -->
      <path d="M 76 266 C 60 218, 52 162, 60 124 L 184 124 C 192 162, 184 218, 168 266 Z"
            fill="#0C537E" fill-opacity="0.26" />

      <!-- Zone A root core (0.4 R) -->
      <path d="M 88 266 C 78 232, 74 196, 80 170 L 164 170 C 170 196, 166 232, 156 266 Z"
            fill="#C82829" fill-opacity="0.82" stroke="#C82829" stroke-width="1.5" />

      <!-- Dashed Radius Lines -->
      <line x1="48" y1="170" x2="196" y2="170" stroke="#002D4C" stroke-width="1.1" stroke-dasharray="4 3" />
      <text x="201" y="173" style="font-size: 10.5px; font-weight: 700;" fill="#002D4C">0,4 R</text>

      <line x1="48" y1="124" x2="196" y2="124" stroke="#002D4C" stroke-width="1.1" stroke-dasharray="4 3" />
      <text x="201" y="127" style="font-size: 10.5px; font-weight: 700;" fill="#002D4C">0,7 R</text>

      <!-- Hub base -->
      <rect x="64" y="266" width="116" height="22" rx="4" fill="#DAE1E6" stroke="#354B5C" stroke-width="1.5" />
      <text x="122" y="281" text-anchor="middle" style="font-size: 10.5px; font-weight: 700;" fill="#002D4C">Propellernabe</text>

      <!-- Zone Labels -->
      <text x="122" y="222" text-anchor="middle" style="font-size: 14px; font-weight: 800;" fill="#FFFFFF">Zone A</text>
      <text x="122" y="237" text-anchor="middle" style="font-size: 10px; font-weight: 600;" fill="#FFE5E5">Tabuzone</text>

      <text x="122" y="152" text-anchor="middle" style="font-size: 13px; font-weight: 700;" fill="#002D4C">Zone B</text>
      <text x="122" y="92" text-anchor="middle" style="font-size: 13px; font-weight: 700;" fill="#005A50">Zone C</text>
    </g>

    <!-- Divider -->
    <line x1="290" y1="20" x2="290" y2="300" stroke="#C9D5DE" stroke-width="1.5" />

    <!-- RIGHT: High-Skew Blade -->
    <g transform="translate(306, 16)">
      <text x="126" y="18" text-anchor="middle" style="font-size: 13px; font-weight: 700;" fill="#002D4C">Stark gepfeilt (High-Skew &gt; 25°)</text>
      <text x="126" y="34" text-anchor="middle" style="font-size: 10.5px;" fill="#354B5C">Hohe Spannung wandert bis 0,9 R nach außen</text>

      <!-- Swept High-Skew Blade: entire outer area is Zone B (NO Zone C!) -->
      <path d="M 76 266 C 58 210, 74 132, 134 74 C 166 44, 212 50, 210 86 C 204 148, 184 214, 168 266 Z"
            fill="#0C537E" fill-opacity="0.26" stroke="#0C537E" stroke-width="2" />

      <!-- High-Skew Zone A along root AND trailing edge up to 0.9R -->
      <path d="M 88 266 C 80 232, 82 194, 98 168 L 154 168 C 168 134, 184 96, 198 76 L 208 86 C 198 148, 180 214, 164 266 Z"
            fill="#C82829" fill-opacity="0.82" stroke="#C82829" stroke-width="1.5" />

      <!-- 0.9 R marker -->
      <line x1="126" y1="74" x2="220" y2="74" stroke="#002D4C" stroke-width="1.1" stroke-dasharray="4 3" />
      <text x="224" y="77" style="font-size: 10.5px; font-weight: 700;" fill="#002D4C">0,9 R</text>

      <line x1="68" y1="168" x2="220" y2="168" stroke="#002D4C" stroke-width="1.1" stroke-dasharray="4 3" />
      <text x="224" y="171" style="font-size: 10.5px; font-weight: 700;" fill="#002D4C">0,4 R</text>

      <!-- Hub base -->
      <rect x="64" y="266" width="116" height="22" rx="4" fill="#DAE1E6" stroke="#354B5C" stroke-width="1.5" />
      <text x="122" y="281" text-anchor="middle" style="font-size: 10.5px; font-weight: 700;" fill="#002D4C">Propellernabe</text>

      <text x="132" y="226" text-anchor="middle" style="font-size: 13.5px; font-weight: 800;" fill="#FFFFFF">Zone A</text>
      <text x="148" y="122" text-anchor="middle" style="font-size: 13px; font-weight: 700;" fill="#002D4C">Zone B</text>

      <!-- Badge: No Zone C (cleanly placed left of blade with pointer) -->
      <rect x="6" y="54" width="102" height="23" rx="11.5" fill="#002D4C" />
      <text x="57" y="69" text-anchor="middle" style="font-size: 10.5px; font-weight: 700;" fill="#FFFFFF">Keine Zone C</text>
      <line x1="108" y1="66" x2="144" y2="78" stroke="#002D4C" stroke-width="1.2" stroke-dasharray="2 2" />
    </g>

    <!-- Bottom Legend -->
    <g transform="translate(22, 314)">
      <rect x="0" y="0" width="13" height="13" rx="3" fill="#C82829" />
      <text x="19" y="10.5" style="font-size: 11px; font-weight: 600;" fill="#002D4C">Zone A: Schweißen verboten</text>

      <rect x="194" y="0" width="13" height="13" rx="3" fill="#0C537E" fill-opacity="0.45" stroke="#0C537E" stroke-width="1" />
      <text x="213" y="10.5" style="font-size: 11px; font-weight: 600;" fill="#002D4C">Zone B: Nur mit Sonderfreigabe</text>

      <rect x="408" y="0" width="13" height="13" rx="3" fill="#009682" fill-opacity="0.45" stroke="#005A50" stroke-width="1" />
      <text x="427" y="10.5" style="font-size: 11px; font-weight: 600;" fill="#002D4C">Zone C: Zulässig</text>
    </g>
  </svg>
</template>
