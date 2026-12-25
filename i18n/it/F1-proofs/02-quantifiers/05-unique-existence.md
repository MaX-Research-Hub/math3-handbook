---
title: Esistenza unica
source: content/F1-proofs/02-quantifiers/05-unique-existence.md
source_hash: "fb94a362"
translator: agent
reviewed_by: ""
---

L'equazione $2x + 1 = 7$ ha una soluzione in $\mathbb{R}$, cioè $x = 3$. Si può dire di più: ne ha esattamente una. L'equazione $x^2 = 4$ ha anch'essa una soluzione in $\mathbb{R}$, ma ne ha due. La matematica spesso ha bisogno di dire «esattamente una», per esempio quando parla «della» soluzione di un'equazione o «del» elemento massimo. I due quantificatori della @sec:for-all-there-exists possono dirlo.

::: definition def:unique-existence (Esistenza unica)
Sia $P(x)$ un predicato su un dominio $D$. L'enunciato $\exists! \, x \, P(x)$, che si legge «esiste esattamente un $x$ tale che $P(x)$», significa
$$ \exists x \, \bigl( P(x) \wedge \forall y \, (P(y) \Rightarrow y = x) \bigr) . $$
È vero quando l'insieme di verità di $P$ contiene esattamente un oggetto. Chiamiamo questo enunciato **esistenza unica** di un $x$ tale che $P(x)$.
:::

::: lean def:unique-existence
:::

La definizione ha due parti. Il testimone $x$ ha la proprietà $P$, e ogni $y$ con la proprietà $P$ è uguale a $x$. Quindi c'è un oggetto con la proprietà, e non ce n'è un secondo. La @fig:quant-unique-point mostra i tre casi che possono verificarsi per un insieme di verità: nessun oggetto, esattamente un oggetto e più di uno.

::: figure fig:quant-unique-point {fig=f1-unique-point width=1}
Tre predicati sulla retta dei numeri, con i loro insiemi di verità in colore. (a) $x^2 = -1$: nessun punto, quindi $\exists$ e $\exists!$ non valgono. (b) $2x + 1 = 7$: esattamente un punto, quindi $\exists!$ vale. (c) $x^2 = 4$: due punti, quindi $\exists$ vale e $\exists!$ non vale.
:::

## Esistenza e unicità

Una dimostrazione di $\exists! \, x \, P(x)$ ha due passi, ed è meglio scriverli separatamente.

1. Esistenza: trova un $a$ con $P(a)$.
2. Unicità: supponi che $P(b)$ e $P(c)$ siano entrambi veri, e dimostra che $b = c$.

Il secondo passo usa una seconda forma della definizione: $\exists! \, x \, P(x)$ ha lo stesso valore di verità di
$$ \exists x \, P(x) \; \wedge \; \forall b \, \forall c \, \bigl( P(b) \wedge P(c) \Rightarrow b = c \bigr) . $$
La prima parte dice che esiste almeno un oggetto con la proprietà. La seconda parte dice che due oggetti con la proprietà sono sempre lo stesso oggetto, quindi ce n'è al più uno. Nell'@exr:quant-unique-forms dimostri che le due forme coincidono.

::: example ex:quant-unique-linear (Esattamente una soluzione)
Dimostriamo $\exists! \, x \in \mathbb{R}, \; 2x + 1 = 7$.

1. Esistenza: $x = 3$ dà $2 \cdot 3 + 1 = 7$.
2. Unicità: supponi $2b + 1 = 7$ e $2c + 1 = 7$. Allora $2b + 1 = 2c + 1$, quindi $2b = 2c$, e quindi $b = c$.

Quindi l'equazione ha esattamente una soluzione reale.
:::

::: example ex:quant-unique-domain (Il dominio decide di nuovo)
L'enunciato $\exists! \, x \in \mathbb{R}, \; x^2 = 4$ è falso, poiché 2 e $-2$ sono due soluzioni diverse. L'enunciato $\exists! \, x \in \mathbb{N}, \; x^2 = 4$ è vero. Esistenza: $2^2 = 4$. Unicità: se $b^2 = 4$ e $c^2 = 4$ con $b, c \ge 0$, allora $(b - c)(b + c) = b^2 - c^2 = 0$. Quindi $b = c$, oppure $b + c = 0$, e nel secondo caso $b = c = 0$, poiché nessuno dei due è negativo.
:::

## Non esattamente una

La negazione di $\exists! \, x \, P(x)$ segue dalla seconda forma e dalle regole di questo capitolo. Dice: non esiste alcun $x$ con $P(x)$, oppure esistono due oggetti diversi $b \ne c$ con $P(b)$ e $P(c)$. Questi sono i pannelli (a) e (c) della @fig:quant-unique-point. Quindi per dimostrare che un'equazione non ha esattamente una soluzione, dimostri che non ne ha nessuna, oppure trova due.

Anche l'unicità senza l'esistenza è un enunciato comune. «C'è al più un $x$ con $P(x)$» è la seconda parte della seconda forma, senza la prima parte: $\forall b \, \forall c, \; P(b) \wedge P(c) \Rightarrow b = c$. È vero quando l'insieme di verità è vuoto, come nel pannello (a).

::: pitfall pit:quant-uniqueness-one-solution (L'unicità non è un secondo esempio)
Per dimostrare l'unicità, non basta verificare che un secondo tentativo non riesce. Il fatto che $x = 4$ non risolva $2x + 1 = 7$ non dice nulla su $x = 3.5$ o $x = \pi$. Devi prendere due soluzioni arbitrarie $b$ e $c$, senza supporre nulla sul loro valore, e dimostrare $b = c$.
:::

::: check chk:quant-unique
1. Dimostra $\exists! \, x \in \mathbb{R}, \; 5x - 2 = 13$.
2. È vero $\exists! \, x \in \mathbb{Z}, \; x^2 < 1$? E $\exists! \, x \in \mathbb{Z}, \; x^2 < 2$?
3. Scrivi in parole che cosa significa che $\exists! \, n \in \mathbb{N}, \; P(n)$ è falso.
:::
