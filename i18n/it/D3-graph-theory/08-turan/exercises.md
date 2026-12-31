---
title: Esercizi
source: content/D3-graph-theory/08-turan/exercises.md
source_hash: "fcee7023"
translator: agent
reviewed_by: ""
---

::: exercise exr:tur-small {level=1 compute=true}
Calcola $t_r(n)$ per $2 \le r \le 4$ e $1 \le n \le 8$. Verifica la tua tabella con `TuranEdges` in `examples/D3/extremal`.
:::

::: exercise exr:tur-saturated {level=1}
Sia $n \ge r$. Dimostra che aggiungere un arco qualsiasi a $T_r(n)$ crea un $K_{r+1}$.
:::

::: exercise exr:tur-path-caro-wei {level=1 compute=true}
Calcola la stima di Caro-Wei del cammino $P_n$ con $n \ge 2$ vertici e confrontala con $\alpha(P_n)$. Verifica la stima con `CaroWeiBound` per $n = 8$.
:::

::: exercise exr:tur-triangle-count {level=2}
Sia $n$ pari. Aggiungi un arco a $K_{n/2, n/2}$. Dimostra che il nuovo grafo ha esattamente $n/2$ triangoli e confronta con la @prop:tur-triangle-count.
:::

::: exercise exr:tur-path-p4 {level=2}
Trova $\operatorname{ex}(n, P_4)$ per il cammino $P_4$ con quattro vertici e $n \ge 3$. Descrivi i grafi estremali.
:::

::: exercise exr:tur-mantel-cs {level=2}
Sia $G$ un grafo senza triangoli con $n^2/4$ archi, con $n$ pari. Usa i casi di uguaglianza dell'@eq:tur-cs-degrees e di $\deg u + \deg v \le n$ per dimostrare che $G$ è $\frac{n}{2}$-regolare e che $G = K_{n/2, n/2}$.
:::

::: exercise exr:tur-caro-wei-equality {level=2}
Dimostra che vale l'uguaglianza nel @thm:tur-caro-wei se e solo se $G$ è un'unione disgiunta di grafi completi.
:::

::: exercise exr:tur-turan-unique {level=3}
Dimostra il @thm:tur-turan-unique per induzione su $n$. Segui i casi di uguaglianza nella dimostrazione del @thm:tur-turan.
:::

::: exercise exr:tur-motzkin-straus {level=3}
Dimostra la stima dall'alto del @thm:tur-motzkin-straus. Prendi un punto massimo $x$ di $f$ su $\Delta$ con il minor numero di componenti non nulle. Dimostra che il suo supporto è una clique, spostando peso tra due vertici del supporto non adiacenti. Poi usa Cauchy-Schwarz sul supporto.
:::

::: exercise exr:tur-odd-girth {level=3}
Sia $k \ge 2$ e sia $G$ un grafo con $n$ vertici senza cicli dispari di lunghezza inferiore a $2k + 1$. Dimostra che $\delta(G) > \frac{2n}{2k + 1}$ obbliga $G$ a essere bipartito. Dimostra con il blow-up di $C_{2k+1}$ che la stima è ottimale.
:::

::: exercise exr:tur-polarity {level=3}
Dimostra la parte 1 del @thm:tur-polarity. Dimostra che i vettori $z$ con $x \cdot z = 0$ formano $p + 1$ punti, e conta i punti assoluti contando le soluzioni di $x_1^2 + x_2^2 + x_3^2 = 0$. Puoi usare il fatto che questa equazione ha $p^2$ soluzioni in $\mathbb{F}_p^3$.
:::

::: exercise exr:tur-reiman {level=3}
Sia $G$ un grafo con $n$ vertici, $m$ archi e senza $C_4$. Dimostra che $\sum_v \binom{\deg v}{2} \le \binom{n}{2}$ e deduci $m \le \frac{n}{4}\left(1 + \sqrt{4n - 3}\right)$. Confronta con $\operatorname{ER}_p$.
:::

::: exercise exr:tur-erdos-stone-paper {level=4}
Leggi Erdős e Stone [@erdosstone1946]. Enuncia la dimensione delle parti che la loro dimostrazione trova come funzione di $n$ e spiega perché cresce.
:::

::: exercise exr:tur-andrasfai-paper {level=4}
Leggi Andrásfai, Erdős e Sós [@andrasfai1974]. Enuncia il loro teorema per $K_{r+1}$ e descrivi i grafi che mostrano che la stima è ottimale.
:::

::: exercise exr:tur-motzkin-straus-paper {level=4}
Leggi Motzkin e Straus [@motzkin1965]. Confronta la loro dimostrazione con quella dell'@exr:tur-motzkin-straus e trova che cosa dicono sui punti in cui si raggiunge il massimo.
:::

::: exercise exr:tur-kst-paper {level=4}
Leggi Kővári, Sós e Turán [@kovari1954]. Enuncia la loro stima sul numero di 1 in una matrice $m \times n$ di 0 e 1 senza un blocco $s \times t$ di 1 e deducine il @thm:tur-kst.
:::
