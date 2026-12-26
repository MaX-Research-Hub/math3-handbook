---
title: Il vettore di Weyl e il denominatore
source: content/A9-lie-algebras/12-weyl-character-formula/03-wchf-denominator.md
source_hash: "ce57aec5"
translator: agent
reviewed_by: ""
---

Per $\mathfrak{sl}_2$ il denominatore è $x - x^{-1}$ con $x = e^{\alpha/2}$, dove $\alpha$ è la radice positiva. In generale prendiamo il prodotto di fattori di questo tipo su tutte le radici positive.

## Il vettore di Weyl

::: definition def:wchf-weyl-vector (Vettore di Weyl)
Il **vettore di Weyl** di $\Phi$ e $\Delta$ è metà della somma delle radici positive:
$$ \rho = \tfrac12\sum_{\alpha \in \Phi^+} \alpha . $$
:::

::: lean def:wchf-weyl-vector
:::

Lo abbiamo incontrato nell'@eq:hwm-rho. Metà di una somma di radici non è necessariamente un peso, quindi l'enunciato successivo non è automatico.

::: proposition prop:wchf-rho (Il vettore di Weyl nei pesi fondamentali) {lean="none: needs the existence of the fundamental weights, which Mathlib does not give"}
$\rho = \omega_1 + \dots + \omega_\ell$. In particolare, $\rho \in \Lambda$, e $\langle\rho, \alpha_i\rangle = 1$ per ogni $i$.
:::

::: proof
Sia $1 \leq i \leq \ell$. Per il @lem:wgrp-simple-permutes, $s_i$ permuta le radici positive diverse da $\alpha_i$, e manda $\alpha_i$ in $-\alpha_i$. Quindi la somma $2\rho$ cambia di $-2\alpha_i$, e $s_i\rho = \rho - \alpha_i$. Ma $s_i\rho = \rho - \langle\rho, \alpha_i\rangle\alpha_i$. Quindi $\langle\rho, \alpha_i\rangle = 1$. Il vettore $\omega_1 + \dots + \omega_\ell$ ha gli stessi valori, e un vettore di $E$ è determinato da essi.
:::

Quindi $\rho$ è dominante, e tutte le sue coordinate sono $1$. Chiamiamo $\nu \in \Lambda$ strettamente dominante se $\langle\nu, \alpha_i\rangle \geq 1$ per ogni $i$. Per la proposizione, i pesi strettamente dominanti sono i $\lambda + \rho$ con $\lambda \in \Lambda^+$.

::: example ex:wchf-rho-rank-two (Rango due)
Per $A_2$ otteniamo $\rho = \alpha_1 + \alpha_2$. Per $B_2$ le radici positive sono $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ e $\alpha_1 + 2\alpha_2$, quindi $\rho = \tfrac32\alpha_1 + 2\alpha_2$. Questo sta in $\Lambda$ ma non in $Q$. Per $G_2$ otteniamo $\rho = 5\alpha_1 + 3\alpha_2$ (@exr:wchf-rho-g2). La @fig:wchf-rho mostra i tre casi.
:::

::: figure fig:wchf-rho {fig=a9-wchf-rho width=0.98}
Le radici positive di $A_2$, $B_2$ e $G_2$ come frecce sottili, e il vettore di Weyl $\rho$ come freccia spessa. La parte colorata è la camera fondamentale. In ogni caso $\rho$ è la somma dei due pesi fondamentali, che sono gli estremi delle linee tratteggiate sulle pareti della camera. Per $A_2$ la freccia di $\rho$ copre la terza radice $\alpha_1 + \alpha_2$.
:::

## Somme alternate

Per $w \in W$ sia $\varepsilon(w) = \det w = \pm 1$, il determinante su $E$. Per la @def:wgrp-length è $(-1)^{\ell(w)}$, dove $\ell(w)$ è la lunghezza di $w$. L'applicazione $\varepsilon : W \to \{1, -1\}$ è un omomorfismo con $\varepsilon(s_\alpha) = -1$ per ogni radice $\alpha$. Questo segno non è una delle funzioni $\varepsilon_i$ sulle matrici diagonali.

Chiamiamo $f \in \mathbb{Z}[\Lambda]$ alternante se $w(f) = \varepsilon(w)f$ per ogni $w \in W$. Per $\nu \in \Lambda$ poniamo
$$ A_\nu = \sum_{w \in W} \varepsilon(w)\, e^{w\nu} . $$ {#eq:wchf-alternating}
Questo elemento è alternante: $u(A_\nu) = \sum_w \varepsilon(w)e^{uw\nu} = \varepsilon(u)A_\nu$, quando sostituiamo $w$ con $u^{-1}w$.

::: lemma lem:wchf-alternating (Elementi alternanti) {lean="none: needs the action of the Weyl group on the group ring and the sign of its elements; Mathlib has neither"}
Ogni $f = \sum_\nu f_\nu e^\nu$ alternante in $\mathbb{Z}[\Lambda]$ è
$$ f = \sum_{\nu} f_\nu A_\nu , $$
dove la somma è sui $\nu \in \Lambda$ strettamente dominanti.
:::

::: proof
Confrontiamo i coefficienti di $e^{w\nu}$ in $w(f) = \varepsilon(w)f$. Questo dà $f_\nu = \varepsilon(w)f_{w\nu}$, quindi $f_{w\nu} = \varepsilon(w)f_\nu$ per ogni $w$ e $\nu$.

Supponiamo che $(\nu, \alpha) = 0$ per una certa radice $\alpha$. Allora $s_\alpha\nu = \nu$, e $f_\nu = -f_\nu$. Quindi $f_\nu = 0$. Gli altri $\nu \in \Lambda$ stanno nelle camere. Per il @thm:wgrp-regular, $W$ permuta le camere, e solo $w = 1$ manda una camera in sé stessa. Quindi ogni peso di questo tipo è $w\nu$ per un solo $w \in W$ e per un solo $\nu \in \Lambda$ nella camera fondamentale. Questi $\nu$ hanno $\langle\nu, \alpha_i\rangle > 0$ per ogni $i$, quindi sono strettamente dominanti. Ora $f = \sum_\nu\sum_w f_{w\nu}e^{w\nu} = \sum_\nu f_\nu A_\nu$.
:::

## L'identità del denominatore

::: definition def:wchf-denominator (Denominatore di Weyl)
Il **denominatore di Weyl** di $\Phi$ e $\Delta$ è
$$ D = e^\rho\prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) \in \mathbb{Z}[\Lambda] . $$ {#eq:wchf-denominator}
:::

::: lean def:wchf-denominator
:::

Possiamo scriverlo in una forma più simmetrica. I vettori $\tfrac12\alpha$ possono non stare in $\Lambda$: per $\mathfrak{sl}_3$, $\langle\tfrac12\alpha_1, \alpha_2\rangle = -\tfrac12$. Ma stanno nel reticolo $\tfrac12\Lambda$. L'anello $\mathbb{Z}[\tfrac12\Lambda]$, definito nello stesso modo, contiene $\mathbb{Z}[\Lambda]$, e $W$ agisce su di esso. Lì
$$ D = \prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) , $$ {#eq:wchf-denominator-half}
poiché $e^{\alpha/2}(1 - e^{-\alpha}) = e^{\alpha/2} - e^{-\alpha/2}$ e il prodotto degli $e^{\alpha/2}$ è $e^\rho$. I singoli fattori richiedono il reticolo più grande. Il prodotto no, perché $\rho \in \Lambda$.

::: proposition prop:wchf-denominator (Identità del denominatore) {lean="none: needs alternating elements and the longest element, which Mathlib does not have"}
$$ \prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) = \sum_{w \in W} \varepsilon(w)\, e^{w\rho} . $$ {#eq:wchf-identity}
:::

::: proof
L'idea è dimostrare che $D$ è alternante, e poi che in esso può comparire un solo peso strettamente dominante.

*$D$ è alternante.* Applichiamo $s_i$ all'@eq:wchf-denominator-half. Per il @lem:wgrp-simple-permutes, $s_i$ permuta i fattori con $\alpha \neq \alpha_i$. Il fattore di $\alpha_i$ diventa $e^{-\alpha_i/2} - e^{\alpha_i/2}$, quindi cambia segno. Quindi $s_i(D) = -D$. Gli $s_i$ generano $W$ (@thm:wgrp-generated), quindi $w(D) = \varepsilon(w)D$ per ogni $w$.

*Resta un solo peso.* Sviluppiamo il prodotto dell'@eq:wchf-denominator. I termini sono $\pm e^{\rho - \gamma}$, dove $\gamma$ è una somma di radici positive distinte. Quindi ogni peso in $D$ è $\leq \rho$. Il coefficiente di $e^\rho$ è $1$, perché solo la somma vuota dà $\gamma = 0$. Sia $\nu$ un peso strettamente dominante con coefficiente $\neq 0$ in $D$. Allora $\nu = \rho + \tau$ con $\tau \in \Lambda^+$, e $-\tau = \rho - \nu$ è una somma $\sum k_i\alpha_i$ con $k_i \geq 0$. Quindi
$$ (\tau, \tau) = -\sum_i k_i(\tau, \alpha_i) \leq 0 , $$
e $\tau = 0$. Per il @lem:wchf-alternating, $D = A_\rho$.
:::

L'identità dice che tutti tranne $\lvert W\rvert$ dei $2^N$ termini del prodotto si cancellano, dove $N$ è il numero delle radici positive. Per $A_2$, $B_2$ e $G_2$ ci sono $8$, $16$ e $64$ termini, e ne restano $6$, $8$ e $12$.

::: example ex:wchf-vandermonde (Il denominatore di $\mathfrak{sl}_n$)
Sia $x_i = e^{\varepsilon_i}$, quindi $x_1 \cdots x_n = 1$. Le radici positive sono $\varepsilon_i - \varepsilon_j$ con $i < j$. Poiché $\varepsilon_1 + \dots + \varepsilon_n = 0$, abbiamo $\rho = \sum_i (n - i)\varepsilon_i$. Quindi $e^\rho = \prod_{i<j} x_i$, e
$$ D = \prod_{i < j} x_i(1 - x_jx_i^{-1}) = \prod_{i < j} (x_i - x_j), \qquad A_\rho = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^{n} x_{\sigma(i)}^{n-i} . $$
La somma è il determinante della matrice $(x_i^{n-j})$. Quindi per $\mathfrak{sl}_n$ l'identità del denominatore è la formula del determinante di Vandermonde.
:::

::: algorithm alg:wchf-alternating (Somma alternata)
Ingressi: gli interi $\langle\alpha_i, \alpha_j\rangle$ e un peso strettamente dominante $\nu$. Uscita: i coefficienti di $A_\nu$.

1. Assegna a $\nu$ il coefficiente $1$ e mettilo in un elenco.
2. Per ogni $\mu$ dell'elenco, in ordine, e per ogni $i$, calcola $s_i\mu$. Se è nuovo, assegnagli il coefficiente di $\mu$ con segno opposto e aggiungilo all'elenco.
3. Restituisci i pesi con i loro coefficienti.
:::

L'algoritmo elenca l'orbita di $\nu$ come fa l'@alg:hwm-orbit. Per il @thm:wgrp-regular i pesi $w\nu$ sono distinti, quindi l'elenco termina con $\lvert W\rvert$ elementi, e il coefficiente di $w\nu$ è $\varepsilon(w)$.

```go file=examples/A9/characters/laurent.go region=alternating
sum := Laurent{p: 1}
for list := []Weight{p}; len(list) > 0; list = list[1:] {
    for i := range c {
        q := weyl.Reflect(c, list[0][:], i)
        if image := (Weight{q[0], q[1]}); sum[image] == 0 {
            sum[image] = -sum[list[0]] // one more reflection
            list = append(list, image)
        }
    }
}
return sum
```

::: check chk:wchf-denominator
1. Calcola $\rho$ per $\mathfrak{sl}_4$ in termini di $\alpha_1, \alpha_2, \alpha_3$.
2. Quanto vale $A_\nu$ per $\nu = \omega_1$ in $A_2$?
3. Poni ogni $e^\mu$ uguale a $1$ nell'identità del denominatore. Che cosa danno i due membri?
:::
