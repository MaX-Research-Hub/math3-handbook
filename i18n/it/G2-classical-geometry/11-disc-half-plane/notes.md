---
title: Note
source: content/G2-classical-geometry/11-disc-half-plane/notes.md
source_hash: "a8a8d68b"
translator: agent
reviewed_by: ""
---

## Storia

L'inversione rispetto a una circonferenza fu usata da diversi geometri nella prima metà del XIX secolo. August Möbius ne fece nel 1855 il fondamento di una geometria. La sua geometria delle «affinità circolari» studia le applicazioni che mandano circonferenze in circonferenze, che sono le applicazioni del gruppo delle inversioni, e il birapporto che queste conservano [@mobius1855].

Eugenio Beltrami diede il primo modello della geometria di Lobačevskij nel 1868 [@beltrami1868]. Egli dimostrò che vale sulle superfici di curvatura negativa costante e la disegnò in un disco in cui le rette sono corde, il modello dell'@exr:pdh-beltrami. Felix Klein trovò lo stesso disco a partire da una conica nella geometria proiettiva nel 1871 [@klein1871]. Henri Poincaré incontrò il disco e il semipiano nel 1882, nel suo studio dei gruppi di applicazioni $z \mapsto (az + b)/(cz + d)$ che agiscono in modo discontinuo, che chiamò gruppi fuchsiani [@poincare1882]. Vide che queste applicazioni sono le isometrie di un piano iperbolico disegnato con angoli veri, e dimostrò il teorema sui poligoni che citiamo nel @thm:pdh-tilings.

Harold Coxeter disegnò le tassellazioni del disco e Maurits Escher ricavò da un disegno di questo tipo le sue quattro xilografie *Circle Limit*. Coxeter dimostrò nel 1979 che gli archi bianchi di *Circle Limit III* sono curve equidistanti, non rette, e calcolò il loro angolo con il bordo [@coxeter1979].

## Dove porta questo capitolo

Il Capitolo 12 costruisce il modello di Klein, in cui le rette sono corde, e colloca le tre geometrie del piano nel programma di Klein. N5 studia le applicazioni di Möbius come biiezioni olomorfe della sfera di Riemann, dimostra il lemma di Schwarz-Pick per la distanza della @prop:pdh-distance-disc e usa il gruppo modulare della Sezione 11.6. G3 trova il semipiano come superficie con la metrica $(dx^2 + dy^2)/y^2$ di curvatura costante $-1$, e G25 studia i gruppi di isometrie che agiscono in modo discontinuo e le superfici che ne nascono.

## Altri libri

Needham (2023) tratta l'inversione, le applicazioni di Möbius e i due modelli con molte figure, nei Capitoli 3 e 6 [@needham2023]. Stillwell (2005) costruisce il semipiano a partire dalle riflessioni rispetto alle sue rette, come facciamo noi [@stillwell2005]. Cannon, Floyd, Kenyon e Parry (1997) danno le applicazioni tra cinque modelli con le loro formule [@cannon1997]. Ratcliffe (2019) dimostra il teorema di Poincaré sui poligoni in qualsiasi dimensione [@ratcliffe2019].

Mathlib ha l'inversione rispetto a una sfera come `EuclideanGeometry.inversion`, con `EuclideanGeometry.inversion_inversion` e `EuclideanGeometry.inversion_of_mem_sphere`. Ha il semipiano superiore come `UpperHalfPlane` con la sua distanza, `UpperHalfPlane.cosh_dist`, l'azione di $\mathrm{SL}_2(\mathbb{R})$ per isometrie, e il dominio fondamentale del gruppo modulare come `ModularGroup.fd`. Non ha ancora un modello a disco né una formula per l'area [@mathlib2026].
