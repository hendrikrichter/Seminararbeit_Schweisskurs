---
theme: default
title: Instandsetzung von Schiffspropellern mittels Laserauftragsschweißen
info: "Schweißtechnik · IAM-WK, KIT · Dozent: Dr. Majid Farajian · Hendrik Richter, Felix Liebelt"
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

<div class="cover-top-row">
  <div class="cover-kicker">Schweißtechnik · IAM-WK · Karlsruher Institut für Technologie (KIT)</div>
  <svg width="68" height="29" viewBox="0 0 112 48" fill="none" xmlns="http://www.w3.org/2000/svg">
    <path d="M0 10L10 0H26V48H0V10Z" fill="#009682"/>
    <text x="34" y="34" font-family="Arial, sans-serif" font-weight="800" font-size="32" fill="#002D4C" letter-spacing="1">KIT</text>
  </svg>
</div>

# Instandsetzung von Schiffspropellern mittels Laserauftragsschweißen

<div class="cover-divider"></div>

**Hendrik Richter · Felix Liebelt**

<div class="cover-lecturer">Dozent: Dr. Majid Farajian · 07.12.2026</div>

<!--
- Begrüßung und Vorstellung des Themas: Instandsetzung von Schiffspropellern mittels Laserauftragsschweißen
- Fokus auf Nickel-Aluminium-Bronze-Propeller (NAB), die im Schiffsbetrieb stark durch Kavitation geschädigt werden
- Leitfrage: Wie lassen sich lokale Kavitationsschäden schweißtechnisch präzise und werkstoffgerecht instand setzen?
-->

---
layout: default
section: Agenda
---

# Agenda

<div class="agenda-grid">
  <div class="agenda-card">
    <div class="agenda-card-num">Abschnitt 1</div>
    <h2>1. Grundlagen</h2>
    <ul>
      <li><strong>1.1 Schiffspropeller:</strong> NAB-Propeller &amp; Kavitation</li>
      <li><strong>1.2 Laserauftragsschweißen:</strong> Verfahrensprinzip &amp; Werkstoffhürden</li>
    </ul>
  </div>
  <div class="agenda-card">
    <div class="agenda-card-num">Abschnitt 2</div>
    <h2>2. Instandsetzung von Schiffspropellern</h2>
    <ul>
      <li>Reparaturablauf am Propellerblatt</li>
      <li>Ergebnisse aus aktuellen Studien (artgleich &amp; gepulst artfremd)</li>
    </ul>
  </div>
  <div class="agenda-card">
    <div class="agenda-card-num">Abschnitt 3</div>
    <h2>3. Vorteile Laserauftragsschweißen</h2>
    <ul>
      <li>Thermische Präzision &amp; Gefügeverbesserung</li>
      <li>Wirtschaftlicher und technischer Nutzen gegenüber Neuguss</li>
    </ul>
  </div>
  <div class="agenda-card">
    <div class="agenda-card-num">Abschnitt 4</div>
    <h2>4. Fazit und Ausblick</h2>
    <ul>
      <li>Einordnung: aktueller Labor- und Forschungsstand</li>
      <li>Offene Hürden auf dem Weg in die industrielle Praxis</li>
    </ul>
  </div>
</div>

<!--
- Kurzer Überblick über den Aufbau des Vortrags:
  1. Grundlagen zu NAB-Schiffspropellern, Kavitation und Laserauftragsschweißen
  2. Konkrete Umsetzung und Studienergebnisse zur Instandsetzung
  3. Zentrale Vorteile des Verfahrens
  4. Fazit und realistischer Ausblick auf den aktuellen Entwicklungsstand
-->

---
layout: two-cols-header
section: 1. Grundlagen › 1.1 Schiffspropeller
---

# Nickel-Aluminium-Bronze (NAB) ist der Standardwerkstoff für Schiffspropeller

::left::

<div class="panel-card panel-card-navy">

## Werkstoffprofil (CuAl10Fe5Ni5)

- Standard-Propellerlegierung nach Schiffbauklasse **IACS CU3**
- Hohe Zugfestigkeit (**≥ 590 MPa**) bei guter Schwingungsdämpfung
- Sehr geringer Meerwasser-Abtrag (**0,05–0,075 mm/Jahr**) durch schützende Passivschicht

</div>

::right::

<div class="panel-card panel-card-accent">

## Gefüge &amp; Einsatzgrenzen

- **Duktile kfz-α-Matrix** kombiniert mit harten intermetallischen **κ-Ausscheidungen** (κI–κIV) und geringem Rest-β'-Martensit
- Hohe mechanische und hydrodynamische Dauerbelastung am Propellerblatt
- Trotz guter Grundbeständigkeit anfällig für **lokale Kavitationsschäden**

</div>

<div class="slide-source">Quellen: Deutsches Kupferinstitut (DKI i006), IACS UR W24</div>

<!--
- Im Fokus dieses Vortrags stehen ausschließlich Schiffspropeller aus Nickel-Aluminium-Bronze (NAB), typisch CuAl10Fe5Ni5 (IACS-Klasse CU3)
- Eigenschaften: mindestens 590 MPa Zugfestigkeit, gute Dämpfung und stabile Passivschicht im Meerwasser (nur 0,05–0,075 mm Abtrag pro Jahr)
- Gefüge: weiche, zähe α-Kupfermatrix mit eingelagerten harten κ-Phasen (Eisen- und Nickel-reich)
- Problem im Betrieb: Bei starker Strömungsbelastung greift Kavitation genau diese Oberfläche lokal an
-->

---
layout: image-left
image: /images/kavitation-synergie.svg
section: 1. Grundlagen › 1.1 Schiffspropeller
---

# Kavitation entsteht durch lokalen Druckabfall und zerstört die Blattoberfläche

- **Dampfblasenbildung:** Auf der Propeller-Saugseite sinkt der lokale Druck unter den Dampfdruck des Wassers
- **Blasenimplosion:** In Zonen höheren Drucks kollabieren die Blasen schlagartig und erzeugen schnelle **Flüssigkeits-Mikrojets**
- **Werkstoffschädigung:** Zyklische Druckstöße öffnen **5–10 µm** Mikrorisse bevorzugt an α/κ-Phasengrenzen
- **Verstärkung im Meerwasser:** Überadditive Wechselwirkung mit Korrosion (**56 % Synergieanteil** bei Guss-NAB) führt zu Lochfraß und Kantenabtrag

<div class="slide-source">Quelle: Basumatary &amp; Wood (2017), Wear</div>

<!--
- Kavitation Schritt für Schritt erklärt:
  1. Hohe Strömungsgeschwindigkeit an der Saugseite des Propellerblatts führt zu lokalem Druckabfall unter den Dampfdruck.
  2. Es bilden sich Dampfblasen, die mit der Strömung in Bereiche höheren Drucks transportiert werden.
  3. Dort implodieren die Blasen asymmetrisch; es entstehen hochenergetische Mikrojets und lokale Stoßwellen.
  4. Diese zyklischen Stöße reißen 5–10 µm Mikrorisse entlang der α/κ-Phasengrenzen auf; Meerwasserkorrosion verstärkt den Abtrag überadditiv (56 % Synergieanteil nach Basumatary & Wood 2017).
-->

---
layout: two-cols-header
section: 1. Grundlagen › 1.2 Laserauftragsschweißen
---

# Laserauftragsschweißen verbindet lokal, stellt bei NAB aber hohe Prozessanforderungen

::left::

<div class="panel-card panel-card-navy">

## Verfahrensprinzip (LMD / Laser Cladding)

- Fokussierter Laserstrahl erzeugt ein lokal begrenztes Schmelzbad auf dem Substrat
- Metallpulver (koaxiale Düse) oder Draht wird unter **Schutzgas** zugeführt
- Es entsteht eine **dichte, schmelzmetallurgische Bindung** mit geringer Aufmischung

</div>

::right::

<div class="panel-card panel-card-accent">

## Werkstoffhürden bei NAB

- **Hohe Wärmeleitfähigkeit (42 W/(m·K)):** rasche Wärmeableitung aus der Prozesszone
- **Starke optische Reflexion:** Kupfermatrix reflektiert Nahinfrarot-Laserstrahlung stark
- **Al₂O₃-Oxidschicht:** hohe O₂-Affinität von Aluminium birgt Poren- und Einschlussrisiko

</div>

<div class="slide-source">Quellen: Iatan et al. (2025), Deutsches Kupferinstitut (DKI i006)</div>

<!--
- Übergang zu 1.2 Grundlagen Laserauftragsschweißen (LMD / Laser Metal Deposition):
- Prinzip: Ein Laserstrahl schmilzt die Bauteiloberfläche lokal auf, während metallischer Zusatzwerkstoff unter Schutzgas zugeführt wird.
- Bei NAB-Propellern gibt es drei werkstoffspezifische Hürden:
  1. 42 W/(m·K) Wärmeleitfähigkeit leitet Wärme schnell ab.
  2. Die hohe optische Reflexion der Kupfermatrix erschwert die Laser-Einkopplung (wie Iatan et al. 2025 explizit beschreiben).
  3. Aluminium bildet stabile Oxide (Al2O3), was sauberes Schutzgas und angepasste Parameter erfordert.
-->

---
layout: image-left
image: /images/lmd-prozess.svg
section: 2. Instandsetzung von Schiffspropellern
---

# Lokale Instandsetzung erzeugt eine schmale WEZ und feines Gefüge

- **Vorbereitung &amp; Aufbau:** Defektzone reinigen/vorbereiten, anschließend schichtweiser Pulverauftrag unter Schutzgas (z. B. 3-Schritt-Ablauf für Poren)
- **Schmale Wärmeeinflusszone:** Thermische Beeinflussung bleibt auf **~100 µm** begrenzt
- **Kornfeinung durch rasche Erstarrung:** Feines Gefüge (**5–10 µm**) statt grobem Gussgefüge; ausgewogeneres Verhältnis von **α- zu (β + κ)-Phasen**
- **Metallurgische Qualität:** Riss- und porenfreie Anbindung ohne Elementsegregation an der Grenzfläche

<div class="slide-source">Quellen: Hemmann et al. (2008), Pi et al. (2025)</div>

<!--
- Konkrete Umsetzung bei Schiffspropellern:
- Nach Vorbereitung der geschädigten Stelle (Reinigen / ggf. 3-Schritt-Vorbereitung bei Guss-Poren nach Hemmann et al. 2008) wird lokal per Laserauftragsschweißen aufgebaut.
- Pi et al. (2025) zeigen für laserauftragsgeschweißtes Propeller-Material (ZCuAl8Mn13Fe3Ni2): schmale WEZ (~100 µm), starke Kornfeinung auf 5–10 µm und eine dichte, fehlerfreie Grenzfläche ohne Elementsegregation.
-->

---
layout: default
section: 2. Instandsetzung von Schiffspropellern
---

# Aktuelle Studien zeigen erfolgreiche Schichtsysteme für NAB-Propeller

| Kriterium | Artgleiches Laser Cladding (Pi et al. 2025) | Gepulstes Laser Cladding (Iatan et al. 2025) |
| :--- | :--- | :--- |
| **Substrat &amp; Zusatz** | `ZCuAl8Mn13Fe3Ni2` auf gleichem Propeller-Guss | **Cu38Ni**-Pulver auf gegossenem NAB-Propeller |
| **Prozessführung** | Kontinuierliches Laserauftragsschweißen | **Gepulster Laser** (Trumpf TruPulse 556, koaxiale Düse Precitec WC 50) |
| **Gefüge &amp; Anbindung** | Ausgewogenes α / (β+κ)-Verhältnis, fehlerfreie Grenzfläche | Rissfreie Schicht, definierte Übergangszone trotz hoher Cu-Reflexion |
| **Härte &amp; Mechanik** | Signifikante Härtesteigerung (**+14,88 %**), Streckgrenze **+60–100 %** | Mikrohärte bis **304 HV0,2** |
| **Korrosion / Besonderheit** | Chemisch kompatibel zum Substrat (minimale galvanische Differenz) | **~7× höhere Korrosionsbeständigkeit**; Kavitationstest noch offen |

<div class="slide-source">Quellen: Pi et al. (2025, Scientific Reports), Iatan et al. (2025, Materials)</div>

<!--
- Vergleich der beiden zentralen Studien zur Propeller-Instandsetzung:
  - Links: Pi et al. (2025) setzen artgleiches Propeller-Pulver ein. Vorteil: chemische Verträglichkeit zum Grundwerkstoff, hohe Festigkeits- und Härtezunahme durch rasche Erstarrung.
  - Rechts: Iatan et al. (2025) nutzen gepulstes Laser Cladding mit Cu38Ni-Pulver. Durch die gepulste Prozessführung wird die hohe Kupferreflexion überwunden und der Wärmeeintrag begrenzt; Ergebnis: bis 304 HV0,2 und rund 7-fach verbesserte Korrosionsbeständigkeit.
-->

---
layout: default
section: 3. Vorteile Laserauftragsschweißen
---

# Vorteile des Laserauftragsschweißens für die Propeller-Instandsetzung

<div class="kpi-grid">
  <div class="kpi-card">
    <div class="kpi-value">Minimaler Verzug</div>
    <div class="kpi-label">Lokal begrenzter Wärmeeintrag schützt dünne, hydrodynamisch sensible Blattgeometrien</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-value">Hohe Haftung</div>
    <div class="kpi-label">Echte schmelzmetallurgische Verbindung statt rein mechanischer Beschichtung</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-value">Feines Gefüge</div>
    <div class="kpi-label">Rasche Abkühlung steigert Härte, Festigkeit und Korrosionsschutz der Randzone</div>
  </div>
</div>

<div class="callout-kit">
  <strong>Praxisperspektive:</strong> Gezieltes Wiederaufbauen geschädigter Bereiche spart Material, Energie und Ausfallzeit gegenüber einem Neuguss. In der maritimen Instandhaltung wird Laser Cladding bereits erfolgreich für Wellen, Ventile und Motorkomponenten eingesetzt (z. B. Navalis Group).
</div>

<div class="slide-source">Quellen: Pi et al. (2025), Iatan et al. (2025), Navalis Group</div>

<!--
- Zusammenfassung der Vorteile, warum Laserauftragsschweißen bei Propeller-Schäden hilft:
  1. Thermische Präzision: geringe WEZ (~100 µm) und minimaler Verzug im Vergleich zu konventionellem Lichtbogenschweißen.
  2. Echte schmelzmetallurgische Anbindung, dadurch belastbar unter wechselnden Strömungs- und Druckstößen.
  3. Durch Kornfeinung und angepasste Legierungen (z. B. Cu38Ni) steigen Härte und Korrosionsbeständigkeit.
  4. Wirtschaftlich und nachhaltig: lokale Reparatur statt komplettem Propellertausch; für andere Marinekomponenten bereits industriell etabliert (Navalis).
-->

---
layout: two-cols-header
section: 4. Fazit und Ausblick
---

# Fazit und Ausblick: Technisch vielversprechend, bislang aber im Laborstadium

::left::

<div class="panel-card panel-card-navy">

## Fazit

- **Technisch machbar:** Rissfreie, schmelzmetallurgisch angebundene Reparaturschichten auf NAB-Propellern sind nachgewiesen
- **Messbare Verbesserungen:** Kornfeinung, höhere Härte (bis 304 HV0,2) und bis zu 7× besserer Korrosionsschutz
- **Verfahrenswahl entscheidend:** Gepulste Prozessführung und Schutzgas beherrschen Cu-Reflexion und Oxidation

</div>

::right::

<div class="panel-card panel-card-accent">

## Ausblick &amp; aktueller Stand

- **Noch kein Industriestandard:** Während Laser Cladding bei Wellen/Ventilen kommerziell genutzt wird, erfolgt die **Propeller-Instandsetzung bislang nur im Labor**
- **Offene Nachweise:** Langzeit-Kavitations- und Ermüdungstests unter realen Strömungsbedingungen fehlen (bei Cu38Ni z. B. noch offen)
- **Zulassung &amp; Transfer:** Roboterintegration für Großpropeller sowie Normen-/Klassenzulassung (IACS UR W24) erforderlich

</div>

<div class="slide-source">Quellen: Iatan et al. (2025), Pi et al. (2025), Navalis Group, IACS UR W24</div>

<!--
- Klares Fazit:
  - Im Labor zeigen aktuelle Arbeiten (Pi et al. 2025, Iatan et al. 2025), dass Laserauftragsschweißen NAB-Propeller rissfrei und mit deutlich verbesserten Randzoneneigenschaften reparieren kann.
- Ehrlicher Ausblick:
  - Im industriellen Schiffsbetrieb wird Laser Cladding zwar bereits an Wellen, Kolben oder Ventilen eingesetzt (Navalis), für komplette NAB-Schiffspropeller ist das Verfahren aber noch nicht industriell etabliert, sondern befindet sich in Forschung und Laborerprobung.
  - Für den Praxiseinsatz sind noch Langzeit-Kavitationstests, Großbauteil-Automatisierung und die Freigabe durch Klassifikationsgesellschaften (IACS) nötig.
-->

---
layout: default
section: Quellen
---

# Quellen

<ul class="source-list">
  <li>
    <strong>Pi, Z., Du, K., Chen, X., Zheng, Z., &amp; Wang, C. (2025):</strong> <em>Laser cladding remanufacturing of propeller ZCuAl8Mn13Fe3Ni2 alloy.</em> Scientific Reports.<br />
    <a href="https://www.nature.com/articles/s41598-025-96674-4">https://www.nature.com/articles/s41598-025-96674-4</a>
  </li>
  <li>
    <strong>Iatan, G. C., Cuculea, D. C., Ardelean, G., Stanciu, E. M., &amp; Pascu, A. (2025):</strong> <em>Optimization of Pulsed Laser Cladding for Reconditioning of Ni–Al–Bronze (NAB) Marine Propeller.</em> Materials, 18(18), 4301.<br />
    <a href="https://www.mdpi.com/1996-1944/18/18/4301">https://www.mdpi.com/1996-1944/18/18/4301</a>
  </li>
  <li>
    <strong>Chalmers Open Digital Repository (ODR):</strong> Forschungsdokument zum Themenfeld Laser Cladding / Marine Propellers.<br />
    <a href="https://odr.chalmers.se/server/api/core/bitstreams/41ceb97e-3933-4e3a-8277-f0de2453f3ed/content">https://odr.chalmers.se/server/api/core/bitstreams/41ceb97e-3933-4e3a-8277-f0de2453f3ed/content</a>
  </li>
  <li>
    <strong>Navalis Group:</strong> <em>Laser Cladding – Maritime Surface Restoration &amp; Ship Repair Services.</em><br />
    <a href="https://www.navalis.eu.com/services/laser-cladding">https://www.navalis.eu.com/services/laser-cladding</a>
  </li>
  <li>
    <strong>Grundlagen (NAB &amp; Kavitation):</strong> Basumatary &amp; Wood (2017), <em>Wear</em> 376–377 (<a href="https://doi.org/10.1016/j.wear.2017.01.047">DOI: 10.1016/j.wear.2017.01.047</a>) · IACS UR W24 (<a href="https://iacs.org.uk/resolutions/unified-requirements/ur-w/">iacs.org.uk</a>) · DKI Informationsdruck i006 · Hemmann et al. (2008), <em>Kupfer</em> 10/2008
  </li>
</ul>

<!--
- Übersicht der verwendeten und direkt aufrufbaren Quellen für Rückfragen.
-->
