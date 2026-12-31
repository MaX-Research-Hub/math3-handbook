---
title: Usi classici
source: content/D1-discrete-mathematics/04-pigeonhole/03-classic-uses.md
source_hash: "5ac01135"
translator: agent
reviewed_by: ""
---

Questa sezione raccoglie quattro usi classici del principio. Ognuno mostra una scelta diversa delle scatole: resti delle somme parziali, somme di sottoinsiemi, parti dispari dei numeri e quadratini.

## Somme divisibili per $n$

::: proposition prop:pig-block-sum (Un blocco con somma divisibile per $n$)
Siano $a_1, \dots, a_n$ numeri interi. Allora esistono indici $0 \le i < j \le n$ tali che la somma del blocco $a_{i+1} + a_{i+2} + \dots + a_j$ sia divisibile per $n$.
:::

::: proof
Sia $s_0 = 0$ e $s_k = a_1 + \dots + a_k$ per $1 \le k \le n$. Sono $n + 1$ interi, e i resti della divisione per $n$ sono $n$. Per l'@ex:pig-remainders due di essi, $s_i$ e $s_j$ con $i < j$, hanno una differenza divisibile per $n$. La differenza è $s_j - s_i = a_{i+1} + \dots + a_j$.
:::

::: lean prop:pig-block-sum
:::

Per $3, 5, 1, 4, 2$ e $n = 5$ le somme parziali sono $0, 3, 8, 9, 13, 15$, con resti $0, 3, 3, 4, 3, 0$. La coppia $s_1, s_2$ dà il blocco $a_2 = 5$, e la coppia $s_0, s_5$ dà la somma totale 15. La dimostrazione non sceglie le scatole per i numeri $a_k$ stessi, che potrebbero tutti avere resto 1. Le sceglie per le somme parziali, ed è questa l'idea.

::: example ex:pig-equal-sums (Due sottoinsiemi con somme uguali)
Scegli 10 numeri distinti da $\{1, 2, \dots, 100\}$. Allora due sottoinsiemi disgiunti e non vuoti dei numeri scelti hanno la stessa somma. Gli oggetti sono i $2^{10} - 1 = 1023$ sottoinsiemi non vuoti dei 10 numeri. La somma di un tale sottoinsieme è almeno 1 e al più $91 + 92 + \dots + 100 = 955$, quindi ci sono al più 955 scatole. Due sottoinsiemi distinti $S$ e $T$ hanno la stessa somma. Togli gli elementi comuni: $S \setminus T$ e $T \setminus S$ sono disgiunti e hanno ancora somme uguali. Non sono entrambi vuoti, poiché $S \ne T$, e un insieme di numeri positivi con la stessa somma di un insieme non vuoto non è vuoto. Quindi entrambi sono non vuoti.
:::

## Un divisore tra $n + 1$ numeri

P. Erdős amava proporre ai giovani studenti la domanda seguente, e la risposta è un modello di scatole ben scelte [@aigner2018].

::: proposition prop:divisor-pair (Una coppia di divisori)
Tra $n + 1$ numeri qualsiasi scelti da $\{1, 2, \dots, 2n\}$, ce ne sono due di cui uno divide l'altro.
:::

::: proof
Ogni intero positivo $x$ si scrive in un modo unico come $x = m \cdot 2^k$ con $m$ dispari e $k \ge 0$: dividi per 2 finché il risultato è dispari. Chiama $m$ la parte dispari di $x$. Per $x \le 2n$ la parte dispari è uno degli $n$ numeri dispari $1, 3, \dots, 2n - 1$. Queste sono le scatole. Tra $n + 1$ numeri, due hanno la stessa parte dispari $m$, diciamo $x = m 2^k$ e $y = m 2^l$ con $k < l$. Allora $y = 2^{l - k} x$, quindi $x$ divide $y$.
:::

::: lean prop:divisor-pair
:::

La @fig:divisor-chains mostra le dieci scatole per $n = 10$. Dentro una scatola i numeri formano una catena, in cui ogni numero divide il successivo, quindi due numeri qualsiasi di una scatola formano una coppia di divisori. Il valore $n + 1$ è il migliore possibile. Gli $n$ numeri $n + 1, n + 2, \dots, 2n$ non contengono alcuna coppia di divisori, poiché $2x > 2n$ per ciascuno di essi, quindi nessuno di essi divide un altro numero più grande. Si trovano in $n$ scatole diverse, uno in ciascuna.

::: figure fig:divisor-chains {fig=d1-divisor-chains width=0.95}
I numeri da 1 a 20, ordinati per la loro parte dispari $m$. La colonna $m$ contiene $m, 2m, 4m, \dots$ fino a 20, e ogni numero divide tutti i numeri sopra di esso. Undici numeri da 1 a 20 ne mettono due nella stessa colonna.
:::

Il pacchetto `examples/D1/lis` ha una funzione `DivisorPair` che trova la coppia con questa dimostrazione, con una passata sui numeri e una tabella delle parti dispari. Il relativo test la verifica su 2000 insiemi casuali.

## Punti in un quadrato

F1, Capitolo 10, ha diviso un quadrato di lato 2 in quattro quadrati di lato 1 e ha trovato, tra cinque punti, due punti a distanza al più $\sqrt{2}$. Lo stesso taglio funziona con più pezzi.

::: example ex:pig-square-points (Punti in un quadrato)
Metti $n^2 + 1$ punti in un quadrato di lato 1. Allora due di essi sono a distanza al più $\sqrt{2}/n$. Taglia il quadrato in $n^2$ quadratini di lato $1/n$, con $n - 1$ linee verticali e $n - 1$ linee orizzontali. Un punto su una linea di taglio appartiene a due o quattro quadratini; mettilo in uno qualsiasi di essi. Allora $n^2 + 1$ punti in $n^2$ quadratini mettono due punti in un quadratino. Due punti di un quadrato di lato $1/n$ distano al più quanto la sua diagonale, $\sqrt{2}/n$.
:::

La @fig:square-points mostra il caso $n = 3$. La stima $\sqrt{2}/n$ non è la migliore possibile per ogni $n$, ma ha l'ordine giusto: $n^2$ punti nei centri dei quadratini sono a distanza almeno $1/n$ l'uno dall'altro.

::: figure fig:square-points {fig=d1-square-points width=0.5}
Dieci punti in un quadrato di lato 1 diviso in nove quadrati di lato $1/3$. Due dei punti condividono il quadrato in ombra, quindi la loro distanza è al più $\sqrt{2}/3 \approx 0.47$.
:::

::: check chk:pig-classic
1. Trova un blocco con somma divisibile per 4 in $1, 1, 1, 1$ e in $2, 3, 2, 3$.
2. Trova 10 numeri da $\{1, \dots, 20\}$ senza coppie di divisori, diversi da $11, 12, \dots, 20$.
3. Quanti punti in un quadrato di lato 1 bastano per averne due a distanza al più $0.15$, per l'@ex:pig-square-points?
:::
