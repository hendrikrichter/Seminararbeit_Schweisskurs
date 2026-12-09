<template>
  <svg viewBox="0 0 580 318" class="w-full h-auto select-none" role="img" aria-label="Experimentelle Ergebnisse des gepulsten Laserauftragschweißens an Nickel-Aluminium-Bronze">
    <rect x="4" y="4" width="572" height="310" rx="12" fill="#F3F6F8" stroke="#C9D5DE" stroke-width="1.5" />

    <!-- Top Strip: Study Setup -->
    <rect x="18" y="16" width="544" height="44" rx="8" fill="#FFFFFF" stroke="#C9D5DE" stroke-width="1.2" />
    <text x="30" y="34" style="font-size: 11.5px; font-weight: 700;" fill="#005A50">Versuchsaufbau (Iatan et al. 2025, Materials 18(18):4301)</text>
    <text x="30" y="51" style="font-size: 10.2px;" fill="#002D4C">Gegossene Ni-Al-Bronze + Cu38Ni-Pulver · Gepulster Laser (Trumpf TruPulse 556) · Ein- &amp; Mehrlagenschichten</text>

    <!-- Chart 1: Korrosionsbeständigkeit (~7x) -->
    <g transform="translate(18, 74)">
      <rect x="0" y="0" width="264" height="224" rx="10" fill="#FFFFFF" stroke="#C9D5DE" stroke-width="1.2" />
      <text x="18" y="26" style="font-size: 13px; font-weight: 700;" fill="#002D4C">Korrosionsbeständigkeit</text>
      <text x="18" y="43" style="font-size: 11px;" fill="#354B5C">Faktor gegenüber unbehandeltem Guss</text>

      <!-- Baseline vertical axis -->
      <line x1="18" y1="62" x2="18" y2="196" stroke="#C9D5DE" stroke-width="1.5" />

      <!-- Bar 1: Baseline (1x = 24px) -->
      <text x="22" y="82" style="font-size: 11px; font-weight: 600;" fill="#354B5C">Gusszustand (Referenz)</text>
      <rect x="18" y="90" width="24" height="28" rx="3" fill="#9FB1BE" />
      <text x="50" y="109" style="font-size: 12.5px; font-weight: 700;" fill="#354B5C">1×</text>

      <!-- Bar 2: Laser Cladding (7x = 168px) -->
      <text x="22" y="144" style="font-size: 11px; font-weight: 700;" fill="#005A50">Gepulste Laserschicht (Cu38Ni)</text>
      <rect x="18" y="152" width="168" height="32" rx="4" fill="#009682" />
      <text x="194" y="173" style="font-size: 14px; font-weight: 800;" fill="#005A50">~7× höher</text>

      <text x="18" y="209" style="font-size: 10px;" fill="#354B5C">Elektrochemische Korrosionsprüfung im Labor</text>
    </g>

    <!-- Chart 2: Erosions-Korrosion (+28%) & Mikrohärte (304 HV0,2) -->
    <g transform="translate(298, 74)">
      <!-- Top Box: Mikrohärte Big Metric -->
      <rect x="0" y="0" width="264" height="100" rx="10" fill="#002D4C" />
      <text x="18" y="24" style="font-size: 11px; font-weight: 600;" fill="#C9D5DE">Gemessene Schichthärte (Iatan et al. 2025)</text>
      <text x="18" y="63" style="font-size: 30px; font-weight: 800;" fill="#FFFFFF">bis 304 <tspan style="font-size: 16px; font-weight: 700;" fill="#5CE0CE">HV 0,2</tspan></text>
      <text x="18" y="84" style="font-size: 11px;" fill="#E2EAF0">Riss- und porenfreie metallurgische Bindung</text>

      <!-- Bottom Box: Erosions-Korrosion +28% -->
      <rect x="0" y="112" width="264" height="112" rx="10" fill="#FFFFFF" stroke="#C9D5DE" stroke-width="1.2" />
      <text x="16" y="134" style="font-size: 12.5px; font-weight: 700;" fill="#002D4C">Erosions-Korrosions-Widerstand</text>
      <text x="16" y="150" style="font-size: 10.5px;" fill="#354B5C">Laserbearbeitete Ni-Al-Bronze vs. Guss</text>

      <line x1="16" y1="160" x2="16" y2="206" stroke="#C9D5DE" stroke-width="1.5" />

      <rect x="16" y="162" width="136" height="17" rx="3" fill="#9FB1BE" />
      <text x="158" y="175" style="font-size: 11px; font-weight: 600;" fill="#354B5C">100 % Guss</text>

      <rect x="16" y="185" width="174" height="19" rx="3" fill="#0C537E" />
      <text x="196" y="199" style="font-size: 12.5px; font-weight: 800;" fill="#0C537E">+28 %</text>
    </g>
  </svg>
</template>
