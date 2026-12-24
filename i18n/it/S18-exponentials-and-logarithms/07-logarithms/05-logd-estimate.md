---
title: "Stimare i logaritmi a mano"
source: content/S18-exponentials-and-logarithms/07-logarithms/05-logd-estimate.md
source_hash: "3d2063ed"
translator: agent
reviewed_by: ""
---

Prima delle calcolatrici i logaritmi si trovavano confrontando potenze. Il metodo è ancora il modo più rapido per verificare una calcolatrice e porta a una dimostrazione che alcuni logaritmi non sono frazioni.

## Catturare un logaritmo tra due frazioni

::: proposition prop:logd-estimate (Un logaritmo e una frazione)
Sia $b > 1$ e $y > 0$, e siano $p$ e $q$ numeri interi con $q \ge 1$. Allora $\frac{p}{q} < \log_b y$ se e solo se $b^p < y^q$. Lo stesso vale con $>$ o $=$ al posto di $<$.
:::

::: proof
La funzione logaritmica con base $b > 1$ è crescente (@thm:logd-inverse), e lo è anche $x \mapsto b^x$. Quindi $\frac{p}{q} < \log_b y$ se e solo se $b^{p/q} < b^{\log_b y} = y$. Per la @prop:logd-compare, ciò vale se e solo se $b^p < y^q$. Gli stessi passi valgono per $>$ e $=$.
:::

Quindi ogni confronto tra due potenze intere fornisce una stima per un logaritmo. Serve solo una moltiplicazione.

::: example ex:logd-log2-3
Stringi $\log_2 3$ tra due frazioni.

(a) $3^2 = 9 > 8 = 2^3$. Con $p = 3$ e $q = 2$, la @prop:logd-estimate dà $\log_2 3 > \frac{3}{2}$.

(b) $3^5 = 243 < 256 = 2^8$. Con $p = 8$ e $q = 5$, si ha $\log_2 3 < \frac{8}{5}$.

Quindi $1.5 < \log_2 3 < 1.6$. Per stime più strette servono potenze più grandi: $3^{12} = 531\,441 > 524\,288 = 2^{19}$ dà $\log_2 3 > \frac{19}{12} \approx 1.5833$. Una calcolatrice dà $\log_2 3 = 1.58496\ldots$
:::

::: example ex:logd-log2
Stringi $\log 2$ tra due frazioni. Qui $b = 10$ e $y = 2$, quindi confrontiamo potenze di 10 con potenze di 2. Poiché $10^3 = 1000 < 1024 = 2^{10}$, si ha $\log 2 > \frac{3}{10}$. Poiché $10^4 = 10\,000 > 8192 = 2^{13}$, si ha $\log 2 < \frac{4}{13} \approx 0.3077$. Quindi $0.3 < \log 2 < 0.308$.
:::

La @fig:logd-squeeze mostra le stime di $\log_2 3$ su una retta dei numeri. Ogni coppia di potenze vicine tra loro dà una frazione vicina al logaritmo.

::: figure fig:logd-squeeze {fig=s18-logd-squeeze width=1}
Frazioni intorno a $\log_2 3 = 1.58496\ldots$ (a) Le prime stime: $\frac{3}{2}$ da $3^2 > 2^3$ e $\frac{8}{5}$ da $3^5 < 2^8$. (b) Un ingrandimento di un tratto di lunghezza $0.005$: $\frac{19}{12}$ da $3^{12} > 2^{19}$ e $\frac{65}{41}$ da $3^{41} < 2^{65}$.
:::

## Un logaritmo che non è una frazione

Le stime di $\log_2 3$ si avvicinano sempre di più, ma nessuna frazione gli è mai uguale.

::: proposition prop:logd-irrational (Il logaritmo in base 2 di 3 è irrazionale)
Il numero $\log_2 3$ non è una frazione.
:::

::: proof
Supponiamo che $\log_2 3 = \frac{p}{q}$ con numeri interi $p$ e $q \ge 1$. Poiché $2 < 3$, la @prop:logd-estimate dà $\log_2 3 > 1$, quindi $p > q \ge 1$. Per la @prop:logd-estimate con il segno $=$, si ottiene $2^p = 3^q$. Il membro di sinistra è pari, perché $p \ge 1$. Il membro di destra è dispari, perché è un prodotto di numeri dispari. Un numero pari non è mai uguale a un numero dispari. Quindi l'ipotesi è falsa e $\log_2 3$ non è una frazione.
:::

Lo stesso ragionamento vale per molti logaritmi. Per esempio, $\log 2$ non è una frazione: $\log 2 = \frac{p}{q}$ darebbe $10^p = 2^q$ con $p \ge 1$, e 5 divide il membro di sinistra ma non quello di destra (@exr:logd-irrational-log2).

::: pitfall pit:logd-calculator-fraction
Uno studente dice: «La mia calcolatrice mostra $\log_2 3 = 1.584962501$. Quella è la frazione $\frac{1\,584\,962\,501}{1\,000\,000\,000}$, quindi $\log_2 3$ è una frazione.» Lo schermo mostra un valore arrotondato. Il numero esatto ha infinite cifre decimali che non si ripetono mai, per la @prop:logd-irrational. La frazione sullo schermo è vicina a $\log_2 3$, ma non le è uguale.
:::

## Quinte e ottave

In musica, due note separate da un'ottava hanno frequenze in rapporto $2 : 1$. Due note separate da una quinta hanno frequenze in rapporto $3 : 2$. Partiamo da una nota e saliamo per quinte. Dopo 12 quinte la frequenza è stata moltiplicata per $\left(\frac{3}{2}\right)^{12} \approx 129.7$. È un numero vicino a $2^7 = 128$, cioè sette ottave, ma non uguale.

Per la $m$-esima quinta, sia $t_m$ l'esponente tale che $2^{t_m} = \left(\frac{3}{2}\right)^m$. Allora $t_m$ conta le ottave che coprono le $m$ quinte. La @fig:logd-fifths mostra $t_0, t_1, \ldots, t_{12}$ su una retta dei numeri. Il punto $t_{12} \approx 7.02$ si trova poco oltre 7.

::: figure fig:logd-fifths {fig=s18-logd-fifths width=1}
Dodici quinte e sette ottave. I segni sopra la retta mostrano gli esponenti $t_m$ con $2^{t_m} = \left(\frac{3}{2}\right)^m$, per $m = 0, 1, \ldots, 12$, a passi di circa $0.585$. I segni sotto la retta mostrano le ottave $0, 1, \ldots, 7$. La dodicesima quinta cade a circa $7.02$, poco oltre la settima ottava.
:::

Esiste un numero $m \ge 1$ di quinte che copra un numero intero $n$ di ottave? Allora $\left(\frac{3}{2}\right)^m = 2^n$, quindi $3^m = 2^{m + n}$. Ancora una volta il membro di sinistra è dispari e quello di destra è pari. Quindi nessuna catena di quinte si chiude mai esattamente. I pianoforti dividono l'ottava in 12 passi uguali di rapporto $2^{1/12}$, e usano 7 passi, $2^{7/12} \approx 1.4983$, al posto della quinta $1.5$. Il piccolo errore è il prezzo di un cerchio chiuso di 12 note.

::: check chk:logd-estimate
1. Usa $5^2 = 25 < 32 = 2^5$ per dare una stima di $\log_2 5$. È una stima dal basso o dall'alto?
2. Usa $3^4 = 81 < 100 = 10^2$ per dare una stima di $\log 3$.
3. Perché $\log_2 8$ è una frazione, mentre $\log_2 3$ non lo è?
4. $\left(\frac{3}{2}\right)^{12}$ è maggiore o minore di $2^7$? Confronta $3^{12}$ con $2^{19}$.
:::
