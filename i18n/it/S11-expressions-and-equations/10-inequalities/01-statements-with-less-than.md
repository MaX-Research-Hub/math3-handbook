---
title: Enunciati con «minore di»
source: content/S11-expressions-and-equations/10-inequalities/01-statements-with-less-than.md
source_hash: "9b6ca760"
translator: agent
reviewed_by: ""
---

Metti due scatole $x$ e tre unità sul piatto sinistro di una bilancia, e undici unità sul piatto destro. Per l'[[equation|equazione]] $2x + 3 = 11$ i piatti sono in equilibrio, e questo accade solo per $x = 4$. Per altri numeri la bilancia si inclina, come nella @fig:ine-balance. Per $x = 3$ il membro di sinistra pesa $9$, che è minore di $11$, quindi il piatto sinistro si alza. Per $x = 5$ pesa $13$, che è maggiore di $11$, quindi il piatto sinistro si abbassa.

::: figure fig:ine-balance {fig=s11-ine-balance width=0.85}
La bilancia tra $2x + 3$ e $11$. In (a) $x = 3$ e il piatto sinistro è più leggero. In (b) $x = 5$ e il piatto sinistro è più pesante. Una bilancia che si inclina mostra una disequazione.
:::

## I quattro simboli

Sulla retta dei numeri, un numero più piccolo sta a sinistra di uno più grande. Scriviamo $a < b$ per dire «$a$ è minore di $b$», e $a > b$ per dire «$a$ è maggiore di $b$». Il lato aperto del simbolo è rivolto verso il numero più grande. Altri due simboli permettono ai due numeri di essere uguali.

| Simbolo | Si legge | Esempi veri |
| --- | --- | --- |
| $a < b$ | $a$ è minore di $b$ | $3 < 7$, $-5 < -2$ |
| $a > b$ | $a$ è maggiore di $b$ | $7 > 3$, $0 > -1$ |
| $a \le b$ | $a$ è minore o uguale a $b$ | $3 \le 7$, $4 \le 4$ |
| $a \ge b$ | $a$ è maggiore o uguale a $b$ | $7 \ge 3$, $4 \ge 4$ |

La frase $a < b$ dice la stessa cosa di $b > a$. Una disequazione si può leggere nei due versi.

::: definition def:ine-inequality (Disequazione)
Una **disequazione** è una frase in cui due espressioni sono unite da uno dei simboli $<$, $>$, $\le$ o $\ge$. Un numero è una soluzione di una disequazione quando la frase è vera per quel numero. L'[[solution-set|insieme delle soluzioni]] di una disequazione è l'insieme di tutte le sue soluzioni.
:::

::: lean def:ine-inequality
:::

Quindi «$2x + 3 < 11$» è una disequazione in $x$. È vera per $x = 3$ e falsa per $x = 5$. La regola dell'altezza della @fig:ine-opening è la disequazione $h \ge 120$.

## Gli insiemi delle soluzioni sono semirette

Un'equazione come $x = 2$ ha una soluzione. La disequazione $x < 2$ ne ha molte: $1$, $0$, $-7$, $1.9$ e $1.999$ sono tutte soluzioni. Nessun elenco può contenerle tutte, quindi le disegniamo. La @fig:ine-four-signs mostra le quattro disequazioni con il numero $2$.

::: figure fig:ine-four-signs {fig=s11-ine-four-signs width=0.6}
Gli insiemi delle soluzioni di $x < 2$, $x > 2$, $x \le 2$ e $x \ge 2$. Ogni insieme è una semiretta che parte da $2$. Un punto vuoto significa che $2$ non è una soluzione. Un punto pieno significa che $2$ è una soluzione.
:::

::: example ex:ine-read-set (Leggere un insieme delle soluzioni)
Quali tra i numeri $-3$, $0$, $2$, $2.5$ e $10$ sono soluzioni di $x \ge 2$?

Passo 1. Verifica ogni numero: $-3 \ge 2$ è falso, $0 \ge 2$ è falso, $2 \ge 2$ è vero, $2.5 \ge 2$ è vero, $10 \ge 2$ è vero.

Passo 2. Le soluzioni sono $2$, $2.5$ e $10$. Si trovano sulla semiretta di $x \ge 2$ nella @fig:ine-four-signs, e $2$ sta sotto il punto pieno.
:::

## Provare i numeri in una tabella

Una tabella dei valori mostra per quali numeri una disequazione è vera. La @fig:ine-test-numbers prova i numeri interi da $0$ a $6$ in $2x + 1 < 9$.

::: figure fig:ine-test-numbers {fig=s11-ine-test-numbers width=0.75}
La disequazione $2x + 1 < 9$ è vera per $0, 1, 2, 3$ e falsa per $4, 5, 6$. Il cambiamento avviene per $4$, dove $2x + 1 = 9$.
:::

La tabella verifica solo sette numeri. Tra essi ci sono altre soluzioni, come $3.5$: $2 \cdot 3.5 + 1 = 8 < 9$. Sotto $0$ ce ne sono altre, come $-10$. Nella @sec:solving-inequalities trovi tutte le soluzioni in una volta: sono i numeri $x < 4$.

Ecco due righe che non sono disequazioni. La frase $2x + 1 = 9$ è un'equazione. La riga $2x + 1$ è una [[expression|espressione]]: non ha alcun simbolo di confronto, quindi non è né vera né falsa. La frase $5 < 3$ è una disequazione, ma non ha lettere ed è falsa.

::: pitfall pit:ine-open-closed (Punto vuoto o punto pieno)
L'insieme delle soluzioni di $x < 2$ non contiene $2$, perché $2 < 2$ è falso. Disegna un punto vuoto su $2$. L'insieme delle soluzioni di $x \le 2$ contiene $2$, perché $2 \le 2$ è vero. Disegna un punto pieno. Per decidere, sostituisci l'estremo nella disequazione e controlla.
:::

::: pitfall pit:ine-read-backward (Leggere dalla lettera)
La frase $5 > x$ dice che $x$ è minore di $5$. La sua semiretta va a sinistra di $5$, anche se il simbolo $>$ sembra puntare verso destra. Quando la lettera è a destra, prima riscrivi la frase con la lettera a sinistra: $5 > x$ equivale a $x < 5$.
:::

::: check chk:ine-statements
1. Ogni frase è vera o falsa: $-4 < -6$, $3 \ge 3$, $0 > -0.1$?
2. Disegna l'insieme delle soluzioni di $x > -1$ e di $x \le 4$.
3. Scrivi $7 \le y$ con la lettera a sinistra.
4. $x = 4$ è una soluzione di $3x - 2 \ge 10$?
:::
