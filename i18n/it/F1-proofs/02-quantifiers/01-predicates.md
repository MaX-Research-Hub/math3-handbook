---
title: Predicati e i loro domini
source: content/F1-proofs/02-quantifiers/01-predicates.md
source_hash: "b342d6bf"
translator: agent
reviewed_by: ""
---

Guarda la frase «$x > 3$». Non è un enunciato, perché non è né vera né falsa finché non conosci $x$. Ponendo $x = 5$ ottieni «$5 > 3$», che è vero. Ponendo $x = 2$ ottieni «$2 > 3$», che è falso. Quindi la frase è una macchina: le dai un numero e ti restituisce un enunciato. Il Capitolo 1 chiamava «frase aperta» una frase del genere. Ora le diamo un nome e un significato preciso.

::: definition def:predicate (Predicato)
Sia $D$ una raccolta di oggetti. Un **predicato** su $D$ è una frase $P(x)$ con una lettera $x$ tale che $P(a)$ è un enunciato per ogni oggetto $a$ di $D$. La raccolta $D$ è il dominio del predicato. L'**insieme di verità** di $P$ è la raccolta degli oggetti $a$ di $D$ per i quali $P(a)$ è vero.
:::

::: lean def:predicate
:::

Scriviamo $P(a)$ per l'enunciato che si ottiene mettendo $a$ al posto di $x$. La lettera in un predicato è un segnaposto. Il predicato «$x > 3$» e il predicato «$t > 3$» sono lo stesso predicato con un nome diverso per il posto.

::: example ex:quant-small-domain (Un predicato su un dominio piccolo)
Sia il dominio $D$ l'insieme dei numeri interi da 1 a 24 e sia $P(x)$ la frase «$x$ è primo». Allora $P(2)$, $P(3)$ e $P(23)$ sono veri, mentre $P(1)$, $P(9)$ e $P(24)$ sono falsi. L'insieme di verità di $P$ è
$$ 2, 3, 5, 7, 11, 13, 17, 19, 23 , $$
cioè i nove numeri primi fino a 24. La @fig:quant-truth-set li mostra in colore.
:::

::: figure fig:quant-truth-set {fig=f1-truth-set width=0.8}
Il dominio dei numeri interi da 1 a 24, un punto per ogni numero. I punti in colore formano l'insieme di verità del predicato «$x$ è primo»: i nove numeri per cui il predicato dà un enunciato vero.
:::

Il Capitolo 4 chiama una raccolta di questo tipo un insieme e scrive l'insieme di verità di $P$ su $D$ come $\{x \in D \mid P(x)\}$. In questo capitolo ci serve solo l'idea di raccolta e le parole «in $D$».

## Il dominio conta

Il dominio appartiene al predicato. La stessa frase può avere insiemi di verità diversi su domini diversi.

::: example ex:quant-domain-matters (Una frase, tre domini)
Sia $P(x)$ la frase «$2x = 1$».

1. Sul dominio $\mathbb{N}$ l'insieme di verità è vuoto: $2x$ è pari per ogni numero naturale $x$, e 1 è dispari.
2. Sul dominio $\mathbb{Z}$ l'insieme di verità è vuoto per lo stesso motivo.
3. Sul dominio $\mathbb{Q}$ l'insieme di verità contiene un solo numero, $\tfrac12$.

Ora sia $Q(x)$ la frase «$x^2 = 4$». Su $\mathbb{N}$ il suo insieme di verità contiene il numero 2 e nient'altro. Su $\mathbb{Z}$ sono i due numeri $2$ e $-2$.
:::

Quindi quando incontri una frase con una lettera, chiedi prima dove abita la lettera. Nell'algebra scolastica il dominio era spesso sottinteso: i numeri della retta dei numeri. In questo libro lo diciamo esplicitamente.

Equazioni e disuguaglianze sono predicati. Risolvere un'equazione significa trovare l'insieme di verità di un predicato. Quando risolvi $x^2 - 5x + 6 = 0$ su $\mathbb{R}$, scopri che l'insieme di verità è formato dai due numeri 2 e 3. Quando risolvi $x^2 + 1 = 0$ su $\mathbb{R}$, scopri che l'insieme di verità è vuoto.

## Predicati con due lettere

Una frase può avere più di una lettera. La frase «$x < y$» diventa un enunciato quando assegni valori sia a $x$ sia a $y$. La chiamiamo un predicato $P(x, y)$ a due lettere. Il suo dominio è la raccolta delle coppie $(a, b)$ con $a$ e $b$ nei domini delle lettere. Per esempio «$x < y$» su coppie di numeri naturali dà l'enunciato vero «$2 < 7$» per la coppia $(2, 7)$ e l'enunciato falso «$7 < 2$» per la coppia $(7, 2)$. L'ordine nella coppia conta.

Quando assegni un valore a una sola lettera, ottieni un predicato nell'altra lettera. Da «$x < y$» con $x = 2$ ottieni il predicato «$2 < y$» nella lettera $y$. Il suo insieme di verità su $\mathbb{N}$ è $3, 4, 5, \dots$. Questo passo è la fonte dei quantificatori annidati della @sec:nested-quantifiers.

I predicati si combinano con i connettivi. Se $P(x)$ e $Q(x)$ sono predicati su $D$, allora $P(x) \wedge Q(x)$, $P(x) \vee Q(x)$, $\neg P(x)$ e $P(x) \Rightarrow Q(x)$ sono anch'essi predicati su $D$. L'insieme di verità di $P(x) \wedge Q(x)$ è formato dagli oggetti che stanno in entrambi gli insiemi di verità. L'insieme di verità di $\neg P(x)$ è formato dagli oggetti di $D$ che non stanno nell'insieme di verità di $P$. Queste sono le figure della @fig:stmt-venn-connectives, in cui ora i dischi sono gli insiemi di verità di $P$ e $Q$.

::: check chk:quant-predicates
1. Sia $P(x)$ la frase «$x^2 < 10$». Determina il suo insieme di verità su $\mathbb{N}$ e su $\mathbb{Z}$.
2. Sia $P(x)$ la frase «$x$ è pari» e $Q(x)$ la frase «$x > 4$», sul dominio dei numeri interi da 1 a 10. Determina gli insiemi di verità di $P(x) \wedge Q(x)$ e di $P(x) \Rightarrow Q(x)$.
3. «$x + y = y + x$» è un predicato su coppie di numeri reali? Qual è il suo insieme di verità?
:::
