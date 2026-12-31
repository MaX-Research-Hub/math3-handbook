---
title: Note
source: content/G6-riemann-surfaces/05-divisors-line-bundles/notes.md
source_hash: "ee954127"
translator: agent
reviewed_by: ""
---

## Storia

Riemann chiese nel 1857 quante funzioni su una superficie hanno al più poli semplici in $m$ punti assegnati e trovò una minorazione per il numero di costanti libere [@riemann1857]. Il suo allievo Roch determinò il numero nel 1865 [@roch1865]. La parola divisore viene dall'aritmetica. Dedekind e Weber costruirono la teoria nel 1882 a partire dal campo di funzioni di una curva, senza superfici né limiti [@dedekindweber1882]. Lì i punti diventano ideali o valutazioni, come nell'@exr:divl-dedekind-weber, e i divisori delle funzioni svolgono il ruolo delle fattorizzazioni dei numeri. Brill e Noether trattarono la stessa teoria nel 1874 attraverso gruppi di punti tagliati su una curva piana da altre curve [@brillnoether1874]. I sistemi lineari nascono da questa linea geometrica. Weil diede una dimostrazione algebrica del teorema di Riemann-Roch in una lettera a Hasse, pubblicata nel 1938 [@weil1938]. Serre introdusse i fasci nella geometria algebrica nel 1955 [@serre1955].

## Dove porta

Il Capitolo 6 calcola $l(D)$ a meno di un secondo termine: $l(D) - l(K - D) = \deg D + 1 - g$, il teorema di Riemann-Roch. Il Capitolo 7 stabilisce quali divisori di grado $0$ sono principali, con integrali di differenziali olomorfi al posto della somma su un toro. Il Capitolo 8 usa $|n p|$ per $n$ grande per dare un embedding di ogni superficie di Riemann compatta in uno spazio proiettivo.

In Mathlib [@mathlib2026] il divisore di una funzione su un sottoinsieme di $\mathbb{C}$ è `MeromorphicOn.divisor`. I suoi valori sono gli ordini `meromorphicOrderAt` e il suo tipo è `Function.locallyFinsuppWithin`, le funzioni il cui supporto è localmente finito. La regola @eq:divl-div-product è `MeromorphicOn.divisor_mul`, per funzioni di ordine finito in ogni punto. Non abbiamo trovato i divisori su una superficie di Riemann compatta, le loro classi né lo spazio $L(D)$.

## Altri libri

Miranda [@miranda1995] calcola divisori, sistemi lineari e le loro applicazioni su molti esempi. Forster [@forster1981] lavora con i fasci fin dall'inizio e dimostra nella sua Sezione 29 che ogni fibrato in rette olomorfo ha una sezione meromorfa. Griffiths e Harris [@griffithsharris1978] trattano divisori, fibrati in rette e curvatura su varietà complesse di qualsiasi dimensione.
