---
title: Note
source: content/S20-sequences-and-series/09-squares-and-cubes/notes.md
source_hash: "21bd1444"
translator: agent
reviewed_by: ""
---

## Storia

Archimede visse a Siracusa e morì durante il sacco della città nel 212 a.C. [@heath1897, Introduzione, Capitolo I]. Nel suo libro *Sulle spirali* dimostra un lemma sui segmenti $a, 2a, 3a, \dots, na$ che crescono a passi uguali. Nel nostro linguaggio, il lemma afferma che $(n + 1)n^2a^2 + a(a + 2a + \dots + na) = 3\left(a^2 + (2a)^2 + \dots + (na)^2\right)$. Heath mostra che è la formula del @thm:sqc-squares [@heath1897, pagine 107-109]. Archimede la usò, con limiti come quelli della @prop:sqc-bounds, per trovare l'area di una spirale e i volumi di solidi [@heath1897, pagina 162].

Nicomaco di Gerasa visse intorno al 100 d.C. [@heath1921v1, pagina 97]. Nella sua *Introduzione all'aritmetica* scrisse i numeri dispari in righe come nella @fig:sqc-nicomachus, e vide che le somme delle righe sono i cubi 1, 8, 27, 64 e così via [@heath1921v1, pagina 108]. Heath osserva che Nicomaco non enuncia la formula per la somma dei cubi. L'algebrista al-Karaji, vissuto tra il X e l'XI secolo, la dimostrò con un quadrato tagliato in strisce a L, come nella @fig:sqc-gnomon-square [@heath1921v1, pagine 109 e 110].

In India, l'*Aryabhatiya* di Aryabhata risale al 499 circa [@clark1930, pagina 55]. Uno dei suoi versi dà il numero di palline in una pila a base triangolare, $\frac{n(n + 1)(n + 2)}{6}$. Il verso successivo dà la somma dei quadrati, $\frac{n(n + 1)(2n + 1)}{6}$, e la somma dei cubi come il quadrato della somma dei numeri [@clark1930, pagine 37 e 38].

Il problema delle pile riapparve in Inghilterra. Walter Raleigh chiese a Thomas Harriot di risolvere problemi sull'impilamento delle palle di cannone, e un manoscritto di Harriot datato 12 dicembre 1591 contiene una tabella con le sue risposte. Raleigh chiese anche il numero di palle in una piramide di palle di cannone [@oconnor2000b].

Édouard Lucas chiese nel 1875 tutti i numeri piramidali quadrati che sono quadrati perfetti. Gli unici sono $P_1 = 1$ e $P_{24} = 4900$. G. N. Watson diede la prima dimostrazione completa nel 1918 [@pletser2014]. W. S. Anglin diede una dimostrazione più breve nel 1990 [@anglin1990].

## Letture consigliate

Graham, Knuth e Patashnik trovano la somma dei quadrati in molti modi e confrontano i metodi [@graham1994, Sezione 2.5]. Gelfand e Shen [@gelfand1993] e Rusczyk e Crawford [@rusczyk2008] propongono altri problemi sulle somme di potenze, di livello adatto a questo libro. Nella libreria Mathlib dell'assistente di dimostrazione Lean, il lemma `Finset.sum_range_pow` dà la somma delle potenze $p$-esime per ogni $p$, con i numeri di Bernoulli [@mathlib2026].

## Dove porta questo capitolo

Il Capitolo 10 lascia crescere senza fine il numero dei termini di una somma. In N1, *Analisi*, le barre della @fig:sqc-volume diventano sempre più sottili e l'area sotto $y = x^2$ da 0 a $a$ diventa l'integrale $\frac{a^3}{3}$. Questo è il limite di $\frac{P_n}{n^3} = \frac13$ in una nuova forma. S21, *Calcolo combinatorio e probabilità*, conta le scelte di 2 e 3 oggetti fra $n$, e i numeri $T_n$ e $\mathrm{Te}_n$ ricompaiono in questi conteggi. In S22, *Statistica*, la somma dell'@exr:sqc-spread dà la dispersione dei dati $1, 2, \dots, n$. D1, *Matematica discreta*, e F1, *Dimostrazioni*, trovano la somma di ogni potenza con il calcolo delle differenze e con i numeri di Bernoulli.
