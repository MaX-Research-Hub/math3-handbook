---
title: Note
source: content/N7-functional-analysis/12-schwartz-distributions/notes.md
source_hash: "391b0e05"
translator: agent
reviewed_by: ""
---

## Storia

La tesi di Fréchet del 1906 definì una distanza su un insieme astratto tramite le sue proprietà, con spazi di funzioni tra i primi esempi [@frechet1906]. Il libro di Banach del 1932 studiò gli spazi vettoriali metrici completi con il nome di spazi di tipo (F), oltre a quelli normati [@banach1932].

Schwartz costruì la teoria delle distribuzioni nei suoi due volumi del 1950 e 1951 [@schwartz1950]. Diede allo spazio delle funzioni test la sua topologia, definì la derivata tramite l'@eq:lcvx-derivative e dimostrò il teorema di struttura locale dell'@exr:lcvx-schwartz1950. Malgrange ed Ehrenpreis dimostrarono, in modo indipendente, che ogni operatore a coefficienti costanti ha una soluzione fondamentale [@malgrange1956; @ehrenpreis1954].

## Dove porta

Il Capitolo 7 di N8 dimostra la formula di somma di Poisson, che sta alla base dell'@eq:lcvx-comb. Il Capitolo 8 di N8 sostituisce le funzioni test con lo spazio di Schwartz delle funzioni a decrescenza rapida, il cui duale è lo spazio delle distribuzioni temperate, e gli estende la trasformata di Fourier. N9, *Equazioni alle derivate parziali*, e N11, *Equazioni ellittiche*, si basano sulle soluzioni fondamentali e sugli spazi di Sobolev di N8.

## Altri libri

Mathlib contiene le seminorme come `Seminorm`, con `map_add_le_add`, le famiglie di seminorme come `SeminormFamily` e la topologia di una famiglia come `WithSeminorms` [@mathlib2026]. Gli spazi localmente convessi sono `LocallyConvexSpace`. Mathlib non ha una classe per gli spazi di Fréchet. Le funzioni a campana della Sezione 12.4 sono `ContDiffBump`. Le funzioni test sono `TestFunction`, con la derivata `TestFunction.fderivCLM`. Le distribuzioni sono `Distribution`, con `Distribution.ofFun` per una funzione, `Distribution.delta` e la derivata `Distribution.lineDerivCLM`. Lo spazio di Schwartz e le distribuzioni temperate di N8 sono `SchwartzMap` e `TemperedDistribution`. Gli spazi di Montel sono `MontelSpace`. Gli spazi botte (in inglese *barrelled*), cioè gli spazi localmente convessi nei quali vale una forma del teorema di Banach-Steinhaus, sono `BarrelledSpace`, e ogni spazio di Fréchet lo è.
