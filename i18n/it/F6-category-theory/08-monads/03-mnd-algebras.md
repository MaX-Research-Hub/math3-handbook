---
title: Algebre per una monade
source: content/F6-category-theory/08-monads/03-mnd-algebras.md
source_hash: "b0f62857"
translator: agent
reviewed_by: ""
---

Un elemento di $T(X)$ è un'espressione formale negli elementi di $X$: una lista, un sottoinsieme, un valore che può mancare. Un'algebra valuta queste espressioni in $X$. Questa sezione mostra che le algebre per la monade delle liste sono i monoidi, e che le algebre per la monade delle parti sono i reticoli completi.

## La definizione

::: definition def:mnd-algebra (Algebra per una monade)
Sia $(T, \eta, \mu)$ una monade su $\mathcal{C}$. Un'**algebra** per $T$ è una coppia $(X, a)$ formata da un oggetto $X$ e un morfismo $a \colon T(X) \to X$, l'applicazione di struttura, tale che
$$ a \circ \eta_X = 1_X , \qquad a \circ \mu_X = a \circ T(a) . $$
Un morfismo di algebre $f \colon (X, a) \to (Y, b)$ è un morfismo $f \colon X \to Y$ con $f \circ a = b \circ T(f)$.
:::

::: lean def:mnd-algebra
:::

La prima legge dice che valutare un singolo elemento restituisce l'elemento stesso. La seconda dice che possiamo valutare un'espressione annidata in due modi: appiattirla con $\mu_X$ e poi valutare, oppure valutare le espressioni interne e poi quella esterna. La @fig:mnd-algebra illustra entrambe le leggi per la somma su $\mathbb{Z}/3\mathbb{Z}$.

::: figure fig:mnd-algebra {fig=f6-mnd-algebra width=0.95}
Le due leggi di un'algebra per la monade delle liste, illustrate per il gruppo $\mathbb{Z}/3\mathbb{Z}$ con la somma come applicazione di struttura. L'applicazione di struttura $a$ manda una lista di elementi di $\mathbb{Z}/3\mathbb{Z}$ nella loro somma. A sinistra: la legge unitaria $a \circ \eta = 1$, sull'elemento $2$, che $\eta$ manda nella lista $[2]$. A destra: la legge associativa $a \circ \mu = a \circ T(a)$, sulla lista di liste $[[1, 2], [\,], [2, 2]]$. Con $T(a)$ le somme degli elementi danno $[0, 0, 1]$, e con $\mu$ la lista appiattita $[1, 2, 2, 2]$ dà somma $7 = 1$ in $\mathbb{Z}/3\mathbb{Z}$, quindi entrambi i cammini danno $1$. Il programma verifica la legge unitaria sui $3$ elementi e la legge associativa sulle $65641$ liste di liste con al massimo $3$ membri di lunghezza al massimo $3$.
:::

Seguono quattro esempi. Gli ultimi due sono dimostrati nell'@exr:mnd-maybe-algebras e nell'@exr:mnd-action-algebras.

1. *Algebre libere.* Per ogni oggetto $X$, la coppia $(T(X), \mu_X)$ è un'algebra. Le sue due leggi sono la legge unitaria sinistra e la legge associativa della monade. Per $f \colon X \to Y$, l'applicazione $T(f)$ è un morfismo di algebre $(T(X), \mu_X) \to (T(Y), \mu_Y)$, per naturalità di $\mu$.
2. *Elementi chiusi.* Per un operatore di chiusura $c$ su un insieme parzialmente ordinato, un'algebra è un elemento $x$ con $c(x) \le x$, quindi $c(x) = x$. Le algebre sono gli elementi chiusi. Nella @fig:mnd-closure sono i $5$ insiemi chiusi.
3. *Insiemi con punto.* Un'algebra per la monade Maybe è un'applicazione $a \colon X + 1 \to X$. La legge unitaria impone $a(x) = x$ per $x \in X$, quindi $a$ è determinata dal punto $a(\ast)$. Un morfismo di algebre è un'applicazione che conserva questi punti.
4. *Insiemi con un'azione.* Un'algebra per $G \times -$ è un'applicazione $a \colon G \times X \to X$ con $a(e, x) = x$ e $a(gh, x) = a(g, a(h, x))$. Questa è un'[[group-action|azione di gruppo]] di $G$ su $X$. Un morfismo di algebre è un'applicazione $f$ con $f(g x) = g f(x)$.

## Liste e monoidi

::: theorem thm:mnd-list-monoids (Le algebre per la monade delle liste sono i monoidi)
Sia $(X, a)$ un'algebra per la monade delle liste. Allora $X$ con l'unità $e = a([\,])$ e il prodotto $x y = a([x, y])$ è un monoide, e $a([x_1, \dots, x_n]) = x_1 x_2 \cdots x_n$. Ogni monoide si ottiene in questo modo da una sola algebra. I morfismi di algebre sono gli omomorfismi di monoidi.
:::

::: proof
La dimostrazione usa la legge associativa $a(\mu_X(L)) = a(T(a)(L))$ per liste di liste $L$, e la legge unitaria $a([x]) = x$. Prendiamo $L = [[x, y], [z]]$. Allora $\mu_X(L) = [x, y, z]$ e $T(a)(L) = [x y, z]$, quindi $a([x, y, z]) = (x y) z$. Per $L = [[x], [y, z]]$ gli stessi passi danno $a([x, y, z]) = x (y z)$. Quindi il prodotto è associativo. Per $L = [[\,], [x]]$ si ottiene $a([x]) = a([e, x])$, quindi $x = e x$. Allo stesso modo $L = [[x], [\,]]$ dà $x = x e$.

Per $n \ge 1$, prendiamo $L = [[x_1, \dots, x_{n-1}], [x_n]]$. La legge dà $a([x_1, \dots, x_n]) = a([x_1, \dots, x_{n-1}]) \, x_n$. Per induzione su $n$, $a$ manda ogni lista nel prodotto dei suoi elementi, con $e$ per la lista vuota. Quindi l'algebra è determinata dal suo monoide. L'@exr:mnd-list-monoids mostra che l'applicazione prodotto di un monoide soddisfa le due leggi.

Sia $f \colon (X, a) \to (Y, b)$ un morfismo di algebre. L'equazione $f \circ a = b \circ T(f)$ applicata a $[\,]$ e a $[x, y]$ dà $f(e) = e$ e $f(x y) = f(x) f(y)$. Viceversa, un omomorfismo di monoidi conserva i prodotti di $n$ elementi, quindi $f(a(w)) = b(T(f)(w))$ per ogni lista $w$.
:::

::: lean thm:mnd-list-monoids
:::

Quindi la categoria delle algebre per la monade delle liste è la categoria $\mathsf{Mon}$ dei monoidi, a meno di un isomorfismo di categorie. Seguono tre esempi.

1. $\mathbb{Z}/3\mathbb{Z}$ con l'addizione dà l'applicazione di struttura della @fig:mnd-algebra.
2. L'insieme $\{0, 1\}$ con la moltiplicazione dà l'applicazione che manda una lista in $1$ quando tutti i suoi elementi sono $1$. La lista vuota va in $1$.
3. Per un insieme $S$, l'algebra libera $(S^\ast, \mu_S)$ è il monoide libero, con la concatenazione come prodotto.

## Sottoinsiemi e reticoli completi

Per la monade delle parti, la legge associativa di un'algebra $a \colon \mathcal{P}(X) \to X$ si scrive
$$ a\Bigl(\bigcup \mathcal{A}\Bigr) = a(\{a(A) : A \in \mathcal{A}\}) $$
per ogni insieme $\mathcal{A}$ di sottoinsiemi di $X$. La legge unitaria si scrive $a(\{x\}) = x$.

::: proposition prop:mnd-power-set-algebras (Le algebre per la monade delle parti sono i reticoli completi) {lean="none: the order from the algebra map, the least upper bounds, the converse and the morphisms each need a separate argument with the associative law on families of sets, over 150 lines in all"}
Sia $(X, a)$ un'algebra per la monade delle parti. Poniamo $x \le y$ quando $a(\{x, y\}) = y$. Allora $\le$ è un ordine parziale su $X$, e $a(A)$ è l'estremo superiore di $A$, quindi $X$ è un reticolo completo. Viceversa, ogni reticolo completo con $a(A) = \sup A$ è un'algebra. I morfismi di algebre sono le applicazioni che conservano tutti gli estremi superiori.
:::

::: proof
Dimostriamo la prima parte. La relazione è riflessiva, poiché $a(\{x, x\}) = a(\{x\}) = x$. È antisimmetrica, poiché $x \le y$ e $y \le x$ danno $y = a(\{x, y\}) = x$. Per la transitività, siano $x \le y$ e $y \le z$. Applichiamo la legge associativa ai due insiemi $\{\{x, y\}, \{z\}\}$ e $\{\{x\}, \{y, z\}\}$, che hanno entrambi unione $\{x, y, z\}$:
$$ a(\{a(\{x, y\}), z\}) = a(\{x, y, z\}) = a(\{x, a(\{y, z\})\}) . $$
Il membro di sinistra è $a(\{y, z\}) = z$ e quello destro è $a(\{x, z\})$. Quindi $x \le z$.

Sia $A \subseteq X$. Per $x \in A$, l'insieme $\{\{x\}, A\}$ ha unione $A$, quindi $a(A) = a(\{x, a(A)\})$ e $x \le a(A)$. Sia $u$ un maggiorante di $A$. L'insieme $\{\{x, u\} : x \in A\} \cup \{\{u\}\}$ e l'insieme $\{A, \{u\}\}$ hanno entrambi unione $A \cup \{u\}$. Il primo dà $a(A \cup \{u\}) = a(\{u\}) = u$, poiché $a(\{x, u\}) = u$. Il secondo dà $a(A \cup \{u\}) = a(\{a(A), u\})$. Quindi $a(\{a(A), u\}) = u$, il che dice $a(A) \le u$. Quindi $a(A)$ è l'estremo superiore di $A$. Un insieme parzialmente ordinato in cui ogni sottoinsieme ha un estremo superiore è un reticolo completo (@prop:lim-complete-lattice). Il viceversa e i morfismi sono nell'@exr:mnd-power-set-algebras.
:::

La @fig:mnd-power-set è l'algebra libera su $\{a, b\}$: il reticolo $(\mathcal{P}(X), \subseteq)$ con l'unione come estremo superiore. Seguono tre esempi.

1. La catena $\{0 < 1 < 2\}$ con $a(A) = \max A$ e $a(\varnothing) = 0$ è un'algebra.
2. I sottoinsiemi chiusi di $\mathbb{R}$, ordinati per inclusione, formano un reticolo completo $X$. Il suo estremo superiore è la chiusura dell'unione, quindi $a(\mathcal{A}) = \overline{\bigcup \mathcal{A}}$ per un insieme $\mathcal{A}$ di insiemi chiusi.
3. La retta estesa $[-\infty, \infty]$ con $a(A) = \sup A$ e $a(\varnothing) = -\infty$ è un'algebra.

## Contare le algebre su un insieme finito

Per una monade su insiemi finiti, il pacchetto `monad` elenca le algebre su $\{0, \dots, n - 1\}$. La legge unitaria fissa $a$ sull'immagine di $\eta_X$, quindi solo gli altri valori di $a$ sono liberi.

::: algorithm alg:mnd-algebras (Algebre di una monade su un insieme finito)
1. sia $t = |T(X)|$ e poni $a(\eta_X(x)) = x$ per ogni $x \in X$
2. per ogni scelta degli altri valori di $a \colon T(X) \to X$
3. | calcola la tabella di $T(a) \colon T(T(X)) \to T(X)$
4. | se $a(\mu_X(s)) = a(T(a)(s))$ per ogni $s \in T(T(X))$, registra $a$
5. restituisci le applicazioni registrate
:::

::: lean alg:mnd-algebras
:::

Ci sono al massimo $n^{t - n}$ scelte nel passo 2, e ciascuna costa $O(|T(T(X))|)$ passi. Per la monade Maybe su $3$ punti questo trova le $3$ scelte di un punto base. Per la monade delle parti su $2$ punti trova i $2$ modi di ordinare l'insieme come catena. Per $\mathbb{Z}/2 \times -$ su $3$ punti trova le $4$ azioni di $\mathbb{Z}/2$ su un insieme di $3$ elementi. La monade delle liste è infinita, quindi la funzione `ListAlgebras` usa le liste di lunghezza al massimo $3$, e su $2$ punti trova i $4$ monoidi. Ecco il criterio del passo 4.

```go file=examples/F6/monad/monad.go region=algebras
Ta := T.Map(a, n) // T(a): T(T(X)) → T(X)
for s := range mu {
    if a[mu[s]] != a[Ta[s]] { // a ∘ μ = a ∘ T(a)
        return
    }
}
out = append(out, append([]int{}, a...))
```

::: check chk:mnd-algebras
1. Quale struttura di monoide su $\{0, 1, 2\}$ dà l'algebra per la monade delle liste con $a(w) = \max w$ e $a([\,]) = 0$?
2. Per la monade delle parti, $(\mathbb{N}, \max)$ è un'algebra, con $a(\varnothing) = 0$? Perché sì o perché no?
3. Dimostra che gli elementi chiusi di un operatore di chiusura sono chiusi rispetto agli estremi inferiori che esistono nell'insieme parzialmente ordinato.
:::
