---
title: Due esempi svolti
source: content/A5-galois-theory/06-galois-fundamental-theorem/05-ftgt-worked.md
source_hash: "b6d13736"
translator: agent
reviewed_by: ""
---

Il teorema fondamentale trasforma la ricerca di campi in un elenco di sottogruppi. Questa sezione scrive l'elenco per $\mathbb{Q}(\sqrt 2, \sqrt 3)$ e per $\mathbb{Q}(\sqrt[3]{2}, \omega)$ e trova un generatore per ciascun campo. Si conclude con $\mathbb{Q}(\zeta_7)$, un caso ciclico che il Capitolo 7 generalizza.

## Un generatore per ogni campo fisso

Per dare un nome a un campo $L^H$ vogliamo un elemento che lo generi. La somma lungo un'orbita fornisce dei candidati.

Sia $L/K$ un'estensione di Galois con gruppo $G$, sia $H$ un sottogruppo e sia $\gamma \in L$. La somma orbitale di $\gamma$ rispetto a $H$ è
$$ \beta = \sum_{\gamma'} \gamma' , $$
dove $\gamma'$ varia tra gli elementi distinti $h(\gamma)$, $h \in H$. Ogni $h \in H$ permuta l'orbita, quindi $h(\beta) = \beta$ e $\beta \in L^H$. Dunque $K(\beta) \subseteq L^H$ e, per il @thm:ftgt-fundamental, $[L^H : K] = [G : H]$. Per la @prop:ftgt-orbit-minpoly, $[K(\beta) : K]$ è il numero dei valori distinti $g(\beta)$ al variare di $g \in G$. Quindi $K(\beta) = L^H$ esattamente quando $\beta$ ha $[G : H]$ immagini distinte rispetto a $G$, e allora il prodotto di $x - g(\beta)$ su queste immagini è il suo polinomio minimo.

::: algorithm alg:ftgt-fixed-generator (Un generatore di un campo fisso)
1. per ogni candidato $\gamma$, partendo dal più semplice:
2. | $\beta \gets$ la somma dei valori distinti $h(\gamma)$, $h \in H$
3. | $C \gets$ i valori distinti $g(\beta)$, $g \in G$
4. | se $\lvert C\rvert = [G : H]$: restituisci $\beta$ e $m_\beta = \prod_{c \in C}(x - c)$
:::

Il pacchetto `examples/A5/galois` lavora con $K = \mathbb{Q}$ e con le radici di un polinomio come numeri complessi. Scrive ogni candidato $\gamma$ come polinomio nelle radici, per esempio $r_1$, $r_1r_2$ oppure $r_1 + 2r_2$. Un elemento di $G$ agisce su $\gamma$ permutando le radici. I coefficienti di $m_\beta$ escono come numeri in virgola mobile e vengono arrotondati a interi. L'arrotondamento è esatto per un polinomio monico in $\mathbb{Z}[x]$, poiché allora $\beta$ è una somma di prodotti di interi algebrici.

```go file=examples/A5/galois/galois.go region=orbitsum
beta := OrbitSum(H, roots, theta)      // fixed by H
conj := Conjugates(G, H, roots, theta) // the values g(beta)
if len(conj) == index {                // [Q(beta) : Q] = [G : H]
    m, err := MinPoly(conj)
    return beta, m, i, err
}
```

Una somma orbitale può fallire se cade in un campo più piccolo di $L^H$, cioè se è fissata da un gruppo più grande di $H$. Il caso limite è 0: la somma delle tre radici di $x^3 - 2$ è 0, quindi la somma orbitale di $\theta$ rispetto a $\langle\rho\rangle$ non dà nulla. Quando ciò accade l'algoritmo passa al candidato successivo. Un candidato che funziona c'è sempre. Per il teorema dell'elemento primitivo (@thm:sepn-primitive-element) qualche $\gamma$ genera $L$, e per un tale $\gamma$ i prodotti $\prod_{h \in H}(x - h(\gamma))$ hanno coefficienti che generano $L^H$ (@exr:ftgt-artin1944). In pratica bastano i primi candidati.

## Il campo di √2 e √3

::: proposition prop:ftgt-v4 (I campi di Q(√2, √3)) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
Sia $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ con gruppo $V_4 = \{1, \sigma, \tau, \sigma\tau\}$, dove $\sigma$ cambia il segno di $\sqrt 2$ e $\tau$ quello di $\sqrt 3$. I suoi campi intermedi sono esattamente i cinque campi
$$ L = \mathbb{Q}(\sqrt 2 + \sqrt 3), \quad \mathbb{Q}(\sqrt 3) = L^{\langle\sigma\rangle}, \quad \mathbb{Q}(\sqrt 2) = L^{\langle\tau\rangle}, \quad \mathbb{Q}(\sqrt 6) = L^{\langle\sigma\tau\rangle}, \quad \mathbb{Q} . $$
Tutti e cinque sono di Galois su $\mathbb{Q}$.
:::

::: proof
Per il teorema di Lagrange, i sottogruppi di un gruppo di ordine 4 hanno ordine 1, 2 oppure 4. Quelli di ordine 2 sono generati dagli elementi di ordine 2, e $V_4$ ne ha tre. Quindi $V_4$ ha cinque sottogruppi e, per il @thm:ftgt-fundamental, $L$ ha cinque campi intermedi. I campi fissi dei tre sottogruppi di ordine 2 sono stati trovati nell'@ex:ftgt-fixed-sqrt. L'orbita di $\sqrt 2 + \sqrt 3$ rispetto a $V_4$ ha quattro elementi, quindi genera $L$, con polinomio minimo $x^4 - 10x^2 + 1$. Il gruppo è abeliano, quindi ogni sottogruppo è normale, e per il punto 3 ogni campo è di Galois su $\mathbb{Q}$.
:::

La @fig:ftgt-sqrt2-sqrt3-lattices disegna entrambi i reticoli.

::: figure fig:ftgt-sqrt2-sqrt3-lattices {fig=a5-ftgt-sqrt2-sqrt3-lattices width=0.95}
Il reticolo dei sottogruppi di $V_4$ (a sinistra) e il reticolo dei campi intermedi di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ (a destra), disegnati in modo che ogni sottogruppo si trovi all'altezza del suo campo fisso. Sotto ogni campo c'è il polinomio minimo del generatore indicato. Il reticolo dei campi è il reticolo dei sottogruppi capovolto.
:::

La proposizione dimostra ciò che la @fig:fext-sqrt2-sqrt3-lattice del Capitolo 1 poteva solo mostrare: non esiste un quarto campo quadratico contenuto in $L$. Un campo quadratico come $\mathbb{Q}(\sqrt 5)$ o $\mathbb{Q}(\sqrt{10})$ dentro $L$ richiederebbe un quarto sottogruppo di ordine 2.

## Il campo della radice cubica di 2

::: proposition prop:ftgt-s3 (I campi di Q(∛2, ω)) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
Sia $\theta = \sqrt[3]{2}$ e $L = \mathbb{Q}(\theta, \omega)$ con gruppo $S_3 = \langle\rho, \kappa\rangle$ come nell'@ex:ftgt-four-groups. I sei sottogruppi e i loro campi fissi sono
$$ \{1\} \leftrightarrow L, \quad \langle\kappa\rangle \leftrightarrow \mathbb{Q}(\theta), \quad \langle\rho\kappa\rangle \leftrightarrow \mathbb{Q}(\omega^2\theta), \quad \langle\rho^2\kappa\rangle \leftrightarrow \mathbb{Q}(\omega\theta), \quad \langle\rho\rangle \leftrightarrow \mathbb{Q}(\omega), \quad S_3 \leftrightarrow \mathbb{Q} . $$
I campi $\mathbb{Q}$, $\mathbb{Q}(\omega)$ e $L$ sono di Galois su $\mathbb{Q}$, mentre i tre campi cubici non lo sono.
:::

::: proof
$S_3$ ha il sottogruppo banale, tre sottogruppi di ordine 2 generati dalle tre trasposizioni, il sottogruppo $A_3 = \langle\rho\rangle$ di ordine 3 e sé stesso. Non ce ne sono altri, per il teorema di Lagrange e perché un sottogruppo di ordine 2 o 3 è ciclico.

Sulle radici $\theta, \omega\theta, \omega^2\theta$, la trasposizione $\kappa$ fissa $\theta$. Inoltre $\rho\kappa(\omega^2\theta) = \rho(\omega\theta) = \omega^2\theta$, quindi $\rho\kappa$ fissa $\omega^2\theta$, e allo stesso modo $\rho^2\kappa$ fissa $\omega\theta$. Ognuna di queste radici ha grado 3 e ogni sottogruppo di ordine 2 ha indice 3. Quindi, per il conteggio dell'@ex:ftgt-fixed-kappa, il campo fisso della trasposizione che fissa una radice $r$ è $\mathbb{Q}(r)$. L'automorfismo $\rho$ fissa $\omega$, che ha grado 2, e $A_3$ ha indice 2. Dunque $L^{A_3} = \mathbb{Q}(\omega)$.

I sottogruppi normali di $S_3$ sono $\{1\}$, $A_3$ e $S_3$, e i sottogruppi di ordine 2 non sono normali. Il punto 3 del @thm:ftgt-fundamental dà l'ultima affermazione.
:::

La @fig:ftgt-cbrt2-lattices disegna i sei sottogruppi accanto ai sei campi.

::: figure fig:ftgt-cbrt2-lattices {fig=a5-ftgt-cbrt2-lattices width=0.95}
I sei sottogruppi di $S_3$ (a sinistra) e i sei campi di $\mathbb{Q}(\sqrt[3]{2}, \omega)$ (a destra). Sui segmenti sono scritti l'indice di un sottogruppo in quello sottostante e il grado di un campo su quello sottostante. La coppia $A_3 \leftrightarrow \mathbb{Q}(\omega)$, unico sottogruppo normale oltre a $\{1\}$ e $S_3$ e unico campo strettamente compreso tra $\mathbb{Q}$ e $L$ che è di Galois su $\mathbb{Q}$, è disegnata con il colore che spicca.
:::

Le somme orbitali dell'@alg:ftgt-fixed-generator trovano gli stessi generatori, con qualche sorpresa. Rispetto a $\langle\rho\kappa\rangle$, che scambia $\theta$ e $\omega\theta$, la somma orbitale di $\theta$ è
$$ \theta + \omega\theta = (1 + \omega)\theta = -\omega^2\theta , $$
che genera $\mathbb{Q}(\omega^2\theta)$ con polinomio minimo $x^3 + 2$. Il pacchetto prova prima i candidati fissati da $H$, quindi per $\langle\rho\kappa\rangle$ restituisce $\omega^2\theta$, una radice di $x^3 - 2$. Rispetto ad $A_3$ la somma orbitale di $\theta$ è $\theta + \omega\theta + \omega^2\theta = 0$, che non genera nulla. I candidati successivi vanno meglio: $\theta^2 \cdot \omega\theta = 2\omega$ è fissato da $\rho$, con polinomio minimo $x^2 + 2x + 4$. Per l'intero campo il pacchetto trova $\theta + 2\omega\theta = (1 + 2\omega)\theta = \sqrt{-3}\,\theta$, con polinomio minimo $x^6 + 108$. Quindi $L = \mathbb{Q}(\sqrt{-3}\,\sqrt[3]{2})$.

## Un esempio ciclico

Per $L = \mathbb{Q}(\zeta)$ con $\zeta = e^{2\pi i/7}$, il gruppo $G \cong (\mathbb{Z}/7)^\times$ è ciclico di ordine 6. Un gruppo ciclico ha un sottogruppo per ogni ordine che divide il suo ordine: qui $\{1\}$, $\{1, 6\}$, $\{1, 2, 4\}$ e $G$, scrivendo $a$ al posto di $\sigma_a$. Le somme orbitali di $\zeta$ rispetto a questi sono
$$ \zeta, \qquad \zeta + \zeta^6 = 2\cos\frac{2\pi}{7}, \qquad \zeta + \zeta^2 + \zeta^4 = \frac{-1 + \sqrt{-7}}{2}, \qquad \zeta + \zeta^2 + \dots + \zeta^6 = -1 . $$
Ciascuno dei primi tre ha tanti coniugati quant'è l'indice del suo sottogruppo. Quindi $L$ ha esattamente due campi strettamente compresi tra $\mathbb{Q}$ e $L$: il campo cubico reale $\mathbb{Q}(\cos(2\pi/7))$ della @prop:rcc-heptagon e il campo quadratico $\mathbb{Q}(\sqrt{-7})$ (@fig:ftgt-zeta7-preview).

::: figure fig:ftgt-zeta7-preview {fig=a5-ftgt-zeta7-preview width=0.9}
I quattro sottogruppi di $(\mathbb{Z}/7)^\times$, un gruppo ciclico di ordine 6, e i quattro campi di $\mathbb{Q}(\zeta)$ con $\zeta = e^{2\pi i/7}$. Il sottogruppo $\{1, 6\}$ è generato dal coniugio complesso e il suo campo è $\mathbb{Q}(\zeta + \zeta^{-1})$, di grado 3. Il sottogruppo $\{1, 2, 4\}$ dei quadrati ha come campo $\mathbb{Q}(\sqrt{-7})$, di grado 2.
:::

Il Capitolo 7 fa lo stesso per ogni $n$: $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$ e le somme orbitali di $\zeta_n$, i periodi di Gauss, generano i campi fissi.

::: check chk:ftgt-worked
1. Trova la somma orbitale di $\sqrt 2 + \sqrt 3$ rispetto a $\langle\sigma\rangle$ in $\mathbb{Q}(\sqrt 2, \sqrt 3)$. Quale campo genera?
2. Dimostra che $\theta + \omega\theta$ è una radice di $x^3 + 2$.
3. In $\mathbb{Q}(\zeta_7)$, quale sottogruppo fissa $\sqrt{-7}$? Quale fissa $\cos(2\pi/7)$?
:::
