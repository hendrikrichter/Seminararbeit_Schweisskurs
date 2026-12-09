<template>
  <svg viewBox="0 0 560 348" class="w-full h-auto select-none" role="img" aria-label="Verfahrensprinzip Laserauftragschweißen nach DVS-Merkblatt 3215">
    <defs>
      <marker id="lc-arrow-haz" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#0C537E" />
      </marker>
    </defs>

    <rect x="4" y="4" width="552" height="340" rx="12" fill="#F3F6F8" stroke="#C9D5DE" stroke-width="1.5" />

    <!-- Base Substrate: Nickel-Aluminium-Bronze -->
    <rect x="24" y="236" width="512" height="90" rx="4" fill="#C69D63" fill-opacity="0.34" stroke="#8C6733" stroke-width="1.5" />
    <text x="280" y="308" text-anchor="middle" style="font-size: 12.5px; font-weight: 700;" fill="#002D4C">Grundwerkstoff: Nickel-Aluminium-Bronze (Propellerblatt)</text>

    <!-- Minimal Heat Affected Zone (WEZ) -->
    <path d="M 28 236 L 320 236 C 330 247, 344 251, 358 236 L 28 236 Z"
          fill="#23A1E0" fill-opacity="0.24" stroke="#0C537E" stroke-width="1.2" stroke-dasharray="4 3" />
    <path d="M 28 245 L 316 245" stroke="#0C537E" stroke-width="1.2" stroke-dasharray="4 3" />

    <!-- Clad Layer (Left of melt pool) -->
    <path d="M 28 236 L 28 202 L 316 202 C 324 202, 330 212, 334 220 L 326 236 Z"
          fill="#009682" fill-opacity="0.86" stroke="#005A50" stroke-width="1.8" />
    <text x="172" y="224" text-anchor="middle" style="font-size: 12px; font-weight: 700;" fill="#FFFFFF">Dichte Reparaturschicht</text>

    <!-- Melt Pool -->
    <ellipse cx="344" cy="231" rx="26" ry="13" fill="#E65100" fill-opacity="0.9" stroke="#C82829" stroke-width="1.5" />

    <!-- Laser Beam Cone -->
    <polygon points="324,18 364,18 349,222 339,222" fill="#C82829" fill-opacity="0.24" />
    <polygon points="335,18 353,18 346,222 342,222" fill="#C82829" fill-opacity="0.72" />

    <!-- Coaxial Nozzle Body -->
    <polygon points="274,36 322,36 332,146 310,146 274,78" fill="#354B5C" stroke="#002D4C" stroke-width="1.5" />
    <polygon points="414,36 366,36 356,146 378,146 414,78" fill="#354B5C" stroke="#002D4C" stroke-width="1.5" />

    <!-- Powder / Wire Channels inside nozzle -->
    <polygon points="286,36 298,36 326,146 318,146" fill="#DAE1E6" />
    <polygon points="402,36 390,36 362,146 370,146" fill="#DAE1E6" />

    <!-- Powder / Gas Stream Arrows -->
    <line x1="322" y1="150" x2="338" y2="212" stroke="#005A50" stroke-width="2" stroke-dasharray="3 3" />
    <line x1="366" y1="150" x2="350" y2="212" stroke="#005A50" stroke-width="2" stroke-dasharray="3 3" />

    <!-- Shielding Gas Cloud -->
    <path d="M 304 162 C 296 194, 304 216, 326 224 M 384 162 C 392 194, 384 216, 362 224"
          fill="none" stroke="#23A1E0" stroke-width="2.2" stroke-dasharray="5 3" />

    <!-- Feed Direction Arrow -->
    <line x1="396" y1="190" x2="472" y2="190" stroke="#002D4C" stroke-width="2.5" />
    <polygon points="472,184 486,190 472,196" fill="#002D4C" />
    <text x="438" y="180" text-anchor="middle" style="font-size: 11px; font-weight: 700;" fill="#002D4C">Vorschub</text>

    <!-- Callout Labels -->
    <!-- Laser -->
    <text x="152" y="34" text-anchor="end" style="font-size: 12px; font-weight: 700;" fill="#C82829">Fokussierter Laserstrahl</text>
    <line x1="158" y1="30" x2="335" y2="30" stroke="#C82829" stroke-width="1.3" />

    <!-- Powder/Wire -->
    <text x="256" y="66" text-anchor="end" style="font-size: 11.5px; font-weight: 700;" fill="#002D4C">Pulver oder Draht</text>
    <text x="256" y="81" text-anchor="end" style="font-size: 10.5px;" fill="#354B5C">(koaxiale Düse)</text>
    <line x1="262" y1="68" x2="294" y2="68" stroke="#002D4C" stroke-width="1.3" />

    <!-- Shielding Gas -->
    <text x="428" y="116" style="font-size: 11.5px; font-weight: 700;" fill="#0C537E">Schutzgas</text>
    <text x="428" y="131" style="font-size: 10.5px;" fill="#354B5C">Argon / Helium</text>
    <text x="428" y="145" style="font-size: 10.5px;" fill="#354B5C">(gegen Oxidation)</text>
    <line x1="382" y1="128" x2="422" y2="128" stroke="#0C537E" stroke-width="1.3" />

    <!-- Melt pool -->
    <text x="406" y="226" style="font-size: 11.5px; font-weight: 700;" fill="#C82829">Lokales Schmelzbad</text>
    <line x1="372" y1="224" x2="400" y2="224" stroke="#C82829" stroke-width="1.3" />

    <!-- HAZ callout with pointer -->
    <line x1="178" y1="262" x2="178" y2="249" stroke="#0C537E" stroke-width="1.3" marker-end="url(#lc-arrow-haz)" />
    <text x="178" y="276" text-anchor="middle" style="font-size: 11px; font-weight: 700;" fill="#0C537E">Sehr schmale Wärmeeinflusszone (geringer Verzug)</text>
  </svg>
</template>
