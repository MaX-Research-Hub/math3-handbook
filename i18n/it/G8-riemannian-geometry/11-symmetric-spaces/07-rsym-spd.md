---
title: Lo spazio delle matrici definite positive
source: content/G8-riemannian-geometry/11-symmetric-spaces/07-rsym-spd.md
source_hash: "e5918c97"
translator: agent
reviewed_by: ""
---

Le matrici di covarianza e le matrici di Gram invertibili, e i tensori di diffusione, sono punti dello spazio $\mathcal{P}_n$ delle matrici simmetriche definite positive $n \times n$. Per $V, W \in \operatorname{Sym}(n) = T_A\mathcal{P}_n$ sia
$$ \langle V, W \rangle_A = \operatorname{tr} (A^{-1} V A^{-1} W) . $$ {#eq:rsym-spd-metric}
Questa è la **metrica affine-invariante**, la cui norma è nell'@ex:rsym-inverse. Il nome viene dall'invarianza rispetto a ogni cambio di coordinate di $\mathbb{R}^n$, che agisce con $A \mapsto gAg^{\mathsf{T}}$.

::: theorem thm:rsym-spd (Matrici definite positive)
Sia $n \ge 1$ e sia $G$ la componente connessa di $1$ in $\mathrm{GL}(n, \mathbb{R})$.

1. Le applicazioni $A \mapsto gAg^{\mathsf{T}}$ per $g \in \mathrm{GL}(n, \mathbb{R})$ sono isometrie, e $G$ agisce in modo transitivo. $\mathcal{P}_n = G/\mathrm{SO}(n)$ è uno spazio simmetrico con $s_P(A) = PA^{-1}P$.
2. $\exp_1(V) = e^V$. Per $A, B \in \mathcal{P}_n$ esiste esattamente una geodetica $\gamma$ con $\gamma(0) = A$ e $\gamma(1) = B$:
$$ \gamma(t) = A^{1/2} \big( A^{-1/2} B A^{-1/2} \big)^t A^{1/2} , \qquad d(A, B) = \Big( \sum_{i=1}^n (\log \lambda_i)^2 \Big)^{1/2} , $$ {#eq:rsym-spd-distance}
dove $\lambda_1, \dots, \lambda_n$ sono gli autovalori di $A^{-1}B$.
3. Nel punto $1$ si ha $R(V, W)Z = -\frac{1}{4}[[V, W], Z]$, quindi $K(V, W) = \frac{1}{4} \operatorname{tr} \big( [V, W]^2 \big) \le 0$ per $V, W$ ortonormali. Lo spazio $\mathcal{P}_n$ è una varietà di Hadamard.
:::

::: proof
*Parte 1.* Con $A' = gAg^{\mathsf{T}}$ e $V' = gVg^{\mathsf{T}}$ si ha $A'^{-1}V' = (g^{\mathsf{T}})^{-1}A^{-1}Vg^{\mathsf{T}}$. Quindi le tracce coincidono. Ogni $A \in \mathcal{P}_n$ è della forma $gg^{\mathsf{T}}$ con $g = A^{1/2} = \exp(\frac{1}{2}\log A) \in G$. Per l'@ex:rsym-inverse $s_1(A) = A^{-1}$ è la simmetria in $1$. Per l'@eq:rsym-conjugate con $\varphi(A) = P^{1/2}AP^{1/2}$ ottieni $s_P(A) = PA^{-1}P$.

Sia $\sigma(g) = (g^{\mathsf{T}})^{-1}$ su $G$. Su $G$ il determinante è positivo, quindi $G^\sigma = G \cap \mathrm{O}(n) = \mathrm{SO}(n)$. Questo è anche lo stabilizzatore di $1$. Quindi $(G, \mathrm{SO}(n))$ è una coppia simmetrica, $\mathfrak{p} = \operatorname{Sym}(n)$, e $G/\mathrm{SO}(n) \to \mathcal{P}_n$, $g \mapsto gg^{\mathsf{T}}$, è un diffeomorfismo per il @thm:lgp-homogeneous. Un elemento $X \in \mathfrak{p}$ è il vettore tangente
$$ \tfrac{d}{dt}\Big|_{t=0} e^{tX} \cdot 1 \cdot (e^{tX})^{\mathsf{T}} = 2X . $$ {#eq:rsym-two}

*Parte 3, la curvatura.* Sia $V = 2X$, $W = 2Y$ e $Z = 2T$. Per l'@eq:rsym-curvature $R(V, W)Z = -2[[X, Y], T] = -\frac{1}{4}[[V, W], Z]$. Per $V, W$ ortonormali
$$ K(V, W) = -\tfrac{1}{4}\operatorname{tr}([[V, W], W]V) = -\tfrac{1}{4}\operatorname{tr}([V, W][W, V]) = \tfrac{1}{4}\operatorname{tr}([V, W]^2) . $$
La matrice $C = [V, W]$ è antisimmetrica, quindi $\operatorname{tr}(C^2) = -\operatorname{tr}(CC^{\mathsf{T}}) \le 0$. Per omogeneità nessuna curvatura sezionale è positiva.

*Parte 2.* Per il @thm:rsym-curvature e l'@eq:rsym-two la geodetica da $1$ con velocità $V = 2X$ è $e^{tX}e^{tX} = e^{tV}$. Quindi $\exp_1(V) = e^V$. Per il teorema spettrale $V \mapsto e^V$ è una biiezione da $\operatorname{Sym}(n)$ a $\mathcal{P}_n$, con inversa $\log$. Quindi esiste esattamente una geodetica da $1$ a $B$, ed è $B^t$. È minima, e $d(1, B) = |\log B|$ è la radice della somma dei quadrati $(\log \lambda_i)^2$ degli autovalori di $B$. L'isometria data da $g = A^{1/2}$ la porta in $A$. La matrice $A^{-1/2}BA^{-1/2}$ ha gli autovalori di $A^{-1}B$. Per il @thm:chad-cartan-hadamard $\exp_1$ è un rivestimento. È iniettiva, quindi $\mathcal{P}_n$ è semplicemente connesso ed è una varietà di Hadamard.
:::

Il fattore $\frac{1}{4}$ nella curvatura deriva dal fattore $2$ nell'@eq:rsym-two. La @fig:rsym-cone mostra lo spazio per $n = 2$.

::: figure fig:rsym-cone {fig=g8-rsym-cone width=0.85}
Il cono $\mathcal{P}_2$, con le coordinate $x = \frac{1}{2}(a_{11} - a_{22})$, $y = a_{12}$, $z = \frac{1}{2}(a_{11} + a_{22})$, per cui $\det A = z^2 - x^2 - y^2$. La superficie è $\det A = 1$, fino alla distanza $1.6$ dalla matrice $1$. Le curve sono geodetiche $e^{tV}$ da $1$. Per $\operatorname{tr} V = 0$ (blu) esse restano sulla superficie. La tratteggiata è $e^t \cdot 1$. La parte anteriore del cono è omessa.
:::

## Fattorizzazione del determinante

::: proposition prop:rsym-spd-one (Determinante uno)
Sia $n \ge 2$ e $\mathcal{P}_n^1 = \{A \in \mathcal{P}_n : \det A = 1\}$.

1. L'applicazione $(t, A) \mapsto e^{t/\sqrt{n}}A$ è un'isometria da $\mathbb{R} \times \mathcal{P}_n^1$ su $\mathcal{P}_n$.
2. $\mathcal{P}_n^1 = \mathrm{SL}(n, \mathbb{R})/\mathrm{SO}(n)$ è uno spazio simmetrico di tipo non compatto e una varietà di Hadamard.
:::

::: proof
*Parte 1.* L'inversa è $B \mapsto (\frac{1}{\sqrt{n}}\log\det B, (\det B)^{-1/n}B)$. I vettori tangenti di $\mathcal{P}_n^1$ in $A$ sono le $V$ con $\operatorname{tr}(A^{-1}V) = 0$. La derivata dell'applicazione manda $(r, V)$ in un vettore $V'$ in $A' = e^{t/\sqrt{n}}A$ con $A'^{-1}V' = \frac{r}{\sqrt{n}} + A^{-1}V$. La traccia del suo quadrato è $r^2 + |V|_A^2$.

*Parte 2.* Un fattore di un prodotto è totalmente geodetico, e qui è chiuso, e $s_P$ manda $\mathcal{P}_n^1$ in se stesso per $\det P = 1$. Quindi $\mathcal{P}_n^1$ è uno spazio simmetrico. È diffeomorfo a $\{V \in \operatorname{Sym}(n) : \operatorname{tr} V = 0\}$ con $\log$, quindi è una varietà di Hadamard. Ogni $g \in \mathrm{SL}(n, \mathbb{R})$ è della forma $(gg^{\mathsf{T}})^{1/2}k$ con $k \in \mathrm{SO}(n)$. Quindi questo gruppo è connesso, e la dimostrazione del @thm:rsym-spd dà la coppia con $\mathfrak{p} = \{X \in \operatorname{Sym}(n) : \operatorname{tr} X = 0\}$. Poiché nessuna curvatura sezionale è positiva, $\operatorname{Ric}(X, X) = 0$ vale solo se $[X, Y] = 0$ per ogni $Y \in \mathfrak{p}$. Allora $X$ è un multiplo di $1$ con traccia $0$, quindi $X = 0$. Quindi $\operatorname{Ric} < 0$.
:::

::: example ex:rsym-spd2 (Due per due)
In $\mathcal{P}_2^1$ nel punto $1$ sia $V = \frac{1}{\sqrt{2}}\operatorname{diag}(1, -1)$ e $W = \frac{1}{\sqrt{2}}\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$. Sono ortonormali, poiché $\operatorname{tr} V^2 = \operatorname{tr} W^2 = 1$. Il quadrato di $[V, W] = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ ha traccia $-2$. Quindi $K(V, W) = -\frac{1}{2}$, e $\mathcal{P}_2^1$ è il piano iperbolico con tutte le lunghezze moltiplicate per $\sqrt{2}$.

Le distanze coincidono. La matrice $g = \operatorname{diag}(e^{1/2}, e^{-1/2})$ porta $i$ in $ei$, di distanza $1$ in $\mathbb{H}^2$. In $\mathcal{P}_2^1$ trasla $1$ in $\operatorname{diag}(e, \frac{1}{e})$, di distanza $\sqrt{1 + 1} = \sqrt{2}$.
:::

Lungo una geodetica il determinante è $\det \gamma(t) = (\det A)^{1-t}(\det B)^t$ (@exr:rsym-determinant). Il segmento rettilineo da $A$ a $B$ ha un determinante maggiore nei punti interni, come mostra la @fig:rsym-ellipses.

::: figure fig:rsym-ellipses {fig=g8-rsym-ellipses width=1.0}
Da $A$ a $B$, disegnate come le ellissi $\{A^{1/2}u : |u| = 1\}$. Tutte e due hanno area $\pi$, semiassi $2$ e $\frac{1}{2}$, e assi maggiori con angolo $60°$. In alto: la geodetica dell'@eq:rsym-spd-distance per $t = 0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$. Tutte le aree sono $\pi$. In basso: il segmento $(1 - t)A + tB$. La sua ellisse intermedia ha area $1.907\pi$.
:::

## Altri spazi di matrici

Gli stessi passaggi danno gli spazi della tabella. Nella colonna $G/K$ l'involuzione è $g \mapsto DgD$ con una matrice diagonale $D$ di segni, oppure $g \mapsto \bar{g}$, oppure lo scambio di due fattori.

| Spazio | $G/K$ | Dimensione | Rango | Spazio duale |
| --- | --- | --- | --- | --- |
| sfera $S^n$ | $\mathrm{SO}(n + 1)/\mathrm{SO}(n)$ | $n$ | $1$ | $\mathbb{H}^n$ |
| $\mathbb{C}P^n$ | $\mathrm{SU}(n + 1)/\mathrm{S}(\mathrm{U}(1) \times \mathrm{U}(n))$ | $2n$ | $1$ | $\mathrm{SU}(1, n)/K$ |
| $p$-piani orientati in $\mathbb{R}^{p+q}$ | $\mathrm{SO}(p + q)/(\mathrm{SO}(p) \times \mathrm{SO}(q))$ | $pq$ | $\min(p, q)$ | $\mathrm{SO}(p, q)_0/K$ |
| gruppo $\mathrm{SU}(n)$ | $\mathrm{SU}(n)^2/\mathrm{SU}(n)$ | $n^2 - 1$ | $n - 1$ | $\mathrm{SL}(n, \mathbb{C})/\mathrm{SU}(n)$ |
| $\mathrm{SU}(n)/\mathrm{SO}(n)$ | lo stesso | $\frac{(n - 1)(n + 2)}{2}$ | $n - 1$ | $\mathcal{P}_n^1$ |

La sezione successiva definisce il rango. L'ultima riga è $\mathfrak{g}^*$ per $\mathcal{P}_n^1$: le matrici $U + iX$ con $U$ antisimmetrica e $X$ simmetrica di traccia $0$ formano $\mathfrak{su}(n)$.

::: check chk:rsym-spd
1. Calcola $d(1, 4 \cdot 1)$ in $\mathcal{P}_2$ e in $\mathcal{P}_3$.
2. Per quali $V, W \in \operatorname{Sym}(n)$ vale $K(V, W) = 0$ nel punto $1$?
3. Il segmento $(1 - t) \cdot 1 + tB$ è una geodetica a meno di parametrizzazione, per $B = 4 \cdot 1$ e per $B = \operatorname{diag}(1, 4)$?
:::
