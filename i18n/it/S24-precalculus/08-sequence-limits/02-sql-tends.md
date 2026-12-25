---
title: "Che cosa significa tendere a un numero"
source: content/S24-precalculus/08-sequence-limits/02-sql-tends.md
source_hash: "66088e51"
translator: agent
reviewed_by: ""
---

«I termini si avvicinano a 1» è una descrizione, non una definizione. Ci serve un criterio che una successione soddisfi oppure no, senza un disegno e senza una tabella. È quello che S20 ha usato per la somma di una serie nella @def:inf-sum. Da un certo punto in poi, ogni termine deve distare dal limite meno di una data tolleranza, per quanto piccola sia la tolleranza.

## La definizione

::: definition def:sql-limit (Il limite di una successione)
Un numero $L$ è il **limite di una successione** $a_1, a_2, a_3, \dots$ se per ogni tolleranza $\varepsilon > 0$ esiste un numero intero $N$ tale che
$$ |a_n - L| < \varepsilon \quad \text{per ogni } n \ge N. $$
Allora diciamo che la successione *tende a* $L$, oppure *converge a* $L$, e scriviamo
$$ \lim_{n \to \infty} a_n = L \qquad \text{oppure} \qquad a_n \to L. $$
Una successione che ha un limite è *convergente*, e una che non ne ha nessuno è *divergente*.
:::

Il simbolo $\varepsilon$ è la lettera greca epsilon. Per la @sec:ieq-absolute, la disuguaglianza $|a_n - L| < \varepsilon$ dice che $a_n$ appartiene all'intervallo aperto da $L - \varepsilon$ a $L + \varepsilon$. Nel disegno dei punti, questo intervallo è una fascia orizzontale attorno all'altezza $L$. La definizione dice: per ogni fascia attorno a $L$, per quanto sottile, i punti a partire da un certo indice ci stanno tutti dentro. L'indice $N$ può dipendere da $\varepsilon$, e una fascia più sottile di solito richiede un $N$ più grande. Il simbolo $\infty$ in $\lim_{n \to \infty}$ non è un numero. Fa parte di un modo di dire: «quando $n$ cresce senza fine».

Conviene pensare alla definizione come a una partita tra due giocatori. Uno sceglie una tolleranza $\varepsilon$, piccola quanto vuole. L'altro deve rispondere con un $N$ che vada bene. Il limite è $L$ se il secondo giocatore può sempre rispondere.

::: example ex:sql-one-over-n (La successione 1/n)
Dimostriamo che $\frac{1}{n} \to 0$. Sia $\varepsilon > 0$. Scegli un numero intero $N > \frac{1}{\varepsilon}$. Per ogni $n \ge N$,
$$ \left|\frac1n - 0\right| = \frac1n \le \frac1N < \varepsilon. $$
Per $\varepsilon = 0.001$ funziona la risposta $N = 1001$, e per $\varepsilon = 10^{-6}$ funziona la risposta $N = 1\,000\,001$.
:::

Allo stesso modo, $\frac{1}{\sqrt n} \to 0$: scegli $N > \frac{1}{\varepsilon^2}$, così che $\sqrt{n} \ge \sqrt N > \frac{1}{\varepsilon}$ per $n \ge N$. E una successione costante $a_n = c$ tende a $c$, con $N = 1$ per ogni $\varepsilon$.

::: example ex:sql-rational (Un quoziente che tende a 2)
Sia $a_n = \frac{2n + 1}{n + 3}$. I primi termini sono $0.75$, $1$, $1.17$, $1.29$, e per $n$ grande il numeratore è circa il doppio del denominatore. Dimostriamo che $a_n \to 2$. Calcoliamo prima la distanza da 2:
$$ a_n - 2 = \frac{2n + 1 - 2(n + 3)}{n + 3} = -\frac{5}{n + 3}, \qquad \text{quindi} \qquad |a_n - 2| = \frac{5}{n + 3}. $$
Sia $\varepsilon > 0$. Allora $\frac{5}{n + 3} < \varepsilon$ esattamente quando $n + 3 > \frac{5}{\varepsilon}$. Quindi funziona qualsiasi numero intero $N > \frac{5}{\varepsilon} - 3$. Per $\varepsilon = 0.1$ serve $n > 47$, quindi $N = 48$, come mostra la @fig:sql-band.
:::

::: figure fig:sql-band {fig=s24-sql-band width=0.9}
I termini $a_n = \frac{2n + 1}{n + 3}$ e la fascia da $1.9$ a $2.1$. Il termine $a_{47} = 1.9$ è sul bordo della fascia, e ogni termine da $N = 48$ in poi ci sta dentro.
:::

Il metodo dell'esempio funziona per molte successioni. Scrivi $|a_n - L|$ in una forma breve, maggiorala con un'espressione facile da rendere piccola e risolvi rispetto a $n$. Non serve che $N$ sia il più piccolo possibile. Qualsiasi $N$ che funzioni è una risposta corretta, e uno più grande spesso è più facile da trovare.

::: pitfall pit:sql-closer (Avvicinarsi non basta)
I termini di $\frac1n$ si avvicinano a $-1$ a ogni passo, poiché $\frac1n + 1$ decresce. Eppure $-1$ non è il limite: la distanza da $-1$ non scende mai sotto 1. La definizione richiede che la distanza scenda sotto ogni tolleranza, non solo che diminuisca. Inoltre, la distanza non deve per forza diminuire a ogni passo. La successione $\frac{1 + (-1)^n}{n}$ è $0, 1, 0, \frac12, 0, \frac13, \dots$ e tende a 0, benché si allontani da 0 a ogni passo pari e raggiunga 0 a ogni passo dispari.
:::

## Il limite è unico

Una successione può tendere a due numeri insieme? Il disegno dice di no: due altezze diverse hanno fasce che non si incontrano, e i punti non possono stare in entrambe. La disuguaglianza triangolare lo trasforma in una dimostrazione.

::: proposition prop:sql-unique (Una successione ha al massimo un limite)
Se $a_n \to L$ e $a_n \to M$, allora $L = M$.
:::

::: proof
Supponiamo che $L \ne M$ e sia $\varepsilon = \frac{|L - M|}{2} > 0$. Esiste un $N_1$ con $|a_n - L| < \varepsilon$ per $n \ge N_1$, e un $N_2$ con $|a_n - M| < \varepsilon$ per $n \ge N_2$. Prendiamo $n$ più grande di entrambi. Per il @thm:ieq-triangle,
$$ |L - M| = |(L - a_n) + (a_n - M)| \le |a_n - L| + |a_n - M| < 2\varepsilon = |L - M|, $$
che è impossibile. Quindi $L = M$.
:::

Possiamo quindi parlare del limite. Lo stesso ragionamento mostra che alcune successioni non ne hanno nessuno.

::: example ex:sql-alternating (La successione (-1) elevato a n non ha limite)
Supponiamo che $(-1)^n \to L$. Prendiamo $\varepsilon = 1$. Da un certo $N$ in poi, ogni termine dista da $L$ meno di 1. Tra questi termini ci sono 1 e $-1$, quindi $|1 - L| < 1$ e $|-1 - L| < 1$. Allora per il @thm:ieq-triangle
$$ 2 = |(1 - L) + (L + 1)| \le |1 - L| + |L + 1| < 2, $$
che è impossibile. Quindi $(-1)^n$ è divergente.
:::

## Una successione convergente è limitata

Una successione è *limitata* se esiste un numero $B$ con $|a_n| \le B$ per ogni $n$, così che tutti i suoi punti stiano in una sola fascia attorno all'asse.

::: proposition prop:sql-bounded (Le successioni convergenti sono limitate)
Ogni successione convergente è limitata.
:::

::: proof
Sia $a_n \to L$. Prendiamo $\varepsilon = 1$: esiste un $N$ con $|a_n - L| < 1$ per $n \ge N$. Per questi $n$, il @thm:ieq-triangle dà $|a_n| \le |a_n - L| + |L| < 1 + |L|$. Restano solo i termini $a_1, \dots, a_{N-1}$, che sono in numero finito. Sia $B$ il più grande tra i numeri $|a_1|, \dots, |a_{N-1}|$ e $1 + |L|$. Allora $|a_n| \le B$ per ogni $n$.
:::

L'enunciato inverso è falso: $(-1)^n$ è limitata da 1 e non ha limite. Ma la proposizione dà un modo rapido per riconoscere una successione divergente. La successione $\sqrt{n}$ non è limitata, quindi non ha limite.

::: check chk:sql-tends
1. Per $a_n = \frac{3}{n}$, trova un $N$ tale che $|a_n| < 0.01$ per ogni $n \ge N$.
2. Dimostra che $\frac{n}{n + 1} \to 1$. Per $\varepsilon = 0.05$, qual è il più piccolo $N$ che funziona?
3. La successione $1, 0, 1, 0, \dots$ ha un limite? Usa il ragionamento dell'@ex:sql-alternating.
4. Indica una successione limitata che non ha limite, e una non limitata.
:::
