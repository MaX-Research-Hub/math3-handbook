---
title: Esercizi
source: content/D1-discrete-mathematics/04-pigeonhole/exercises.md
source_hash: "f35c0259"
translator: agent
reviewed_by: ""
---

::: exercise exr:pig-direct {level=1}
Per ciascuna parte, identifica gli oggetti e le scatole.

1. Un cassetto contiene 10 calzini neri, 10 bianchi e 10 rossi. Quanti calzini devi prendere al buio per essere certo di averne due dello stesso colore? Per essere certo di averne due neri?
2. In una verifica, 30 studenti ottengono ciascuno un punteggio da 0 a 10 punti. Dimostra che esiste un punteggio condiviso da almeno 3 studenti.
3. Dimostra che tra 5 interi qualsiasi, due hanno una differenza divisibile per 4.
4. Dimostra che tra 3 interi qualsiasi, due hanno una somma pari.
:::

::: exercise exr:pig-ceiling {level=1}
1. Calcola $\lceil 5/5 \rceil$, $\lceil 26/5 \rceil$, $\lceil -0.5 \rceil$ e $\lceil \pi \rceil$.
2. Dimostra che $\lceil x \rceil = -\lfloor -x \rfloor$ per ogni numero reale $x$.
3. Dimostra che $\lceil m/n \rceil = \lfloor (m + n - 1)/n \rfloor$ per interi $m \ge 0$ e $n \ge 1$.
4. Dimostra che $\lceil m/n \rceil$ è il più piccolo intero $k$ tale che $kn \ge m$. Spiega perché questa è la forma in cui si usa il @thm:pigeonhole-general.
:::

::: exercise exr:pig-patience-hand {level=1}
1. Distribuisci la successione $5, 2, 8, 6, 3, 6, 9, 7, 1, 4$ in pile secondo l'@alg:patience-sorting. Scrivi le pile e segui i collegamenti a ritroso per ottenere una sottosuccessione crescente di lunghezza massima.
2. Cambia il segno di ogni termine e ridistribuisci. Che cosa dice il numero delle pile sulla successione iniziale?
3. Quali permutazioni di $1, \dots, N$ producono una sola pila? Quali producono $N$ pile?
:::

::: exercise exr:pig-party {level=2}
A una festa di $n \ge 2$ persone, alcune coppie di persone sono amiche e l'amicizia è reciproca. Dimostra che due persone alla festa hanno lo stesso numero di amici alla festa. (Suggerimento: i numeri appartengono a $\{0, 1, \dots, n - 1\}$, ma 0 e $n - 1$ non possono comparire entrambi.)
:::

::: exercise exr:pig-sum-pairs {level=2}
1. Dimostra che tra $n + 1$ numeri qualsiasi dell'insieme $\{1, \dots, 2n\}$, due hanno somma $2n + 1$. Dimostra che $n$ numeri non bastano.
2. Dimostra che tra $n + 2$ numeri qualsiasi dell'insieme $\{1, \dots, 2n\}$, due hanno somma $2n$. Dimostra che $n + 1$ numeri non bastano.
3. Dimostra che tra 7 interi qualsiasi, due hanno una somma o una differenza divisibile per 10. (Suggerimento: metti i resti $r$ e $10 - r$ nella stessa scatola.)
:::

::: exercise exr:pig-triangle-points {level=2}
1. Disponi 5 punti in un triangolo equilatero di lato 1. Dimostra che due di essi distano al massimo $1/2$.
2. Dimostra più in generale che tra $n^2 + 1$ punti nel triangolo, due distano al massimo $1/n$.
3. 5 è il numero minimo di punti che forza una distanza di al massimo $1/2$? (Suggerimento: guarda i tre vertici e il centro.)
:::

::: exercise exr:pig-lattice-midpoint {level=2}
Un punto reticolare del piano è un punto con coordinate intere.

1. Dimostra che tra 5 punti reticolari qualsiasi, due hanno un punto medio che è anch'esso un punto reticolare.
2. Fornisci 4 punti reticolari per cui nessun punto medio di due di essi sia un punto reticolare.
3. Quanti punti reticolari dello spazio bastano per avere una coppia così?
:::

::: exercise exr:pig-decimal-period {level=2}
Siano $0 < a < b$ interi. La divisione in colonna di $a$ per $b$ produce i resti $r_0 = a$ e $r_{k+1}$, il resto di $10 r_k$ diviso per $b$, e le cifre $d_{k+1} = \lfloor 10 r_k / b \rfloor$ di $a/b = 0.d_1 d_2 d_3 \ldots$.

1. Dimostra che se nessun resto è 0, due tra $r_0, \dots, r_{b-1}$ sono uguali.
2. Deduci che lo sviluppo decimale di $a/b$ termina o ripete un blocco di al massimo $b - 1$ cifre da un certo punto in poi.
3. Trova il blocco periodico di $1/7$ e di $1/13$. Dimostra che il valore massimo $b - 1$ è raggiunto per $b = 7$.
:::

::: exercise exr:pig-rational-dirichlet {level=2}
Sia $\alpha = a/b$ un numero razionale con $b \ge 1$.

1. Dimostra che per una frazione $p/q \ne a/b$ con $q \ge 1$ vale $\lvert \alpha - p/q \rvert \ge 1/(bq)$.
2. Deduci che solo un numero finito di numeri razionali $p/q$, in forma irriducibile, soddisfa $\lvert \alpha - p/q \rvert < 1/q^2$.
3. Usa la parte 2 e il @cor:pig-dirichlet-infinite per dimostrare che un numero reale $\alpha$ è irrazionale se e solo se infiniti numeri razionali $p/q$ soddisfano $\lvert \alpha - p/q \rvert < 1/q^2$.
:::

::: exercise exr:pig-patience-code {level=2 compute=true}
Scrivi un programma per l'@alg:patience-sorting, come `Patience` in `examples/D1/lis`.

1. Testalo rispetto alla regola $O(N^2)$ delle etichette di Seidenberg su tutte le permutazioni di $1, \dots, 7$ e su successioni casuali.
2. Modifica un confronto in modo che il programma trovi una sottosuccessione non decrescente di lunghezza massima, per successioni con termini ripetuti.
3. Misura il tempo su permutazioni casuali di $10^6$ numeri. Confronta la lunghezza con $2\sqrt{10^6} = 2000$.
:::

::: exercise exr:pig-lean {level=2 lean=true}
In Lean con Mathlib, `Fintype.exists_ne_map_eq_of_card_lt` afferma che per `f : α → β` con `Fintype.card β < Fintype.card α` esistono `x ≠ y` tali che `f x = f y`. Il teorema `Fintype.card_le_of_injective` afferma che una funzione iniettiva `f` soddisfa `Fintype.card α ≤ Fintype.card β`. Il teorema `Finite.exists_infinite_fiber` afferma che una funzione da un tipo infinito a un tipo finito ha una fibra infinita.

1. Enuncia e dimostra in Lean che per ogni `f : Fin 13 → Fin 12` esistono `a ≠ b` con `f a = f b`: tra 13 persone, due compiono gli anni nello stesso mese.
2. Enuncia e dimostra che nessuna funzione `f : Fin (n + 1) → Fin n` è iniettiva.
3. Enuncia e dimostra che per ogni `f : ℕ → Fin 10` qualche fibra `f ⁻¹' {d}` è infinita, come per le cifre di $\pi$ nella Sezione 6.
:::

::: lean exr:pig-lean
:::

::: exercise exr:pig-erdos-szekeres-full {level=3 source=erdos1935}
1. Siano $a_1, \dots, a_N$ numeri reali, non necessariamente distinti, con $N = rs + 1$. Dimostra che esiste una sottosuccessione di lunghezza $r + 1$ non decrescente, oppure una sottosuccessione strettamente decrescente di lunghezza $s + 1$.
2. Siano $a_1, \dots, a_{rs}$ numeri distinti senza nessuna sottosuccessione crescente di lunghezza $r + 1$ e nessuna sottosuccessione decrescente di lunghezza $s + 1$. Dimostra che ogni coppia $(u, d)$ con $1 \le u \le r$ e $1 \le d \le s$ è l'etichetta di esattamente una posizione.
3. Dimostra che una successione di 101 numeri distinti ha una sottosuccessione monotona di lunghezza 11. Fornisci una successione di 100 numeri distinti senza nessuna sottosuccessione monotona di lunghezza 11.
4. Prendi $rs + 1$ punti nel piano, mai due con la stessa ascissa o la stessa ordinata. Dimostra che esistono $r + 1$ punti sul grafico di una funzione crescente oppure $s + 1$ punti sul grafico di una funzione decrescente.
:::

::: exercise exr:pig-dirichlet-full {level=3 source=hardy2008}
1. Dimostra che se $\alpha$ è irrazionale, la disuguaglianza del @thm:dirichlet-approximation è stretta: $\lvert q\alpha - p \rvert < 1/(n + 1)$.
2. Dimostra che la stima $1/(n + 1)$ non può essere migliorata: per $\alpha = 1/(n + 1)$, ogni $q$ con $1 \le q \le n$ e ogni intero $p$ dà $\lvert q\alpha - p \rvert \ge 1/(n + 1)$.
3. Siano $\alpha$ e $\beta$ numeri reali e $n \ge 1$. Dimostra che esiste un intero $q$ con $1 \le q \le n^2$ e interi $p$ e $p'$ tali che $\lvert q\alpha - p \rvert < 1/n$ e $\lvert q\beta - p' \rvert < 1/n$. (Suggerimento: usa i punti $(k\alpha - \lfloor k\alpha \rfloor, k\beta - \lfloor k\beta \rfloor)$ in un quadrato di lato 1, come nell'@ex:pig-square-points.)
:::

::: exercise exr:pig-random-lis {level=4 source=vershik1977}
Sia $\pi$ una permutazione casuale di $1, \dots, n$, con tutte le $n!$ permutazioni ugualmente probabili. Sia $L_n$ la lunghezza di una sottosuccessione crescente di lunghezza massima di $\pi$, e $D_n$ quella di una decrescente di lunghezza massima. Usa il valore atteso $\mathbb{E}$ di un conteggio, come in P1: la media di una somma di conteggi è la somma delle loro medie.

1. Sia $X_k$ il numero di sottosuccessioni crescenti di lunghezza $k$. Dimostra che $\mathbb{E} X_k = \binom{n}{k}/k!$.
2. Dimostra che $\Pr(L_n \ge k) \le \mathbb{E} X_k \le (e^2 n / k^2)^k$. (Suggerimento: $\binom{n}{k} \le n^k/k!$, e $k! \ge (k/e)^k$ poiché $k^k/k!$ è un termine della serie per $e^k$.) Deduci che per ogni $\varepsilon > 0$, $\mathbb{E} L_n \le (1 + \varepsilon) e \sqrt{n}$ per ogni $n$ sufficientemente grande.
3. Dimostra che $L_n$ e $D_n$ hanno la stessa distribuzione, e che $L_n D_n \ge n$ per il @thm:erdos-szekeres. Deduci che $\mathbb{E} L_n \ge \sqrt{n}$.
4. Esegui `MeanLongest` di `examples/D1/lis`, oppure il tuo programma dell'@exr:pig-patience-code, per $n = 10^2, 10^3, 10^4, 10^5$, e confronta $\mathbb{E} L_n / \sqrt{n}$ con il limite 2 di Logan, Shepp, Vershik e Kerov.
:::

## Parliamone

- Il principio dei cassetti dimostra che due persone in una città hanno lo stesso numero di capelli, ma non riesce a identificarle. Una dimostrazione che non identifica nulla è una dimostrazione completa? Confronta con una dimostrazione che fornisce un algoritmo, come nella Sezione 4.
- In ogni applicazione di questo capitolo, il passo difficile è stata la scelta delle scatole: resti, parti dispari, quadratini piccoli, coppie di etichette, pile. Scegli due applicazioni e discuti come qualcuno potrebbe aver trovato le scatole.
- L'ordinamento a pile è un gioco di carte e anche uno degli algoritmi più veloci per il suo problema. Discutete altri giochi o enigmi che nascondono un algoritmo.
- La @fig:monotone-subsequence e l'@exr:pig-random-lis mostrano che una permutazione tipica ha sottosuccessioni monotone molto più lunghe del caso peggiore. Quando conta il caso peggiore, e quando conta il caso tipico?
- Il principio dei cassetti infinito afferma che qualche cifra compare infinite volte in $\pi$, ma nessuno sa quale. Discuti ciò che sappiamo e ciò che non sappiamo sulle cifre di $\pi$.
