---
title: Doppie disequazioni
source: content/S11-expressions-and-equations/10-inequalities/04-double-inequalities.md
source_hash: "adaa6540"
translator: agent
reviewed_by: ""
---

Un ufficio postale divide i pacchi in fasce, secondo la massa. Spedire un pacco di più di $2$ chilogrammi e al massimo $5$ chilogrammi costa $9$ euro. Per una massa di $m$ chilogrammi, questa regola ha due condizioni: $m > 2$ e $m \le 5$. Scriviamo entrambe in una sola frase: $2 < m \le 5$. Un pacco di $2$ chilogrammi non sta in questa fascia, mentre un pacco di $5$ chilogrammi ci sta.

::: definition def:ine-double (Doppia disequazione)
Una **doppia disequazione** è una frase della forma $a < x < b$, in cui $x$ sta tra due numeri. Significa che $a < x$ e $x < b$ sono entrambe vere. Ognuno dei due segni può anche essere $\le$. Un numero è una soluzione quando rende vere entrambe le parti.
:::

::: lean def:ine-double
:::

L'insieme delle soluzioni di una doppia disequazione è l'insieme dei numeri che stanno in due semirette contemporaneamente. La @fig:ine-double mostra $-2 < x \le 3$. La prima semiretta contiene i numeri maggiori di $-2$. La seconda semiretta contiene i numeri fino a $3$. I numeri che stanno in entrambe formano un segmento.

::: figure fig:ine-double {fig=s11-ine-double width=0.7}
La semiretta $x > -2$, la semiretta $x \le 3$, e il segmento $-2 < x \le 3$ dei numeri che stanno in entrambe le semirette. Il punto in $-2$ è vuoto e il punto in $3$ è pieno.
:::

::: example ex:ine-integers (Numeri interi in un segmento)
Trova i numeri interi $x$ con $-2 < x \le 3$.

Passo 1. Il numero $-2$ non è una soluzione, perché $-2 < -2$ è falso.

Passo 2. Il numero $3$ è una soluzione, perché $3 \le 3$ è vero.

Passo 3. I numeri interi sono $-1$, $0$, $1$, $2$ e $3$. Sono cinque.
:::

Alcune frasi sembrano doppie disequazioni, ma non servono. La frase $5 < x < 2$ chiede un numero maggiore di $5$ e minore di $2$. Nessun numero è così, quindi il suo insieme delle soluzioni è vuoto. La frase $3 > x < 7$ non è una doppia disequazione, perché $x$ non sta tra i due numeri. Scrivi una doppia disequazione con entrambi i segni nella stessa direzione e con il numero più piccolo a sinistra.

## Risolvere una doppia disequazione

Per risolvere una doppia disequazione, fai ogni passo su tutte e tre le parti. Le regole della @prop:ine-moves valgono per ciascuna delle due parti, quindi valgono per l'intera frase.

::: example ex:ine-double-solve-1 (Risolvi $1 \le 2x + 3 < 9$)
Passo 1. Sottrai $3$ da tutte e tre le parti: $-2 \le 2x < 6$.

Passo 2. Dividi tutte e tre le parti per $2$: $-1 \le x < 3$.

Passo 3. Disegna il segmento da $-1$ a $3$. Il punto in $-1$ è pieno e il punto in $3$ è vuoto. La @fig:ine-double-solve mostra le tre righe.

Passo 4. Verifica. Per $x = 0$: $2 \cdot 0 + 3 = 3$, e $1 \le 3 < 9$ è vero. Per $x = 3$: $2 \cdot 3 + 3 = 9$, e $9 < 9$ è falso.
:::

::: figure fig:ine-double-solve {fig=s11-ine-double-solve width=0.75}
Le tre righe della risoluzione di $1 \le 2x + 3 < 9$. Ogni passo conserva l'insieme delle soluzioni. L'ultima riga lo mostra: il segmento $-1 \le x < 3$.
:::

::: example ex:ine-double-solve-2 (Risolvi $-5 < 1 - 2x \le 3$)
Passo 1. Sottrai $1$ da tutte e tre le parti: $-6 < -2x \le 2$.

Passo 2. Dividi tutte e tre le parti per $-2$ e inverti entrambi i segni: $3 > x \ge -1$.

Passo 3. Scrivilo con il numero più piccolo a sinistra: $-1 \le x < 3$.

Passo 4. Verifica con $x = 0$: $1 - 2 \cdot 0 = 1$, e $-5 < 1 \le 3$ è vero.
:::

::: pitfall pit:ine-two-parts (Un passo su sole due parti)
In $1 \le 2x + 3 < 9$, uno studente sottrae $3$ solo dalla parte centrale e da quella destra: $1 \le 2x < 6$. Il risultato non dice più la stessa cosa. Ogni passo deve riguardare tutte e tre le parti. Un buon controllo: negli estremi della risposta l'espressione centrale deve essere uguale ai numeri esterni del problema. Per $x = -1$, $2x + 3 = 1$, e per $x = 3$, $2x + 3 = 9$.
:::

::: check chk:ine-double
1. Disegna l'insieme delle soluzioni di $0 \le x < 4$.
2. Risolvi $-3 < x - 2 \le 1$.
3. Risolvi $-1 \le 3x + 2 \le 11$ ed elenca i numeri interi che sono soluzioni.
4. $4 < x < 1$ ha una soluzione?
:::
