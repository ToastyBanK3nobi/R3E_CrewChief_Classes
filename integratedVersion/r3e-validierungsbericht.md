# RaceRoom / CrewChief Validierungsbericht

Stand: 22.12.2026. Vergleich: ursprüngliche r3e-data.json gegen neue r3e-data(1).json. Die formatierte r3e-data(2).json ist inhaltlich identisch mit der neuen Quelldatei.

## Ergebnis

105 Klassen und 64 Performance Indexe vollständig anhand der aktuellen Rohdaten und der unabhängigen PI-Referenz abgeglichen. Alle 64 PI liegen als vollständiges ID-Array in einem bereits vorhandenen Hauptblock vor. Alle 207 CrewChief-Blöcke und ihre Nicht-R3E-Einstellungen sind erhalten. 13 Klassen sind bewusst mehreren Blöcken zugeordnet; 118 aktive Zuordnungen insgesamt.

Der Nutzer hat ausdrücklich die vollständige direkte Gruppierung je PI bei gleichzeitiger Beibehaltung der eigenständigen Zuordnungen gewählt. Welche Fahrzeugparameter CrewChief bei überlappenden IDs tatsächlich auswählt, wurde in CrewChief nicht praktisch getestet. Die Thematik der Mehrfachzuordnung ist daher keine bestätigte Laufzeitprüfung.

## Einzelprüfungen

| Prüfung | Soll | Ist | Ergebnis |
|---|---:|---:|---|
| R3E Klassen vollständig | 105 | 105 | OK |
| Performance Indexe vollständig | 64 | 64 | OK |
| Direkte PI-Hauptblöcke vollständig | 64 | 64 | OK |
| CrewChief Blöcke unverändert | 207 | 207 | OK |
| Nicht-R3E Eigenschaften unverändert | 207 | 207 | OK |
| DTM 2026 direkt GT3 | 1 | 1 | OK |
| DTM 2026 eigener Block | 1 | 1 | OK |
| PI-fremde IDs in aktiven Blöcken | 0 | 0 | OK |
| Nicht referenzierte aktive IDs | 0 | 0 | OK |
| Kommentierte R3E Blöcke | 78 | 78 | OK |
| PI SimilarPerformance Gruppen | 8 | 8 | OK |
| Erhaltene simulatorübergreifende Gruppen | 1 | 1 | OK |
| Mehrfach zugeordnete Klassen (bewusst) | 13 | 13 | OK |

## Vollständige PI-Hauptblöcke

| PI | Klassen | Hauptblock | IDs | Alle Blöcke |
|---:|---:|---|---|---|
| 0 | 1 | SAFETY_CARS | 10743 | SAFETY_CARS |
| 215 | 1 | F1 | 5824 | F1 |
| 231 | 2 | HYBRID_F1_2022 | 10050, 11485 | HYBRID_F1_2022, FRX_22_ESPORTS |
| 257 | 1 | F1_90S | 7214 | F1_90S |
| 262 | 1 | INDYCAR | 5383 | INDYCAR |
| 274 | 1 | F2 | 4597 | F2 |
| 288 | 1 | VOLKSWAGEN_ID_R | 7765 | VOLKSWAGEN_ID_R |
| 290 | 1 | LMP1 | 1714 | LMP1 |
| 293 | 1 | GROUPC | 4121 | GROUPC |
| 294 | 1 | HYPER_CAR | 13129 | HYPER_CAR |
| 295 | 1 | DPI | 12003 | DPI |
| 297 | 2 | DTM_2020 | 9101, 9205 | DTM_2020 |
| 307 | 1 | HILL_CLIMB_ICONS | 1685 | HILL_CLIMB_ICONS |
| 312 | 1 | LMP2 | 1923 | LMP2 |
| 315 | 5 | DTM_2013 | 1921, 3086, 4260, 5262, 5634 | DTM_2013, DTM_2014, DTM_2015, DTM_2016, MERCEDES_AMG_MOTORSPORT |
| 316 | 1 | F3 | 5652 | F3 |
| 321 | 1 | PRAGA_R1 | 11055 | PRAGA_R1 |
| 322 | 1 | ZONDA_R_CUP | 7110 | ZONDA_R_CUP |
| 325 | 1 | GTE | 8600 | GTE |
| 327 | 2 | DTM_2003 | 7167, 13264 | DTM_2003, DTM_2002 |
| 328 | 1 | FORD_MUSTANG_MACH_E | 10266 | FORD_MUSTANG_MACH_E |
| 329 | 1 | TRANS_AM | 1706 | TRANS_AM |
| 330 | 1 | KTM_GTX | 11990 | KTM_GTX |
| 331 | 1 | GT1 | 1687 | GT1 |
| 333 | 2 | DTM_2005 | 6794, 7168 | DTM_2005, MERCEDES_AMG_MOTORSPORT_30_YEARS_OF_DTM |
| 334 | 15 | GT3 | 1703, 2922, 3375, 4516, 7278, 7767, 10049, 10396, 10786, 10917, 11566, 12196, 12770, 13136, 13571 | GT3, DTM_2026 |
| 335 | 1 | GTO | 1713 | GTO |
| 336 | 1 | GT2 | 1704 | GT2 |
| 337 | 1 | DTM_95 | 7075 | DTM_95 |
| 338 | 1 | F4 | 4867 | F4 |
| 339 | 1 | PORSCHE_GT2RS | 8248 | PORSCHE_GT2RS |
| 340 | 1 | AUDI_TT_VLN | 5234 | AUDI_TT_VLN |
| 342 | 7 | CARRERA_CUP | 6345, 7982, 8165, 8681, 12015, 12302, 12969 | CARRERA_CUP |
| 345 | 1 | GROUP5 | 1708 | GROUP5 |
| 346 | 1 | R3E_SILHOUETTE | 1717 | R3E_SILHOUETTE |
| 347 | 5 | TC1 | 3905, 4517, 6036, 6172, 6309 | TC1, TC1_2014, RACEROOM_ESPORTS |
| 348 | 1 | TRACKDAY_A | 255 | TRACKDAY_A |
| 349 | 1 | KTM_RR | 5385 | KTM_RR |
| 353 | 1 | SHOPPING_CART | 8680 | SHOPPING_CART |
| 354 | 1 | DTM_92 | 3499 | DTM_92 |
| 355 | 1 | E_TCR | 8682 | E_TCR |
| 356 | 1 | SUPER_TOURING | 1710 | SUPER_TOURING |
| 357 | 1 | GT4 | 5825 | GT4 |
| 358 | 1 | BMW_M2_CUP | 10909 | BMW_M2_CUP |
| 359 | 1 | M1_PROCAR | 2378 | M1_PROCAR |
| 360 | 2 | CAYMAN_CLUBSPORT | 6648, 7041 | CAYMAN_CLUBSPORT, SUPER_RACER |
| 361 | 8 | TCR | 6783, 7009, 7844, 8656, 8660, 9233, 10344, 11317 | TCR, ESPORTS_WTCR_PROLOGUE, ESPORTS_WTCR |
| 362 | 1 | BMW_DRIFT_CLASS | 1711 | BMW_DRIFT_CLASS |
| 363 | 2 | AUDI_TT_CUP | 4680, 5726 | AUDI_TT_CUP |
| 364 | 1 | TC2 | 1922 | TC2 |
| 365 | 1 | GROUP4 | 7304 | GROUP4 |
| 366 | 1 | ALPINE_A110_CUP | 13397 | ALPINE_A110_CUP |
| 369 | 1 | BMW_235I | 6344 | BMW_235I |
| 376 | 1 | GROUPA | 1712 | GROUPA |
| 378 | 1 | FF | 253 | FF |
| 379 | 1 | PORSCHE_964_CUP | 7287 | PORSCHE_964_CUP |
| 383 | 1 | MAZDA_MX_5_CUP | 10977 | MAZDA_MX_5_CUP |
| 384 | 1 | CLIO_CUP | 14240 | CLIO_CUP |
| 385 | 1 | PORSCHE_944_TURBO_CUP | 11564 | PORSCHE_944_TURBO_CUP |
| 386 | 1 | CROSSLE_9S | 11844 | CROSSLE_9S |
| 407 | 1 | TRUCK | 9989 | TRUCK |
| 408 | 1 | GROUP2 | 8483 | GROUP2 |
| 410 | 1 | NXT_GEN_CUP | 13358 | NXT_GEN_CUP |
| 411 | 1 | CROSSLE_90F | 10899 | CROSSLE_90F |

## Bewusste Mehrfachzuordnungen

| PI | ID | Klasse | Blöcke |
|---:|---:|---|---|
| 231 | 11485 | FRX-22 Esports | HYBRID_F1_2022, FRX_22_ESPORTS |
| 315 | 3086 | DTM 2014 | DTM_2013, DTM_2014 |
| 315 | 4260 | DTM 2015 | DTM_2013, DTM_2015 |
| 315 | 5262 | DTM 2016 | DTM_2013, DTM_2016 |
| 315 | 5634 | Mercedes-AMG Motorsport | DTM_2013, MERCEDES_AMG_MOTORSPORT |
| 327 | 13264 | DTM 2002 | DTM_2003, DTM_2002 |
| 333 | 6794 | Mercedes-AMG Motorsport 30 Years of DTM | DTM_2005, MERCEDES_AMG_MOTORSPORT_30_YEARS_OF_DTM |
| 334 | 13571 | DTM 2026 | GT3, DTM_2026 |
| 347 | 3905 | WTCC 2014 | TC1, TC1_2014 |
| 347 | 6172 | RaceRoom Esports | TC1, RACEROOM_ESPORTS |
| 360 | 7041 | Super Racer | CAYMAN_CLUBSPORT, SUPER_RACER |
| 361 | 6783 | Esports WTCR Prologue | TCR, ESPORTS_WTCR_PROLOGUE |
| 361 | 8656 | eSports WTCR | TCR, ESPORTS_WTCR |

## Entfernte Zuordnungen

| Block | ID | Begründung |
|---|---:|---|
| GT3 | 6345 | PI 342 statt PI 334; in CARRERA_CUP übernommen |
| GT3 | 7682 | Nicht mehr in aktueller R3E-Referenz |
| GT3 | 7982 | PI 342 statt PI 334; in CARRERA_CUP übernommen |
| GT3 | 8165 | PI 342 statt PI 334; in CARRERA_CUP übernommen |
| GT3 | 8681 | PI 342 statt PI 334; in CARRERA_CUP übernommen |
| GT3 | 12015 | PI 342 statt PI 334; in CARRERA_CUP übernommen |
| GT3 | 12302 | PI 342 statt PI 334; in CARRERA_CUP übernommen |
| GT3 | 12969 | PI 342 statt PI 334; in CARRERA_CUP übernommen |
| TRANS_AM | 1707 | Nicht mehr in aktueller R3E-Referenz |
| TCR | 8077 | Nicht mehr in aktueller R3E-Referenz |
| NSU_TT | 4813 | Nicht mehr in aktueller R3E-Referenz |

## Weitere Hinweise

NSU_TT bleibt als vorhandener Block mit leerem RaceRoom-Array und PI N/A erhalten. ID 14240 (Renault Clio Cup) wurde in CLIO_CUP ergänzt. Porsche Cup Fahrzeuge mit PI 342 wurden in CARRERA_CUP vollständig zusammengefasst. Die ursprüngliche simulatorübergreifende Clio/Spec Miata/GR86-Vergleichsgruppe bleibt erhalten.

Alle Kommentare wurden gegen die ID-Arrays abgeglichen. Die Konfigurationsdatei enthält entsprechend der Originaldatei bzw. der Vorgabe Kommentare und ist daher kein striktes Standard-JSON. Die Datenstruktur wurde nach Entfernen dieser Kommentare als JSON geparst, ohne nachträgliche Toleranz für zusätzliche Kommas. Bereits im Original vorhandene doppelte Eigenschaftsnamen außerhalb der R3E-Zuordnung bleiben unverändert.
