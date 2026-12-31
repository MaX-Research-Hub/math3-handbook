---
title: Esercizi
source: content/G6-riemann-surfaces/02-branched-coverings/exercises.md
source_hash: "5e6f0159"
translator: agent
reviewed_by: ""
---

::: exercise exr:brc-rational-degree {level=1}
Sia $f(z) = (z^3 - 1)/(z^2 + 1)$ su $\mathbb{P}^1$.

1. Trova $\deg f$ con la @prop:brc-rational-degree.
2. Trova la fibra $f^{-1}(\infty)$ e le sue molteplicità, e verifica che hanno somma $\deg f$.
:::

::: exercise exr:brc-joukowski {level=1}
Sia $f(z) = z + 1/z$ su $\mathbb{P}^1$.

1. Trova $\deg f$, i suoi punti di ramificazione e i suoi punti di diramazione.
2. Verifica l'@eq:brc-riemann-hurwitz per $f$.
:::

::: exercise exr:brc-sextic {level=1}
Sia $X$ la superficie di equazione $y^2 = x^6 - 1$. Trova i punti di diramazione di $x \colon X \to \mathbb{P}^1$, i punti di $X$ sopra $\infty$ e il genere di $X$.
:::

::: exercise exr:brc-degree-one {level=1}
1. Dimostra che un'applicazione olomorfa di grado $1$ tra superfici di Riemann compatte è biolomorfa.
2. Dimostra che non esiste un'applicazione olomorfa non costante da $\mathbb{P}^1$ a un toro $\mathbb{C} / \Lambda$.
:::

::: exercise exr:brc-fibre-count {level=2}
Sia $f \colon X \to Y$ un rivestimento ramificato di grado $n$.

1. Dimostra che la fibra sopra $q$ ha $n - \sum_{p \in f^{-1}(q)} (e_p - 1)$ punti.
2. Dimostra che ogni $q \in Y$ ammette un intorno $V$ tale che ogni fibra sopra $V$ ha almeno tanti punti quanti ne ha la fibra sopra $q$.
:::

::: exercise exr:brc-trigonal {level=2}
Sia $X$ la superficie di equazione $y^3 = x^4 - 1$. Trova le molteplicità di $x \colon X \to \mathbb{P}^1$ sopra le quattro radici di $x^4 = 1$ e sopra $\infty$, e dimostra che $X$ ha genere $3$.
:::

::: exercise exr:brc-fermat-quotient {level=2}
Sia $C_d$ la curva di Fermat $x^d + y^d = z^d$, e sia $G$ il gruppo delle applicazioni $(x : y : z) \mapsto (a x : b y : z)$ con $a^d = b^d = 1$.

1. Dimostra che $G$ ha ordine $d^2$ e agisce su $C_d$, e che $(x : y : z) \mapsto (x^d : z^d)$ è costante sulle sue orbite.
2. Trova i punti di $C_d$ con stabilizzatore non banale e la segnatura dell'azione.
3. Trova il genere di $C_d$ con l'@eq:brc-quotient-rh.
:::

::: exercise exr:brc-cubic-monodromy {level=2}
Sia $f(z) = z^3 - 3z$ su $\mathbb{P}^1$.

1. Trova i punti di ramificazione di $f$, con le loro molteplicità, e i suoi punti di diramazione.
2. Con punto base $0$, dimostra che le monodromie locali nei due punti di diramazione finiti sono trasposizioni, e che il loro prodotto è un $3$-ciclo. Quale permutazione è $\sigma_\infty$?
:::

::: exercise exr:brc-wp-prime {level=2}
Sia $E = \mathbb{C}/\Lambda$, e considera $\wp'$ come un'applicazione $E \to \mathbb{P}^1$.

1. Dimostra che $\deg \wp' = 3$, e trova $e_0$.
2. Dimostra con l'@eq:brc-riemann-hurwitz che gli altri punti di ramificazione aggiungono $4$ alla somma, e che sono gli zeri di $\wp''$, con $e_p - 1$ pari all'ordine dello zero.
:::

::: exercise exr:brc-equal-genus {level=2}
Sia $f \colon X \to Y$ un rivestimento ramificato tra superfici di Riemann compatte di genere $g$.

1. Dimostra che se $g \ge 2$, allora $f$ è biolomorfa.
2. Dimostra che se $g = 1$, allora $f$ non ha punti di ramificazione.
3. Dai un esempio di applicazione con $g = 0$ e $\deg f = 2$.
:::

::: exercise exr:brc-cells {level=3}
Questo esercizio dimostra il @thm:brc-riemann-hurwitz in un secondo modo, usando G5 al posto di una triangolazione riportata su $X$. Sia $D_b$ un disco chiuso piccolo e disgiunto attorno a ogni punto di diramazione $b \in B$, come nell'@eq:brc-over-disc.

1. Sia $Y'$ l'insieme $Y$ privato degli interni dei $D_b$, e sia $X' = f^{-1}(Y')$. Dimostra che $f \colon X' \to Y'$ è un rivestimento a $n$ fogli.
2. Dimostra che $\chi(Y') = 2 - 2h - |B|$ e $\chi(X') = 2 - 2g - |f^{-1}(B)|$.
3. Usa la @prop:cell-covering-euler per dimostrare l'@eq:brc-riemann-hurwitz.
:::

::: exercise exr:brc-plane-curve {level=3}
Completa i dettagli della dimostrazione della @prop:brc-plane-curve-genus.

1. Dimostra che $O$ e le coordinate possono essere scelte in modo che $O \notin C$ e $(1 : 0)$ non sia un punto di diramazione di $\pi$.
2. Dimostra che $G = F_y / z^{d-1}$ è una funzione meromorfa su $C$ con un polo di ordine $d - 1$ in ogni punto sopra $(1 : 0)$.
3. Dimostra che in un punto $p$ di $C$ con $z \ne 0$, l'ordine di $G$ è $e_p - 1$.
4. Spiega perché $G$ ha tanti zeri quanti poli, contati con l'ordine.
:::

::: exercise exr:brc-genus-two {level=3}
Sia $X$ di genere $2$.

1. Dimostra che un automorfismo di $X$ di ordine primo $p$ ha al massimo $2 + 4/(p - 1)$ punti fissi, quindi al massimo $6$.
2. Sia $X$ la superficie di equazione $y^2 = x(x^4 - 1)$, e sia $\varphi(x, y) = (i x, e^{\pi i / 4} y)$. Dimostra che $\varphi$ è un automorfismo di $X$ di ordine $8$, con $\varphi^4 = \iota$.
3. Trova la segnatura dell'azione di $\langle \varphi \rangle$, e verifica l'@eq:brc-quotient-rh.
:::

::: exercise exr:brc-hurwitz-next {level=3}
Sia $G$ un gruppo che agisce su una superficie di genere $g \ge 2$ con $|G| < 84 (g - 1)$. Dimostra che $|G| \le 48 (g - 1)$, e trova le segnature con $|G| = 48 (g - 1)$ e $|G| = 40 (g - 1)$.
:::

::: exercise exr:brc-hurwitz1891 {level=4 source=hurwitz1891a}
Hurwitz contò i rivestimenti ramificati di $\mathbb{P}^1$ con punti di diramazione assegnati contando le liste di permutazioni.

1. Sia $B$ un insieme finito e non vuoto. Dimostra che esiste un rivestimento ramificato di grado $2$ con luogo di diramazione esattamente $B$ se e solo se $|B|$ è pari, e che è unico.
2. Sia $B$ un insieme di quattro punti. Conta le liste di quattro trasposizioni in $S_3$ con prodotto $1$ che generano un gruppo transitivo. Dimostra che, a meno di isomorfismi, esistono $4$ rivestimenti di grado $3$ con un punto di ramificazione semplice sopra ogni punto di $B$.
3. Trova il genere di questi rivestimenti.
:::

::: exercise exr:brc-macbeath1965 {level=4 source=macbeath1965}
Un gruppo di Hurwitz è un gruppo finito $G \ne 1$ generato da $a$ e $b$ con $a^2 = b^3 = (ab)^7 = 1$.

1. Dimostra che un gruppo di Hurwitz coincide con il suo sottogruppo commutatore.
2. Usa il @thm:brc-existence per dimostrare che un gruppo di Hurwitz $G$ agisce su una superficie di Riemann compatta di genere $1 + |G|/84$.
3. Il gruppo $\operatorname{PSL}(2, \mathbb{F}_8)$ è un gruppo di Hurwitz di ordine $504$. Trova il genere della sua superficie.
:::

::: exercise exr:brc-compute {level=2 compute=true}
Con il pacchetto Go `monodromy`, segui le radici di $y^2 = x^5 - 1$ e di $x^4 + y^4 = 1$ lungo lacci standard attorno ai loro punti di diramazione. Riporta le monodromie locali, verifica che il loro prodotto sia $1$, e calcola i generi con l'@alg:brc-genus.
:::

::: exercise exr:brc-lean-klein {level=2 lean=true}
La quartica di Klein ha $168$ automorfismi, e sopra i tre punti di diramazione del quoziente si trovano $84$, $56$ e $24$ punti con $e = 2$, $3$ e $7$. Verifica il conto di Riemann-Hurwitz $2 \cdot 3 - 2 = 168 \cdot (-2) + 84 \cdot 1 + 56 \cdot 2 + 24 \cdot 6$ in Lean con `norm_num`.

```lean
import Mathlib.Tactic.NormNum

example : (2 * 3 - 2 : ℤ) = 168 * (-2) + 84 * 1 + 56 * 2 + 24 * 6 := by
  sorry
```
:::
