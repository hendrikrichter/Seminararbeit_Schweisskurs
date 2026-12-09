---
theme: default
layout: default
title: Kavitationsbeständige Instandsetzung von Schiffspropellern aus Nickel-Aluminium-Bronze mittels Laserauftragschweißen
aspectRatio: 16/9
canvasWidth: 980
fonts:
  sans: IBM Plex Sans
  mono: IBM Plex Mono
transition: fade
highlighter: shiki
drawings:
  persist: false
---

<!-- Slide 1: Titelfolie im modernisierten KIT-Split-Design -->
<div class="w-full h-full grid grid-cols-12 bg-white overflow-hidden">
<!-- Linke KIT-Grüne Hauptfläche -->
<div class="col-span-7 bg-[#009682] text-white flex flex-col justify-between relative overflow-hidden">
<svg viewBox="0 0 320 320" class="absolute -bottom-24 -right-24 w-80 h-80 pointer-events-none opacity-15" aria-hidden="true">
<circle cx="160" cy="160" r="136" fill="none" stroke="#FFFFFF" stroke-width="22" />
<circle cx="160" cy="160" r="88" fill="none" stroke="#FFFFFF" stroke-width="10" />
</svg>

<div class="px-11 pt-9 pb-6 flex-1 flex flex-col justify-between relative z-10">
<div class="flex items-center gap-3">
<span class="px-3 py-1 rounded-full bg-white/18 border border-white/25 text-[12px] font-semibold tracking-wider uppercase text-white">
KIT · Schweißtechnik (WS 26/27)
</span>
</div>

<div class="my-auto pr-3">
<h1 class="!text-white !text-[30px] !leading-[1.16] font-bold tracking-tight !m-0 !mb-5">
Kavitationsbeständige Instandsetzung von Schiffspropellern aus Nickel-Aluminium-Bronze mittels Laserauftragschweißen
</h1>
<div class="w-16 h-1 bg-white/90 rounded-full mb-4"></div>
<p class="text-[15px] leading-[1.45] text-white/95 m-0 max-w-[94%]">
Warum klassisches Schweißen an Propellerbronze Grenzen hat – und was gepulste Laserprozesse besser machen
</p>
</div>
</div>

<div class="bg-[#005A50] px-11 py-4 text-[13px] leading-[1.5] text-white relative z-10 border-t border-white/20">
<div class="font-semibold">Erarbeitet von Hendrik Richter &amp; Felix Liebelt · Vortrag: Felix Liebelt</div>
<div class="text-white/90">Dozent: Dr. Majid Farajian · Datum: 07.12.2026</div>
</div>
</div>

<!-- Rechte Weiße Präsentationsfläche -->
<div class="col-span-5 bg-white px-8 py-8 flex flex-col justify-between items-center relative overflow-hidden">
<div class="w-full flex justify-end relative z-10">
<img src="/images/kit-logo.svg" alt="KIT Logo" class="h-8 w-auto" />
</div>

<div class="my-auto relative w-[320px] h-[320px] flex items-center justify-center">
<svg viewBox="0 0 340 340" class="absolute inset-0 w-full h-full pointer-events-none" aria-hidden="true">
<circle cx="170" cy="170" r="158" fill="#F7FAFC" stroke="#DAE1E6" stroke-width="1.5" />
</svg>
<img src="/images/propeller-hero.jpg" alt="Schiffspropeller aus Nickel-Aluminium-Bronze" class="relative z-10 w-[290px] h-[290px] object-contain mix-blend-multiply" />
</div>

<div class="w-full flex justify-center relative z-10">
<span class="px-4 py-1.5 rounded-full bg-[#F3F6F8] border border-[#C9D5DE] text-[12px] font-semibold text-[#002D4C]">
Werkstoff: Nickel-Aluminium-Bronze · Größe bis 160 t
</span>
</div>
</div>
</div>

<!--
Redezeit: 0,50 Min. (Gesamt: 0,50 / 10,00 Min.)

Vortragstext (Plenum):
- Kurze Begrüßung des Kurses und von Dr. Farajian.
- Einstieg: Schiffspropeller sind riesige, dynamisch hoch belastete Bauteile im Meerwasser. Werden sie beschädigt, reicht einfaches „Drüberschweißen“ nicht aus.
- Heute zeigen wir in zehn Minuten: Warum klassische Reparaturen an Propellerbronze schnell an ihre Grenzen stoßen und welches Potenzial gepulstes Laserauftragschweißen bietet.

Deep-Dive für Dozentenfragen:
- Standardwerkstoff im Großschiffbau: Nickel-Aluminium-Bronze (CuAl10Fe5Ni5-C bzw. CU3 nach IACS UR W24).

Überleitung:
Warum repariert man solche Propeller überhaupt aufwendig, statt einfach einen neuen zu bestellen?
-->

---

<KitChrome section="1. Motivation & Wirtschaftlichkeit" title="Großpropeller bis 160 t rechtfertigen komplexe Reparatur statt teurem Neuguss" source="Quellen: Mecklenburger Metallguss (MMG), Wärtsilä Propulsion Services (2022), Ship Universe" :page="2" :total="11">
<div class="grid grid-cols-3 gap-5 mb-5">
<div class="kit-card-accent p-5 flex flex-col justify-between">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50]">Bauteildimension</div>
<div class="text-[38px] font-extrabold text-[#002D4C] leading-none my-3 tabular-nums">bis 160 t</div>
<p class="text-[13.5px] leading-[1.42] text-[#002D4C] m-0">
Masse großer Handelsschiff-Propeller unter dauerhafter Biege- und Meerwasserlast
</p>
</div>

<div class="kit-card-accent p-5 flex flex-col justify-between">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50]">Kosten eines Austauschs</div>
<div class="text-[35px] font-extrabold text-[#002D4C] leading-none my-3 tabular-nums">75–350 Tsd. $</div>
<p class="text-[13.5px] leading-[1.42] text-[#002D4C] m-0">
Gesamtkosten inklusive Trockendock, Demontage und Ausrichtung
</p>
</div>

<div class="bg-[#F2FAF8] border border-[#9FD5CC] border-t-[3.5px] border-t-[#009682] rounded-[10px] p-5 flex flex-col justify-between">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50]">Hebel der Reparatur</div>
<div class="text-[38px] font-extrabold text-[#005A50] leading-none my-3 tabular-nums">60–70 %</div>
<p class="text-[13.5px] leading-[1.42] text-[#002D4C] m-0">
geringere Kosten gegenüber einem kompletten Propeller-Neuguss
</p>
</div>
</div>

<div class="bg-[#002D4C] text-white rounded-xl px-6 py-4 flex items-center justify-between gap-6">
<div>
<div class="text-[12px] font-bold uppercase tracking-wider text-[#5CE0CE] mb-0.5">Zeitdruck als Treiber</div>
<p class="text-[14.5px] leading-[1.4] m-0 text-white">
Ein Neuguss dauert oft mehrere Monate – jeder Tag im Trockendock kostet den Reeder.
</p>
</div>
<div class="shrink-0 px-4 py-2 rounded-lg bg-[#005A50] border border-[#009682] text-[13px] font-semibold text-white tabular-nums">
Amortisation über Treibstoffersparnis: ca. 1–3 Monate
</div>
</div>
</KitChrome>

<!--
Redezeit: 0,75 Min. (Gesamt: 1,25 / 10,00 Min.)

Vortragstext (Plenum):
- Ein großer Schiffspropeller wiegt bis zu 160 Tonnen. Der komplette Wechsel im Trockendock kostet rund 75.000 bis 350.000 Dollar und ein Neuguss dauert oft Monate.
- Eine fachgerechte Schweißreparatur spart rund 60 bis 70 Prozent der Kosten. Weil der instandgesetzte Propeller danach wieder effizienter läuft und Treibstoff spart, macht sich die Reparatur oft schon nach ein bis drei Monaten bezahlt.

Deep-Dive für Dozentenfragen:
- Reiner Neupreis eines Propellers laut Branchenratgeber: 30.000–120.000 USD.
- Die Werte 60–70 % Ersparnis, bis zu 5 % Effizienzgewinn und 1–3 Monate Amortisation stammen aus der Wärtsilä-Praxisbroschüre (2022), unabhängige wissenschaftliche Vollkosten-Benchmarks fehlen.

Überleitung:
Was genau schädigt einen so massiven Bronze-Propeller im Betrieb eigentlich am häufigsten?
-->

---

<KitChrome section="2. Schadensmechanismus" title="Kavitation zerstört die Blattoberfläche mechanisch und chemisch" source="Quelle: Basumatary & Wood (2017), Wear 376–377 (DOI: 10.1016/j.wear.2017.01.047)" :page="3" :total="11">
<div class="grid grid-cols-12 gap-6 items-center">
<div class="col-span-6 flex flex-col gap-3">
<div class="rounded-xl overflow-hidden border border-[#C9D5DE] bg-[#F3F6F8]">
<img src="/images/cavitation-tunnel.jpg" alt="Kavitationstunnel" class="w-full h-[156px] object-cover object-center" />
<div class="px-3.5 py-1.5 text-[12px] font-semibold text-[#002D4C]">
Dampfblasenbildung am Propeller im Strömungskanal
</div>
</div>
<div class="rounded-xl overflow-hidden border border-[#EEC2C2] bg-[#FFF6F6]">
<img src="/images/cavitation-damage.jpg" alt="Kavitationsschaden am Propellerblatt" class="w-full h-[156px] object-cover object-bottom" />
<div class="px-3.5 py-1.5 text-[12px] font-semibold text-[#C82829]">
Typischer Materialausbruch an der Blattkante
</div>
</div>
</div>

<div class="col-span-6 relative flex flex-col gap-2.5 pl-1">
<div class="absolute left-[19px] top-6 bottom-6 w-[2px] bg-[#C9D5DE] pointer-events-none"></div>

<div v-click class="relative flex items-start gap-3.5 kit-card-white px-4 py-3">
<span class="relative z-10 shrink-0 w-7 h-7 rounded-full bg-[#0C537E] text-white text-[12.5px] font-bold flex items-center justify-center tabular-nums">1</span>
<div>
<div class="text-[13.5px] font-bold text-[#0C537E]">Lokaler Druckabfall</div>
<p class="text-[13px] leading-[1.35] m-0 mt-0.5 text-[#002D4C]">
Auf der Blattsaugseite fällt der Wasserdruck stark ab.
</p>
</div>
</div>

<div v-click class="relative flex items-start gap-3.5 kit-card-white px-4 py-3">
<span class="relative z-10 shrink-0 w-7 h-7 rounded-full bg-[#23A1E0] text-white text-[12.5px] font-bold flex items-center justify-center tabular-nums">2</span>
<div>
<div class="text-[13.5px] font-bold text-[#0C537E]">Dampfblasenbildung</div>
<p class="text-[13px] leading-[1.35] m-0 mt-0.5 text-[#002D4C]">
Im Unterdruck entstehen unzählige kleine Dampfblasen.
</p>
</div>
</div>

<div v-click class="relative flex items-start gap-3.5 kit-card-white px-4 py-3">
<span class="relative z-10 shrink-0 w-7 h-7 rounded-full bg-[#009682] text-white text-[12.5px] font-bold flex items-center justify-center tabular-nums">3</span>
<div>
<div class="text-[13.5px] font-bold text-[#005A50]">Heftige Implosion</div>
<p class="text-[13px] leading-[1.35] m-0 mt-0.5 text-[#002D4C]">
Steigt der Druck wieder, kollabieren die Blasen mit extremen Druckstößen.
</p>
</div>
</div>

<div v-click class="relative flex items-start gap-3.5 bg-[#FFF6F6] border border-[#EEC2C2] rounded-[10px] px-4 py-3">
<span class="relative z-10 shrink-0 w-7 h-7 rounded-full bg-[#C82829] text-white text-[12.5px] font-bold flex items-center justify-center tabular-nums">4</span>
<div>
<div class="text-[13.5px] font-bold text-[#C82829]">Risse &amp; Meerwasser-Abtrag</div>
<p class="text-[13px] leading-[1.35] m-0 mt-0.5 text-[#002D4C]">
Mikrorisse öffnen das Metall – <strong>56 % des Schadens</strong> entstehen durch Korrosion.
</p>
</div>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,00 Min. (Gesamt: 2,25 / 10,00 Min.)

Vortragstext (Plenum):
- Der Hauptfeind eines Propellers ist die Kavitation – gut sichtbar oben im Versuchskanal und unten als lochfraßartiger Ausbruch an der Eintrittskante.
- Wenn sich das Blatt schnell dreht, fällt der Druck auf einer Seite so stark ab, dass Wasser kalt zu sieden beginnt. Es bilden sich Dampfblasen.
- Gelangen diese Blasen wieder in Bereiche höheren Drucks, fallen sie schlagartig zusammen und schießen winzige Wasserstrahlen aufs Metall. Das reißt die Schutzschicht auf und über die Hälfte des Materialverlusts entsteht dann im Zusammenspiel mit Salzwasser-Korrosion.

Deep-Dive für Dozentenfragen:
- Basumatary & Wood (2017): Druckstöße öffnen 5–10 µm tiefe Mikrorisse bevorzugt an Alpha/Kappa-Phasengrenzen, 56 % Synergieanteil durch Korrosion in Meerwasser.

Überleitung:
Wenn wir diese ausgebrochenen Stellen nun reparieren wollen, reagiert der Propellerwerkstoff leider sehr empfindlich auf Schweißhitze.
-->

---

<KitChrome section="2. Werkstoffproblem" title="Hohe Schweißhitze macht Propellerbronze im Meerwasser korrosionsanfällig" source="Quellen: Deutsches Kupferinstitut (DKI i006), IACS UR W24 (Dez. 2024), Cobo Ocejo et al." :page="4" :total="11">
<div class="grid grid-cols-12 gap-5 items-center">
<div class="col-span-8">
<NabMetallurgyDiagram />
</div>

<div class="col-span-4 flex flex-col gap-4">
<div class="kit-card-white p-4">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#005A50] mb-1">Warum diese Legierung?</div>
<div class="text-[15.5px] font-bold text-[#002D4C] mb-2">Nickel-Aluminium-Bronze</div>
<p class="text-[13px] leading-[1.42] m-0 text-[#002D4C]">
Hohe Festigkeit und eine selbstbildende Oxidschicht schützen das Blatt im Salzwasser.
</p>
</div>

<div class="bg-[#FFF6F6] border border-[#EEC2C2] rounded-[10px] p-4">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#C82829] mb-1">Das Problem beim Schweißen</div>
<p class="text-[13px] leading-[1.42] m-0 text-[#002D4C]">
Zu hohe Wärme und schnelles Abkühlen zerstören diese Schutzstruktur – genau die Schweißzone korrodiert dann zuerst.
</p>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,00 Min. (Gesamt: 3,25 / 10,00 Min.)

Vortragstext (Plenum):
- Schiffspropeller bestehen meist aus Nickel-Aluminium-Bronze. Im langsamen Gusszustand bildet sie ein sehr stabiles, gleichmäßiges Gefüge mit einer schützenden Oxidschicht an der Oberfläche.
- Schweißt man nun klassisch mit viel Hitze, kühlt das Metall rund um die Naht anschließend zu schnell ab. Dabei entsteht eine grobe, ungünstige Kristallstruktur.
- Im Salzwasser wird genau diese geschädigte Zone bevorzugt angegriffen. Deshalb muss man beim klassischen Schweißen oft hinterher das ganze Bauteil aufwendig im Ofen nachglühen, um das Gefüge wieder zu beruhigen.

Deep-Dive für Dozentenfragen:
- Legierung: CuAl10Fe5Ni5-C (CU3, 77–82 % Cu, 7–11 % Al, je 2–6 % Fe/Ni, Zugfestigkeit ≥ 590 N/mm², Blei ≤ 0,03 % gegen Heißrisse).
- Gefüge-Mechanismus: Rasche Abkühlung erzeugt grobe Widmannstätten-Strukturen und metastabilen Beta-Strich-Martensit, der selektive Phasenkorrosion (Entaluminierung) antreibt (Cobo Ocejo et al.).
- Temperaturgrenzen: Zwischenlagentemperatur ≤ 250 °C, Sperrbereich 300–400 °C vermeiden (Lloyd's Register), Glühen bei 650–800 °C mit Abkühlung ≤ 50 °C/h bis 200 °C.

Überleitung:
Dazu kommen strenge Vorschriften im Schiffbau – genau die bremsen klassische Verfahren stark aus.
-->

---

<KitChrome section="3. Klassische Grenzen & Regeln" title="Strenge Schiffbau-Regeln und Verzug begrenzen klassisches Lichtbogenschweißen" source="Quellen: IACS UR W24 (Dez. 2024), Lloyd's Register Rules for Materials (2022)" :page="5" :total="11">
<div class="grid grid-cols-12 gap-5 items-center">
<div class="col-span-6">
<IacsZonesDiagram />
</div>

<div class="col-span-6 flex flex-col gap-3">
<div class="kit-card-white p-4">
<div class="text-[13.5px] font-bold text-[#002D4C] mb-1">1. Verzug an dünnen Blattkanten</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Konventionelles Lichtbogenschweißen bringt viel Wärme ein und verzieht strömungssensible Konturen.
</p>
</div>

<div class="kit-card-white p-4">
<div class="text-[13.5px] font-bold text-[#002D4C] mb-1">2. Hoher Werkstatt- und Glühaufwand</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Propeller müssen in eine zugfreie Halle demontiert, mit reinem Schutzgas geschweißt und oft spannungsarmgeglüht werden.
</p>
</div>

<div class="bg-[#002D4C] text-white rounded-[10px] p-4">
<div class="text-[13.5px] font-bold text-[#5CE0CE] mb-1">3. Höchststrenge Endkontrolle</div>
<p class="text-[13px] leading-[1.4] m-0 text-white/95">
Obwohl man an der Wurzel gar nicht schweißen darf, gilt für jede äußere Naht derselbe harte Prüfstandard.
</p>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 4,50 / 10,00 Min.)

Vortragstext (Plenum):
- Im Schiffbau darf man nicht einfach überall schweißen. An der Blattwurzel treten die höchsten Zug- und Biegekräfte auf – diese Zone ist fürs Schweißen tabu. Nur weiter außen darf überhaupt regulär repariert werden.
- In der Praxis schweißt man meist mit Metall-Inertgas oder Stabelektrode in einer geschützten Halle. Der Nachteil bleibt der hohe Wärmeeintrag: Dünne Blattkanten verziehen sich leicht und oft wird ein langes Nachglühen nötig.
- Und jede einzelne Reparaturnaht wird am Ende so streng auf kleinste Risse geprüft, als läge sie direkt in der kritischen Blattwurzel.

Deep-Dive für Dozentenfragen:
- Norm: IACS UR W24 (Rev. 5, Dez. 2024) unterteilt in Zonen A, B und C. Bei stark gepfeilten High-Skew-Propellern (> 25°) wandern hohe Spannungen bis 0,9 R nach außen, sodass Zone C komplett entfällt.
- Prozesse: MIG (131) oder SMAW (111) bevorzugt in Wannenlage mit 100 % Ar oder Ar/He (kein CO2 wegen Al-Oxidation). Kleinstnähte < 5 cm² verboten. Abnahme mittels Farbeindringprüfung (ISO 3452-1).
- Unterwasser-Abgrenzung: Nasses Unterwasserschweißen (AWS D3.6M / DVS 1801) ist für strukturelle Bronzepropeller wegen Wasserabschreckung und Wasserstoff nicht zugelassen – unter Wasser nur Richten, Kürzen, Polieren.

Überleitung:
Genau diese Probleme – zu viel Hitze und zu viel Verzug – löst das Laserauftragschweißen mit einem ganz anderen Ansatz.
-->

---

<KitChrome section="4. Schwerpunkt: Laserauftragschweißen" title="Laserauftragschweißen verbindet echte Metallbindung mit minimaler Wärmebelastung" source="Quellen: DVS-Merkblatt 3215, Iatan et al. (2025, Materials), Deutsches Kupferinstitut (DKI i006)" :page="6" :total="11">
<div class="grid grid-cols-12 gap-5 items-center">
<div class="col-span-7">
<LaserCladdingDiagram />
</div>

<div class="col-span-5 flex flex-col gap-3">
<div class="bg-[#F2FAF8] border border-[#9FD5CC] rounded-[10px] p-4">
<div class="text-[13.5px] font-bold text-[#005A50] mb-1">Minimaler Verzug</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Gezielte Hitze schont dünne Blattgeometrien und hält die Wärmeeinflusszone extrem schmal.
</p>
</div>

<div class="kit-card-white p-4">
<div class="text-[13.5px] font-bold text-[#002D4C] mb-1">Echte Verschmelzung</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Feste metallurgische Bindung statt bloßem Aufspritzen – ideal gegen Kavitationsschläge.
</p>
</div>

<div class="kit-card p-4">
<div class="text-[13.5px] font-bold text-[#0C537E] mb-1">Feinkörnige Schutzschicht</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Das kleine Schmelzbad erstarrt schnell und macht die Oberfläche hart und widerstandsfähig.
</p>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,00 Min. (Gesamt: 5,50 / 10,00 Min.)

Vortragstext (Plenum):
- Wie funktioniert das Laserauftragschweißen? Ein fokussierter Laserstrahl schmilzt die geschädigte Propeller-Oberfläche nur hauchdünn und exakt an der benötigten Stelle auf.
- Gleichzeitig bläst eine koaxiale Düse feines Metallpulver oder führt einen Draht direkt in dieses kleine Schmelzbad, abgeschirmt von Schutzgas wie Argon.
- Der Vorteil liegt auf der Hand: Die Wärmeeinflusszone bleibt winzig, das Blatt verzieht sich kaum und trotzdem entsteht eine echte, hochfeste Schweißverbindung direkt mit dem Grundwerkstoff.

Deep-Dive für Dozentenfragen:
- Normative Einordnung: DVS-Merkblatt 3215 (Laserstrahl-Auftragschweißen) ergänzend zu DVS 3010 (Lichtbogen-Auftragschweißen).
- Abgrenzung zu thermischem Spritzen: Dort oft nur mechanische Verklammerung mit Risiko des Abplatzens unter zyklischen Kavitations-Druckstößen, beim Laser Cladding echte schmelzmetallurgische Anbindung bei geringer Aufmischung.

Überleitung:
Auf dem Papier klingt das perfekt – allerdings macht es uns ausgerechnet die Bronze-Legierung dem Laser physikalisch schwer.
-->

---

<KitChrome section="4. Prozessphysik bei Bronze" title="Gepulste Laserführung meistert Reflexion, Wärmeleitung und Oxidschicht bei Bronze" source="Quellen: Iatan et al. (2025, Materials 18(18):4301), Deutsches Kupferinstitut (DKI i006)" :page="7" :total="11">
<div class="grid grid-cols-3 gap-4 mb-4">
<div class="kit-card-white overflow-hidden flex flex-col justify-between border-t-[3.5px] border-t-[#C82829]">
<div class="p-4 pb-3">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#C82829] mb-1.5">Hürde 1 · Optik</div>
<h3 class="!text-[16px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-2">Starke Laser-Reflexion</h3>
<p class="text-[13px] leading-[1.42] text-[#002D4C] m-0">
Der hohe Kupferanteil spiegelt übliches Laserlicht zu einem Großteil einfach zurück.
</p>
</div>
<div class="px-4 py-3 bg-[#F2FAF8] border-t border-[#9FD5CC] text-[12.5px] leading-[1.35] font-semibold text-[#005A50]">
Lösung: Kurze, energiereiche Laserpulse koppeln sicher ein
</div>
</div>

<div class="kit-card-white overflow-hidden flex flex-col justify-between border-t-[3.5px] border-t-[#0C537E]">
<div class="p-4 pb-3">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#0C537E] mb-1.5">Hürde 2 · Thermik</div>
<h3 class="!text-[16px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-2">Schnelle Wärmeableitung</h3>
<p class="text-[13px] leading-[1.42] text-[#002D4C] m-0">
Bronze leitet Wärme mit <strong>42 W/(m·K)</strong> rasch aus der Schweißstelle ins massive Blatt ab.
</p>
</div>
<div class="px-4 py-3 bg-[#F2FAF8] border-t border-[#9FD5CC] text-[12.5px] leading-[1.35] font-semibold text-[#005A50]">
Lösung: Hohe lokale Leistungsdichte hält das Schmelzbad stabil
</div>
</div>

<div class="kit-card-white overflow-hidden flex flex-col justify-between border-t-[3.5px] border-t-[#23A1E0]">
<div class="p-4 pb-3">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#0C537E] mb-1.5">Hürde 3 · Chemie</div>
<h3 class="!text-[16px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-2">Hartnäckige Oxide</h3>
<p class="text-[13px] leading-[1.42] text-[#002D4C] m-0">
Aluminium bildet leicht hochschmelzende Oxide – es drohen Poren und Einschlüsse.
</p>
</div>
<div class="px-4 py-3 bg-[#F2FAF8] border-t border-[#9FD5CC] text-[12.5px] leading-[1.35] font-semibold text-[#005A50]">
Lösung: Saubere Schutzgas-Abschirmung verhindert Oxidation
</div>
</div>
</div>

<div class="bg-[#002D4C] text-white rounded-xl px-5 py-3.5">
<div class="text-[13.5px] leading-[1.4]">
<strong class="text-[#5CE0CE]">Kernerkenntnis:</strong> Gepulste Laser liefern genug Spitzenleistung für ein stabiles Schmelzbad und lassen das Bauteil zwischen den Pulsen kurz abkühlen.
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 6,75 / 10,00 Min.)

Vortragstext (Plenum):
- Warum nutzt man Laser Cladding nicht schon überall am Propeller? Drei physikalische Hürden machen Bronze anspruchsvoll:
- Erstens spiegelt Kupfer übliches Infrarot-Laserlicht stark zurück. Zweitens leitet die Legierung Wärme extrem schnell in das große Blatt ab – das Schmelzbad droht sofort wieder zu erstarren. Drittens bildet das enthaltene Aluminium sehr schnell harte Oxide, die Poren verursachen können.
- Die Lösung ist eine gepulste Laserführung mit sauberem Schutzgas: Kurze, sehr starke Pulse schmelzen das Material zuverlässig auf, während die Pausen dazwischen die Gesamtwärme im Bauteil gering halten.

Deep-Dive für Dozentenfragen:
- Nahinfrarot-Laser (~1 µm Wellenlänge) werden von Kupfer stark reflektiert. Alternative in der Forschung: grüne (515 nm) oder blaue (450 nm) Laserquellen mit höherer Grundabsorption.
- Wärmeleitfähigkeit NAB ca. 42 W/(m·K), Al2O3-Schmelzpunkt > 2000 °C.

Überleitung:
Welche Verbesserungen sich damit im Labor tatsächlich messen lassen, zeigen aktuelle Versuche.
-->

---

<KitChrome section="4. Laborergebnisse & Einordnung" title="Im Labor erreicht gepulstes Cladding bis 304 HV und siebenfachen Korrosionsschutz" source="Quellen: Iatan et al. (2025, Materials), RAMLAB (WAAMpeller), Naval Group (Andromeda)" :page="8" :total="11">
<div class="grid grid-cols-12 gap-5 items-center">
<div class="col-span-7">
<IatanResultsChart />
</div>

<div class="col-span-5 flex flex-col gap-3">
<div class="bg-[#F2FAF8] border border-[#9FD5CC] rounded-[10px] p-4">
<div class="text-[13.5px] font-bold text-[#005A50] mb-1">Überzeugende Labordaten</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Riss- und porenfreie Schichten mit feinem Gefüge steigern Härte sowie Korrosions- und Erosionsschutz deutlich.
</p>
</div>

<div class="kit-card-white p-4">
<div class="text-[13.5px] font-bold text-[#002D4C] mb-1.5">Rolle im Vergleich zu anderen Verfahren</div>
<div class="text-[12.5px] leading-[1.42] text-[#002D4C] space-y-1.5">
<div><strong class="text-[#005A50]">• Laserauftragschweißen:</strong> Höchste Präzision für lokale Kavitationsschäden an dünnen Kanten</div>
<div><strong class="text-[#0C537E]">• Lichtbogen &amp; Draht-3D-Druck:</strong> Hohe Aufbaurate für große Volumina und ganze Blätter</div>
</div>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 8,00 / 10,00 Min.)

Vortragstext (Plenum):
- Aktuelle Laborstudien aus 2025 zeigen sehr starke Ergebnisse: Gepulstes Laserauftragschweißen erzeugt auf Propellerbronze dichte, riss- und porenfreie Schutzschichten.
- Die Härte steigt auf bis zu 304 Vickers, der Korrosionsschutz im Labortest um rund das Siebenfache und der Widerstand gegen kombinierte Erosion und Korrosion um 28 Prozent.
- Wichtig ist die richtige Einordnung: Der Laser ersetzt nicht alle anderen Verfahren. Für den Aufbau großer Volumina oder ganzer Blätter sind klassischer Lichtbogen oder robotergeführter Draht-3D-Druck schneller. Seine Stärke hat der Laser genau bei hochpräzisen, dünnen Reparaturschichten gegen Kavitation.

Deep-Dive für Dozentenfragen:
- Iatan et al. (2025, Materials 18(18):4301): Gegossenes NAB-Substrat + Cu38Ni-Pulver, gepulster Festkörperlaser Trumpf TruPulse 556, Mikrohärte bis 304 HV0,2, ~7× höhere Korrosionsbeständigkeit.
- Weitere Literatur: Pi et al. (2025, Scientific Reports) zu ZCuAl8Mn13Fe3Ni2, plus Coatings 16(2):232 (WC-verstärkte NAB-Schichten).
- Drahtlichtbogen-3D-Druck (WAAM): RAMLAB „WAAMpeller“ (1.350 mm, 298 Lagen, Bureau Veritas 2017), Naval Group „Andromeda“ (2,5 m, 2021). Wärmearmes CMT-WAAM unterdrückt die instabile β'-Phase fast vollständig.

Überleitung:
Nach dem Schweißen ist der Propeller allerdings noch nicht fertig – und vor dem Einsatz auf großen Werften stehen noch offene Hürden.
-->

---

<KitChrome section="5. Nachbearbeitung & Realitätscheck" title="Politur sichert Effizienz – für die Werft fehlen noch Langzeittests und Zulassung" source="Quellen: ISO 484 / 1940, Wärtsilä (2022), Navalis Group, IACS UR W24" :page="9" :total="11">
<div class="flex flex-col gap-4">
<PostProcessingFlow />

<div class="grid grid-cols-2 gap-4 items-stretch">
<div class="kit-card-accent p-4">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#005A50] mb-1">Heute bereits Realität</div>
<h2 class="!text-[16px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-2.5">Wellen &amp; Ventile im Einsatz</h2>
<div class="text-[13px] leading-[1.42] text-[#002D4C] space-y-1.5">
<div class="flex items-start gap-2">
<span class="shrink-0 mt-0.5 w-4 h-4 rounded-full bg-[#009682] text-white text-[10px] font-bold flex items-center justify-center">✓</span>
<span>Rissfreie Schichten auf Propellerbronze im Labor bewiesen</span>
</div>
<div class="flex items-start gap-2">
<span class="shrink-0 mt-0.5 w-4 h-4 rounded-full bg-[#009682] text-white text-[10px] font-bold flex items-center justify-center">✓</span>
<span>An Antriebswellen, Ventilen und Motorteilen bereits kommerziell genutzt</span>
</div>
</div>
</div>

<div class="kit-card-danger p-4">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#C82829] mb-1">Warum noch kein Werft-Standard?</div>
<h2 class="!text-[16px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-2.5">Offene Transfer-Hürden</h2>
<div class="text-[13px] leading-[1.42] text-[#002D4C] space-y-1.5">
<div class="flex items-start gap-2">
<span class="shrink-0 mt-0.5 w-4 h-4 rounded-full bg-[#C82829] text-white text-[10px] font-bold flex items-center justify-center">!</span>
<span><strong>Langzeittests:</strong> Kavitations- und Ermüdungsversuche unter Realströmung fehlen</span>
</div>
<div class="flex items-start gap-2">
<span class="shrink-0 mt-0.5 w-4 h-4 rounded-full bg-[#C82829] text-white text-[10px] font-bold flex items-center justify-center">!</span>
<span><strong>Robotik &amp; Norm:</strong> Bahnplanung an Großblättern sowie Schiffbau-Zulassung stehen aus</span>
</div>
</div>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 9,25 / 10,00 Min.)

Vortragstext (Plenum):
- Egal welches Schweißverfahren man nutzt: Danach folgen zwingend vier Schritte – Rissprüfung, exaktes Formschleifen per 3D-Scan, Auswuchten und schließlich eine Spiegelpolitur. Erst diese glatte Oberfläche bringt im Betrieb 2 bis 8 Prozent weniger Treibstoffverbrauch.
- Und wie sieht der Realitätscheck für das Laserauftragschweißen aus? Bei einfacheren Schiffsbauteilen wie Wellen oder Ventilen setzen Fachfirmen den Laser längst kommerziell ein.
- Für große Schiffspropeller gibt es aber noch drei klare Aufgaben: Erstens fehlen Langzeit-Ermüdungsversuche unter realer Strömung. Zweitens ist die Roboter-Bahnführung an doppelt gekrümmten 160-Tonnen-Blättern anspruchsvoll. Und drittens braucht es die offizielle Zulassung in den Schiffbau-Normen.

Deep-Dive für Dozentenfragen:
- Endbearbeitungs-Normen: Rissprüfung per Farbeindringprüfung (ISO 3452-1 nach Zone A), Geometrie nach ISO 484-1/-2 (Klassen S–III), Auswuchten ab > 500 min⁻¹ dynamisch nach ISO 1940 (CCS 2020), Politur nach Rupert-Grad A (~0,65 µm Ra).
- Industriepraxis: Navalis Group (Laser Cladding für maritime Wellen/Ventile), Zulassungslücke in IACS UR W24.

Überleitung:
Kommen wir zum Fazit unseres Vortrags.
-->

---

<!-- Slide 10: Helles, klares Fazit-Statement im KIT-Design -->
<KitChrome section="5. Fazit & Kernbotschaft" title="Gepulstes Laserauftragschweißen löst das Wärmeproblem – der Werftdurchbruch hängt an Zulassung und Langzeitdaten" source="Kavitationsbeständige Instandsetzung von Schiffspropellern · Felix Liebelt &amp; Hendrik Richter · Bereit für Ihre Fragen" :page="10" :total="11">
<div class="grid grid-cols-2 gap-4">
<div class="kit-card-accent p-4">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50] mb-1">1. Wirtschaftlichkeit &amp; Schaden</div>
<p class="text-[13.5px] leading-[1.44] text-[#002D4C] m-0">
Kavitation und Meerwasser schädigen Großpropeller bis 160 t – Instandsetzung spart Zeit und bis zu 60–70 % gegenüber Neuguss.
</p>
</div>

<div class="kit-card-white border-t-[3.5px] border-t-[#0C537E] p-4">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#0C537E] mb-1">2. Klassische Grenzen</div>
<p class="text-[13.5px] leading-[1.44] text-[#002D4C] m-0">
Schiffbau-Regeln schützen die Blattwurzel. Klassische Schweißhitze macht die Bronzezone im Meerwasser korrosionsanfällig.
</p>
</div>

<div class="bg-[#F2FAF8] border border-[#9FD5CC] border-t-[3.5px] border-t-[#009682] rounded-[10px] p-4">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50] mb-1">3. Stärke des Lasers</div>
<p class="text-[13.5px] leading-[1.44] text-[#002D4C] m-0">
Gepulste Laser meistern Reflexion sowie Wärmeleitung und liefern rissfreie Schichten mit ~7× höherem Korrosionsschutz.
</p>
</div>

<div class="kit-card-danger p-4">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#C82829] mb-1">4. Nächste Schritte</div>
<p class="text-[13.5px] leading-[1.44] text-[#002D4C] m-0">
Langzeit-Ermüdungstests unter Kavitation, Großbauteil-Robotik und Normzulassung schließen die Lücke zur Werft.
</p>
</div>
</div>
</KitChrome>

<!--
Redezeit: 0,75 Min. (Gesamt: 10,00 / 10,00 Min.)

Vortragstext (Plenum):
- Zusammengefasst bleiben vier Punkte festzuhalten:
  1. Eine Propeller-Reparatur lohnt sich durch enorme Bauteilkosten und Lieferzeiten wirtschaftlich stark.
  2. Klassisches Schweißen kämpft mit Hitze, Verzug und korrosionsanfälligem Gefüge unter strengen Schiffbau-Regeln.
  3. Gepulstes Laserauftragschweißen löst genau dieses Wärmeeintragsproblem und liefert harte, korrosionsbeständige Randschichten.
  4. Sobald Langzeit-Ermüdungsdaten und Klassenzulassung vorliegen, kann das Verfahren den Sprung vom Labor in die Werft schaffen.
- Vielen Dank für Ihre Aufmerksamkeit – ich freue mich auf Ihre Fragen.

Mögliche Fachfragen von Dr. Majid Farajian & Antworten:
1. Frage: „Warum nutzt man bei Kupferlegierungen oft gepulste statt kontinuierliche Laser – gäbe es nicht auch grüne oder blaue Wellenlängen?“
   Antwort: Grüne (515 nm) oder blaue (450 nm) Laser koppeln in Kupfer tatsächlich deutlich besser ein als Nahinfrarot (1064 nm). In der Studie von Iatan et al. (2025) wurde ein etablierter gepulster Nd:YAG-Laser (Trumpf TruPulse 556) genutzt: Hohe Pulsspitzenleistungen überwinden Reflexion und Wärmeleitung (42 W/(m·K)), während die Pulspausen das Bauteil kühl halten.
2. Frage: „In der Iatan-Studie wurde Cu38Ni auf Nickel-Aluminium-Bronze aufgetragen – entsteht durch artfremdes Material kein galvanisches Element im Meerwasser?“
   Antwort: Potenziell ja, wenn die Elektrodenpotenziale auseinanderdriften. Entscheidend war dort die dichte, porenfreie Schicht ohne unedle β'-Phase. Für die Klassenzulassung nach IACS UR W24 wären solche Langzeit-Meerwassertests noch zwingend nachzuweisen.
3. Frage: „Wäre nach dem Laserauftragschweißen noch ein Spannungsarmglühen nötig?“
   Antwort: Nach IACS UR W24 hängt die Glühpflicht von Zone und Zusatz ab – bei artgleichem Bronze-Zusatz außen in Zone C darf man darauf verzichten, in kritischeren Zonen ist es Pflicht. Durch die schmale Wärmeeinflusszone des Lasers sinkt das Eigenspannungsrisiko zwar deutlich, der formale Nachweis über eine Verfahrensprüfung steht aber noch aus.
4. Frage: „Wo liegt die Grenze zwischen Laserauftragschweißen und Drahtlichtbogen-3D-Druck (WAAM)?“
   Antwort: Über Aufbaurate und Geometrie: Für abgebrochene Flügelspitzen oder ganze Blätter ist WAAM (vor allem mit kaltem Lichtbogen / CMT) wirtschaftlich überlegen. Für lokale, 1–3 mm tiefe Kavitationsschäden an dünnen Kanten punktet der Laser durch Präzision und geringen Verzug.
-->

---

<KitChrome section="6. Referenzen" title="Quellenverzeichnis: Regelwerke, wissenschaftliche Studien und industrielle Praxis" source="Vollständige Links und Details siehe Quellenkompendium" :page="11" :total="11">
<div class="flex flex-col gap-3">
<div class="grid grid-cols-3 gap-4 items-stretch text-[11px] leading-[1.36]">
<div class="kit-card-accent p-3">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#005A50] mb-1.5">Normen &amp; Regelwerke</div>
<ul class="pl-3.5 m-0 space-y-1 text-[#002D4C]">
<li><strong>IACS UR W24 (Dez. 2024):</strong> Cast Copper Alloy Propellers (Rev. 5, Corr. 1)</li>
<li><strong>IACS UR W27 (Dez. 2024):</strong> Cast Steel Propellers (Rev. 3, Corr. 1)</li>
<li><strong>Lloyd's Register (2022):</strong> Rules for Materials, Ch. 9 Sec. 1</li>
<li><strong>ISO 484-1/-2 (2015) &amp; ISO 1940:</strong> Propellertoleranzen &amp; Auswuchten (CCS 2020)</li>
<li><strong>DVS 3215 / DVS 3010 / DVS 1801:</strong> Laser- &amp; Lichtbogen-Auftragschweißen, Unterwassertechnik</li>
<li><strong>DKI i006 &amp; Datenblatt CuAl10Fe5Ni5-C:</strong> Werkstoff- und Verarbeitungsleitfaden</li>
</ul>
</div>

<div class="kit-card-white border-t-[3.5px] border-t-[#0C537E] p-3">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#0C537E] mb-1.5">Wissenschaftliche Literatur</div>
<ul class="pl-3.5 m-0 space-y-1 text-[#002D4C]">
<li><strong>Iatan et al. (2025):</strong> Optimization of Pulsed Laser Cladding for Reconditioning of NAB Marine Propeller, <em>Materials</em> 18(18):4301</li>
<li><strong>Pi et al. (2025):</strong> Laser cladding remanufacturing of propeller ZCuAl8Mn13Fe3Ni2, <em>Scientific Reports</em></li>
<li><strong>Basumatary &amp; Wood (2017):</strong> Synergistic effects of cavitation erosion and corrosion in NAB, <em>Wear</em> 376–377</li>
<li><strong>Cobo Ocejo et al.:</strong> Corrosion evaluation of welded NAB &amp; MAB in synthetic sea water</li>
<li><strong>MDPI Materials (2025):</strong> Modulating Heat Input to Optimize Corrosion Resistance (18(10):2205) &amp; <strong>Coatings</strong> 16(2):232</li>
</ul>
</div>

<div class="kit-card-accent p-3">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#005A50] mb-1.5">Praxis &amp; Industrie</div>
<ul class="pl-3.5 m-0 space-y-1 text-[#002D4C]">
<li><strong>Mecklenburger Metallguss (MMG):</strong> Großpropeller bis 160 t &amp; Gießerei-Instandsetzung</li>
<li><strong>Wärtsilä Propulsion Services (2022):</strong> Metallurgical Propeller Repair Services</li>
<li><strong>Navalis Group:</strong> Laser Cladding im maritimen Maschinenbau (Wellen, Ventile)</li>
<li><strong>RAMLAB &amp; Naval Group:</strong> WAAMpeller (Bureau Veritas, 2017) &amp; Andromeda (2021)</li>
<li><strong>Subsea Global Solutions &amp; Hydrex:</strong> Abgrenzung Unterwasser-Wartung (Rupert-Politur)</li>
</ul>
</div>
</div>

<div class="bg-[#F3F6F8] border border-[#C9D5DE] rounded-lg px-3.5 py-2 text-[11px] leading-[1.35] text-[#354B5C]">
<strong class="text-[#002D4C]">Methodischer Hinweis:</strong> Angaben zu Kostenersparnis (60–70&nbsp;%), Amortisationsdauer (1–3&nbsp;Monate), Rauheits-Richtwerten (~0,65&nbsp;µm Ra) sowie Treibstoffeinsparungen (2–8&nbsp;%) beruhen auf Hersteller- und Dienstleisterangaben, da unabhängige Lebenszyklus-Benchmarks fehlen.
</div>
</div>
</KitChrome>

<!--
Redezeit: 0,00 Min. (Nachschlagfolie für Rückfragen)

Kernaussagen & Detailerklärungen:
- Saubere Trennung nach Verbindlichkeit: Primärnormen, peer-reviewed Forschung und industrielle Praxisquellen.
-->
