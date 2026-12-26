---
title: Esercizi
source: content/N8-fourier-analysis/10-pontryagin-duality/exercises.md
source_hash: "86039f38"
translator: agent
reviewed_by: ""
---

::: exercise exr:pont-z6 {level=1}
Elenca i caratteri di $\mathbb{Z}/6\mathbb{Z}$ con i loro valori in $1$. Quali generano il gruppo duale, e quali valgono $1$ sul sottogruppo $\{0, 3\}$?
:::

::: exercise exr:pont-torus {level=1}
Sia $A$ una matrice $m \times m$ a coefficienti interi, che agisce su $\mathbb{T}^m$ con $\theta \mapsto A\theta$. Sia $\chi_n(\theta) = e^{i n \cdot \theta}$ per $n \in \mathbb{Z}^m$. Dimostra che $\chi_n(A\theta) = \chi_{A^{\mathsf T} n}(\theta)$.
:::

::: exercise exr:pont-circle-haar {level=1}
Sia $\mu$ la misura di Haar di massa totale $1$ sulla circonferenza $\{|z| = 1\}$. Calcola $\int z^n \, d\mu(z)$ per $n \in \mathbb{Z}$. Qual è l'immagine di $\mu$ con $z \mapsto z^2$?
:::

::: exercise exr:pont-dual-z {level=2}
Usa $\hat{\mathbb{T}} \cong \mathbb{Z}$ e la @prop:pont-subgroups per trovare tutti i sottogruppi chiusi di $\mathbb{T}$.
:::

::: exercise exr:pont-dual-r {level=2}
Sia $G$ il gruppo $(0, \infty)$ con la moltiplicazione e la misura di Haar $\frac{dx}{x}$. Trova $\hat G$ e la misura duale. Scrivi la trasformata di $f(x) = x e^{-x}$ con la funzione Gamma.
:::

::: exercise exr:pont-total-mass {level=2}
1. Sia $G$ compatto con $\mu(G) = M$. Calcola la trasformata della costante $1$, e dimostra che ogni punto di $\hat G$ ha massa duale $\frac1M$.
2. Sia $G$ discreto, con massa $m$ in ogni punto. Dimostra che $\hat G$ ha massa duale totale $\frac1m$.
:::

::: exercise exr:pont-exp-positive {level=2}
Dimostra senza inversione che $e^{-|x|}$ è definita positiva su $\mathbb{R}$. Usa l'@eq:pont-square con $f(x) = e^{-x}$ per $x > 0$ e $f(x) = 0$ per $x \le 0$.
:::

::: exercise exr:pont-schur {level=2}
Siano $\varphi$ e $\psi$ definite positive su $G$. Dimostra che $\varphi \psi$ ed $e^{\varphi}$ sono definite positive. Non usare il teorema di Bochner.
:::

::: exercise exr:pont-which {level=2}
Quali di queste funzioni su $\mathbb{R}$ sono definite positive? Trova la misura in ogni caso.
$$ \cos^2 2\pi x , \qquad \frac{1}{1 + x^2} , \qquad e^{-x^4} , \qquad \cos 2\pi x - \tfrac12 . $$
:::

::: exercise exr:pont-dual-examples {level=3}
Questo esercizio rafforza la parte 1 del @thm:pont-dual-examples.

1. Sia $\chi \colon \mathbb{R} \to \mathbb{C}$ misurabile secondo Lebesgue, e supponi che soddisfi l'@eq:pont-wave. Dimostra che $\chi$ è continua.
2. Costruisci un omomorfismo da $\mathbb{R}$ nella circonferenza che non sia continuo.
:::

::: exercise exr:pont-compact-discrete {level=3}
Questo esercizio completa il @thm:pont-compact-discrete.

1. Sia $G$ compatto con una base numerabile. Dimostra che $\hat G$ è numerabile.
2. Sia $G$ discreto e numerabile. Dimostra che $\hat G$ è metrizzabile.
:::

::: exercise exr:pont-plancherel {level=3}
Sia $G$ compatto con $\mu(G) = 1$, e supponi che i caratteri separino i punti di $G$. Dimostra il @thm:pont-plancherel e il @thm:pont-inversion per $G$, con la misura di conteggio su $\hat G$. Non usare il teorema di Bochner.
:::

::: exercise exr:pont-duality {level=3}
Sia $G$ compatto, e supponi che i caratteri separino i punti di $G$. Dimostra il @thm:pont-duality per $G$.
:::

::: exercise exr:pont-krein {level=3}
Sia $\varphi$ definita positiva su un gruppo LCA. Dimostra che
$$ |\varphi(x) - \varphi(y)|^2 \le 2 \varphi(0) \operatorname{Re} \big( \varphi(0) - \varphi(x - y) \big) . $$
Deduci che $\varphi$ è uniformemente continua su $G$ se è continua in $0$.
:::

::: exercise exr:pont-pontryagin {level=4 source=pontryagin1934}
Dimostra la dualità di Pontryagin per gruppi compatti e per gruppi discreti.

1. Sia $G$ discreto. Estendi ogni carattere di un sottogruppo a $G$, e deduci che i caratteri separano i punti. Dimostra il @thm:pont-duality per $G$.
2. Sia $G$ compatto e $f \in C(G)$ con $f = f^*$. Dimostra che $T g = f * g$ è un operatore compatto autoaggiunto su $L^2(G)$, e che i suoi autospazi sono invarianti per traslazioni. Trova in questi spazi dei caratteri, e deduci che i caratteri separano i punti. Usa l'@exr:pont-duality.
:::

::: exercise exr:pont-weil {level=4 source=weil1940}
Sia $H$ un sottogruppo chiuso di un gruppo LCA $G$.

1. Per $f \in C_c(G)$ poni $f^\flat(x + H) = \int_H f(x + h) \, dh$. Dimostra che $f \mapsto f^\flat$ manda $C_c(G)$ su tutto $C_c(G/H)$, e che un'opportuna misura di Haar su $G/H$ dà $\int_G f = \int_{G/H} f^\flat$.
2. Supponi l'inversione su $G/H$. Enuncia una formula di somma di Poisson con $\int_H f$ e $\int_{H^\perp} \hat f$, e dimostrala per una classe opportuna di funzioni.
:::

::: exercise exr:pont-scaling-compute {level=2 compute=true}
Applica l'@alg:pont-scaling a $e^{-\pi x^2}$ e a $e^{-|x|}$ per $N = 16, 64, 256, 1024$. Confronta gli errori massimi nei punti $\xi_k$. Spiega perché il primo errore scende sotto l'arrotondamento già a $N = 64$, mentre il secondo si comporta come $\frac{0.297}{N}$ per $N$ grande.
:::

::: exercise exr:pont-lean {level=2 lean=true}
Enuncia in Lean che l'applicazione $x \mapsto e_x$ da un gruppo abeliano finito nel duale del suo duale è una biiezione, e che $e_x(\chi) = \chi(x)$. Dimostra entrambi i fatti con Mathlib.
:::

## Approfondimento

- Spiega a un compagno perché i coefficienti di una funzione sulla circonferenza sono indicizzati da interi, e non da numeri reali.
- Parlane con i compagni: un gruppo finito è isomorfo al suo duale con una scelta di generatori. Perché l'applicazione nel biduale non ha bisogno di nessuna scelta?
- Spiega l'idea principale con parole tue: come fa la misura su un gruppo a fissare il fattore nella formula di inversione?
- Progetto: calcola il minimo autovalore della matrice $(\varphi(x_j - x_k))$ per la funzione a tenda e per la funzione rettangolare in punti casuali della retta.
