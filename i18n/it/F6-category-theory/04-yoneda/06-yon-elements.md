---
title: La categoria degli elementi
source: content/F6-category-theory/04-yoneda/06-yon-elements.md
source_hash: "8f9c450c"
translator: agent
reviewed_by: ""
---

Un elemento universale di $F$ è un elemento che riceve esattamente un morfismo da ciascun oggetto. Sembra un oggetto terminale, e lo è, in una categoria costruita a partire dagli elementi di $F$.

::: definition def:yon-elements (Categoria degli elementi)
Sia $F$ un prefascio su $\mathcal{C}$. La **categoria degli elementi** $\operatorname{el}(F)$ ha come oggetti le coppie $(X, x)$ con $X$ oggetto di $\mathcal{C}$ e $x \in F(X)$. Un morfismo $(Y, y) \to (X, x)$ è un morfismo $f \colon Y \to X$ di $\mathcal{C}$ tale che $F(f)(x) = y$. I composti e le identità sono quelli di $\mathcal{C}$. Per un funtore $G \colon \mathcal{C} \to \mathsf{Set}$, la categoria $\operatorname{el}(G)$ ha gli stessi oggetti, e un morfismo $(X, x) \to (Y, y)$ è un $f \colon X \to Y$ con $G(f)(x) = y$.
:::

::: lean def:yon-elements
:::

Il composto è un morfismo di $\operatorname{el}(F)$. Se $F(f)(x) = y$ e $F(g)(y) = z$ per $g \colon Z \to Y$, allora $F(f \circ g)(x) = F(g)(F(f)(x)) = z$. L'identità $1_X$ è un morfismo $(X, x) \to (X, x)$ perché $F(1_X) = 1_{F(X)}$. Le leggi valgono perché valgono in $\mathcal{C}$. L'applicazione $(X, x) \mapsto X$, $f \mapsto f$ è un funtore $\operatorname{el}(F) \to \mathcal{C}$.

Richiamiamo dalla @sec:eqv-invariance che un oggetto è *terminale* quando ogni oggetto ha esattamente un morfismo verso di esso, e *iniziale* quando ha esattamente un morfismo verso ogni oggetto.

::: theorem thm:yon-elements (Le rappresentazioni sono elementi terminali)
Sia $F$ un prefascio su una categoria localmente piccola $\mathcal{C}$. Gli oggetti terminali di $\operatorname{el}(F)$ sono esattamente gli elementi universali di $F$. Quindi $F$ è rappresentabile esattamente quando $\operatorname{el}(F)$ ha un oggetto terminale. Per un funtore $G \colon \mathcal{C} \to \mathsf{Set}$, gli oggetti iniziali di $\operatorname{el}(G)$ sono esattamente gli elementi universali di $G$.
:::

::: proof
I morfismi $(Y, y) \to (A, a)$ di $\operatorname{el}(F)$ sono i morfismi $f \colon Y \to A$ con $F(f)(a) = y$. Quindi $(A, a)$ è terminale esattamente quando, per ogni $(Y, y)$, esiste esattamente un tale $f$. Questa è la @def:yon-universal-element. Per la @prop:yon-universal, $F$ è rappresentabile esattamente quando ha un elemento universale. Il caso covariante è lo stesso con le frecce di $\operatorname{el}(G)$ invertite.
:::

::: lean thm:yon-elements
:::

Con il @thm:yon-elements, il @thm:yon-unique è un caso di un fatto semplice: due oggetti terminali di una categoria sono isomorfi per esattamente un isomorfismo. Ciascuno ha esattamente un morfismo verso l'altro ed esattamente uno verso sé stesso, l'identità.

::: example ex:yon-elements (Categorie degli elementi)
1. *Insiemi delle parti.* Per il prefascio $\mathcal{P}$ su $\mathsf{Set}$, un oggetto di $\operatorname{el}(\mathcal{P})$ è un insieme con un suo sottoinsieme $(Y, T)$. Un morfismo $(Y, T) \to (X, S)$ è un'applicazione $f$ con $f^{-1}(S) = T$. L'oggetto $(\{0, 1\}, \{1\})$ è terminale, come afferma la @prop:yon-power-set.
2. *Azioni di gruppi.* Sia $F$ un'azione a destra di un gruppo $G$ su un insieme $X$, un prefascio su $\mathsf{B}G$. Gli oggetti di $\operatorname{el}(F)$ sono i punti di $X$, e un morfismo $y \to x$ è un elemento $g$ con $x \cdot g = y$. Ogni morfismo ha un inverso, $g^{-1}$, quindi $\operatorname{el}(F)$ è un gruppoide. Si chiama *gruppoide dell'azione*. Due punti sono isomorfi esattamente quando stanno nella stessa orbita, e gli automorfismi di $x$ formano lo stabilizzatore di $x$. Un punto $x$ è terminale quando ogni $y$ è $x \cdot g$ per un unico $g$, quindi $F$ è rappresentabile esattamente quando l'azione è transitiva e tutti gli stabilizzatori sono banali. Allora $X$ è una copia di $G$ che agisce su sé stesso, $\operatorname{Hom}(-, \ast)$.
3. *Grafi.* Sia $F$ un grafo, come prefascio sulla coppia parallela $u, v \colon 0 \to 1$. Gli oggetti di $\operatorname{el}(F)$ sono i vertici $(0, p)$ e gli archi $(1, e)$. Oltre alle identità, ci sono due morfismi dai vertici a ciascun arco $e$: $u$ dalla sua sorgente e $v$ dalla sua destinazione. Un vertice $(0, p)$ è terminale solo quando è l'unico elemento, cioè quando $F$ è il grafo $\operatorname{Hom}(-, 0)$, con un vertice e nessun arco. Un arco è terminale quando ha esattamente un morfismo da ciascun vertice e da ciascun arco. Questo vale solo quando $F$ è il grafo $\operatorname{Hom}(-, 1)$, con due vertici e un arco tra loro.
:::

La @fig:yon-elements disegna il gruppoide dell'azione di $S_3$ su tre punti. Ha tre oggetti, tutti isomorfi, e due morfismi tra ciascuna coppia. Nessun oggetto è terminale, quindi questa azione non è rappresentabile. I suoi stabilizzatori hanno due elementi, quindi non è $S_3$ che agisce su sé stesso.

::: figure fig:yon-elements {fig=f6-yon-elements width=0.85}
La categoria degli elementi dell'azione di $S_3$ su $\{1, 2, 3\}$ data da $x \cdot g = g^{-1}(x)$. A sinistra: l'azione, come prefascio su $\mathsf{B}S_3$, con $s = (1\,2)$ e $t = (1\,2\,3)$. A destra: il gruppoide dell'azione, con i suoi tre oggetti e i morfismi $s$ in nero e $t$ nel colore d'accento. Un morfismo $g \colon y \to x$ significa $x \cdot g = y$. Il programma costruisce la categoria degli elementi e trova $18$ morfismi, tutti invertibili, con due morfismi tra ciascuna coppia di oggetti e nessun oggetto terminale. Per $S_3$ che agisce su sé stesso trova $36$ morfismi e sei oggetti terminali.
:::

La categoria degli elementi di un prefascio su $\mathcal{C}$ è il luogo dove i suoi elementi e i morfismi di $\mathcal{C}$ si incontrano. Il Capitolo 5 la usa per costruire ogni prefascio come colimite di prefasci rappresentabili.

::: check chk:yon-elements
1. Nella categoria degli elementi del grafo $\operatorname{Hom}(-, 1)$, quale oggetto è terminale?
2. Per il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$, dimostra che $(\mathbb{Z}, 1)$ è iniziale in $\operatorname{el}(U)$.
3. Sia $G = \mathbb{Z}/4$ che agisce su sé stesso a destra, e sull'insieme $\{0, 1\}$ tramite $x \cdot g = x + g \bmod 2$. Quanti oggetti di ciascuna categoria degli elementi sono terminali?
:::
