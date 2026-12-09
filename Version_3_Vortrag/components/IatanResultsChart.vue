<template>
  <svg viewBox="0 0 580 306" class="w-full h-auto select-none" role="img" aria-label="Laborergebnisse des gepulsten Laserauftragschweißens an Propellerbronze">
    <rect x="4" y="4" width="572" height="298" rx="12" fill="#F3F6F8" stroke="#C9D5DE" stroke-width="1.5" />

    <!-- Top Strip: Simple Study Setup -->
    <rect x="20" y="18" width="540" height="44" rx="8" fill="#FFFFFF" stroke="#C9D5DE" stroke-width="1.2" />
    <text x="34" y="36" style="font-size: 12px; font-weight: 700;" fill="#005A50">Laborstudie an Propellerbronze (Iatan et al. 2025)</text>
    <text x="34" y="53" style="font-size: 11px;" fill="#002D4C">Gepulst beschichtete Ein- und Mehrlagenschichten · Riss- und porenfreie metallurgische Bindung</text>

    <!-- Chart 1: Korrosionsbeständigkeit (~7x) -->
    <g transform="translate(20, 76)">
      <rect x="0" y="0" width="262" height="210" rx="10" fill="#FFFFFF" stroke="#C9D5DE" stroke-width="1.2" />
      <text x="16" y="24" style="font-size: 12.5px; font-weight: 700;" fill="#002D4C">Korrosionsbeständigkeit</text>
      <text x="16" y="40" style="font-size: 10.5px;" fill="#354B5C">Vergleich zum unbehandelten Guss</text>

      <line x1="16" y1="74" x2="16" y2="176" stroke="#C9D5DE" stroke-width="1" />

      <text x="20" y="88" style="font-size: 11px; font-weight: 600;" fill="#354B5C">Gusszustand (Referenz)</text>
      <rect x="16" y="96" width="24" height="26" rx="4" fill="#A8B9C4" />
      <text x="48" y="114" style="font-size: 12px; font-weight: 700;" fill="#354B5C">1×</text>

      <text x="20" y="142" style="font-size: 11px; font-weight: 700;" fill="#005A50">Gepulste Laserschicht</text>
      <rect x="16" y="150" width="168" height="28" rx="4" fill="#009682" />
      <text x="192" y="169" style="font-size: 13.5px; font-weight: 800;" fill="#005A50">~7× höher</text>

      <text x="16" y="196" style="font-size: 10px;" fill="#354B5C">Elektrochemischer Labortest</text>
    </g>

    <!-- Chart 2: Mikrohärte & Erosions-Korrosion (+28%) -->
    <g transform="translate(298, 76)">
      <rect x="0" y="0" width="262" height="96" rx="10" fill="#002D4C" />
      <text x="18" y="24" style="font-size: 11.5px; font-weight: 600;" fill="#DAE1E6">Gemessene Schichthärte</text>
      <text x="18" y="64" style="font-size: 30px; font-weight: 800;" fill="#FFFFFF">bis 304 <tspan style="font-size: 16px; font-weight: 600;" fill="#5CE0CE">HV</tspan></text>
      <text x="18" y="83" style="font-size: 11px;" fill="#DAE1E6">Deutlich härtere, feinkörnige Randzone</text>

      <rect x="0" y="108" width="262" height="102" rx="10" fill="#FFFFFF" stroke="#C9D5DE" stroke-width="1.2" />
      <text x="16" y="130" style="font-size: 12px; font-weight: 700;" fill="#002D4C">Erosions-Korrosions-Schutz</text>
      <text x="16" y="145" style="font-size: 10.5px;" fill="#354B5C">Laserbearbeitete Bronze vs. Guss</text>

      <rect x="16" y="156" width="136" height="15" rx="3" fill="#A8B9C4" />
      <text x="158" y="167" style="font-size: 10.5px; font-weight: 600;" fill="#354B5C">100 % Guss</text>

      <rect x="16" y="177" width="174" height="17" rx="3" fill="#0C537E" />
      <text x="196" y="189" style="font-size: 12px; font-weight: 800;" fill="#0C537E">+28 %</text>
    </g>
  </svg>
</template>
