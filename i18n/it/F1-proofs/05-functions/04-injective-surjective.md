---
title: Funzioni iniettive, suriettive e biiettive
source: content/F1-proofs/05-functions/04-injective-surjective.md
source_hash: "ae84a249"
translator: agent
reviewed_by: ""
---

In una classe di 30 studenti, ogni studente ha una sedia. Due studenti hanno la stessa sedia? Ogni sedia è occupata? La prima domanda chiede se la funzione «da studente a sedia» sia iniettiva, la seconda se sia suriettiva. Questa sezione definisce le due proprietà, mostra come dimostrarle e dimostra che la composizione le conserva.

## Funzioni iniettive

::: definition def:injective (Funzione iniettiva)
Una funzione $f \colon A \to B$ è **iniettiva** se elementi diversi di $A$ hanno valori diversi: per ogni $a, a' \in A$,
$$ f(a) = f(a') \implies a = a' . $$
Una funzione iniettiva è detta anche iniezione.
:::

La definizione usa il contronominale di «se $a \neq a'$ allora $f(a) \neq f(a')$». Le due forme dicono la stessa cosa, come nel Capitolo 3, ma la forma con le uguaglianze è più facile da usare. Fornisce uno schema per una dimostrazione.

- Per dimostrare che $f$ è iniettiva: siano $a, a' \in A$ con $f(a) = f(a')$ e deduci $a = a'$.
- Per dimostrare che $f$ non è iniettiva: trova due elementi $a \neq a'$ con $f(a) = f(a')$.

In un diagramma di frecce, $f$ è iniettiva quando nessun elemento di $B$ riceve due frecce.

::: example ex:fun-injective-linear (Una funzione lineare è iniettiva)
Sia $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 3x + 2$. Siano $x, x' \in \mathbb{R}$ con $f(x) = f(x')$. Allora $3x + 2 = 3x' + 2$, quindi $3x = 3x'$, quindi $x = x'$. Perciò $f$ è iniettiva.
:::

::: example ex:fun-square-not-injective (Il quadrato non è iniettivo sui reali)
Sia $g \colon \mathbb{R} \to \mathbb{R}$, $g(x) = x^2$. Allora $g(-1) = g(1) = 1$ e $-1 \neq 1$, quindi $g$ non è iniettiva. Invece la funzione $h \colon [0, \infty) \to \mathbb{R}$, $h(x) = x^2$, è iniettiva. Se $x, x' \geq 0$ e $x^2 = x'^2$, allora $0 = x^2 - x'^2 = (x - x')(x + x')$. Quindi $x = x'$ oppure $x + x' = 0$, e nel secondo caso $x = x' = 0$, poiché entrambi i numeri sono almeno 0.
:::

Il secondo esempio mostra che il dominio conta. La stessa formula dà una funzione iniettiva su un dominio più piccolo.

## Funzioni suriettive

::: definition def:surjective (Funzione suriettiva)
Una funzione $f \colon A \to B$ è **suriettiva** se ogni elemento di $B$ è un valore di $f$: per ogni $b \in B$ esiste un $a \in A$ tale che $f(a) = b$. In altre parole, l'immagine $f(A)$ è tutto $B$. Una funzione suriettiva è detta anche suriezione, o funzione su $B$.
:::

L'enunciato ha la forma «per ogni $b$ esiste $a$», e il Capitolo 2 ti dice come dimostrare un enunciato di questo tipo.

- Per dimostrare che $f$ è suriettiva: prendi un $b \in B$ arbitrario e trova un $a \in A$ con $f(a) = b$. Spesso trovi $a$ risolvendo l'equazione $f(a) = b$ rispetto a $a$, e poi controlli che questo $a$ sta in $A$ e che va bene.
- Per dimostrare che $f$ non è suriettiva: trova un $b \in B$ tale che $f(a) \neq b$ per ogni $a \in A$.

In un diagramma di frecce, $f$ è suriettiva quando ogni elemento di $B$ riceve almeno una freccia.

::: example ex:fun-surjective-linear (Risolvere rispetto all'ingresso)
Riprendiamo $f(x) = 3x + 2$ su $\mathbb{R}$ e sia $y \in \mathbb{R}$. Vogliamo un $x$ con $3x + 2 = y$. Risolvendo si ottiene $x = \tfrac{y - 2}{3}$. Questo è un numero reale, e $f(\tfrac{y - 2}{3}) = (y - 2) + 2 = y$. Quindi $f$ è suriettiva.
:::

::: example ex:fun-integers-maps (Due funzioni sui numeri interi)
1. $d \colon \mathbb{Z} \to \mathbb{Z}$, $d(n) = 2n$, è iniettiva, poiché $2n = 2n'$ dà $n = n'$. Non è suriettiva, perché la sua immagine è l'insieme dei numeri interi pari e non contiene $1$.
2. $q \colon \mathbb{Z} \to \mathbb{Z}$, $q(n) = \lfloor n / 2 \rfloor$, dove $\lfloor x \rfloor$ è il più grande numero intero minore o uguale a $x$. È suriettiva, poiché $q(2m) = m$ per ogni $m \in \mathbb{Z}$. Non è iniettiva, poiché $q(0) = q(1) = 0$.
:::

## Funzioni biiettive

::: definition def:bijective (Funzione biiettiva)
Una funzione è **biiettiva** se è sia iniettiva sia suriettiva. Una funzione biiettiva è detta anche biiezione, o corrispondenza biunivoca.
:::

Una biiezione $f \colon A \to B$ accoppia gli elementi di $A$ con gli elementi di $B$: ogni elemento di $B$ riceve esattamente una freccia. La funzione $f(x) = 3x + 2$ su $\mathbb{R}$ è una biiezione, per l'@ex:fun-injective-linear e l'@ex:fun-surjective-linear. La @fig:injective-surjective mostra i quattro casi che possono presentarsi.

::: figure fig:injective-surjective {fig=f1-injective-surjective width=1.0}
Quattro funzioni. (a) Iniettiva: nessun elemento a destra riceve due frecce, ma $b$ non ne riceve nessuna. (b) Suriettiva: ogni elemento a destra riceve una freccia, e $b$ ne riceve due. (c) Biiettiva: ogni elemento a destra riceve esattamente una freccia. (d) Né iniettiva né suriettiva.
:::

::: pitfall pit:fun-domain-codomain-matter
La domanda «$x \mapsto x^2$ è iniettiva?» non ha risposta finché non fissi il dominio e il codominio. Da $\mathbb{R}$ a $\mathbb{R}$ la regola non è né iniettiva né suriettiva. Da $[0, \infty)$ a $\mathbb{R}$ è iniettiva ma non suriettiva. Da $\mathbb{R}$ a $[0, \infty)$ è suriettiva ma non iniettiva. Da $[0, \infty)$ a $[0, \infty)$ è biiettiva.
:::

Per gli insiemi finiti le due proprietà dicono qualcosa sulle grandezze. Se $f \colon A \to B$ è iniettiva, i valori degli elementi di $A$ sono tutti diversi, quindi $B$ ha almeno $\lvert A \rvert$ elementi. Se $f$ è suriettiva, ogni elemento di $B$ è il valore di qualche elemento di $A$, quindi $A$ ha almeno $\lvert B \rvert$ elementi. Perciò una biiezione tra insiemi finiti esiste solo quando hanno lo stesso numero di elementi. Rovesciata, questa affermazione è il principio dei cassetti: se $\lvert A \rvert > \lvert B \rvert$, nessuna funzione da $A$ a $B$ è iniettiva. Il Capitolo 10 estende il confronto tra grandezze agli insiemi infiniti, usando le biiezioni come strumento.

## La composizione conserva le proprietà

::: proposition prop:comp-injective (Una composizione di iniezioni è iniettiva)
Se $f \colon A \to B$ e $g \colon B \to C$ sono iniettive, allora $g \circ f$ è iniettiva.
:::

::: proof
Siano $a, a' \in A$ con $(g \circ f)(a) = (g \circ f)(a')$, cioè $g(f(a)) = g(f(a'))$. Poiché $g$ è iniettiva, $f(a) = f(a')$. Poiché $f$ è iniettiva, $a = a'$.
:::

::: proposition prop:comp-surjective (Una composizione di suriezioni è suriettiva)
Se $f \colon A \to B$ e $g \colon B \to C$ sono suriettive, allora $g \circ f$ è suriettiva.
:::

::: proof
Sia $c \in C$. Poiché $g$ è suriettiva, esiste un $b \in B$ con $g(b) = c$. Poiché $f$ è suriettiva, esiste un $a \in A$ con $f(a) = b$. Allora $(g \circ f)(a) = g(f(a)) = g(b) = c$.
:::

Le due dimostrazioni procedono in direzioni opposte. La dimostrazione per le iniezioni parte da $C$ e risale fino ad $A$, usando prima $g$. La dimostrazione per le suriezioni parte anch'essa da $C$ e sceglie un elemento di $B$ e poi uno di $A$. Insieme, le due proposizioni danno il risultato per le biiezioni.

::: corollary cor:fun-comp-bijective (Una composizione di biiezioni è biiettiva)
Se $f \colon A \to B$ e $g \colon B \to C$ sono biiettive, allora $g \circ f$ è biiettiva.
:::

::: proof
Per la @prop:comp-injective la composizione è iniettiva, e per la @prop:comp-surjective è suriettiva.
:::

::: lean cor:fun-comp-bijective
:::

::: check chk:fun-inj-surj
1. Stabilisci se $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = x^3$, è iniettiva e se è suriettiva. Usa il fatto che ogni numero reale ha una radice cubica reale.
2. Stabilisci lo stesso per $g \colon \mathbb{N} \to \mathbb{N}$, $g(n) = n + 1$.
3. Esiste una funzione iniettiva da $\{1, 2, 3\}$ a $\{a, b\}$? Esiste una suriettiva?
:::
