---
title: Teorema di monadicità di Beck
source: content/F6-category-theory/08-monads/05-mnd-beck.md
source_hash: "1ce1362f"
translator: agent
reviewed_by: ""
---

Il funtore di confronto $K \colon \mathcal{D} \to \mathcal{C}^T$ è un isomorfismo per i monoidi e gli insiemi puntati, ma non è un'equivalenza per gli spazi. Questa sezione si chiede quando $K$ è un'equivalenza. Il **teorema di Beck** risponde con una condizione sui coequalizzatori di una forma speciale.

## Coequalizzatori scissi

::: definition def:mnd-split-coequalizer (Coequalizzatore scisso)
Un **coequalizzatore scisso** in una categoria è un diagramma di morfismi $f, g \colon A \to B$, $e \colon B \to C$, $s \colon C \to B$ e $t \colon B \to A$ tale che
$$ e \circ f = e \circ g , \qquad e \circ s = 1_C , \qquad f \circ t = 1_B , \qquad g \circ t = s \circ e . $$
:::

::: lean def:mnd-split-coequalizer
:::

Il nome è giustificato: $e$ è un [[coequalizer|coequalizzatore]] di $f$ e $g$. Sia $h \colon B \to Z$ tale che $h \circ f = h \circ g$. Allora
$$ h = h \circ f \circ t = h \circ g \circ t = h \circ s \circ e , $$
quindi $h$ si fattorizza attraverso $e$ come $h \circ s$. La fattorizzazione è unica, poiché $e$ è un [[split-epimorphism|epimorfismo scisso]] e quindi un epimorfismo (@def:cat-split). Le quattro uguaglianze sono uguaglianze tra composti, quindi ogni funtore manda un coequalizzatore scisso in un coequalizzatore scisso. Questo è il motivo della definizione: i coequalizzatori scissi sono coequalizzatori che ogni funtore conserva. La @fig:mnd-split disegna il diagramma e l'esempio principale.

::: figure fig:mnd-split {fig=f6-mnd-split width=0.9}
Un coequalizzatore scisso e le sue due sezioni, e il coequalizzatore scisso che ogni algebra di una monade determina. A sinistra: due applicazioni $f, g \colon A \to B$, un'applicazione $e \colon B \to C$, e le sezioni $s \colon C \to B$ e $t \colon B \to A$. Le uguaglianze sono $e \circ f = e \circ g$, $e \circ s = 1$, $f \circ t = 1$ e $g \circ t = s \circ e$, e rendono $e$ un coequalizzatore di $f$ e $g$. A destra: per un'algebra $(X, a)$ di una monade $T$, la coppia $\mu_X$, $T(a)$ con il coequalizzatore $a$ e le sezioni $\eta_X$ e $\eta_{T(X)}$. Il programma verifica le quattro uguaglianze per ciascuna delle $6$ algebre della monade Maybe e ciascuna delle $9$ algebre della monade delle parti sugli insiemi con $1$, $2$ o $3$ elementi.
:::

Seguono tre esempi.

1. *Algebre.* Sia $(X, a)$ un'algebra per $T$. Poni $f = \mu_X$, $g = T(a)$, $e = a$, $s = \eta_X$ e $t = \eta_{T(X)}$. Le quattro uguaglianze sono la legge associativa dell'algebra, la sua legge unitaria, la legge unitaria sinistra della monade e la naturalità $T(a) \circ \eta_{T(X)} = \eta_X \circ a$.
2. *Suriezioni.* In $\mathsf{Set}$, sia $e \colon B \to C$ una suriezione con una sezione $s$. Poni $A = \{(b, b') : e(b) = e(b')\}$ con le due proiezioni $f$ e $g$, e $t(b) = (b, s(e(b)))$. Allora $f \circ t = 1$ e $g \circ t = s \circ e$.
3. *Idempotenti scissi.* Sia $e \circ s = 1_C$, e sia $p = s \circ e$. Allora $1_B, p \colon B \to B$, $e$, $s$ e $t = 1_B$ formano un coequalizzatore scisso, poiché $e \circ p = e \circ s \circ e = e$.

Sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore. Una coppia $f, g \colon A \to B$ in $\mathcal{D}$ è $G$-scissa quando $G(f)$ e $G(g)$ fanno parte di un coequalizzatore scisso in $\mathcal{C}$. Creare il coequalizzatore di una coppia di questo tipo è il duale di creare un limite (@def:lim-preserves).

## Funtori monadici

::: definition def:mnd-monadic (Funtore monadico)
Un funtore $G \colon \mathcal{D} \to \mathcal{C}$ è **monadico** quando ha un aggiunto sinistro $F$ e il funtore di confronto $K \colon \mathcal{D} \to \mathcal{C}^T$ della monade $T = G F$ è un'[[equivalence-of-categories|equivalenza di categorie]].
:::

::: lean def:mnd-monadic
:::

Quindi gli oggetti di $\mathcal{D}$ sono le algebre per $T$, a meno di equivalenza. Seguono tre esempi.

1. Il funtore dimenticante $\mathsf{Mon} \to \mathsf{Set}$ è monadico, e $K$ è un isomorfismo (@thm:mnd-list-monoids).
2. Il funtore dimenticante dagli insiemi puntati a $\mathsf{Set}$ è monadico, con la monade Maybe.
3. Per ogni monade $T$, il funtore $U^T \colon \mathcal{C}^T \to \mathcal{C}$ è monadico, poiché il suo funtore di confronto è l'identità di $\mathcal{C}^T$ per l'unicità nel @thm:mnd-initial-terminal.

::: theorem thm:mnd-beck (Teorema di monadicità di Beck)
Sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore con un aggiunto sinistro $F$. Allora $G$ è monadico esattamente quando $G$ crea i coequalizzatori delle coppie $G$-scisse.
:::

::: proof
Dimostriamo che la condizione rende $G$ monadico, e l'@exr:mnd-beck dimostra il viceversa. Siano $\eta$ ed $\varepsilon$ l'unità e la counità, sia $T = G F$, e sia $K$ il funtore di confronto.

1. *Le presentazioni libere sono $G$-scisse.* Sia $(X, a)$ un'algebra. La coppia $F(a), \varepsilon_{F(X)} \colon F T(X) \to F(X)$ in $\mathcal{D}$ viene mandata da $G$ in $T(a)$ e $\mu_X$. Per il primo esempio sopra, $a$ con $s = \eta_X$ e $t = \eta_{T(X)}$ è un coequalizzatore scisso di questa coppia.
2. *$K$ è [[essentially-surjective-functor|essenzialmente suriettivo]].* Per ipotesi, il passo 1 fornisce un coequalizzatore $q \colon F(X) \to Y$ della coppia, e un isomorfismo $\varphi \colon G(Y) \to X$ con $\varphi \circ G(q) = a$. Mostriamo che $\varphi$ è un morfismo di algebre $K(Y) \to (X, a)$, cioè $\varphi \circ G(\varepsilon_Y) = a \circ T(\varphi)$. L'applicazione $G(q) = \varphi^{-1} \circ a$ è un epimorfismo scisso, e lo è anche $T(G(q))$. Quindi basta confrontare i due membri dopo composizione con $T(G(q))$. La naturalità di $\varepsilon$ in $q$ dà $\varphi \circ G(\varepsilon_Y) \circ T(G(q)) = \varphi \circ G(q) \circ \mu_X = a \circ \mu_X$. L'altro membro è $a \circ T(\varphi \circ G(q)) = a \circ T(a)$. Questi coincidono per la legge associativa di $(X, a)$. Se un morfismo di algebre è un isomorfismo in $\mathcal{C}$, allora il suo inverso è un morfismo di algebre. Quindi $K(Y) \cong (X, a)$.
3. *Ogni $\varepsilon_Y$ è un coequalizzatore.* La coppia $F G(\varepsilon_Y), \varepsilon_{F G(Y)} \colon F G F G(Y) \to F G(Y)$ viene mandata da $G$ in $T(G(\varepsilon_Y))$ e $\mu_{G(Y)}$. Queste hanno il coequalizzatore scisso $G(\varepsilon_Y)$, dall'algebra $K(Y)$. La naturalità di $\varepsilon$ in $\varepsilon_Y$ mostra che $\varepsilon_Y$ coequalizza la coppia. Poiché $G$ riflette il coequalizzatore, $\varepsilon_Y$ è un coequalizzatore, e quindi un epimorfismo. Quindi $G$ è fedele: da $G(h) = G(h')$ si ricava $h \circ \varepsilon_Y = \varepsilon_{Y'} \circ F G(h) = h' \circ \varepsilon_Y$. Allora $K$ è fedele, poiché $K(h) = G(h)$.
4. *$K$ è pieno.* Sia $u \colon K(Y) \to K(Y')$ un morfismo di algebre, quindi $u \circ G(\varepsilon_Y) = G(\varepsilon_{Y'}) \circ T(u)$. Poniamo $k = \varepsilon_{Y'} \circ F(u) \colon F G(Y) \to Y'$. La naturalità di $\varepsilon$ in $F(u)$ e in $\varepsilon_{Y'}$ dà
$$ k \circ \varepsilon_{F G(Y)} = \varepsilon_{Y'} \circ F G(\varepsilon_{Y'}) \circ F T(u) = \varepsilon_{Y'} \circ F(u \circ G(\varepsilon_Y)) = k \circ F G(\varepsilon_Y) . $$
Per il passo 3, $k = h \circ \varepsilon_Y$ per un certo $h \colon Y \to Y'$. Allora $G(h) = G(h) \circ G(\varepsilon_Y) \circ \eta_{G(Y)} = G(k) \circ \eta_{G(Y)} = G(\varepsilon_{Y'}) \circ \eta_{G(Y')} \circ u = u$, per l'identità triangolare e la naturalità di $\eta$.
5. *Conclusione.* $K$ è pienamente fedele ed è [[essentially-surjective-functor|essenzialmente suriettivo]], quindi è un'equivalenza (@thm:eqv-criterion).
:::

::: lean thm:mnd-beck
:::

## Le categorie algebriche sono monadiche

::: proposition prop:mnd-grp-monadic (I gruppi, gli anelli e i moduli sono monadici) {lean="none: Mathlib has the theorem of Beck but not its hypotheses for groups, rings and modules, and each case needs the creation of split coequalizers, which is long"}
I funtori dimenticanti da $\mathsf{Grp}$, $\mathsf{CRing}$ e $\mathsf{Mod}_R$ a $\mathsf{Set}$ sono monadici.
:::

::: proof
Diamo la dimostrazione per $\mathsf{Grp}$. Il gruppo libero è un aggiunto sinistro (@prop:adj-free-group). Siano $f, g \colon A \to B$ omomorfismi di gruppi, e sia $e \colon B \to C$, con $s$ e $t$, un coequalizzatore scisso delle applicazioni sottostanti. Su $C$ poni $c \cdot c' = e(s(c) s(c'))$. Per $b, b' \in B$ si ha $s(e(b)) = g(t(b))$ e $b = f(t(b))$, quindi
$$ e(b) \cdot e(b') = e(g(t(b) \, t(b'))) = e(f(t(b) \, t(b'))) = e(b b') . $$
Dunque $e$ conserva il prodotto, e nello stesso modo conserva l'identità e gli inversi. Poiché $e$ è suriettiva, le leggi del gruppo di $B$ passano a $C$, e questa è l'unica struttura di gruppo su $C$ per cui $e$ è un morfismo. Se $h \colon B \to H$ è un morfismo con $h \circ f = h \circ g$, allora $h = (h \circ s) \circ e$, e $h \circ s$ è un morfismo poiché $h(s(e(b)) s(e(b'))) = h(b b')$ per lo stesso calcolo. Quindi $e$ è un coequalizzatore in $\mathsf{Grp}$. Se un morfismo $q \colon B \to Y$ ha $U(q)$ un coequalizzatore, allora la biiezione $\varphi$ con $\varphi \circ q = e$ è un morfismo, quindi $q$ è un coequalizzatore a sua volta. Quindi $U$ crea questi coequalizzatori, e il @thm:mnd-beck si applica.

Lo stesso calcolo funziona per ogni operazione: addizione e moltiplicazione per gli anelli, addizione e ogni moltiplicazione scalare per i moduli. Gli aggiunti sinistri sono gli anelli di polinomi e i moduli liberi (@ex:adj-free-three).
:::

Lo stesso ragionamento si applica a $\mathsf{Ring}$, il cui aggiunto sinistro (per il @thm:aft-general, o esplicitamente) è l'anello dei polinomi in variabili non commutative. In ogni caso $\mathsf{Set}^T$ è la categoria delle strutture con le operazioni e le leggi date, a meno di equivalenza.

## Gli spazi non sono monadici

::: proposition prop:mnd-top-not-monadic (Gli spazi non sono monadici)
Il funtore dimenticante $U \colon \mathsf{Top} \to \mathsf{Set}$ ha un aggiunto sinistro, ma non è monadico.
:::

::: proof
L'aggiunto sinistro è il funtore dello spazio discreto $D$ (@prop:adj-discrete-indiscrete). La biiezione dell'aggiunzione manda un'applicazione in sé stessa, quindi l'unità e la counità sono applicazioni identità. Quindi la monade $U D$ è la monade identità. Per il terzo caso dopo il @thm:mnd-initial-terminal, $K = U$, che non è pieno. Quindi $K$ non è un'equivalenza.

In termini del @thm:mnd-beck, $U$ non riflette i coequalizzatori delle coppie $U$-scisse. Sia $Y$ lo spazio discreto su $\{0, 1\}$ e $Y'$ lo spazio indiscreto. L'applicazione identità $q \colon Y \to Y'$ coequalizza la coppia $1_Y, 1_Y$, e $U(q)$ è un coequalizzatore scisso di $1, 1$ in $\mathsf{Set}$. Ma $1_Y$ non si fattorizza attraverso $q$, poiché l'applicazione identità $Y' \to Y$ non è continua.
:::

::: lean prop:mnd-top-not-monadic
:::

Quindi le algebre della monade di un funtore dimenticante vedono solo le operazioni e le uguaglianze. Una topologia non è di questa forma. La @sec:mnd-ultrafilter mostra che gli spazi compatti di Hausdorff sono di questa forma, con gli ultrafiltri al posto delle liste.

::: check chk:mnd-beck
1. Nel coequalizzatore scisso di un'algebra per la monade Maybe su un insieme puntato $(X, x_0)$, quanto vale $T(a)$ sui due nuovi punti di $T(T(X))$?
2. Perché ogni funtore conserva i coequalizzatori scissi, mentre non tutti i funtori conservano i coequalizzatori?
3. Il funtore dimenticante $\mathsf{Haus} \to \mathsf{Set}$ è monadico? Usa il fatto che gli spazi discreti sono di Hausdorff.
:::
