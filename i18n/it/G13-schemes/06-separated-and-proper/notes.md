---
title: Note
source: content/G13-schemes/06-separated-and-proper/notes.md
source_hash: "e0a140c4"
translator: agent
reviewed_by: ""
---

## Storia

Zariski diede un insieme di tutte le valutazioni di un campo delle funzioni algebriche una topologia e dimostrò che questo spazio è quasicompatto [@zariski1944]. Weil costruì le varietà incollando pezzi affini [@weil1946]. Una tale varietà non deve necessariamente trovarsi in uno spazio proiettivo. Nagata dimostrò che ciascuna di esse è una parte aperta di una completa [@nagata1962b].

Grothendieck parlò di morfismi e non solo di varietà. Definì i morfismi separati con la diagonale nella prima parte degli *Éléments* [@grothendieck1960, Capitolo I, Definizione 5.4.1]. La definizione di morfismi propri e i due criteri si trovano nella seconda parte [@grothendieck1961a, Definizione 5.4.1 e Sezioni 7.2 e 7.3]. In quella sezione il Corollario 7.3.10 è un criterio per gli schemi integri. Richiede che un anello di valutazione del campo delle funzioni di $X$ domini un anello locale di $X$ se domina uno della base. L'Osservazione 7.3.12 dice che la geometria algebrica classica prende questa come definizione di morfismo proprio.

## Dove porta

Il Capitolo 7 costruisce schemi proiettivi su una base e tutti essi sono propri. Il Capitolo 9 usa le costanti della @prop:vlc-constants e i grafi chiusi della @prop:vlc-graph. Per il @thm:vlc-extend una curva normale propria su $k$ è determinata dal suo campo delle funzioni (@exr:vlc-curves-isomorphic). Gli anelli di valutazione e il teorema sulla dominanza sono nel Capitolo 10 di A7. Il lato topologico è nella Sezione 5.6 di G1. Le varietà di questo capitolo sono nelle Sezioni 3.5, 12.4 e 12.5 di G7.

In Mathlib [@mathlib2026] le proprietà sono `AlgebraicGeometry.IsSeparated`, `UniversallyClosed` e `IsProper`. Un diagramma valutativo è un `ValuativeCommSq`, e `ValuativeCriterion` afferma che ogni diagramma ammette esattamente un sollevamento. I due teoremi sono `IsSeparated.eq_valuativeCriterion` e `IsProper.eq_valuativeCriterion`. La @prop:vlc-agree è `ext_of_isDominant_of_isSeparated`. Il @lem:vlc-spread è un caso di `spread_out_of_isGermInjective'`, e l'@exr:vlc-quasi-finite è un caso di `IsFinite.iff_isProper_and_locallyQuasiFinite`. Non abbiamo trovato il @thm:vlc-extend nella libreria.

## Altri libri

Hartshorne dimostra entrambi i criteri per gli schemi noetheriani nel Capitolo II, Sezione 4 [@hartshorne1977]. Vakil parte dalla diagonale nel Capitolo 11, e i criteri arrivano più avanti, nel Capitolo 13 [@vakil2025]. Görtz e Wedhorn trattano i morfismi separati nel Capitolo 9, i propri nel Capitolo 12 e i criteri nel Capitolo 15 [@gortzwedhorn2010]. Il Stacks project dimostra i criteri per i morfismi quasiseparati e quasicompatti [@stacksproject2026].
