<template>
  <svg viewBox="0 0 640 264" class="w-full h-auto select-none" role="img" aria-label="Gefügeveränderung und Temperaturfenster beim Schweißen von Nickel-Aluminium-Bronze">
    <defs>
      <marker id="nab-arrow-dark" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#002D4C" />
      </marker>
      <marker id="nab-arrow-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#C82829" />
      </marker>
    </defs>

    <!-- Background container -->
    <rect x="4" y="4" width="632" height="256" rx="12" fill="#F3F6F8" stroke="#C9D5DE" stroke-width="1.5" />

    <!-- Title inside diagram -->
    <text x="22" y="32" style="font-size: 14px; font-weight: 700;" fill="#002D4C">Thermische Gefüge-Falle beim konventionellen Schweißen</text>

    <!-- 4 Step Horizontal Chain -->
    <rect x="22" y="48" width="136" height="86" rx="8" fill="#FFFFFF" stroke="#B6C6D1" stroke-width="1.5" />
    <text x="90" y="71" text-anchor="middle" style="font-size: 12px; font-weight: 700;" fill="#0C537E">1. Wärmeeintrag</text>
    <text x="90" y="92" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">Hohe Energie beim</text>
    <text x="90" y="108" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">Lichtbogen-Prozess</text>

    <path d="M 161 91 L 173 91" stroke="#002D4C" stroke-width="2" marker-end="url(#nab-arrow-dark)" />

    <rect x="176" y="48" width="136" height="86" rx="8" fill="#FFFFFF" stroke="#B6C6D1" stroke-width="1.5" />
    <text x="244" y="71" text-anchor="middle" style="font-size: 12px; font-weight: 700;" fill="#0C537E">2. Abkühlung</text>
    <text x="244" y="92" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">Rasches Erstarren in</text>
    <text x="244" y="108" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">Wärmeeinflusszone</text>

    <path d="M 315 91 L 327 91" stroke="#002D4C" stroke-width="2" marker-end="url(#nab-arrow-dark)" />

    <rect x="330" y="48" width="136" height="86" rx="8" fill="#FFF6F6" stroke="#C82829" stroke-width="1.5" />
    <text x="398" y="71" text-anchor="middle" style="font-size: 12px; font-weight: 700;" fill="#C82829">3. Fehlgefüge</text>
    <text x="398" y="92" text-anchor="middle" style="font-size: 11.5px;" fill="#002D4C">Grobe Nadeln &amp;</text>
    <text x="398" y="108" text-anchor="middle" style="font-size: 11.5px; font-weight: 700;" fill="#C82829">instabile β'-Phase</text>

    <path d="M 469 91 L 481 91" stroke="#C82829" stroke-width="2" marker-end="url(#nab-arrow-red)" />

    <rect x="484" y="48" width="134" height="86" rx="8" fill="#C82829" />
    <text x="551" y="71" text-anchor="middle" style="font-size: 12px; font-weight: 700;" fill="#FFFFFF">4. Schaden</text>
    <text x="551" y="92" text-anchor="middle" style="font-size: 11.5px;" fill="#FFFFFF">Entaluminierung</text>
    <text x="551" y="108" text-anchor="middle" style="font-size: 11.5px;" fill="#FFE5E5">im Meerwasser</text>

    <!-- Bottom Full-Width Temperature Window -->
    <rect x="22" y="152" width="596" height="90" rx="8" fill="#FFFFFF" stroke="#B6C6D1" stroke-width="1.5" />
    <text x="38" y="176" style="font-size: 12.5px; font-weight: 700;" fill="#002D4C">Kritische Temperaturfenster (Regelwerk)</text>

    <rect x="38" y="190" width="564" height="24" rx="5" fill="#E6ECF0" />
    <rect x="38" y="190" width="166" height="24" rx="5" fill="#009682" />
    <text x="121" y="206" text-anchor="middle" style="font-size: 11px; font-weight: 700;" fill="#FFFFFF">≤ 250 °C Zwischenlage</text>

    <rect x="224" y="190" width="168" height="24" rx="2" fill="#C82829" />
    <text x="308" y="206" text-anchor="middle" style="font-size: 11px; font-weight: 700;" fill="#FFFFFF">300–400 °C Sperrbereich</text>

    <rect x="412" y="190" width="190" height="24" rx="5" fill="#0C537E" />
    <text x="507" y="206" text-anchor="middle" style="font-size: 11px; font-weight: 700;" fill="#FFFFFF">650–800 °C Glühen (≤ 50 °C/h)</text>

    <text x="38" y="232" style="font-size: 10.5px;" fill="#354B5C">Sperrbereich 300–400 °C vermeiden (Lloyd's Register) · Glühen bildet korrosionsanfällige β'-Phase zurück</text>
  </svg>
</template>
