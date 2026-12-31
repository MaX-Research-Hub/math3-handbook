---
title: Due insiemi della stessa cardinalità
source: content/D11-olympiad-combinatorics/07-bijections/01-bij-same-size.md
source_hash: "2a64b2ac"
translator: agent
reviewed_by: ""
---

Una dimostrazione biiettiva del Capitolo 1 di D1 mostra che due insiemi finiti $A$ e $B$ hanno la stessa cardinalità per mezzo di un'applicazione $f \colon A \to B$ che è iniettiva e suriettiva (@prop:cnt-same-size). Nella pratica diamo due applicazioni, $f \colon A \to B$ e $g \colon B \to A$, e verifichiamo che $g(f(a)) = a$ e $f(g(b)) = b$. Allora ciascuna delle due applicazioni è l'inversa dell'altra, ed entrambe sono biiezioni. Questa verifica è spesso più facile di una dimostrazione diretta che $f$ è iniettiva e suriettiva, ed è l'abitudine di questo capitolo: ogni biiezione è accompagnata dalla sua inversa.

## Composizioni

Una composizione di un intero positivo $n$ è una successione $(a_1, \dots, a_k)$ di interi positivi con $a_1 + \dots + a_k = n$. L'ordine conta, quindi $1 + 2$ e $2 + 1$ sono due composizioni diverse di 3. Le composizioni di 3 sono $3$, $2 + 1$, $1 + 2$ e $1 + 1 + 1$.

::: example ex:bij-compositions (Barre tra punti)
Scrivi $n$ punti in fila. Ci sono $n - 1$ spazi tra punti vicini. Una composizione $(a_1, \dots, a_k)$ mette una barra dopo i primi $a_1$ punti, una barra dopo i successivi $a_2$ punti, e così via, senza barra dopo l'ultima parte. Si ottiene così un insieme di $k - 1$ spazi, quelli nelle posizioni $a_1$, $a_1 + a_2$, ..., $a_1 + \dots + a_{k-1}$. Viceversa, un insieme di spazi taglia la fila in blocchi, e le lunghezze dei blocchi da sinistra a destra formano una composizione. Le due applicazioni sono inverse l'una dell'altra. Quindi le composizioni di $n$ in $k$ parti sono $\binom{n-1}{k-1}$, e le composizioni di $n$ sono $2^{n-1}$, il numero dei sottoinsiemi degli spazi. Per $n = 3$ i quattro sottoinsiemi dei due spazi danno le quattro composizioni qui sopra.
:::

Lo stesso schema con $k - 1$ barre e $n - k$ punti, dove le parti possono essere vuote, dà il metodo delle stelle e barre del Capitolo 2 di D1 (@thm:stars-and-bars). Le composizioni con parti vincolate portano ad altri conteggi, come i numeri di Fibonacci dell'@exr:bij-ones-twos.

## Applicazioni $k$ a 1

Una biiezione è un'applicazione che è 1 a 1. Un'applicazione $f \colon A \to B$ è $k$ a 1 quando ogni elemento di $B$ ha esattamente $k$ controimmagini, cioè esattamente $k$ elementi $a$ con $f(a) = b$. Allora $\lvert A \rvert = k \lvert B \rvert$. Questa è la regola della divisione del Capitolo 2 di D1 (@prop:sel-division-rule), con le classi di $A$ date dal valore di $f$. In un problema olimpico l'applicazione è la parte difficile, e il conteggio delle controimmagini è spesso un piccolo problema a parte.

Le lampade dell'IMO 2008 sono un esempio pulito. Ci sono $2n$ lampade, numerate da 1 a $2n$, tutte spente all'inizio. A ogni passo cambiamo stato a una lampada, da spenta ad accesa o da accesa a spenta. Sia $k \ge n$ con $k - n$ pari. Sia $N$ il numero delle successioni di $k$ passi che terminano con le lampade da 1 a $n$ accese e le lampade da $n + 1$ a $2n$ spente. Sia $M$ il numero di successioni di questo tipo in cui nessuna lampada da $n + 1$ a $2n$ viene mai accesa. Una successione è l'elenco delle lampade che cambiano stato, passo per passo, come nella @fig:bij-lamps.

::: figure fig:bij-lamps {fig=d11-bij-lamps}
L'applicazione della @prop:bij-lamps con $n = 2$ lampade per parte e $k = 4$ passi: una riga per ogni passo, una colonna per ogni lampada, e un punto alla lampada che cambia stato. Primo riquadro: la successione $1, 1, 1, 2$, contata da $M$. Secondo riquadro: le $2^{k-n} = 4$ successioni contate da $N$ che l'applicazione manda in essa. Ognuna sposta sulla lampada 3 un numero pari dei cambi di stato della lampada 1.
:::

::: proposition prop:bij-lamps (IMO 2008, Problema 5)
Con $N$ e $M$ come sopra, $N = 2^{k-n} M$ [@imo2008].
:::

::: proof
Chiama di tipo $N$ e di tipo $M$ le successioni contate da $N$ e da $M$. In una successione di tipo $M$ cambiano stato solo le lampade da 1 a $n$, poiché un cambio di stato della lampada $n + i$ la accenderebbe. La lampada $i$ finisce accesa, quindi cambia stato un numero dispari di volte. Sia $f$ l'applicazione che manda una successione di tipo $N$ nella successione in cui ogni cambio di stato di una lampada $n + i$ diventa un cambio di stato della lampada $i$.

L'immagine è di tipo $M$. Nella prima successione la lampada $i$ cambia stato un numero dispari di volte e la lampada $n + i$ un numero pari di volte, poiché la lampada $i$ finisce accesa e la lampada $n + i$ finisce spenta. Nell'immagine la lampada $i$ cambia stato tante volte quante le due lampade insieme, un numero dispari di volte, quindi finisce accesa. Le lampade da $n + 1$ a $2n$ non cambiano mai stato nell'immagine.

Ora conta le controimmagini di una successione $m$ di tipo $M$. Sia $k_i$ il numero di volte che la lampada $i$ cambia stato in $m$; allora ogni $k_i$ è dispari e $k_1 + \dots + k_n = k$. Una controimmagine sceglie, per ogni lampada $i$, un insieme $T_i$ tra i $k_i$ passi in cui la lampada $i$ cambia stato. In questi passi la controimmagine fa cambiare stato alla lampada $n + i$ al suo posto. Il risultato termina nello stato giusto esattamente quando ogni lampada $n + i$ cambia stato un numero pari di volte, cioè quando ogni $T_i$ ha cardinalità pari. Allora la lampada $i$ cambia stato $k_i - \lvert T_i \rvert$ volte, un numero dispari. Per la @prop:cnt-even-odd un insieme di $k_i \ge 1$ elementi ha $2^{k_i - 1}$ sottoinsiemi di cardinalità pari. Quindi $m$ ha
$$ 2^{k_1 - 1} \cdot 2^{k_2 - 1} \cdots 2^{k_n - 1} = 2^{k - n} $$
controimmagini, un numero che non dipende da $m$. Quindi $f$ è $2^{k-n}$ a 1, e $N = 2^{k-n} M$.
:::

Il rapporto è una potenza di 2 per ogni $n$ e $k$, ma $M$ stesso è una lunga somma alternata, che l'@exr:bij-lamps-count determina. È tipico. Un'applicazione molti a uno può determinare il rapporto tra due conteggi quando nessuno dei due conteggi è facile. Per via diretta bisognerebbe invece calcolare entrambi i numeri e dividere.

::: check chk:bij-same-size
1. Elenca le composizioni di 5 in 3 parti e scrivi per ciascuna l'insieme degli spazi.
2. Per $n = 1$ e $k = 3$, elenca le $N = 4$ successioni del problema delle lampade e l'unica successione contata da $M = 1$, e verifica la @prop:bij-lamps.
3. Nella @fig:bij-lamps, perché la lampada 2 deve cambiare stato al passo 4 in ciascuna delle quattro controimmagini?
:::
