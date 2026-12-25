---
title: Note
source: content/G2-classical-geometry/03-space-isometries/notes.md
source_hash: "03b8baa3"
translator: agent
reviewed_by: ""
---

## Storia

I cinque solidi regolari sono anteriori a Euclide. Platone li associò ai quattro elementi e al cosmo nel *Timeo*, e per questo portano il suo nome. Il libro XIII degli *Elementi* costruisce i cinque solidi in una sfera e dimostra che non ce ne sono altri, con il ragionamento sugli angoli della @sec:isp-platonic [@heath1908]. Eulero dimostrò nel 1776 che ogni moto di una sfera attorno al proprio centro è una rotazione attorno a un diametro [@euler1776]. Olinde Rodrigues trovò nel 1840 la formula per una rotazione a partire dal suo asse e dal suo angolo, e la regola per la composizione di due rotazioni [@rodrigues1840]. Michel Chasles aveva mostrato nel 1830 che ogni moto di un corpo rigido è un moto elicoidale [@chasles1830].

Ludwig Schläfli introdusse i suoi simboli intorno al 1852 in uno studio delle figure regolari in tutte le dimensioni, pubblicato nel 1901 dopo la sua morte [@schlafli1901]. Felix Klein elencò i gruppi finiti di rotazioni nelle sue lezioni sull'icosaedro del 1884 [@klein1884]. Usò il gruppo icosaedrico $A_5$ per studiare l'equazione generale di grado cinque. L'equazione dei poli della @prop:isp-pole-counting è la dimostrazione moderna usuale della sua lista.

## Dove porta questo capitolo

Il Capitolo 4 sostituisce i gruppi finiti con i gruppi discreti del piano con traslazioni in due direzioni, i gruppi cristallografici piani. La sua restrizione cristallografica ammette solo rotazioni di ordine $1$, $2$, $3$, $4$ e $6$, e nello spazio vale lo stesso per le $32$ classi cristalline. Il Capitolo 7 studia la sfera, dove gli elementi di $O(3)$ sono le isometrie e si dimostra la formula di Eulero. Il teorema delle quattro riflessioni è il caso dello spazio del teorema secondo cui ogni isometria dello spazio di dimensione $n$ è un prodotto di al massimo $n + 1$ riflessioni. In un corso sui gruppi di Lie, $SO(3)$ è il primo esempio, e il suo rivestimento doppio è il gruppo dei quaternioni unitari.

## Altri libri

[@coxeter1973] è il classico sui poliedri regolari e i loro gruppi, con i simboli di Schläfli in tutte le dimensioni. [@armstrong1988] tratta i gruppi di rotazione dei solidi e i sottogruppi finiti di $SO(3)$, come nella @sec:isp-finite-subgroups. [@weyl1952] colloca i gruppi finiti di rotazioni nell'arte, nella natura e nei cristalli. In Mathlib [@mathlib2026] i gruppi ortogonali sono `Matrix.orthogonalGroup` e `Matrix.specialOrthogonalGroup`, un'isometria lineare di uno spazio euclideo è `LinearIsometryEquiv`, e i gruppi alternati sono `alternatingGroup`. Il prodotto vettoriale è `crossProduct`.
