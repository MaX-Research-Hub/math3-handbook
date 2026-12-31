---
title: Carte della Terra
source: content/G3-curves-and-surfaces/04-first-fundamental-form/06-ffm-maps.md
source_hash: "241a82f6"
translator: agent
reviewed_by: ""
---

Un'applicazione di un pezzo di superficie su un'altra si misura in ogni punto con il suo differenziale, un'applicazione lineare tra due piani tangenti. L'algebra lineare descrive un'applicazione di questo tipo con due numeri, i suoi valori singolari. Mostrano subito se un'applicazione conserva angoli, aree o lunghezze, e quanto si allontana dal farlo.

## La distorsione in un punto

Sia $\boldsymbol{\varphi} \colon V \to \bar S$ un diffeomorfismo locale e $\mathbf{p} \in V$. In basi ortonormali di $T_{\mathbf{p}}S$ e $T_{\boldsymbol{\varphi}(\mathbf{p})}\bar S$ il differenziale $d\boldsymbol{\varphi}_{\mathbf{p}}$ ha una matrice invertibile $2 \times 2$ $A$. Altre basi ortonormali cambiano $A$ in $QAP$ con [[orthogonal-matrix|matrici ortogonali]] $P$ e $Q$, e cambiano $A^{\mathsf T}A$ in $P^{\mathsf T}(A^{\mathsf T}A)P$, che ha gli stessi autovalori. Quindi i [[singular-value|valori singolari]] $\sigma_1 \ge \sigma_2 > 0$ di $A$ (@def:singular-value) dipendono solo da $\boldsymbol{\varphi}$ e $\mathbf{p}$. Per la @prop:ellipse, $d\boldsymbol{\varphi}_{\mathbf{p}}$ manda la circonferenza unitaria di $T_{\mathbf{p}}S$ su un'ellisse con semiassi $\sigma_1$ e $\sigma_2$. Questa ellisse è l'**indicatrice di Tissot** di $\boldsymbol{\varphi}$ in $\mathbf{p}$.

::: proposition prop:ffm-tissot (Distorsione e valori singolari)
Siano $\sigma_1 \ge \sigma_2$ i valori singolari di $d\boldsymbol{\varphi}_{\mathbf{p}}$.

1. Per ogni $\mathbf{w} \ne \mathbf{0}$ in $T_{\mathbf{p}}S$ vale $\sigma_2 \le \lVert d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) \rVert / \lVert \mathbf{w} \rVert \le \sigma_1$, e tutti e due gli estremi sono raggiunti.
2. Con carte $\mathbf{x}$ e $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$, i numeri $\sigma_1^2$ e $\sigma_2^2$ sono le radici di $\det(\bar M - \sigma^2 M) = 0$, e $\sigma_1 \sigma_2 = \sqrt{\bar E \bar G - \bar F^2} / \sqrt{EG - F^2}$.
3. L'applicazione $\boldsymbol{\varphi}$ è conforme se e solo se $\sigma_1 = \sigma_2$ in ogni punto, e allora $\lambda = \sigma_1$. È equiareale se e solo se $\sigma_1 \sigma_2 = 1$ in ogni punto. È un'isometria locale se e solo se $\sigma_1 = \sigma_2 = 1$ in ogni punto.
:::

::: proof
1. Nelle coordinate ortonormali, $\lVert A\mathbf{c} \rVert^2 = \mathbf{c}^{\mathsf T} A^{\mathsf T}A \mathbf{c}$ sta tra $\sigma_2^2 \lVert \mathbf{c} \rVert^2$ e $\sigma_1^2 \lVert \mathbf{c} \rVert^2$, con uguaglianza negli autovettori di $A^{\mathsf T}A$.
2. Sia $P$ la matrice di $\mathbf{x}_u$, $\mathbf{x}_v$ in una base ortonormale di $T_{\mathbf{p}}S$, quindi $M = P^{\mathsf T}P$. Un vettore con coordinate $\mathbf{c}$ nella base $\mathbf{x}_u$, $\mathbf{x}_v$ ha coordinate ortonormali $P\mathbf{c}$. Per l'@eq:ffm-push, $\lVert AP\mathbf{c} \rVert^2 = \mathbf{c}^{\mathsf T}\bar M\mathbf{c}$ per ogni $\mathbf{c}$, quindi $P^{\mathsf T}A^{\mathsf T}AP = \bar M$. Allora
$$ \det(A^{\mathsf T}A - \sigma^2 I) = \det\big( P^{-\mathsf T} (\bar M - \sigma^2 M) P^{-1} \big) = \frac{\det(\bar M - \sigma^2 M)}{\det M} . $$
Il prodotto delle radici del primo membro è $\det A^{\mathsf T}A = \det \bar M / \det M$, e l'@eq:ffm-gram dà la seconda affermazione.
3. L'applicazione è conforme in $\mathbf{p}$ esattamente quando $A^{\mathsf T}A = \lambda^2 I$. Una matrice simmetrica è un multiplo di $I$ esattamente quando i suoi due autovalori sono uguali. La seconda affermazione segue dalla parte 2 e dall'@eq:ffm-equiareal, e la terza è il caso $\lambda = 1$ della prima.
:::

Quando $F = \bar F = 0$, le matrici $M$ e $\bar M$ sono diagonali e le due radici sono $\bar E / E$ e $\bar G / G$. Questo dà i valori singolari di quattro carte della sfera alla latitudine $\varphi$.

| carta | formula | $\sigma$ lungo i paralleli | $\sigma$ lungo i meridiani | tipo |
|---|---|---|---|---|
| plate carrée | $(\theta, \varphi)$ | $1/\cos\varphi$ | $1$ | nessuna delle due |
| Mercatore | $(\theta, \psi(\varphi))$ | $1/\cos\varphi$ | $1/\cos\varphi$ | conforme |
| Archimede, Lambert | $(\theta, \sin\varphi)$ | $1/\cos\varphi$ | $\cos\varphi$ | equiareale |
| stereografica | @eq:rsf-stereo | $1/(1 - \sin\varphi)$ | $1/(1 - \sin\varphi)$ | conforme |

La terza carta è la proiezione del @thm:ffm-archimedes seguita dallo srotolamento del cilindro sul piano, che conserva la prima forma fondamentale. La @fig:ffm-tissot disegna le indicatrici delle prime tre carte su una griglia di punti, ognuna ridotta dello stesso piccolo fattore. Sulla carta di Mercatore le ellissi sono circonferenze che crescono verso i poli. Sulla carta di Lambert sono ellissi con la stessa area che si appiattiscono verso i poli. La plate carrée rinuncia a tutte e due le proprietà e in cambio conserva le lunghezze dei meridiani.

::: figure fig:ffm-tissot {fig=g3-ffm-tissot width=1.0}
Le indicatrici di Tissot alle latitudini $0^\circ$, $\pm 30^\circ$ e $\pm 60^\circ$ su tre carte della sfera. A sinistra: la plate carrée. Al centro: la carta di Mercatore. A destra: la carta equiareale di Lambert, la proiezione di Archimede srotolata. Ogni ellisse è l'immagine di una piccola circonferenza sulla sfera, sempre dello stesso raggio.
:::

## Coordinate isoterme

Una parametrizzazione è un'applicazione di un insieme aperto del piano su un pezzo di $S$. È conforme quando le curve coordinate sono ortogonali e le due coordinate hanno la stessa scala.

::: definition def:ffm-isothermal (Coordinate isoterme)
Una parametrizzazione $\mathbf{x} \colon U \to S$ ha **coordinate isoterme** se $E = G$ e $F = 0$ su $U$.
:::

::: lean def:ffm-isothermal
:::

Per il @thm:ffm-conformal-criterion, con la carta $(u, v, 0)$ del piano, le coordinate di $\mathbf{x}$ sono isoterme esattamente quando $\mathbf{x}^{-1}$ è un'applicazione conforme di $\mathbf{x}(U)$ su $U$. La carta stereografica, il catenoide e l'elicoide dell'@ex:ffm-catenoid hanno coordinate isoterme. Sulla sfera, le coordinate di Mercatore $(\theta, \psi)$ con $\varphi = 2\arctan e^{\psi} - \pi/2$ sono isoterme, con $E = G = \cos^2\varphi$. La longitudine e la latitudine non lo sono.

::: theorem thm:ffm-isothermal-existence (Le coordinate isoterme esistono)
Ogni punto di una superficie regolare appartiene all'immagine di una parametrizzazione con coordinate isoterme.
:::

Non dimostriamo il teorema in generale. Richiede la soluzione di un'equazione alle derivate parziali, l'equazione di Beltrami, e la dimostrazione usa strumenti di analisi che vanno oltre questo libro. Il Capitolo 11 lo dimostra per le superfici minime, dove la soluzione è esplicita. Gauss trovò le coordinate isoterme per le superfici analitiche nel 1822 con i numeri complessi (@exr:ffm-gauss1825).

Il teorema ha una conseguenza per le applicazioni tra superfici. Sia $\mathbf{p} \in S$ e $\bar{\mathbf{p}} \in \bar S$, con carte isoterme $\mathbf{x}$ e $\bar{\mathbf{x}}$ sullo stesso disco. Allora $\bar{\mathbf{x}} \circ \mathbf{x}^{-1}$ è conforme, per il @thm:ffm-conformal-criterion con $\mu^2 = \bar E / E$. Quindi due superfici regolari qualsiasi sono localmente conformi tra loro. Per le lunghezze la situazione è opposta: il Capitolo 7 trova un numero, la curvatura gaussiana, che un'isometria locale deve conservare.

::: check chk:ffm-maps
1. Quali valori singolari ha l'applicazione $(u, v) \mapsto (2u, v)$ del piano? Disegna la sua indicatrice di Tissot.
2. Trova i valori singolari della plate carrée alla latitudine $60^\circ$, e il fattore con cui lì cambia le aree.
:::
