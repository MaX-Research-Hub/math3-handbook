---
title: Coniche nel piano proiettivo
source: content/G2-classical-geometry/09-projective-maps/05-pmap-conics.md
source_hash: "65d0e063"
translator: agent
reviewed_by: ""
---

Nel piano affine, l'ellisse, la parabola e l'iperbole sono tre tipi di curva. Nel piano proiettivo diventano un'unica curva, vista in tre carte affine. In questa sezione $F$ è un campo con $1 + 1 \ne 0$.

::: definition def:pmap-projective-conic (Conica proiettiva)
Sia $S$ una matrice simmetrica invertibile $3 \times 3$ su $F$. L'insieme $C_S = \{[x] \in \mathbf{P}^2(F) : x^{\mathsf T} S x = 0\}$ è una **conica proiettiva** se non è vuoto. Chiamiamo $S$ una matrice della conica.
:::

::: lean def:pmap-projective-conic
:::

La condizione $x^{\mathsf T} S x = 0$ non dipende dalla scelta di $x$ nella sua classe, perché $(\lambda x)^{\mathsf T} S (\lambda x) = \lambda^2 x^{\mathsf T} S x$. Le matrici $S$ e $\lambda S$ danno la stessa conica. La matrice reale $\operatorname{diag}(1, 1, -1)$ dà la circonferenza $x^2 + y^2 = z^2$, che nella carta $z = 1$ è la circonferenza unitaria.

Una trasformazione proiettiva $[A]$ manda $C_S$ in una conica. Infatti $y = Ax$ dà $x^{\mathsf T} S x = y^{\mathsf T} S' y$ con $S' = A^{-\mathsf T} S A^{-1}$, quindi $[A](C_S) = C_{S'}$. La matrice $S'$ è di nuovo simmetrica e invertibile.

::: theorem thm:pmap-conic-normal-form (Una sola conica, a meno di trasformazioni proiettive) {lean="none: the proof is long and is left to a later pass"}
Ogni conica proiettiva su $F$ è l'immagine della conica $xz = y^2$ per una trasformazione proiettiva.
:::

::: proof
Sia $C = C_S$ e sia $f(x) = x^{\mathsf T} S x$. Scegliamo un punto $P$ su $C$ e portiamolo in $[1:0:0]$ mediante una trasformazione proiettiva. Allora $f$ non ha il termine $x^2$, quindi $f = x L(y, z) + g(y, z)$ con $L$ lineare e $g$ quadratica. Se $L = 0$, la prima riga di $S$ è nulla, il che è assurdo. Scegliamo $(y, z)$ con $L(y, z) \ne 0$ e poniamo $x = -g(y, z)/L(y, z)$. Questo dà un secondo punto $Q \ne P$ di $C$. Portiamo $Q$ in $[0:0:1]$ mediante una trasformazione proiettiva che fissa $[1:0:0]$.

Ora $f$ non ha né il termine $x^2$ né quello $z^2$, quindi $f = s\,xz + t\,xy + u\,yz + v\,y^2$. Qui $s \ne 0$, altrimenti la prima riga di $S$ è $(0, t/2, 0)$ e la terza riga è $(0, u/2, 0)$, e sono dipendenti. Sviluppiamo il prodotto
$$(sx + uy)\Big(z + \frac{t}{s}y\Big) = s\,xz + t\,xy + u\,yz + \frac{ut}{s}y^2.$$
Con $X = sx + uy$, $Y = y$, $Z = z + (t/s)y$ e $w = v - ut/s$, si ottiene $f = XZ + wY^2$. Il cambio di coordinate è invertibile. Se $w = 0$, la forma $XZ$ ha la matrice singolare con la riga centrale nulla, il che è assurdo. Quindi $w \ne 0$, e con $X' = -X/w$ la conica è $X'Z = Y^2$.
:::

Su $\mathbb{R}$ la circonferenza $x^2 + y^2 = z^2$ è una conica, quindi è proiettivamente la stessa di $xz = y^2$. La sostituzione $x \mapsto z - x$, $z \mapsto z + x$ lo mostra direttamente. La legge d'inerzia di Sylvester (@thm:form-sylvester) dà lo stesso risultato per un'altra strada: una matrice reale invertibile $S$ con $C_S$ non vuoto ha segnatura $(2, 1)$ o $(1, 2)$. Quindi $S$ o $-S$ è congruente a $\operatorname{diag}(1, 1, -1)$.

Nella carta $z = 1$, la circonferenza è un'ellisse. Altre carte mostrano altre curve. La conica $xz = y^2$ nella carta $z = 1$ è la parabola $x = y^2$, e nella carta $y = 1$ è l'iperbole $xz = 1$. In generale, una conica è un'ellisse, una parabola o un'iperbole in una carta quando interseca la retta all'infinito della carta in $0$, $1$ o $2$ punti. Trovi la parabola e l'iperbole come immagini di una circonferenza nell'@exr:pmap-affine-types.

::: proposition prop:pmap-conic-parametrization (Parametrizzazione razionale) {lean="none: this library has not stated it yet"}
L'applicazione $[s:t] \mapsto [s^2 : st : t^2]$ è una biiezione da $\mathbf{P}^1(F)$ alla conica $xz = y^2$. Quindi una conica su $\mathbb{F}_q$ ha esattamente $q + 1$ punti.
:::

::: proof
L'immagine sta sulla conica, poiché $s^2 t^2 = (st)^2$. Sia $[x:y:z]$ un punto sulla conica. Se $x \ne 0$, allora $[x:y:z] = [x^2 : xy : xz] = [x^2 : xy : y^2]$, l'immagine di $[x:y]$. Se $x = 0$, allora $y = 0$, e il punto è $[0:0:1]$, l'immagine di $[0:1]$. L'immagine determina $[s:t]$: è $[s^2 : st]$ quando $s \ne 0$ e $[st : t^2]$ quando $t \ne 0$. Il conteggio segue dal @thm:pmap-conic-normal-form, poiché $\mathbf{P}^1(\mathbb{F}_q)$ ha $q + 1$ punti.
:::

Il fascio di rette per un punto $P$ è una retta del piano duale. Quindi ha senso una trasformazione proiettiva dal fascio per $P$ al fascio per $Q$.

::: theorem thm:pmap-steiner (Costruzione di Steiner) {lean="none: the proof is long and is left to a later pass"}
Siano $P \ne Q$ punti di $\mathbf{P}^2(F)$ e sia $\varphi$ una trasformazione proiettiva dal fascio per $P$ al fascio per $Q$ con $\varphi(PQ) \ne PQ$. Allora i punti $\ell \cap \varphi(\ell)$ formano una conica proiettiva per $P$ e $Q$. Ogni conica per $P$ e $Q$ si ottiene così.
:::

::: proof
Scegliamo le coordinate con $P = [1:0:0]$ e $Q = [0:0:1]$. Le rette per $P$ sono $[0:b:c]$, le rette per $Q$ sono $[a:b:0]$, e $PQ$ è $[0:1:0]$, la retta $y = 0$. Scriviamo $\varphi$ come $(b, c) \mapsto M(b, c)^{\mathsf T}$ per una matrice invertibile $2 \times 2$ $M = (m_{ij})$.

Un punto $[x:y:z]$ sta sulla retta $[0:b:c]$ per $P$ con $[b:c] = [z:-y]$, e sulla retta $[a:b:0]$ per $Q$ con $[a:b] = [y:-x]$. Quindi sta su una coppia $\ell$, $\varphi(\ell)$ esattamente quando $M(z, -y)^{\mathsf T}$ e $(y, -x)^{\mathsf T}$ sono dipendenti:
$$m_{11}\,xz - m_{12}\,xy + m_{21}\,yz - m_{22}\,y^2 = 0.$$
La matrice $S$ di questa forma ha $\det S = \tfrac14 m_{11} \det M$, e $\varphi(PQ) = PQ$ significa $M(1, 0)^{\mathsf T} \in F(0, 1)^{\mathsf T}$, cioè $m_{11} = 0$. Quindi il luogo è una conica esattamente quando $\varphi(PQ) \ne PQ$. Contiene $P$ e $Q$.

Viceversa, una conica per $P$ e $Q$ ha, in queste coordinate, un'equazione senza termine $x^2$ e senza termine $z^2$. Ha la forma qui sopra per una qualche $M$. Poiché $\det S \ne 0$, sia $m_{11}$ sia $\det M$ non sono nulli, quindi $M$ dà una trasformazione proiettiva $\varphi$ con $\varphi(PQ) \ne PQ$.
:::

Nella @fig:pmap-steiner, la retta $PX$ è accoppiata alla retta $QX$. Leggi le pendenze delle rette come punti della retta proiettiva: l'applicazione tra le pendenze è una trasformazione lineare fratta. Steiner prese questa costruzione come definizione di conica [@steiner1832]. Non richiede una distanza, e dà la conica a partire da due fasci e una trasformazione proiettiva tra di essi.

::: figure fig:pmap-steiner {fig=g2-pmap-steiner width=0.6}
Costruzione di Steiner. Ogni retta per $P$ è accoppiata a una retta per $Q$ mediante una trasformazione proiettiva, e ogni coppia si incontra in un punto dell'ellisse.
:::

::: check chk:pmap-conics
1. Scrivi la matrice $S$ della conica $xz = y^2$ e verifica che $\det S \ne 0$.
2. Su $\mathbb{R}$, $x^2 + y^2 + z^2 = 0$ è una conica proiettiva?
3. Quanti punti ha la conica $x^2 + y^2 = z^2$ su $\mathbb{F}_5$? Elencali.
:::
