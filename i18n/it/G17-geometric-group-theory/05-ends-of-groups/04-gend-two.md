---
title: "Due estremità"
source: content/G17-geometric-group-theory/05-ends-of-groups/04-gend-two.md
source_hash: "73f284df"
translator: agent
reviewed_by: ""
---

Un gruppo con due estremità contiene $\mathbb{Z}$ con indice finito. Per dimostrarlo spingiamo una metà del grafo di Cayley dentro l'altra (@fig:gend-two).

::: figure fig:gend-two {fig=g17-gend-two width=0.95}
Un grafo di Cayley che si estende a lungo in due direzioni. L'insieme $A$ è la parte a destra dell'insieme finito $K$. L'elemento $g$ sposta $K$ dentro $A$, quindi $gA$ è un sottoinsieme proprio di $A$. La parte $F = A \setminus gA$ è finita, e i suoi traslati $g^nF$ tassellano il gruppo.
:::

::: theorem thm:gend-two (Gruppi con due estremità)
Sia $G$ un gruppo finitamente generato. Sono equivalenti:

1. $G$ ha due estremità.
2. $G$ ha un sottogruppo ciclico infinito di indice finito.
3. $G$ ha un sottogruppo normale finito $N$ tale che $G/N$ sia isomorfo a $\mathbb{Z}$ o a $\mathbb{Z}/2 * \mathbb{Z}/2$.
:::

::: proof
*Dalla 2 alla 1.* Per la @prop:qiso-first il gruppo $G$ è quasi-isometrico a $\mathbb{Z}$, che ha due estremità. Usa il @thm:gend-invariant.

*Dalla 3 alla 1.* Il gruppo $G$ è quasi-isometrico a $G/N$. Se $c$ e $c'$ generano i due fattori di $\mathbb{Z}/2 * \mathbb{Z}/2$, allora ogni elemento è della forma $(cc')^n$ oppure $(cc')^nc$ con $n \in \mathbb{Z}$. Quindi $\langle cc' \rangle$ è ciclico infinito di indice $2$, e $G/N$ ha la proprietà 2 in tutti e due i casi.

*Preparazione per la 1.* Sia $X$ un grafo di Cayley di $G$ con le due estremità $\varepsilon^+$ ed $\varepsilon^-$. Scrivi $A^* = G \setminus A$ per un insieme $A \subseteq G$, e $A \sim B$ se $A$ e $B$ differiscono per un numero finito di elementi. Consideriamo gli insiemi $A$ con un numero finito di lati tra $A$ e $A^*$. Per un insieme così e un'estremità $\varepsilon$ prendiamo un $K$ finito che contenga tutti gli estremi di questi lati. Allora $\varepsilon(K)$ sta in $A$ oppure in $A^*$, e diciamo che $\varepsilon$ sta in $A$ oppure in $A^*$. Un $K$ più grande dà la stessa risposta. Supponi che $A$ e $B$ siano due insiemi di questo tipo che contengono le stesse estremità. Scegli un $K$ finito che funzioni per tutti e due, e sia $\varepsilon^+(K) \neq \varepsilon^-(K)$. Allora $X \setminus K$ ha due componenti infinite e un numero finito di componenti finite, e quelle infinite sono disgiunte dalla differenza simmetrica di $A$ e $B$. Quindi $A \sim B$.

Ora scegli un insieme finito e connesso $K$ con $1 \in K$ e $\varepsilon^+(K) \neq \varepsilon^-(K)$, e poni $A = \varepsilon^+(K)$. Ogni lato che esce da $A$ ha un estremo in $K$, quindi questi lati sono in numero finito. Gli elementi $h$ con $h\varepsilon^+ = \varepsilon^+$ formano un sottogruppo $H$ di indice $1$ o $2$. Per $h \in H$ gli insiemi $hA$ e $A$ contengono la stessa estremità $\varepsilon^+$, quindi $hA \sim A$.

*Dalla 1 alla 2.* Troviamo prima un $g \in H$ con $gA \subsetneq A$. L'insieme $A \cap H$ è infinito. Questo è chiaro per $H = G$. Altrimenti scegli $x \in G \setminus H$. Gli infiniti $y \in A$ a distanza maggiore di $|x|$ da $K$ stanno in $H$, oppure ci sta $yx^{-1}$. Poiché $d(y, yx^{-1}) = |x|$, un cammino minimo da $y$ a $yx^{-1}$ evita $K$, e quindi $yx^{-1} \in A$. Quindi per il @lem:gend-translates esiste $g \in A \cap H$ con $gK \subseteq A$. Allora $gA$ è la componente di $X \setminus gK$ che appartiene a $g\varepsilon^+ = \varepsilon^+$. L'insieme $K \cup \varepsilon^-(K)$ è connesso e disgiunto da $gK$, quindi sta nella componente che appartiene a $\varepsilon^-$. Quindi $gA$ è disgiunto da $K$. L'insieme $gA \cup gK$ è connesso, disgiunto da $K$ e contiene $gK \subseteq A$. Quindi sta in $A$, e $gA \subsetneq A$.

L'insieme $F = A \setminus gA$ è finito e non vuoto. Vale $\cdots \subsetneq g^2A \subsetneq gA \subsetneq A \subsetneq g^{-1}A \subsetneq \cdots$, quindi $g$ ha ordine infinito. Affermiamo che $\bigcap_{n \geq 0} g^nA$ è vuoto. Sia $x$ in tutti i $g^nA$ con $n \geq 0$, e sia $y \in A^*$. Un cammino da $x$ a $y$ contiene per ogni $n \geq 0$ un lato che esce da $g^nA$. Quindi un lato $e$ del cammino esce da $g^nA$ per infiniti valori di $n$, e allora $g^{-n}e$ esce da $A$. I lati di questo tipo sono in numero finito, quindi $g^{-n}e = g^{-m}e$ per infiniti $n$ e un $m$ fissato. Ma un elemento che fissa un lato permuta i suoi due estremi, e $G$ agisce liberamente sui vertici. Quindi al più due elementi fissano $e$, una contraddizione. Allo stesso modo, un cammino da un punto fuori da tutti i $g^{-n}A$ a un punto di $A$ mostra che $\bigcup_{n \geq 0} g^{-n}A = G$. Quindi per ogni $x \in G$ esiste un $n \in \mathbb{Z}$ massimo con $x \in g^nA$, e allora $x \in g^nF$. Quindi
$$ G = \bigcup_{n \in \mathbb{Z}} g^nF . $$ {#eq:gend-tiles}
$G$ è l'unione delle classi laterali $\langle g \rangle f$ con $f \in F$, e $\langle g \rangle$ ha indice finito.

*Dalla 1 alla 3.* Per insiemi $P \sim Q$ poni $[P : Q] = |P \setminus Q| - |Q \setminus P|$. Se $P \sim Q \sim R$, allora
$$ [P : Q] + [Q : R] = [P : R] , \qquad [Q : P] = -[P : Q] , \qquad [P^* : Q^*] = -[P : Q] , $$ {#eq:gend-index}
come vedi dal contributo di ogni punto. Inoltre $[hP : hQ] = [P : Q]$ per $h \in G$. Per $h \in H$ poni $\varphi(h) = [A : hA]$. Allora $\varphi(hh') = [A : hA] + [hA : hh'A] = \varphi(h) + \varphi(h')$, quindi $\varphi \colon H \to \mathbb{Z}$ è un omomorfismo, e $\varphi(g) = |F| > 0$. Sia $N$ il suo nucleo. Allora $H/N \cong \mathbb{Z}$. Nessuna potenza $g^n$ con $n \neq 0$ sta in $N$, quindi elementi diversi di $N$ stanno in classi laterali diverse di $\langle g \rangle$. Le classi laterali sono in numero finito, quindi $N$ è finito. Un elemento di ordine finito di $H$ sta in $N$, poiché $\mathbb{Z}$ non ha elementi di ordine finito tranne $0$. Quindi $N$ è l'insieme di tutti gli elementi di ordine finito di $H$. Il sottogruppo $H$ è normale in $G$, quindi $N$ è normale in $G$. Per $G = H$ abbiamo finito.

Sia $G \neq H$ e $x \in G \setminus H$. Allora $x$ scambia le due estremità, quindi $xA \sim A^*$. Sia $h \in H$, $P = xA$ e $k = xhx^{-1} \in H$. Vale $kP = xhA$, quindi $[P : kP] = \varphi(h)$. Per l'@eq:gend-index e $P \sim A^*$ otteniamo
$$ [P : kP] = [P : A^*] + [A^* : kA^*] + [kA^* : kP] = [A^* : kA^*] = -\varphi(k) . $$
Quindi $\varphi(xhx^{-1}) = -\varphi(h)$. Sia $\bar x$ l'immagine di $x$ in $G/N$, e sia $t$ un generatore di $H/N \cong \mathbb{Z}$. Allora $\bar x t \bar x^{-1} = t^{-1}$. L'elemento $\bar x^2$ sta in $H/N$, quindi è una potenza $t^m$. Commuta con $\bar x$, quindi $t^m = \bar x t^m \bar x^{-1} = t^{-m}$ e $m = 0$. Quindi $\bar x^2 = 1$, e $(t\bar x)^2 = t (\bar x t \bar x^{-1}) \bar x^2 = 1$. Esiste quindi un omomorfismo da $\mathbb{Z}/2 * \mathbb{Z}/2$ a $G/N$ con $c \mapsto t\bar x$ e $c' \mapsto \bar x$. Manda $(cc')^n$ in $t^n$ e $(cc')^nc$ in $t^{n+1} \bar x$. Questi elementi sono distinti e sono tutti gli elementi di $G/N$, quindi è un isomorfismo.
:::

La dimostrazione mostra come distinguere i due casi: $G/N \cong \mathbb{Z}$ esattamente quando $G$ fissa tutte e due le estremità.

::: example ex:gend-two (Tre gruppi con due estremità)
Per $\mathbb{Z} \times \mathbb{Z}/2$ il sottogruppo $N$ è il fattore $\mathbb{Z}/2$. Il gruppo diedrale infinito $D_\infty$ dell'@exr:qiso-dihedral è generato dalle due riflessioni $x \mapsto -x$ e $x \mapsto 1 - x$. È isomorfo a $\mathbb{Z}/2 * \mathbb{Z}/2$, e qui $N$ è banale. Ha due estremità ma non è isomorfo a $\mathbb{Z}$, e ogni riflessione scambia le estremità. In $\langle a, t \mid a^3 = 1, tat^{-1} = a^{-1} \rangle$ il sottogruppo $N = \langle a \rangle$ ha quoziente $\mathbb{Z}$. Il gruppo non è isomorfo a $\mathbb{Z} \times \mathbb{Z}/3$, poiché $a$ e $t$ non commutano.
:::

::: check chk:gend-two
1. Sia $G = \mathbb{Z} \times \mathbb{Z}/2$ con $A = \{ (n, i) : n \geq 1 \}$. Calcola $\varphi(h)$ per $h = (5, 1)$.
2. Quale sottogruppo è $H$ per $G = D_\infty$, e che che che che che che cos'è $\varphi$ su di esso?
3. Un gruppo con due estremità può contenere $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$? Può contenere $\mathbb{Z}^2$?
:::
