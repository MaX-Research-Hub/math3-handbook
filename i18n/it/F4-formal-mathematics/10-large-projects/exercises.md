---
title: Esercizi
source: content/F4-formal-mathematics/10-large-projects/exercises.md
source_hash: "e6989186"
translator: agent
reviewed_by: ""
---

Gli esercizi con Lean usano Mathlib al pin di questo libro. Gli esercizi con Go usano il programma `examples/F4/blueprint` della Sezione 10.2.

::: exercise exr:blue-read-frontier {level=1}
Nel blueprint del teorema fondamentale dell'aritmetica della Sezione 10.2 (la @fig:blue-frontier), i nodi `def:divides`, `thm:well-ordering` e `def:gcd` sono dimostrati, e nessun altro lo è. Quali nodi sono pronti? Quali nodi aspettano, e che cosa?
:::

::: exercise exr:blue-draw-short {level=1}
Scrivi un blueprint per il teorema di Euclide sull'infinità dei numeri primi (il @thm:infinitely-many-primes), con la sua dimostrazione da F1. Usa al massimo sei nodi. Disegna il relativo grafo delle dipendenze e da' un ordine topologico.
:::

::: exercise exr:blue-colours {level=1}
Un nodo di un blueprint ha un enunciato in Lean ma nessuna dimostrazione. Usa due nodi. Uno di essi è dimostrato, e l'altro ha un enunciato in Lean ma nessuna dimostrazione. In quale stato di questo capitolo si trova il nodo? Il lavoro sulla sua dimostrazione può iniziare secondo la regola di `leanblueprint`?
:::

::: exercise exr:blue-history-order {level=1}
Metti in ordine cronologico queste dimostrazioni e indica il sistema di ciascuna: il teorema sugli ordini dispari, i *Grundlagen* di Landau, il Liquid Tensor Experiment, il teorema dei quattro colori, Flyspeck e la congettura PFR. Per ciascuno, prendi l'anno in cui la sua dimostrazione formale fu completata.
:::

::: exercise exr:blue-write-chapter {level=2}
Scrivi tre nodi di un blueprint per il Capitolo 9 nella forma LaTeX di `leanblueprint`: il teorema rango-nullità (il @thm:fla-rank-nullity), il criterio del @thm:fla-kernel-injective e il @cor:fla-injective-iff-surjective, il corollario sugli operatori. Usa i nomi Mathlib `LinearMap.finrank_range_add_finrank_ker`, `LinearMap.ker_eq_bot` e `LinearMap.injective_iff_surjective` in `\lean`. Quali `\uses` richiede ciascuna dimostrazione?
:::

::: exercise exr:blue-orders {level=2}
Un blueprint ha cinque nodi $a, b, c, d, e$. Il nodo $b$ usa $a$, il nodo $c$ usa $a$, il nodo $d$ usa $b$ e $c$, e $e$ non usa nulla. Quanti ordini topologici ha? Elenca quelli che iniziano con $e$.
:::

::: exercise exr:blue-workers-bound {level=2}
Un blueprint ha $n$ nodi, e il suo cammino più lungo ha $L$ nodi. Ogni nodo richiede un lavoratore per un giorno. Dimostra che a $k$ lavoratori servono almeno $\max(L, \lceil n/k \rceil)$ giorni. Verifica il limite rispetto ai giorni del grafo PFR della Sezione 10.4, con $n = 94$, $L = 17$ e $k = 2$, $4$ e $8$.
:::

::: exercise exr:blue-eight-days {level=3}
Dimostra che due lavoratori non possono completare in sette giorni il blueprint del teorema fondamentale dell'aritmetica della Sezione 10.2, benché il suo cammino più lungo abbia sette nodi. Quindi il piano di otto giorni del programma è il migliore possibile.
:::

::: exercise exr:blue-leanblueprint-ready {level=2}
Il giorno zero qualcuno enuncia in Lean tutti i 13 nodi del blueprint del teorema fondamentale dell'aritmetica, ciascuno con `sorry` come dimostrazione. Secondo la regola di `leanblueprint`, quali dimostrazioni possono iniziare? Quanti giorni servono allora a due lavoratori? Perché ciò non contraddice l'@exr:blue-workers-bound?
:::

::: exercise exr:blue-frontier-run {level=2 compute=true}
Esegui i test di `examples/F4/blueprint` con `go test`. Poi scrivi un test che dimostri tutti i nodi pronti del grafo PFR in una volta sola, giro dopo giro, e stampi la dimensione di ogni frontiera. Quanti giri ci sono, e perché questo numero è la lunghezza del cammino più lungo?
:::

::: exercise exr:blue-ready-lean {level=3 lean=true}
Formalizza la @prop:blue-ready-nodes, la proposizione sui nodi pronti. Prendi un tipo `α` di nodi, una relazione `uses : α → α → Prop` per gli archi e un insieme `done : Set α`. Definisci `Ready uses done b`. Dimostra che due nodi pronti non si usano a vicenda. Poi dimostra che qualche nodo è pronto quando `α` è finito, `uses` non ha cicli e qualche nodo non è concluso. Esprimi che non c'è un ciclo con `Relation.TransGen`.
:::

::: exercise exr:blue-two-nodes {level=3 lean=true}
Dimostra in Lean due nodi del blueprint della Sezione 10.2, sugli interi. Prima `lem:div-coprime-divides`: se `IsCoprime a b` e `a ∣ b * c`, allora `a ∣ c`. Usa solo la definizione di `IsCoprime`. Poi il lemma di Euclide per un irriducibile `p : ℤ`, con il primo lemma e `Irreducible.coprime_iff_not_dvd`.
:::

::: exercise exr:blue-kepler {level=4 source=hales2017}
Leggi l'introduzione dell'articolo su Flyspeck [@hales2017]. Quali parti della dimostrazione del 1998 erano calcoli? In che modo il progetto verificò ciascuna di esse, e perché usò due sistemi di dimostrazione? Che cosa dice l'articolo sul tempo che il progetto richiese?
:::

::: exercise exr:blue-lte-lessons {level=4 source=commelin2024}
Leggi l'articolo di Commelin e Topaz sul Liquid Tensor Experiment [@commelin2024]. Che cos'è un confine di astrazione, e che cos'è uno sviluppo guidato da una specifica che essi descrivono? Trova un esempio di ciascuno nel Capitolo 9 di questo libro.
:::
