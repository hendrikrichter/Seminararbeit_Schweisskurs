<template>
  <svg viewBox="0 0 640 246" class="w-full h-auto select-none" role="img" aria-label="Warum Propellerbronze beim klassischen Schweißen korrosionsanfällig wird">
    <defs>
      <marker id="nab-arrow-dark" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#002D4C" />
      </marker>
      <marker id="nab-arrow-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#C82829" />
      </marker>
    </defs>

    <!-- Background container -->
    <rect x="4" y="4" width="632" height="238" rx="12" fill="#F3F6F8" stroke="#C9D5DE" stroke-width="1.5" />

    <!-- Title inside diagram -->
    <text x="22" y="32" style="font-size: 14px; font-weight: 700;" fill="#002D4C">Warum klassisches Schweißen das Gefüge schädigt</text>

    <!-- 4 Step Horizontal Chain -->
    <rect x="22" y="50" width="136" height="92" rx="8" fill="#FFFFFF" stroke="#B6C6D1" stroke-width="1.5" />
    <text x="90" y="74" text-anchor="middle" style="font-size: 12.5px; font-weight: 700;" fill="#0C537E">1. Hohe Hitze</text>
    <text x="90" y="96" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">Lichtbogen bringt</text>
    <text x="90" y="113" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">viel Energie ins Blatt</text>

    <path d="M 161 96 L 173 96" stroke="#002D4C" stroke-width="2" marker-end="url(#nab-arrow-dark)" />

    <rect x="176" y="50" width="136" height="92" rx="8" fill="#FFFFFF" stroke="#B6C6D1" stroke-width="1.5" />
    <text x="244" y="74" text-anchor="middle" style="font-size: 12.5px; font-weight: 700;" fill="#0C537E">2. Rasche Abkühlung</text>
    <text x="244" y="96" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">Schmelze erstarrt</text>
    <text x="244" y="113" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">ungleichmäßig</text>

    <path d="M 315 96 L 327 96" stroke="#002D4C" stroke-width="2" marker-end="url(#nab-arrow-dark)" />

    <rect x="330" y="50" width="136" height="92" rx="8" fill="#FFF6F6" stroke="#C82829" stroke-width="1.5" />
    <text x="398" y="74" text-anchor="middle" style="font-size: 12.5px; font-weight: 700;" fill="#C82829">3. Fehlgefüge</text>
    <text x="398" y="96" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">Grobe, empfindliche</text>
    <text x="398" y="113" text-anchor="middle" style="font-size: 11.5px; font-weight: 700;" fill="#C82829">Kristallstruktur</text>

    <path d="M 469 96 L 481 96" stroke="#C82829" stroke-width="2" marker-end="url(#nab-arrow-red)" />

    <rect x="484" y="50" width="134" height="92" rx="8" fill="#C82829" />
    <text x="551" y="74" text-anchor="middle" style="font-size: 12.5px; font-weight: 700;" fill="#FFFFFF">4. Korrosion</text>
    <text x="551" y="96" text-anchor="middle" style="font-size: 11.5px;" fill="#FFFFFF">Meerwasser greift</text>
    <text x="551" y="113" text-anchor="middle" style="font-size: 11.5px;" fill="#FFE5E5">Schweißzone gezielt an</text>

    <!-- Simple Bottom Comparison Bar -->
    <rect x="22" y="158" width="290" height="66" rx="8" fill="#FFFFFF" stroke="#009682" stroke-width="1.5" />
    <text x="36" y="182" style="font-size: 12px; font-weight: 700;" fill="#005A50">Intakter Gusszustand</text>
    <text x="36" y="203" style="font-size: 11.5px;" fill="#002D4C">Gleichmäßiges Gefüge mit stabiler Oxidschicht</text>

    <rect x="328" y="158" width="290" height="66" rx="8" fill="#FFFFFF" stroke="#0C537E" stroke-width="1.5" />
    <text x="342" y="182" style="font-size: 12px; font-weight: 700;" fill="#0C537E">Gegenmaßnahme beim Lichtbogen</text>
    <text x="342" y="203" style="font-size: 11.5px;" fill="#002D4C">Aufwendiges Nachglühen im Ofen oft Pflicht</text>
  </svg>
</template>
