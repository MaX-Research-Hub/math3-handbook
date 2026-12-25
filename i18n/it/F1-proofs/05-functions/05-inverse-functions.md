---
title: Funzioni inverse
source: content/F1-proofs/05-functions/05-inverse-functions.md
source_hash: "d90e3c46"
translator: agent
reviewed_by: ""
---

La funzione $f(x) = 3x + 2$ moltiplica per 3 e poi aggiunge 2. Per tornare indietro, sottrai 2 e poi dividi per 3. La funzione $g(y) = \tfrac{y - 2}{3}$ che fa questo è l'inversa di $f$. Questa sezione si chiede quali funzioni si possano annullare, e la risposta è: esattamente le biiezioni.

## L'inversa di una funzione

::: definition def:inverse-function (Funzione inversa)
Sia $f \colon A \to B$. Una funzione $g \colon B \to A$ è una **funzione inversa** di $f$ se
$$ g \circ f = \operatorname{id}_A \qquad\text{e}\qquad f \circ g = \operatorname{id}_B , $$
cioè $g(f(a)) = a$ per ogni $a \in A$ e $f(g(b)) = b$ per ogni $b \in B$. Una funzione che ammette un'inversa si dice invertibile.
:::

Sono necessarie entrambe le equazioni. La prima dice che $g$ annulla $f$. La seconda dice che $f$ annulla $g$. Per $f(x) = 3x + 2$ e $g(y) = \tfrac{y - 2}{3}$ verifichiamo entrambe:
$$ g(f(x)) = \frac{(3x + 2) - 2}{3} = x, \qquad f(g(y)) = 3 \cdot \frac{y - 2}{3} + 2 = y . $$

Una funzione ha al più un'inversa. Supponiamo che $g$ e $h$ siano inverse di $f$. Allora, per la @prop:fun-comp-assoc,
$$ g = g \circ \operatorname{id}_B = g \circ (f \circ h) = (g \circ f) \circ h = \operatorname{id}_A \circ h = h . $$
Possiamo quindi parlare dell'inversa, e la scriviamo $f^{-1}$. Le funzioni $f$ e $f^{-1}$ si annullano a vicenda, quindi $f$ è l'inversa di $f^{-1}$, e $(f^{-1})^{-1} = f$.

## Inverse e biiezioni

::: theorem thm:bijective-iff-inverse (Una funzione è invertibile esattamente quando è biiettiva)
Una funzione $f \colon A \to B$ ha una funzione inversa se e solo se $f$ è biiettiva.
:::

::: proof
Supponiamo prima che $f$ abbia un'inversa $g$. Per dimostrare che $f$ è iniettiva, sia $f(a) = f(a')$. Applichiamo $g$ a entrambi i membri: $g(f(a)) = g(f(a'))$, quindi $a = a'$. Per dimostrare che $f$ è suriettiva, sia $b \in B$. Allora $a = g(b)$ è un elemento di $A$ con $f(a) = f(g(b)) = b$. Quindi $f$ è biiettiva.

Ora supponi che $f$ sia biiettiva. Sia $b \in B$. Poiché $f$ è suriettiva, esiste un $a \in A$ con $f(a) = b$. Poiché $f$ è iniettiva, esiste un solo tale $a$: se $f(a) = b = f(a')$, allora $a = a'$. Quindi la regola che manda $b$ nell'unico elemento $a \in A$ con $f(a) = b$ assegna a ogni $b \in B$ esattamente un elemento di $A$. Essa definisce una funzione $g \colon B \to A$. Per definizione, $f(g(b)) = b$ per ogni $b \in B$. Per ogni $a \in A$, l'elemento $g(f(a))$ è l'unico elemento che $f$ manda in $f(a)$. Poiché $a$ stesso è un tale elemento, $g(f(a)) = a$. Quindi $g$ è un'inversa di $f$.
:::

::: lean thm:bijective-iff-inverse
:::

La dimostrazione ti dice anche come trovare l'inversa: risolvi $f(a) = b$ rispetto ad $a$. Quando l'equazione ha esattamente una soluzione per ogni $b$, la soluzione è $f^{-1}(b)$. Questo spiega la notazione della @def:preimage. Quando $f$ è una biiezione, la controimmagine $f^{-1}(\{b\})$ è l'insieme $\{f^{-1}(b)\}$ con un elemento. Quindi i due significati di $f^{-1}$ coincidono.

::: example ex:fun-inverse-root (La radice quadrata come inversa)
La funzione $h \colon [0, \infty) \to [0, \infty)$, $h(x) = x^2$, è biiettiva per il @pit:fun-domain-codomain-matter. La sua inversa è $h^{-1}(y) = \sqrt{y}$. Infatti, $\sqrt{x^2} = x$ per $x \geq 0$ e $(\sqrt{y})^2 = y$ per $y \geq 0$. Su tutto $\mathbb{R}$ la prima equazione non vale: $\sqrt{(-3)^2} = 3$.
:::

Se $f \colon \mathbb{R} \to \mathbb{R}$ o una sua parte ha un'inversa, il grafico di $f^{-1}$ è il grafico di $f$ riflesso rispetto alla retta $y = x$. Un punto $(a, b)$ appartiene al grafico di $f$ quando $b = f(a)$, cioè quando $a = f^{-1}(b)$, cioè quando $(b, a)$ appartiene al grafico di $f^{-1}$. La riflessione rispetto a $y = x$ scambia le due coordinate. La @fig:inverse-mirror mostra questo per il quadrato e la radice quadrata.

::: figure fig:inverse-mirror {fig=f1-inverse-mirror width=0.5}
Il grafico di $y = x^2$ per $0 \leq x \leq 2$ e il grafico della sua inversa $y = \sqrt{x}$. Il punto $(1.5, 2.25)$ del primo grafico e il punto $(2.25, 1.5)$ del secondo sono simmetrici rispetto alla retta tratteggiata $y = x$.
:::

::: proposition prop:fun-inverse-composite (L'inversa di una composizione)
Se $f \colon A \to B$ e $g \colon B \to C$ sono biiettive, allora $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$.
:::

::: proof
La composizione $g \circ f$ è biiettiva per il @cor:fun-comp-bijective, quindi ha un'inversa. Verifichiamo che $f^{-1} \circ g^{-1}$ soddisfa entrambe le equazioni della @def:inverse-function. Per associatività,
$$ (f^{-1} \circ g^{-1}) \circ (g \circ f) = f^{-1} \circ (g^{-1} \circ g) \circ f = f^{-1} \circ \operatorname{id}_B \circ f = f^{-1} \circ f = \operatorname{id}_A , $$
e nello stesso modo $(g \circ f) \circ (f^{-1} \circ g^{-1}) = \operatorname{id}_C$. Poiché l'inversa è unica, è $f^{-1} \circ g^{-1}$.
:::

Ti metti i calzini e poi le scarpe. Per annullare questa operazione, ti togli prima le scarpe e poi i calzini. L'ordine si inverte, come nella proposizione.

## Inverse sinistre e destre

Una funzione che non è biiettiva non ha inversa. Però può averne una che la annulla da un solo lato.

::: definition def:left-inverse (Inverse sinistre e destre)
Sia $f \colon A \to B$. Una funzione $g \colon B \to A$ è un'**inversa sinistra** di $f$ se $g \circ f = \operatorname{id}_A$. Una funzione $h \colon B \to A$ è un'**inversa destra** di $f$ se $f \circ h = \operatorname{id}_B$.
:::

La parola «sinistra» si riferisce alla posizione di $g$ in $g \circ f$. Una funzione inversa è un'inversa sinistra e un'inversa destra allo stesso tempo.

::: proposition prop:left-inverse-injective (Inverse unilaterali)
Sia $f \colon A \to B$.

1. Se $f$ ha un'inversa sinistra, allora $f$ è iniettiva.
2. Se $f$ ha un'inversa destra, allora $f$ è suriettiva.
:::

::: proof
1. Sia $g$ un'inversa sinistra, e sia $f(a) = f(a')$. Allora $a = g(f(a)) = g(f(a')) = a'$.
2. Sia $h$ un'inversa destra, e sia $b \in B$. Allora $a = h(b)$ soddisfa $f(a) = f(h(b)) = b$.
:::

Sono le due metà della prima parte della dimostrazione del @thm:bijective-iff-inverse. I viceversa valgono anch'essi, con una condizione e un'idea nuova. La @fig:left-right-inverse mostra entrambi i casi.

::: figure fig:left-right-inverse {fig=f1-left-right-inverse width=0.95}
(a) Un'iniezione $f$ (nero) e un'inversa sinistra $g$ (colore). La funzione $g$ rimanda $f(1) = a$ a 1 e $f(2) = b$ a 2, e rimanda l'elemento $c$, che non è un valore di $f$, a 1. (b) Una suriezione $f$ (nero) e un'inversa destra $h$ (colore). Per ogni elemento di $B$, la funzione $h$ sceglie un elemento che $f$ manda in quell'elemento: $h(b) = 3$, anche se andrebbe bene anche $h(b) = 2$.
:::

Sia $f \colon A \to B$ iniettiva, e supponiamo che $A$ abbia almeno un elemento $a_0$. Costruiamo un'inversa sinistra $g$. Per $b$ nell'immagine di $f$, esiste esattamente un $a$ con $f(a) = b$, e poniamo $g(b) = a$. Per $b$ fuori dall'immagine, poniamo $g(b) = a_0$. Allora $g(f(a)) = a$ per ogni $a \in A$. L'elemento $a_0$ serve per gli elementi fuori dall'immagine, e la condizione $A \neq \varnothing$ lo garantisce. (La funzione vuota da $\varnothing$ a $B$ è iniettiva, ma per $B \neq \varnothing$ non esiste alcuna funzione da $B$ a $\varnothing$.)

Sia $f \colon A \to B$ suriettiva. Per un'inversa destra $h$, dobbiamo scegliere per ogni $b \in B$ un elemento $h(b)$ dell'insieme non vuoto $f^{-1}(\{b\})$. Quando $B$ è finito, facciamo le scelte una alla volta. Quando $B$ è infinito, dobbiamo fare infinite scelte contemporaneamente, e i consueti assiomi degli insiemi non dimostrano che ciò sia possibile senza un assioma aggiuntivo. Questo assioma aggiuntivo è l'assioma della scelta: per ogni famiglia di insiemi non vuoti, esiste una funzione che sceglie un elemento da ogni insieme. L'@exr:fun-right-inverse-choice ti chiede di costruire l'inversa destra con esso.

::: check chk:fun-inverses
1. Trova l'inversa di $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 5 - 2x$, e verifica entrambe le equazioni della @def:inverse-function.
2. Sia $f \colon \{1, 2\} \to \{a, b, c\}$ con $f(1) = c$ e $f(2) = a$. Trova due inverse sinistre diverse di $f$. Perché $f$ non ha inversa destra?
3. Sia $f \colon \mathbb{R} \to \mathbb{R}$ una biiezione. Quanto vale $(f^{-1} \circ f)(7)$? Quanto vale $f^{-1}(f^{-1}(f(f(7))))$?
:::
