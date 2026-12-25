---
title: Confrontare rapporti
source: content/S9-ratio-and-rate/02-equal-ratios/04-comparing-ratios.md
source_hash: "364ef3c2"
translator: agent
reviewed_by: ""
---

Torniamo alle due brocche della @fig:eqr-opening. La brocca A ha 2 tazze di sciroppo per ogni 3 tazze d'acqua, e la brocca B ha 3 tazze di sciroppo per ogni 5 tazze d'acqua. Nessuno dei due rapporti è una copia in scala dell'altro: $3 \div 2 = 1.5$, ma $3 \times 1.5 = 4.5$, che non è 5. Quindi le miscele non sono uguali. Qual è più concentrata? Questa sezione dà un numero a ogni miscela, così possiamo confrontare due miscele come confrontiamo due numeri.

## Un numero per ogni rapporto

Nella brocca A ci sono 2 tazze di sciroppo per ogni 3 tazze d'acqua. Quindi per ogni tazza d'acqua c'è $2 \div 3 = \tfrac{2}{3}$ di tazza di sciroppo. Nella brocca B, per ogni tazza d'acqua c'è $3 \div 5 = \tfrac{3}{5}$ di tazza di sciroppo.

::: definition def:eqr-value (Valore di un rapporto) {lean="none: school name for the quotient a / b; the proposition below gives the content"}
Il **valore di un rapporto** $a : b$, con $b$ maggiore di 0, è il numero $a \div b = \tfrac{a}{b}$. Dice quanto c'è della prima quantità per 1 unità della seconda.
:::

Il valore di $2 : 3$ è $\tfrac{2}{3}$, e il valore di $3 : 5$ è $\tfrac{3}{5} = 0.6$. Il valore di $4 : 6$ è $\tfrac{4}{6} = \tfrac{2}{3}$, lo stesso del valore di $2 : 3$. Non è un caso: $4 : 6$ e $2 : 3$ sono equivalenti. Il valore di $6 : 2$ è 3, e il valore di $2 : 6$ è $\tfrac{1}{3}$. Quindi l'ordine dei termini cambia il valore, come cambia il rapporto.

::: proposition prop:eqr-values (Valori uguali)
Due rapporti $a : b$ e $c : d$ di numeri maggiori di 0 sono equivalenti esattamente quando i loro valori sono uguali, cioè quando $\tfrac{a}{b} = \tfrac{c}{d}$.
:::

::: proof
Ci sono due cose da dimostrare. Per la prima, supponiamo che i rapporti siano equivalenti. Allora esiste un numero $k$ tale che $c = k \times a$ e $d = k \times b$. Quindi $\tfrac{c}{d} = \tfrac{k \times a}{k \times b}$. Se moltiplichiamo il numeratore e il denominatore di una frazione per lo stesso numero, otteniamo una frazione equivalente. Quindi $\tfrac{c}{d} = \tfrac{a}{b}$, e i valori sono uguali.

Per la seconda, supponiamo che i valori siano uguali, $\tfrac{a}{b} = \tfrac{c}{d}$. Sia $k = c \div a$, così che $c = k \times a$. Dobbiamo dimostrare che $d = k \times b$. Il valore $\tfrac{c}{d}$ è $c$ diviso per $d$, quindi $d$ è $c$ diviso per il valore. Il valore è $\tfrac{a}{b}$, quindi $d = c \div \tfrac{a}{b} = c \times \tfrac{b}{a} = (c \div a) \times b = k \times b$. Quindi lo stesso numero $k$ trasforma $a$ in $c$ e $b$ in $d$, e i rapporti sono equivalenti.
:::

La proposizione dà un criterio che funziona sempre. Per sapere se due rapporti sono equivalenti, trova i loro valori e confrontali. I valori di $6 : 8$ e $9 : 12$ sono entrambi 0.75, quindi $6 : 8 = 9 : 12$. I valori di $3 : 4$ e $5 : 6$ sono 0.75 e circa 0.83, quindi questi rapporti non sono equivalenti.

## Confrontare i valori

Quando due rapporti confrontano le stesse quantità nello stesso ordine, quello con il valore maggiore ha una quantità maggiore della prima grandezza per ogni unità della seconda. La @fig:eqr-values mette i valori delle due brocche su una retta dei numeri.

::: figure fig:eqr-values {fig=s9-eqr-values width=0.85}
Valori di rapporti su una retta dei numeri. Il valore di $3 : 5$ è 0.6. I rapporti $2 : 3$ e $4 : 6$ hanno lo stesso valore $\tfrac{2}{3}$, quindi sono nello stesso punto.
:::

La brocca A ha valore $\tfrac{2}{3}$, che è circa 0.67, e la brocca B ha valore 0.6. La brocca A ha più sciroppo per ogni tazza d'acqua, quindi la brocca A è più concentrata. È la risposta che avevamo trovato all'inizio del capitolo con le parti dell'intero.

::: example ex:eqr-compare-value (Due vernici)
La vernice P ha 5 litri di rosso per ogni 4 litri di bianco. La vernice Q ha 7 litri di rosso per ogni 6 litri di bianco. Quale vernice è più rossa?

Passo 1. Scrivi entrambi i rapporti nello stesso ordine: rosso e bianco. P è $5 : 4$ e Q è $7 : 6$.

Passo 2. Trova i valori. $5 \div 4 = 1.25$ e $7 \div 6$ è circa 1.17.

Passo 3. Confronta. P ha più rosso per ogni litro di bianco, quindi la vernice P è più rossa.
:::

## Usare un termine comune

Puoi anche rendere uguale un termine nei due rapporti, come quando porti due frazioni allo stesso denominatore. I primi termini di $2 : 3$ e $3 : 5$ sono 2 e 3, e un multiplo comune è 6. Moltiplica per 3 il rapporto della brocca A e per 2 quello della brocca B: $2 : 3 = 6 : 9$ e $3 : 5 = 6 : 10$. Ora entrambe le brocche hanno 6 tazze di sciroppo, come nella @fig:eqr-common-term.

::: figure fig:eqr-common-term {fig=s9-eqr-common-term width=0.85}
Un termine comune. (a) Brocca A come $6 : 9$. (b) Brocca B come $6 : 10$. Lo sciroppo è lo stesso e la brocca B ha più acqua, quindi è meno concentrata.
:::

Con lo stesso sciroppo, la brocca con meno acqua è più concentrata. La brocca A ha 9 tazze d'acqua e la brocca B ne ha 10. Quindi la brocca A è più concentrata, come dicevano i valori. Puoi anche rendere uguali i secondi termini: $2 : 3 = 10 : 15$ e $3 : 5 = 9 : 15$. Con la stessa acqua, la brocca A ha più sciroppo.

::: example ex:eqr-compare-common (Due classi)
La classe X ha 12 ragazze per ogni 15 ragazzi. La classe Y ha 8 ragazze per ogni 10 ragazzi. Nelle due classi il rapporto tra ragazze e ragazzi è lo stesso?

Passo 1. Scegli un termine comune. I primi termini sono 12 e 8, e 24 è un multiplo comune.

Passo 2. Porta entrambi i rapporti a quel termine. $12 : 15 = 24 : 30$ e $8 : 10 = 24 : 30$.

Passo 3. Confronta. I due rapporti sono uguali, quindi le classi hanno lo stesso rapporto tra ragazze e ragazzi. Ridotti ai minimi termini, entrambi sono $4 : 5$.
:::

::: pitfall pit:eqr-one-term (Non confrontare un solo termine)
Leo dice che la brocca B è più concentrata perché ha 3 tazze di sciroppo e la brocca A ne ha solo 2. Guarda un solo termine e dimentica l'altro. Un rapporto è un confronto tra due quantità, quindi devi usare entrambi i termini: usa i valori, oppure rendi uguale un termine. Controlla anche che entrambi i rapporti siano nello stesso ordine. Il valore di «sciroppo e acqua» e quello di «acqua e sciroppo» danno risposte opposte.
:::

::: check chk:eqr-comparing-ratios
1. Calcola i valori di $3 : 4$, $9 : 12$ e $4 : 3$. Quali due rapporti sono equivalenti?
2. Il succo R ha 2 tazze di succo d'arancia per ogni 5 tazze d'acqua. Il succo S ha 3 tazze di succo d'arancia per ogni 7 tazze d'acqua. Quale succo è più concentrato? Usa i valori.
3. Rispondi di nuovo alla domanda 2 con un primo termine comune.
4. Nella miscela di Mai il rapporto tra sabbia e cemento è $5 : 2$. In quella di Leo il rapporto tra cemento e sabbia è $1 : 3$. In quale miscela c'è più sabbia per ogni secchio di cemento?
:::
