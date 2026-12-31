---
title: La forma generale
source: content/D1-discrete-mathematics/04-pigeonhole/02-general-form.md
source_hash: "9d8e8b4e"
translator: agent
reviewed_by: ""
---

Se 13 oggetti entrano in 4 scatole, qualche scatola ne contiene almeno due, ma possiamo dire di più. Se ogni scatola contenesse al massimo 3 oggetti, le scatole conterrebbero al massimo 12 oggetti. Quindi qualche scatola contiene almeno 4. La forma generale del principio rende preciso questo conteggio. Serve un modo per arrotondare una frazione per eccesso.

::: definition def:pig-ceiling (Tetto)
Il **tetto** $\lceil x \rceil$ di un numero reale $x$ è il più piccolo intero $c$ tale che $c \ge x$.
:::

::: lean def:pig-ceiling
:::

Quindi $\lceil 13/4 \rceil = 4$, $\lceil 3 \rceil = 3$ e $\lceil -1.5 \rceil = -1$. Il tetto fa coppia con la parte intera $\lfloor x \rfloor$, il più grande intero minore o uguale a $x$, usata in F1, Capitolo 5. Due fatti seguono subito dalla definizione: $\lceil x \rceil - 1 < x \le \lceil x \rceil$, e per un intero $c$ la disuguaglianza $c \ge x$ vale esattamente quando $c \ge \lceil x \rceil$.

::: theorem thm:pigeonhole-general (Il principio dei cassetti generale)
Sia $f \colon A \to B$ una funzione tra insiemi finiti, con $\lvert A \rvert = m$ e $\lvert B \rvert = n \ge 1$. Allora esiste $b \in B$ con almeno $\lceil m/n \rceil$ elementi $a$ tali che $f(a) = b$. In parole: se $m$ oggetti entrano in $n$ scatole, qualche scatola riceve almeno $\lceil m/n \rceil$ oggetti.
:::

::: proof
Come nella dimostrazione del @thm:pigeonhole, le fibre $A_b$ soddisfano $m = \sum_{b \in B} \lvert A_b \rvert$. Supponi che ogni fibra avesse $\lvert A_b \rvert \le \lceil m/n \rceil - 1$. Poiché $\lceil m/n \rceil - 1 < m/n$, ogni $\lvert A_b \rvert < m/n$, e la somma delle $n$ fibre sarebbe minore di $n \cdot m/n = m$. Questa è una contraddizione con $m = \sum_b \lvert A_b \rvert$. Quindi qualche fibra ha $\lvert A_b \rvert \ge \lceil m/n \rceil$.
:::

::: lean thm:pigeonhole-general
:::

L'enunciato che dimostra è il **principio dei cassetti generale**. Per $m = n + 1$ dà $\lceil (n+1)/n \rceil = 2$, che è il @thm:pigeonhole. La stima è la migliore possibile: scrivi $m = qn + r$ con $0 \le r < n$, e metti $q + 1$ oggetti in ciascuna di $r$ scatole e $q$ in ciascuna delle altre $n - r$. Allora nessuna scatola contiene più di $\lceil m/n \rceil$ oggetti, poiché $\lceil m/n \rceil$ è $q + 1$ quando $r > 0$ e $q$ quando $r = 0$.

La dimostrazione usa un'idea, la media. Gli $n$ numeri $\lvert A_b \rvert$ hanno media $m/n$, e qualche numero è almeno la media. Questo vale anche per i numeri reali.

::: proposition prop:pig-average (Qualche numero è almeno la media)
Siano $x_1, \dots, x_n$ numeri reali con media $\mu = (x_1 + \dots + x_n)/n$. Allora $x_i \ge \mu$ per qualche $i$, e $x_j \le \mu$ per qualche $j$.
:::

::: proof
Se $x_i < \mu$ per ogni $i$, allora $x_1 + \dots + x_n < n\mu = x_1 + \dots + x_n$, il che è falso. La seconda affermazione segue nello stesso modo.
:::

::: lean prop:pig-average
:::

Il principio generale è la @prop:pig-average per gli interi: qualche fibra ha almeno $m/n$ elementi, e poiché la sua cardinalità è un intero, ne ha almeno $\lceil m/n \rceil$.

::: example ex:pig-months (Compleanni per mese)
Tra 100 persone, qualche mese contiene i compleanni di almeno $\lceil 100/12 \rceil = 9$ di loro. Poiché $100 = 8 \cdot 12 + 4$, la stima è la migliore possibile: metti 9 compleanni in ciascuno di 4 mesi e 8 in ciascuno degli altri 8 mesi.
:::

::: example ex:pig-circle (Numeri disposti su una circonferenza)
Scrivi i numeri $1, 2, \dots, 10$ su una circonferenza, in qualsiasi ordine. Allora tre numeri vicini sulla circonferenza hanno somma almeno 17. Ci sono 10 terne di numeri vicini, una che inizia in ogni posizione, e ogni numero appartiene esattamente a 3 di esse. Quindi le 10 somme delle terne danno $3(1 + 2 + \dots + 10) = 165$ e la loro media è $16.5$. Per la @prop:pig-average qualche terna ha somma almeno $16.5$ e poiché la somma è un intero, è almeno 17.
:::

Nell'@ex:pig-circle nessun oggetto viene messo in una scatola. La dimostrazione conta un totale in due modi, come nel doppio conteggio del Capitolo 1, e poi prende la media. Molti usi del principio hanno questa forma.

::: check chk:pig-general
1. Calcola $\lceil 7/3 \rceil$, $\lceil 12/4 \rceil$, $\lceil 0.01 \rceil$ e $\lceil -2.7 \rceil$.
2. Una scuola ha 400 studenti. Dimostra che almeno 2 di loro compiono gli anni nello stesso giorno, e che in qualche giorno della settimana cade, quest'anno, il compleanno di almeno 58 di loro.
3. Quante carte devi estrarre da un mazzo di 52, con 4 semi da 13 carte, per essere certo di averne 5 dello stesso seme?
:::
