---
title: Soluzioni
source: content/F6-category-theory/08-monads/solutions.md
source_hash: "df01e088"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mnd-examples
1. $\mu_X([[b], [\,], [a, b], [a]]) = [b, a, b, a]$, e $\eta_X^\ast([b, a]) = [[b], [a]]$.
2. Gli insiemi $\{\{a\}\}$ e $\{\varnothing, \{a\}\}$.
3. $\mu_X(2, (2, x)) = (4, x) = (1, x)$, poiché $4 = 1$ in $\mathbb{Z}/3$. E $\eta_{T(X)}(1, x) = (0, (1, x))$, che $\mu_X$ riporta a $(1, x)$.
:::

::: answer chk:mnd-definition
1. $G F(X) = (X \times Y)^Y$, e $\eta_X(x)$ è l'applicazione $y \mapsto (x, y)$. Questa è la monade dello stato della @sec:mnd-programs con $S = Y$.
2. La prima applicazione è monotona, $x \le c(x)$ per ogni $x$, e $c(c(x)) = c(x)$, quindi è una monade. La seconda non è monotona, poiché $0 \le 1$ ma $c(0) = 2 > 1 = c(1)$. Quindi non è un funtore.
3. Un elemento di $T(T(S))$ è una parola negli elementi del gruppo libero $F(S)$ e nei loro inversi. L'applicazione $\mu_S$ la moltiplica in $F(S)$. Scrive le parole ridotte una dopo l'altra e poi riduce. Una parola con esponente $-1$ si scrive con le lettere in ordine inverso, ciascuna invertita.
:::

::: answer chk:mnd-algebras
1. Il prodotto $x y = \max(x, y)$ con unità $0$.
2. No. Un insieme infinito $A \subseteq \mathbb{N}$ non ha un elemento massimo né un estremo superiore in $\mathbb{N}$. Per la @prop:mnd-power-set-algebras, $a(A)$ sarebbe il suo estremo superiore.
3. Siano gli $x_i$ chiusi e sia $m$ il loro estremo inferiore. Allora $m \le x_i$ dà $c(m) \le c(x_i) = x_i$ per ogni $i$, quindi $c(m) \le m$. Con $m \le c(m)$ si ottiene $c(m) = m$.
:::

::: answer chk:mnd-kleisli
1. L'identità è $\eta_X(x) = \{x\}$, che è la relazione diagonale $\{(x, x) : x \in X\}$.
2. $(g \circ_T f)(0) = g(0) \, g(0) = [0, 1, 0, 1]$ e $(f \circ_T g)(0) = f(0) \, f(1) = [0, 0, 1, 1]$.
3. $K(G)$ è l'insieme degli elementi di $G$ con l'applicazione che moltiplica una parola negli elementi di $G$ e nei loro inversi, calcolata in $G$.
:::

::: answer chk:mnd-beck
1. $T(a) = a + 1$. Manda il nuovo punto interno, che appartiene a $T(X)$, in $a(\ast) = x_0$, e manda il nuovo punto esterno nel nuovo punto di $T(X)$.
2. Un coequalizzatore scisso è dato da quattro equazioni tra composti, che ogni funtore conserva, e queste equazioni lo rendono un coequalizzatore senza altra condizione. Un coequalizzatore in generale è dato da una proprietà universale, che riguarda tutti i morfismi della categoria. Per esempio, in $\mathsf{Grp}$ il coequalizzatore di $0$ e $n \mapsto 2n$ su $\mathbb{Z}$ è $\mathbb{Z} \to \mathbb{Z}/2$, ma in $\mathsf{Set}$ il coequalizzatore delle stesse applicazioni ha infiniti elementi.
3. No. Il funtore dello spazio discreto è aggiunto sinistro di $U \colon \mathsf{Haus} \to \mathsf{Set}$, e per $\mathsf{Top}$ la monade è l'identità e $K = U$. Questo $K$ non è pieno: l'applicazione identità da $\mathbb{R}$ con la sua topologia usuale a $\mathbb{R}$ discreto non è continua.
:::

::: answer chk:mnd-ultrafilter
1. $\widehat{A}$ ha un solo elemento, l'ultrafiltro principale di $a$.
2. L'immagine di $\eta_{\mathbb{N}}$ è formata dagli ultrafiltri principali. L'ultrafiltro principale di $n$ contiene $\{n\}$, mentre un ultrafiltro che contiene $\mathbb{N} \setminus \{n\}$ non contiene $\{n\}$.
3. Gli insiemi $(0, 1/n]$ formano una base di filtro, quindi per il lemma sugli ultrafiltri sono contenuti in un ultrafiltro $\mathcal{U}$. Se $\mathcal{U}$ convergesse a un $x \in (0, 1]$, allora sia $(x/2, 1]$ sia $(0, x/2]$ apparterrebbero a $\mathcal{U}$, ma sono disgiunti.
:::

::: answer chk:mnd-programs
1. $T(f)(m) = m \gg\!= (\eta \circ f)$. Per $f(x) = x + 1$ manda $[1, 2]$ in $[2] \, [3] = [2, 3]$.
2. Il primo tick restituisce $3$ e imposta lo stato a $4$. Il secondo restituisce $4$ e imposta lo stato a $5$.
3. `safeDiv 7 2` è `some 3` e `safeDiv 3 0` è `none`, quindi `twoSteps 7 2 0 = none`.
:::

## Esercizi

::: solution exr:mnd-maybe-laws
Scrivi $T(X) = \{a, \ast\}$, $T(T(X)) = \{a, \ast, \ast'\}$ e $T(T(T(X))) = \{a, \ast, \ast', \ast''\}$, dove ogni nuovo punto viene aggiunto all'esterno. Allora $\eta_X(a) = a$, $\mu_X$ mantiene $a$ e $\ast$ e manda $\ast'$ in $\ast$, l'applicazione $\eta_{T(X)}$ è l'inclusione, e $T(\eta_X)$ manda $a \mapsto a$ e $\ast \mapsto \ast'$. Quindi $\mu_X \circ \eta_{T(X)}$ e $\mu_X \circ T(\eta_X)$ sono l'identità di $\{a, \ast\}$.

L'applicazione $\mu_{T(X)}$ lascia invariati $a$ e $\ast$ e manda $\ast'$ e $\ast''$ in $\ast'$. L'applicazione $T(\mu_X)$ lascia invariato $a$, manda $\ast$ e $\ast'$ in $\ast$ e manda $\ast''$ in $\ast'$. Entrambi i composti con $\mu_X$ mandano $a$ in $a$ e i tre nuovi punti in $\ast$.

Per $f \colon \{a, b\} \to \{a\}$, sia $T(f) \circ \mu_{\{a, b\}}$ sia $\mu_{\{a\}} \circ T(T(f))$ mandano $a$ e $b$ in $a$ e i due nuovi punti in $\ast$.
:::

::: solution exr:mnd-maybe-algebras
La legge unitaria $a \circ \eta_X = 1$ dice che $a(x) = x$ per $x \in X$. Quindi $a$ è determinato da $x_0 = a(\ast)$, e $X$ non è vuoto. Viceversa, sia $a$ l'identità su $X$ con $a(\ast) = x_0$. La legge associativa vale su $X$. Nel nuovo punto interno, $\mu_X$ dà $\ast$ e poi $x_0$, mentre $T(a)$ dà $a(\ast) = x_0$ e poi $x_0$. Nel nuovo punto esterno, entrambi i cammini danno $\ast$ e poi $x_0$. Un'applicazione $f$ è un morfismo $(X, a) \to (Y, b)$ quando $f \circ a = b \circ T(f)$. Su $X$ ciò vale sempre, e in $\ast$ dice $f(x_0) = y_0$.
:::

::: solution exr:mnd-ab-monad
La monade manda $S$ nell'insieme $\mathbb{Z}^{(S)}$ delle somme formali finite $\sum n_s e_s$ e un'applicazione $f$ in $\sum n_s e_s \mapsto \sum n_s e_{f(s)}$. L'unità è $\eta_S(s) = e_s$. La counità $\varepsilon_A$ manda $\sum n_a e_a$ in $\sum n_a a$, calcolata in $A$, quindi $\mu_S$ manda una somma formale $\sum n_v e_v$ di elementi $v$ di $\mathbb{Z}^{(S)}$ nella somma $\sum n_v v$ in $\mathbb{Z}^{(S)}$. Qui $\mu_S(2 e_u + 3 e_v) = 2(e_x - e_y) + 3 e_y = 2 e_x + e_y$.
:::

::: solution exr:mnd-two-point
Per la @prop:mnd-closure-operator, una monade è un'applicazione monotona $c$ con $x \le c(x)$ e $c(c(x)) = c(x)$. Allora $c(1) = 1$, e $c(0)$ è $0$ oppure $1$. Entrambe le scelte sono monotone e idempotenti. La prima è l'identità. La seconda ha $c(0) = c(1) = 1$, e la sua unica algebra è $1$, poiché $c(0) \not\le 0$.
:::

::: solution exr:mnd-kleisli-partial
Per una funzione parziale $f \colon X \to Y$, l'applicazione $L(f) = \varepsilon_{F(Y)} \circ F(f)$ è l'applicazione $X + 1 \to Y + 1$ che coincide con $f$ dove $f$ è definita e manda gli altri punti e $\ast$ in $\ast$. La funzione parziale $f$ è la restrizione di $L(f)$ a $X$, quindi $L$ è fedele. Un'applicazione di insiemi puntati $g \colon X + 1 \to Y + 1$ manda $\ast$ in $\ast$, quindi è $L$ della funzione parziale definita sugli $x$ con $g(x) \ne \ast$. Quindi $L$ è pieno. Un insieme puntato $(Y, y_0)$ è isomorfo a $L(Y \setminus \{y_0\})$, tramite l'applicazione che è l'identità su $Y \setminus \{y_0\}$ e manda $y_0$ in $\ast$. Quindi $L$ è [[essentially-surjective-functor|essenzialmente suriettivo]], ed è un'equivalenza per il @thm:eqv-criterion. Fissa in modo definitivo il nuovo punto $\ast$ di ogni $X + 1$, con $\ast \ne 0$. Allora $L$ non è un isomorfismo: il punto base di $L(X)$ è sempre $\ast$, quindi l'insieme puntato $(\mathbb{N}, 0)$ non è della forma $L(X)$.
:::

::: solution exr:mnd-power-set-algebras
La legge unitaria vale, poiché $\sup \{x\} = x$. Per la legge associativa, sia $\mathcal{A}$ un insieme di sottoinsiemi. Un elemento $u$ è un maggiorante di $\bigcup \mathcal{A}$ esattamente quando è un maggiorante di ogni $A \in \mathcal{A}$, cioè quando $u \ge \sup A$ per ogni $A \in \mathcal{A}$. Quindi $\sup \bigcup \mathcal{A} = \sup \{\sup A : A \in \mathcal{A}\}$. Le due costruzioni sono inverse, poiché in un reticolo completo $\sup \{x, y\} = y$ esattamente quando $x \le y$.

Un'applicazione $f$ fra due di queste algebre è un morfismo quando $f(\sup A) = \sup f(A)$ per ogni $A$, il che significa che $f$ conserva tutti gli estremi superiori. Una tale applicazione è monotona: da $x \le y$ si ottiene $f(y) = f(\sup \{x, y\}) = \sup \{f(x), f(y)\} \ge f(x)$.
:::

::: solution exr:mnd-action-algebras
La legge unitaria dice $a(e, x) = x$. La legge associativa in $(g, (h, x))$ dice $a(g h, x) = a(g, a(h, x))$, poiché $\mu$ dà $(g h, x)$ e $T(a)$ dà $(g, a(h, x))$. Questi sono gli assiomi di un'azione. Un morfismo soddisfa $f(a(g, x)) = b(g, f(x))$, cioè $f(g x) = g f(x)$.

Sia $F(X) = G \times X$ con l'azione $g (h, x) = (g h, x)$. Un'applicazione di $G$-insiemi $\varphi \colon G \times X \to Y$ soddisfa $\varphi(g, x) = g \varphi(e, x)$, quindi è determinata dall'applicazione $x \mapsto \varphi(e, x)$, e ogni applicazione $X \to Y$ si ottiene così. Quindi $F$ è l'aggiunto sinistro del funtore dimenticante, con unità $\eta_X(x) = (e, x)$. La counità è l'applicazione dell'azione $G \times Y \to Y$, quindi $\mu_X(g, (h, x)) = (g h, x)$.

Un'azione di $\mathbb{Z}/2$ su $\{0, 1, 2\}$ è determinata dall'immagine di $1$, cioè una permutazione $p$ con $p^2 = 1$. Ce ne sono $4$: l'identità e le tre trasposizioni.
:::

::: solution exr:mnd-ab-monadic
Il gruppo abeliano libero $\mathbb{Z}^{(S)}$ è aggiunto sinistro di $U$ (@ex:adj-free-three). Siano $f, g \colon A \to B$ omomorfismi di gruppi abeliani e sia $e \colon B \to C$, insieme a $s$ e $t$, un coequalizzatore scisso di $U(f)$ e $U(g)$. Come nella dimostrazione della @prop:mnd-grp-monadic, $c + c' = e(s(c) + s(c'))$ soddisfa $e(b) + e(b') = e(b + b')$, e rende $C$ un gruppo ed $e$ un omomorfismo. Il gruppo è abeliano, poiché $e(b) + e(b') = e(b + b') = e(b' + b) = e(b') + e(b)$ ed $e$ è suriettiva. La fattorizzazione di un omomorfismo $h$ con $h \circ f = h \circ g$ è $h \circ s$, un omomorfismo per lo stesso calcolo. Se $U(q)$ è un coequalizzatore per un omomorfismo $q$, allora la biiezione $\varphi$ con $\varphi \circ q = e$ è un omomorfismo. Quindi $U$ crea i coequalizzatori delle coppie $U$-scisse, e $U$ è monadico per il @thm:mnd-beck.
:::

::: solution exr:mnd-comonad-product
Per le leggi della counità, $\varepsilon_{T(X)}(\delta_X(x, a)) = \varepsilon_{T(X)}((x, a), a) = (x, a)$, e $T(\varepsilon_X)((x, a), a) = (\varepsilon_X(x, a), a) = (x, a)$. Per la legge di coassociatività, sia $T(\delta_X) \circ \delta_X$ sia $\delta_{T(X)} \circ \delta_X$ mandano $(x, a)$ in $(((x, a), a), a)$.

Scrivi $c(x) = (c_1(x), \varphi(x))$. La legge della counità dice $c_1(x) = x$, quindi $c(x) = (x, \varphi(x))$ per un'applicazione $\varphi \colon X \to A$. La legge coassociativa vale allora per ogni $\varphi$, poiché entrambi i membri mandano $x$ in $((x, \varphi(x)), \varphi(x))$.

Sia $\Sigma \colon \mathsf{Set}/A \to \mathsf{Set}$ il funtore che manda un'applicazione $p \colon Y \to A$ in $Y$, e sia $R(X)$ la proiezione $X \times A \to A$. Un'applicazione su $A$ da $p$ a $R(X)$ è una coppia $(u, p)$ con $u \colon Y \to X$, quindi $\mathsf{Set}(\Sigma(p), X) \cong (\mathsf{Set}/A)(p, R(X))$ e $\Sigma \dashv R$. La comonade $\Sigma R$ manda $X$ in $X \times A$, con la proiezione come counità.
:::

::: solution exr:mnd-from-adjunction
Sia $\delta_Y = F(\eta_{G(Y)})$. La naturalità di $\eta$ in $G(h)$ dà $\eta_{G(Y')} \circ G(h) = G F G(h) \circ \eta_{G(Y)}$, e applicando $F$ si mostra che $\delta$ è naturale. La prima legge della counità $\varepsilon_{F G(Y)} \circ F(\eta_{G(Y)}) = 1$ è la prima identità triangolare in $X = G(Y)$. La seconda è $F G(\varepsilon_Y) \circ F(\eta_{G(Y)}) = F(G(\varepsilon_Y) \circ \eta_{G(Y)}) = 1$, per la seconda identità triangolare. Per la legge coassociativa, la naturalità di $\eta$ nel morfismo $\eta_{G(Y)}$ dà $G F(\eta_{G(Y)}) \circ \eta_{G(Y)} = \eta_{G F G(Y)} \circ \eta_{G(Y)}$. Applicando $F$ si ottiene $F G(\delta_Y) \circ \delta_Y = \delta_{F G(Y)} \circ \delta_Y$.

Per l'aggiunzione del monoide libero, $F G(M) = U(M)^\ast$ è il monoide libero sugli elementi di $M$. La counità $\varepsilon_M$ moltiplica una parola, mentre $\delta_M = F(\eta_{U(M)})$ sostituisce ogni lettera $(m)$ con la parola di una lettera $((m))$. Quindi $\delta_M((m_1)(m_2)) = ((m_1))((m_2))$, una parola di lunghezza $2$ le cui lettere sono parole di lunghezza $1$.
:::

::: solution exr:mnd-list-monoids
La legge unitaria vale, poiché il prodotto di un singolo elemento è quell'elemento. Sia $L = [w_1, \dots, w_k]$ una lista di liste. Allora $a(\mu_M(L))$ è il prodotto della concatenazione delle $w_i$. Per la legge associativa generale, che segue dalla legge associativa per induzione, ciò è uguale al prodotto dei prodotti $a(w_i)$, dove una lista vuota contribuisce con l'unità. Cioè $a(T(a)(L))$. Quindi $(M, a)$ è un'algebra.

Partendo da un monoide, l'algebra restituisce $a([\,]) = e$ e $a([x, y]) = x y$, lo stesso monoide. Partendo da un'algebra, il monoide dà l'applicazione che fa i prodotti, che è $a$ per la dimostrazione del @thm:mnd-list-monoids. Con la corrispondenza dei morfismi in quella dimostrazione, il funtore $\mathsf{Mon} \to \mathsf{Set}^T$ che manda $M$ in $(M, a)$ e $h$ in $h$ è un isomorfismo di categorie. È il funtore di confronto, poiché $K(M) = (U(M), U(\varepsilon_M))$ e $U(\varepsilon_M)$ moltiplica una lista.
:::

::: solution exr:mnd-initial-terminal
Sia $\varphi(h) = G(h) \circ \eta_X$ la biiezione $\mathcal{D}(F(X), Y) \to \mathcal{C}(X, G(Y))$ dell'aggiunzione, con inversa $f \mapsto \varepsilon_Y \circ F(f)$. Quindi $L$ è $\varphi^{-1}$ su ogni insieme Hom. Manda le identità nelle identità, poiché $L(\eta_X) = \varepsilon_{F(X)} \circ F(\eta_X) = 1$. Per $f \colon X \to T(Y)$ e $g \colon Y \to T(Z)$, la naturalità di $\varepsilon$ in $\varepsilon_{F(Z)}$ e in $F(g)$ dà
$$ L(g \circ_T f) = \varepsilon_{F(Z)} \circ F G(\varepsilon_{F(Z)}) \circ F G F(g) \circ F(f) = \varepsilon_{F(Z)} \circ F(g) \circ \varepsilon_{F(Y)} \circ F(f) = L(g) \circ L(f) . $$
Inoltre, $G(L(f)) = G(\varepsilon_{F(Y)}) \circ G F(f) = \mu_Y \circ T(f) = G_T(f)$, e $L(F_T(f)) = \varepsilon_{F(Y)} \circ F(\eta_Y) \circ F(f) = F(f)$ per un'identità triangolare.

Sia $L'$ un altro tale funtore. Allora $L'(X) = L'(F_T(X)) = F(X)$. Per $f \colon X \to T(Y)$, il morfismo $L'(f) \colon F(X) \to F(Y)$ soddisfa $\varphi(L'(f)) = G_T(f) \circ \eta_X = \mu_Y \circ \eta_{T(Y)} \circ f = f$, per la naturalità di $\eta$. Poiché $\varphi$ è una biiezione, $L'(f) = \varphi^{-1}(f) = L(f)$.

Poiché $L$ è $\varphi^{-1}$ sugli insiemi Hom, è pienamente fedele. La sua immagine sta nella sottocategoria piena di $\mathcal{D}$ sugli oggetti $F(X)$, e li raggiunge tutti. Quindi $L$ è un'equivalenza verso questa sottocategoria, per il @thm:eqv-criterion.
:::

::: solution exr:mnd-beck
Sia $G = U^T$, con $f, g \colon (A, \alpha) \to (B, b)$ e il coequalizzatore scisso $e$, $s$, $t$ in $\mathcal{C}$. Poniamo $c = e \circ b \circ T(s)$. Usando $s \circ e = g \circ t$, l'equazione $b \circ T(g) = g \circ \alpha$, poi $e \circ g = e \circ f$, l'equazione $f \circ \alpha = b \circ T(f)$ e $f \circ t = 1$:
$$ c \circ T(e) = e \circ b \circ T(g) \circ T(t) = e \circ g \circ \alpha \circ T(t) = e \circ f \circ \alpha \circ T(t) = e \circ b \circ T(f \circ t) = e \circ b . $$
La legge unitaria è $c \circ \eta_C = e \circ b \circ \eta_B \circ s = e \circ s = 1$. Per la legge associativa, $T(T(e))$ è un epimorfismo scisso, e sia $c \circ \mu_C$ sia $c \circ T(c)$ danno $e \circ b \circ T(b)$ dopo di esso, per l'equazione $c \circ T(e) = e \circ b$ e le leggi di $(B, b)$. Quindi $(C, c)$ è un'algebra ed $e$ è un morfismo di algebre. Poiché $T(e)$ è un epimorfismo, $c$ è l'unica struttura di questo tipo.

Sia $h \colon (B, b) \to (Z, z)$ un morfismo di algebre con $h \circ f = h \circ g$. In $\mathcal{C}$, $h = k \circ e$ con $k = h \circ s$. Allora $k \circ c \circ T(e) = h \circ b = z \circ T(h) = z \circ T(k) \circ T(e)$, e cancellando $T(e)$ si mostra che $k$ è un morfismo di algebre. Quindi $e$ è un coequalizzatore in $\mathcal{C}^T$. Se un morfismo di algebre $q \colon (B, b) \to (Y, y)$ ha $U^T(q)$ un coequalizzatore, sia $\varphi \colon Y \to C$ l'isomorfismo con $\varphi \circ q = e$. Allora $q$ è un epimorfismo scisso, e la stessa cancellazione mostra che $\varphi$ è un morfismo di algebre. Quindi $q$ è un coequalizzatore in $\mathcal{C}^T$. Quindi $U^T$ crea i coequalizzatori delle coppie $U^T$-scisse.

Per un $G = U^T \circ K$ monadico, una coppia $G$-scissa $f, g$ in $\mathcal{D}$ dà la coppia $U^T$-scissa $K(f), K(g)$. Il suo coequalizzatore creato $q \colon K(B) \to (C, c)$ è isomorfo a $K(q')$ per un morfismo $q' \colon B \to Y$, poiché $K$ è pieno ed [[essentially-surjective-functor|essenzialmente suriettivo]]. Allora $q'$ è un coequalizzatore, poiché un'equivalenza riflette i coequalizzatori, e $G(q')$ è isomorfo a $e$. Allo stesso modo $G$ riflette questi coequalizzatori, poiché lo fanno $U^T$ e $K$.
:::

::: solution exr:mnd-chaus
Gli insiemi $\widehat{A}$ coprono $\beta X$ e $\widehat{A} \cap \widehat{B} = \widehat{A \cap B}$, quindi formano una base. Se $\mathcal{U} \ne \mathcal{V}$ esiste $A \in \mathcal{U}$ con $X \setminus A \in \mathcal{V}$, e $\widehat{A}$ e $\widehat{X \setminus A}$ sono intorni disgiunti. Quindi $\beta X$ è di Hausdorff. Supponiamo che gli insiemi della base $\widehat{A_i}$ coprano $\beta X$ senza nessuna sottocopertura finita. Allora ogni intersezione finita degli insiemi $X \setminus A_i$ non è vuota, quindi questi insiemi formano una base di filtro, che è contenuta in un ultrafiltro $\mathcal{U}$ per il @thm:club-ultrafilter-exists. Questo $\mathcal{U}$ non appartiene a nessun $\widehat{A_i}$, una contraddizione. Quindi $\beta X$ è compatto.

Sia $f \colon X \to K$ con $K$ compatto di Hausdorff e poniamo $\bar f(\mathcal{U}) = \lim f(\mathcal{U})$. Allora $\bar f(\eta_X(x)) = f(x)$. Per la continuità, sia $V$ aperto con $\bar f(\mathcal{U}) \in V$. Poiché $K$ è regolare, esiste un aperto $W$ tale che $\bar f(\mathcal{U}) \in W$ e $\overline{W} \subseteq V$. Allora $A = f^{-1}(W) \in \mathcal{U}$. Per ogni $\mathcal{U}' \in \widehat{A}$, l'insieme chiuso $\overline{W}$ appartiene a $f(\mathcal{U}')$, quindi $\lim f(\mathcal{U}') \in \overline{W} \subseteq V$. Perciò $\widehat{A} \subseteq \bar f^{-1}(V)$. Ogni insieme della base non vuoto $\widehat{A}$ contiene un ultrafiltro principale, quindi $\eta_X(X)$ è denso, e due applicazioni continue in uno spazio di Hausdorff che coincidono su di esso sono uguali. Perciò $\eta_X$ è una freccia universale, e $X \mapsto \beta X$ è aggiunto sinistro del funtore dimenticante (@thm:adj-universal-arrows).

La monade manda $X$ nell'insieme $\beta X$, con l'unità $\eta_X$. La counità in $K$ estende l'identità, quindi è $\mathcal{U} \mapsto \lim \mathcal{U}$, e $\mu_X(\mathfrak{U})$ è il limite di $\mathfrak{U}$ in $\beta X$. Sia $\mathcal{V} = \{A : \widehat{A} \in \mathfrak{U}\}$. Gli intorni di $\mathcal{V}$ nella base sono gli insiemi $\widehat{A}$ con $A \in \mathcal{V}$, e stanno in $\mathfrak{U}$. Quindi $\mathfrak{U}$ converge a $\mathcal{V}$, e $\mu_X$ è la moltiplicazione della monade degli ultrafiltri. Su un insieme finito $X$, lo spazio $\beta X$ è $X$ con la topologia discreta, quindi la monade è la monade identità, a meno della biiezione $\eta_X$.
:::

::: solution exr:mnd-manes
Gli insiemi $\varnothing$ e $X$ sono chiusi, e ogni intersezione di insiemi chiusi è chiusa. Se $A \cup B \in \mathcal{U}$, allora $A \in \mathcal{U}$ oppure $B \in \mathcal{U}$, quindi $a(\mathcal{U}) \in A \cup B$ quando $A$ e $B$ sono chiusi. Quindi gli insiemi chiusi formano una topologia.

Sia $c(A) = \{a(\mathcal{U}) : A \in \mathcal{U}\}$. Contiene $A$, per gli ultrafiltri principali, e ogni insieme chiuso che contiene $A$ contiene $c(A)$. Mostriamo che $c(A)$ è chiuso. Sia $c(A) \in \mathcal{U}$. Per $B \in \mathcal{U}$, l'insieme $B \cap c(A)$ non è vuoto, quindi l'insieme $S_B = \widehat{A} \cap a^{-1}(B)$ di $\beta X$ non è vuoto. Gli insiemi $S_B$ sono chiusi per intersezioni finite, quindi appartengono a un ultrafiltro $\mathfrak{U}$ su $\beta X$. Allora $\beta a(\mathfrak{U}) \supseteq \mathcal{U}$, dunque $\beta a(\mathfrak{U}) = \mathcal{U}$, e $A \in \mu_X(\mathfrak{U})$ poiché $\widehat{A} \in \mathfrak{U}$. Per la legge associativa, $a(\mathcal{U}) = a(\mu_X(\mathfrak{U})) \in c(A)$. Quindi $c(A)$ è la chiusura di $A$.

Se $a(\mathcal{U}) = x$ e $O$ è un insieme aperto che contiene $x$, allora $X \setminus O$ è chiuso e non contiene $a(\mathcal{U})$, quindi $X \setminus O \notin \mathcal{U}$ e $O \in \mathcal{U}$. Quindi $\mathcal{U}$ converge a $a(\mathcal{U})$. Viceversa, supponi che $\mathcal{U}$ converga a $x$. Allora $x \in c(B)$ per ogni $B \in \mathcal{U}$, quindi gli insiemi $\widehat{B} \cap a^{-1}(\{x\})$ con $B \in \mathcal{U}$ non sono vuoti e appartengono a un ultrafiltro $\mathfrak{U}$. Allora $\beta a(\mathfrak{U}) = \eta_X(x)$ e $\mu_X(\mathfrak{U}) = \mathcal{U}$, quindi $a(\mathcal{U}) = a(\eta_X(x)) = x$ per la legge associativa. Quindi ogni ultrafiltro converge, esattamente al punto $a(\mathcal{U})$. Lo spazio è compatto per il @thm:fil-compact-ultrafilters. Un filtro con due limiti è contenuto in un ultrafiltro con due limiti, quindi lo spazio è di Hausdorff per il @thm:fil-closure-filters.

In uno spazio compatto di Hausdorff, $x \in \overline{A}$ esattamente quando qualche ultrafiltro che contiene $A$ converge a $x$, per il @thm:fil-closure-filters e il @lem:fil-ultra-cluster. Quindi gli insiemi chiusi sono determinati da $\lim$, e la topologia è unica. Infine, sia $f \colon (X, a) \to (Y, b)$ un morfismo di algebre e sia $B \subseteq Y$ chiuso. Se $f^{-1}(B) \in \mathcal{U}$, allora $B \in \beta f(\mathcal{U})$, quindi $f(a(\mathcal{U})) = b(\beta f(\mathcal{U})) \in B$. Quindi $f^{-1}(B)$ è chiuso, e $f$ è continua.
:::

::: solution exr:mnd-moggi
Scrivi $i_x(y) = (x, y)$, quindi $t(x, w) = T(i_x)(w)$. Per $g \colon Y \to Y'$, $(1 \times g) \circ i_x = i_x \circ g$, quindi $T(1 \times g)(t(x, w)) = t(x, T(g)(w))$. Per $h \colon X \to X'$, $(h \times 1) \circ i_x = i_{h(x)}$, quindi $T(h \times 1)(t(x, w)) = t(h(x), w)$. Per la naturalità di $\eta$, $t(x, \eta_Y(y)) = \eta(i_x(y)) = \eta(x, y)$. Per la naturalità di $\mu$, $t(x, \mu_Y(W)) = \mu(T(T(i_x))(W))$. L'altro membro dell'assioma, $\mu \circ T(t) \circ t_{X, T(Y)}$ in $(x, W)$, è $\mu(T(t(x, -))(W)) = \mu(T(T(i_x))(W))$.

Sia $t'$ naturale in $X$, con $t'_{1, Y}(\ast, w) = T(i_\ast)(w)$. Per $x \in X$, sia $p_x \colon \{\ast\} \to X$ l'applicazione che sceglie $x$. La naturalità in $p_x$ dà $t'(x, w) = T(p_x \times 1)(T(i_\ast)(w)) = T(i_x)(w)$.

Per $m \colon X \to T(Y)$ e $f \colon X \times Y \to T(Z)$, il programma `do let y ← m x; f x y` rappresenta l'applicazione
$$ x \mapsto \mu_Z\bigl(T(f)(t(x, m(x)))\bigr) . $$
L'applicazione $t$, detta strength, trasporta il contesto $x$ nel calcolo $m(x)$, così che $f$ possa usare sia $x$ sia $y$. Per la monade delle liste si tratta della concatenazione delle liste $f(x, y)$ per gli elementi $y$ di $m(x)$.
:::

::: solution exr:mnd-compute
`Algebras(Power{}, 3)` restituisce $6$ applicazioni. Per la @prop:mnd-power-set-algebras, un'algebra su $\{0, 1, 2\}$ è un reticolo completo con $a = \sup$. Un reticolo su $3$ elementi ha un elemento minimo $\sup \varnothing$ e un elemento massimo $\sup X$, e il terzo elemento sta in mezzo tra i due, quindi si tratta di una catena. Le catene su $3$ elementi distinti sono i $3! = 6$ ordini. La monade Maybe ha $3$ algebre, una per ogni scelta del punto base. La monade $\mathbb{Z}/3 \times -$ ha $3$ algebre, una per ogni omomorfismo $\mathbb{Z}/3 \to S_3$: quello banale e i due che mandano $1$ su un $3$-ciclo.
:::

::: solution exr:mnd-lean
Mathlib costruisce `adj.toMonad` con il funtore `F ⋙ G`, l'unità `adj.unit` e la moltiplicazione data da `G` applicata alla counità in `F.obj X`. Quindi entrambi gli enunciati valgono per definizione:

```lean
import Mathlib.CategoryTheory.Monad.Adjunction
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) : adj.toMonad.obj X = G.obj (F.obj X) :=
  rfl

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) :
    adj.toMonad.μ.app X = G.map (adj.counit.app (F.obj X)) :=
  rfl
```
:::
