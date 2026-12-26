---
title: Soluzioni generalizzate
source: content/N9-partial-differential-equations/02-transport-characteristics/07-pfo-generalized.md
source_hash: "2b1ba470"
translator: agent
reviewed_by: ""
---

La formula $u(x, t) = g(x - bt)$ ha senso per ogni funzione $g$. Per una nube con un bordo netto, $g$ è l'indicatrice di un insieme. Allora $u$ non ha derivate sul bordo, e l'@eq:pfo-constant non può essere verificata lì. Ma l'enunciato fisico è lo stesso di prima: la nube si muove con velocità $b$.

Una via d'uscita è mettere alla prova l'equazione con altre funzioni, invece di derivare $u$. Sia $\psi$ di classe $C^1$ su $\mathbb{R}^n \times [0, \infty)$ con supporto compatto; i suoi valori per $t = 0$ possono essere diversi da $0$. Sia $u$ una soluzione $C^1$ dell'@eq:pfo-constant. Moltiplica l'equazione per $\psi$ e integra per parti in ogni variabile. L'unico termine di bordo viene da $t = 0$:
$$ \int_0^\infty \int_{\mathbb{R}^n} u \, (\psi_t + b \cdot \nabla \psi) \, dx \, dt + \int_{\mathbb{R}^n} g(x) \psi(x, 0) \, dx = 0 . $$ {#eq:pfo-integrated}
Ora tutte le derivate ricadono su $\psi$. L'equazione ha senso quando $u$ e $g$ sono [[locally-integrable-function|localmente integrabili]]. Diciamo che $u$ risolve l'equazione di trasporto in senso integrato, con dato iniziale $g$, se l'@eq:pfo-integrated vale per ogni $\psi$ di questo tipo.

::: proposition prop:pfo-integrated (Valori iniziali irregolari) {lean="none: Mathlib has no weak solutions of the transport equation tested against C1 functions with compact support"}
Sia $b \in \mathbb{R}^n$ e sia $g$ localmente integrabile su $\mathbb{R}^n$. Allora $u(x, t) = g(x - bt)$ risolve l'@eq:pfo-integrated per ogni funzione $C^1$ $\psi$ su $\mathbb{R}^n \times [0, \infty)$ con supporto compatto. Viceversa, se $u$ è localmente integrabile su $\mathbb{R}^n \times [0, \infty)$ e risolve l'@eq:pfo-integrated per tutte queste $\psi$, allora $u(x, t) = g(x - bt)$ per quasi ogni $(x, t)$.
:::

::: proof
Muoviti con il vento: sia $v(y, t) = u(y + bt, t)$ e $\eta(y, t) = \psi(y + bt, t)$. Allora $\eta_t = \psi_t + b \cdot \nabla \psi$ nel punto $(y + bt, t)$. L'applicazione $(y, t) \mapsto (y + bt, t)$ è lineare con determinante $1$, quindi l'@eq:pfo-integrated diventa
$$ \int_0^\infty \int_{\mathbb{R}^n} v(y, t) \, \eta_t(y, t) \, dy \, dt + \int_{\mathbb{R}^n} g(y) \eta(y, 0) \, dy = 0 . $$ {#eq:pfo-moving-frame}
Quando $\psi$ varia tra tutte le funzioni $C^1$ con supporto compatto, lo stesso vale per $\eta$. Poiché $\eta$ è $0$ per $t$ grande, $\int_0^\infty \eta_t \, dt = -\eta(y, 0)$. Per il teorema di Fubini (@thm:fub-fubini)
$$ \int_0^\infty \int_{\mathbb{R}^n} g(y) \eta_t(y, t) \, dy \, dt = -\int_{\mathbb{R}^n} g(y) \eta(y, 0) \, dy . $$
Quindi l'@eq:pfo-moving-frame vale per $v(y, t) = g(y)$. Questa è la prima affermazione.

Viceversa, sia $u$ soluzione dell'@eq:pfo-integrated e sia $w(y, t) = v(y, t) - g(y)$. Le ultime due equazioni danno $\iint w \, \eta_t = 0$ per ogni $\eta$. Sia $\chi$ una funzione $C^1$ con supporto compatto in $\mathbb{R}^n \times (0, \infty)$. La funzione $\eta(y, t) = -\int_t^\infty \chi(y, s) \, ds$ è di classe $C^1$ con supporto compatto in $\mathbb{R}^n \times [0, \infty)$, e $\eta_t = \chi$. Quindi $\iint w\chi = 0$ per ogni $\chi$ di questo tipo.

Questo implica che $w = 0$ quasi ovunque. Sia $K \subset \mathbb{R}^n \times (0, \infty)$ un insieme compatto e sia $K' \subset \mathbb{R}^n \times (0, \infty)$ un insieme compatto che contiene tutti i punti a distanza al più $\delta$ da $K$, per un $\delta > 0$. Poni $w_0 = w$ su $K'$ e $0$ altrove: è una funzione integrabile. Per un mollificatore $(\zeta_\varepsilon)$ con $\varepsilon < \delta$ e un punto $p \in K$, la convoluzione $w_0 * \zeta_\varepsilon(p)$ è $\iint w\chi$ con $\chi(q) = \zeta_\varepsilon(p - q)$, quindi vale $0$. Per la @prop:lsp-mollify, $w_0 * \zeta_\varepsilon \to w_0$ in $L^1$, quindi $w = 0$ quasi ovunque su $K$. Una famiglia numerabile di insiemi $K$ ricopre $\mathbb{R}^n \times (0, \infty)$. Perciò $v(y, t) = g(y)$ quasi ovunque, e questo dà $u(x, t) = g(x - bt)$.
:::

Quindi l'equazione integrata ha una e una sola soluzione per ogni $g$, a meno di un insieme di misura $0$. Per $g$ di classe $C^1$ è la soluzione della @prop:pfo-constant. Per $g$ in $L^p(\mathbb{R}^n)$ con $1 \le p < \infty$ la norma $\lVert u(\cdot, t) \rVert_p$ è costante, e $u(\cdot, t) \to g$ in $L^p$ per $t \to 0$, perché la traslazione è continua in $L^p$ (@prop:lsp-translation).

::: example ex:pfo-jump (Un salto si muove con velocità $b$)
Sia $n = 1$, sia $g = 1$ per $x < 0$ e $g = 0$ per $x > 0$. Per la @prop:pfo-integrated la soluzione è $1$ per $x < bt$ e $0$ per $x > bt$. Potrebbe il salto muoversi con un'altra velocità $s$? Sia $u = 1$ per $x < st$ e $0$ per $x > st$. Per un intervallo $[\alpha, \beta]$ attorno al salto, la quantità in esso, $\int_\alpha^\beta u \, dx = st - \alpha$, cresce alla velocità $s$. Il flusso attraverso l'estremo sinistro apporta $b \cdot 1$ e niente esce dall'estremo destro. Quindi il bilancio richiede $s = b$, e la proposizione dice lo stesso.
:::

I salti nei valori iniziali restano salti della stessa ampiezza, e gli spigoli restano spigoli. L'equazione non regolarizza niente, a differenza dell'equazione del calore del Capitolo 5.

Anche per un'equazione non lineare come $u_t + uu_x = 0$ si può scrivere un'equazione integrata, a partire dalla legge di bilancio $u_t + (\frac12 u^2)_x = 0$. Permette alla soluzione di proseguire dopo il tempo $T$ del @thm:pfo-breaking, con un salto. Ma allora l'unicità non vale, e serve una condizione aggiuntiva per selezionare una soluzione. Il Capitolo 10 tratta questo problema.

::: check chk:pfo-generalized
1. Sia $g(x) = |x|$ su $\mathbb{R}$. Su quale insieme $u(x, t) = g(x - bt)$ soddisfa l'@eq:pfo-constant nel senso classico?
2. Calcola il primo membro dell'@eq:pfo-integrated per $n = 1$, $b = 0$, $u = 1$ e $g = 0$. Quale $\psi$ mostra che $u$ non è una soluzione con questo $g$?
3. Sia $g_k \to g$ uniformemente, con $g_k \in C^1(\mathbb{R}^n)$. Dimostra che le soluzioni con valori iniziali $g_k$ convergono uniformemente a $g(x - bt)$.
:::
