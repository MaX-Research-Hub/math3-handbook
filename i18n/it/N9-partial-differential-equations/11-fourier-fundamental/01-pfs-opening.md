---
title: Dai prodotti alle equazioni
source: content/N9-partial-differential-equations/11-fourier-fundamental/01-pfs-opening.md
source_hash: "6e22149b"
translator: agent
reviewed_by: ""
---

## La divisione

Sia $P(z) = \sum_{|\alpha| \le m} a_\alpha z^\alpha$ un polinomio in $z \in \mathbb{C}^n$ a coefficienti complessi, e sia $P(\partial) = \sum_{|\alpha| \le m} a_\alpha \partial^\alpha$ l'operatore con questi coefficienti. Un'onda $e^{2\pi i x \cdot \xi}$ è un'autofunzione di ogni derivata, e $P(\partial) e^{2\pi i x \cdot \xi} = P(2\pi i \xi) \, e^{2\pi i x \cdot \xi}$. Per la @prop:tdis-rules la trasformata cambia l'operatore in un prodotto:
$$ \widehat{P(\partial) u}(\xi) = P(2\pi i \xi) \, \hat u(\xi) \qquad \text{per } u \in \mathcal{S}'(\mathbb{R}^n) . $$ {#eq:pfs-symbol}
La funzione $P(2\pi i \xi)$ si chiama *simbolo* di $P(\partial)$. Così $P(\partial)u = f$ diventa la divisione $\hat u = \hat f / P(2\pi i \xi)$. Due cose possono andare storte.

Primo: il simbolo può avere zeri reali. Per il laplaciano è $-4\pi^2|\xi|^2$, con un solo zero. Per l'operatore delle onde $\partial_t^2 - \Delta$ e le variabili duali $(\xi, \tau)$ è $4\pi^2(|\xi|^2 - \tau^2)$, che si annulla su un cono. Vicino a uno zero il reciproco può non essere integrabile.

Secondo: la soluzione può crescere. La trasformata di $u$ esiste solo per $u$ temperata. L'equazione $u' - u = 0$ sulla retta ha soluzioni $ce^x$, e per $c \ne 0$ la trasformata non le vede.

Per il calore e le onde trasformiamo solo in $x$ e risolviamo un'equazione ordinaria in $t$. Per l'operatore generale ci allontaniamo dai punti reali, nella @sec:pfs-malgrange.

## Le soluzioni fondamentali e i loro segni

Una [[pde-fundamental-solution|soluzione fondamentale]] di $P(\partial)$ è una distribuzione $E \in \mathcal{D}'(\mathbb{R}^n)$ tale che $P(\partial)E = \delta$ (@def:lcvx-fundamental). Per $f \in C_c^\infty(\mathbb{R}^n)$ la funzione $E * f$ è regolare e risolve $P(\partial)(E * f) = f$ (@prop:lcvx-solve). Se $E$ è temperata, allora $P(2\pi i \xi) \hat E = 1$.

Il segno dipende dall'operatore, e i volumi differiscono per il laplaciano:

| Volume | Operatore | Soluzione fondamentale in $\mathbb{R}^3$ | In $\mathbb{R}^2$ |
| --- | --- | --- | --- |
| N7 | $\Delta$ | $-\frac{1}{4\pi\lvert x\rvert}$ | $\frac{1}{2\pi} \log\lvert x\rvert$ |
| N8 e N9 | $-\Delta$ | $\Phi(x) = \frac{1}{4\pi\lvert x\rvert}$ | $\Phi(x) = -\frac{1}{2\pi} \log\lvert x\rvert$ |

In questo capitolo $\Phi$ appartiene sempre a $-\Delta$, quindi $-\Delta\Phi = \delta$. Per le equazioni di evoluzione prendiamo gli operatori $\partial_t - \Delta$ e $\partial_t^2 - \Delta$, per i quali le soluzioni sono positive.

::: example ex:pfs-oscillator (L'operatore con due zeri)
Sia $P(\partial) = \frac{d^2}{dx^2} + 1$ sulla retta. Il simbolo $1 - 4\pi^2\xi^2$ si annulla in $\xi = \pm\frac{1}{2\pi}$. Ci aiuta un'equazione ordinaria. Sia $H$ l'indicatrice di $(0, \infty)$ e $E = H(x) \sin x$. Allora $E' = H(x) \cos x$, poiché $\sin 0 = 0$, e $E'' = \delta - H(x) \sin x$, poiché $\cos 0 = 1$. Quindi $E'' + E = \delta$.

$E$ è il moto di un oscillatore che sta fermo fino a una spinta unitaria al tempo $0$. Non è l'unica soluzione fondamentale. Possiamo aggiungere $a \cos x + b \sin x$, e $\frac12 \sin|x| = E - \frac12 \sin x$ è pari.
:::

## Un lemma sulle funzioni test

L'operatore $P(-\partial) = \sum a_\alpha (-1)^{|\alpha|} \partial^\alpha$ è il trasposto di $P(\partial)$: $\langle P(\partial)u, \varphi \rangle = \langle u, P(-\partial)\varphi \rangle$. Il *supporto* di $u$ è il complementare del più grande aperto su cui $u$ vale $0$.

::: lemma lem:pfs-testing (Una funzione test traslata) {lean="none: Mathlib has distributions but no smoothness of a distribution tested against translates of a test function"}
Sia $F \in \mathcal{D}'(\mathbb{R}^n)$ e $\varphi \in C_c^\infty(\mathbb{R}^n)$, e poni $\psi(y) = \langle F, \varphi(y + \cdot) \rangle$ per $y \in \mathbb{R}^n$.

1. La funzione $\psi$ è regolare, e $P(-\partial)\psi(y) = \langle P(\partial)F, \varphi(y + \cdot) \rangle$. Se $P(\partial)F = \delta$, allora $P(-\partial)\psi = \varphi$.
2. Il supporto di $\psi$ è contenuto nell'insieme chiuso $\{ a - b : a \in \operatorname{supp} \varphi, \ b \in \operatorname{supp} F \}$.
:::

::: proof
*Parte 1.* Sia $\check F$ la distribuzione riflessa, $\langle \check F, \chi \rangle = \langle F, \chi(-\cdot) \rangle$. Allora $\psi(y) = \langle \check F, \varphi(y - \cdot) \rangle = (\check F * \varphi)(y)$. Per la @prop:lcvx-solve questa è regolare, e ogni derivata può essere spostata su $\varphi$. Quindi $P(-\partial)\psi(y) = \langle F, (P(-\partial)\varphi)(y + \cdot) \rangle$, che è $\langle P(\partial)F, \varphi(y + \cdot) \rangle$. Per $P(\partial)F = \delta$ ottieni $\varphi(y)$.

*Parte 2.* Il supporto di $\varphi(y + \cdot)$ è $\operatorname{supp} \varphi - y$. Se non incontra $\operatorname{supp} F$, allora $\psi(y) = 0$. Se lo incontra, allora $y = a - b$ con $a \in \operatorname{supp} \varphi$ e $b \in \operatorname{supp} F$. L'insieme di queste differenze è chiuso, perché $\operatorname{supp} \varphi$ è compatto: da $a_j - b_j \to y$ e $a_j \to a$ per una sottosuccessione segue $b_j \to a - y \in \operatorname{supp} F$.
:::

::: check chk:pfs-opening
1. Per quali valori reali di $q$ il simbolo di $-\Delta + q$ su $\mathbb{R}^n$ non ha zeri reali?
2. Sia $E$ la soluzione fondamentale di $\frac{d^2}{dx^2} + 1$ nell'@ex:pfs-oscillator. Quale $u = E * f$ ottieni per $f = \mathbf{1}_{[0, \pi]}$ con $x > \pi$?
3. $E$ è una soluzione fondamentale di $P(\partial)$. Trova una soluzione fondamentale di $3P(\partial)$ e una di $P(-\partial)$.
:::
