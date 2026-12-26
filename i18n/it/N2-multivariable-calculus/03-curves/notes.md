---
title: Note
source: content/N2-multivariable-calculus/03-curves/notes.md
source_hash: "aea14ded"
translator: agent
reviewed_by: ""
---

## Storia

La lunghezza di una curva è uno dei problemi più antichi dell'analisi. Archimede racchiuse la circonferenza tra i perimetri dei poligoni regolari inscritti e circoscritti, e con i poligoni di 96 lati trovò $3\tfrac{10}{71} < \pi < 3\tfrac{1}{7}$ [@heath1897]. Per quasi duemila anni dopo di lui, nessuna curva, oltre alla circonferenza e alla retta, aveva una lunghezza nota. Molti matematici pensavano che nessuna altra curva algebrica potesse essere rettificabile, cioè avere una lunghezza uguale a quella di un segmento costruibile.

Il primo caso arrivò nel 1657, quando William Neile rettificò la curva $y^2 = x^3$, l'immagine di $(t^2, t^3)$ dell'@exr:cur-lengths-practice. Nel 1658 Christopher Wren trovò che un arco della cicloide è lungo 8 volte il raggio della ruota, come nell'@ex:cur-cycloid-length. Christiaan Huygens studiò la cicloide per il suo orologio a pendolo. Il suo libro del 1673 definì il centro di curvatura di una curva, il centro della nostra circonferenza osculatrice, e usò la curva tracciata da questi centri [@huygens1673]. Newton e Leibniz diedero poi la lunghezza come integrale, il nostro il @thm:arc-length-integral, e Newton calcolò il raggio di curvatura con le flussioni.

Il triedro della @def:frenet-frame e le sue equazioni derivano da due matematici francesi che lavorarono contemporaneamente. Jean Frédéric Frenet trovò le equazioni nella sua tesi del 1847 e le pubblicò nel 1852 [@frenet1852]. Joseph Alfred Serret le trovò indipendentemente e le pubblicò nel 1851 [@serret1851], per questo sono spesso chiamate formule di Frenet-Serret. La definizione di lunghezza tramite poligoni inscritti, per tutte le curve continue, arrivò dopo, nel XIX secolo, con le curve di lunghezza infinita dell'@ex:cur-non-rectifiable. Il teorema dei quattro vertici dell'@exr:cur-four-vertex è del 1909 [@mukhopadhyaya1909].

## Dove porta

Il Capitolo 12 integra funzioni e campi vettoriali lungo curve, usando l'elemento di lunghezza d'arco $ds = \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ di questo capitolo. Il Capitolo 14 fa per le superfici ciò che questo capitolo fa per le curve. Misura l'area con un integrale di una velocità scalare, ora la norma di un prodotto vettoriale, e il suo vettore normale svolge il ruolo di $\mathbf{N}$. La curvatura e la torsione sono l'inizio della geometria differenziale, dove la curvatura di una superficie è misurata tramite le curvature delle curve su di essa.

## Altri libri

[@docarmo1976, Capitolo 1] tratta le curve piane e nello spazio, il triedro di Frenet, il teorema fondamentale dell'@rem:cur-fundamental-theorem e il teorema dei quattro vertici. [@rudin1976, Capitolo 6] definisce le curve rettificabili tramite poligoni inscritti e dimostra il @thm:arc-length-integral. Mathlib ha la derivata di una curva a valori in un prodotto o in uno spazio normato, `HasDerivAt`, e misura la lunghezza di una curva con la sua variazione, `eVariationOn` [@mathlib2026].
