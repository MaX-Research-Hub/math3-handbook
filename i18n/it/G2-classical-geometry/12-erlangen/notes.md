---
title: Note
source: content/G2-classical-geometry/12-erlangen/notes.md
source_hash: "3139e021"
translator: agent
reviewed_by: ""
---

## Storia

Arthur Cayley definì la distanza di due punti attraverso il loro birapporto rispetto a una conica fissa, l'assoluto, nella sua sesta memoria sulle forme del 1859 [@cayley1859]. Scrisse che «la geometria metrica è una parte della geometria descrittiva», e ottenne in questo modo la metrica ellittica e quella euclidea. Felix Klein vide nel 1871 che una conica reale come assoluto dà la geometria di Lobačevskij e Bolyai, e così costruì il modello della @def:erl-klein-model [@klein1871].

Nel 1872 Klein, allora ventitreenne, scrisse un programma per la sua ammissione alla facoltà di Erlangen [@klein1872]. Il programma classifica le geometrie del tempo secondo i loro gruppi. Tra questi gruppi ci sono il gruppo principale dei moti e delle similitudini, i gruppi affine e proiettivo, il gruppo delle inversioni e i gruppi di trasformazioni di contatto del suo lavoro con Sophus Lie. Mellen Haskell lo tradusse in inglese nel 1893. Thomas Hawkins mostrò che il programma fu poco letto nei suoi primi vent'anni, e che l'uso dei gruppi in geometria deve a Lie e a Poincaré tanto quanto a Klein [@hawkins1984].

Élie Cartan dimostrò che ogni applicazione ortogonale è un prodotto di riflessioni nelle sue lezioni sugli spinori [@cartan1938]. Jean Dieudonné dimostrò il limite $n$ per le forme su ogni campo di caratteristica diversa da $2$ [@dieudonne1948]. Emil Artin dà una dimostrazione per ogni campo di caratteristica diversa da $2$ nel Capitolo III del suo libro [@artin1957]. William Thurston elencò le otto geometrie di dimensione tre nel 1982, e la lista portò il programma di Klein nella topologia [@thurston1982].

## Dove porta questo capitolo

Il Capitolo 11 dà al piano iperbolico altri due modelli, il disco di Poincaré e il semipiano superiore, con il gruppo $\mathrm{PSL}_2(\mathbb{R})$ che agisce per applicazioni di Möbius. Nel linguaggio di Klein i quattro modelli sono una sola geometria: i gruppi agiscono nello stesso modo. G3 sostituisce il gruppo transitivo con la curvatura, e gli spazi di questo capitolo diventano le superfici di curvatura costante $1$, $0$ e $-1$. I gruppi $\mathrm{O}(B)$ e le loro riflessioni tornano con i sistemi di radici e i gruppi di Coxeter, dove un gruppo finito generato da riflessioni si legge dagli angoli dei suoi specchi.

## Altri libri

Stillwell (2005) tratta il piano, la sfera e il piano iperbolico attraverso i loro gruppi di isometrie, nello spirito di questo capitolo [@stillwell2005]. Berger (1987) apre con le azioni di gruppo e tratta ogni geometria insieme al suo gruppo, nello spirito di Klein [@berger1987]. Ratcliffe (2019) tratta gli spazi euclideo, sferico e iperbolico di ogni dimensione fianco a fianco nei Capitoli da 1 a 3, con i loro gruppi di isometrie [@ratcliffe2019]. Cannon, Floyd, Kenyon e Parry (1997) danno il modello di Klein con le applicazioni verso gli altri modelli [@cannon1997].

Mathlib dimostra il teorema di Cartan e Dieudonné per uno spazio reale $F$ con prodotto interno, di dimensione finita, come `LinearIsometryEquiv.reflections_generate_dim`: ogni isometria lineare è un prodotto di al massimo $\dim F$ riflessioni. Ha la biiezione del @thm:erl-homogeneous come `MulAction.orbitEquivQuotientStabilizer`, e le riflessioni rispetto a un vettore come `Module.reflection`. Non ha ancora né il modello di Klein né la distanza di Cayley-Klein [@mathlib2026].
