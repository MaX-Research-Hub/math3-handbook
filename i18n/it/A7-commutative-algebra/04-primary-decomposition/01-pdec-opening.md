---
title: L'ideale $(x^2, xy)$
source: content/A7-commutative-algebra/04-primary-decomposition/01-pdec-opening.md
source_hash: "6eb19a77"
translator: agent
reviewed_by: ""
---

Sia $k$ un campo e $I = (x^2, xy)$ in $k[x, y]$. Entrambi i generatori sono multipli di $x$, e $x^2 \in I$, quindi $\operatorname{rad}(I) = (x)$ e $V(I)$ è la retta $x = 0$. Ma $I \neq (x)$: ogni termine di un elemento di $I$ ha grado almeno $2$, dunque $x \notin I$. L'@ex:prsp-embedded lascia una domanda aperta. Che cosa ricorda $I$ oltre alla retta?

## Due pezzi

La risposta è un'intersezione di due ideali:
$$ (x^2, xy) = (x) \cap (x^2, y) . $$ {#eq:pdec-opening}
Tutti e due i generatori appartengono a $(x)$ e a $(x^2, y)$, e questo dà un'inclusione. Per l'altra, sia $f \in (x) \cap (x^2, y)$ e scriviamo $f = xg$. Ogni elemento di $(x^2, y)$ diventa un multiplo di $x^2$ quando poniamo $y = 0$. Quindi $x \, g(x, 0)$ è un multiplo di $x^2$, e $g(x, 0)$ è un multiplo di $x$. Allora $g \in (x, y)$, e $f = xg \in (x^2, xy)$.

Il primo pezzo $(x)$ è primo: è l'ideale della retta. Il secondo pezzo $(x^2, y)$ è primario con radicale $(x, y)$, per la @def:noeth-primary. Il suo quoziente $k[x, y]/(x^2, y) \cong k[x]/(x^2)$ ha base $1, x$. Un polinomio $f$ appartiene a $(x^2, y)$ esattamente quando $f(0, 0) = 0$ e $\partial f / \partial x (0, 0) = 0$. Quindi il secondo pezzo è un punto nell'origine che ricorda una derivata, nella direzione dell'asse $x$.

Nel complesso, l'@eq:pdec-opening dice che $f \in I$ esattamente quando $f$ si annulla sulla retta $x = 0$ e la sua derivata trasversale alla retta si annulla nell'origine. Il punto aggiuntivo non aggiunge nulla alla retta come insieme, solo una condizione del primo ordine. I geometri lo chiamano un *punto immerso* (@fig:pdec-opening).

## Una seconda decomposizione

I pezzi non sono unici. Per ogni $a \in k$,
$$ (x^2, xy) = (x) \cap (x^2, y + ax) . $$ {#eq:pdec-opening-a}
Per vederlo, poniamo $y' = y + ax$. Allora $k[x, y] = k[x, y']$, e $xy' = xy + ax^2$, quindi $(x^2, xy') = (x^2, xy)$. Il ragionamento per l'@eq:pdec-opening, con $y'$ al posto di $y$, dà l'@eq:pdec-opening-a. L'ideale $(x^2, y + ax)$ è di nuovo primario con radicale $(x, y)$. Ora il punto spesso ricorda la derivata nella direzione $(1, -a)$, lungo la retta $y + ax = 0$ (@fig:pdec-two-decompositions).

Vanno bene tutte le direzioni che escono dalla retta, e solo quelle. La direzione $(0, 1)$ della retta stessa dà $(x, y^2)$, e $(x) \cap (x, y^2) = (x)$ perde la condizione. L'@exr:noeth-two-decompositions dà un'altra scelta, $(x) \cap (x, y)^2$, in cui il punto ricorda tutte e due le derivate.

::: figure fig:pdec-two-decompositions {fig=a7-pdec-two-decompositions width=0.95}
Due decomposizioni di $(x^2, xy)$. A sinistra, $(x) \cap (x^2, y)$: il punto spesso nell'origine punta lungo l'asse $x$. A destra, $(x) \cap (x^2, y + x)$: punta lungo la retta $y = -x$. La retta $x = 0$ è la stessa in entrambi i casi.
:::

## Che cosa resta invariato

Il @thm:noeth-lasker-noether dimostra che ogni ideale proprio di un anello noetheriano è un'intersezione finita di ideali primari. Il nostro esempio mostra che cosa una tale decomposizione può e non può dirci. In ogni decomposizione qui sopra:

1. ci sono due pezzi, con radicali $(x)$ e $(x, y)$;
2. il pezzo con radicale $(x)$ è $(x)$ stesso;
3. il pezzo con radicale $(x, y)$ cambia da una decomposizione all'altra.

Questo capitolo dimostra la forma generale dei primi due fatti, per le decomposizioni minimali di ideali di un anello noetheriano, e spiega il terzo. La @sec:pdec-first-uniqueness fissa i radicali, e la @sec:pdec-associated li trova dentro $A/I$. La @sec:pdec-embedded mostra che le componenti dei primi minimali sono uniche, mentre le altre possono non esserlo.

::: check chk:pdec-opening
1. Dimostra che $x^2 y^5 \in (x) \cap (x^2, y)$ e scrivilo come elemento di $(x^2, xy)$.
2. Dimostra che $x \notin (x) \cap (x^2, y + 3x)$.
3. È vero che $(x^2, xy) = (x) \cap (x^2, y^2)$?
:::
