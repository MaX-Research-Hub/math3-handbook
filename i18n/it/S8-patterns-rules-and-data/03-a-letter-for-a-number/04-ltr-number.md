---
title: Una lettera è un numero
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/04-ltr-number.md
source_hash: "d2abfa60"
translator: agent
reviewed_by: ""
---

La lettera in una regola è sempre un numero. Non è una cosa. La @fig:ltr-legs mostra dei tavoli e le loro gambe. Ogni tavolo ha 4 gambe. Sia $t$ il numero di tavoli. Allora il numero di gambe è $4t$.

::: figure fig:ltr-legs {fig=s8-ltr-legs width=1}
Tavoli e gambe. 1 tavolo ha 4 gambe, 2 tavoli hanno 8 gambe, 3 tavoli hanno 12 gambe. Con $t$ tavoli ci sono $4t$ gambe.
:::

Qui $t$ è il numero di tavoli, per esempio 3, non un tavolo. «$4t$» è il numero di gambe: con $t = 3$ è 12. Non significa «4 tavoli».

::: example ex:ltr-any-letter (Va bene qualsiasi lettera)
La regola delle gambe può usare qualsiasi lettera: $4t$, $4n$ o $4k$. Ognuna dice «4 volte il numero di tavoli». Di solito si sceglie una lettera che aiuta a ricordare che cosa conta il numero, come $t$ per il numero di tavoli.
:::

::: pitfall pit:ltr-thing (Una lettera letta come una cosa)
In un negozio, una penna costa 3. Ben scrive «$3p$» e lo legge come «3 penne». Ma in una regola $p$ deve essere un numero. Se $p$ è il numero di penne, allora $3p$ è il prezzo da pagare: con $p = 4$ penne, $3p = 12$. Di' sempre quale numero rappresenta la lettera: «$p$ è il numero di penne».
:::

::: example ex:ltr-two-letters (Due numeri che cambiano insieme)
Nella @fig:ltr-legs, il numero di tavoli e il numero di gambe cambiano insieme. Lan scrive $t$ per il numero di tavoli e $L$ per il numero di gambe. Allora la regola è $L = 4t$. Con $t = 6$, $L = 24$.
:::

::: example ex:ltr-chairs (Sedie intorno ai tavoli)
Dei tavoli quadrati sono in fila. Ogni tavolo ha una sedia sopra e una sedia sotto, e c'è una sedia a ogni capo della fila. Con $t$ tavoli ci sono $2t + 2$ sedie. Con $t = 1$: 4 sedie. Con $t = 10$: 22 sedie.
:::

::: check chk:ltr-number
1. Un ragno ha 8 zampe. Scrivi una regola per le zampe di $s$ ragni. Quante zampe hanno 7 ragni?
2. Una scatola contiene 6 uova. Che cosa rappresenta $6b$, se $b$ è il numero di scatole? Calcola con $b = 5$.
3. Ben scrive «$5c$ significa 5 gatti». Spiega che cosa c'è di sbagliato e scrivi che cosa potrebbe significare $5c$.
:::
