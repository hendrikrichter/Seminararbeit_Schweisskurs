---
theme: default
title: Kavitationsbeständige Instandsetzung von Schiffspropellern
info: "Schweißtechnik · IAM-WK, KIT · Dozent: Dr. Majid Farajian · Felix Liebelt, Hendrik Richter"
colorSchema: light
aspectRatio: 16/9
canvasWidth: 980
transition: fade
fonts:
  sans: IBM Plex Sans
  serif: IBM Plex Serif
  mono: IBM Plex Mono
drawings:
  persist: false
layout: cover
---

<div class="cover-kicker">Schweißtechnik · IAM-WK · KIT Karlsruhe</div>

# Laserauftragschweißen verlängert die Lebensdauer geschädigter Schiffspropeller

<div class="cover-divider"></div>

Kavitationsbeständige Instandsetzung von Nickel-Aluminium-Bronze

**Felix Liebelt · Hendrik Richter**

<div class="cover-lecturer">Dozent: Dr. Majid Farajian</div>

<!--
[Zeit: 0:00 - 0:30]
Einstieg: Ein moderner Großcontainerschiff-Propeller aus Nickel-Aluminium-Bronze (NAB) wiegt bis zu 160 Tonnen und kostet ein Vermögen in Energie und Material.
Leitfrage für die nächsten 12 Minuten: Wie lassen sich kavitationsgeschädigte Schiffspropeller statt eines kompletten Neugusses präzise, korrosionsbeständig und nachhaltig durch Laserauftragschweißen instand setzen?
-->

---
layout: image-left
image: /images/kavitation-synergie.svg
---

# Kavitation und Meerwasserkorrosion zerstören Propellerblätter überadditiv

<v-clicks>

- <span v-mark="{ color: '#D97706', type: 'underline', padding: 1, strokeWidth: 2, at: 1 }">**56 % Synergieanteil**</span> am Abtrag von Gussbronze
- Korrosion greift gezielt **Phasengrenzen** im Gefüge an
- Kollabierende Dampfblasen öffnen **5–10 µm** Mikrorisse
- **Folge:** Lochfraß, Rauheit und Kantenabtrag

</v-clicks>

<div class="slide-source">Quelle: Basumatary &amp; Wood (2017), Wear</div>

<!--
[Zeit: 0:30 - 1:50]
Warum gehen Propellerblätter im Betrieb kaputt? Auf der Saugseite fällt der Wasserdruck lokal unter den Dampfdruck. Es bilden sich Dampfblasen, die in Zonen höheren Drucks schlagartig kollabieren und schnelle Flüssigkeits-Mikrojets auf die Oberfläche schießen.
Entscheidend ist die Kombination mit Meerwasser: Laboruntersuchungen (Basumatary & Wood 2017) belegen, dass bei Guss-NAB 56 % des Gesamtmassenverlusts auf die überadditive Synergie aus Kavitation und Korrosion entfallen (52 % bei WAAM-NAB).
Mikrogalvanische Elemente greifen die α/κ-Phasengrenzen an. Unter den zyklischen Druckstößen entstehen 5 bis 10 µm lange Mikrorisse, die entlang der Korngrenzen wachsen und ganze Gefügepartikel herausbrechen.
-->

---
layout: fact
---

<div class="fact-hero">≤ 62 % CO₂</div>

# Lokale Instandsetzung schlägt den Neuguss ökologisch und wirtschaftlich

<div class="kpi-grid">
  <div v-click="1" class="kpi-card">
    <div class="kpi-value">Bis 160 t</div>
    <div class="kpi-label">Gewicht großer Bronze-Propeller bei über 11 m Durchmesser</div>
  </div>
  <div v-click="2" class="kpi-card">
    <div class="kpi-value">≤ 62 % Emissionen</div>
    <div class="kpi-label">Selbst zwei Laser-Reparaturen sparen deutlich CO₂ vs. Neuguss</div>
  </div>
  <div v-click="3" class="kpi-card">
    <div class="kpi-value">2–8 %</div>
    <div class="kpi-label">Mehr Kraftstoffverbrauch durch raue, geschädigte Blätter</div>
  </div>
</div>

<div class="slide-source">Quellen: MMG Mecklenburger Metallguß, SINTEF-Ökobilanz (LCA)</div>

<!--
[Zeit: 1:50 - 3:00]
Warum lohnt sich die Instandsetzung statt eines Austauschs? Große Schiffspropeller aus CuAl10Fe5Ni5 erreichen bei Herstellern wie der Mecklenburger Metallguß GmbH (MMG) bis zu 160 Tonnen Gewicht und über 11 Meter Durchmesser. Ein Neuguss verschlingt enorme Schmelzenergie und Rohstoffe und führt zu langen Trockendock-Liegezeiten.
Eine Lebenszyklusanalyse von SINTEF zeigt: Selbst zwei DED-Instandsetzungen über die Nutzungsdauer verursachen maximal 62 % der Treibhausgasemissionen eines kompletten Neugusses – vorausgesetzt die Reparatur erfolgt regional mit niedrigem Strom-CO2-Faktor statt weltweitem Schwertransport.
Zusätzlich zählt die Betriebsphase: Sie macht über 90 % der Lebenszyklusemissionen eines Schiffsantriebs aus. Kavitationsrauheit erhöht den Treibstoffverbrauch typischerweise um 2 bis 8 %. Profiltreue Reparatur schont also Rohstoffe, Klima und Betriebskosten zugleich.
-->

---
layout: two-cols-header
---

# Nickel-Aluminium-Bronze ist ideal fürs Meer, aber anspruchsvoll für den Laser

::left::

<div class="panel-card panel-card-navy">

## Ideal fürs Meer

- Standard-Propellerlegierung (**CuAl10Fe5Ni5**)
- Hohe Zugfestigkeit (**≥ 590 MPa**)
- Sehr geringer Meerwasser-Abtrag (**0,05–0,075 mm/Jahr**)
- Zähe Grundmatrix mit harten Ausscheidungen

</div>

::right::

<div class="panel-card panel-card-accent">

## Anspruchsvoll für den Laser

<v-clicks>

- Hohe Wärmeleitfähigkeit (**42 W/(m·K)**)
- Kupfer reflektiert Laserstrahlung stark
- Aluminium bildet störende Oxidschicht (**Al₂O₃**)

</v-clicks>

</div>

<div class="slide-source">Quellen: Deutsches Kupferinstitut (i006), IACS UR W24</div>

<!--
[Zeit: 3:00 - 4:10]
Warum setzen Werften auf Nickel-Aluminium-Bronze (NAB)? Typisches CuAl10Fe5Ni5 (in der Schiffbau-Klassifikation IACS als CU3 geführt) erreicht mindestens 590 MPa Zugfestigkeit, dämpft Schwingungen gut und korrodiert im Meerwasser nur mit 0,05 bis 0,075 mm pro Jahr (freies Korrosionspotenzial −0,25 V gegen SCE laut DKI i006).
Das Gefüge verbindet eine weiche kfz-α-Matrix mit harten intermetallischen κ-Ausscheidungen (κI bis κIV).
Genau diese Kupfer-Aluminium-Basis macht dem Laser jedoch Arbeit: 42 W/(m·K) leiten die Prozesswärme schnell ab, Kupfer reflektiert Infrarot-Laserstrahlung stark und die hohe Sauerstoffaffinität des Aluminiums erzeugt leicht hochschmelzende Al₂O₃-Oxideinschlüsse sowie Gasporen.
-->

---
layout: section
---

<div class="section-bar"></div>

# Wie repariert der Laser das Propellerblatt?

Wirkprinzip, Varianten, Werkstoffe und Nachbehandlung

<!--
[Zeit: 4:10 - 4:25]
Nachdem Schadensmechanismus, Nachhaltigkeitshebel und Grundwerkstoff klar sind, schauen wir jetzt auf die schweißtechnische Lösung: Wie arbeitet das Laserauftragschweißen, welche Varianten gibt es, worauf kommt es bei den Werkstoffen an und wie sieht die Nachbehandlung aus?
-->

---
layout: image-left
image: /images/lmd-prozess.svg
---

# Laserauftragschweißen repariert lokal mit schmaler Wärmeeinflusszone

<v-clicks>

- Feste, schmelzmetallurgische Verbindung zum Bauteil
- Wärmeeinflusszone nur <span v-mark="{ color: '#D97706', type: 'underline', padding: 1, strokeWidth: 2, at: 1 }">**~100 µm**</span>
- Feines Gefüge: **5–10 µm** Korn statt 200–400 µm im Guss
- Streckgrenze steigt um <span v-mark="{ color: '#D97706', type: 'underline', padding: 1, strokeWidth: 2, at: 2 }">**+60 bis +100 %**</span>

</v-clicks>

<div class="slide-source">Quellen: Hemmann et al. (2008), Pi et al. (2025)</div>

<!--
[Zeit: 4:25 - 5:35]
Beim koaxialen Laserauftragschweißen (in der Fachliteratur LMD oder L-DED) schmilzt ein fokussierter Laserstrahl lokal das Substrat auf, während Metallpulver unter Schutzgas direkt ins Schmelzbad gefördert wird. So entsteht eine porenarme, echte schmelzmetallurgische Bindung bei minimalem Verzug.
Aus der deutschen Gießereipraxis an CuAl10Fe5Ni5 (Hemmann/MMG & Winkel/SLV M-V 2008) kennt man zudem eine wichtige Regel für Fehlstellen: Poren dürfen nicht einfach überschweißt werden, sondern werden im 3-Schritt-Verfahren defokussiert geöffnet, ohne Zusatz geglättet und erst dann aufgefüllt.
Durch die hohen Abkühlraten bleibt die Wärmeeinflusszone rund 100 µm schmal. Die Korngröße sinkt von 200–400 µm im Guss auf 5–10 µm, wodurch die Streckgrenze um über 60 bis 100 % gegenüber Guss-NAB steigt.
-->

---
layout: default
---

# Vier Laserstrategien decken vom dünnen Blattende bis zur Hartstoffschicht alles ab

<div class="mermaid-wrap">

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 18, 'rankSpacing': 34, 'padding': 10}, 'themeVariables': {'fontSize': '15px'}}}%%
flowchart TD
    A["Schaden am Propellerblatt"] --> B1["Kontinuierliches<br/>Auftragschweißen"]
    A --> B2["Gepulstes<br/>Auftragschweißen"]
    A --> B3["Hochgeschwindigkeits-<br/>Laser (EHLA)"]
    A --> B4["Laserdispergieren<br/>mit Karbid-Partikeln"]

    B1 --> C1["Tiefe Mulden<br/>auffüllen"]
    B2 --> C2["Wenig Verzug an<br/>dünnen Spitzen"]
    B3 --> C3["Dünne Schichten<br/>für große Flächen"]
    B4 --> C4["Hartstoffe in Bronze<br/>+69 % Schutz"]

    style A fill:#0F3D5E,color:#FFFFFF,stroke:#0F3D5E
    style B1 fill:#EEF3F8,color:#0F172A,stroke:#0F3D5E
    style B2 fill:#EEF3F8,color:#0F172A,stroke:#0F3D5E
    style B3 fill:#EEF3F8,color:#0F172A,stroke:#0F3D5E
    style B4 fill:#FEF3C7,color:#0F172A,stroke:#B45309
    style C1 fill:#FFFFFF,color:#334155,stroke:#CBD5E1
    style C2 fill:#FFFFFF,color:#334155,stroke:#CBD5E1
    style C3 fill:#FFFFFF,color:#334155,stroke:#CBD5E1
    style C4 fill:#FEF3C7,color:#92400E,stroke:#B45309
```

</div>

<div class="slide-source">Quellen: Iatan et al. (2025), Fraunhofer ILT, Ramoliya et al. (2025, BIAS)</div>

<!--
[Zeit: 5:35 - 7:00]
In der Forschung haben sich vier komplementäre Laserstrategien etabliert (Fachbegriffe für Fragen):
1. Kontinuierliches Auftragschweißen (cw-LMD): Ideal für größeren Volumenaufbau in ausgewaschenen Blattbereichen.
2. Gepulstes Auftragschweißen (Pulsed LC): Kontrollierte Millisekunden-Pulse begrenzen die Wärmeaufnahme – optimal für dünnwandige Blattspitzen. Beispiel Iatan et al. (2025): 10,8 J, 3 ms, 42 Hz und 165 °C Vorwärmung mit Cu38Ni auf NAB.
3. Extremes Hochgeschwindigkeits-Laserauftragschweißen (EHLA): Das Pulver schmilzt schon über dem Schmelzbad auf. Dadurch sinkt die Aufmischung stark, und perspektivisch lassen sich großflächige Schutzschichten (laut Fraunhofer ILT um 500 µm bei mehreren Quadratmetern pro Stunde) erzeugen.
4. Laserdispergieren (Laser Melt Injection, LMI): Statt einer Vollbeschichtung werden Niobkarbid-Partikel (NbC, bis 40 %) in die NAB-Matrix injiziert. Ramoliya, Seefeld & Bohlen (BIAS Bremen, 2025) erzielen damit +ca. 69 % höhere Kavitationserosionsbeständigkeit bei rissfreiem Gefüge.
-->

---
layout: two-cols-header
---

# Mehr Härte allein reicht nicht – das Gefüge braucht Balance aus Kavitations- und Korrosionsschutz

::left::

| Zusatzwerkstoff | Härte | Korrosion / Schutz |
| :--- | :--- | :--- |
| Artgleich, unbehandelt | höher (+15 %) | **+19 %** mehr Korrosion |
| Artgleich + Glühen | ausgewogen | Korrosion gestoppt |
| Kupfer-Nickel (gepulst) | hoch | **7×** beständiger |
| Nickel-Superlegierung | sehr hoch | **−91 %** Korrosion |

::right::

<div class="callout-warn" v-click="1">
  <strong>Wärmenachbehandlung nötig:</strong> Ohne Glühen entstehen spröde, korrosionsanfällige Phasen im Gefüge.
</div>

<div class="callout-amber" v-click="2">
  <strong>Nicht nur auf Härte setzen:</strong> Zu spröde Hartstoffe brechen unter Kavitationsschlägen aus.
</div>

<div class="slide-source">Quellen: Pi et al. (2025), Xu et al. (2023), Iatan et al. (2025), Adv. Eng. Mater. (2026)</div>

<!--
[Zeit: 7:00 - 8:10]
Ein zentrales Ergebnis der Literatur ist ein metallurgischer Zielkonflikt: Hohe Abkühlraten machen die Schicht zwar härter, garantieren aber noch keine Langlebigkeit. Erst eine ausgewogene Werkstoff- und Gefügebalance aus Härte und Zähigkeit gegen Kavitationserosion sowie elektrochemischer Phasenstabilität gegen Meerwasserkorrosion schützt zuverlässig vor beiden Mechanismen.
Pi et al. (2025) zeigten bei artgleich lasergeschweißter Mangan-Aluminium-Bronze (MAB As-clad, 1600 W, 6 mm/s): Die Härte steigt um knapp 15 % auf 278 HB, zugleich steigt aber der Korrosionsstrom um +18,68 % wegen vermehrter β- und reaktiver κ-Phasen (bei bis zu <−30 % geringerer Duktilität).
Erst eine abgestimmte Streckenenergie (Hyatt et al. 1998) oder eine Wärmenachbehandlung (PWHT, z. B. Abschrecken bei 900 °C oder Anlassen bei 500–675 °C nach Xu et al. 2023) stabilisiert das Gefüge.
Alternativ überzeugen Kupfer-Nickel-Legierungen wie Cu38Ni (304 HV0,2, 7× bessere Korrosionsbeständigkeit, Kavitationstest noch offen) oder artfremde Schichten wie Hastelloy C276 (352 HV0,1, −91,3 % Korrosionsstromdichte in 3,5 % NaCl). Spröde Hartstoffe wie WC oder überdosiertes TiC hingegen neigen unter Kavitationsschlägen zum Ausbrechen („Chipping“).
-->

---
layout: default
---

# Nachbehandlung nach dem Schweißen sichert Gefüge, Form und Lebensdauer

<div class="process-grid">
  <div v-click="1" class="process-step">
    <div class="step-num">Schritt 1</div>
    <h2>Wärmebehandlung</h2>
    <p>Gezieltes Glühen (500–675 °C) baut Eigenspannungen ab und wandelt korrosionsanfällige Phasen um.</p>
  </div>
  <div v-click="2" class="process-step">
    <div class="step-num">Schritt 2</div>
    <h2>Schleifen &amp; Polieren</h2>
    <p>Mechanische Nacharbeit stellt das exakte Blattprofil wieder her und reduziert Strömungsverluste.</p>
  </div>
  <div v-click="3" class="process-step step-accent">
    <div class="step-num">Schritt 3</div>
    <h2>Prüfung &amp; Peening</h2>
    <p>Eindringprüfung sichert Rissfreiheit. Laser-Hämmern bringt schützende Druckeigenspannungen ein.</p>
  </div>
</div>

<div class="slide-source">Quellen: Xu et al. (2023), ISO 484, IACS UR W24, Li et al. (2023)</div>

<!--
[Zeit: 8:10 - 9:10]
Mit dem eigentlichen Schweißen ist die Reparatur noch nicht fertig – erst die dreistufige Nachbehandlung entscheidet über die Lebensdauer auf See:
Erstens Wärmebehandlung: Je nach Werkstoff und Blattzone verlangt die Klassifikationsvorschrift (IACS UR W24) kontrolliertes Spannungsarmglühen mit langsamer Abkühlung (≤ 50 °C/h bis 200 °C), während Studien wie Xu et al. (2023) zeigen, dass gezieltes Anlassen bei 500–675 °C oder Lösungsglühen bei 900 °C reaktive κ-Phasen eindämmt.
Zweitens Schleifen und Polieren: Auftragschichten haben eine erhöhte Oberflächenrauheit (Guo et al. dokumentieren einen Anstieg beim gepulsten Laserumschmelzen von 0,4 auf 1,34 µm). Zur Einhaltung der strengen Propeller-Toleranzen nach ISO 484 und gegen neue Kavitationskeime wird das Profil exakt geschliffen und poliert.
Drittens Prüfung und Peening: Pflicht ist eine zerstörungsfreie Eindringprüfung auf Oberflächenrisse (ISO 3452-1). Als moderner Zusatzschritt erzeugt Laser Shock Peening (Li et al. 2023) tiefe Druckeigenspannungen und kompensiert thermische Zugeigenspannungen aus dem Schweißprozess.
-->

---
layout: default
---

# Laserverfahren schließen die Lücke zwischen Lichtbogen-Volumenauftrag und Kaltbeschichtung

<table>
  <thead>
    <tr>
      <th>Verfahren</th>
      <th>Bindung</th>
      <th>Wärmeeintrag / Verzug</th>
      <th>Typische Stärke</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>WIG / MSG (Lichtbogen)</strong></td>
      <td>Verschmolzen</td>
      <td>Hoch · breite Zone</td>
      <td>In Normen etabliert</td>
    </tr>
    <tr>
      <td><strong>Lichtbogen-3D-Druck (WAAM)</strong></td>
      <td>Verschmolzen</td>
      <td>Hoch · gröberes Korn</td>
      <td>Großes Blattvolumen</td>
    </tr>
    <tr>
      <td><strong>Kaltgas- / Flammspritzen</strong></td>
      <td>Mechanisch (ohne Schmelze)</td>
      <td>Sehr gering</td>
      <td>Kein Aufschmelzen</td>
    </tr>
    <tr class="highlight-row">
      <td><strong>Laserauftragschweißen</strong></td>
      <td>Verschmolzen</td>
      <td>Minimal · ~100 µm</td>
      <td>Präzise Schutzschicht</td>
    </tr>
  </tbody>
</table>

<div class="slide-source">Quellen: Projekt Bross (Fraunhofer LBF), Moilanen (Tampere Univ.), Sun et al. (2022)</div>

<!--
[Zeit: 9:10 - 10:15]
Wie ordnet sich der Laser gegenüber Alternativen ein?
Konventionelles WIG- und MSG-Schweißen ist in den Werftnormen verankert, bringt aber viel Wärme und Verzug ins Blatt.
Drahtbasiertes Lichtbogen-Auftragschweißen (WAAM / DED-Arc) punktet mit hoher Abschmelzleistung für ganze Blattspitzen – im deutschen Verbundprojekt „Bross“ liegen dafür bereits Meerwasser-Wöhlerlinien vor – hat aber gröbere Gefüge und stärkere Anisotropie.
Kaltgasspritzen (Cold Spray) und Hochgeschwindigkeits-Flammspritzen (HVOF) vermeiden Substrataufschmelzen komplett, erreichen aber keine schmelzmetallurgische Bindung.
Der Laser (inklusive EHLA und Laserdispergieren) positioniert sich genau dazwischen: schmelzmetallurgisch angebunden, feinkörnig und verzugsarm. Zukunftspfade sind zudem Unterwasser-Lasercladding ohne Trockendock (Feng et al. 2018, Sun et al. 2022).
-->

---
layout: image-left
image: /images/iacs-zonen.svg
---

# Die größte Hürde liegt heute nicht im Laser, sondern in Zulassung und Langzeitdaten

<v-clicks>

- **Schiffsklassen-Regeln** setzen bisher auf Lichtbogenschweißen
- Hochbelastete **Blattwurzel (Zone A)** ohne Freigabe gesperrt
- Enge **Formtoleranzen** erfordern präzise Nacharbeit
- <span v-mark="{ color: '#D97706', type: 'underline', padding: 1, strokeWidth: 2, at: 4 }">**Fehlende Daten**</span>: Umwandlung, Meerwasser-Ermüdung, Randkorrosion

</v-clicks>

<div class="slide-source">Quellen: IACS UR W24 (2024), Orzolek et al. (2022), Zhang et al. (2025)</div>

<!--
[Zeit: 10:15 - 11:20]
Warum wird trotzdem noch nicht jeder Großpropeller standardmäßig per Laser repariert? Die Hürden liegen weniger in der Strahlquelle als in Regelwerk und Langzeitdaten.
Die weltweit maßgebliche Vorschrift der Klassifikationsgesellschaften (IACS UR W24, Rev. 5 / Corr. 1, 2024) teilt Propellerblätter in die Zonen A, B und C. In der hochbelasteten Blattwurzel-Zone A ist Schweißen grundsätzlich nur per Sondergenehmigung und mit streng kontrolliertem Spannungsarmglühen (≤ 50 °C/h bis 200 °C) erlaubt. Zudem empfiehlt UR W24 bisher E-Hand und MSG – Laserprozesse erfordern daher eine gesonderte Zulassung (etwa über DIN EN ISO 15614-7 und AM-Richtlinien wie DNV-ST-B203).
Wissenschaftlich fehlen vor allem drei Bausteine: ZTU-/CCT-Umwandlungsdiagramme speziell für Laser-NAB (Orzolek et al. 2022), Meerwasser-Wöhlerlinien im sehr hohen Schwingspielbereich inklusive Eigenspannungsbewertung (Zhang et al. 2025) sowie Tests zur galvanischen Randzonenkorrosion bei partiell artfremden Schichten.
-->

---
layout: statement
---

# Nachhaltige Propellerreparatur gelingt, wenn <span v-mark="{ color: '#D97706', type: 'underline', padding: 1, strokeWidth: 2, at: 1 }">Laserprozess</span>, <span v-mark="{ color: '#D97706', type: 'underline', padding: 1, strokeWidth: 2, at: 2 }">Wärmenachbehandlung</span> und <span v-mark="{ color: '#D97706', type: 'underline', padding: 1, strokeWidth: 2, at: 3 }">Klassenzulassung</span> zusammenpassen.

<div class="anchor-grid">
  <div class="anchor-card">1. Reparieren statt Neuguss</div>
  <div class="anchor-card">2. Gefüge und Nachbehandlung abstimmen</div>
  <div class="anchor-card">3. Daten und Normen schließen</div>
</div>

<div class="qa-hint">Vielen Dank für eure Aufmerksamkeit · Zeit für Fragen und Diskussion</div>

<!--
[Zeit: 11:20 - 12:00]
Zum Abschluss in drei Kernaussagen zusammengefasst:
Erstens: Kavitation plus Meerwasserkorrosion schädigen überadditiv – lokale Instandsetzung statt Neuguss spart massiv Ressourcen, Energie und Kraftstoff im Betrieb.
Zweitens: Laserauftragschweißen liefert feine, schmelzmetallurgisch angebundene Schichten mit minimaler Wärmeeinflusszone, erfordert aber abgestimmte Werkstoffe und eine gezielte Nachbehandlung.
Drittens: Der nächste Schritt für den breiten Einsatz liegt bei abgesicherten Meerwasser-Wöhlerlinien und der Einbindung des Lasers in Klassifikationsregeln wie IACS UR W24.
Damit sind wir genau bei 12 Minuten – vielen Dank und ich freue mich auf eure Fragen!
-->

---
layout: two-cols-header
---

# Ausgewählte Quellen und Regelwerke

::left::

## Fachliteratur

<ul class="source-list">
  <li><strong>Basumatary &amp; Wood (2017):</strong> <em>Wear</em>, 376–377, 1286–1297</li>
  <li><strong>Hyatt, Magee &amp; Betancourt (1998):</strong> <em>Metall. Mater. Trans. A</em>, 29(6)</li>
  <li><strong>Orzolek, Semple &amp; Fisher (2022):</strong> <em>Additive Manufacturing</em>, 56, 102859</li>
  <li><strong>Xu et al. (2023 / 2024):</strong> <em>J. Mater. Res. Technol.</em> 25(5) &amp; <em>Corros. Sci.</em> 231</li>
  <li><strong>Iatan et al. (2025):</strong> <em>Materials</em>, 18(18), 4301</li>
  <li><strong>Pi et al. (2025):</strong> <em>Scientific Reports</em>, PMC11992104</li>
  <li><strong>Ramoliya, Seefeld &amp; Bohlen (2025):</strong> <em>IOP Conf. Ser. MSE</em>, 1332 (BIAS)</li>
</ul>

::right::

## Praxis, Normen &amp; Ökobilanz

<ul class="source-list">
  <li><strong>Hemmann, Winkel &amp; Jasnau (2008):</strong> <em>Kupfer</em>, Heft 10/2008 (MMG / SLV)</li>
  <li><strong>Zhang et al. (2025):</strong> <em>Acta Metall. Sin.</em>, 38(4), 570–586</li>
  <li><strong>Li et al. (2023):</strong> <em>Materials</em>, 16(14), 5096 (Laser Shock Peening)</li>
  <li><strong>Sun et al. (2022):</strong> <em>Chin. J. Mech. Eng.</em>, 35 &amp; <em>Adv. Eng. Mater.</em> (2026)</li>
  <li><strong>Regelwerke:</strong> IACS UR W24 (2024), ISO 484-1/-2, ISO 15614-7, DNV-ST-B203</li>
  <li><strong>Praxis &amp; LCA:</strong> DKI i006, Projekt Bross (LBF), MMG Waren, SINTEF-LCA</li>
  <li><strong>Benchmarks:</strong> Moilanen (Tampere Univ.), Fraunhofer ILT (EHLA)</li>
</ul>

<!--
Referenzfolie für das Q&A und zur vollständigen Dokumentation der verwendeten Studien, Normen und Praxisberichte.
-->
