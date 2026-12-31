---
title: Soluzioni
source: content/D1-discrete-mathematics/08-partitions-stirling/solutions.md
source_hash: "1b895774"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ptn-set-partitions
1. $S(8, 3) = 3 \, S(7, 3) + S(7, 2) = 3 \cdot 301 + 63 = 966$.
2. La riga 4 della @fig:ptn-stirling-triangle è $1, 7, 6, 1$, quindi $x^4 = x^{\underline{1}} + 7 x^{\underline{2}} + 6 x^{\underline{3}} + x^{\underline{4}}$.
3. I due gruppi formano una partizione delle 5 persone in due blocchi, quindi ci sono $S(5, 2) = 15$ modi.
:::

::: answer chk:ptn-bell
1. La riga 7 inizia con l'ultimo elemento 877 della riga 6, e ogni elemento successivo aggiunge l'elemento sopra a sinistra. La riga è $877, 1080, 1335, 1657, 2066, 2589, 3263, 4140$. Quindi $B_7 = 877$ e $B_8 = 4140$.
2. Le relazioni di equivalenza corrispondono alle partizioni, quindi ce ne sono $B_5 = 52$.
3. Unisci 1 e 4 in un elemento. Le partizioni di $[4]$ con 1 e 4 nello stesso blocco corrispondono alle partizioni di un insieme di 3 elementi, quindi ce ne sono $B_3 = 5$.
:::

::: answer chk:ptn-cycles
1. Da 1 si va a 3, poi a 2, e di nuovo a 1. Gli elementi 4 e 5 si scambiano. Quindi la permutazione è $(1\,3\,2)(4\,5)$.
2. $c(5, 2) = 4 \, c(4, 2) + c(4, 1) = 4 \cdot 11 + 6 = 50$.
3. $x^{\overline{4}} = x (x + 1)(x + 2)(x + 3) = x^4 + 6x^3 + 11x^2 + 6x$. I coefficienti $6, 11, 6, 1$ di $x, x^2, x^3, x^4$ sono la riga 4 della tabella, come afferma la @prop:ptn-rising-expansion.
:::

::: answer chk:ptn-parts
1. Le colonne del diagramma di $4 + 2 + 1$ hanno $3, 2, 1, 1$ celle, quindi la coniugata è $3 + 2 + 1 + 1$.
2. $p_3(11) = p_2(10) + p_3(8) = 5 + 5 = 10$.
3. Per coniugazione sono tante quante le partizioni di 6 in 2 parti, quindi ce ne sono $p_2(6) = 3$. Sono $2 + 2 + 2$, $2 + 2 + 1 + 1$ e $2 + 1 + 1 + 1 + 1$.
:::

::: answer chk:ptn-table
1. Con al massimo due scatole si ottengono $S(5, 1) + S(5, 2) = 1 + 15 = 16$ disposizioni. Questo è $2^5 / 2$. Qui le due scatole non ricevono mai lo stesso insieme di libri, quindi ogni disposizione deriva esattamente da 2 delle $2^5$ applicazioni dai libri a due scatole etichettate.
2. Ci sono $p_3(7) = 4$: $5 + 1 + 1$, $4 + 2 + 1$, $3 + 3 + 1$ e $3 + 2 + 2$.
3. Ogni partizione di 4 ha al massimo 4 parti, quindi ci sono $p(4) = 5$ disposizioni.
:::

## Esercizi

::: solution exr:ptn-small-stirling
1. In due blocchi: $1 \mid 234$, $134 \mid 2$, $124 \mid 3$, $123 \mid 4$, $12 \mid 34$, $13 \mid 24$ e $14 \mid 23$. In tre blocchi: $12 \mid 3 \mid 4$, $13 \mid 2 \mid 4$, $14 \mid 2 \mid 3$, $1 \mid 23 \mid 4$, $1 \mid 24 \mid 3$ e $1 \mid 2 \mid 34$. Ogni partizione in tre blocchi ha un blocco di due elementi, e lo si sceglie in $\binom{4}{2} = 6$ modi.
2. Dalla riga 7, che è $1, 63, 301, 350, 140, 21, 1$, l'@eq:ptn-second-rule dà $S(8, 2) = 2 \cdot 63 + 1 = 127$, $S(8, 3) = 3 \cdot 301 + 63 = 966$, $S(8, 4) = 4 \cdot 350 + 301 = 1701$, $S(8, 5) = 5 \cdot 140 + 350 = 1050$, $S(8, 6) = 6 \cdot 21 + 140 = 266$, $S(8, 7) = 7 + 21 = 28$ e $S(8, 1) = S(8, 8) = 1$. La somma è $1 + 127 + 966 + 1701 + 1050 + 266 + 28 + 1 = 4140$.
:::

::: solution exr:ptn-small-bell
1. Questo è la parte 1 del @chk:ptn-bell: la riga è $877$, $1080$, $1335$, $1657$, $2066$, $2589$, $3263$, $4140$, con $B_7 = 877$ e $B_8 = 4140$.
2. $B_6 = \sum_{i=0}^{5} \binom{5}{i} B_i = 1 \cdot 1 + 5 \cdot 1 + 10 \cdot 2 + 10 \cdot 5 + 5 \cdot 15 + 1 \cdot 52 = 203$.
3. Uno schema di rime è una partizione delle cinque righe, quindi ci sono $B_5 = 52$. Con esattamente due rime ce ne sono $S(5, 2) = 15$.
:::

::: solution exr:ptn-cycle-notation
1. $2\,3\,1\,5\,4 = (1\,2\,3)(4\,5)$ e $6\,5\,4\,3\,2\,1 = (1\,6)(2\,5)(3\,4)$.
2. La permutazione manda 1 in 5, 2 in 1, 3 in 6, 4 in 4, 5 in 2 e 6 in 3, quindi la parola è $5\,1\,6\,4\,2\,3$.
3. L'inversa percorre ogni ciclo all'indietro: $\sigma^{-1} = (1\,3\,4)(2\,7)(5\,8)(6)$, che è la parola $3\,7\,4\,1\,8\,6\,2\,5$. Il quadrato compie due passi lungo ogni ciclo. Su un ciclo di lunghezza 2 questo è l'identità, quindi $\sigma^2 = (1\,3\,4)$, che è la parola $3\,2\,4\,1\,5\,6\,7\,8$.
:::

::: solution exr:ptn-conjugates
1. Le colonne di $6 + 4 + 1$ hanno $3, 2, 2, 2, 1, 1$ celle, quindi la coniugata è $3 + 2 + 2 + 2 + 1 + 1$. Il diagramma di $3 + 3 + 3$ è un quadrato, e il diagramma di $5 + 1 + 1 + 1 + 1$ è un uncino con bracci di uguale lunghezza. Entrambi sono autoconiugati.
2. Per 6 c'è solo $3 + 2 + 1$. Per 9 ce ne sono due, $5 + 1 + 1 + 1 + 1$ e $3 + 3 + 3$. Per trovarle, osserva che la prima riga e la prima colonna di un diagramma simmetrico hanno la stessa lunghezza $a$, e contengono $2a - 1$ celle. Poi prova ogni $a$.
:::

::: solution exr:ptn-falling-powers
1. Per la riga 4 della @fig:ptn-stirling-triangle, $x^4 = x^{\underline{1}} + 7 x^{\underline{2}} + 6 x^{\underline{3}} + x^{\underline{4}}$.
2. Per il @thm:hockey-stick, $\sum_{j=0}^{m-1} \binom{j}{k} = \binom{m}{k+1}$. Moltiplica per $k!$: $\sum_{j=0}^{m-1} j^{\underline{k}} = \frac{m^{\underline{k+1}}}{k + 1}$. Quindi
$$ \sum_{j=0}^{m-1} j^4 = \frac{m^{\underline{2}}}{2} + \frac{7 m^{\underline{3}}}{3} + \frac{6 m^{\underline{4}}}{4} + \frac{m^{\underline{5}}}{5} . $$
Per $m = 4$ i termini sono $6 + 56 + 36 + 0 = 98$, e $0 + 1 + 16 + 81 = 98$.
3. Intanto, $x \cdot x^{\underline{k}} = (x - k) x^{\underline{k}} + k x^{\underline{k}} = x^{\underline{k+1}} + k x^{\underline{k}}$. Per $n = 0$ entrambi i membri dell'@eq:ptn-powers sono 1. Se l'identità vale per $n - 1$, allora
$$ x^n = \sum_k S(n - 1, k) \, x \cdot x^{\underline{k}} = \sum_k S(n - 1, k) \bigl( x^{\underline{k+1}} + k \, x^{\underline{k}} \bigr) . $$
Il coefficiente di $x^{\underline{k}}$ è $S(n - 1, k - 1) + k \, S(n - 1, k)$, che è $S(n, k)$ per l'@eq:ptn-second-rule.
:::

::: solution exr:ptn-one-cycle
1. Per l'@eq:ptn-first-rule, $c(n, 1) = (n - 1) \, c(n - 1, 1) + c(n - 1, 0)$, e $c(n - 1, 0) = 0$ per $n \ge 2$. Con $c(1, 1) = 1$, l'induzione dà $c(n, 1) = (n - 1)!$. Per contare direttamente, scrivi l'unico ciclo nella forma standard $(1 \; a_2 \; \cdots \; a_n)$. Gli elementi $a_2, \dots, a_n$ sono in qualsiasi ordine di $2, \dots, n$, quindi ci sono $(n - 1)!$ cicli.
2. Una permutazione con $n - 1$ cicli ha un ciclo di lunghezza 2 e $n - 2$ punti fissi. È determinata dai due elementi del suo 2-ciclo, quindi ce ne sono $\binom{n}{2}$. Allo stesso modo una partizione in $n - 1$ blocchi ha un blocco di due elementi e $n - 2$ blocchi di un elemento, quindi $S(n, n - 1) = \binom{n}{2}$.
3. Una permutazione con $n - 2$ cicli ha lunghezze dei cicli con somma $n$, quindi ha un 3-ciclo o due 2-cicli, e punti fissi altrove. Un 3-ciclo: scegli i suoi 3 elementi e uno dei $2! = 2$ ordini ciclici, il che dà $2\binom{n}{3}$. Due 2-cicli: scegli 4 elementi e uno dei 3 modi di accoppiarli, il che dà $3\binom{n}{4}$.
:::

::: solution exr:ptn-second-column
1. $S(1, 2) = 0 = 2^0 - 1$. Se $S(n, 2) = 2^{n-1} - 1$, allora $S(n + 1, 2) = 2 \, S(n, 2) + S(n, 1) = 2^n - 2 + 1 = 2^n - 1$.
2. Scrivi $H_m = 1 + \frac12 + \dots + \frac1m$. Per l'@eq:ptn-first-rule e il primo punto dell'@exr:ptn-one-cycle, $c(n + 1, 2) = n \, c(n, 2) + (n - 1)!$. Dividi per $n!$:
$$ \frac{c(n + 1, 2)}{n!} = \frac{c(n, 2)}{(n - 1)!} + \frac{1}{n} . $$
Poiché $c(2, 2) = 1 = 1! \, H_1$, l'induzione dà $c(n, 2) = (n - 1)! \, H_{n-1}$.
3. $S(5, 2) = 2^4 - 1 = 15$ e $c(5, 2) = 24 \bigl( 1 + \frac12 + \frac13 + \frac14 \bigr) = 24 \cdot \frac{25}{12} = 50$. Entrambi sono coerenti con le tabelle.
:::

::: solution exr:ptn-parts-small
1. In una partizione di $n$ in $n - 1$ parti, l'eccesso delle parti su 1 ha somma 1, quindi una parte è 2 e le altre sono 1. Per $n - 2$ parti l'eccesso è 2, quindi la partizione è $3 + 1 + \dots + 1$ oppure $2 + 2 + 1 + \dots + 1$. La seconda richiede $n - 2 \ge 2$.
2. Togli la prima colonna del diagramma di una partizione di $n$ in $n - m$ parti. Ciò che resta è una partizione di $m$ in al più $n - m$ parti. Ogni partizione di $m$ ha al massimo $m$ parti, e $m \le n - m$, quindi ogni partizione di $m$ compare. Riaggiungi la colonna per ottenere l'applicazione inversa. Quindi $p_{n-m}(n) = p(m)$.
3. Con $p_3(n) = p_2(n - 1) + p_3(n - 3)$ e $p_2(n) = \lfloor n/2 \rfloor$, i valori per $n = 0, \dots, 12$ sono $0, 0, 0, 1, 1, 2, 3, 4, 5, 7, 8, 10, 12$. I numeri $n^2/12$ sono $0, 0.08, 0.33, 0.75, 1.33, 2.08, 3, 4.08, 5.33, 6.75, 8.33, 10.08, 12$. In ogni caso $p_3(n)$ è l'intero più vicino a $n^2/12$.
:::

::: solution exr:ptn-no-singletons
1. $N_0 = 1$ e $N_1 = 0$. Per $n = 2, 3$ l'unica partizione è un blocco, quindi $N_2 = N_3 = 1$. Per $n = 4$ le dimensioni dei blocchi sono $4$ oppure $2 + 2$, il che dà $1 + 3 = 4$. Per $n = 5$ sono $5$ oppure $3 + 2$, il che dà $1 + \binom{5}{3} = 11$. Quindi la poesia ha 11 schemi di rime.
2. In una partizione di $[n]$, sia $J$ l'insieme degli elementi il cui blocco ha un solo elemento, con $|J| = j$. Gli altri $n - j$ elementi formano una partizione senza blocchi di un elemento. Scegli $J$ in $\binom{n}{j}$ modi e il resto in $N_{n-j}$ modi. La regola della somma su $j$ dà $B_n$. Per $n = 5$: $11 + 5 \cdot 4 + 10 \cdot 1 + 10 \cdot 1 + 5 \cdot 0 + 1 = 52$.
:::

::: solution exr:ptn-compute
`Second(10)` e `First(10)` di `examples/D1/stirling` danno i triangoli. Il test `TestRowSums` verifica le somme di riga rispetto a `BellSum` e $n!$ fino a $n = 100$. La riga 10 di $S$ è $1, 511, 9330, 34105, 42525, 22827, 5880, 750, 45, 1$ con somma $B_{10} = 115975$. La riga 10 di $c$ ha somma $10! = 3628800$.

1. Vedi sopra.
2. $B_{25} = 4638590332229999353 < 2^{64}$ e $B_{26} = 49631246523618756274 > 2^{64}$, quindi il più piccolo $n$ è 26. È quello che stampa `ExampleBellTriangle`. Per $c(n, 2)$ il più piccolo $n$ è 22.
3. Modulo 2 la successione è $1, 1, 0, 1, 1, 0, \dots$ con periodo 3. Modulo 3 inizia con $1, 1, 2, 2, 0, 1, 2, 1, 0, 0, 1, 0, 1$ e ha periodo 13.
:::

::: solution exr:ptn-lean
1. `σ.cycleType` elenca le lunghezze dei cicli che sono almeno 2. Il numero di punti fissi è `Fintype.card α - σ.cycleType.sum`. Aggiungi tante parti 1 a `σ.cycleType` e ordina, per ottenere il tipo di ciclo di questo capitolo. Per la $\sigma$ della @fig:ptn-cycles, `σ.cycleType` è il multinsieme $\{3, 2, 2\}$, con somma 7. Quindi $\sigma$ ha $8 - 7 = 1$ punto fisso, e il suo tipo di ciclo è $3 + 2 + 2 + 1$.
2. L'identità ha solo punti fissi, quindi non ha alcun ciclo di lunghezza almeno 2:
```lean
example : (1 : Equiv.Perm (Fin 5)).cycleType = 0 :=
  Equiv.Perm.cycleType_one
```
3. La ricorrenza vale per definizione, quindi il lemma è dimostrato con `rfl` in Mathlib:
```lean
example (n k : ℕ) :
    Nat.stirlingSecond (n + 1) (k + 1) =
      (k + 1) * Nat.stirlingSecond n (k + 1) + Nat.stirlingSecond n k :=
  Nat.stirlingSecond_succ_succ n k

example : Nat.stirlingSecond 6 3 = 90 := by decide

example : Nat.stirlingFirst 5 2 = 50 := by decide
```
4. Sia $b_i = \pi(a_i)$. Allora $\tau(b_i) = \pi \sigma \pi^{-1} \pi(a_i) = \pi(\sigma(a_i)) = \pi(a_{i+1})= b_{i+1}$, con $a_{\ell+1} = a_1$. I $b_i$ sono distinti perché $\pi$ è iniettiva. Quindi $(b_1 \; \cdots \; b_\ell)$ è un ciclo di $\tau$ di lunghezza $\ell$. Poiché $\pi$ manda i cicli di $\sigma$ sui cicli di $\tau$ in questo modo, $\sigma$ e $\tau$ hanno lo stesso tipo di ciclo.
:::

::: hint exr:ptn-stirling-binomial
1. Sia $j$ il numero di elementi di $[n]$ che non sono nel blocco di $n + 1$. Sceglili in $\binom{n}{j}$ modi e dividili negli altri $k$ blocchi in $S(j, k)$ modi.
2. Sia $j$ il numero di elementi di $[n]$ che non sono nel ciclo di $n + 1$. Formano $k$ cicli in $c(j, k)$ modi. Il ciclo di $n + 1$ contiene $n - j + 1$ elementi, e ha $(n - j)!$ ordini ciclici.
3. La somma su $k$ del primo membro è $B_{n+1}$, e la somma del secondo membro è $\sum_j \binom{n}{j} B_j$. Questa è l'@eq:ptn-bell-rule.
:::

::: hint exr:ptn-at-most
1. Togli la prima colonna del diagramma. La sua inversa aggiunge una colonna di $k$ celle, e riempie le parti 0 quando ci sono meno di $k$ parti.
2. Per coniugazione, le partizioni di $n - k$ in al più $k$ parti sono tante quante quelle con parti al massimo $k$. Poi moltiplica l'@eq:gf-partitions-at-most per $x^k$.
3. Sottrai $k - 1, k - 2, \dots, 1, 0$ dalle parti di una partizione in $k$ parti distinte, dalla parte più grande in giù.
:::

::: hint exr:ptn-self-conjugate
In un diagramma simmetrico l'uncino di $(i, i)$ ha $2(\lambda_i - i) + 1$ celle, un numero dispari, e questi numeri decrescono strettamente in $i$. Viceversa, disponi numeri dispari $h_1 > h_2 > \dots$ come uncini simmetrici, uno dentro l'altro. Per $n = 8$ i due insiemi sono $\{4 + 2 + 1 + 1, \; 3 + 3 + 2\}$ e $\{7 + 1, \; 5 + 3\}$. Per $n = 12$ sono $\{6 + 2 + 1 + 1 + 1 + 1, \; 5 + 3 + 2 + 1 + 1, \; 4 + 4 + 2 + 2\}$ e $\{11 + 1, \; 9 + 3, \; 7 + 5\}$.
:::

::: hint exr:ptn-cycle-types
1. Fissa uno schema con $m_i$ coppie di parentesi di lunghezza $i$, e riempi ciascuna delle $n!$ parole. Ogni permutazione del tipo dato appare $\prod_i i^{m_i} m_i!$ volte: ogni ciclo di lunghezza $i$ ha $i$ rotazioni, e gli $m_i$ cicli di lunghezza $i$ possono scambiarsi in $m_i!$ modi.
2. I tipi $1 + 1 + 1 + 1$, $2 + 1 + 1$, $2 + 2$, $3 + 1$ e $4$ danno $1, 6, 3, 8, 6$, con somma 24.
3. I tipi con $m_1 = 0$ sono $2 + 2$ e $4$, quindi $D_4 = 3 + 6 = 9$.
:::

::: hint exr:ptn-dobinski
1. Per $m \ge k$, $\frac{m^{\underline{k}}}{m!} = \frac{1}{(m - k)!}$, e per $m < k$ il termine è 0.
2. Per ogni $m$, $\frac{m^n}{m!} = \sum_{k=0}^{n} S(n, k) \frac{m^{\underline{k}}}{m!}$ è una somma finita. Somma le $n + 1$ serie convergenti su $m$ termine per termine, e usa la parte 1.
3. La somma $\frac1e \sum_{m=0}^{29} \frac{m^5}{m!}$ coincide con $B_5 = 52$ fino a molte cifre decimali.
4. La legge di Poisson dà a $m$ la probabilità $e^{-1}/m!$. I momenti di ordine 1 e 2 sono $B_1 = 1$ e $B_2 = 2$, quindi la varianza è $2 - 1^2 = 1$.
:::
