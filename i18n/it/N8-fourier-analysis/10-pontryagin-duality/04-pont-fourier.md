---
title: La trasformata di Fourier su un gruppo
source: content/N8-fourier-analysis/10-pontryagin-duality/04-pont-fourier.md
source_hash: "cbbe5207"
translator: agent
reviewed_by: ""
---

::: definition def:pont-fourier (Trasformata di Fourier su $G$)
Sia $G$ un gruppo LCA con misura di Haar $dx$, e sia $f \in L^1(G)$. La **trasformata di Fourier su un gruppo LCA** manda $f$ nella funzione
$$ \hat f(\chi) = \int_G f(x) \, \overline{\chi(x)} \, dx , \qquad \chi \in \hat G . $$ {#eq:pont-fourier}
:::

::: lean def:pont-fourier
:::

Con le coordinate del @thm:pont-dual-examples questa è l'ultima colonna della tabella nella Sezione 10.1. Scrivi $\hat f(\xi)$ o $\hat f(n)$ per il valore nel carattere con quella coordinata. Per la @prop:pont-gelfand, $\hat f(\chi) = \varphi_\chi(f)$. Quindi $f \mapsto \hat f$ è la [[gelfand-transform|trasformata di Gelfand]] di $L^1(G)$ (@def:gelf-transform), e le sue proprietà algebriche valgono per ogni gruppo:
$$ \widehat{f * g} = \hat f \, \hat g , \qquad \widehat{\tau_h f}(\chi) = \overline{\chi(h)} \, \hat f(\chi) , \qquad \widehat{\psi f}(\chi) = \hat f(\chi \overline{\psi}) , \qquad \widehat{f^*} = \overline{\hat f} , $$ {#eq:pont-rules}
dove $\psi \in \hat G$ e $f^*(x) = \overline{f(-x)}$. La prima è l'@eq:pont-multiplicative, e le altre seguono dalla definizione e dall'invarianza della misura.

::: proposition prop:pont-riemann-lebesgue (Lemma di Riemann-Lebesgue su $G$)
Sia $f \in L^1(G)$. Allora $\hat f$ è continua su $\hat G$ con $|\hat f| \le \lVert f \rVert_1$, e tende a zero all'infinito: per ogni $\varepsilon > 0$ l'insieme $\{ \chi : |\hat f(\chi)| \ge \varepsilon \}$ è compatto.
:::

::: proof
La maggiorazione vale poiché $|\chi| = 1$, e la continuità è la parte 2 della @prop:pont-gelfand. Sia $D = \hat G \cup \{0\}$ l'insieme compatto per la topologia debole\* della dimostrazione della parte 3. Su di esso $\varphi \mapsto \varphi(f)$ è continua, con valore $0$ in $\varphi = 0$. Quindi $\{\varphi \in D : |\varphi(f)| \ge \varepsilon\}$ è chiuso in $D$, quindi compatto, e contenuto in $\hat G$.
:::

::: lean prop:pont-riemann-lebesgue
:::

Su $\mathbb{R}^n$ e su $\mathbb{T}$ questo è il lemma dei Capitoli 5 e 1, dimostrato qui senza funzioni lisce. Su $\mathbb{Z}$ afferma solo che $\hat f$ è continua, poiché $\hat{\mathbb{Z}}$ è compatto.

Le trasformate $\hat f$ formano una sottoalgebra dello spazio $C_0(\hat G)$ delle funzioni continue che tendono a zero all'infinito. Per l'@eq:pont-rules contiene $\overline{\hat f}$ insieme a $\hat f$. Separa i punti di $\hat G$, e nessun $\chi$ è uno zero comune. Quindi per il teorema di Stone-Weierstrass (@lem:gelf-complex-sw), applicato su $D$ dopo aver aggiunto le costanti, le trasformate sono dense in $C_0(\hat G)$.

## Gruppi compatti e discreti

::: theorem thm:pont-compact-discrete (Gruppi compatti e discreti)
Sia $G$ un gruppo LCA.

1. Se $G$ è compatto, allora $\hat G$ è discreto.
2. Se $G$ è discreto, allora $\hat G$ è compatto.
:::

::: proof
1. Prendi $K = G$ e $\varepsilon = 1$ nell'@eq:pont-neighbourhood. Per $\chi \in W(G, 1)$ l'immagine $\chi(G)$ è un sottogruppo della circonferenza nel semipiano $\operatorname{Re} z > \frac12$. Se contenesse qualche $e^{i\alpha} \ne 1$ con $0 < |\alpha| < \frac{\pi}{3}$, una potenza $e^{im\alpha}$ avrebbe $\frac{\pi}{3} \le |m\alpha| \le \frac{2\pi}{3}$, fuori da questo semipiano. Quindi $W(G, 1) = \{1\}$, cioè $1$ è un punto aperto di $\hat G$, e per traslazione ogni punto è aperto.
2. I sottoinsiemi compatti di un gruppo discreto sono finiti, quindi $\hat G$ ha la topologia della convergenza puntuale. È il sottospazio delle applicazioni $\chi$ nel prodotto $\mathbb{T}^G$ con $\chi(x + y) = \chi(x) \chi(y)$ per ogni $x, y$. Queste condizioni sono chiuse, e $\mathbb{T}^G$ è compatto per il teorema di Tychonoff (@thm:tych-tychonoff).
:::

::: lean thm:pont-compact-discrete
:::

Su un gruppo compatto i caratteri sono ortogonali. Supponi che la misura di Haar abbia massa totale $1$. Se $\chi \ne 1$, scegli $h$ con $\chi(h) \ne 1$. Per l'invarianza $\int \chi(x) \, dx = \chi(h) \int \chi(x) \, dx$, quindi
$$ \int_G \chi(x) \, \overline{\psi(x)} \, dx = \begin{cases} 1 , & \chi = \psi , \\ 0 , & \chi \ne \psi . \end{cases} $$ {#eq:pont-orthogonal}
Questo dà il sistema ortonormale $e_n$ su $\mathbb{T}$ e le relazioni di ortogonalità del @thm:fagr-orthogonality.

## Prodotti

::: proposition prop:pont-dual-product (Il duale di un prodotto) {lean="none: Mathlib has no dual of a product of locally compact abelian groups"}
Siano $G$ e $H$ gruppi LCA. Per $\chi \in \hat G$ e $\psi \in \hat H$ sia $(\chi \otimes \psi)(x, y) = \chi(x) \psi(y)$. Allora $(\chi, \psi) \mapsto \chi \otimes \psi$ è un isomorfismo di gruppi topologici $\hat G \times \hat H \cong \widehat{G \times H}$.
:::

::: proof
L'applicazione è un omomorfismo. Un carattere $\omega$ di $G \times H$ soddisfa $\omega(x, y) = \omega(x, 0) \, \omega(0, y)$, quindi viene da $\chi = \omega(\cdot, 0)$ e $\psi = \omega(0, \cdot)$ e da nessun'altra coppia. Un sottoinsieme compatto di $G \times H$ è contenuto in un prodotto $K \times L$ di insiemi compatti, le sue proiezioni, e possiamo supporre $0 \in K$ e $0 \in L$. Se $|\chi - 1| < \frac{\varepsilon}{2}$ su $K$ e $|\psi - 1| < \frac{\varepsilon}{2}$ su $L$, allora $|\chi \otimes \psi - 1| < \varepsilon$ su $K \times L$. Viceversa, se $|\chi \otimes \psi - 1| < \varepsilon$ su $K \times L$, i punti $(x, 0)$ e $(0, y)$ danno $|\chi - 1| < \varepsilon$ su $K$ e $|\psi - 1| < \varepsilon$ su $L$.
:::

Quindi il duale di $\mathbb{R}^n$ è $\mathbb{R}^n$ con i caratteri $e^{2\pi i x \cdot \xi}$. Il duale del toro $\mathbb{T}^m$ è $\mathbb{Z}^m$, con i caratteri $e^{i(n_1 \theta_1 + \dots + n_m \theta_m)}$. La @fig:pont-torus mostra il caso $m = 2$.

::: figure fig:pont-torus {fig=n8-pont-torus width=0.95}
A sinistra: il toro $\mathbb{T}^2$, disegnato come il quadrato $[0, 2\pi)^2$ con i lati opposti incollati, e le rette su cui il carattere $e^{i(2\theta_1 + \theta_2)}$ vale $1$. A destra: il suo duale $\mathbb{Z}^2$ con il punto $(2, 1)$ di questo carattere. Le frecce hanno direzione $(2, 1)$, perpendicolare alle rette.
:::

Un gruppo abeliano finito $G$ è un prodotto di gruppi ciclici, quindi $\hat G$ è isomorfo a $G$ per la @prop:fagr-product.

::: algorithm alg:pont-characters (I caratteri di un prodotto finito di gruppi ciclici)
1. in ingresso gli ordini $n_1, \dots, n_r$ e un elemento $x = (x_1, \dots, x_r)$.
2. Sia $M = n_1 \cdots n_r$. Per ogni indice $k = 0, \dots, M - 1$ scrivi $k$ in base mista come $(k_1, \dots, k_r)$ con $0 \le k_i < n_i$.
3. Calcola $t = \sum_i \frac{k_i x_i \bmod n_i}{n_i}$ e memorizza $e^{2\pi i t}$.
4. Restituisci i valori in $x$ degli $M$ caratteri.
:::

```go file=examples/N8/lca/lca.go region=characters
for k := range vals {
    t, q := 0.0, k
    for i, n := range orders {
        t += float64(q%n*x[i]%n) / float64(n)
        q /= n
    }
    sin, cos := math.Sincos(2 * math.Pi * t)
    vals[k] = complex(cos, sin)
}
```

Per $G = \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$ e $x = (1, 1)$ il programma elenca le $6$ radici seste dell'unità, ognuna una volta. Quindi $x$ genera $G$, e $G \cong \mathbb{Z}/6\mathbb{Z}$. Per $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$ e $x = (1, 1)$ trova solo le $4$ radici quarte dell'unità, ognuna due volte.

::: check chk:pont-fourier
1. Quanto vale $\hat f(1)$, il valore nel carattere banale, per $f \in L^1(G)$?
2. Il duale del gruppo discreto $\mathbb{Q}$ è compatto?
3. Quali caratteri di $\mathbb{T}^2$ sono costanti sulla diagonale $\{(\theta, \theta)\}$?
:::
