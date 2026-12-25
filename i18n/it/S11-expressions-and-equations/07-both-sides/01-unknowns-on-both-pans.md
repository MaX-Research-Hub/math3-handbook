---
title: Incognite su entrambi i piatti
source: content/S11-expressions-and-equations/07-both-sides/01-unknowns-on-both-pans.md
source_hash: "43e5c7f0"
translator: agent
reviewed_by: ""
---

Risolviamo il rompicapo di Mia con la bilancia della @fig:bot-opening. Chiama $x$ il numero di biglie in un sacchetto. Sul piatto sinistro ci sono $3x + 4$ biglie e sul piatto destro ce ne sono $x + 10$. I piatti sono in equilibrio, quindi l'equazione è

$$
3x + 4 = x + 10.
$$

L'incognita è in entrambi i membri. Non possiamo annullare le operazioni una alla volta, perché quando cambia $x$ cambia anche il membro di destra. Ma una bilancia in equilibrio resta in equilibrio se togliamo la stessa quantità da entrambi i piatti. Quindi togliamo un sacchetto da ogni piatto, come nella @fig:bot-take-x.

::: figure fig:bot-take-x {fig=s11-bot-take-x width=1.0}
Togli un sacchetto da ogni piatto. In (a) sono barrati i sacchetti da togliere. In (b) il piatto sinistro contiene $2x + 4$, il piatto destro contiene $10$, e la bilancia è ancora in equilibrio.
:::

Ora i sacchetti sono solo sul piatto sinistro. L'equazione $2x + 4 = 10$ è un'equazione del Capitolo 6. Togli 4 biglie da ogni piatto, come nella @fig:bot-take-units.

::: figure fig:bot-take-units {fig=s11-bot-take-units width=1.0}
Togli 4 biglie da ogni piatto. In (a) sono barrati i quadratini da togliere. In (b) due sacchetti bilanciano 6 biglie, quindi $2x = 6$.
:::

Due sacchetti bilanciano 6 biglie, quindi un sacchetto ne bilancia la metà. Dimezza entrambi i piatti, come nella @fig:bot-halve.

::: figure fig:bot-halve {fig=s11-bot-halve width=1.0}
Tieni la metà di ogni piatto. Un sacchetto bilancia 3 biglie, quindi $x = 3$.
:::

Quindi ogni sacchetto contiene 3 biglie. Verifichiamo la risposta con la prima bilancia. Con $x = 3$ il piatto sinistro contiene $3 \cdot 3 + 4 = 13$ biglie e il piatto destro contiene $3 + 10 = 13$. I piatti sono in equilibrio. Con un altro numero la bilancia si inclina. La @fig:bot-check mostra i piatti per $x = 2$ e per $x = 3$.

::: figure fig:bot-check {fig=s11-bot-check width=1.0}
Ogni sacchetto è disegnato con le sue biglie. In (a) un sacchetto contiene 2 biglie: i piatti contengono 10 e 12 e la bilancia si inclina. In (b) un sacchetto contiene 3 biglie: entrambi i piatti contengono 13 e la bilancia è in equilibrio.
:::

## Il metodo della bilancia

Scriviamo ogni passo della bilancia come una riga di simboli. Il nome del passo è a destra.

$$
\begin{aligned} 3x + 4 &= x + 10 && \text{l'equazione iniziale} \\ 2x + 4 &= 10 && \text{togli } x \text{ da entrambi i membri} \\ 2x &= 6 && \text{togli 4 da entrambi i membri} \\ x &= 3 && \text{dividi entrambi i membri per 2} \end{aligned}
$$

Ogni passo è una mossa del Capitolo 5, fatta su entrambi i membri. Una mossa su entrambi i membri trasforma l'equazione in un'[[equivalent-equations|equazione equivalente]], con lo stesso [[solution-set|insieme delle soluzioni]]. Quindi l'ultima riga dà la soluzione della prima riga.

Il primo passo è nuovo. Nel Capitolo 5 abbiamo aggiunto o tolto un numero. Qui togliamo il [[term|termine]] $x$, il cui valore non conosciamo. Anche questo è sicuro. Per ogni numero $x$, entrambi i membri perdono la stessa quantità, quindi un'equazione vera resta vera e una falsa resta falsa.

::: algorithm alg:bot-balance (Il metodo della bilancia)
Per risolvere un'equazione con l'incognita in entrambi i membri:

1. Trova il membro con meno incognite. Togli quel numero di incognite da entrambi i membri.
2. Togli le unità accanto alle incognite da entrambi i membri, oppure aggiungile a entrambi i membri.
3. Dividi entrambi i membri per il numero di incognite che resta.
4. Verifica: sostituisci la risposta in entrambi i membri dell'equazione iniziale.
:::

Togliamo il numero minore di incognite. Quindi le incognite che restano stanno tutte da una parte e sono in numero positivo.

::: example ex:bot-five-two (Cinque sacchetti contro due)
Risolvi $5x + 1 = 2x + 7$.

Passo 1. Il membro di destra ha meno incognite. Togli $2x$ da entrambi i membri: $3x + 1 = 7$.

Passo 2. Togli 1 da entrambi i membri: $3x = 6$.

Passo 3. Dividi entrambi i membri per 3: $x = 2$.

Passo 4. Verifica: $5 \cdot 2 + 1 = 11$ e $2 \cdot 2 + 7 = 11$. Entrambi i membri valgono 11, quindi $x = 2$ è la soluzione.
:::

Le incognite possono anche finire nel membro di destra. Non è un problema: l'equazione $6 = 2x$ dice la stessa cosa di $2x = 6$.

::: example ex:bot-right-side (Le incognite finiscono a destra)
Risolvi $x + 9 = 4x$.

Passo 1. Il membro di sinistra ha meno incognite. Togli $x$ da entrambi i membri: $9 = 3x$.

Passo 2. Non ci sono unità accanto a $3x$, quindi non c'è nulla da togliere.

Passo 3. Dividi entrambi i membri per 3: $3 = x$, cioè $x = 3$.

Passo 4. Verifica: $3 + 9 = 12$ e $4 \cdot 3 = 12$.
:::

Un controesempio mostra un caso diverso. In $x + 5 = x + 2$, togli $x$ da entrambi i membri. Ottieni $5 = 2$, che è falso. Nessun numero lo rende vero, quindi l'equazione iniziale non ha soluzioni. Di queste equazioni parla il Capitolo 12.

::: pitfall pit:bot-one-pan (Un passo su un solo piatto)
Uno studente scrive $3x + 4 = x + 10$ e poi $2x + 4 = x + 10$. La $x$ è stata tolta solo dal piatto sinistro, quindi la bilancia si inclina. La nuova equazione ha soluzione $6$, e $6$ non è soluzione della prima. Di' ogni passo ad alta voce con le parole «da entrambi i membri».
:::

::: check chk:bot-pans
1. Risolvi $4x + 2 = x + 11$ con il metodo della bilancia.
2. Risolvi $2x + 10 = 7x$.
3. Ali scrive $6x + 1 = 2x + 9$ e poi $4x + 1 = 9$. Quale passo ha fatto Ali?
4. $x = 5$ è una soluzione di $3x - 1 = 2x + 4$? Verifica per sostituzione.
:::
