---
title: Ideali e insiemi chiusi
source: content/A7-commutative-algebra/01-prime-spectrum/04-prsp-correspondence.md
source_hash: "9cd070be"
translator: agent
reviewed_by: ""
---

L'applicazione $I \mapsto V(I)$ manda gli ideali negli insiemi chiusi, e inverte le inclusioni. Ideali diversi possono dare lo stesso insieme chiuso, come mostra $V(I) = V(\operatorname{rad}(I))$. Per tornare indietro, si prendono gli elementi che si annullano su un insieme di punti. Per un sottoinsieme $Y$ di $\operatorname{Spec} A$ poniamo
$$ I(Y) = \bigcap_{\mathfrak{p} \in Y} \mathfrak{p} = \{ f \in A : f \in \mathfrak{p} \text{ per ogni } \mathfrak{p} \in Y \} , $$ {#eq:prsp-ideal-of-set}
con $I(\emptyset) = A$. Essendo un'intersezione di primi, $I(Y)$ è un ideale radicale. Se $Y \subseteq Y'$, allora $I(Y') \subseteq I(Y)$.

::: theorem thm:prsp-correspondence (Ideali radicali e insiemi chiusi)
Sia $A$ un anello.

1. Per ogni ideale $I$ di $A$, $I(V(I)) = \operatorname{rad}(I)$.
2. Per ogni sottoinsieme $Y$ di $\operatorname{Spec} A$, $V(I(Y))$ è la chiusura di $Y$.
3. Le applicazioni $I \mapsto V(I)$ e $Y \mapsto I(Y)$ sono biiezioni inverse tra gli ideali radicali di $A$ e i sottoinsiemi chiusi di $\operatorname{Spec} A$. Entrambe invertono le inclusioni.
:::

::: lean thm:prsp-correspondence
:::

Il punto 1 è il @cor:prsp-radical-primes detto con le parole nuove, poiché $I(V(I))$ è l'intersezione dei primi che contengono $I$. La dimostrazione dei punti 2 e 3 è nell'@exr:prsp-correspondence. Il punto 3 afferma che un ideale radicale è determinato dai punti su cui si annulla, e un insieme chiuso dagli elementi che si annullano su di esso. La @fig:prsp-correspondence mostra cinque ideali radicali di $k[x, y]$ e i loro insiemi chiusi.

::: figure fig:prsp-correspondence {fig=a7-prsp-correspondence width=0.95}
A sinistra: gli ideali radicali $(0) \subsetneq (xy) \subsetneq (x) \subsetneq (x, y) \subsetneq (1)$ di $k[x, y]$. A destra: i loro insiemi chiusi, disegnati con i loro punti reali: il piano intero, i due assi, la retta $x = 0$, l'origine e l'insieme vuoto. Ideali più grandi danno insiemi più piccoli.
:::

::: example ex:prsp-closure-point (La chiusura di un punto)
Per un punto solo, $I(\{\mathfrak{p}\}) = \mathfrak{p}$, quindi il punto 2 dà
$$ \overline{\{\mathfrak{p}\}} = V(\mathfrak{p}) = \{ \mathfrak{q} \in \operatorname{Spec} A : \mathfrak{p} \subseteq \mathfrak{q} \} . $$ {#eq:prsp-closure-point}
Quindi $\mathfrak{q}$ appartiene alla chiusura di $\mathfrak{p}$ esattamente quando $\mathfrak{q} \supseteq \mathfrak{p}$. Il primo più grande è il punto più speciale. In $\operatorname{Spec}\mathbb{Z}$ la chiusura di $(0)$ è tutto lo spazio, e ogni $(p)$ è chiuso. In $\operatorname{Spec}\mathbb{Z}[x]$ la chiusura di $(p)$ è la fibra $V(p)$, e la chiusura di $(x^2 + 1)$ è la curva della @fig:prsp-opening, con tutti i suoi punti chiusi.
:::

L'insieme $\{\mathfrak{p}\}$ è chiuso esattamente quando $V(\mathfrak{p}) = \{\mathfrak{p}\}$, cioè quando nessun primo è più grande di $\mathfrak{p}$. Se $\mathfrak{p}$ è massimale, ciò vale. Se $\mathfrak{p}$ non è massimale, esso è contenuto in un ideale massimale $\mathfrak{m} \ne \mathfrak{p}$ (@prop:rquo-maximal-exists), e $\mathfrak{m} \in V(\mathfrak{p})$. Quindi i punti chiusi di $\operatorname{Spec} A$ sono gli ideali massimali. Ogni insieme chiuso non vuoto $V(I)$ contiene un punto chiuso, poiché $I$ è contenuto in un ideale massimale.

## Prodotti e idempotenti

Siano $A$ e $B$ anelli e $C = A \times B$ il loro prodotto (@def:rcrt-product-ring). Poniamo $e = (1, 0)$, così che $1 - e = (0, 1)$ e $e(1 - e) = 0$. Un primo di $C$ contiene $e(1 - e) = 0$, quindi contiene esattamente uno tra $e$ e $1 - e$, poiché $e + (1 - e) = 1$. Ora $1 - e$ genera $0 \times B$, e $C/(0 \times B) \cong A$. Per la @prop:prsp-functorial i primi che contengono $1 - e$ formano una copia di $\operatorname{Spec} A$, cioè i primi $\mathfrak{p} \times B$. Allo stesso modo $V(e)$ è una copia di $\operatorname{Spec} B$. Quindi
$$ \operatorname{Spec}(A \times B) = V(1 - e) \cup V(e) , \qquad V(1 - e) \cap V(e) = \emptyset . $$ {#eq:prsp-spec-product}
Le due parti sono chiuse, e poiché ciascuna è il complementare dell'altra sono anche aperte. Quindi lo spettro di un prodotto è l'unione disgiunta dei due spettri.

Il viceversa passa per gli idempotenti (@def:rng-idempotent). Un anello con un idempotente $e \neq 0, 1$ è il prodotto $A/(1 - e) \times A/(e)$ di due anelli non nulli (@prop:rcrt-idempotent-split), quindi il suo spettro si spezza in due pezzi. La proposizione seguente afferma che ogni divisione dello spettro in due pezzi proviene da un idempotente.

::: proposition prop:prsp-idempotents (Gli idempotenti e le parti dello spettro)
Sia $A$ un anello. L'applicazione $e \mapsto V(1 - e)$ è una biiezione dagli idempotenti di $A$ ai sottoinsiemi di $\operatorname{Spec} A$ che sono sia aperti sia chiusi. Quindi per $A \neq 0$, $\operatorname{Spec} A$ è connesso, cioè non è l'unione di due insiemi chiusi non vuoti e disgiunti, esattamente quando $0$ e $1$ sono i soli idempotenti di $A$.
:::

::: lean prop:prsp-idempotents
:::

L'insieme $V(1 - e)$ è l'insieme $D(e)$, poiché un primo contiene esattamente uno tra $e$ e $1 - e$. Quindi è aperto e chiuso. La dimostrazione che ogni insieme aperto e chiuso si ottiene una sola volta è nell'@exr:prsp-idempotents. Il suo passo principale usa il teorema cinese dei resti (@thm:rcrt-crt).

::: example ex:prsp-z12-idempotents (I due pezzi di $\operatorname{Spec}\mathbb{Z}/12$)
Gli idempotenti di $\mathbb{Z}/12$ sono $0, 1, 4, 9$ (@prop:rcrt-idempotents-zn). L'elemento $4$ è $0$ modulo $2$ e $1$ modulo $3$. Quindi $4 \in (2)$ e $4 \notin (3)$, e $D(4) = \{(3)\}$. Allo stesso modo $D(9) = \{(2)\}$, e $D(0) = \emptyset$, $D(1) = \operatorname{Spec}\mathbb{Z}/12$. Questi sono i quattro insiemi aperti e chiusi dello spazio a due punti con la topologia discreta. Corrispondono a $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$.
:::

Lo spettro non vede i nilpotenti: $A$ e $A/\operatorname{nil}(A)$ hanno lo stesso spettro (@exr:prsp-dual-numbers), come $\mathbb{Z}/12$ e $\mathbb{Z}/6$. Il Capitolo 2 associa a ogni punto un anello locale, che li vede.

::: check chk:prsp-correspondence
1. Trova la chiusura del punto $(x - y)$ in $\operatorname{Spec}\mathbb{C}[x, y]$. Contiene $(x - 1, y - 1)$?
2. Trova l'ideale radicale di $\mathbb{Z}$ che corrisponde all'insieme chiuso $\{(2), (5)\}$.
3. Trova gli idempotenti di $\mathbb{Z}/30$ e gli insiemi aperti e chiusi di $\operatorname{Spec}\mathbb{Z}/30$.
:::
