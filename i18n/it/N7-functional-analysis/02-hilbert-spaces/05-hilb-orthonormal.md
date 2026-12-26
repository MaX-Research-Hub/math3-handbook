---
title: Basi ortonormali
source: content/N7-functional-analysis/02-hilbert-spaces/05-hilb-orthonormal.md
source_hash: "ccddbdc9"
translator: agent
reviewed_by: ""
---

In $\ell^2$ i vettori unitari $e_1, e_2, \ldots$ sono ortonormali, e ogni $x \in \ell^2$ è la somma $\sum_k x_k e_k$, con $x_k = \langle e_k, x \rangle$. Per $x = (2^{-k})_{k \ge 1}$ la somma parziale $S_N = \sum_{k \le N} 2^{-k} e_k$ ha errore
$$ \lVert x - S_N \rVert^2 = \sum_{k > N} 4^{-k} = \frac{4^{-N}}{3} , $$
che tende a $0$. Senza $e_1$ il sistema è comunque ortonormale, ma la somma dei quadrati dei coefficienti di $x$ scende a $\frac{1}{12} < \lVert x \rVert^2$. Questa sezione mostra quali sistemi ortonormali sviluppano ogni vettore, e che ogni spazio di Hilbert ne ha uno.

## Disuguaglianza di Bessel e serie

Una famiglia $(e_i)_{i \in I}$ in uno spazio con prodotto scalare è [[orthonormal|ortonormale]] se $\langle e_i, e_j \rangle$ vale $1$ per $i = j$ e $0$ per $i \ne j$. Per numeri $t_i \ge 0$, la somma $\sum_{i \in I} t_i$ è l'estremo superiore delle somme sui sottoinsiemi finiti di $I$. Se questa somma è finita, allora i $t_i$ non nulli sono al più un'infinità numerabile, poiché per ogni $n$ solo un numero finito di $t_i$ supera $\frac1n$.

::: proposition prop:hilb-bessel (Disuguaglianza di Bessel per famiglie)
Sia $(e_i)_{i \in I}$ una famiglia ortonormale in uno spazio con prodotto scalare $H$. Per ogni $x \in H$,
$$ \sum_{i \in I} |\langle e_i, x \rangle|^2 \le \lVert x \rVert^2 . $$
Quindi i numeri $\langle e_i, x \rangle$ non nulli sono al più un'infinità numerabile.
:::

::: proof
Per ogni insieme finito $F \subseteq I$, l'elenco $(e_i)_{i \in F}$ è ortonormale, e la @prop:cip-bessel dà $\sum_{i \in F} |\langle e_i, x \rangle|^2 \le \lVert x \rVert^2$. La dimostrazione della @prop:cip-bessel vale anche per scalari reali. Prendi l'estremo superiore su $F$.
:::

::: lean prop:hilb-bessel
:::

Ora sommiamo la serie $\sum c_k e_k$ in uno spazio di Hilbert.

::: lemma lem:hilb-series (Serie ortogonali)
Sia $(e_k)_{k \ge 1}$ una successione ortonormale in uno spazio di Hilbert $H$, e $(c_k)$ una successione di scalari. La serie $\sum_k c_k e_k$ converge in $H$ esattamente quando $\sum_k |c_k|^2 < \infty$. Allora $\lVert \sum_k c_k e_k \rVert^2 = \sum_k |c_k|^2$, e la somma non cambia se cambia l'ordine dei termini.
:::

::: proof
Sia $S_n = \sum_{k \le n} c_k e_k$. Per il teorema di Pitagora, $\lVert S_n - S_m \rVert^2 = \sum_{m < k \le n} |c_k|^2$ per $m < n$. Quindi $(S_n)$ è una successione di Cauchy esattamente quando $\sum |c_k|^2 < \infty$. Poiché $H$ è completo, una successione di Cauchy converge. Il quadrato della norma della somma è il limite di $\lVert S_n \rVert^2 = \sum_{k \le n} |c_k|^2$.

Siano $s$ e $s'$ le somme della serie in due ordini diversi. Per ogni $j$, $\langle e_j, s \rangle = c_j = \langle e_j, s' \rangle$, per la continuità del prodotto scalare. Quindi $s - s' \perp e_j$ per ogni $j$. Sia $s$ sia $s'$ sono limiti di combinazioni finite degli $e_k$, quindi per continuità $\langle s - s', s \rangle = \langle s - s', s' \rangle = 0$. Così $\lVert s - s' \rVert^2 = \langle s - s', s \rangle - \langle s - s', s' \rangle = 0$.
:::

::: lean lem:hilb-series
:::

Quindi per una famiglia $(e_i)_{i \in I}$ e $\sum_{i \in I} |c_i|^2 < \infty$, la somma $\sum_{i \in I} c_i e_i$ sui $c_i$ non nulli, che sono al più un'infinità numerabile, ha senso.

## Sistemi ortonormali completi

::: definition def:hilb-complete-system (Sistema ortonormale completo)
Una famiglia ortonormale $(e_i)_{i \in I}$ in uno spazio di Hilbert $H$ è un **sistema ortonormale completo** se l'unico vettore ortogonale a ogni $e_i$ è $0$.
:::

::: lean def:hilb-complete-system
:::

Per la @prop:hilb-perp-perp, la famiglia è completa esattamente quando le combinazioni finite degli $e_i$ sono dense in $H$. Altri nomi sono base ortonormale e base di Hilbert, anche se la maggior parte dei vettori è una somma infinita di multipli degli $e_i$. In $\ell^2$, i vettori unitari formano un sistema ortonormale completo: se $\langle e_k, x \rangle = x_k = 0$ per ogni $k$, allora $x = 0$. La famiglia $e_2, e_3, \ldots$ non è completa, poiché $e_1$ le è ortogonale.

::: theorem thm:hilb-parseval (Identità di Parseval)
Sia $(e_i)_{i \in I}$ una famiglia ortonormale in uno spazio di Hilbert $H$. Le seguenti condizioni sono equivalenti.

1. La famiglia è completa.
2. Ogni $x \in H$ è la somma $x = \sum_{i \in I} \langle e_i, x \rangle e_i$.
3. Ogni $x \in H$ soddisfa $\lVert x \rVert^2 = \sum_{i \in I} |\langle e_i, x \rangle|^2$.
4. Ogni $x, y \in H$ soddisfa $\langle x, y \rangle = \sum_{i \in I} \overline{\langle e_i, x \rangle} \, \langle e_i, y \rangle$.
:::

::: proof
Supponi la 1, e sia $x \in H$. Per la @prop:hilb-bessel e il @lem:hilb-series, la somma $y = \sum_i \langle e_i, x \rangle e_i$ esiste. Per ogni $j$, la continuità del prodotto scalare dà $\langle e_j, y \rangle = \langle e_j, x \rangle$. Quindi $x - y$ è ortogonale a ogni $e_j$, e $x = y$. Questa è la 2.

Supponi la 2. Siano $S_n$ e $T_n$ le somme parziali delle serie di $x$ e $y$, sugli stessi insiemi finiti crescenti di indici, che esauriscono gli indici dei coefficienti non nulli di entrambi. Allora $\langle S_n, T_n \rangle$ è una somma finita dei prodotti $\overline{\langle e_i, x \rangle} \langle e_i, y \rangle$, e tende a $\langle x, y \rangle$. Questa è la 4. La 3 è la 4 con $y = x$. Infine supponi la 3, e sia $x$ ortogonale a ogni $e_i$. Allora $\lVert x \rVert^2 = 0$, quindi la famiglia è completa.
:::

::: lean thm:hilb-parseval
:::

L'uguaglianza nella parte 3, e la sua forma nella parte 4, sono l'**identità di Parseval**. La parte 2 è lo sviluppo di $x$, con i coefficienti di Fourier $\langle e_i, x \rangle$ di A1.

Per una famiglia completa, il teorema e il @lem:hilb-series insieme dicono che l'applicazione $x \mapsto (\langle e_i, x \rangle)_{i \in I}$ è una biiezione lineare da $H$ su $\ell^2(I)$, lo spazio delle famiglie $(c_i)_{i \in I}$ con $\sum |c_i|^2 < \infty$. Conserva i prodotti scalari, per la parte 4. Un'applicazione di questo tipo è unitaria, come in A2.

## Ogni spazio di Hilbert ha un sistema completo

::: proposition prop:hilb-zorn (Esistenza di sistemi completi)
Ogni famiglia ortonormale in uno spazio di Hilbert $H$ fa parte di un sistema ortonormale completo. In particolare, ogni spazio di Hilbert $H \ne \{0\}$ ha un sistema ortonormale completo.
:::

::: proof
Sia $\mathcal{E}$ un insieme ortonormale in $H$. Ordina per inclusione gli insiemi ortonormali che contengono $\mathcal{E}$. L'unione di una catena di insiemi di questo tipo è ortonormale, poiché due suoi vettori qualsiasi appartengono a uno stesso insieme della catena. Per il lemma di Zorn (@thm:fld-zorn) esiste un insieme ortonormale massimale $\mathcal{B} \supseteq \mathcal{E}$. Se $x \ne 0$ fosse ortogonale a tutti gli elementi di $\mathcal{B}$, allora $\mathcal{B} \cup \{ x / \lVert x \rVert \}$ sarebbe un insieme ortonormale più grande. Quindi $\mathcal{B}$ è completo. Per $H \ne \{0\}$, parti da $\mathcal{E} = \{ x / \lVert x \rVert \}$ con $x \ne 0$ qualsiasi.
:::

::: lean prop:hilb-zorn
:::

La dimostrazione non dà una formula. In pratica un sistema completo si ottiene dal processo di Gram-Schmidt. Siano $x_1, x_2, \ldots$ vettori linearmente indipendenti le cui combinazioni finite sono dense in $H$. Il processo di Gram-Schmidt (@alg:cip-gram-schmidt) dà una successione ortonormale $(e_n)$ con $\operatorname{span}\{e_1, \dots, e_n\} = \operatorname{span}\{x_1, \dots, x_n\}$ per ogni $n$. Quindi le combinazioni finite degli $e_n$ sono dense, e $(e_n)$ è completa.

## I polinomi di Legendre

Prendi $x^0, x^1, x^2, \ldots$ in $L^2[-1, 1]$. Il processo di Gram-Schmidt senza divisioni dà polinomi ortogonali $v_0, v_1, v_2, \ldots$, dove $v_n$ è $x^n$ più termini di grado inferiore. I polinomi di grado inferiore a $n$ formano lo spazio generato da $v_0, \dots, v_{n-1}$, quindi $v_n$ è ortogonale a ciascuno di loro. Questa proprietà determina $v_n$ a meno di uno scalare. Sia $w$ un polinomio di grado al più $n$ ortogonale ai polinomi di grado inferiore a $n$, e sia $c$ il suo coefficiente di $x^n$. Allora $w - c v_n$ ha grado inferiore a $n$ ed è ortogonale a se stesso, quindi $w = c v_n$.

Il polinomio $v_n$ cambia segno in $n$ punti di $(-1, 1)$. Se cambiasse segno solo in $t_1, \dots, t_k$ con $k < n$, allora $v_n (x - t_1) \cdots (x - t_k)$ avrebbe segno costante e integrale non nullo, in contraddizione con $v_n \perp (x - t_1) \cdots (x - t_k)$. Quindi tutte le radici di $v_n$ stanno in $(-1, 1)$ e $v_n(1) > 0$. Il polinomio di Legendre $P_n$ è $v_n / v_n(1)$. Il riquadro sinistro della @fig:hilb-legendre mostra $P_0, \dots, P_5$. Per esempio, $v_2 = x^2 - \frac13$ dà $P_2 = \frac12 (3 x^2 - 1)$, e la funzione Go qui sotto dà $P_4 = \frac18 (35 x^4 - 30 x^2 + 3)$. Le norme sono $\lVert P_n \rVert^2 = \frac{2}{2n + 1}$. Vedi anche N4 e C1, dove la formula di Rodrigues dà queste norme e una formula ricorsiva (@thm:frob-legendre-orthogonal, @eq:frob-legendre-norm, @eq:bap-legendre).

::: algorithm alg:hilb-gram-schmidt (Gram-Schmidt sui monomi)
1. dato $n$
2. per $k = 0, \dots, n$
3. | sia $w = x^k$
4. | per $j = 0, \dots, k - 1$
5. | | sia $w = w - \frac{\langle v_j, w \rangle}{\langle v_j, v_j \rangle} v_j$
6. | sia $v_k = w$
7. restituisci $v_0, \dots, v_n$
:::

I prodotti scalari $\langle x^i, x^j \rangle$ sono frazioni, quindi la funzione Go lavora con frazioni esatte. Un polinomio è l'elenco dei suoi coefficienti dal termine costante in poi.

```go file=examples/N7/hilbert/hilbert.go region=gram-schmidt
for k := 0; k <= n; k++ {
    w := make([]*big.Rat, k+1) // w = x^k
    for i := range w {
        w[i] = new(big.Rat)
    }
    w[k].SetInt64(1)
    for _, u := range v {
        c := new(big.Rat).Quo(Inner(u, w), Inner(u, u))
        for i := range u { // w = w - c u
            w[i].Sub(w[i], new(big.Rat).Mul(c, u[i]))
        }
    }
    v = append(v, w)
}
```

::: proposition prop:hilb-legendre (Il sistema di Legendre è completo)
Le funzioni $q_n = v_n / \lVert v_n \rVert$, $n \ge 0$, formano un sistema ortonormale completo di $L^2[-1, 1]$.
:::

::: proof
I $v_n$ sono ortogonali, quindi i $q_n$ sono ortonormali. Lo spazio generato da $q_0, \dots, q_n$ è lo spazio generato da $1, x, \dots, x^n$, quindi le combinazioni finite dei $q_n$ sono i polinomi. Sia $f \in L^2[-1, 1]$ e $\varepsilon > 0$. Per il @thm:lsp-dense esiste una funzione continua $g$ su $[-1, 1]$ con $\lVert f - g \rVert_2 < \varepsilon$. Prendi $g$ a supporto compatto in $\mathbb{R}$ e restringila a $[-1, 1]$. Per il teorema di Weierstrass (@thm:sw-weierstrass) esiste un polinomio $p$ con $|g - p| < \varepsilon$ su $[-1, 1]$, quindi $\lVert g - p \rVert_2 \le \sqrt2 \, \varepsilon$. Quindi i polinomi sono densi, e il sistema è completo.
:::

::: lean prop:hilb-legendre
:::

Dalle norme dei $P_n$, $q_n = \sqrt{(2n + 1)/2} \, P_n$.

::: example ex:hilb-legendre-abs (La serie di Legendre di $|x|$)
Sia $f(x) = |x|$. Il suo coefficiente su $P_n$ è $a_n = \langle P_n, f \rangle / \lVert P_n \rVert^2 = \frac{2n + 1}{2} \int_{-1}^{1} P_n f$. Poiché $f$ è pari, $a_n = 0$ per $n$ dispari. Per esempio
$$ a_0 = \frac12 \int_{-1}^{1} |x| \, dx = \frac12 , \qquad a_2 = \frac52 \cdot 2 \int_0^1 \frac{3 x^3 - x}{2} \, dx = \frac58 . $$
Quindi la proiezione sui polinomi di grado al più $2$ è $\frac12 + \frac58 \cdot \frac12 (3 x^2 - 1) = \frac{3}{16} + \frac{15}{16} x^2$, il $p$ dell'@ex:hilb-best-quadratic, senza sistema lineare. I coefficienti successivi sono $a_4 = -\frac{3}{16}$, $a_6 = \frac{13}{128}$, $a_8 = -\frac{17}{256}$ e $a_{10} = \frac{49}{1024}$.

La proiezione $p_n$ sui polinomi di grado al più $n$ ha $\lVert f - p_n \rVert^2 = \frac23 - \sum_{k \le n} a_k^2 \lVert P_k \rVert^2$, per il @thm:hilb-decomposition. Quindi
$$ \lVert f - p_0 \rVert^2 = \frac23 - \frac14 \cdot 2 = \frac16 , \qquad \lVert f - p_2 \rVert^2 = \frac16 - \frac{25}{64} \cdot \frac25 = \frac{1}{96} . $$
Gli stessi passaggi danno $\frac{1}{384}$ per $n = 4$ e $\frac{147}{524288}$ per $n = 10$, quindi $\lVert f - p_{10} \rVert \approx 0.0167$. Per il @thm:hilb-parseval, gli errori tendono a $0$.
:::

Gli altri due riquadri della @fig:hilb-legendre mostrano le proiezioni $p_2$, $p_4$ e $p_{10}$, e gli errori per $n = 0, 2, \dots, 10$. L'errore è massimo vicino al punto angoloso di $|x|$ in $0$.

::: figure fig:hilb-legendre {fig=n7-hilb-legendre width=0.95}
A sinistra: i polinomi di Legendre $P_0, \dots, P_5$ su $[-1, 1]$. Il polinomio $P_n$ ha $n$ radici in $(-1, 1)$, e $P_n(1) = 1$. Al centro: la funzione $|x|$ (nero) e le sue proiezioni $p_2$, $p_4$ e $p_{10}$ sui polinomi di grado al più $2$, $4$ e $10$. A destra: l'errore $\lVert |x| - p_n \rVert_2$ per $n = 0, 2, \dots, 10$, da $\frac{1}{\sqrt 6} \approx 0.408$ a $0.0167$.
:::

## Spazi di Hilbert separabili

Uno spazio di Hilbert con un sottoinsieme numerabile denso (@def:mtop-separable) è uno **spazio di Hilbert separabile**. Gli spazi $\mathbb{K}^n$, $\ell^2$ e $L^2[-1, 1]$ sono separabili.

::: theorem thm:hilb-separable (Spazi di Hilbert separabili)
Sia $H$ uno spazio di Hilbert. Allora $H$ è separabile esattamente quando ha un sistema ortonormale completo al più numerabile. In questo caso esiste un'applicazione unitaria da $H$ su $\mathbb{K}^n$ per qualche $n$, o su $\ell^2$.
:::

::: lean thm:hilb-separable
:::

L'@exr:hilb-separable dà la dimostrazione. Per un verso si applica il processo di Gram-Schmidt a una successione densa. Per l'altro si usano le combinazioni finite degli $e_k$ con coefficienti razionali.

Quindi a meno di un'applicazione unitaria esiste un solo spazio di Hilbert separabile di dimensione infinita, $\ell^2$. Gli spazi $L^2[-1, 1]$, $L^2[0, 1]$ e $H_0^1$ sono tutti copie di $\ell^2$. Per $H_0^1$, l'applicazione $f \mapsto f'$ è un'isometria in $L^2[0, 1]$, quindi $H_0^1$ è separabile.

::: check chk:hilb-orthonormal
1. La serie $\sum_k \frac1k e_k$ converge in $\ell^2$? Converge $\sum_k \frac{1}{\sqrt k} e_k$?
2. Trova il coefficiente di $P_1$ nella serie di Legendre di $e^x$ su $[-1, 1]$.
3. Sia $(e_k)$ un sistema ortonormale completo, e $x = \sum_k c_k e_k$, $y = \sum_k d_k e_k$. Dai una formula per $\lVert x - y \rVert^2$ in funzione dei $c_k$ e dei $d_k$.
:::
