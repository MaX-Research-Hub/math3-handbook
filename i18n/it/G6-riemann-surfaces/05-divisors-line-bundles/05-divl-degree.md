---
title: Il grado di un fibrato in rette
source: content/G6-riemann-surfaces/05-divisors-line-bundles/05-divl-degree.md
source_hash: "50e25648"
translator: agent
reviewed_by: ""
---

Il grado di un fibrato in rette conta gli zeri meno i poli di una sezione. Questa sezione mostra che lo stesso numero è un integrale sulla superficie che non richiede nessuna sezione.

## Grado

::: definition def:divl-bundle-degree (Grado di un fibrato in rette) {lean="none: the definition needs a meromorphic section of the bundle, and Mathlib has no theorem that one exists"}
Sia $L$ un fibrato in rette olomorfo su una superficie di Riemann compatta $X$, e sia $s$ una sezione meromorfa non nulla di $L$. Il **grado di un fibrato in rette** $L$ è $\deg L = \deg(\operatorname{div} s)$.
:::

Il grado non dipende da $s$: un'altra sezione non nulla è $t = f s$ con una funzione meromorfa $f$, quoziente delle coordinate, e $\deg(\operatorname{div} f) = 0$ per il @thm:divl-principal-degree. Per un fibrato $L$ qualsiasi la sezione $s$ esiste per il @thm:divl-meromorphic-section, che non abbiamo dimostrato. Il fibrato $O(D)$ ha la sezione con divisore $D$, quindi
$$ \deg O(D) = \deg D $$ {#eq:divl-degree-od}
senza quel teorema. Se $s$ e $t$ sono sezioni meromorfe non nulle di $L$ e $M$, allora $\operatorname{div}(s \otimes t) = \operatorname{div} s + \operatorname{div} t$, quindi $\deg(L \otimes M) = \deg L + \deg M$. Il fibrato canonico ha grado $2g - 2$, e su $\mathbb{P}^1$ il fibrato tautologico ha grado $-1$. Se $\deg L < 0$, allora $L$ non ha sezioni olomorfe tranne $0$, poiché il divisore di una sezione olomorfa è effettivo.

## Metriche hermitiane e curvatura

Una metrica hermitiana su $L$ è un prodotto scalare hermitiano su ogni fibra $L_p$ che dipende in modo liscio da $p$. Nelle coordinate su $U_i$ è una funzione liscia $h_i > 0$ su $U_i$, e una sezione $s$ ha lunghezza
$$ |s|^2 = h_i \, |s_i|^2 , \qquad h_j = |g_{ij}|^2 \, h_i \quad \text{su } U_i \cap U_j . $$ {#eq:divl-metric}
La seconda equazione segue da $s_i = g_{ij} s_j$. Le metriche esistono su ogni $L$: prendi le metriche $|s_i|^2$ sugli $U_i$ e sommale con una partizione dell'unità (@thm:pou-partition-exists).

La curvatura della metrica è la $2$-forma
$$ \Theta = \bar{\partial} \partial \log h_i . $$ {#eq:divl-curvature}
Non dipende da $i$. Sia $g = g_{ij}$, una funzione olomorfa senza zeri. Localmente $\log |g|^2 = \log g + \log \bar{g}$, quindi $\partial \log |g|^2 = dg/g$ è olomorfa, e la sua $\bar{\partial}$ è $0$. Perciò $\bar{\partial} \partial \log h_j = \bar{\partial} \partial \log h_i$ sull'intersezione, e $\Theta$ è una $2$-forma liscia su tutta $X$. In una carta $z = x + iy$, l'@eq:sdf-laplace e $\bar{\partial} \partial = - \partial \bar{\partial}$ danno $\Theta = \frac{i}{2} (\Delta \log h_i) \, dx \wedge dy$.

::: theorem thm:divl-degree-curvature (Il grado come integrale) {lean="none: Mathlib has no curvature forms and no integration of forms over a surface"}
Sia $L$ un fibrato in rette olomorfo con una metrica hermitiana su una superficie di Riemann compatta $X$, con una sezione meromorfa non nulla. Allora
$$ \deg L = \frac{i}{2 \pi} \int_X \Theta . $$ {#eq:divl-degree-curvature}
In particolare l'integrale è lo stesso intero per tutte le metriche su $L$.
:::

::: proof
Sia $s$ una sezione meromorfa non nulla, e siano $p_1, \dots, p_m$ i suoi zeri e poli, con ordini $n_1, \dots, n_m$. Su $X \setminus \{ p_1, \dots, p_m \}$ la funzione $\log |s|^2$ è liscia. Lì $\log |s|^2 = \log h_i + \log |s_i|^2$ e $\bar{\partial} \partial \log |s_i|^2 = 0$, come per $g$ sopra. Quindi la forma $\alpha = \partial \log |s|^2$ di tipo $(1, 0)$ soddisfa
$$ d \alpha = \bar{\partial} \alpha = \Theta . $$

Scegli carte $z_k$ centrate in $p_k$, e sia $X_\varepsilon$ la superficie $X$ privata dei dischi $|z_k| < \varepsilon$, che sono disgiunti per $\varepsilon$ abbastanza piccolo. Come bordo di $X_\varepsilon$, ogni circonferenza $|z_k| = \varepsilon$ è percorsa in senso orario, poiché $X_\varepsilon$ sta all'esterno. Per il teorema di Stokes (@thm:stk-stokes)
$$ \int_{X_\varepsilon} \Theta = - \sum_{k=1}^m \oint_{|z_k| = \varepsilon} \alpha , $$ {#eq:divl-stokes}
dove le circonferenze a destra sono percorse in senso antiorario. Vicino a $p_k$ si ha $s_i = z_k^{n_k} u$ con $u$ olomorfa e senza zeri, quindi
$$ \alpha = \partial \log h_i + \frac{ds_i}{s_i} = n_k \, \frac{dz_k}{z_k} + \frac{du}{u} + \partial \log h_i . $$
Gli ultimi due termini sono lisci in $p_k$, e i loro integrali tendono a $0$ con $\varepsilon$. Quindi $\oint \alpha \to 2 \pi i \, n_k$. Per $\varepsilon \to 0$ questo dà $\int_X \Theta = - 2 \pi i \sum_k n_k = - 2 \pi i \deg L$. Moltiplica per $i/(2 \pi)$.
:::

Che l'integrale non dipenda dalla metrica si può vedere anche senza una sezione. Due metriche differiscono per un fattore $e^{\varphi}$ con una funzione liscia $\varphi$ su $X$. Allora $\Theta$ varia di $\bar{\partial} \partial \varphi = d(\partial \varphi)$, il cui integrale su $X$ è $0$ per l'@eq:sdf-stokes. Quindi il secondo membro dell'@eq:divl-degree-curvature è definito per ogni fibrato in rette su $X$, anche senza il @thm:divl-meromorphic-section.

## La metrica di Fubini-Study

::: proposition prop:divl-fubini-study (La metrica di Fubini-Study su O(1)) {lean="none: this library has not stated the metric on O(1) and its curvature form yet"}
Sul fibrato $O(1)$ su $\mathbb{P}^1$ la funzione $h_0 = 1/(1 + |z|^2)$ definisce una metrica hermitiana. La sua curvatura soddisfa
$$ \frac{i}{2 \pi} \Theta = \frac{1}{\pi} \, \frac{dx \wedge dy}{(1 + |z|^2)^2} , \qquad \frac{1}{\pi} \int_{\mathbb{C}} \frac{dx \, dy}{(1 + x^2 + y^2)^2} = 1 . $$ {#eq:divl-fubini-study}
:::

::: proof
Per l'@eq:divl-on con $n = 1$, $g_{01} = z$. Quindi l'@eq:divl-metric dà $h_1 = |z|^2/(1 + |z|^2) = 1/(1 + |w|^2)$ su $U_0 \cap U_1$, che si estende a una funzione liscia positiva su $U_1$. Questa è una metrica. Inoltre $\log h_0 = - \log(1 + z \bar{z})$, quindi
$$ \partial \log h_0 = - \frac{\bar{z} \, dz}{1 + z \bar{z}} , \qquad \Theta = - \frac{d\bar{z} \wedge dz}{(1 + |z|^2)^2} = \frac{dz \wedge d\bar{z}}{(1 + |z|^2)^2} = \frac{-2i \, dx \wedge dy}{(1 + |z|^2)^2} , $$
con $\frac{\partial}{\partial \bar{z}} \frac{\bar{z}}{1 + z \bar{z}} = \frac{1}{(1 + z \bar{z})^2}$ e l'@eq:sdf-area. Moltiplicando per $i/(2 \pi)$ si ottiene la prima formula. In coordinate polari l'integrale sul disco $|z| < R$ è
$$ \frac{1}{\pi} \int_0^{2 \pi} \int_0^R \frac{r \, dr \, d\theta}{(1 + r^2)^2} = \Big[ - \frac{1}{1 + r^2} \Big]_0^R = \frac{R^2}{1 + R^2} , $$ {#eq:divl-fs-disc}
che tende a $1$ per $R \to \infty$.
:::

Quindi $\deg O(1) = 1$, come dice l'@eq:divl-degree-od. La metrica è naturale: sul fibrato tautologico $O(-1)$ il vettore $(z, 1)$ ha lunghezza al quadrato $|z|^2 + 1$ in $\mathbb{C}^2$, e la metrica duale è $h_0$. La densità nell'@eq:divl-fubini-study è l'area della sfera unitaria mediante proiezione stereografica, divisa per la sua area totale $4 \pi$. La @fig:divl-fubini-study la mostra. La metrica $h_0^n$ su $O(n)$ ha curvatura $n$ volte maggiore, quindi il suo integrale è $n$.

::: figure fig:divl-fubini-study {fig=g6-divl-fubini-study width=0.95}
(a) La densità $1/(\pi (1 + |z|^2)^2)$ lungo l'asse reale. Su tutto il piano il suo integrale è $1 = \deg O(1)$. (b) La parte $R^2/(1 + R^2)$ dell'integrale sul disco $|z| < R$. Il disco unitario, un emisfero di $\mathbb{P}^1$, dà la parte $\frac{1}{2}$.
:::

::: check chk:divl-degree
1. Trova il grado del fibrato su $\mathbb{P}^1$ con funzione di transizione $g_{10} = 5 z^3$.
2. Sia $L$ di grado $0$ su una superficie compatta e con una sezione olomorfa $s \neq 0$. Dimostra che $L$ è banale.
3. Dimostra che $h = 1$ definisce una metrica sul fibrato canonico di $\mathbb{C}/\Lambda$ con $|dz| = 1$, e trova la sua curvatura.
:::
