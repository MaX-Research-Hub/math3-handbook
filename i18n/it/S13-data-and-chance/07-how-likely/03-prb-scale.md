---
title: Da 0 a 1
source: content/S13-data-and-chance/07-how-likely/03-prb-scale.md
source_hash: "9fc9b91f"
translator: agent
reviewed_by: ""
---

In S8 hai collocato gli eventi su una scala di probabilità, dall'impossibile al certo. Leo lancia un dado e considera cinque eventi: A, esce 7; B, esce 6; C, esce un numero pari; D, esce un numero minore di 6; E, esce un numero minore di 7. L'evento A non si verifica mai, mentre E si verifica sempre. Gli altri tre stanno in mezzo. Con le probabilità tutti e cinque gli eventi trovano posto su un'unica retta, ognuno con il suo numero.

## Eventi impossibili ed eventi certi

::: definition def:prb-impossible-certain (Evento impossibile ed evento certo) {lean="none: the school names for the empty event and the event of all outcomes of a finite experiment"}
Un evento che non contiene nessuno degli esiti di un esperimento è un **evento impossibile**. Un evento che contiene tutti gli esiti è un **evento certo**.
:::

Con un dado, «esce 7» è un evento impossibile, e «esce un numero minore di 7» è un evento certo. Il teorema che segue dà le loro probabilità e mostra che ogni altra probabilità sta tra queste due.

::: theorem thm:prb-zero-one (Ogni probabilità è un numero da 0 a 1)
Prendi un esperimento con esiti equiprobabili e un evento A. Allora
$$0 \leq P(A) \leq 1.$$
Inoltre, $P(A) = 0$ esattamente quando A è un evento impossibile, e $P(A) = 1$ esattamente quando A è un evento certo.
:::

::: proof
Sia $n$ il numero di tutti gli esiti e sia $a$ il numero di esiti in A. L'evento A contiene alcuni degli esiti, quindi $a$ è un numero intero da 0 a $n$: $0 \leq a \leq n$. Dividiamo per il numero positivo $n$: $0 \leq \tfrac{a}{n} \leq 1$, cioè $0 \leq P(A) \leq 1$. La frazione $\tfrac{a}{n}$ vale 0 esattamente quando $a = 0$, cioè quando A non contiene nessun esito. Vale 1 esattamente quando $a = n$, cioè quando A contiene tutti gli esiti.
:::

Quindi le probabilità stanno tutte su una retta da 0 a 1. La @fig:prb-scale mostra su questa retta i cinque eventi del dado di Leo. Le parole di S8 corrispondono a zone della retta. Un evento improbabile ha probabilità minore di $\tfrac{1}{2}$, e un evento probabile ha probabilità maggiore di $\tfrac{1}{2}$. Una possibilità su due vale esattamente $\tfrac{1}{2}$.

::: figure fig:prb-scale {fig=s13-prb-scale width=0.95}
I cinque eventi del lancio di un dado sulla retta delle probabilità. A (esce 7) è a 0 e B (esce 6) è a $\tfrac{1}{6}$. C (esce un numero pari) è a $\tfrac{1}{2}$, D (minore di 6) è a $\tfrac{5}{6}$ ed E (minore di 7) è a 1.
:::

::: example ex:prb-five (I cinque eventi del dado)
Il dado ha 6 esiti equiprobabili. L'evento A non ne contiene nessuno, quindi $P(A) = \tfrac{0}{6} = 0$. B ne contiene uno, il 6, quindi $P(B) = \tfrac{1}{6}$. C contiene 2, 4 e 6, quindi $P(C) = \tfrac{3}{6} = \tfrac{1}{2}$. D contiene 1, 2, 3, 4 e 5, quindi $P(D) = \tfrac{5}{6}$. E contiene tutti e sei, quindi $P(E) = 1$.
:::

::: example ex:prb-too-big (Un controesempio: una probabilità di 6)
Mai trova $P(\text{somma 7}) = \tfrac{36}{6}$ per due dadi. Questo vale 6, più grande di 1, quindi per il @thm:prb-zero-one non può essere una probabilità. Ha scritto la frazione capovolta. Ci sono 6 coppie con somma 7 tra 36 coppie, quindi la probabilità è $\tfrac{6}{36} = \tfrac{1}{6}$. Una probabilità minore di 0 o maggiore di 1 indica sempre un errore.
:::

## Confrontare le probabilità

Più grande è la probabilità, più probabile è l'evento. Per confrontare due probabilità, confronta due frazioni, come in S5: scrivile con lo stesso denominatore, oppure come decimali.

::: example ex:prb-two-bags (Quale sacchetto conviene per il rosso?)
Il sacchetto 1 ha 3 gettoni rossi su 8. Il sacchetto 2 ha 5 gettoni rossi su 12. Mai vuole il rosso. Quale sacchetto deve scegliere?

Passo 1. Calcola le due probabilità: $P_1 = \tfrac{3}{8}$ e $P_2 = \tfrac{5}{12}$.

Passo 2. Scrivile con denominatore comune 24: $\tfrac{3}{8} = \tfrac{9}{24}$ e $\tfrac{5}{12} = \tfrac{10}{24}$.

Passo 3. Confronta: $\tfrac{10}{24} > \tfrac{9}{24}$, quindi il rosso è più probabile con il sacchetto 2.

Passo 4. Controlla con i decimali: $3 \div 8 = 0.375$ e $5 \div 12 \approx 0.417$.
:::

::: pitfall pit:prb-more-counters (Più gettoni rossi, quindi più probabile?)
Il sacchetto 1 ha 4 gettoni rossi su 10, e il sacchetto 2 ha 3 gettoni rossi su 6. Leo sceglie il sacchetto 1, perché ha più gettoni rossi. Ma $P_1 = \tfrac{4}{10} = 0.4$ e $P_2 = \tfrac{3}{6} = 0.5$, quindi il rosso è più probabile con il sacchetto 2. Una probabilità dipende dalla parte e dal totale. Confronta le frazioni, non i numeri di gettoni.
:::

::: check chk:prb-scale
1. Un sacchetto contiene 5 gettoni blu e nient'altro. Trova $P(\text{blu})$ e $P(\text{rosso})$. Quale evento è certo e qual è impossibile?
2. Metti in ordine questi eventi relativi a un lancio di un dado, dal meno probabile: «un 1 o un 2», «un numero maggiore di 1», «un 6».
3. Mai trova una probabilità di $-\tfrac{1}{4}$. Che cosa le dici?
4. La ruota 1 ha 5 parti uguali di cui 2 rosse, e la ruota 2 ha 7 parti uguali di cui 3 rosse. Con quale ruota il rosso è più probabile?
:::
