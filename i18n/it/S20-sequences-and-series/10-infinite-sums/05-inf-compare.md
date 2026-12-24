---
title: "Termini positivi e confronto"
source: content/S20-sequences-and-series/10-infinite-sums/05-inf-compare.md
source_hash: "3227ce4a"
translator: agent
reviewed_by: ""
---

Quando tutti i termini di una serie sono positivi, le somme parziali possono solo crescere. Allora i casi sono solo due: le somme parziali superano ogni numero, oppure restano sotto un limite. Questa sezione mostra che nel secondo caso la serie ha una somma. Poi confronta le serie tra loro.

## Somme parziali limitate

Se $a_k \ge 0$ per ogni $k$, allora $S_{n+1} = S_n + a_{n+1} \ge S_n$. Quindi le somme parziali non decrescono mai: formano una successione non decrescente. È una richiesta più debole di «crescente» nel senso della @def:npt-monotone, perché un termine $a_{n+1} = 0$ dà $S_{n+1} = S_n$. Le somme parziali non possono saltare come nella @sec:inf-no-sum.

::: theorem thm:inf-bounded (Somme parziali limitate)
Sia $a_k \ge 0$ per ogni $k$. Se esiste un numero $M$ tale che $S_n \le M$ per ogni $n$, allora la serie $a_1 + a_2 + \dots$ ha una somma $S$, e $S \le M$.
:::

::: proof
Costruiamo intervalli chiusi $[L_0, R_0]$, $[L_1, R_1]$, $\dots$, ciascuno contenuto nel precedente e largo la metà. Ogni intervallo ha due proprietà: qualche somma parziale è maggiore o uguale al suo estremo sinistro, e nessuna somma parziale supera il suo estremo destro. Il primo intervallo è $[S_1, M]$. Se $[L, R]$ è stato costruito, sia $c = \frac{L + R}{2}$ il suo punto medio. Se qualche somma parziale è maggiore o uguale a $c$, l'intervallo successivo è $[c, R]$. Altrimenti è $[L, c]$. In entrambi i casi le due proprietà valgono ancora.

Le ampiezze sono $\frac{M - S_1}{2^j}$ e diventano piccole quanto si vuole. Per il @rem:rexp-complete, esattamente un numero reale $S$ appartiene a tutti gli intervalli. Sta in $[S_1, M]$, quindi $S \le M$.

Ora sia $\varepsilon > 0$. Scegliamo $j$ tale che l'ampiezza di $[L_j, R_j]$ sia minore di $\varepsilon$. Qualche somma parziale $S_N$ è maggiore o uguale a $L_j$. Le somme parziali non decrescono mai, quindi $S_n \ge L_j$ per ogni $n \ge N$. Inoltre $S_n \le R_j$. Quindi sia $S_n$ sia $S$ stanno in $[L_j, R_j]$, e $|S_n - S| < \varepsilon$ per ogni $n \ge N$.
:::

La dimostrazione si basa sul @rem:rexp-complete, che S18 ha accettato senza dimostrarlo. Senza questo fatto il teorema non vale: in un mondo di sole frazioni, una serie di frazioni con somme parziali limitate può non avere per somma una frazione. Le cifre decimali di $\sqrt2$ ne danno un esempio: $1 + 0.4 + 0.01 + 0.004 + \dots$

## Quadrati al denominatore

::: example ex:inf-squares (Un limite per i quadrati)
Prendiamo la serie $1 + \frac14 + \frac19 + \frac1{16} + \dots = \sum_{k=1}^{\infty} \frac1{k^2}$. Per $k \ge 2$, $k^2 > k(k - 1)$, quindi
$$ \frac1{k^2} < \frac1{k(k - 1)} = \frac1{k - 1} - \frac1k. $$
Il secondo membro è una differenza di termini vicini, quindi la sua somma è telescopica (@thm:sig-telescope). La @fig:inf-squares confronta i due tipi di termini. Per $n \ge 2$,
$$ S_n = 1 + \sum_{k=2}^{n} \frac1{k^2} < 1 + \sum_{k=2}^{n} \left(\frac1{k - 1} - \frac1k\right) = 1 + 1 - \frac1n = 2 - \frac1n < 2. $$
I termini sono positivi, quindi per il @thm:inf-bounded la serie ha una somma, e la somma è minore o uguale a 2.
:::

::: figure fig:inf-squares {fig=s20-inf-squares width=0.7}
Le barre $\frac1{k^2}$ per $k = 2, \dots, 10$, in scuro, dentro le barre chiare $\frac1{k(k - 1)}$. Le barre chiare hanno somma minore di 1, quindi anche quelle scure.
:::

La dimostrazione dà un limite, ma non la somma. Trovare la somma fu un problema famoso, oggi chiamato problema di Basilea. Jakob, Johann e Daniel Bernoulli ci provarono senza successo. Eulero lo risolse nel 1735 [@oconnor1998e]:
$$ 1 + \frac14 + \frac19 + \frac1{16} + \dots = \frac{\pi^2}{6} \approx 1.6449. $$

| $n$ | 1 | 2 | 5 | 10 | 100 | 1000 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $S_n$ | $1$ | $1.25$ | $1.4636$ | $1.5498$ | $1.6350$ | $1.6439$ |
| $2 - \frac1n$ | $1$ | $1.5$ | $1.8$ | $1.9$ | $1.99$ | $1.999$ |

La @fig:inf-basel mostra le somme parziali e i limiti per i primi 20 valori di $n$.

::: figure fig:inf-basel {fig=s20-inf-basel width=0.65}
Le somme parziali di $\sum \frac1{k^2}$ per $n = 1, \dots, 20$ (punti scuri) e i limiti $2 - \frac1n$ (punti vuoti). I punti scuri salgono verso la linea tratteggiata a $\frac{\pi^2}{6} \approx 1.645$, e i limiti salgono verso 2.
:::

## La serie di e

In S18 abbiamo incontrato un'altra serie a termini positivi. Sia $s_j = 1 + 1 + \frac1{2!} + \dots + \frac1{j!}$. Per il @thm:enum-series, $s_j < e \le s_j + \frac{1}{j! \cdot j}$. Quindi $|s_j - e| \le \frac1{j! \cdot j} \le \frac1j$, e le somme parziali si stabilizzano vicino a $e$:
$$ 1 + 1 + \frac1{2!} + \frac1{3!} + \frac1{4!} + \dots = e. $$
Le somme parziali si avvicinano in fretta. Undici termini, fino a $\frac1{10!}$, danno $e$ con sette cifre decimali, $2.7182818$.

## Il criterio di confronto

Il limite per i quadrati confrontava una serie con un'altra, termine per termine. La stessa idea funziona in generale.

::: theorem thm:inf-compare (Criterio di confronto)
Sia $0 \le a_k \le b_k$ per ogni $k$.

1. Se $\sum b_k$ ha una somma, allora $\sum a_k$ ha una somma.
2. Se $\sum a_k$ diverge, allora $\sum b_k$ diverge.
:::

::: proof
Siano $S_n$ e $T_n$ le somme parziali di $\sum a_k$ e $\sum b_k$. Allora $S_n \le T_n$ per ogni $n$.

1. Sia $B$ la somma di $\sum b_k$. Per prima cosa, $T_m \le B$ per ogni $m$. Se $T_m > B$ per un certo $m$, allora $T_n \ge T_m$ per $n \ge m$, perché le $T_n$ non decrescono mai. Allora per la tolleranza $T_m - B$ nessun $N$ funziona, e questo è impossibile. Quindi $S_n \le T_n \le B$ per ogni $n$, e il @thm:inf-bounded dà una somma a $\sum a_k$.
2. Se $\sum b_k$ avesse una somma, la parte 1 darebbe una somma a $\sum a_k$.
:::

::: example ex:inf-compare (Due confronti)
Per ogni $k \ge 1$, $\sqrt{k} \le k$, quindi $\frac1{\sqrt k} \ge \frac1k$. La serie armonica diverge, quindi per la parte 2 anche la serie $\sum \frac1{\sqrt k}$ diverge. La sua somma parziale $S_{100}$ è circa $18.59$.

Per ogni $k \ge 1$, $\frac1{2^k + 1} < \frac1{2^k}$. La serie di Zenone ha una somma, quindi per la parte 1 anche la serie $\sum \frac1{2^k + 1}$ ha una somma, e la somma è minore di 1.
:::

::: pitfall pit:inf-wrong-way (Un confronto nel verso sbagliato)
Minh dice: «$\frac1{k^2} \le \frac1k$, e la serie armonica diverge, quindi $\sum \frac1{k^2}$ diverge». Qui il criterio di confronto non dice niente. Una serie minore di una serie divergente può avere una somma, come mostra l'@ex:inf-squares. Per dimostrare che una serie diverge, metti sotto una serie divergente. Per dimostrare che ha una somma, metti sopra una serie che ha una somma.
:::

::: check chk:inf-compare
1. Dimostra che le somme parziali di $\sum_{k=1}^{\infty} \frac1{k^3}$ sono minori di 2. La serie ha una somma?
2. $\sum_{k=1}^{\infty} \frac{1}{10^k + k}$ ha una somma? Confrontala con una serie la cui somma conosci.
3. $\sum_{k=1}^{\infty} \frac{2}{k}$ ha una somma? Spiega perché.
4. Calcola $s_4 = 1 + 1 + \frac1{2!} + \frac1{3!} + \frac1{4!}$ come frazione, e ricava dal @thm:enum-series l'intervallo per $e$.
:::
