---
title: La formula di integrazione di Weyl
source: content/G12-lie-groups/09-weyl-formulas/02-wint-integration.md
source_hash: "89dec368"
translator: agent
reviewed_by: ""
---

Una funzione di classe su $G$ è determinata dai suoi valori su $T$. Quindi il suo integrale su $G$ deve essere un integrale su $T$. Ma le classi di coniugio hanno dimensioni diverse. L'applicazione
$$ q \colon G/T \times T \to G , \qquad q(gT, t) = gtg^{-1} , $$
dell'@eq:mtor-q ci dice la dimensione.

## La funzione peso

Per $t \in T$ sia
$$ J(t) = \prod_{\alpha \in \Phi^+} |1 - e^{-\alpha}(t)|^2 = \prod_{\alpha \in \Phi} (1 - e^{\alpha}(t)) . $$ {#eq:wint-density}
I due prodotti coincidono, perché $\overline{e^\alpha(t)} = e^{-\alpha}(t)$. Per il @lem:mtor-regular $J(t) = 0$ esattamente quando $t$ è singolare. Ci serve la massa totale di $J$, e per essa l'identità del denominatore di A9.

::: lemma lem:wint-denominator (Il denominatore sul toro) {lean="none: the statement uses the Weyl denominator, which this library has not defined yet"}
Per $w \in W$ sia $\det(w) = \pm 1$ il determinante di $w$ su $i\mathfrak{t}$. Allora $w\rho - \rho$ è una somma di radici, quindi appartiene a $X^*(T)$, e
$$ \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) = \sum_{w \in W} \det(w)\, e^{w\rho - \rho} \quad \text{su } T , \qquad \int_T J(t) \, dt = |W| . $$ {#eq:wint-denominator}
:::

::: proof
Se $\Phi$ è vuoto, tutti i termini sono $1$. Altrimenti usiamo la @prop:mtor-roots-a9 e il @thm:mtor-weyl-roots per passare al sistema di radici di A9. La riflessione $s_i$ di $\alpha_i$ manda $\alpha_i$ in $-\alpha_i$ e permuta le altre radici positive (@lem:wgrp-simple-permutes). Quindi $s_i\rho = \rho - \alpha_i$, e quindi $\rho(\alpha_i^\vee) = 1$. Le $s_i$ generano $W$, e $W$ permuta le radici, quindi $w\rho - \rho$ è una somma di radici per ogni $w$.

La prima equazione è la @prop:wchf-denominator, moltiplicata per $e^{-\rho}$. Il segno $\varepsilon(w)$ di A9 è $\det(w)$, perché ogni riflessione ha determinante $-1$. Dopo la moltiplicazione tutti e due i membri sono combinazioni di $e^\beta$ con $\beta$ nel reticolo delle radici $\mathbb{Z}\Phi \subseteq X^*(T)$. La regola che manda $e^\beta$ nella funzione $e^\beta$ su $T$ conserva somme e prodotti, quindi l'equazione vale per funzioni su $T$.

Sia $H_\rho \in i\mathfrak{t}$ l'elemento tale che $(H_\rho, H) = \rho(H)$, rispetto al prodotto scalare @eq:mtor-form. Poiché $\rho(\alpha_i^\vee) > 0$ per ogni $i$, appartiene alla camera $C$, quindi solo $w = e$ fissa $\rho$ (@thm:mtor-weyl-roots). Quindi i $|W|$ pesi $w\rho - \rho$ sono distinti. Per pesi diversi $\mu, \nu$ la media di $e^\mu\overline{e^\nu} = e^{\mu - \nu}$ su $T$ è $0$, mentre per $\mu = \nu$ è $1$. Quindi la media del quadrato del modulo della somma è $|W|$, e tale quadrato è $J$.
:::

## La formula

Il gruppo $G$ agisce su $G/T$. Sia $d(gT)$ la misura su $G/T$ che è l'immagine di $dg$ con $G \to G/T$. È invariante e ha massa totale $1$, e
$$ \int_{G/T} F(gT) \, d(gT) = \int_G F(gT) \, dg . $$ {#eq:wint-quotient}

::: theorem thm:wint-integration (Formula di integrazione di Weyl) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
Sia $G$ un gruppo di Lie compatto e connesso con un toro massimale $T$. Per ogni funzione continua $f \colon G \to \mathbb{C}$
$$ \int_G f(x) \, dx = \frac{1}{|W|}\int_T \Big( \int_{G/T} f(gtg^{-1}) \, d(gT) \Big) \prod_{\alpha \in \Phi^+} |1 - e^{-\alpha}(t)|^2 \, dt . $$ {#eq:wint-integration}
La formula vale anche per ogni funzione di Borel $f \ge 0$, e per ogni $f \in L^1(G)$. Se $f$ è una funzione di classe, allora
$$ \int_G f(x) \, dx = \frac{1}{|W|}\int_T f(t)\, J(t) \, dt . $$ {#eq:wint-class}
:::

Questa è la **formula di integrazione di Weyl**.

::: proof
Se $G = T$, tutti e due i membri sono $\int_T f(t) \, dt$. Quindi supponi $T \ne G$.

*Forme.* Usiamo la decomposizione $\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{t}$ e le orientazioni della dimostrazione del @thm:mtor-conjugacy. Scegli un elemento di volume su $\mathfrak{m}$ e uno su $\mathfrak{t}$ per queste orientazioni, e il loro prodotto su $\mathfrak{g}$. Le traslazioni a sinistra le trasformano in forme invarianti di massimo grado: $\omega_G$ su $G$, $\omega_T$ su $T$, e $\omega_{G/T}$ su $G/T$. Quest'ultima è ben definita, perché $\operatorname{Ad}(s)|_{\mathfrak{m}}$ ha determinante $1$ per $s \in T$. L'integrazione rispetto a ogni forma dà una misura invariante, e tutte e tre le masse totali sono positive. Su $G$ e su $T$ queste misure sono multipli delle misure di Haar. Su $G/T$ sia $\nu$ una misura invariante di massa totale $1$. Per $F$ continua e per ogni $g \in G$ si ha $\int F(gx) \, d\nu(x) = \int F \, d\nu$. Prendi la media su $g$ e scambiamo gli integrali. Per ogni $x$ la media di $F(gx)$ è $\int_G F(gT) \, dg$, quindi $\nu = d(gT)$.

*Lo Jacobiano.* Per l'@eq:mtor-jacobian il pullback $q^*\omega_G$ è il prodotto di $\omega_{G/T}$ e $\omega_T$ per il determinante di $\operatorname{Ad}(t^{-1}) - 1$ su $\mathfrak{m}$. Lo calcoliamo su $\mathfrak{m}_{\mathbb{C}}$. Questo spazio è invariante per $T$ ed è un complementare di $\mathfrak{t}_{\mathbb{C}}$, quindi è la somma degli $\mathfrak{g}_\alpha$ (@eq:mtor-root-spaces). Hanno dimensione $1$ (@prop:mtor-roots-a9), e $\operatorname{Ad}(t^{-1})$ agisce su $\mathfrak{g}_\alpha$ come $e^{-\alpha}(t)$. Quindi il determinante è
$$ \prod_{\alpha \in \Phi} (e^{-\alpha}(t) - 1) = \prod_{\alpha \in \Phi^+} |e^{-\alpha}(t) - 1|^2 = J(t) . $$

*Il grado.* Sia $f$ una funzione liscia. Il grado di $q$ è $|W|$ (@eq:mtor-degree), quindi l'integrale di $q^*(f\omega_G)$ è $|W|$ volte l'integrale di $f\omega_G$ (@def:drc-degree). Con una costante $c > 0$, che raccoglie le tre masse totali, questo dà
$$ |W|\int_G f(x) \, dx = c\int_T\int_{G/T} f(gtg^{-1})\, J(t) \, d(gT) \, dt . $$
Per $f = 1$ il secondo membro è $c|W|$ per il @lem:wint-denominator, quindi $c = 1$. Ogni funzione continua è limite uniforme di funzioni lisce, e tutti e due i membri variano poco quando $f$ varia poco. Quindi la formula vale per $f$ continua.

*Funzioni di Borel.* Il secondo membro dell'@eq:wint-integration è l'integrale di $f$ rispetto a una misura di Borel finita su $G$, ovvero l'immagine con $q$ della misura $|W|^{-1}J(t) \, d(gT) \, dt$. Ha gli stessi integrali delle funzioni continue della misura di Haar. Quindi le due misure coincidono (@thm:rmk-riesz), e la formula vale per funzioni di Borel $f \ge 0$ e per $f$ integrabile.

*Funzioni di classe.* Se $f$ è una funzione di classe, allora $f(gtg^{-1}) = f(t)$, e l'integrale interno è $f(t)$.
:::

::: example ex:wint-so3 (Rotazioni e quaternioni unitari)
*$SO(3)$.* Sia $T$ formato dalle rotazioni $R(\theta)$ attorno all'asse $z$. Per l'@ex:mtor-coroots le radici sono $\pm\alpha$ con $e^\alpha(R(\theta)) = e^{i\theta}$. Quindi $J = |1 - e^{-i\theta}|^2 = 2 - 2\cos\theta$, e $|W| = 2$. Per una funzione di classe
$$ \int_{SO(3)} f = \frac12 \int_{-\pi}^{\pi} f(R(\theta))\,(2 - 2\cos\theta) \, \frac{d\theta}{2\pi} = \int_0^\pi f(R(\theta))\, \frac{1 - \cos\theta}{\pi} \, d\theta , $$
perché $R(\theta)$ e $R(-\theta)$ sono coniugate. Questa è la densità dell'angolo nell'@eq:lhaa-angle.

*$SU(2)$.* Qui $e^\alpha(d(t)) = e^{2it}$, quindi $J = |1 - e^{-2it}|^2 = 4\sin^2t$. Si ottiene la densità $\frac2\pi\sin^2t$ su $[0, \pi]$, come nel @thm:sutw-integration.
:::

## Gli autovalori di una matrice unitaria casuale

::: corollary cor:wint-eigenvalues (Autovalori di una matrice unitaria casuale) {lean="none: the proof needs the Weyl integration formula, which this library has not stated yet"}
Sia $f$ una funzione continua su $U(1)^n$ che non varia quando si permutano i suoi argomenti. Per $g \in U(n)$ sia $f(g)$ il suo valore negli autovalori di $g$, con la loro molteplicità. Allora
$$ \int_{U(n)} f(g) \, dg = \frac{1}{n!\,(2\pi)^n}\int_{[0, 2\pi]^n} f(e^{i\theta_1}, \dots, e^{i\theta_n}) \prod_{j<k} |e^{i\theta_j} - e^{i\theta_k}|^2 \, d\theta_1 \cdots d\theta_n . $$ {#eq:wint-eigenvalues}
:::

::: proof
Sia $T$ il toro diagonale. La funzione $f$ su $T$ è continua e $W = S_n$ la lascia invariante, quindi per il @cor:mtor-classes essa si estende a un'unica funzione di classe continua, ed è proprio $f(g)$. Le radici positive sono $\theta_j - \theta_k$ con $j < k$, e $|1 - e^{-i(\theta_j - \theta_k)}| = |e^{i\theta_j} - e^{i\theta_k}|$. Ora si usa l'@eq:wint-class con $|W| = n!$.
:::

Quindi gli angoli $(\theta_1, \dots, \theta_n)$, in un ordine casuale, hanno densità $\frac{1}{n!(2\pi)^n}\prod_{j<k} |e^{i\theta_j} - e^{i\theta_k}|^2$. Per $n = 2$ questa è $\frac{1}{4\pi^2}(1 - \cos(\theta_1 - \theta_2))$, vedi la @fig:wint-density.

::: figure fig:wint-density {fig=g12-wint-density width=0.72}
La densità dei due angoli di una matrice casuale di $U(2)$, sul quadrato $[0, 2\pi]^2$ con i lati opposti incollati. È $0$ sulla diagonale $\theta_1 = \theta_2$ e massima per $\theta_1 = \theta_2 \pm \pi$. I punti sono gli angoli di $400$ matrici casuali, ognuna con i suoi due angoli in un ordine casuale.
:::

Sia $0 < \varepsilon < \pi$. La differenza $\psi$ degli angoli dei due autovalori di una matrice casuale di $U(2)$ ha densità $\frac{1}{2\pi}(1 - \cos\psi)$ su $[-\pi, \pi]$. Quindi la probabilità che $|\psi| < \varepsilon$ è $\frac1\pi(\varepsilon - \sin\varepsilon)$, che è circa $\frac{\varepsilon^3}{6\pi}$ per un $\varepsilon$ piccolo. Per due punti indipendenti è $\frac\varepsilon\pi$. Si dice che gli autovalori si respingono a vicenda (@fig:wint-spacing).

::: figure fig:wint-spacing {fig=g12-wint-spacing width=0.95}
A sinistra: i $20$ autovalori di una matrice casuale di $U(20)$. A destra: $20$ punti casuali indipendenti. Gli autovalori sono distribuiti più uniformemente.
:::

::: pitfall pit:wint-weight (Due fattori facili da dimenticare)
Se ometti $J$, ottieni la media su $T$ e non su $G$. Per $U(2)$ la media di $|\operatorname{tr} t|^2$ su $T$ è $2$, ma su $G$ è $1$. Se ometti $\frac{1}{|W|}$, allora la funzione $1$ ha media $|W|$. Verifica ogni formula di questo tipo prima con $f = 1$.
:::

::: check chk:wint-integration
1. Scrivi $J$ per $SU(3)$ con gli angoli $\theta_1, \theta_2, \theta_3$ e $\theta_1 + \theta_2 + \theta_3 = 0$.
2. Calcola la media di $|\operatorname{tr} g|^4$ su $U(2)$ dalla densità di $\psi$.
3. Che cosa dice il @thm:wint-integration se $G$ è un toro?
:::
