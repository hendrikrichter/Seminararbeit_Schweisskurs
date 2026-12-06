# Fakten-Dossier und 12-Minuten-Gliederung

## Rahmenbedingungen

- **Thema:** Kavitationsbeständige Instandsetzung von Schiffspropellern aus Nickel-Aluminium-Bronze (NAB) mittels Laserauftragschweißen
- **Zielgruppe:** Masterkurs Schweißtechnik, KIT Karlsruhe
- **Vortragsformat:** PowerPoint im Online-Format, Einzelvortrag, 12:00 min reine Redezeit (Fragerunde im Anschluss extra)
- **Sprache:** Deutsch
- **Inhaltlicher Fokus:** Breiter, gut verständlicher Überblick als Einstieg in das Thema (inklusive Fehlerbeschreibung, Nachhaltigkeitsnutzen, Einordnung der 4 Laservarianten, Vergleich zu Alternativverfahren sowie Zulassung und offene Herausforderungen)
- **Geschärfte Kernbotschaft (1 Satz):** Laserauftragschweißen ermöglicht eine nachhaltige, schmelzmetallurgisch angebundene Instandsetzung kavitationsgeschädigter NAB-Schiffspropeller – vorausgesetzt Werkstoffwahl, Wärmenachbehandlung und Klassenzulassung greifen zusammen.
- **Primärquelle:** [Schweißen.md](file:///C:/Users/hendr/Documents/04_Notizen/Notizen_Hendrik/02_Studium/Schweißen.md) (ergänzt durch gezielte Webrecherche zu Nachhaltigkeits-, LCA- und Dimensionseckdaten, jeweils explizit gekennzeichnet)

---

## Teil 1: Fakten-Dossier

### 1.1 Wichtigste Kernaussagen

1. **Überadditiver Schädigungsmechanismus (Kavitation + Korrosion):** Auf Schiffspropellerblättern wirkt kein rein mechanischer Verschleiß, sondern eine stark überadditive Kavitations-Erosions-Korrosions-Synergie. Der Synergieanteil verursacht über die Hälfte des Gesamtmassenverlusts (56 % bei Guss-NAB, 52 % bei WAAM-NAB), wobei korrosionsverstärkte Kavitationserosion dominiert.
2. **Hoher ökologischer und wirtschaftlicher Hebel durch Instandsetzung:** Großpropeller aus NAB wiegen bis zu 160 t und messen über 11 m im Durchmesser (Web-Ergänzung: MMG). Eine lokale additive Instandsetzung reduziert die Herstellungs-Treibhausgasemissionen deutlich gegenüber einem Neuguss (Web-Ergänzung: SINTEF-LCA nennt maximal 62 % THG-Emissionen selbst bei zwei DED-Reparaturen) und verhindert zugleich 2–8 % Kraftstoffmehrverbrauch durch raue, geschädigte Blätter (Web-Ergänzung).
3. **Werkstoffspezifische Prozessherausforderungen bei NAB:** Guss-NAB (`CuAl10Fe5Ni5`, IACS `CU3`) verbindet hohe Meerwasserbeständigkeit mit hoher Wärmeleitfähigkeit (42 W/(m·K)), starker Nahinfrarot-Laserreflexion und ausgeprägter Al-Sauerstoffaffinität (Gefahr von Al₂O₃-Oxideinschlüssen und Poren).
4. **Gefügegewinn vs. metallurgischer Zielkonflikt:** Laserbasierte Prozesse erzeugen sehr schmale Wärmeeinflusszonen (~100 µm) und ausgeprägte Kornfeinung (5–10 µm statt 200–400 µm im Guss) sowie eine Streckgrenzensteigerung um >60–100 %. Ohne abgestimmte Streckenenergie oder Wärmenachbehandlung (PWHT) können jedoch β'-Martensit und reaktive κ-Phasen die Duktilität mindern (<−30 %) und den Korrosionsstrom im As-clad-Zustand sogar erhöhen (+18,68 % bei artgleicher MAB-Schicht).
5. **Vier Laserstrategien und Schutzmechanismen:** Neben klassischem cw-LMD (Volumenaufbau) adressieren Gepulstes Laserauftragschweißen (geringer Verzug an dünnen Spitzen), EHLA (geringe Aufmischung, hohe Flächenrate) und Laserdispergieren (LMI mit NbC, +ca. 69 % Kavitationsbeständigkeit) unterschiedliche Reparaturanforderungen. Härte allein genügt nicht – entscheidend ist das Zusammenspiel aus Zähigkeit, Passivfilm und Ausbruchfestigkeit (spröde Hartphasen wie WC oder überdosiertes TiC neigen zu Chipping).
6. **Zulassung und Forschungslücken als aktueller Engpass:** Die maßgebliche Vorschrift IACS UR W24 ist historisch auf Lichtbogenverfahren ausgelegt und schließt Schweißen in der hochbelasteten Blattwurzel-Zone A ohne Sondergenehmigung und Spannungsarmglühen aus. Zudem fehlen bislang Laser-NAB-ZTU-Diagramme, Meerwasser-Wöhlerlinien im sehr hohen Schwingspielbereich sowie Untersuchungen zur galvanischen Randzonenkorrosion bei partiell artfremden Schichten.

---

### 1.2 Exakte Zahlen und Kennwerte

#### A. Werkstoff NAB und Schadensmechanismus (aus `Schweißen.md`)

| Parameter / Merkmal | Exakter Wert / Befund | Quelle |
| :--- | :--- | :--- |
| Typische Gusslegierung | `CuAl10Fe5Ni5` (Cu – 9–10 Al – 4–5 Ni – 4–5 Fe – 1–2 Mn) | `Schweißen.md` / DKI i006 |
| IACS-Werkstoffklasse und Festigkeit | Klasse `CU3`, Mindestzugfestigkeit `590 MPa` | IACS UR W24 |
| Wärmeleitfähigkeit (NAB typisch) | `42 W/(m·K)` | `Schweißen.md` |
| Freies Korrosionspotenzial (Meerwasser) | `−0,25 V` gegen SCE | DKI i006 / CDA |
| Typische Meerwasser-Abtragsrate | `0,05–0,075 mm/Jahr` | DKI i006 / CDA |
| Gefügephasen Guss-NAB | Duktile kfz-α-Matrix, κI/κII/κIV (Fe-reich), κIII (Ni-reich), Rest-β'-Martensit | `Schweißen.md` / Orzolek et al. (2022) |
| Synergieanteil am Massenverlust | `56 %` (Guss-NAB), `52 %` (WAAM-NAB) | `Schweißen.md` / Basumatary & Wood (2017) |
| Mikroriss-Initiierung an α/κ-Grenzen | Risslängen `5–10 µm` unter Dampfblasen-Druckstößen | `Schweißen.md` / Basumatary & Wood (2017) |

#### B. Dimensionen, Nachhaltigkeit und Betriebseffizienz *(Web-Ergänzung – Primärdetails vor Zitation gegenprüfen)*

| Parameter / Merkmal | Exakter Wert / Befund | Quelle |
| :--- | :--- | :--- |
| Fertiggewicht großer NAB-Propeller | Bis `160 t` (Schwerpunkt Großpropeller `> 80 t`) | Web-Ergänzung: MMG Mecklenburger Metallguß |
| Durchmesser großer Propeller | Bis über `11 m` (bis `11,6 m`) | Web-Ergänzung: MMG Mecklenburger Metallguß |
| Treibhausgase DED-Reparatur vs. Neuguss | Selbst `2` DED-Reparaturen verursachen max. `62 %` der THG-Emissionen eines Neugusses (abhängig vom lokalen Strommix und Transport) | Web-Ergänzung: SINTEF-LCA-Studie |
| Kraftstoff-Mehrverbrauch durch Kavitation | Typisch `2–8 %` Effizienzverlust durch Rauheit und Profilabtrag | Web-Ergänzung: Marine-Wartungs-/Effizienzberichte |
| Anteil der Betriebsphase an Gesamt-LCA | `> 90 %` der Lebenszyklusemissionen | Web-Ergänzung: LCA-Literatur Schiffsantriebe |

#### C. Laserprozesse, Gefüge und Leistungsvergleich der Schichtsysteme (aus `Schweißen.md`)

| Verfahren / Schichtsystem | Prozess- / Gefügekennwerte | Härte / Mechanik / Kavitation & Korrosion | Quelle |
| :--- | :--- | :--- | :--- |
| Lasercladding allgemein (vs. Guss-NAB) | WEZ ca. `100 µm`, Korngröße `5–10 µm` (statt `200–400 µm` im Guss) | Streckgrenze `> +60 bis +100 %`, Duktilität z. T. `< −30 %` | `Schweißen.md` / Pi et al. (2025) |
| Artgleich NAB (variierte Streckenenergie) | Bildung von `9R-Martensit` bei niedrigem Wärmeeintrag | Kavitations- und Korrosionsbeständigkeit um bis zu `1 Größenordnung` verbessert, geringere Duktilität | Hyatt, Magee & Betancourt (1998) |
| Artgleich MAB (`ZCuAl8Mn13Fe3Ni2`, As-clad) | `1600 W`, `6 mm/s`, ohne PWHT | Härte `+14,88 %` (`278 HB`), aber **Korrosionsstrom `+18,68 %`** (`3,73 × 10⁻² mA/cm²`) | Pi et al. (2025) |
| DED-NAB + Wärmenachbehandlung | U. a. Abschrecken bei `900 °C` (Anlassen oft `500–675 °C`) | Reduziert κ-Phasen, dämmt mikrogalvanische Korrosionsrissbildung stark ein | Xu et al. (2023, 2024) |
| Gepulstes LC (`Cu38Ni` auf NAB) | `10,8 J`, `3 ms`, `42 Hz`, `165 °C` Vorwärmung, bis `48 %` Aufmischung | Rissfrei, `263–304 HV0,2`, bis `7×` bessere Korrosionsbeständigkeit (`0,10–0,16 mm/Jahr`), Kavitationstest ausstehend | Iatan et al. (2025) |
| EHLA + Laserumschmelzen (Perspektive) | Aufschmelzen im Strahl oberhalb Schmelzbad, geringe Aufmischung | Perspektivisch laut Fraunhofer ILT `500 µm` Schichten bei einigen `m²/h` | `J. Manuf. Process.` (2023) / Fraunhofer ILT |
| Laserdispergieren (LMI) mit `NbC` auf NAB | `12-kW`-Scheibenlaser (`TruDisk 12002`), `3 mm` Spot, `500 mm/min`, bis `40 % NbC` (vs. `25 % SFTC`) | Homogene, rissfreie MMC-Schicht, **`+ca. 69 %`** Kavitationserosionsbeständigkeit vs. unbehandeltem NAB | Ramoliya, Bohlen & Seefeld (2023, 2025, BIAS Bremen) |
| Artfremd: `Hastelloy C276` auf NAB | Preplaced Powder (`2600–3000 W`, `11–14 mm/s`) | `352,0 HV0,1` (`+121,4 %` vs. Substrat), `−91,3 %` Korrosionsstromdichte, `10×` Polarisationswiderstand, 12 h Kavitation in `3,5 Gew.-% NaCl` | *Adv. Eng. Mater.* (Okt. 2026) |
| Manuelles Poren-Reparaturschweißen (`CuAl10Fe5Ni5-C-GS`) | Gepulster Nd:YAG (`TruPulse 156`, bis `10 kW` Spitze), `12-A-Multi` / `QuCu80` | 3-Schritt-Ablauf: Pore defokussiert öffnen, ohne Zusatz glätten, mit Draht auffüllen | Hemmann (MMG), Winkel & Jasnau (SLV M-V, 2008) |
| Benchmarks (Alternativen) | LSM (`720 µm` Schicht): `−25 %` Korrosionsrate nach 30 d. Friction Surfacing: Inkubationszeit `2×`, Abtragsrate `0,5×` | Cold Spray / HVOF ohne Substrataufschmelzung (keine schmelzmetallurgische Bindung), WAAM hohe Aufbaurate mit gröberem Gefüge | Song et al. (2022), EPFL, Moilanen |

#### D. Normen, Toleranzen und Prüfstandards (aus `Schweißen.md`)

| Regelwerk / Norm | Relevante Kennwerte / Vorgaben |
| :--- | :--- |
| **IACS UR W24** (Rev. 5 / Corr. 1, 2024) | Blattzonen **A** (Blattwurzel, hochbelastet: Schweißen verboten ohne Sondergenehmigung + Spannungsarmglühen mit Abkühlung `≤ 50 °C/h` bis `200 °C`), **B** (mittel), **C** (Spitzen). Empfiehlt E-Hand/MSG, Laser erfordert gesonderte Verfahrenszulassung. ZfP via Eindringprüfung (ISO 3452-1). |
| **ISO 484-1/-2:2015** | 4 Genauigkeitsklassen (`S`, `I`, `II`, `III`): mittlere Steigung `±0,5 %` (`S`) bis `±3,0 %` (`III`), Radius `±0,2 %` (`S`) bis `±0,5 %` (`III`), Blattdicke `−1 %` bis `+2 %` (`S`). |
| **DIN EN ISO 15614-7:2020-03** | Auftragschweißen-WPQR: ZfP, Makroschliff, Härte (`HV5`/`HV10`), Seitenbiegeprobe, Lagenzahl-Geltungsbereich (`N` bis `N+4` Lagen). |
| **DNV-ST-B203** (mit SE-0568, CG-0197, RP-A203) | AM-Kategorien `AMC 0` bis `AMC 3` als Zertifizierungspfad für additives Laserauftragschweißen (L-DED). |
| **ASTM G32 / G134 / G40** | `G32`: Ultraschall-Kavitation (typisch `20 kHz` in dest. Wasser / `3,5 % NaCl`). `G134`: Hochdruck-Kavitationsstrahl. `G40`: Begriffe (Inkubationszeit, MDE). |

---

### 1.3 Empfohlene Abbildungen und Visualisierungen

Für das Online-PowerPoint-Format eignen sich große, gut lesbare Diagramme und kontrastreiche Fotos (wenig Text, klare Callouts):

1. **Hero-Foto Großpropeller + Kavitationsschaden (Folie 1 & Folie 2):** Foto eines NAB-Schiffspropellers mit typischem Kavitations-Lochfraß / Kantenabtrag. *Beschaffung:* Presse-/Fachbild anfragen (z. B. MMG Waren, Wikimedia Commons mit CC-Lizenz) oder aus einer Open-Access-Publikation (z. B. MDPI *Materials*, Iatan et al. 2025).
2. **Schema Kavitations-Erosions-Korrosions-Synergie an α/κ-Grenzen (Folie 2):** Eigene Vektor- oder PowerPoint-Grafik: Kollabierende Dampfblase (Mikrojet) + selektive Korrosion an α/κ-Phasengrenze + 5–10-µm-Mikrorissausbreitung sowie Balken „>50 % Synergieanteil (56 % Guss / 52 % WAAM)“. *Beschaffung:* Selbst in PowerPoint zeichnen (basierend auf Basumatary & Wood 2017).
3. **Nachhaltigkeits-Vergleichsgrafik Neuguss vs. Reparatur (Folie 3):** Einfaches Balken- oder Flussdiagramm (Neuguss 100 % vs. ≤62 % THG bei 2× DED-Reparatur, dazu KPI-Kacheln „bis 160 t“ und „2–8 % Kraftstoffmehrverbrauch“). *Beschaffung:* Selbst in PowerPoint erstellen.
4. **Prozessskizze Laserauftragschweißen & 3-Schritt-Vorbereitung (Folie 5):** Schematische Darstellung Laserstrahl + koaxiale Pulverzufuhr + Schutzgas + schmale WEZ (~100 µm) plus Mini-Abfolge der 3 Schritte nach Hemmann et al. (2008). *Beschaffung:* Selbst zeichnen, optional ergänzt durch einen Querschliff/Makroschliff aus einer Open-Access-Studie (MDPI *Materials* / PMC).
5. **2×2-Prinzipskizzen der 4 Laservarianten (Folie 6):** Vier minimalistische Piktogramme für cw-LMD, Pulsed LC (Pulszug), EHLA (Pulver schmilzt über dem Schmelzbad) und LMI (NbC-Partikel-Injektion in die Schmelze). *Beschaffung:* Selbst in PowerPoint zeichnen.
6. **Zielkonflikt-Diagramm Härte vs. Korrosionsänderung (Folie 7):** Kompaktes Streu- oder Balkendiagramm mit 4 Datenpunkten (`Guss-NAB Basis`, `MAB As-clad +18,68 % Korrosionsstrom`, `Cu38Ni Pulsed 7× Korrosionsschutz`, `Hastelloy C276 352 HV0,1 / −91,3 % Korrosionsstrom` sowie `LMI NbC +69 % Kavitationsschutz`). *Beschaffung:* Selbst als PowerPoint-Diagramm auf Basis der Zahlen aus `Schweißen.md` bauen.
7. **Blattzonen-Diagramm nach IACS UR W24 (Folie 9):** Propellerblatt-Silhouette mit farblich markierten Zonen **A** (Blattwurzel – rot/gesperrt), **B** (Mitte – gelb) und **C** (Spitzen/Kanten – grün). *Beschaffung:* Selbst in PowerPoint zeichnen (nach IACS UR W24).

---

### 1.4 Offene Lücken und Prüfbedarf vor der Folienerstellung

#### Fachliche Forschungslücken (inhaltlich für Folie 9 relevant)
- **Fehlende ZTU-/CCT-Diagramme für Laser-NAB:** Laut Orzolek et al. (2022) existieren keine kontinuierlichen Umwandlungsdiagramme für die extremen Abkühlraten des Laserauftragschweißens. Guss-Wärmebehandlungsrezepte lassen sich nicht 1:1 übertragen.
- **Keine abgesicherten Meerwasser-Wöhlerlinien für Laser-NAB:** Während das deutsche *Bross*-Projekt für WAAM-NAB bereits belastbare Meerwasser-Ermüdungsdaten bis in den sehr hohen Schwingspielbereich liefert, fehlen diese für laserauftragsgeschweißte und laserdispergierte NAB-Reparaturnähte (auch unter Berücksichtigung von Eigenspannungen nach Zhang et al. 2025).
- **Kontaktkorrosion an partiellen Schichträndern:** Artfremde Schichten (Hastelloy C276, TaC/Co, HEAs, NiTi-FGM) wurden meist vollflächig im Labor geprüft. Bei lokalen Propellerreparaturen muss die galvanische Randzone zwischen edlerer Schicht und ungeschütztem NAB in strömendem Meerwasser noch nachgewiesen werden.
- **Übertragbarkeit ASTM G32 auf reale Hydrodynamik:** Viele Studien nutzen 20-kHz-Ultraschallkavitation (`ASTM G32`), was reale Scherströmungen am Propeller nur eingeschränkt abbildet. Bei `Cu38Ni` (Iatan et al. 2025) steht der Kavitationsversuch noch aus.

#### Redaktionelle und Quellen-Lücken (vor dem Vortrag zu schließen)
- **Vollständige Autorenangaben bei 4 Einträgen in `Schweißen.md` nachschlagen:** Für *J. Manuf. Process.* (2023, EHLA), *Adv. Eng. Mater.* (Okt. 2026, Hastelloy C276), *Ind. Lubr. Tribol.* (2026) und *Surf. Coat. Technol.* (2023, 471(5), 129910) fehlen in `Schweißen.md` die Autorennamen. Vor Aufnahme ins Folien-Quellenverzeichnis im Paper oder über DOI ergänzen.
- **Primärzitate der Web-Ergänzungen verifizieren:** Für den SINTEF-Wert „max. 62 % THG bei 2 DED-Reparaturen“ und die Spanne „2–8 % Kraftstoffmehrverbrauch“ vor der finalen PowerPoint noch die genauen Primärstudien (Autor, Jahr, Zeitschrift/Report) sowie den genauen Betrachtungsrahmen (welche Propellergröße, welches Referenzszenario) nachlesen.
- **Konkretes Praxisbeispiel / Bildmaterial beschaffen:** In `Schweißen.md` sind keine Bilddateien hinterlegt. Für den Einstieg (Folie 1, 2, 5) müssen lizenzfreie oder freigegebene Fotos von Kavitationsschäden und Querschliffen beschafft werden.
- **Keine konkreten Kosten-ROI-Zahlen für LMD vs. WIG/WAAM:** `Schweißen.md` enthält keine belastbaren Investitions-, Maschinenstunden- oder Reparaturkostenvergleiche auf Propeller-Bauteilebene (Web-Angaben nennen nur grobe Spannen für Standardreparaturen von 10.000 bis >50.000 USD). Kosten sollten auf Folie 3/8 daher qualitativ argumentiert werden (Liegezeit und Neugusskosten statt exakter Euro-Angaben).

---

## Teil 2: Nummerierte Gliederung (10 Folien, 12:00 min)

### Zeitplan-Übersicht

| Nr. | Aussage-Titel (Claim-Title) | PowerPoint-Folientyp (Online) | Redezeit | Kumuliert |
| :---: | :--- | :--- | :---: | :---: |
| 1 | Laserauftragschweißen verlängert die Lebensdauer kavitationsgeschädigter NAB-Schiffspropeller | Titelfolie (Hero-Bild + Leitfrage) | 0:30 | 0:30 |
| 2 | Kavitation und Meerwasserkorrosion zerstören Propellerblätter überadditiv | 2-Spalten-Erklärfolie (Mechanismus + Schadensbild) | 1:30 | 2:00 |
| 3 | Lokale Instandsetzung schlägt den Neuguss ökologisch und wirtschaftlich | KPI-Kacheln + Kontrastvergleich (Neuguss vs. Reparatur) | 1:15 | 3:15 |
| 4 | Nickel-Aluminium-Bronze ist ideal fürs Meer, aber anspruchsvoll für den Laser | Split-Folie (Werkstoffprofil + 3 Prozesshürden) | 1:15 | 4:30 |
| 5 | Laserauftragschweißen repariert lokal mit schmaler WEZ und feinem Gefüge | Prozessschema + 3-Schritt-Ablauf + Vorher/Nachher-Zahlen | 1:15 | 5:45 |
| 6 | Vier Laserstrategien decken vom dünnen Blattende bis zur Hartstoffschicht alles ab | 2×2-Kartengrid (LMD, Pulsed LC, EHLA, LMI) | 1:30 | 7:15 |
| 7 | Mehr Härte allein reicht nicht – entscheidend ist die Balance aus Kavitation und Korrosion | Kennzahlen-Grafik + Warn-Callout (PWHT & Chipping) | 1:30 | 8:45 |
| 8 | Laserverfahren schließen die Lücke zwischen Lichtbogen-Volumenauftrag und Kaltbeschichtung | Vergleichsmatrix (Laser vs. WIG/MSG, WAAM, Cold Spray) | 1:15 | 10:00 |
| 9 | Die größte Hürde liegt heute nicht im Laser, sondern in Zulassung und Langzeitdaten | 2-Spalten-Folie (IACS-UR-W24-Zonen + 3 Forschungslücken) | 1:15 | 11:15 |
| 10 | Nachhaltige Propellerreparatur gelingt, wenn Prozess, Wärmebehandlung und Zulassung zusammenpassen | Abschlussfolie (3 Take-aways + Überleitung Q&A) | 0:45 | 12:00 |
| **Summe** | **10 Folien (Einzelvortrag)** | **Online-PowerPoint** | **12:00** | **12:00** |

---

### Detailstruktur pro Folie

#### 1. Laserauftragschweißen verlängert die Lebensdauer kavitationsgeschädigter NAB-Schiffspropeller *(0:30 min)*
- **Folientyp:** Titelfolie mit großformatigem Propellerbild (rechts oder Hintergrund mit dunklem Verlauf), Name, Datum, Kursbezeichnung (`Masterkurs Schweißtechnik, KIT Karlsruhe`) und zentraler Leitfrage.
- **Inhalt & Sprechtext:** Kurzer Einstieg über die Dimension eines Schiffspropellers als hochbelastetes Bauteil. Benennen der Leitfrage: Wie lassen sich kavitationsgeschädigte Propeller aus Nickel-Aluminium-Bronze präzise, beständig und nachhaltig reparieren statt sie zu verschrotten?

#### 2. Kavitation und Meerwasserkorrosion zerstören Propellerblätter überadditiv *(1:30 min)*
- **Folientyp:** 2-Spalten-Erklärfolie – links Foto eines typischen Kavitationsschadens (Lochfraß, Kantenabtrag), rechts eigene Schemazeichnung zum Angriff an α/κ-Phasengrenzen mit großem Kennzahl-Badge (`> 50 % Synergieanteil`).
- **Inhalt & Sprechtext:** Erklärung der Kavitation (Unterdruck auf der Saugseite, Dampfblasenbildung, schlagartiger Kollaps mit Mikrojets). Entscheidend ist nicht reiner mechanischer Abtrag, sondern die Synergie mit Meerwasserkorrosion: `56 %` des Massenverlusts bei Guss-NAB stammen aus dieser Wechselwirkung (Basumatary & Wood 2017). Selektive Korrosion an α/κ-Phasengrenzen erzeugt `5–10 µm` Mikrorisse, aus denen ganze Gefügepartikel herausbrechen – es folgen Rauheit, Geometrieverlust und im Extremfall Kantenabriss.

#### 3. Lokale Instandsetzung schlägt den Neuguss ökologisch und wirtschaftlich *(1:15 min)*
- **Folientyp:** 3 große KPI-Kacheln oben (`bis 160 t` Propellergewicht, `≤ 62 %` THG-Emissionen bei 2× DED-Reparatur, `2–8 %` Kraftstoffmehrverbrauch bei rauen Blättern) und darunter ein klarer Zwei-Wege-Vergleich (Neuguss vs. lokale Instandsetzung).
- **Inhalt & Sprechtext:** Warum reparieren statt neu gießen? Ein Großpropeller aus `CuAl10Fe5Ni5` wiegt bis zu `160 t` bei über `11 m` Durchmesser (MMG). Neuguss bedeutet gewaltigen Energie- und Rohstoffeinsatz sowie lange Trockendock-Liegezeiten. Laut SINTEF-Ökobilanz verursachen selbst zwei DED-Reparaturen maximal `62 %` der Treibhausgase eines Neugusses (sofern lokal und mit grünem Strom gefertigt). Gleichzeitig stellt die Reparatur das hydrodynamische Profil wieder her und vermeidet `2–8 %` Mehrverbrauch in der dominierenden Betriebsphase (`> 90 %` der Lebenszyklusemissionen).

#### 4. Nickel-Aluminium-Bronze ist ideal fürs Meer, aber anspruchsvoll für den Laser *(1:15 min)*
- **Folientyp:** Split-Folie – links kompakter Werkstoff-Steckbrief zu `CuAl10Fe5Ni5` (IACS `CU3`), rechts drei nummerierte Prozesshürden-Karten mit klaren Symbolen.
- **Inhalt & Sprechtext:** Warum nutzt man überhaupt NAB? Hohe Festigkeit (`≥ 590 MPa`), gute Dämpfung und niedrige Abtragsrate im Meerwasser (`0,05–0,075 mm/Jahr`, freies Potenzial `−0,25 V` gegen SCE) durch duktile α-Matrix mit κ-Ausscheidungen. Für das Laserschweißen bringt die Legierung jedoch drei physikalische Hürden mit: hohe Wärmeleitfähigkeit (`42 W/(m·K)`), starke optische Reflexion im Nahinfrarotbereich sowie hohe Sauerstoffaffinität des Aluminiums (Gefahr von `Al₂O₃`-Oxideinschlüssen und Poren).

#### 5. Laserauftragschweißen repariert lokal mit schmaler WEZ und feinem Gefüge *(1:15 min)*
- **Folientyp:** Prozessschema (Laserstrahl + koaxiale Pulverzufuhr + schmale WEZ) links, rechts eine 3-Schritt-Box zur Praxisvorbereitung und zwei Vorher/Nachher-Vergleichsboxen.
- **Inhalt & Sprechtext:** Wirkprinzip des Laserauftragschweißens (L-DED): lokal begrenztes Schmelzbad erzeugt echte schmelzmetallurgische Anbindung bei minimalem Wärmeeintrag. Praxisdetail nach Hemmann et al. (MMG/SLV): Poren werden nicht direkt überschweißt, sondern im 3-Schritt-Verfahren geöffnet, geglättet und aufgefüllt. Messbarer Gefügevorteil gegenüber Guss bzw. Lichtbogen: WEZ nur rund `100 µm`, Korngröße `5–10 µm` statt `200–400 µm` und über `60–100 %` höhere Streckgrenze.

#### 6. Vier Laserstrategien decken vom dünnen Blattende bis zur Hartstoffschicht alles ab *(1:30 min)*
- **Folientyp:** 2×2-Kartengrid mit je einem kleinen Piktogramm, Einsatzbereich, Vorteil und typischer Kenngröße pro Karte.
- **Inhalt & Sprechtext:** Systematischer Überblick über die vier Hauptvarianten:
  1. **cw-LMD (Kontinuierlich):** Klassischer Volumenaufbau für großflächigere Erosionsmulden.
  2. **Gepulstes Laserauftragschweißen (Pulsed LC):** Millisekunden-Pulse (`10,8 J`, `3 ms`, `42 Hz` bei Iatan et al. 2025 mit `Cu38Ni`) begrenzen Wärme und Verzug an dünnwandigen Blattspitzen.
  3. **EHLA (Extremes Hochgeschwindigkeits-LMD):** Pulver schmilzt im Strahl über dem Schmelzbad – sehr geringe Aufmischung, hohe Flächenrate und feine, dichte Schutzschichten.
  4. **Laserdispergieren (LMI):** Injektion von `NbC`-Hartstoffpartikeln (bis `40 %`) in die aufgeschmolzene NAB-Randschicht statt Vollbeschichtung – `+ca. 69 %` Kavitationsbeständigkeit (BIAS Bremen).

#### 7. Mehr Härte allein reicht nicht – entscheidend ist die Balance aus Kavitation und Korrosion *(1:30 min)*
- **Folientyp:** Kompaktes Vergleichsdiagramm (4–5 repräsentative Werkstoffsysteme mit Härte und Korrosions-/Kavitationsänderung) plus hervorgehobene Merksatz-Box unten.
- **Inhalt & Sprechtext:** Der wichtigste werkstofftechnische Zielkonflikt: Schnelle Abkühlung steigert zwar die Härte, kann aber durch `β'`-Martensit und reaktive κ-Phasen die Duktilität (`< −30 %`) drücken und im artgleichen As-clad-Zustand sogar zu `+18,68 %` höherem Korrosionsstrom führen (Pi et al. 2025). Lösung 1: Artgleich + gezielte Wärmenachbehandlung (z. B. `500–675 °C` Anlassen oder `900 °C` Abschrecken, Xu et al. 2023). Lösung 2: Angepasste oder artfremde Systeme wie `Cu38Ni` (`7×` bessere Korrosionsbeständigkeit), `Hastelloy C276` (`352 HV0,1`, `−91,3 %` Korrosionsstromdichte) oder gradierte `NiTi–NAB`-Dämpfungsschichten. Warnung: Spröde Karbide (`WC`, überdosiertes `TiC`) brechen unter Mikrojets aus („Chipping“).

#### 8. Laserverfahren schließen die Lücke zwischen Lichtbogen-Volumenauftrag und Kaltbeschichtung *(1:15 min)*
- **Folientyp:** Saubere 4-Zeilen-Vergleichsmatrix mit Ampel-/Punktbewertung für Wärmeeintrag/Verzug, Aufbaurate, Anbindung und Praxiseinsatz.
- **Inhalt & Sprechtext:** Einordnung des Laserauftragschweißens im Umfeld alternativer Reparaturtechnologien:
  - **WIG / MSG:** Industriell etabliert und in Normen verankert, aber hoher Wärmeeintrag, breitere WEZ und größeres Verzugsrisiko.
  - **WAAM (DED-Arc):** Sehr hohe Abschmelzleistung für großvolumige Blattspitzen (im Projekt *Bross* bereits mit Meerwasser-Wöhlerlinien belegt), jedoch gröberes Gefüge und geringere Detailpräzision.
  - **Cold Spray / HVOF:** Kein Aufschmelzen des Substrats (minimale thermische Beeinflussung), aber rein mechanisch-adhäsive statt schmelzmetallurgischer Anbindung.
  - **Laserauftragschweißen (inkl. LMI/EHLA):** Ideal für präzise, hochbeanspruchte Funktions- und Randschichten mit schmelzmetallurgischer Anbindung. (Kurzer Ausblick: Unterwasser-Lasercladding und Laser Shock Peening als Weiterentwicklungen.)

#### 9. Die größte Hürde liegt heute nicht im Laser, sondern in Zulassung und Langzeitdaten *(1:15 min)*
- **Folientyp:** 2-Spalten-Folie – links Propellerblatt-Grafik mit den drei Zonen `A`, `B`, `C` nach IACS UR W24, rechts drei prägnante Blöcke zu den offenen Lücken.
- **Inhalt & Sprechtext:** Warum repariert man noch nicht jeden Großpropeller per Laser? Erstens das Regelwerk: **IACS UR W24** empfiehlt bislang Lichtbogenverfahren, verbietet Schweißen in der hochbelasteten Blattwurzel **Zone A** ohne Sondergenehmigung und schreibt streng kontrolliertes Spannungsarmglühen (`≤ 50 °C/h` bis `200 °C`) sowie enge Geometrietoleranzen nach **ISO 484** vor. Neue Pfade wie **DIN EN ISO 15614-7** und **DNV-ST-B203** (`AMC 0–3`) schließen diese Lücke erst schrittweise. Zweitens fehlen noch drei wissenschaftliche Bausteine: ZTU-/CCT-Diagramme für Laser-NAB, Meerwasser-Wöhlerlinien im hohen Schwingspielbereich sowie Nachweise zur Kontaktkorrosion an artfremden Schichträndern.

#### 10. Nachhaltige Propellerreparatur gelingt, wenn Prozess, Wärmebehandlung und Zulassung zusammenpassen *(0:45 min)*
- **Folientyp:** Ruhige Abschlussfolie mit 3 Take-away-Karten und einer kurzen Einladung zur Diskussion.
- **Inhalt & Sprechtext:** Zusammenfassung der Kernbotschaft in drei Punkten:
  1. **Problem & Hebel:** Kavitation plus Korrosion schädigen überadditiv – lokale Reparatur spart gegenüber Neuguss massiv Energie, Material und Kraftstoff.
  2. **Technik:** Laserauftragschweißen (`LMD`, `Pulsed LC`, `EHLA`, `LMI`) liefert schmale WEZ und hohe Beständigkeit, braucht aber abgestimmte Werkstoffe und meist eine Wärmenachbehandlung.
  3. **Ausblick:** Für den breiten Industrieeinsatz braucht es jetzt abgesicherte Ermüdungsdaten und die Integration in maritime Klassifikationsregeln.
  Überleitung ins Q&A: „Vielen Dank für eure Aufmerksamkeit – ich freue mich auf eure Fragen.“
