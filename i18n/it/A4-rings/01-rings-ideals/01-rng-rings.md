---
title: Anelli
source: content/A4-rings/01-rings-ideals/01-rng-rings.md
source_hash: "7d0e00e8"
translator: agent
reviewed_by: ""
---

Gli interi hanno due operazioni. L'addizione li rende un gruppo abeliano, come in A3, e la moltiplicazione si lega all'addizione tramite la legge distributiva $a(b + c) = ab + ac$. Un anello è qualunque insieme dotato di due operazioni che si comportano così.

## Gli assiomi

::: definition def:rng-ring (Anello)
Un **anello** è un insieme $R$ dotato di due operazioni binarie, un'addizione $(a, b) \mapsto a + b$ e una moltiplicazione $(a, b) \mapsto ab$, tali che:

1. $(R, +)$ è un gruppo abeliano, con elemento neutro $0$ e con $-a$ come inverso di $a$;
2. la moltiplicazione è associativa: $(ab)c = a(bc)$ per ogni $a, b, c$;
3. esiste un elemento $1$ tale che $1a = a1 = a$ per ogni $a$;
4. valgono le leggi distributive: $a(b + c) = ab + ac$ e $(a + b)c = ac + bc$ per ogni $a, b, c$.
:::

::: lean def:rng-ring
:::

Il primo assioma è la definizione di [[abelian-group|gruppo abeliano]] di A3 (@def:grp-abelian), e il gruppo additivo di $R$ è quel gruppo. La moltiplicazione non fa di $R$ un gruppo, poiché $0$ non ha inverso (tranne in un piccolo anello che vedremo più avanti). Le due leggi distributive sono i soli assiomi che collegano le due operazioni. Senza di esse, un anello sarebbe formato da due strutture non correlate su uno stesso insieme.

L'elemento $1$ è unico: se $1'$ fosse un secondo, allora $1 = 1 \cdot 1' = 1'$. Lo chiamiamo l'identità di $R$. Alcuni testi non richiedono l'identità, e per loro gli interi pari $2\mathbb{Z}$ formano un anello. In questo volume ogni anello ha un $1$, quindi $2\mathbb{Z}$ non è un anello.

::: definition def:rng-commutative (Anello commutativo)
Un anello $R$ è **commutativo** se $ab = ba$ per ogni $a, b$ in $R$.
:::

::: lean def:rng-commutative
:::

::: example ex:rng-number-rings (Anelli di numeri)
1. Gli interi $\mathbb{Z}$, i razionali $\mathbb{Q}$, i reali $\mathbb{R}$ e i numeri complessi $\mathbb{C}$ sono anelli commutativi con le operazioni abituali. Gli assiomi sono le regole dell'aritmetica.
2. Ogni [[field|campo]] di A1 (@def:field) è un anello commutativo. Un campo richiede di più: ogni elemento non nullo ha un inverso.
3. L'anello $\mathbb{Z}/n$ per $n \geq 1$ è l'insieme $\{0, 1, \dots, n - 1\}$ delle [[residue-class|classi di resto]] modulo $n$, con addizione e moltiplicazione modulo $n$. Queste operazioni sono ben definite per la @prop:pc-congruence-arithmetic di F1. Gli assiomi valgono in $\mathbb{Z}/n$ perché valgono in $\mathbb{Z}$.
:::

La @fig:rng-two-tables scrive le due tabelle di $\mathbb{Z}/6$. La tabella dell'addizione è quella di un gruppo ciclico: ogni riga è la riga precedente spostata di una posizione. La tabella della moltiplicazione non ha uno schema del genere. La sua riga di $0$ è tutta $0$, la riga di $1$ riproduce le intestazioni, e le righe di $2$, $3$ e $4$ ripetono alcuni valori e ne omettono altri.

::: figure fig:rng-two-tables {fig=a4-rng-two-tables width=0.95}
Le due tabelle di $\mathbb{Z}/6$, con in grassetto le caselle che contengono $0$. A sinistra: la tabella dell'addizione, in cui ogni riga contiene ogni elemento una volta. A destra: la tabella della moltiplicazione, con le caselle che contengono $1$ evidenziate. Le righe di $1$ e $5$ contengono ogni elemento una volta. Le righe di $2$, $3$ e $4$ contengono $0$ fuori dalla prima colonna e omettono alcuni elementi.
:::

## L'anello nullo

L'insieme $\{0\}$ con $0 + 0 = 0$ e $0 \cdot 0 = 0$ è un anello. La sua identità è $0$, quindi in esso $1 = 0$. Questo è l'anello nullo, ed è l'anello $\mathbb{Z}/1$. È il solo anello in cui $1 = 0$, come mostra il punto 5 della @prop:rng-basic-rules. La maggior parte dei teoremi di questo volume lo esclude con l'espressione «un anello con $1 \neq 0$».

## Regole che seguono dagli assiomi

Le regole dei segni che usiamo per i numeri derivano dagli assiomi. Quindi valgono in ogni anello, compresi gli anelli di matrici e di funzioni della sezione successiva.

::: proposition prop:rng-basic-rules (Regole dei segni)
Sia $R$ un anello e siano $a, b, c \in R$. Allora:

1. $0a = a0 = 0$;
2. $(-a)b = a(-b) = -(ab)$;
3. $(-a)(-b) = ab$;
4. $(-1)a = -a$;
5. se $1 = 0$, allora $R = \{0\}$;
6. $a(b - c) = ab - ac$ e $(a - b)c = ac - bc$.
:::

::: proof
1. Per la legge distributiva, $0a = (0 + 0)a = 0a + 0a$. Aggiungiamo $-(0a)$ a entrambi i membri e otteniamo $0 = 0a$. La dimostrazione di $a0 = 0$ è identica, usando l'altra legge distributiva.
2. Per il punto 1, $ab + (-a)b = (a + (-a))b = 0b = 0$. Quindi $(-a)b$ è l'inverso additivo di $ab$, che è unico nel gruppo $(R, +)$. Quindi $(-a)b = -(ab)$. Allo stesso modo $a(-b) = -(ab)$.
3. Applicando il punto 2 due volte, $(-a)(-b) = -(a(-b)) = -(-(ab)) = ab$.
4. Per il punto 2, $(-1)a = -(1a) = -a$.
5. Se $1 = 0$, allora $a = 1a = 0a = 0$ per ogni $a$, per il punto 1.
6. Per la legge distributiva e il punto 2, $a(b - c) = ab + a(-c) = ab - ac$. La seconda regola si dimostra in modo analogo.
:::

::: lean prop:rng-basic-rules
:::

La dimostrazione del punto 1 è il motivo per cui $0$ non ha inverso in un anello con $1 \neq 0$: se $0b = 1$, allora $1 = 0$. Quindi la «divisione per zero» è impossibile in ogni anello diverso dall'anello nullo.

I multipli e le potenze sono definiti come in A3. Per un intero $k \geq 1$, $ka$ è la somma $a + a + \dots + a$ di $k$ termini, $0a$ è $0$ e $(-k)a$ è $-(ka)$. Questi sono i multipli di $a$ nel gruppo $(R, +)$. La potenza $a^k$ è il prodotto di $k$ copie di $a$, con $a^0 = 1$. Le leggi $a^j a^k = a^{j+k}$ e $(a^j)^k = a^{jk}$ valgono per associatività, e $(ka)b = k(ab) = a(kb)$ vale per le leggi distributive.

::: example ex:rng-binomial (Il quadrato di una somma)
In ogni anello, $(a + b)^2 = (a + b)a + (a + b)b = a^2 + ba + ab + b^2$. Quando $ab = ba$, si ottiene $a^2 + 2ab + b^2$. In un anello commutativo, il teorema del binomio vale con la solita dimostrazione, poiché quella dimostrazione usa solo le leggi distributive e $ab = ba$. In un anello non commutativo, il termine $ab + ba$ può essere diverso da $2ab$. L'@exr:rng-square-of-sum trova due matrici tali che $(A + B)^2 \neq A^2 + 2AB + B^2$.
:::

::: pitfall pit:rng-cancel (La cancellazione può fallire)
Da $ab = ac$ con $a \neq 0$ non possiamo concludere $b = c$. In $\mathbb{Z}/6$ si ha $3 \cdot 1 = 3 \cdot 5 = 3$, ma $1 \neq 5$. La regola $ab = ac \Rightarrow b = c$ richiede un inverso di $a$, o almeno la proprietà che $a$ non sia un divisore dello zero. La @sec:rng-units esamina entrambe le condizioni.
:::

::: check chk:rng-rings
1. L'insieme degli interi dispari con le operazioni abituali è un anello? L'insieme degli interi con l'addizione abituale e il prodotto $a * b = 0$?
2. Dimostra che $(a - b)(a + b) = a^2 - b^2$ in un anello commutativo. Quale passo usa $ab = ba$?
3. In $\mathbb{Z}/6$, trova $(-2)(-3)$ in due modi: con il punto 3 della @prop:rng-basic-rules, e calcolando prima $-2$ e $-3$.
:::
