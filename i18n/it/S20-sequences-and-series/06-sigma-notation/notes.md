---
title: Note
source: content/S20-sequences-and-series/06-sigma-notation/notes.md
source_hash: "ee0f7837"
translator: agent
reviewed_by: ""
---

## Storia

Eulero introdusse il simbolo $\Sigma$ per una somma nel suo manuale di calcolo differenziale del 1755 [@euler1755, Capitolo 1, sezione 26]. In quella sezione aveva già scritto la differenza di una funzione $y$ come $\Delta y$. Poi dice che scriverà la somma con il simbolo $\Sigma$, così che $z = \Delta y$ si trasforma in $y = \Sigma z$ [@euler1755bruce, sezione 26]. Per Eulero, la somma è l'inverso della differenza, come nella @sec:sig-telescoping.

Florian Cajori, nella sua storia delle notazioni matematiche, cita le parole latine «summam indicabimus signo $\Sigma$», «indicheremo la somma con il segno $\Sigma$» [@cajori1928, Volume 2, sezione 438]. Racconta che Lagrange usò il segno, ma che per il resto nel XVIII secolo ebbe poca attenzione. Molti autori usavano la lettera maiuscola S per la somma di una serie. Eulero non scriveva limiti sul suo segno. Nel XIX secolo il segno compare nella *Théorie analytique de la chaleur* di Joseph Fourier (1822) e nel lavoro di Carl Jacobi (1829). Cauchy scrisse i limiti dell'indice accanto al segno [@cajori1928, Volume 2, sezione 438].

Il simbolo di integrale $\int$ di N1, *Analisi*, è anche un simbolo per una somma. Gottfried Wilhelm Leibniz lo scrisse come una lunga lettera S, per la parola latina *summa*, in un manoscritto del 29 ottobre 1675 [@cajori1928, Volume 2, sezione 570].

## Letture consigliate

Graham, Knuth e Patashnik dedicano un intero capitolo alle somme, con molti modi per calcolarle e un calcolo delle differenze finite [@graham1994, Capitolo 2]. Il testo libero OpenStax tratta le serie e la loro notazione con molti esempi svolti [@abramson2021, Sezione 11.4]. Gelfand e Shen [@gelfand1993] e Rusczyk e Crawford [@rusczyk2008] propongono problemi sulle somme e sulle somme telescopiche, di livello adatto a questo libro. Nell'assistente di dimostrazione Lean, la libreria Mathlib scrive queste somme come `Finset.sum`, e la regola del @thm:sig-telescope è il lemma `Finset.sum_range_sub` [@mathlib2026].

## Dove porta questo capitolo

Il Capitolo 8 dimostra formule per le somme per induzione e usa il passo $\sum_{k=1}^{n+1} a_k = \sum_{k=1}^{n} a_k + a_{n+1}$ della @sec:sig-counting nelle sue dimostrazioni. Il Capitolo 9 calcola $\sum k^2$ e $\sum k^3$, e uno dei suoi metodi è una somma telescopica. I Capitoli 10 e 11 lasciano che il limite superiore cresca senza fine, e la somma dell'@ex:sig-unit-fractions diventa la prima serie infinita che ha una somma. S21, *Calcolo combinatorio e probabilità*, usa il simbolo per somme di probabilità, e S22, *Statistica*, scrive la media come $\frac1n \sum_{k=1}^{n} x_k$. In N1, *Analisi*, l'area sotto una curva è il limite di una somma di barre sottili. D1, *Matematica discreta*, e F1, *Dimostrazioni*, usano somme con due indici e cambiano l'ordine di sommatoria.
