---
title: L'embedding di Veronese
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/06-mrat-veronese.md
source_hash: "d8b191e7"
translator: agent
reviewed_by: ""
---

Una sezione iperpiana è più facile da capire di una sezione con un'ipersuperficie di grado $d$. L'embedding di Veronese trasforma la seconda nella prima: usa tutti i monomi di grado $d$ come nuove coordinate.

Scrivi $x^\alpha = x_0^{\alpha_0} \cdots x_n^{\alpha_n}$ per un vettore di esponenti $\alpha = (\alpha_0, \dots, \alpha_n)$, e sia $|\alpha|$ la somma delle sue componenti. Ci sono $\binom{n + d}{n}$ monomi con $|\alpha| = d$. Sia $N = \binom{n + d}{n} - 1$, e siano le coordinate $z_\alpha$ di $\mathbb{P}^N$ indicizzate dai vettori con $|\alpha| = d$.

::: proposition prop:mrat-veronese (Embedding di Veronese) {lean="none: Mathlib has no Veronese map of projective spaces, and the isomorphism onto its image needs morphisms of quasi-projective varieties that Mathlib does not have"}
Sia $d \ge 1$. L'applicazione
$$ \nu_d : \mathbb{P}^n \to \mathbb{P}^N , \qquad \nu_d([x]) = [x^\alpha]_{|\alpha| = d} $$ {#eq:mrat-veronese}
è un isomorfismo da $\mathbb{P}^n$ sulla varietà proiettiva $V$ con le equazioni
$$ z_\alpha z_\beta = z_\gamma z_\delta \quad \text{per tutti } \alpha, \beta, \gamma, \delta \text{ con } \alpha + \beta = \gamma + \delta . $$ {#eq:mrat-veronese-equations}
:::

::: proof
Le potenze $x_i^d$ non hanno uno zero comune, quindi $\nu_d$ è un morfismo per la @prop:mrat-forms. La sua immagine sta in $V$, poiché $x^\alpha x^\beta = x^\gamma x^\delta$ se $\alpha + \beta = \gamma + \delta$. Sia $e_i$ il vettore di esponenti di $x_i$.

*Una coordinata $z_{de_i}$ non è $0$.* Sia $z \in V$. Tra tutti gli $\alpha$ con $z_\alpha \ne 0$, scegline uno con la componente $\alpha_i$ più grande possibile, quindi $\alpha_i \ge 1$. Supponi che $\alpha \ne de_i$. Allora $\alpha_j \ge 1$ per qualche $j \ne i$. L'equazione
$$ z_\alpha^2 = z_{\alpha + e_i - e_j}\, z_{\alpha - e_i + e_j} $$
mostra che $z_{\alpha + e_i - e_j} \ne 0$. Questo indice ha la componente maggiore $\alpha_i + 1$, una contraddizione.

*L'inversa.* Sull'insieme aperto $V_i = \{ z \in V : z_{de_i} \ne 0 \}$ definisci
$$ \psi_i(z) = [\, z_{(d - 1)e_i + e_0} : \dots : z_{(d - 1)e_i + e_n} \,] \in \mathbb{P}^n . $$
È un morfismo, poiché la coordinata con indice $(d - 1)e_i + e_i$ non è $0$. Se $z = \nu_d([x])$ con $x_i \ne 0$, allora $\psi_i(z) = [x_i^{d - 1}x_0 : \dots : x_i^{d - 1}x_n] = [x]$.

Resta da dimostrare che $\nu_d(\psi_i(z)) = z$ per $z \in V_i$. Poni $c = z_{de_i}$ e $x_j = z_{(d - 1)e_i + e_j}$. Sia $|\beta| = m < d$. Per l'@eq:mrat-veronese-equations
$$ z_{(d - m)e_i + \beta}\, x_j = c\, z_{(d - m - 1)e_i + \beta + e_j} , $$
perché le somme degli indici coincidono. Usiamo questa identità una volta per ogni fattore di un monomio $x^\alpha$ con $|\alpha| = d$, tranne il primo, e otteniamo $x^\alpha = c^{d - 1}z_\alpha$. Quindi $\nu_d(\psi_i(z)) = z$. Quindi $\nu_d$ è una biiezione su $V$ e la sua inversa è il morfismo $\psi_i$ su ogni $V_i$.
:::

L'applicazione $\nu_d$ è l'**embedding di Veronese** di grado $d$. Per $n = 2$ e $d = 2$ le sei coordinate sono i monomi nella @fig:mrat-veronese, e l'immagine è la *superficie di Veronese* in $\mathbb{P}^5$.

::: figure fig:mrat-veronese {fig=g7-mrat-veronese width=0.6}
I sei monomi di grado $2$ in $x, y, z$, disposti secondo i loro esponenti. Due coppie con lo stesso punto medio hanno lo stesso prodotto. Le coppie indicate danno $x^2 \cdot y^2 = (xy)^2$ e $xz \cdot yz = xy \cdot z^2$. Ci sono sei equazioni di questo tipo, e definiscono la superficie di Veronese.
:::

## Le ipersuperfici diventano iperpiani

Sia $F = \sum c_\alpha x^\alpha$ una forma non nulla di grado $d$, e sia $H_F$ l'iperpiano $\sum c_\alpha z_\alpha = 0$ di $\mathbb{P}^N$. Allora
$$ \nu_d(V(F)) = \nu_d(\mathbb{P}^n) \cap H_F . $$ {#eq:mrat-hyperplane-section}
Quindi $\nu_d$ manda $\mathbb{P}^n \setminus V(F)$ in un sottoinsieme chiuso di $\mathbb{P}^N \setminus H_F$. Il complementare di un iperpiano è una copia di $\mathbb{A}^N$. Quindi il complementare di un'ipersuperficie in $\mathbb{P}^n$ è affine. Questo non è visibile nelle coordinate di $\mathbb{P}^n$, dove l'insieme di solito non è contenuto in un solo pezzo standard. L'@exr:mrat-complement trova le sue funzioni regolari.

::: example ex:mrat-veronese-degree (Coniche e il grado della superficie di Veronese)
Ogni conica in $\mathbb{P}^2$ è una sezione iperpiana della superficie di Veronese, per l'@eq:mrat-hyperplane-section. Due iperpiani $H_F$ e $H_G$ tagliano la superficie nei punti $\nu_2(p)$ per i punti comuni delle coniche $F = 0$ e $G = 0$. Il *grado* di una superficie in $\mathbb{P}^5$ è il numero dei suoi punti comuni con due iperpiani in posizione generale. Su $\mathbb{C}$ le ellissi $x^2 + 4y^2 = 4z^2$ e $4x^2 + y^2 = 4z^2$ dell'@ex:pvar-two-ellipses hanno esattamente quattro punti comuni, i punti $[x : y : z]$ con $x^2 = y^2 = \tfrac45z^2$. Il Capitolo 7 dimostra che due coniche senza una componente comune hanno sempre quattro punti, se si contano con le molteplicità. Quindi la superficie di Veronese ha grado $4$.
:::

L'embedding di Segre e quello di Veronese vanno d'accordo. Sia $\delta : \mathbb{P}^n \to \mathbb{P}^n \times \mathbb{P}^n$ l'applicazione diagonale $p \mapsto (p, p)$. Allora $\sigma(\delta([x]))$ è la matrice simmetrica $(x_ix_j)$. I suoi elementi sono i monomi di grado $2$. Otteniamo così il quadrato della @fig:mrat-square, in cui $\iota$ scrive le coordinate $z_\alpha$ in una matrice simmetrica. L'immagine $\nu_2(\mathbb{P}^n)$ è quindi l'insieme delle matrici simmetriche di rango $1$ a meno di un fattore, e le equazioni @eq:mrat-veronese-equations per $d = 2$ sono i suoi minori $2 \times 2$.

::: figure fig:mrat-square {fig=g7-mrat-square width=0.72}
Gli embedding di Segre e di Veronese in un quadrato, con $M = (n + 1)^2 - 1$. Tutti e due i cammini da $\mathbb{P}^n$ a $\mathbb{P}^M$ mandano $[x]$ alla matrice $(x_ix_j)$. Per $n = 1$ questa è la matrice con le righe $(x^2, xy)$ e $(xy, y^2)$.
:::

## Curve normali razionali

Per $n = 1$ l'immagine di $\nu_d$ è la curva
$$ \{ [s^d : s^{d - 1}t : s^{d - 2}t^2 : \dots : t^d] : [s : t] \in \mathbb{P}^1 \} \subseteq \mathbb{P}^d . $$ {#eq:mrat-normal-curve}
Una **curva normale razionale** in $\mathbb{P}^d$ è una curva che si ottiene da questa con un'applicazione proiettiva. Per la @prop:mrat-veronese è isomorfa a $\mathbb{P}^1$. Per $d = 2$ è una conica, $xz = y^2$, e per $d = 3$ è la cubica sghemba (@def:pvar-twisted-cubic). Le equazioni di $V$ dicono che tutti i minori $2 \times 2$ della matrice
$$ \begin{pmatrix} z_0 & z_1 & \dots & z_{d - 1} \\ z_1 & z_2 & \dots & z_d \end{pmatrix} $$
sono $0$, dove $z_i$ è la coordinata corrispondente a $s^{d - i}t^i$. Un iperpiano $\sum c_iz_i = 0$ incontra la curva dove la forma binaria $\sum c_is^{d - i}t^i$ è $0$. Quindi incontra la curva in almeno un punto e al più $d$ punti.

::: check chk:mrat-veronese
1. Quanto vale $N$ per $\nu_3 : \mathbb{P}^2 \to \mathbb{P}^N$, e quali ipersuperfici diventano sezioni iperpiane?
2. Quale iperpiano di $\mathbb{P}^5$ taglia la superficie di Veronese nell'immagine con $\nu_2$ della retta $x = 0$?
3. Quanti punti distinti della cubica sghemba stanno nel piano $z_0 = z_3$ su $\mathbb{C}$?
:::
