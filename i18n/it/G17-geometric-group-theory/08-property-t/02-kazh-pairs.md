---
title: Coppie di Kazhdan
source: content/G17-geometric-group-theory/08-property-t/02-kazh-pairs.md
source_hash: "b45ed552"
translator: agent
reviewed_by: ""
---

Una *rappresentazione unitaria* di un gruppo $G$ su uno spazio di Hilbert complesso $\mathcal{H}$ è un omomorfismo $\pi$ da $G$ al gruppo degli operatori unitari di $\mathcal{H}$. Quindi $\|\pi(g)v\| = \|v\|$, e l'aggiunto di $\pi(g)$ è $\pi(g^{-1})$. Lo spazio può avere dimensione qualsiasi e può non essere separabile. Un vettore $v$ è *fisso* se $\pi(g)v = v$ per ogni $g \in G$. I vettori fissi formano un sottospazio chiuso $\mathcal{H}^G$. I nostri gruppi sono discreti: non chiediamo la continuità.

::: definition def:kazh-almost-invariant (Vettori quasi invarianti)
Sia $S \subseteq G$ finito e $\varepsilon > 0$. Un vettore $v \neq 0$ è *$(S, \varepsilon)$-invariante* se $\| \pi(s)v - v \| < \varepsilon \|v\|$ per ogni $s \in S$. La rappresentazione $\pi$ ha **vettori quasi invarianti** se ha un vettore $(S, \varepsilon)$-invariante per ogni $S \subseteq G$ finito e ogni $\varepsilon > 0$.
:::

Il vettore può cambiare al variare di $S$ ed $\varepsilon$, come le funzioni $f_n$ della @sec:kazh-opening.

::: definition def:kazh-pair (Coppia di Kazhdan)
Sia $S \subseteq G$ finito e $\varepsilon > 0$. La coppia $(S, \varepsilon)$ è una **coppia di Kazhdan** di $G$ se ogni rappresentazione unitaria di $G$ che ha un vettore $(S, \varepsilon)$-invariante ha un vettore fisso $\neq 0$.
:::

In altre parole: se $\pi$ non ha vettori fissi tranne $0$, allora per ogni $v$ qualche $s \in S$ sposta $v$ di almeno $\varepsilon\|v\|$. Anche con un $S$ più grande o un $\varepsilon$ più piccolo otteniamo una coppia di Kazhdan.

::: definition def:kazh-property-t (Proprietà (T))
Un gruppo ha la **proprietà (T) di Kazhdan** se ha una coppia di Kazhdan.
:::

Non chiediamo che $S$ generi $G$. Questo seguirà.

::: example ex:kazh-cyclic (Un gruppo ciclico di ordine $5$)
$1 \in \mathbb{Z}/5$ agisca su $\mathbb{C}$ come moltiplicazione per $\zeta = e^{2\pi i/5}$. Sposta ogni vettore unitario di $|\zeta - 1| = 2 \sin\frac\pi5 = 1.1756$ (@fig:kazh-pair). Una rappresentazione arbitraria $\pi$ di $\mathbb{Z}/5$ è una somma ortogonale di autospazi dell'operatore $\pi(1)$, relativi agli autovalori $\zeta^j$. Se nessun vettore $\neq 0$ è fisso, allora l'autovalore $1$ non compare, e $\|\pi(1)v - v\|^2 = \sum_j |\zeta^j - 1|^2 \|v_j\|^2$ per le componenti $v_j$ di $v$. Quindi $(\{ 1 \}, 2\sin\frac\pi5)$ è una coppia di Kazhdan, e nessun numero più grande è possibile per questo insieme.

Per $\mathbb{Z}/m$ lo stesso generatore dà $2 \sin\frac{\pi}{m}$, e questo tende a $0$ al crescere di $m$. Per $m \geq 4$ è possibile un numero più grande se usiamo tutti gli elementi del gruppo.
:::

::: figure fig:kazh-pair {fig=g17-kazh-pair width=0.62}
Il vettore $v = 1$ e le sue immagini con $\mathbb{Z}/5$. Il generatore sposta $v$ di $1.1756$, e nessuna immagine $\neq v$ è dentro il disco tratteggiato di questo raggio. Due immagini distano da $v$ più di $\sqrt2$ (circonferenza a puntini).
:::

::: proposition prop:kazh-finite (Gruppi finiti)
Sia $G$ un gruppo finito con $m \geq 2$ elementi. Allora $(G, \varepsilon)$ è una coppia di Kazhdan per $\varepsilon = \sqrt{2m/(m - 1)}$, ma per nessun $\varepsilon$ più grande. In particolare $(G, \sqrt2)$ è una coppia di Kazhdan di ogni gruppo finito.
:::

::: proof
Sia $\pi$ una rappresentazione senza vettori fissi tranne $0$, e sia $\|v\| = 1$. La somma $\sum_g \pi(g)v$ è fissa, quindi è $0$. Quindi
$$ \sum_{g \in G} \| \pi(g)v - v \|^2 = 2m - 2 \operatorname{Re} \Big\langle \sum_{g \in G} \pi(g)v, v \Big\rangle = 2m . $$
Il termine per $g = 1$ è $0$. Quindi uno degli altri $m - 1$ termini è almeno $2m/(m - 1)$.

Per la seconda affermazione, fai agire $G$ sulle funzioni $f \colon G \to \mathbb{C}$ con $\sum_x f(x) = 0$ tramite $(\pi(g)f)(x) = f(g^{-1}x)$. Una funzione fissa è costante, quindi è $0$. Sia $v = \delta_1 - \frac1m$. Allora $\|v\|^2 = 1 - \frac1m$, e $\|\pi(g)v - v\|^2 = \|\delta_g - \delta_1\|^2 = 2$ per ogni $g \neq 1$. Il rapporto è $2m/(m - 1)$ per tutti i $g \neq 1$. Il gruppo banale ha la coppia $(\{ 1 \}, \sqrt2)$, poiché ogni suo vettore è fisso.
:::

## Vicino a un vettore fisso

Una coppia di Kazhdan dice che esiste un vettore fisso, ma non dov'è. Il lemma seguente dice che è vicino al vettore di partenza.

::: lemma lem:kazh-near (Il vettore fisso è vicino)
Sia $(S, \varepsilon)$ una coppia di Kazhdan di $G$, sia $\pi$ una rappresentazione unitaria su $\mathcal{H}$, e sia $P$ la proiezione ortogonale su $\mathcal{H}^G$. Supponi che $\delta \geq 0$ e $\|\pi(s)v - v\| \leq \delta\varepsilon\|v\|$ per ogni $s \in S$. Allora
$$ \| v - Pv \| \leq \delta\|v\| , \qquad \text{e} \qquad \| \pi(g)v - v \| \leq 2\delta\|v\| \quad \text{per ogni } g \in G . $$
In particolare, se $v \neq 0$ e $\delta < 1$, allora $Pv \neq 0$.
:::

::: proof
Il complemento ortogonale di $\mathcal{H}^G$ è invariante: se $w \perp \mathcal{H}^G$ e $u$ è fisso, allora $\langle \pi(g)w, u \rangle = \langle w, \pi(g^{-1})u \rangle = \langle w, u \rangle = 0$. Quindi $\pi$ si restringe a una rappresentazione su questo complemento (@thm:hilb-decomposition), e lì non ha vettori fissi tranne $0$. Sia $w = v - Pv$. Allora $\pi(g)w - w = \pi(g)v - v$, poiché $Pv$ è fisso. Per la proprietà della coppia qualche $s \in S$ soddisfa
$$ \varepsilon\|w\| \leq \|\pi(s)w - w\| = \|\pi(s)v - v\| \leq \delta\varepsilon\|v\| . $$
Questa è la prima disuguaglianza. Per la seconda, $\|\pi(g)v - v\| = \|\pi(g)w - w\| \leq 2\|w\|$.
:::

Quindi se gli elementi di $S$ spostano poco $v$, allora *tutti* gli elementi del gruppo spostano poco $v$. In $\mathbb{Z}$ questo è falso: $1$ sposta $f_n$ di $\sqrt{2/n}$, e $n$ la sposta di $\sqrt2$.

Possiamo enunciare la proprietà (T) anche senza una coppia: ogni rappresentazione di $G$ con vettori quasi invarianti ha un vettore fisso $\neq 0$. Questo segue dall'esistenza di una coppia di Kazhdan. Se non esiste nessuna coppia di Kazhdan, allora per ogni coppia $(S, \frac1n)$ c'è una rappresentazione che la contraddice. La somma ortogonale di tutte queste rappresentazioni ha vettori quasi invarianti e nessun vettore fisso $\neq 0$.

::: check chk:kazh-pairs
1. Per quali $\varepsilon$ la coppia $(\{ 1 \}, \varepsilon)$ è una coppia di Kazhdan del gruppo $\mathbb{Z}/2$? Confronta con la @prop:kazh-finite.
2. Sia $(S, \varepsilon)$ una coppia di Kazhdan di $G$. Dimostra che $\varepsilon \leq 2$ se $G \neq 1$.
3. Una rappresentazione di un gruppo con la coppia di Kazhdan $(S, 1)$ ha un vettore unitario che ogni $s \in S$ sposta al più di $\frac{1}{10}$. Quanto è lunga almeno la proiezione di questo vettore sui vettori fissi?
:::
