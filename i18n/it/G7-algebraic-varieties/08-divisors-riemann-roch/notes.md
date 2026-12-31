---
title: Note
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/notes.md
source_hash: "73452743"
translator: agent
reviewed_by: ""
---

## Storia

Riemann chiese nel 1857 quante funzioni su una superficie abbiano al più poli semplici in punti assegnati, e trovò una stima dal basso [@riemann1857]. Il suo studente Roch determinò il numero nel 1865 [@roch1865]. Tutti e due lavorarono con integrali su superfici su $\mathbb{C}$. Brill e Noether trattarono la teoria nel 1874 con i gruppi di punti che altre curve tagliano su una curva piana [@brillnoether1874]. Il limite per i divisori speciali nell'@exr:cdiv-clifford risale a Clifford [@clifford1878b].

Dedekind e Weber costruirono la teoria nel 1882 a partire dal campo delle funzioni, senza superfici, con gli ideali dei suoi anelli di elementi interi [@dedekindweber1882]. La Sezione 8.2 segue la loro idea che i punti di una curva si possano ritrovare nel suo campo. Hurwitz studiò i rivestimenti della sfera con punti di ramificazione assegnati nel 1891 [@hurwitz1891a]. Weil pubblicò una dimostrazione algebrica del teorema di Riemann-Roch nel 1938, in una lettera a Hasse [@weil1938]. Le forme lineari sulle ripartizioni della Sezione 8.6, e la dimostrazione che hanno dimensione $1$ sul campo delle funzioni, appartengono a questa linea. Nel 1968 Tate definì il residuo con la traccia di un commutatore. La sua dimostrazione del teorema dei residui funziona in ogni caratteristica [@tate1968], e la trovi nell'@exr:cdiv-tate.

## Dove porta

Il Capitolo 9 trova il genere di una curva piana singolare. Confronta i differenziali della @prop:cdiv-plane-differentials sulla curva con quelli sul suo modello liscio. Il Capitolo 12 descrive le classi di divisori con i fibrati in rette, e mostra che una curva completa liscia è proiettiva. Il Volume T4 studia le curve di genere $1$ e il gruppo dei loro punti, che l'@exr:cdiv-cubic-classes trova nel gruppo delle classi. Per una curva di genere qualsiasi il gruppo $\operatorname{Cl}^0(C)$ è il gruppo dei punti di una varietà proiettiva, la jacobiana della curva. Il Volume T10 riguarda varietà così, con una legge di gruppo.

Nel linguaggio degli schemi, $L(D)$ è lo spazio delle sezioni globali di un fibrato in rette $\mathcal{O}(D)$. Lo spazio $\mathcal{R}/(\mathcal{R}(D) + k(C))$ è il suo primo gruppo di coomologia, e l'@eq:cdiv-serre-duality è il teorema di dualità di Serre per una curva.

In Mathlib [@mathlib2026] l'ordine di un elemento di un anello di valutazione discreta è `IsDiscreteValuationRing.addVal`, e `IsIntegralClosure.finite` afferma che una chiusura integrale in un'estensione separabile è finita. L'equazione del @thm:cdiv-degree ha come parente `Ideal.sum_ramification_inertia_eq_finrank` per algebre finite piatte. Lì non abbiamo trovato un teorema di Riemann-Roch per le curve.

## Altri libri

Fulton tratta le curve piane su un campo algebricamente chiuso fino al teorema di Riemann-Roch [@fulton1969]. Shafarevich dimostra il teorema nel Capitolo 3, Sezione 7 della terza edizione, con i residui e un teorema di dualità [@shafarevich2013]. Serre ha la dimostrazione con le ripartizioni nel Capitolo II, e lì dimostra anche la formula dei residui [@serre1959]. Stichtenoth lavora con il campo delle funzioni fin dall'inizio. Il suo Capitolo 1 ha la dimostrazione con gli adeli, un altro nome per le ripartizioni [@stichtenoth2009]. Hartshorne deduce il teorema dal teorema di dualità per i fasci nel Capitolo IV, Sezione 1 [@hartshorne1977].
