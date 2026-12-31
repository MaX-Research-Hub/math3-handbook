---
title: Involuzioni di Cartan
source: content/G12-lie-groups/11-noncompact-groups/02-ncss-involuzione.md
source_hash: "3ac210f5"
translator: agent
reviewed_by: ""
---

Una matrice reale è la somma di una parte antisimmetrica e di una parte simmetrica. L'applicazione $\theta X = -X^T$ vale $1$ sulla prima parte e $-1$ sulla seconda, ed è un automorfismo di $\mathfrak{sl}(n, \mathbb{R})$. Cerchiamo un'applicazione simile su ogni algebra semisemplice $\mathfrak{g}$. La forma di Killing ci dice che cosa significa «simmetrica».

::: definition def:ncss-cartan-involuzione (Involuzione di Cartan)
Un'**involuzione di Cartan** di $\mathfrak{g}$ è un automorfismo $\theta$ con $\theta^2 = 1$ per cui la forma simmetrica
$$ \kappa_\theta(X, Y) = -\kappa(X, \theta Y) $$ {#eq:ncss-kappa-theta}
è definita positiva. I suoi autospazi sono $\mathfrak{k} = \{X : \theta X = X\}$ e $\mathfrak{p} = \{X : \theta X = -X\}$.
:::

::: lean def:ncss-cartan-involuzione
:::

La forma $\kappa_\theta$ è simmetrica perché gli automorfismi conservano $\kappa$ (@prop:kill-iso). L'identità è un'involuzione di Cartan esattamente quando $\kappa$ è definita negativa. Allora $\mathfrak{p} = 0$. Per il @thm:lhaa-compact-algebra questo è il caso di un'algebra di Lie compatta.

::: lemma lem:ncss-brackets (Le due parti) {lean="none: the proof is long and is left to a later pass"}
Sia $\theta$ un'involuzione di Cartan di $\mathfrak{g}$.

1. $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$, con $[\mathfrak{k}, \mathfrak{k}] \subseteq \mathfrak{k}$, $[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$ e $[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$.
2. $\kappa$ è definita negativa su $\mathfrak{k}$ e definita positiva su $\mathfrak{p}$, e $\kappa(\mathfrak{k}, \mathfrak{p}) = 0$.
3. La trasposta di $\operatorname{ad} X$ rispetto a $\kappa_\theta$ è $-\operatorname{ad}\theta X$. Quindi $\operatorname{ad} X$ è antisimmetrica per $X \in \mathfrak{k}$ e simmetrica per $X \in \mathfrak{p}$.
4. $\theta$ conserva ogni ideale semplice di $\mathfrak{g}$, e vale $1$ su un ideale esattamente quando questo ideale è compatto.
:::

::: proof
1\. Scrivi $X = \frac12(X + \theta X) + \frac12(X - \theta X)$. Le relazioni tra le parentesi vengono da $\theta[X, Y] = [\theta X, \theta Y]$.

2\. Su $\mathfrak{k}$ si ha $\kappa = -\kappa_\theta$, e su $\mathfrak{p}$ si ha $\kappa = \kappa_\theta$. Per $X \in \mathfrak{k}$ e $Y \in \mathfrak{p}$ il numero $\kappa(X, Y) = \kappa(\theta X, \theta Y) = -\kappa(X, Y)$ è $0$.

3\. Per l'invarianza di $\kappa$ ottieni $\kappa_\theta([X, Y], Z) = -\kappa([X, Y], \theta Z) = \kappa(Y, [X, \theta Z]) = \kappa(Y, \theta[\theta X, Z]) = \kappa_\theta(Y, -[\theta X, Z])$.

4\. Sia $\mathfrak{s}$ un ideale semplice. Allora $\theta\mathfrak{s}$ è un ideale semplice. Se non coincide con $\mathfrak{s}$, allora $\kappa(\mathfrak{s}, \theta\mathfrak{s}) = 0$ (@thm:kill-simple-ideals), quindi $\kappa_\theta = 0$ su $\mathfrak{s}$, e questa è una contraddizione. Se $\theta = 1$ su $\mathfrak{s}$, allora $\kappa$ è definita negativa lì. Viceversa, supponi che $\kappa$ sia definita negativa su $\mathfrak{s}$. Per la parte 2 nessun $X \ne 0$ in $\mathfrak{s}$ soddisfa $\theta X = -X$, quindi $\theta = 1$ su $\mathfrak{s}$.
:::

Per le matrici esiste una formula per $\theta$.

::: proposition prop:ncss-star (Algebre di matrici) {lean="none: the proof is long and is left to a later pass"}
Sia $\mathfrak{g} \ne 0$ un'algebra di Lie reale di matrici complesse $n \times n$ con centro $0$ che contiene $X^*$ per ogni $X$. Allora $\mathfrak{g}$ è semisemplice e $\theta X = -X^*$ è un'involuzione di Cartan.
:::

::: proof
L'applicazione $\theta$ è un automorfismo di $\mathfrak{g}$, poiché $-[X, Y]^* = [X^*, Y^*]$. Su $\mathfrak{g}$ usa il prodotto scalare $\langle X, Y \rangle = \operatorname{Re}\operatorname{tr}(XY^*)$. Allora $\langle [X, Y], Z \rangle = \operatorname{Re}\operatorname{tr}(XYZ^* - YXZ^*) = \langle Y, [X^*, Z] \rangle$, quindi $\operatorname{ad} X^*$ è la trasposta di $\operatorname{ad} X$. Quindi $-\kappa(X, \theta X) = \operatorname{tr}(\operatorname{ad} X\,(\operatorname{ad} X)^T)$ è la somma dei quadrati degli elementi di $\operatorname{ad} X$ in una base ortonormale. È positiva a meno che $X$ non stia nel centro, che è $0$. Quindi $\kappa$ non è degenere, $\mathfrak{g}$ è semisemplice (@thm:kill-cartan-semisimple) e $\kappa_\theta$ è definita positiva.
:::

::: example ex:ncss-involutions (Due involuzioni)
1. In $\mathfrak{sl}(2, \mathbb{R})$ scrivi $X = \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix}$. Per la @prop:kill-sl-n
$$ \kappa(X, X) = 4\operatorname{tr}(X^2) = 8(x^2 + y^2 - z^2) . $$ {#eq:ncss-kappa-sl2}
Qui $\mathfrak{k}$ è l'asse $z$ e $\mathfrak{p}$ è il piano $z = 0$ (@fig:ncss-involuzione). Qualsiasi altra retta interna al cono $\kappa = 0$, con il suo piano ortogonale rispetto a $\kappa$, corrisponde a un'involuzione di Cartan diversa.
2. L'algebra complessa $\mathfrak{sl}(n, \mathbb{C})$ è anche un'algebra reale. Lì $\mathfrak{k} = \mathfrak{su}(n)$, e $\mathfrak{p} = i\,\mathfrak{su}(n)$ è lo spazio delle matrici hermitiane di traccia $0$.
:::

::: figure fig:ncss-involuzione {fig=g12-ncss-involuzione width=0.62}
L'algebra $\mathfrak{sl}(2, \mathbb{R})$ nelle coordinate dell'@eq:ncss-kappa-sl2, con il cono $\kappa(X, X) = 0$. La retta $\mathfrak{k}$ sta dentro il cono, dove $\kappa < 0$. Il piano $\mathfrak{p}$ lo incontra solo in $0$.
:::

## Esistenza {#sec:ncss-existence}

La complessificazione di $\mathfrak{g}$ ha una [[compact-real-form|forma reale compatta]] (@thm:ccls-compact-form). Ruotiamo questa forma finché si adatta a $\mathfrak{g}$.

::: theorem thm:ncss-exists (Esistono involuzioni di Cartan) {lean="none: the proof needs the compact real form of a complex Lie algebra, which this library has not stated yet"}
Ogni algebra di Lie reale semisemplice $\mathfrak{g} \ne 0$ ha un'involuzione di Cartan.
:::

*Traccia:* $\mathfrak{g}$ e la forma compatta danno due coniugazioni $\sigma$ e $\tau$ di $\mathfrak{g}_{\mathbb{C}}$. Se commutano, $\tau$ conserva $\mathfrak{g}$ ed è l'involuzione cercata. In caso contrario, il loro prodotto $N = \sigma\tau$ non è la propria inversa. È autoaggiunto, e una radice di $N^2$ corregge $\tau$.

::: proof
*Le due coniugazioni.* Sia $\mathfrak{l} = \mathfrak{g}_{\mathbb{C}}$. La sua forma di Killing è l'estensione bilineare complessa di $\kappa$, e indichiamo ancora con $\kappa$ questa forma. Non è degenere, quindi $\mathfrak{l}$ è semisemplice. Sia $\sigma(X + iY) = X - iY$ per $X, Y \in \mathfrak{g}$. Per il @thm:ccls-compact-form esiste una sottoalgebra reale $\mathfrak{u}$ con $\mathfrak{l} = \mathfrak{u} \oplus i\mathfrak{u}$ su cui $\kappa$ è definita negativa. Sia $\tau(U + iV) = U - iV$ per $U, V \in \mathfrak{u}$. Tutte e due le applicazioni sono antilineari, conservano le parentesi di Lie e hanno quadrato uguale a $1$. Se $\omega$ è una delle due, allora $\operatorname{ad}\omega x = \omega\operatorname{ad} x\,\omega$, quindi $\kappa(\omega x, \omega y) = \overline{\kappa(x, y)}$. La forma $\langle x, y \rangle = -\kappa(x, \tau y)$ è hermitiana, e $\langle U + iV, U + iV \rangle = -\kappa(U, U) - \kappa(V, V)$. Quindi è definita positiva.

*L'operatore $N$.* L'applicazione $N = \sigma\tau$ è un automorfismo lineare complesso di $\mathfrak{l}$, e $N^{-1} = \tau\sigma$. È autoaggiunto: $\langle Nx, y \rangle = -\kappa(Nx, \tau y) = -\kappa(x, \tau\sigma\tau y) = \langle x, Ny \rangle$. Esiste quindi una base $x_1, \dots, x_m$ di $\mathfrak{l}$ con $Nx_i = \lambda_ix_i$ e $\lambda_i \ne 0$ reali. Per $t \in \mathbb{R}$ sia $P^t$ l'applicazione lineare definita da $P^tx_i = |\lambda_i|^{2t}x_i$. Allora $P^sP^t = P^{s + t}$, $P^1 = N^2$ e $P^t$ commuta con $N$.

*$P^t$ è un automorfismo.* Sia $[x_i, x_j] = \sum_k c_{ijk}x_k$. Applica $N$: se $c_{ijk} \ne 0$, allora $\lambda_i\lambda_j = \lambda_k$. Quindi $|\lambda_i|^{2t}|\lambda_j|^{2t} = |\lambda_k|^{2t}$, e $P^t[x_i, x_j] = [P^tx_i, P^tx_j]$.

*Coniugazione con $\sigma$ e $\tau$.* Si ha $\tau N\tau = \tau\sigma = N^{-1}$ e $\sigma N\sigma = \tau\sigma = N^{-1}$. Quindi $\tau$ e $\sigma$ mandano l'autospazio di $N^2$ relativo al valore $\mu > 0$ in quello relativo a $\mu^{-1}$. Quindi $\tau P^t\tau = P^{-t}$ e $\sigma P^t\sigma = P^{-t}$.

*La coniugazione corretta.* Sia $\tau' = P^{1/4}\tau P^{-1/4}$. Questa è la coniugazione per la forma reale compatta $P^{1/4}\mathfrak{u}$. Poiché $\tau P^{-1/4} = P^{1/4}\tau$, si ha $\tau' = P^{1/2}\tau$. Quindi $\sigma\tau' = \sigma P^{1/2}\tau = P^{-1/2}N$ e $\tau'\sigma = P^{1/2}\tau\sigma = P^{1/2}N^{-1}$. Le due composizioni sono uguali, perché $N^2 = P$. Quindi $\tau'$ commuta con $\sigma$ e lascia invariante $\mathfrak{g} = \{x : \sigma x = x\}$. Sia $\theta$ la restrizione di $\tau'$ a $\mathfrak{g}$, un automorfismo con $\theta^2 = 1$. Per $X \ne 0$ in $\mathfrak{g}$ sia $y = P^{-1/4}X$. Allora $-\kappa(X, \theta X) = -\kappa(P^{1/4}y, P^{1/4}\tau y) = \langle y, y \rangle > 0$.
:::

## Unicità {#sec:ncss-uniqueness}

Lo stesso trucco, ora all'interno di $\mathfrak{g}$, confronta due involuzioni di Cartan.

::: theorem thm:ncss-conjugate (Le involuzioni di Cartan sono coniugate) {lean="none: the proof is long and is left to a later pass"}
Siano $\theta$ e $\theta'$ involuzioni di Cartan di $\mathfrak{g}$. Esiste un $X \in \mathfrak{g}$ tale che $\theta' = \varphi\theta\varphi^{-1}$ con $\varphi = e^{\operatorname{ad} X}$.
:::

::: proof
*L'operatore.* Sia $N = \theta'\theta$, quindi $N^{-1} = \theta\theta'$. Come sopra, $\kappa_\theta(NY, Z) = -\kappa(Y, \theta\theta'\theta Z) = \kappa_\theta(Y, NZ)$. Quindi $N$ ha una base di autovettori in $\mathfrak{g}$, e come sopra ottieni automorfismi $P^t$ di $\mathfrak{g}$ con $P^1 = N^2$. La derivata $D$ di $P^t$ in $t = 0$ è una derivazione di Lie, quindi $D = \operatorname{ad} Z$ con $Z \in \mathfrak{g}$ (@thm:kill-derivations-inner), e $P^t = e^{t\operatorname{ad} Z}$. Sia $X = \frac14Z$ e $\varphi = P^{1/4} = e^{\operatorname{ad} X}$.

*Involuzioni che commutano.* Tutte e due le involuzioni $\theta$ e $\theta'$ coniugano $N$ in $N^{-1}$, e quindi $P^t$ in $P^{-t}$. Quindi $\theta'' = \varphi\theta\varphi^{-1} = P^{1/2}\theta$. Ora $\theta'\theta'' = P^{-1/2}N$ e $\theta''\theta' = P^{1/2}N^{-1}$ sono uguali. Quindi $\theta''$ e $\theta'$ commutano, e tutte e due sono involuzioni di Cartan.

*Sono uguali.* Altrimenti esisterebbe un vettore $Y \ne 0$ su cui una delle due vale $1$ e l'altra vale $-1$. La prima dice che $\kappa(Y, Y) < 0$, e la seconda dice che $\kappa(Y, Y) > 0$. Questa è una contraddizione, quindi $\theta' = \theta''$.
:::

Quindi i numeri $\dim\mathfrak{k}$ e $\dim\mathfrak{p}$ dipendono solo da $\mathfrak{g}$ e, per il @lem:ncss-brackets, sono la segnatura di $\kappa$.

::: corollary cor:ncss-compact-forms (Le forme reali compatte sono coniugate) {lean="none: the proof needs the conjugacy of Cartan involutions, which this library has not stated yet"}
Siano $\mathfrak{u}_1$ e $\mathfrak{u}_2$ forme reali compatte di un'algebra di Lie complessa semisemplice $\mathfrak{l} \ne 0$. Esiste un $x \in \mathfrak{l}$ tale che $e^{\operatorname{ad} x}\mathfrak{u}_1 = \mathfrak{u}_2$.
:::

::: proof
Sia $\mathfrak{l}_{\mathbb{R}}$ l'algebra $\mathfrak{l}$ vista come algebra di Lie reale. La traccia di un'applicazione lineare complessa vista su $\mathbb{R}$ è il doppio della parte reale della sua traccia su $\mathbb{C}$. Quindi la forma di Killing di $\mathfrak{l}_{\mathbb{R}}$ è $2\operatorname{Re}\kappa$. Non è degenere. L'algebra $\mathfrak{u}_j$ è compatta con centro $0$, quindi lì $\kappa$ è definita negativa (@thm:lhaa-compact-algebra). Sia $\tau_j$ la coniugazione di $\mathfrak{l}$ associata a $\mathfrak{u}_j$. È un automorfismo di $\mathfrak{l}_{\mathbb{R}}$ con $\tau_j^2 = 1$, e $-2\operatorname{Re}\kappa(x, \tau_jx) > 0$ per $x \ne 0$, come nella dimostrazione del @thm:ncss-exists. Quindi $\tau_1$ e $\tau_2$ sono involuzioni di Cartan di $\mathfrak{l}_{\mathbb{R}}$. Per il @thm:ncss-conjugate $\tau_2 = \varphi\tau_1\varphi^{-1}$ con $\varphi = e^{\operatorname{ad} x}$, e $\mathfrak{u}_2$, l'insieme dei punti fissi di $\tau_2$, è $\varphi\mathfrak{u}_1$.
:::

::: check chk:ncss-involuzione
1. Trova $\mathfrak{k}$ e $\mathfrak{p}$ per $\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$.
2. Dimostra che $X \mapsto DXD$ con $D = \operatorname{diag}(1, -1)$ è un'involuzione di $\mathfrak{sl}(2, \mathbb{R})$ ma non un'involuzione di Cartan.
:::
