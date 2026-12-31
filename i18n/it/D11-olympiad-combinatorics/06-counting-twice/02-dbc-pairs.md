---
title: Coppie e terne
source: content/D11-olympiad-combinatorics/06-counting-twice/02-dbc-pairs.md
source_hash: "98181fe8"
translator: agent
reviewed_by: ""
---

Nella Sezione 1 i conteggi erano esatti. Nella maggior parte dei problemi olimpici un membro dell'@eq:dbc-pairs è noto solo come stima. Se ogni coppia di punti appartiene ad al più $\lambda$ insiemi, allora il secondo membro è al più $\lambda \binom{n}{2}$, e lo è anche il primo membro. Se gli insiemi sono grandi, il primo membro è grande, e i due fatti sono in contrasto. Questa sezione dice con precisione che cosa vuol dire «grandi».

## Insiemi che si incontrano al più una volta

::: example ex:dbc-packing (Terne con al più un punto in comune)
Quanti sottoinsiemi di 3 elementi di un insieme di 7 elementi possiamo scegliere, in modo che due qualsiasi abbiano al più un elemento in comune? Due sottoinsiemi così non hanno nessuna coppia di punti in comune. Quindi ciascuna delle $\binom{7}{2} = 21$ coppie appartiene ad al più un insieme scelto, e l'@eq:dbc-pairs dà $3m \le 21$, quindi $m \le 7$. Le sette rette del piano di Fano hanno a due a due al più un punto in comune, quindi la risposta è 7.
:::

Qui ogni insieme aveva la stessa dimensione, quindi il primo membro dell'@eq:dbc-pairs era un numero noto. Quando le dimensioni sono diverse, o quando le dimensioni sono le incognite, abbiamo bisogno di una stima dal basso per una somma di $\binom{x_i}{2}$ con un totale noto degli $x_i$. La funzione $x \mapsto \binom{x}{2} = x(x - 1)/2$ cresce sempre più in fretta, quindi la somma è minima quando gli $x_i$ sono uguali. Il lemma seguente lo afferma per i numeri reali.

::: lemma lem:dbc-convex (La somma di $\binom{x}{2}$)
Siano $x_1, \dots, x_n$ numeri reali con media $\bar{x} = (x_1 + \dots + x_n)/n$, e poni $\binom{x}{2} = x(x - 1)/2$. Allora
$$ \sum_{i=1}^{n} \binom{x_i}{2} \ge n \binom{\bar{x}}{2} , $$
con uguaglianza esattamente quando tutti gli $x_i$ sono uguali.
:::

::: proof
I quadrati $(x_i - \bar{x})^2$ sono almeno 0, e la loro somma è
$$ \sum_{i=1}^{n} (x_i - \bar{x})^2 = \sum_{i=1}^{n} x_i^2 - 2 \bar{x} \sum_{i=1}^{n} x_i + n \bar{x}^2 = \sum_{i=1}^{n} x_i^2 - n \bar{x}^2 , $$
poiché $\sum x_i = n \bar{x}$. Quindi $\sum x_i^2 \ge n \bar{x}^2$, con uguaglianza esattamente quando ogni $x_i$ è uguale a $\bar{x}$. Sottrai $\sum x_i = n \bar{x}$ da entrambi i membri e dividi per 2.
:::

::: lean lem:dbc-convex
:::

La forma $\sum x_i^2 \ge (\sum x_i)^2 / n$ della stessa disuguaglianza riappare nella Sezione 4. Per i numeri interi esiste un enunciato più forte: a somma fissata, il valore minimo di $\sum \binom{x_i}{2}$ si ottiene quando due qualsiasi degli $x_i$ differiscono al più di 1 (@exr:dbc-balanced). Per la maggior parte dei problemi la forma reale è sufficiente.

::: example ex:dbc-overlap (Due commissioni con tre membri in comune)
Un club di dieci persone ha sette commissioni, ciascuna con cinque membri. Allora ci sono due commissioni con almeno tre membri in comune. Sia $x_p$ il numero di commissioni della persona $p$. Per l'@eq:dbc-rows-columns, $\sum x_p = 7 \cdot 5 = 35$, quindi la media è $3.5$. Conta le terne (persona, due commissioni di quella persona). Per persone, il numero è $\sum \binom{x_p}{2}$, che per il @lem:dbc-convex è almeno $10 \binom{3.5}{2} = 43.75$. Per coppie di commissioni, è la somma delle $\binom{7}{2} = 21$ dimensioni delle intersezioni. Se ogni intersezione avesse al più 2 membri, la somma sarebbe al più $42 < 43.75$.
:::

La dimostrazione non ha mai trovato le due commissioni. Ha mostrato che le intersezioni sono in media troppo grandi per essere tutte piccole. Questo è il principio dei cassetti del Capitolo 5 nella forma «almeno un numero è almeno la media», e il doppio conteggio ha calcolato la media.

## I giudici

I giudici dell'IMO 1998 contano coppie di giudici, non coppie di punti, e la convessità entra in gioco su ogni concorrente.

::: proposition prop:dbc-judges (IMO 1998, Problema 2)
In una gara ci sono $a$ concorrenti e $b$ giudici, dove $b \ge 3$ è un numero intero dispari. Ogni giudice valuta ogni concorrente come «idoneo» o «non idoneo». Supponi che $k$ sia un numero tale che, per due qualsiasi giudici, le loro valutazioni concordino su al più $k$ concorrenti. Allora
$$ \frac{k}{a} \ge \frac{b - 1}{2b} $$
[@imo1998].
:::

La @fig:dbc-judges mostra la tabella del problema, con una riga per ogni giudice e una colonna per ogni concorrente. La dimostrazione conta le terne (concorrente, coppia di giudici che concordano sul concorrente) in due modi.

::: figure fig:dbc-judges {fig=d11-dbc-judges}
Cinque giudici valutano otto concorrenti; una casella ombreggiata indica «idoneo». Una colonna con due valutazioni di un tipo e tre dell'altro ha $\binom{2}{2} + \binom{3}{2} = 4$ coppie di giudici che concordano su di essa. Le otto colonne danno 32 accordi, ripartiti tra $\binom{5}{2} = 10$ coppie di giudici, quindi qualche coppia concorda su almeno 4 concorrenti. Qui $k = 4$ soddisfa la stima $k \ge 8 \cdot 4/10 = 3.2$.
:::

::: proof
Poni $b = 2m + 1$ con $m \ge 1$. Sia $N$ il numero di coppie $(c, \{J, J'\})$ dove $c$ è un concorrente e $J \ne J'$ sono giudici con la stessa valutazione di $c$.

Conta per coppie di giudici. Ci sono $\binom{b}{2} = m(2m + 1)$ coppie, e ogni coppia concorda su al più $k$ concorrenti. Quindi $N \le k m (2m + 1)$.

Conta per concorrenti. Supponi che $x$ giudici promuovano il concorrente $c$ e $b - x$ lo boccino. Due giudici concordano su $c$ quando entrambi lo promuovono o entrambi lo bocciano, quindi $c$ dà $\binom{x}{2} + \binom{b - x}{2}$ terne. Sviluppa:
$$ \binom{x}{2} + \binom{b - x}{2} = x^2 - bx + \frac{b^2 - b}{2} = \Bigl( x - \frac{b}{2} \Bigr)^2 + \frac{b^2 - 2b}{4} . $$
Poiché $b = 2m + 1$ è dispari e $x$ è un intero, $\lvert x - b/2 \rvert \ge \frac12$, quindi il quadrato è almeno $\frac14$. Allora il secondo membro è almeno $\frac{1 + b^2 - 2b}{4} = \frac{(b - 1)^2}{4} = m^2$. Quindi $N \ge a m^2$.

Mettendo insieme, $a m^2 \le k m (2m + 1)$. Dividi per $a m (2m + 1)$, che è positivo:
$$ \frac{k}{a} \ge \frac{m}{2m + 1} = \frac{b - 1}{2b} . $$
:::

La stima di ogni colonna è la convessità del @lem:dbc-convex per i due numeri $x$ e $b - x$, con in più il guadagno dovuto agli interi. La forma reale del lemma darebbe solo $\frac{(b - 1)^2 - 1}{4} = m^2 - \frac14$ per ogni colonna. Questo è comunque sufficiente qui. Il numero di coppie che concordano su una colonna è un intero, e un intero che è almeno $m^2 - \frac14$ è almeno $m^2$.

La stima è ottimale? Per $b = 3$ e $a = 4$ afferma $k \ge \frac43$, quindi $k \ge 2$, e l'@exr:dbc-judges-small trova una tabella con $k = 2$. Una ricerca su tutte le tabelle con $b = 3$ e $a \le 7$ trova ogni volta che il valore minimo di $k$ è $\lceil a/3 \rceil$, cioè la stima. La funzione `Agreement` di examples/D11/doublecount calcola $k$ per una tabella. I test la eseguono su 2000 tabelle casuali e verificano la disuguaglianza su ciascuna, e l'@exr:dbc-random-judges chiede quanto le tabelle casuali si avvicinino alla stima.

::: check chk:dbc-pairs
1. Nell'@ex:dbc-packing, sostituisci 7 con 9. Quale stima dà il conteggio per il numero di sottoinsiemi di 3 elementi con a due a due al più un elemento in comune? Quale esempio della Sezione 1 la raggiunge?
2. Calcola $\binom{x}{2} + \binom{7 - x}{2}$ per $x = 0, 1, \dots, 7$, e verifica che il valore minimo è $m^2 = 9$.
3. Nella @fig:dbc-judges, elenca le 10 coppie di giudici e il numero di concorrenti su cui ogni coppia concorda. Verifica che il totale sia 32.
:::
