---
title: Esercizi
source: content/G5-algebraic-topology/04-covering-spaces/exercises.md
source_hash: "1383729d"
translator: agent
reviewed_by: ""
---

::: exercise exr:covr-square-map {level=1}
Sia $p_2(z) = z^2$ sulla circonferenza unitaria $S^1 \subseteq \mathbb{C}$. Per $w \in S^1$, dimostra che $U = S^1 \setminus \{ -w \}$ è uniformemente rivestito e scrivi le sue due fogli e l'inversa di $p_2$ su ognuna di esse. Poi trova i sollevamenti da $1$ dei lacci $\omega_1$ e $\omega_2$ e di' quale di essi è un laccio.
:::

::: exercise exr:covr-deck-line {level=1}
Sia $\varphi$ una trasformazione di rivestimento di $p \colon \mathbb{R} \to S^1$. Dimostra che $\varphi(x) - x$ è un numero intero per ogni $x$ e che non dipende da $x$. Concludi che $\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$ e verifica che l'isomorfismo del @thm:covr-deck-group manda la classe di grado $n$ nella traslazione di $n$.
:::

::: exercise exr:covr-torus-six {level=1}
Sia $f \colon T^2 \to T^2$ l'applicazione indotta su $T^2 = \mathbb{R}^2 / \mathbb{Z}^2$ da $(x, y) \mapsto (2 x, 3 y)$. Dimostra che $f$ è ben definita ed elenca i punti della fibra sulla classe di $(0, 0)$. Dimostra che $f$ è un rivestimento a $6$ fogli. Calcola $f_* \colon \mathbb{Z}^2 \to \mathbb{Z}^2$ e verifica la @prop:covr-sheets.
:::

::: exercise exr:covr-lean-line {level=1 lean=true}
Dimostra in Lean che l'applicazione $\mathbb{R} \to \mathbb{R} / \mathbb{Z}$ è un rivestimento. In Mathlib, `AddCircle (1 : ℝ)` è il quoziente di $\mathbb{R}$ per il sottogruppo $\mathbb{Z}$, la coercizione `(↑)` è l'applicazione quoziente e `IsCoveringMap` è la @def:covr-covering.

```lean
import Mathlib.Topology.Covering.AddCircle
import Mathlib.Topology.Instances.AddCircle.Real

example : IsCoveringMap ((↑) : ℝ → AddCircle (1 : ℝ)) := by
  sorry
```
:::

::: exercise exr:covr-simply-connected-trivial {level=2}
Sia $X$ semplicemente connesso e localmente connesso per archi e sia $p \colon \tilde{X} \to X$ un rivestimento. Dimostra che ogni componente per archi di $\tilde{X}$ è aperta e che $p$ la manda omeomorficamente su $X$. Concludi che $\tilde{X}$ è isomorfo a un rivestimento banale $X \times D \to X$ con $D$ discreto.
:::

::: exercise exr:covr-rpn-torus {level=2}
Sia $n \ge 2$. Dimostra che ogni applicazione $\mathbb{R}P^n \to S^1 \times S^1$ è nullomotopa. Poi trova un'applicazione $S^1 \times S^1 \to \mathbb{R}P^2$ che non è nullomotopa e dimostra che non lo è.
:::

::: exercise exr:covr-seven-covers {level=2}
Usa il @cor:covr-permutations per elencare, a meno di isomorfismo, i rivestimenti connessi a $3$ fogli della figura a otto, con coppie $(\sigma, \tau)$ di permutazioni di $\{ 1, 2, 3 \}$. Dimostra che ce ne sono sette. Quali di essi sono normali? Per ognuno, determina il numero di sottogruppi di $F_2$ nella sua classe di coniugazione e verifica che questi numeri danno $13$.
:::

::: exercise exr:covr-lens-higher {level=2}
Sia $n \ge 2$, $m \ge 2$ e siano $r_1, \dots, r_n$ interi primi con $m$. Supponi che $\mathbb{Z}/m$ agisca su $S^{2n - 1} \subseteq \mathbb{C}^n$ con $k \cdot (z_1, \dots, z_n) = (\zeta^{k r_1} z_1, \dots, \zeta^{k r_n} z_n)$, con $\zeta = e^{2 \pi i / m}$. Dimostra che lo spazio delle orbite ha gruppo fondamentale $\mathbb{Z}/m$. Quanti rivestimenti connessi per archi ha, a meno di isomorfismo?
:::

::: exercise exr:covr-torus-klein {level=2}
Sia $G$ il gruppo dell'@ex:covr-klein. Dimostra che le applicazioni $a^m b^{2 k}$ sono le traslazioni dei vettori $(m, 2 k)$ e che formano un sottogruppo normale $G_0$ di indice $2$ in $G$. Dimostra che $\mathbb{R}^2 / G_0$ è un toro e che l'applicazione indotta $\mathbb{R}^2 / G_0 \to \mathbb{R}^2 / G$ è un rivestimento a $2$ fogli. A quale sottogruppo di $\pi_1(K)$ corrisponde?
:::

::: exercise exr:covr-sheets-divide {level=2}
Sia $X$ connesso per archi e localmente connesso per archi. Siano $p \colon \tilde{X} \to X$ e $p' \colon \tilde{X}' \to X$ rivestimenti con $\tilde{X}$ e $\tilde{X}'$ connessi per archi e sia $r \colon \tilde{X} \to \tilde{X}'$ un'applicazione con $p' \circ r = p$. La fine della dimostrazione del @thm:covr-universal mostra che $r$ è suriettiva ed è un rivestimento. Sia $p$ a $n$ fogli, con $n$ finito. Dimostra che $p'$ ha un numero finito $m$ di fogli e che $r$ ha $n / m$ fogli. Poi trova tutte queste applicazioni $r$ per $p(z) = z^6$ e $p'(z) = z^2$ sulla circonferenza.
:::

::: exercise exr:covr-warsaw {level=3}
Sia $Y \subseteq \mathbb{R}^2$ la circonferenza di Varsavia: la curva sinusoidale chiusa del topologo $\{ (x, \sin(1/x)) : 0 < x \le 1 \} \cup (\{ 0 \} \times [-1, 1])$, con un arco esterno che lo unisce da $(1, \sin 1)$ a $(0, -1)$.

1. Dimostra che $Y$ è connesso per archi ma non localmente connesso per archi.
2. Dimostra che $\pi_1(Y)$ è banale.
3. Trova un'applicazione $f \colon Y \to S^1$ che non ha sollevamento a $\mathbb{R}$ e spiega quale passo della dimostrazione del @thm:covr-lifting-criterion non funziona.
:::

::: exercise exr:covr-orbit-plane {level=3}
Supponi che $\mathbb{Z}$ agisca su $Y = \mathbb{R}^2 \setminus \{ 0 \}$ con $n \cdot (x, y) = (2^n x, 2^{-n} y)$. Dimostra che si tratta di un'azione di tipo rivestimento. Dimostra che lo spazio delle orbite $Y / \mathbb{Z}$ non è di Hausdorff, con le immagini di $(1, 0)$ e $(0, 1)$. Trova $\pi_1(Y / \mathbb{Z}) / q_* \pi_1(Y)$.
:::

::: exercise exr:covr-earring-bouquet {level=3}
Sia $B = \bigvee_{n \ge 1} S^1$ il bouquet di un'infinità numerabile di circonferenze della @def:svk-bouquet, con la topologia di un grafo, e sia $W$ l'orecchino delle Hawaii. Dimostra che $B$ è semilocalmente semplicemente connesso e non è compatto. Dimostra che l'applicazione $B \to W$ che manda la $n$-esima circonferenza su $C_n$ è una biiezione continua ma non un omeomorfismo.
:::

::: exercise exr:covr-rank-covers {level=3}
Sia $X$ un grafo connesso finito con $V$ vertici ed $E$ lati e sia $p \colon \tilde{X} \to X$ un rivestimento connesso a $n$ fogli. Dimostra che $\tilde{X}$ è un grafo con $n V$ vertici ed $n E$ lati, che sono i sollevamenti dei lati di $X$. Deduci dal @cor:svk-graph-rank che un sottogruppo di indice $n$ in un gruppo libero di rango $r$ è libero di rango $n (r - 1) + 1$. Per quali $s$ il gruppo $F_3$ ha un sottogruppo di indice finito libero di rango $s$?
:::

::: exercise exr:covr-hall-general {level=4 source=hall1949}
Sia $s_n(F_k)$ il numero dei sottogruppi di indice $n$ nel gruppo libero $F_k$ di rango $k \ge 1$.

1. Dimostra che $s_n(F_k) = n (n!)^{k - 1} - \sum_{j = 1}^{n - 1} ((n - j)!)^{k - 1} s_j(F_k)$, e verifica che fornisce $s_n(F_1) = 1$.
2. Dimostra che $s_n(F_k) / (n (n!)^{k - 1}) \to 1$ per $n \to \infty$ per $k \ge 2$.
:::

::: exercise exr:covr-stallings-howson {level=4 source=stallings1983}
Siano $H$ e $J$ sottogruppi di indice finito di $F_k$, con grafi piegati $\Gamma_H$ e $\Gamma_J$ dell'@alg:covr-fold. Sia $\Gamma$ il grafo etichettato i cui vertici sono le coppie $(u, v)$, con $u$ vertice di $\Gamma_H$ e $v$ vertice di $\Gamma_J$. Ha una freccia etichettata $x$ da $(u, v)$ a $(u', v')$ quando $\Gamma_H$ ha una freccia etichettata $x$ da $u$ a $u'$ e $\Gamma_J$ ne ha una da $v$ a $v'$.

1. Dimostra che $\Gamma$ è piegato e che una parola ridotta legge un cammino chiuso dal vertice base in $\Gamma$ esattamente quando appartiene a $H \cap J$.
2. Deduci che $H \cap J$ è di indice finito (teorema di Howson).
3. Dimostra che $H$ è un fattore libero di un sottogruppo di indice finito in $F_k$, aggiungendo frecce a $\Gamma_H$ finché diventa un grafo di rivestimento (teorema di Marshall Hall).
:::

::: exercise exr:covr-hall-compute {level=2 compute=true}
Usa le funzioni `HallCounts`, `TransitivePairs` e `CoverClasses` del pacchetto Go `covers`. Calcola $s_n$ per $n \le 10$, e $t_n$ e $c_n$ per $n \le 5$. Verifica che $t_n = (n - 1)! \, s_n$. Per $n = 2, 3, 4$, confronta $c_n$ con il numero dei sottogruppi di indice $n$ e spiega perché $c_n \le s_n$.
:::

::: exercise exr:covr-fold-compute {level=2 compute=true}
Usa la funzione `Fold` del pacchetto Go `covers`, con `A` e `B` per $a^{-1}$ e $b^{-1}$. Piega i sottogruppi $\langle a^2, b^2, a b \rangle$, $\langle a b a^{-1}, b \rangle$ e $\langle a^3, b, a b a^{-1}, a^2 b a^{-2} \rangle$ di $F_2$. Per ognuno, stabilisci se ha indice finito, determina l'indice quando lo ha e verifica se $a b a b$ gli appartiene.
:::
