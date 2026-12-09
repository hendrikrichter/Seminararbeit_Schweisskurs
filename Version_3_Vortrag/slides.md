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
<!-- Dezente architektonische KIT-Kreisgeometrie -->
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
Metallurgische Grundlagen, Normgrenzen im Schiffbau und das Potenzial gepulster Laserprozesse
</p>
</div>
</div>

<!-- Dunkelgrüner Metadaten-Anker -->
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

<!-- Technische Propeller-Bühne ohne Radien-Beschriftung -->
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
Redezeit: 0,50 Min. (Gesamt: 0,50 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Kurze Begrüßung des Kurses und von Dr. Farajian.
- Einordnung des Themas: Schiffspropeller wirken auf den ersten Blick wie reine Gussbauteile – tatsächlich sind sie hochbelastete Strömungsmaschinen, bei denen lokale Kavitationsschäden über Effizienz und Sicherheit entscheiden.
- Ziel heute: Verstehen, warum klassisches Reparaturschweißen an Nickel-Aluminium-Bronze metallurgisch und normativ an enge Grenzen stößt und wie das gepulste Laserauftragschweißen genau dort ansetzt.

Überleitung:
Bevor wir in die Schweißmetallurgie einsteigen, lohnt sich ein Blick auf die wirtschaftliche Dimension hinter einem einzigen Schiffspropeller.
-->

---

<KitChrome section="1. Motivation & Wirtschaftlichkeit" title="Großpropeller bis 160 t rechtfertigen komplexe Instandsetzung statt teurem Neuguss" source="Quellen: Mecklenburger Metallguss (MMG), Wärtsilä Propulsion Services (2022), Ship Universe" :page="2" :total="14">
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
Gesamtkosten inklusive Trockendock, Demontage und Ausrichtung (Branchenrichtwert)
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
Redezeit: 1,00 Min. (Gesamt: 1,50 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Warum repariert man einen Propeller überhaupt so aufwendig? Schiffspropeller großer Containerschiffe wiegen bis zu 160 Tonnen (z. B. bei der Mecklenburger Metallguss GmbH).
- Ein reiner Propeller-Neukauf liegt laut maritimen Branchenratgebern bei etwa 30.000 bis 120.000 US-Dollar, der komplette Wechsel inklusive Trockendock und Wellenausrichtung bei 75.000 bis 350.000 US-Dollar.
- Wichtiger Punkt zur Einordnung: Die 60 bis 70 Prozent Kostenersparnis stammen von Wärtsilä. Mit „Amortisation über Treibstoffersparnis in 1 bis 3 Monaten“ ist gemeint, dass sich die Reparaturkosten allein durch den wiedergewonnenen Wirkungsgrad (bis zu 5 % weniger Kraftstoff) im Schiffsbetrieb binnen ein bis drei Monaten bezahlt machen. Unabhängige wissenschaftliche Vollkosten-Studien liegen dazu nicht vor.

Überleitung:
Doch was zerstört einen solchen massiven Bronze-Propeller überhaupt im laufenden Betrieb?
-->

---

<KitChrome section="2. Schadensmechanismus" title="Kavitation öffnet an Korngrenzen Mikrorisse und beschleunigt den Meerwasserabtrag" source="Quelle: Basumatary & Wood (2017), Wear 376–377 (DOI: 10.1016/j.wear.2017.01.047)" :page="3" :total="14">
<div class="grid grid-cols-12 gap-6 items-center">
<!-- Linke Fotospalte -->
<div class="col-span-6 flex flex-col gap-3">
<div class="rounded-xl overflow-hidden border border-[#C9D5DE] bg-[#F3F6F8]">
<img src="/images/cavitation-tunnel.jpg" alt="Kavitationstunnel" class="w-full h-[156px] object-cover object-center" />
<div class="px-3.5 py-1.5 text-[12px] font-semibold text-[#002D4C]">
Spitzenwirbel-Kavitation im Strömungskanal
</div>
</div>
<div class="rounded-xl overflow-hidden border border-[#EEC2C2] bg-[#FFF6F6]">
<img src="/images/cavitation-damage.jpg" alt="Kavitationsschaden am Propellerblatt" class="w-full h-[156px] object-cover object-bottom" />
<div class="px-3.5 py-1.5 text-[12px] font-semibold text-[#C82829]">
Typischer Ausbruch an der Eintrittskante
</div>
</div>
</div>

<!-- Rechte 4-Stufen-Kette als verbundene Prozesskaskade -->
<div class="col-span-6 relative flex flex-col gap-2.5 pl-1">
<div class="absolute left-[19px] top-6 bottom-6 w-[2px] bg-[#C9D5DE] pointer-events-none"></div>

<div v-click class="relative flex items-start gap-3.5 kit-card-white px-4 py-3">
<span class="relative z-10 shrink-0 w-7 h-7 rounded-full bg-[#0C537E] text-white text-[12.5px] font-bold flex items-center justify-center tabular-nums">1</span>
<div>
<div class="text-[13.5px] font-bold text-[#0C537E]">Lokaler Druckabfall</div>
<p class="text-[13px] leading-[1.35] m-0 mt-0.5 text-[#002D4C]">
Auf der Blattsaugseite sinkt der Druck unter den Dampfdruck des Wassers.
</p>
</div>
</div>

<div v-click class="relative flex items-start gap-3.5 kit-card-white px-4 py-3">
<span class="relative z-10 shrink-0 w-7 h-7 rounded-full bg-[#23A1E0] text-white text-[12.5px] font-bold flex items-center justify-center tabular-nums">2</span>
<div>
<div class="text-[13.5px] font-bold text-[#0C537E]">Dampfblasenbildung</div>
<p class="text-[13px] leading-[1.35] m-0 mt-0.5 text-[#002D4C]">
Im Unterdruck entstehen tausende mikroskopische Gas- und Dampfblasen.
</p>
</div>
</div>

<div v-click class="relative flex items-start gap-3.5 kit-card-white px-4 py-3">
<span class="relative z-10 shrink-0 w-7 h-7 rounded-full bg-[#009682] text-white text-[12.5px] font-bold flex items-center justify-center tabular-nums">3</span>
<div>
<div class="text-[13.5px] font-bold text-[#005A50]">Blasenimplosion &amp; Mikrojets</div>
<p class="text-[13px] leading-[1.35] m-0 mt-0.5 text-[#002D4C]">
In Zonen höheren Drucks kollabieren die Blasen mit extremen Druckstößen.
</p>
</div>
</div>

<div v-click class="relative flex items-start gap-3.5 bg-[#FFF6F6] border border-[#EEC2C2] rounded-[10px] px-4 py-3">
<span class="relative z-10 shrink-0 w-7 h-7 rounded-full bg-[#C82829] text-white text-[12.5px] font-bold flex items-center justify-center tabular-nums">4</span>
<div>
<div class="text-[13.5px] font-bold text-[#C82829]">Korngrenzen-Riss &amp; Korrosion</div>
<p class="text-[13px] leading-[1.35] m-0 mt-0.5 text-[#002D4C]">
5–10 µm Mikrorisse öffnen das Gefüge – <strong>56 % des Abtrags</strong> entstehen durch Korrosions-Synergie.
</p>
</div>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 2,75 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Neben mechanischen Schäden wie Grundberührung oder Abrasion ist Kavitation der typischste flächige Zerstörungsmechanismus am Schiffspropeller.
- Oben links sieht man im Versuchstunnel die entstehenden Dampfwirbel, darunter den realen lochfraßartigen Materialabtrag am Blatt.
- Die vier Stufen: Unterdruck auf der Saugseite erzeugt Dampfblasen. Gelangen diese in Überdruckzonen, implodieren sie schlagartig und schießen winzige Flüssigkeits-Mikrojets auf die Metalloberfläche.
- Entscheidend für die Werkstofftechnik (Basumatary & Wood 2017): Diese Druckstöße reißen die schützende Oxidschicht auf und öffnen 5 bis 10 Mikrometer tiefe Mikrorisse genau entlang der Grenzen zwischen weicher Grundmatrix und harten Ausscheidungsphasen. Über die Hälfte des gesamten Materialverlusts (56 %) entsteht erst durch das Zusammenspiel aus mechanischer Erosion und elektrochemischer Korrosion im Salzwasser.

Überleitung:
Warum genau der Werkstoff Nickel-Aluminium-Bronze dabei so sensibel auf Schweißwärme reagiert, schauen wir uns jetzt auf Gefügeebene an.
-->

---

<KitChrome section="2. Werkstoff & Metallurgie" title="Schweißwärme erzeugt instabile Gefügephasen und treibt selektive Korrosion" source="Quellen: IACS UR W24 (Dez. 2024), Deutsches Kupferinstitut (DKI i006), Cobo Ocejo et al., Lloyd's Register" :page="4" :total="14">
<div class="grid grid-cols-12 gap-5 items-center">
<div class="col-span-8">
<NabMetallurgyDiagram />
</div>

<div class="col-span-4 flex flex-col gap-4">
<div class="kit-card-white p-4">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#005A50] mb-1">Gusswerkstoff</div>
<div class="text-[15.5px] font-bold text-[#002D4C] mb-2.5">Nickel-Aluminium-Bronze</div>
<div class="flex flex-wrap gap-1.5 text-[12px] font-semibold">
<span class="px-2 py-0.5 rounded bg-[#F3F6F8] border border-[#C9D5DE] text-[#002D4C]">77–82 % Cu</span>
<span class="px-2 py-0.5 rounded bg-[#F3F6F8] border border-[#C9D5DE] text-[#002D4C]">7–11 % Al</span>
<span class="px-2 py-0.5 rounded bg-[#F3F6F8] border border-[#C9D5DE] text-[#002D4C]">≥ 590 N/mm²</span>
<span class="px-2 py-0.5 rounded bg-[#F2FAF8] border border-[#9FD5CC] text-[#005A50]">Pb ≤ 0,03 %</span>
</div>
</div>

<div class="bg-[#FFF6F6] border border-[#EEC2C2] rounded-[10px] p-4">
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#C82829] mb-1">Schweiß-Dilemma</div>
<p class="text-[13.5px] leading-[1.45] m-0 text-[#002D4C]">
Zu schnelle Abkühlung bildet die instabile <strong class="text-[#C82829]">β'-Phase</strong> – Meerwasser löst genau diese gezielt heraus.
</p>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 4,00 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Warum nimmt man Nickel-Aluminium-Bronze (Normbezeichnung CuAl10Fe5Ni5-C, in der Schiffsnorm als CU3 geführt)? Weil sie hohe Festigkeit (mindestens 590 N/mm²), gute Kavitationsbeständigkeit und eine selbstheilende Al2O3-Schutzschicht kombiniert. Blei ist streng auf maximal 0,03 % begrenzt, weil sonst beim Schweißen Heißrisse entstehen.
- Im langsamen Gusszustand bildet sich ein gesundes Gleichgewicht aus duktiler Alpha-Matrix und feinen intermetallischen Kappa-Phasen.
- Beim klassischen Lichtbogenschweißen schmilzt viel Energie das Umfeld auf und kühlt rasch ab. Dabei entstehen grobe Nadelstrukturen (Widmannstätten) und metastabiler Beta-Strich-Martensit.
- Elektrochemische Messungen im Meerwasser (Cobo Ocejo et al.) zeigen: Genau diese Beta-Strich-Phase löst sich selektiv auf – man spricht von Entaluminierung oder selektiver Phasenkorrosion. Deshalb warnen Regeln wie Lloyd's Register auch ausdrücklich vor längerem Halten bei 300 bis 400 °C.

Überleitung:
Wegen genau dieser Risiken überlassen Schiffbau-Vorschriften dem Schweißer keine freie Hand – im Gegenteil.
-->

---

<KitChrome section="3. Regulatorische Realität" title="Schiffbau-Norm IACS UR W24 sperrt die Blattwurzel und prüft jede Naht mit Höchststrenge" source="Quellen: IACS UR W24 (Rev. 5, Corr. 1, Dez. 2024), Lloyd's Register Rules for Materials Ch. 9 Sec. 1" :page="5" :total="14">
<div class="grid grid-cols-12 gap-5 items-center">
<div class="col-span-7">
<IacsZonesDiagram />
</div>

<div class="col-span-5 flex flex-col gap-3">
<div class="kit-card-white p-4">
<div class="flex items-center gap-2.5 mb-1">
<span class="w-5 h-5 rounded-full bg-[#009682] text-white text-[11px] font-bold flex items-center justify-center tabular-nums">1</span>
<div class="text-[13.5px] font-bold text-[#002D4C]">Schleifen vor Schweißen</div>
</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Kleine Fehler (bis t/40 oder 2 mm) werden ausgeschliffen. Kleinstnähte unter 5 cm² sind zu vermeiden.
</p>
</div>

<div class="bg-[#FFF6F6] border border-[#EEC2C2] rounded-[10px] p-4">
<div class="flex items-center gap-2.5 mb-1">
<span class="w-5 h-5 rounded-full bg-[#C82829] text-white text-[11px] font-bold flex items-center justify-center tabular-nums">2</span>
<div class="text-[13.5px] font-bold text-[#C82829]">Zone A ist Tabuzone</div>
</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Höchste Zugspannung an der Blattwurzel: Schweißen verboten, Ausnahmen nur mit Spannungsanalyse.
</p>
</div>

<div class="bg-[#002D4C] text-white rounded-[10px] p-4">
<div class="flex items-center gap-2.5 mb-1">
<span class="w-5 h-5 rounded-full bg-[#009682] text-white text-[11px] font-bold flex items-center justify-center tabular-nums">3</span>
<div class="text-[13.5px] font-bold text-[#5CE0CE]">Strenge Hochstufung</div>
</div>
<p class="text-[13px] leading-[1.4] m-0 text-white/95">
Jede Schweißnaht – auch in Zone B oder C – wird abschließend nach den harten Kriterien von <strong>Zone A</strong> geprüft.
</p>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 5,25 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Der Dachverband der Schiffs-Klassifikationsgesellschaften (IACS) regelt in der verbindlichen Vorschrift UR W24 genau, wo überhaupt geschweißt werden darf.
- Links ein konventionelles Blatt: Zone A (rot) liegt an der hoch belasteten Druckseite nahe der Nabe bis 40 % des Radius (0,4 R). Zone B (blau) bildet den Übergang, nur außen in Zone C (grün) darf regulär nach Vorschrift geschweißt werden.
- Rechts ein modern gepfeiltes High-Skew-Blatt (> 25° Pfeilung): Hier wandern die Spitzenbelastungen entlang der Austrittskante bis fast zur Blattspitze (0,9 R). Die Folge: Auf High-Skew-Blättern existiert gar keine Zone C mehr!
- Drei eiserne Regeln: Erstens hat mechanisches Ausschleifen Vorrang. Zweitens sind winzige Schweißpunkte unter 5 cm² verboten, weil sie extreme Abkühlgradienten und Eigenspannungen erzeugen. Drittens wird jede einzelne Reparaturnaht – selbst in Zone C – per Farbeindringprüfung so streng bewertet wie Zone A.

Überleitung:
Wie sieht unter diesen Auflagen eine klassische Lichtbogen-Reparatur heute in der Praxis aus – und wo liegen ihre Grenzen?
-->

---

<KitChrome section="3. Stand der Technik" title="Klassisches Lichtbogenschweißen scheitert oft an Verzug, Glühaufwand und Umweltgrenzen" source="Quellen: IACS UR W24 (2024), Lloyd's Register (2022), DVS 1801 / AWS D3.6M" :page="6" :total="14">
<div class="grid grid-cols-12 gap-5 items-stretch">
<!-- Linke Spalte: Klassische Lichtbogen-Praxis -->
<div class="col-span-7 kit-card-accent p-5 flex flex-col justify-between">
<div>
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50] mb-1">Werkstatt-Standard heute</div>
<h2 class="!text-[17.5px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-3.5">MIG- &amp; Stabelektrodenschweißen</h2>
<ul class="text-[13.5px] leading-[1.45] text-[#002D4C] pl-4 m-0 space-y-2.5">
<li><strong>Zugfreie Halle Pflicht:</strong> Propeller von Welle demontiert, 100 % Argon oder Argon-Helium ohne CO₂</li>
<li><strong>Hoher Wärmeeintrag:</strong> WIG-Verfahren kaum geeignet – Risiko von Verzug an dünnen Blattkanten</li>
<li><strong>Aufwendiges Spannungsarmglühen:</strong> Pflicht in Zone A/B, maximale Abkühlrate <strong>50 °C/h</strong> bis 200 °C</li>
<li><strong>Strenge Prozessbindung:</strong> Wärmeeintrag darf maximal um <strong>±25 %</strong> von der Verfahrensprüfung abweichen</li>
</ul>
</div>
<div class="mt-4 pt-3 border-t border-[#C9D5DE] flex items-center justify-between text-[12.5px] font-semibold text-[#005A50]">
<span>Zwischenlagentemperatur bei Ni-Al-Bronze strikt</span>
<span class="px-2.5 py-0.5 rounded bg-[#E6F4F1] text-[#005A50] mono">≤ 250 °C</span>
</div>
</div>

<!-- Rechte Spalte: Unterwasser-Mythos -->
<div class="col-span-5 kit-card-danger p-5 flex flex-col justify-between">
<div>
<div class="text-[12px] font-bold uppercase tracking-wider text-[#C82829] mb-1">Häufiges Missverständnis</div>
<h2 class="!text-[17.5px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-3">Warum nicht unter Wasser?</h2>
<p class="text-[13.5px] leading-[1.45] text-[#002D4C] m-0 mb-3">
Nasses Unterwasserschweißen ist für Stahlrümpfe etabliert, für strukturelle Bronzepropeller aber <strong class="text-[#C82829]">unzulässig</strong>:
</p>
<div class="space-y-2 text-[13px] leading-[1.4] text-[#002D4C]">
<div class="flex items-center gap-2.5">
<span class="shrink-0 w-4 h-4 rounded-full bg-[#C82829] text-white text-[10px] font-bold flex items-center justify-center">✕</span>
<span>Extreme Abschreckung durch Wasser</span>
</div>
<div class="flex items-center gap-2.5">
<span class="shrink-0 w-4 h-4 rounded-full bg-[#C82829] text-white text-[10px] font-bold flex items-center justify-center">✕</span>
<span>Wasserstoffaufnahme &amp; Porengefahr</span>
</div>
<div class="flex items-center gap-2.5">
<span class="shrink-0 w-4 h-4 rounded-full bg-[#C82829] text-white text-[10px] font-bold flex items-center justify-center">✕</span>
<span>Keine Temperatur- und Glühkontrolle</span>
</div>
</div>
</div>
<div class="mt-4 pt-3 border-t border-[#EEC2C2] text-[12.5px] font-semibold text-[#002D4C]">
Unter Wasser erlaubt: nur Richten, Kürzen, Polieren
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 6,50 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- In der klassischen Werftpraxis kommen vor allem Metall-Inertgasschweißen (MIG) und Lichtbogenhandschweißen (Stabelektrode) in Wannenlage zum Einsatz. Aktive Schutzgase wie CO2 sind tabu, weil sie das Aluminium oxidieren und Poren bilden.
- Der Knackpunkt ist der hohe Wärmeeintrag: Dünne hydrodynamische Blattkanten verziehen sich leicht, und in den Zonen A und B wird ein zeit- und energieaufwendiges Spannungsarmglühen Pflicht – mit höchstens 50 °C Abkühlung pro Stunde bis 200 °C.
- Viele fragen hier: Kann man nicht einfach unter Wasser schweißen, um das Trockendock zu sparen? Klare Antwort: Nein. Nasses Unterwasserschweißen (nach AWS D3.6M oder DVS 1801) funktioniert für Stahlrümpfe, widerspricht bei Bronzepropellern aber allen Regeln – unter Wasser wird heute nur gerichtet, bei Spitzenschäden symmetrisch gekürzt oder poliert.
- Genau diese Lücke aus hohem Verzug und Wärmebehandlungs-Aufwand motiviert den Schritt zum Laserauftragschweißen.

Überleitung:
Wie funktioniert das Laserauftragschweißen – und warum reduziert es genau diese thermischen Probleme drastisch?
-->

---

<KitChrome section="4. Schwerpunkt: Laserauftragschweißen" title="Laserauftragschweißen verbindet echte Schmelzmetallurgie mit minimaler Wärmeeinflusszone" source="Quellen: DVS-Merkblatt 3215, Iatan et al. (2025, Materials), Deutsches Kupferinstitut (DKI i006)" :page="7" :total="14">
<div class="grid grid-cols-12 gap-5 items-center">
<div class="col-span-7">
<LaserCladdingDiagram />
</div>

<div class="col-span-5 flex flex-col gap-3">
<div class="bg-[#F2FAF8] border border-[#9FD5CC] rounded-[10px] p-4">
<div class="text-[13.5px] font-bold text-[#005A50] mb-1">Minimaler Verzug</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Eng begrenzter Wärmeeintrag schützt dünne, hydrodynamisch sensible Blattgeometrien.
</p>
</div>

<div class="kit-card-white p-4">
<div class="text-[13.5px] font-bold text-[#002D4C] mb-1">Echte metallurgische Bindung</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Geringe Aufmischung bei voller Festigkeit – deutlich belastbarer als thermisches Spritzen.
</p>
</div>

<div class="kit-card p-4">
<div class="text-[13.5px] font-bold text-[#0C537E] mb-1">Feinkörnige Randzone</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Rasche lokale Erstarrung direkt an der Oberfläche erhöht Härte und Verschleißschutz.
</p>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 7,75 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Beim Laserauftragschweißen (englisch Laser Cladding, normativ im DVS-Merkblatt 3215 beschrieben) schmilzt ein fokussierter Laserstrahl die Propeller-Oberfläche nur lokal und wenige Zehntelmillimeter tief auf.
- Gleichzeitig wird über eine koaxiale Düse Metallpulver oder Draht unter Argon- bzw. Helium-Schutzgas in das Schmelzbad geführt.
- Der entscheidende Vorteil gegenüber dem Lichtbogen: Wir erhalten eine sehr schmale Wärmeeinflusszone, minimale Durchmischung mit dem Grundwerkstoff und kaum Bauteilverzug.
- Gegenüber rein mechanisch haftenden Beschichtungsverfahren (wie thermischem Spritzen) entsteht hier eine echte schmelzmetallurgische Verbindung, die zyklischen Kavitations-Druckstößen standhält.

Überleitung:
Auf dem Papier klingt das ideal – in der Praxis wehrt sich Nickel-Aluminium-Bronze jedoch physikalisch gegen den Laserstrahl.
-->

---

<KitChrome section="4. Prozessphysik bei Bronze" title="Gepulste Laserführung und Schutzgas meistern Reflexion, Wärmeleitung und Oxide" source="Quellen: Iatan et al. (2025, Materials 18(18):4301), Deutsches Kupferinstitut (DKI i006)" :page="8" :total="14">
<div class="grid grid-cols-3 gap-4 mb-4">
<div class="kit-card-white overflow-hidden flex flex-col justify-between border-t-[3.5px] border-t-[#C82829]">
<div class="p-4 pb-3">
<div class="flex items-center justify-between mb-1.5">
<span class="text-[11.5px] font-bold uppercase tracking-wider text-[#C82829]">Hürde 1 · Optik</span>
<span class="px-2 py-0.5 rounded bg-[#FFF6F6] border border-[#EEC2C2] text-[11px] font-semibold mono text-[#C82829]">~1 µm NIR</span>
</div>
<h3 class="!text-[16px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-2">Starke Laser-Reflexion</h3>
<p class="text-[13px] leading-[1.42] text-[#002D4C] m-0">
Die Kupfermatrix reflektiert klassische Nahinfrarot-Laserstrahlung zum Großteil ungenutzt zurück.
</p>
</div>
<div class="px-4 py-3 bg-[#F2FAF8] border-t border-[#9FD5CC] text-[12.5px] leading-[1.35] font-semibold text-[#005A50]">
Lösung: Hohe Pulsspitzenleistung koppelt Energie sicher ein
</div>
</div>

<div class="kit-card-white overflow-hidden flex flex-col justify-between border-t-[3.5px] border-t-[#0C537E]">
<div class="p-4 pb-3">
<div class="flex items-center justify-between mb-1.5">
<span class="text-[11.5px] font-bold uppercase tracking-wider text-[#0C537E]">Hürde 2 · Thermik</span>
<span class="px-2 py-0.5 rounded bg-[#F3F6F8] border border-[#C9D5DE] text-[11px] font-semibold mono text-[#0C537E]">42 W/(m·K)</span>
</div>
<h3 class="!text-[16px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-2">Hohe Wärmeleitung</h3>
<p class="text-[13px] leading-[1.42] text-[#002D4C] m-0">
Mit <strong>42 W/(m·K)</strong> fließt Wärme extrem schnell aus der Prozesszone in das massive Blatt ab.
</p>
</div>
<div class="px-4 py-3 bg-[#F2FAF8] border-t border-[#9FD5CC] text-[12.5px] leading-[1.35] font-semibold text-[#005A50]">
Lösung: Hohe Energiedichte verhindert Bindefehler
</div>
</div>

<div class="kit-card-white overflow-hidden flex flex-col justify-between border-t-[3.5px] border-t-[#23A1E0]">
<div class="p-4 pb-3">
<div class="flex items-center justify-between mb-1.5">
<span class="text-[11.5px] font-bold uppercase tracking-wider text-[#0C537E]">Hürde 3 · Chemie</span>
<span class="px-2 py-0.5 rounded bg-[#F3F6F8] border border-[#C9D5DE] text-[11px] font-semibold mono text-[#0C537E]">Al₂O₃</span>
</div>
<h3 class="!text-[16px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-2">Al₂O₃-Oxidschicht</h3>
<p class="text-[13px] leading-[1.42] text-[#002D4C] m-0">
Aluminium bildet hochschmelzende Oxide mit großem Poren- und Einschlussrisiko im Schmelzbad.
</p>
</div>
<div class="px-4 py-3 bg-[#F2FAF8] border-t border-[#9FD5CC] text-[12.5px] leading-[1.35] font-semibold text-[#005A50]">
Lösung: Konsequente Inertgas-Abschirmung &amp; Parameterfenster
</div>
</div>
</div>

<div class="bg-[#002D4C] text-white rounded-xl px-5 py-3.5 flex items-center justify-between">
<div class="text-[13.5px] leading-[1.4]">
<strong class="text-[#5CE0CE]">Kernerkenntnis:</strong> Gepulste Laserregime stabilisieren das Schmelzbad trotz geringer Grundabsorption und halten die mittlere Wärmebelastung niedrig.
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,25 Min. (Gesamt: 9,00 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Warum hat sich Laserauftragschweißen bei Stahl längst durchgesetzt, bei Propellerbronze aber lange schwergetan? Drei physikalische Hürden wirken zusammen:
- Erstens reflektiert Kupfer Standard-Infrarotlaserlicht (um 1 µm Wellenlänge) sehr stark. Im Dauerstrichbetrieb droht Prozessinstabilität oder sogar Rückreflexion in die Optik.
- Zweitens liegt die Wärmeleitfähigkeit von Nickel-Aluminium-Bronze bei etwa 42 W/(m·K) – deutlich höher als bei vielen Stählen. Die Wärme läuft sofort ins Bauteil weg, weshalb eine hohe lokale Leistungsdichte nötig ist, um überhaupt ein sauberes Schmelzbad zu halten.
- Drittens oxidiert das enthaltene Aluminium sehr schnell zu Aluminiumoxid (Al2O3), dessen Schmelzpunkt weit über dem der Bronze liegt und das zu Poren oder Einschlüssen führt.
- Abgestimmte gepulste Laserparameter kombiniert mit sauberer Inertgasführung überwinden genau diese drei Effekte.

Überleitung:
Welche konkreten Werkstoffwerte sich damit im Labor heute bereits erzielen lassen, zeigen aktuelle Studien aus 2025.
-->

---

<KitChrome section="4. Experimentelle Evidenz" title="Gepulstes Cladding erreicht bis 304 HV 0,2 und siebenfachen Korrosionsschutz im Labor" source="Quellen: Iatan et al. (2025, Materials 18(18):4301), Pi et al. (2025, Sci. Rep.), MDPI Coatings 16(2):232" :page="9" :total="14">
<div class="grid grid-cols-12 gap-5 items-center">
<div class="col-span-7">
<IatanResultsChart />
</div>

<div class="col-span-5 flex flex-col gap-3">
<div class="bg-[#F2FAF8] border border-[#9FD5CC] rounded-[10px] p-4">
<div class="text-[13.5px] font-bold text-[#005A50] mb-1">Defektfreie Mehrlagenschichten</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Gepulstes Cladding mit Cu38Ni-Pulver liefert eine definierte Übergangszone ohne Risse oder Poren.
</p>
</div>

<div class="kit-card-white p-4">
<div class="text-[13.5px] font-bold text-[#002D4C] mb-1">Feinkörniges Schutzgefüge</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Schnelle Erstarrung verfeinert das Gefüge und steigert die Erosions-Korrosions-Beständigkeit um <strong class="text-[#0C537E]">28 %</strong>.
</p>
</div>

<div class="kit-card p-4">
<div class="text-[13.5px] font-bold text-[#0C537E] mb-1">Aktuelle Werkstoff-Forschung</div>
<p class="text-[13px] leading-[1.4] m-0 text-[#002D4C]">
Aktuelle Laborstudien erforschen zudem artfremde Schichten und Hartstoff-Zusätze (z. B. 8 % Wolframcarbid).
</p>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,50 Min. (Gesamt: 10,50 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- In der Parameterstudie von Iatan et al. (September 2025) wurde gegossene Nickel-Aluminium-Bronze mit Cu38Ni-Pulver mittels eines gepulsten Festkörperlasers (Trumpf TruPulse 556) beschichtet.
- Das Ergebnis nach Metallografie, Rasterelektronenmikroskopie und Korrosionstest: riss- und porenfreie Ein- und Mehrlagenschichten, eine Mikrohärte bis 304 HV 0,2 und eine rund siebenfach höhere Korrosionsbeständigkeit im Vergleich zum unbehandelten Gusszustand.
- Flankiert wird das durch weitere Laborstudien: Laserbearbeitete Bronze-Oberflächen zeigen eine um 28 % höhere Beständigkeit gegen kombinierte Erosion und Korrosion. Aktuelle Studien wie Pi et al. (2025) an Mangan-Aluminium-Bronze oder Versuche mit 8 % Wolframcarbid-Verstärkung (Coatings 2026) zielen in dieselbe Richtung.
- Wichtig für die Einordnung: Diese starken Zahlen stammen aus kontrollierten Laborproben – dazu später mehr bei der kritischen Bewertung.

Überleitung:
Doch das Laserauftragschweißen ist nicht das einzige neue additive Verfahren im Schiffbau – wie ordnet es sich gegenüber dem Lichtbogen-3D-Druck ein?
-->

---

<KitChrome section="4. Verfahrensvergleich" title="Laserauftragschweißen schließt die Präzisionslücke zwischen Lichtbogen und Draht-3D-Druck" source="Quellen: IACS UR W24, RAMLAB (WAAMpeller), Naval Group (Andromeda), Materials 18(10):2205" :page="10" :total="14">
<div class="w-full overflow-hidden rounded-xl border border-[#C9D5DE]">
<table class="w-full border-collapse text-left">
<thead>
<tr class="bg-[#002D4C] text-white text-[13px]">
<th class="py-3 px-3.5 font-semibold w-[22%]">Kriterium</th>
<th class="py-3 px-3.5 font-semibold w-[25%]">Klassisch (MIG / Elektrode)</th>
<th class="py-3 px-3.5 font-bold w-[27%] bg-[#009682]">Laserauftragschweißen</th>
<th class="py-3 px-3.5 font-semibold w-[26%]">Drahtlichtbogen-Druck (WAAM)</th>
</tr>
</thead>
<tbody class="text-[13px] leading-[1.35]">
<tr class="bg-white border-b border-[#DAE1E6]">
<td class="py-3 px-3.5 font-bold text-[#002D4C]">Wärmeeintrag &amp; Verzug</td>
<td class="py-3 px-3.5 text-[#C82829] font-semibold">Hoch (Glühen oft nötig)</td>
<td class="py-3 px-3.5 bg-[#F2FAF8] font-bold text-[#005A50]">Minimal (lokal begrenzt)</td>
<td class="py-3 px-3.5 text-[#002D4C]">Mittel (sehr gering bei Kaltlichtbogen)</td>
</tr>
<tr class="bg-[#F3F6F8] border-b border-[#DAE1E6]">
<td class="py-3 px-3.5 font-bold text-[#002D4C]">Aufbaurate &amp; Präzision</td>
<td class="py-3 px-3.5">Mittel, manuelle Formgebung</td>
<td class="py-3 px-3.5 bg-[#E6F4F1] font-semibold text-[#005A50]">Geringe Rate, höchste Präzision</td>
<td class="py-3 px-3.5">Sehr hoch, ideal für große Volumina</td>
</tr>
<tr class="bg-white border-b border-[#DAE1E6]">
<td class="py-3 px-3.5 font-bold text-[#002D4C]">Gefüge &amp; Korrosion</td>
<td class="py-3 px-3.5">Risiko instabiler β'-Phase</td>
<td class="py-3 px-3.5 bg-[#F2FAF8] font-semibold text-[#005A50]">Feinkörnig, +28 % bis ~7× Schutz</td>
<td class="py-3 px-3.5">Kaltlichtbogen unterdrückt β'-Phase</td>
</tr>
<tr class="bg-[#F3F6F8] border-b border-[#DAE1E6]">
<td class="py-3 px-3.5 font-bold text-[#002D4C]">Typische Anwendung</td>
<td class="py-3 px-3.5">Lokale Guss- &amp; Spitzenreparatur</td>
<td class="py-3 px-3.5 bg-[#E6F4F1] font-semibold text-[#002D4C]">Kavitationsschutz &amp; dünne Kanten</td>
<td class="py-3 px-3.5">Komplette Blätter (WAAMpeller, Andromeda)</td>
</tr>
<tr class="bg-white">
<td class="py-3 px-3.5 font-bold text-[#002D4C]">Zulassungsstatus</td>
<td class="py-3 px-3.5 font-semibold text-[#005A50]">Etabliert (IACS UR W24)</td>
<td class="py-3 px-3.5 bg-[#F2FAF8] font-semibold text-[#C82829]">Laborstadium für Propeller</td>
<td class="py-3 px-3.5 font-semibold text-[#0C537E]">Erste Klassen-Pilotprojekte</td>
</tr>
</tbody>
</table>
</div>
</KitChrome>

<!--
Redezeit: 1,50 Min. (Gesamt: 12,00 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- In der Praxis konkurrieren drei Schweißfamilien – jede hat ihren klaren Einsatzbereich:
- Das klassische MIG- und Elektrodenschweißen ist voll in IACS UR W24 zugelassen, kämpft aber mit hohem Wärmeeintrag und Verzug.
- Auf der anderen Seite steht das robotergeführte Drahtlichtbogen-Auftragschweißen (WAAM). Hier wurden bereits ganze Propeller gedruckt, etwa der 1,35 m große „WAAMpeller“ von RAMLAB mit Bureau-Veritas-Zulassung oder der 2,5 m Propeller der französischen Naval Group. Besonders der wärmearme Kaltlichtbogen (CMT) unterdrückt dabei die korrosionsanfällige Beta-Strich-Phase fast vollständig.
- Wo liegt die Stärke des Lasers? Beim gezielten Reparieren dünner, kavitationsgeschädigter Kanten und Flächen mit minimalem Verzug. Beide additiven Verfahren ergänzen sich also perfekt.

Überleitung:
Mit dem reinen Auftragen neuer Schichten ist der Propeller aber noch lange nicht einsatzbereit.
-->

---

<KitChrome section="5. Qualitätssicherung & Effizienz" title="Erst Prüfung, Geometrie-Schliff, Wuchten und Spiegelpolitur sichern die Effizienz" source="Quellen: ISO 484-1/-2 (2015), ISO 1940, CCS (2020), Wärtsilä (2022) &amp; Wartungsdienstleister" :page="11" :total="14">
<div class="flex flex-col gap-5">
<PostProcessingFlow />

<div class="bg-[#002D4C] text-white rounded-xl px-6 py-4 flex items-center justify-between gap-6">
<div>
<div class="text-[11.5px] font-bold uppercase tracking-wider text-[#5CE0CE] mb-1">Operativer Nutzen der Endbearbeitung</div>
<p class="text-[14.5px] leading-[1.42] m-0 text-white">
Ein exakt ausgewuchteter und spiegelpolierter Propeller senkt den Treibstoffverbrauch im Betrieb um etwa <strong>2–8 %</strong>.
</p>
</div>
<div class="shrink-0 px-4 py-2 rounded-lg bg-[#005A50] border border-[#009682] text-[13px] font-semibold text-white">
Zielrauheit: ~0,65 µm Ra
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,00 Min. (Gesamt: 13,00 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Unabhängig davon, ob per Lichtbogen oder Laser repariert wurde, folgt eine verbindliche Vier-Schritt-Endkontrolle:
- 1. Zerstörungsfreie Rissprüfung per Farbeindringprüfung nach Zone-A-Standard.
- 2. Optischer 3D-Scan und Formschleifen, um Steigung und Blattdicke innerhalb der Geometrie-Norm ISO 484 zu halten.
- 3. Auswuchten: Statisch immer Pflicht, ab über 500 Umdrehungen pro Minute schreiben Regelwerke zusätzlich dynamisches Auswuchten nach ISO 1940 vor.
- 4. Spiegelpolitur bis auf rund 0,65 Mikrometer Mittenrauwert (Rupert-Grad A). Erst diese Hydrodynamik bringt die Kraftstoffeinsparung von 2 bis 8 % – auch hier bleibt anzumerken, dass diese Zahlen von Dienstleistern und Herstellern stammen.

Überleitung:
Wenn die Ergebnisse im Labor so überzeugend sind – warum läuft das Laserauftragschweißen dann noch nicht in jeder Werft?
-->

---

<KitChrome section="5. Realitätscheck: Labor vs. Werft" title="Trotz Erfolg an Wellen und Ventilen fehlen für Propeller noch Langzeittests und Zulassung" source="Quellen: Navalis Group, Iatan et al. (2025), IACS UR W24 (Dez. 2024)" :page="12" :total="14">
<div class="grid grid-cols-2 gap-5 items-stretch">
<div class="kit-card-accent p-5 flex flex-col justify-between">
<div>
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50] mb-1">Heute nachgewiesen</div>
<h2 class="!text-[17.5px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-4">Technisch &amp; punktuell kommerziell</h2>
<div class="text-[13.5px] leading-[1.45] text-[#002D4C] space-y-3">
<div v-click class="flex items-start gap-2.5">
<span class="shrink-0 mt-0.5 w-5 h-5 rounded-full bg-[#009682] text-white text-[11px] font-bold flex items-center justify-center">✓</span>
<div><strong>Rissfreie Schutzschichten</strong> auf Nickel-Aluminium-Bronze im Labor belegt</div>
</div>
<div v-click class="flex items-start gap-2.5">
<span class="shrink-0 mt-0.5 w-5 h-5 rounded-full bg-[#009682] text-white text-[11px] font-bold flex items-center justify-center">✓</span>
<div><strong>Deutliche Steigerung</strong> von Mikrohärte und Korrosionsschutz durch gepulsten Betrieb</div>
</div>
<div v-click class="flex items-start gap-2.5">
<span class="shrink-0 mt-0.5 w-5 h-5 rounded-full bg-[#009682] text-white text-[11px] font-bold flex items-center justify-center">✓</span>
<div><strong>Maritimer Industrieeinsatz</strong> bereits etabliert für Wellen, Ventile und Motorteile (z. B. Navalis Group)</div>
</div>
</div>
</div>
</div>

<div class="kit-card-danger p-5 flex flex-col justify-between">
<div>
<div class="text-[12px] font-bold uppercase tracking-wider text-[#C82829] mb-1">Offene Transfer-Hürden</div>
<h2 class="!text-[17.5px] !leading-[1.25] font-bold text-[#002D4C] !m-0 !mb-4">Warum noch kein Werft-Standard?</h2>
<div class="text-[13.5px] leading-[1.45] text-[#002D4C] space-y-3">
<div v-click class="flex items-start gap-2.5">
<span class="shrink-0 mt-0.5 w-5 h-5 rounded-full bg-[#C82829] text-white text-[11px] font-bold flex items-center justify-center">!</span>
<div><strong>Fehlende Langzeitdaten:</strong> Echte Kavitations- und Schwingfestigkeitstests unter Realströmung stehen aus</div>
</div>
<div v-click class="flex items-start gap-2.5">
<span class="shrink-0 mt-0.5 w-5 h-5 rounded-full bg-[#C82829] text-white text-[11px] font-bold flex items-center justify-center">!</span>
<div><strong>Großbauteil-Robotik:</strong> Bahnplanung und Schutzgasführung an komplexen Großblättern sind anspruchsvoll</div>
</div>
<div v-click class="flex items-start gap-2.5">
<span class="shrink-0 mt-0.5 w-5 h-5 rounded-full bg-[#C82829] text-white text-[11px] font-bold flex items-center justify-center">!</span>
<div><strong>Norm- und Klassenzulassung:</strong> Integration in IACS UR W24 fehlt bislang</div>
</div>
</div>
</div>
</div>
</div>
</KitChrome>

<!--
Redezeit: 1,20 Min. (Gesamt: 14,20 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Hier lohnt sich ein nüchterner Ingenieur-Blick: Das Verfahren ist kein Selbstläufer.
- Auf der Haben-Seite: Die Prozesshürden Reflexion und Wärmeleitung sind im Labor beherrscht. Bei einfacheren rotationssymmetrischen Schiffsteilen wie Antriebswellen oder Ventilen setzen Dienstleister wie die Navalis Group das Laserauftragschweißen längst kommerziell ein.
- Für den Schiffspropeller gibt es aber drei harte Hürden: Erstens zeigen Labortests noch keine 20-Millionen-Lastwechsel unter realer Kavitationsströmung. Zweitens braucht ein bis zu 160 Tonnen schwerer Freiform-Propeller eine hochpräzise Roboter-Bahnführung. Drittens fehlt die formale Aufnahme in Klassifikationsregeln wie IACS UR W24.

Überleitung:
Fassen wir die vier zentralen Erkenntnisse zum Abschluss zusammen.
-->

---

<!-- Slide 13: Helles, klares Fazit-Statement im KIT-Design -->
<KitChrome section="5. Fazit & Kernbotschaft" title="Gepulstes Laserauftragschweißen löst das Wärmeeintragsproblem – der Werftdurchbruch hängt an Zulassung und Ermüdungsnachweis" source="Kavitationsbeständige Instandsetzung von Schiffspropellern · Felix Liebelt &amp; Hendrik Richter · Bereit für Ihre Fragen" :page="13" :total="14">
<div class="grid grid-cols-2 gap-4">
<div class="kit-card-accent p-4">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50] mb-1">1. Wirtschaftlichkeit &amp; Schaden</div>
<p class="text-[13.5px] leading-[1.44] text-[#002D4C] m-0">
Kavitation und Meerwasser schädigen Großpropeller bis 160 t – Instandsetzung spart Zeit und bis zu 60–70 % gegenüber Neuguss.
</p>
</div>

<div class="kit-card-white border-t-[3.5px] border-t-[#0C537E] p-4">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#0C537E] mb-1">2. Norm &amp; Metallurgie</div>
<p class="text-[13.5px] leading-[1.44] text-[#002D4C] m-0">
IACS UR W24 sperrt die Blattwurzel. Klassische Schweißwärme erzeugt die korrosionsanfällige β'-Phase in der Bronze.
</p>
</div>

<div class="bg-[#F2FAF8] border border-[#9FD5CC] border-t-[3.5px] border-t-[#009682] rounded-[10px] p-4">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#005A50] mb-1">3. Stärke des Lasers</div>
<p class="text-[13.5px] leading-[1.44] text-[#002D4C] m-0">
Gepulste Laser überwinden Reflexion sowie Wärmeleitung und liefern rissfreie Schichten mit ~7× höherem Korrosionsschutz.
</p>
</div>

<div class="kit-card-danger p-4">
<div class="text-[12px] font-bold uppercase tracking-wider text-[#C82829] mb-1">4. Nächste Schritte</div>
<p class="text-[13.5px] leading-[1.44] text-[#002D4C] m-0">
Langzeit-Ermüdungsnachweise unter realer Kavitation, Großbauteil-Robotik und Klassenzulassung schließen die Lücke zur Werft.
</p>
</div>
</div>
</KitChrome>

<!--
Redezeit: 0,80 Min. (Gesamt: 15,00 / 15,00 Min.)

Kernaussagen & Detailerklärungen:
- Zusammenfassung der vier Säulen, während diese Folie als visueller Anker für die Diskussion stehen bleibt:
  1. Wirtschaftlich zwingend durch bis zu 160 t schwere Bauteile und lange Gießerei-Lieferzeiten.
  2. Streng geregelt durch Zonen A/B/C und empfindlich gegenüber schweißbedingter Entaluminierung.
  3. Gepulstes Laserauftragschweißen liefert nachweislich harte, feinkörnige und korrosionsbeständige Randschichten bei minimalem Verzug.
  4. Bis zum Industriestandard fehlen Langzeit-Kavitations- und Ermüdungsdaten sowie die IACS-Zulassung.

Mögliche Fachfragen von Dr. Majid Farajian & Antworten:
1. Frage: „Warum nutzt man beim Laserauftragschweißen von Kupferlegierungen oft gepulste statt kontinuierliche Laser – gäbe es nicht auch grüne oder blaue Wellenlängen?“
   Antwort: Absolut – grüne (515 nm) oder blaue (450 nm) Dioden- bzw. Scheibenlaser haben eine deutlich höhere Grundabsorption in Kupfer als Nahinfrarot (1064 nm). In der Studie von Iatan et al. (2025) wurde jedoch ein etablierter gepulster Nd:YAG-Laser (Trumpf TruPulse 556) genutzt: Hohe Pulsspitzenleistungen überwinden die Reflexion und die hohe Wärmeleitung (42 W/(m·K)), während die Pulspausen die mittlere Bauteiltemperatur gering halten.
2. Frage: „In der Iatan-Studie wurde Cu38Ni auf Nickel-Aluminium-Bronze aufgetragen – entsteht durch ein artfremdes Nickel-Kupfer-System kein galvanisches Element im Meerwasser?“
   Antwort: Sehr guter Punkt – potenziell ja, wenn das Zusatzpotenzial stark vom Substrat abweicht. Entscheidend ist hier das sehr dichte, feinkörnige Gefüge ohne offene Poren und die gezielte Vermeidung der unedlen Beta-Strich-Phase. Für eine Klassenzulassung nach IACS UR W24 müssten genau solche Langzeit-Korrosions- und Spaltkorrosionstests im Meerwasser noch lückenlos nachgewiesen werden.
3. Frage: „Wäre bei einer Laserreparatur an einem Propellerblatt auch ein anschließendes Spannungsarmglühen nötig?“
   Antwort: Nach aktueller IACS UR W24 hängt die Glühpflicht von der Zone und vom Zusatzwerkstoff ab – in Zone C darf bei artgleichem Bronze-Zusatz darauf verzichtet werden, in Zone B oder bei Sonderfreigabe in Zone A ist es Pflicht. Da Laserauftragschweißen eine deutlich schmalere Wärmeeinflusszone erzeugt als MIG, bietet es Chancen für geringere Eigenspannungen – diese müssten für die Norm aber erst per Verfahrensprüfung belegt werden.
4. Frage: „Wo liegt die Grenze zwischen Laserauftragschweißen und Drahtlichtbogen-3D-Druck (WAAM)?“
   Antwort: Über die Aufbaurate und den Verzug: Wenn eine ganze Flügelspitze fehlt oder ein Ersatzblatt neu aufgebaut wird, ist WAAM (vor allem wärmearm mit CMT) wirtschaftlich weit überlegen. Geht es um flächigen Kavitationsabtrag von 1 bis 3 mm Tiefe an einer dünnen, strömungssensiblen Blattkante, punktet der Laser durch Präzision und geringen Verzug.
-->

---

<KitChrome section="6. Referenzen" title="Quellenverzeichnis: Regelwerke, wissenschaftliche Studien und industrielle Praxis" source="Vollständige Links und Details siehe Quellenkompendium" :page="14" :total="14">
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
<strong class="text-[#002D4C]">Methodischer Hinweis:</strong> Angaben zu Kostenersparnis (60–70 %), Amortisationsdauer (1–3 Monate), Rauheits-Richtwerten (~0,65 µm Ra) sowie Treibstoffeinsparungen (2–8 %) beruhen auf Hersteller- und Dienstleisterangaben, da unabhängige Lebenszyklus-Benchmarks fehlen.
</div>
</div>
</KitChrome>

<!--
Redezeit: 0,00 Min. (Nachschlagfolie für Rückfragen)

Kernaussagen & Detailerklärungen:
- Saubere Trennung nach Verbindlichkeit: Primärnormen, peer-reviewed Forschung und industrielle Praxisquellen.
- Alle fehlerhaften Links aus der Vorgängerpräsentation wurden bereinigt.
-->
