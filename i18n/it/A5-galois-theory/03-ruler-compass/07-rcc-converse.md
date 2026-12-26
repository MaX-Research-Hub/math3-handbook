---
title: Dove il conteggio dei gradi si ferma
source: content/A5-galois-theory/03-ruler-compass/07-rcc-converse.md
source_hash: "5eb60043"
translator: agent
reviewed_by: ""
---

Il @thm:rcc-wantzel dà una condizione necessaria: un numero costruibile ha grado una potenza di 2. Ogni numero di grado 1 o 2 è costruibile, per la formula risolutiva dell'equazione di secondo grado. Il grado 4 è il primo caso in cui la condizione non basta.

## Un numero di grado 4 fuori da ogni torre

::: example ex:rcc-quartic (Un polinomio irriducibile di quarto grado)
Sia $f = x^4 - x - 1$. Ha una radice reale $\alpha \approx 1.2207$, poiché $f(1) = -1 < 0 < 13 = f(2)$. Mostriamo che $f$ è irriducibile su $\mathbb{Q}$.

Una radice razionale sarebbe $\pm 1$, e $f(1) = -1$, $f(-1) = 1$. Quindi $f$ non ha fattori di grado 1. Un fattore di grado 2 darebbe, per il lemma di Gauss (@thm:pring-gauss-lemma), una scomposizione $f = (x^2 + ax + b)(x^2 - ax + c)$ con $a, b, c \in \mathbb{Z}$: i due coefficienti di $x$ hanno somma 0, poiché $f$ non ha termine in $x^3$. Confrontando gli altri coefficienti,
$$ bc = -1, \qquad a(c - b) = -1, \qquad b + c - a^2 = 0 . $$
Da $bc = -1$, $\{b, c\} = \{1, -1\}$ e $b + c = 0$. Allora $a^2 = 0$, e $a(c - b) = 0 \neq -1$. Quindi una scomposizione così non esiste, e $f$ è irriducibile. La radice $\alpha$ ha grado 4 su $\mathbb{Q}$, una potenza di 2.
:::

Tuttavia $\alpha$ non è costruibile. Il motivo sta nelle simmetrie delle quattro radici di $f$. Il Capitolo 6 associa a $f$ il suo gruppo di Galois, un gruppo di permutazioni delle radici. Lì dimostriamo che un numero è costruibile esattamente quando il gruppo di Galois del suo polinomio minimo ha ordine una potenza di 2. Nel Capitolo 10 troviamo, con il discriminante $-283$ e una risolvente cubica, che il gruppo di Galois di $x^4 - x - 1$ è tutto $S_4$, di ordine 24. Poiché 24 non è una potenza di 2, $\alpha$ non è costruibile.

::: remark rem:rcc-why-degree-fails (Perché il grado non basta)
Supponi che $\alpha$ appartenga a una torre $\mathbb{Q} = K_0 \subset \dots \subset K_n$. La legge della torre dà $[\mathbb{Q}(\alpha) : \mathbb{Q}] \mid 2^n$, e nulla di più. Non è detto che la torre passi per $\mathbb{Q}(\alpha)$, né che $\mathbb{Q}(\alpha)$ contenga $K_1$. Per dimostrare che non esiste nessuna torre si devono esaminare tutti i campi per cui potrebbe passare. Sono i sottocampi del campo di spezzamento di $f$, e il teorema fondamentale del Capitolo 6 li elenca tramite i sottogruppi del gruppo di Galois.
:::

## Il criterio completo

Ecco dove porta la teoria. Servono i Capitoli 6 e 7.

1. Un numero $z$ algebrico su $\mathbb{Q}$ è costruibile esattamente quando il campo di spezzamento del suo polinomio minimo ha grado una potenza di 2 su $\mathbb{Q}$.
2. Il poligono regolare di $n$ lati è costruibile esattamente quando $n = 2^k p_1 \cdots p_r$ con $p_i$ primi di Fermat distinti, cioè esattamente quando $\varphi(n)$ è una potenza di 2.

Il punto 1 implica il @thm:rcc-wantzel, poiché il grado di $z$ divide il grado del campo di spezzamento. Per $\sqrt 2 + \sqrt 3$, il campo di spezzamento è $\mathbb{Q}(\sqrt 2, \sqrt 3)$ di grado 4, e il punto 1 concorda con la @prop:rcc-field. Per $x^4 - x - 1$ il campo di spezzamento ha grado 24.

::: pitfall pit:rcc-degree-four (Il grado 4 non garantisce nulla)
«Il grado è 4, quindi il numero è costruibile» è un errore comune. Il grado deve essere una potenza di 2, e deve esserlo anche il grado del campo di spezzamento. Per un polinomio irriducibile di quarto grado il campo di spezzamento può avere grado 4, 8, 12 o 24. Solo i gradi 4 e 8 permettono una costruzione.
:::

::: check chk:rcc-converse
1. Dimostra che $x^4 - x - 1$ ha esattamente due radici reali.
2. Una radice reale di $x^4 - 4x^2 + 2$ è costruibile? (Risolvi l'equazione come un'equazione di secondo grado in $x^2$.)
3. Ogni numero di grado 2 su $\mathbb{Q}$ è costruibile? Di grado 8?
:::
