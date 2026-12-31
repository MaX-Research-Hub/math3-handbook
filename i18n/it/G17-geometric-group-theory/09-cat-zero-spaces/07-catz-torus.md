---
title: Il teorema del toro piatto
source: content/G17-geometric-group-theory/09-cat-zero-spaces/07-catz-torus.md
source_hash: "ac4bf688"
translator: agent
reviewed_by: ""
---

Un'isometria con un asse determina una retta. Dimostriamo che $n$ isometrie che commutano determinano uno spazio piatto di dimensione $n$ (@fig:catz-torus). In questa sezione $A$ è un gruppo isomorfo a $\mathbb{Z}^n$ con $n \geq 1$.

Ci serve solo una forma debole della seconda proprietà della @def:qiso-geometric-action. Un'azione su $X$ è *propria* se per ogni $x \in X$ esiste una palla $B = B(x, r)$ con $r > 0$ tale che $gB \cap B \neq \emptyset$ solo per un numero finito di $g$. Un'azione geometrica è propria in questo senso, e lo è anche la sua restrizione a un sottogruppo.

::: theorem thm:catz-flat-torus (Il teorema del toro piatto)
$A \cong \mathbb{Z}^n$ agisca propriamente con isometrie semisemplici su uno spazio CAT(0) completo $X$, e sia $M = \bigcap_{a \in A} \operatorname{Min}(a)$.

1. $M$ non è vuoto ed è isometrico a $Y \times E^n$ con uno spazio CAT(0) completo $Y$.
2. Ogni $a \in A$ agisce su $M$ come $a(y, w) = (y, w + \tau(a))$, dove $\tau \colon A \to \mathbb{R}^n$ è un omomorfismo iniettivo.
3. L'immagine $\tau(A)$ è un *reticolo*, cioè $\tau(A) = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$ per una base $v_1, \dots, v_n$ di $\mathbb{R}^n$. Quindi il quoziente di ogni $\{y\} \times E^n$ per $A$ è un toro di dimensione $n$.
:::

::: figure fig:catz-torus {fig=g17-catz-torus width=1.0}
(a) Una parte dell'albero $T$ del gruppo libero su $a, b$, con gli assi di $a$ e di $b$. (b) Una parte di $T \times \mathbb{R}$. I piani sui due assi si incontrano nella retta sul vertice $1$. (c) Sul piano sull'asse di $a$ il gruppo $\langle a \rangle \times \mathbb{Z}$ agisce come il reticolo $\mathbb{Z}^2$.
:::

::: proof
Siano $a_1, \dots, a_n$ una base di $A$. Costruiamo gli insiemi $M_0 = X \supseteq M_1 \supseteq \dots \supseteq M_n$, un generatore alla volta.

*Affermazione.* L'insieme $M_k = \operatorname{Min}(a_1) \cap \dots \cap \operatorname{Min}(a_k)$ non è vuoto, è chiuso e convesso, e $aM_k = M_k$ per ogni $a \in A$. Esiste uno spazio CAT(0) completo $Y_k$, un numero $m \leq k$ e un'isometria $M_k \cong Y_k \times E^m$ tale che ogni $a \in A$ agisce come
$$ a(y, w) = (a'(y), w + \tau(a)) , $$ {#eq:catz-split}
con un'isometria $a'$ di $Y_k$ e $\tau(a) \in \mathbb{R}^m$. Per $a = a_1, \dots, a_k$ si ha $a' = \mathrm{id}$.

Per $k = 0$ prendi $Y_0 = X$ e $m = 0$. Supponi che l'affermazione valga per $k < n$ e sia $b = a_{k+1}$. Per il @lem:catz-invariant $b$ è semisemplice su $M_k$, con la stessa lunghezza di traslazione. Per l'@eq:catz-split
$$ d((y, w), b(y, w))^2 = d(y, b'(y))^2 + |\tau(b)|^2 . $$
Quindi $b'$ è un'isometria semisemplice di $Y_k$, e $M_{k+1} = \operatorname{Min}(b) \cap M_k = \operatorname{Min}(b') \times E^m$. Le isometrie $a'$ commutano tra loro, poiché $A$ è abeliano. Quindi mandano $\operatorname{Min}(b')$ in sé.

Se $b'$ ha un punto fisso, sia $Y_{k+1} = \operatorname{Min}(b')$ e $m$ resta uguale. Su questo insieme $b'$ è l'identità. Se $b'$ è iperbolica, allora il @cor:catz-min dà $\operatorname{Min}(b') = Y_{k+1} \times \mathbb{R}$. Lì ogni $a'$ agisce come un'isometria di $Y_{k+1}$ e una traslazione di $\mathbb{R}$, e $b'$ è solo una traslazione di $\mathbb{R}$. Quindi $M_{k+1} = Y_{k+1} \times E^{m+1}$ e l'@eq:catz-split vale di nuovo. In tutti e due i casi $a_1, \dots, a_k$ fissano ancora ogni punto di $Y_{k+1}$. Questo dimostra l'affermazione.

*Il reticolo.* Ora $M_n \cong Y \times E^m$ con $m \leq n$, e $a(y, w) = (y, w + \tau(a))$ per ogni $a \in A$, con un omomorfismo $\tau \colon A \to \mathbb{R}^m$. Prendi un punto $x = (y, 0)$ e un numero $r$ per questo punto come nella definizione di azione propria. Se $|\tau(a)| \leq r$, allora $ax \in aB \cap B$. Quindi solo un numero finito di $a \in A$ soddisfa $|\tau(a)| \leq r$. In particolare il nucleo di $\tau$ è finito. Poiché $A$ non ha torsione, $\tau$ è iniettivo. Una palla di raggio $\frac r2$ contiene solo un numero finito di vettori di $L = \tau(A)$, poiché le differenze di due di essi hanno lunghezza al più $r$. Quindi ogni insieme limitato contiene solo un numero finito di vettori di $L$.

Siano $v_1, \dots, v_k \in L$ linearmente indipendenti con $k$ il più grande possibile, e sia $L' = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$. Ogni classe di $L$ modulo $L'$ contiene un vettore $\sum t_i v_i$ con $0 \leq t_i < 1$, quindi $L/L'$ è finito. Quindi $L \cong \mathbb{Z}^n$ e $L' \cong \mathbb{Z}^k$ hanno lo stesso rango (@thm:fab-structure), e $n = k \leq m \leq n$. Quindi $m = n$, e $L$ genera $\mathbb{R}^n$. Una base del gruppo $L$ è allora una base di $\mathbb{R}^n$.

*L'insieme $M$.* Vale $M \subseteq M_n$. Viceversa ogni $a \neq 1$ sposta i punti di $M_n$ lungo rette di $|\tau(a)| > 0$. Per la parte 2 della @prop:catz-axis $M_n \subseteq \operatorname{Min}(a)$. Quindi $M_n = M$.
:::

Questo è il **teorema del toro piatto**. Gromoll e Wolf, e in modo indipendente Lawson e Yau, lo hanno dimostrato per varietà con $K \leq 0$. Due delle ipotesi sono necessarie:

- *Semisemplice.* $\mathbb{Z}$ agisce propriamente su $\mathbb{H}^2$ con $z \mapsto z + n$, ma non conserva nessuna retta.
- *Propria.* $\mathbb{Z}^2$ agisce su $E^1$ con $x \mapsto x + k + l\sqrt2$. Ogni elemento è semisemplice, ma $E^1$ non contiene un piano.

La dimostrazione usa la completezza di $X$ per le proiezioni sugli insiemi $M_k$.

::: corollary cor:catz-flat-planes (Spazi piatti in un'azione geometrica)
Sia un gruppo $G$ che agisce geometricamente su uno spazio CAT(0) $X$. Se $G$ ha un sottogruppo $A \cong \mathbb{Z}^n$, allora $X$ contiene un sottoinsieme isometrico a $E^n$ sul quale $A$ agisce con un quoziente compatto.
:::

::: proof
Lo spazio $X$ è completo per il @lem:catz-proper, ogni $a \in A$ è semisemplice per la @prop:catz-geometric, e l'azione di $A$ è propria. Applica il @thm:catz-flat-torus.
:::

::: example ex:catz-screw (Un moto elicoidale)
Sia $G \cong \mathbb{Z}^2 \rtimes \mathbb{Z}$ il gruppo dei moti di $E^3$ generato dalle traslazioni $a$ e $b$ di $1$ lungo l'asse $x$ e l'asse $y$ e da $t(x, y, z) = (-y, x, z + 1)$. Agisce geometricamente, ma non come un reticolo: $\operatorname{Min}(t)$ è solo l'asse $z$. La potenza $t^4$ è una traslazione, e il sottogruppo $\langle a, b, t^4 \rangle \cong \mathbb{Z}^3$ di indice $4$ agisce su $E^3$ come un reticolo.
:::

::: example ex:catz-tree-line (Gruppo libero per $\mathbb{Z}$)
Sia $F$ libero su $a, b$ e $T$ l'albero del suo grafo di Cayley. $F \times \mathbb{Z}$ agisce geometricamente su $T \times \mathbb{R}$. Per $w \in F$ con $w \neq 1$ il gruppo $\langle w \rangle \times \mathbb{Z}$ conserva il piano $c_w \times \mathbb{R}$, dove $c_w$ è l'asse di $w$. Il quoziente è un toro, che nasce da un rettangolo con i lati $\ell(w)$ e $1$. I piani per $a$ e $b$ si incontrano in una retta (@fig:catz-torus).
:::

::: check chk:catz-torus
1. In che punto la dimostrazione usa che $A$ non ha torsione?
2. Perché $\pi_1(M_g)$ con $g \geq 2$ non ha un sottogruppo isomorfo a $\mathbb{Z}^2$?
3. $\mathbb{Z}^n$ agisce propriamente con isometrie semisemplici su $E^m$. Che cosa sai di $n$ e $m$?
:::
