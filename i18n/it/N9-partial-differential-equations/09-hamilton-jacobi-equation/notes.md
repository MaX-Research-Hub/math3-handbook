---
title: Note
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/notes.md
source_hash: "95d9d943"
translator: agent
reviewed_by: ""
---

## Storia

Negli anni Settanta del Settecento Lagrange ridusse le equazioni lineari e non lineari del primo ordine a equazioni ordinarie [@lagrange1779]. Charpit trovò un metodo generale in due variabili in un articolo del 1784 che non fu pubblicato. Monge vide la geometria di coni, strisce e caratteristiche dietro le formule. Demidov racconta questa storia [@demidov1982]. L'equazione di Clairaut viene da una memoria dell'anno 1734 [@clairaut1734].

Hamilton iniziò dall'ottica. La sua memoria del 1828 descrive un sistema di raggi con una funzione le cui superfici di livello sono normali ai raggi [@hamilton1828]. Questa è l'equazione iconale (@exr:phj-hamilton1828).

La formula del minimo nasce dallo studio degli urti. Hopf risolse $u_t + uu_x = \mu u_{xx}$ nel 1950 e fece tendere $\mu$ a $0$ [@hopf1950]. Lax diede la formula per una legge di conservazione scalare con un flusso convesso nel 1957 [@lax1957], e Hopf trattò l'equazione di Hamilton-Jacobi in più variabili nel 1965 [@hopf1965]. Nel 1983 Crandall e Lions trovarono la nozione di soluzione che funziona senza convessità [@crandalllions1983].

## Dove porta

Per $n = 1$ la pendenza $w = u_x$ di una soluzione di $u_t + H(u_x) = 0$ soddisfa la legge di conservazione $w_t + H(w)_x = 0$. Un punto angoloso di $u$ è un salto di $w$, cioè un urto. Il Capitolo 10 parte da questa osservazione: la formula di Hopf-Lax dà la soluzione della legge di conservazione, e la semiconcavità diventa la condizione che la seleziona. N11 definisce le soluzioni deboli di equazioni del secondo ordine. N17 contiene la teoria delle soluzioni di viscosità.

## Altri libri

[@evans2010, Sezioni 3.1-3.3] tratta inviluppi, caratteristiche e la formula di Hopf-Lax, e la nostra dimostrazione di unicità segue il piano di quella dimostrazione. [@john1982, Capitolo 1] contiene la geometria di strisce e coni in due variabili. [@couranthilbert1962, Capitolo II] è una lunga esposizione della teoria classica, con integrali completi e curve focali.

Mathlib non ha una teoria delle equazioni non lineari del primo ordine [@mathlib2026]. Contiene i due strumenti più difficili da dimostrare a mano. Il teorema di Rademacher è `LipschitzWith.ae_differentiableAt`, in ogni dimensione finita. L'inversa locale nella dimostrazione del @thm:phj-local è `HasStrictFDerivAt.toOpenPartialHomeomorph`.
