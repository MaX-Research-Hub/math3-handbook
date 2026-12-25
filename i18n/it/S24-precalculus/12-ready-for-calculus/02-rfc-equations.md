---
title: "Equazioni che l'algebra non può risolvere"
source: content/S24-precalculus/12-ready-for-calculus/02-rfc-equations.md
source_hash: "bf176995"
translator: agent
reviewed_by: ""
---

Un logaritmo risolve $2^x = 8$, ma nessun passaggio algebrico risolve $2^x = x + 2$: l'incognita sta insieme in un esponente e in una somma. Lo stesso vale per $\cos x = x$ e $x e^x = 1$. Le soluzioni si trovano, con quanti decimali vogliamo, usando due strumenti: un grafico che mostra dove sono e un cambio di segno che le intrappola una per una.

## Contare le soluzioni con un grafico

Scrivi l'equazione come $f(x) = g(x)$, disegna i due grafici e conta le intersezioni. La @fig:rfc-crossings mostra le nostre tre equazioni.

::: figure fig:rfc-crossings {fig=s24-rfc-crossings width=1}
(a) La retta $y = x$ taglia $y = \cos x$ una volta, vicino a $x = 0.74$. (b) La retta $y = x + 2$ taglia $y = 2^x$ due volte, vicino a $x = -1.69$ e in $x = 2$. (c) Per $x > 0$, $y = e^x$ taglia $y = \frac{1}{x}$ una volta, vicino a $x = 0.57$.
:::

La cornice di uno schizzo trasforma il disegno in una dimostrazione di quante sono.

::: example ex:rfc-count (Quante soluzioni?)
*$\cos x = x$.* Per $x > 1$, $\cos x \le 1 < x$. Per $x < -1$, $\cos x \ge -1 > x$. Quindi ogni soluzione appartiene a $[-1, 1]$. Su $[-1, 0]$ il coseno è positivo e $x$ no, quindi lì non ci sono soluzioni. Su $[0, 1]$, $\cos x$ decresce e $x$ cresce, quindi la differenza $\cos x - x$ decresce e si annulla al massimo una volta. Se una soluzione c'è, è una sola.

*$x e^x = 1$.* Per $x \le 0$, il primo membro è al massimo 0. Per $x > 0$, entrambi i fattori crescono, quindi il primo membro cresce e assume il valore 1 al massimo una volta.

*$2^x = x + 2$.* Qui $x = 2$ è una soluzione: $4 = 4$. A sinistra, in $x = -2$ la curva sta sopra la retta ($\frac14 > 0$), e in $x = -1$ sta sotto ($\frac12 < 1$). Quindi i grafici si incrociano tra $-2$ e $-1$.
:::

L'ultimo ragionamento è il secondo strumento: la differenza $2^x - x - 2$ cambia segno tra $-2$ e $-1$.

## Il teorema del cambio di segno

S17 ha usato il @thm:pgr-ivt per i polinomi: un polinomio che cambia segno ha uno zero in mezzo. Lo stesso vale per ogni funzione dal grafico senza interruzioni, nel senso che segue. Una funzione $f$ è *continua* su $[a, b]$ se, ogni volta che una successione $x_n$ in $[a, b]$ tende a $c$, i valori $f(x_n)$ tendono a $f(c)$. Ogni funzione costruita dalle funzioni di base del Capitolo 1 con somme, prodotti, quozienti e composizioni ha questa proprietà in ogni punto del suo dominio. La funzione parte intera non ce l'ha: $\lfloor x \rfloor$ salta a ogni intero.

::: theorem thm:rfc-sign-change (Un cambio di segno intrappola uno zero)
Sia $f$ continua su $[a, b]$ con $f(a)$ e $f(b)$ di segno opposto. Allora esiste $c$ con $a < c < b$ tale che $f(c) = 0$.
:::

::: proof
Costruiamo lo zero dimezzando. Poniamo $a_0 = a$ e $b_0 = b$. Dato $[a_n, b_n]$ con un cambio di segno, prendiamo il suo punto medio $m$. Se $f(m) = 0$, abbiamo finito. Altrimenti $f(m)$ ha il segno opposto a quello di $f(a_n)$ o a quello di $f(b_n)$. Teniamo la metà su cui $f$ cambia segno e la chiamiamo $[a_{n+1}, b_{n+1}]$.

Se il processo non si ferma mai, gli estremi sinistri $a_n$ non diminuiscono mai e sono al massimo $b$, quindi per il @thm:sql-monotone tendono a un numero $c$. Le lunghezze sono $b_n - a_n = \frac{b - a}{2^n}$, che tendono a 0, quindi anche $b_n$ tende a $c$. I valori $f(a_n)$ hanno tutti lo stesso segno, e i valori $f(b_n)$ hanno tutti l'altro. Per continuità sia $f(a_n)$ sia $f(b_n)$ tendono a $f(c)$. Il limite di numeri tutti almeno 0 è almeno 0, e il limite di numeri tutti al massimo 0 è al massimo 0. Quindi $f(c) = 0$, e $c$ non è né $a$ né $b$, dove $f$ non è zero. N1 precisa il significato di continuità e dimostra l'affermazione sulle funzioni di base.
:::

La dimostrazione è anche una ricetta, e a ogni passo le basta il segno di $f$ in un punto.

::: definition def:rfc-bisection (Il metodo di bisezione)
Sia $f$ continua su $[a, b]$ con un cambio di segno. Il **metodo di bisezione** ripete un passo: prendi il punto medio $m$ dell'intervallo corrente, calcola il segno di $f(m)$ e tieni la metà su cui $f$ cambia segno. Dopo $n$ passi, il risultato è il punto medio dell'ultimo intervallo.
:::

::: proposition prop:rfc-halving (L'errore della bisezione)
Dopo $n$ passi del metodo di bisezione su $[a, b]$, l'intervallo ha lunghezza $\frac{b - a}{2^n}$ e contiene uno zero $c$ di $f$. Il suo punto medio $m_n$ soddisfa
$$ |m_n - c| \le \frac{b - a}{2^{n+1}}. $$
:::

::: proof
Ogni passo dimezza la lunghezza, che dopo $n$ passi è $\frac{b - a}{2^n}$. Su ogni intervallo tenuto c'è un cambio di segno, quindi per il @thm:rfc-sign-change contiene uno zero $c$. Un punto di un intervallo dista dal punto medio al massimo metà della lunghezza dell'intervallo.
:::

La stima non dipende da $f$, quindi sappiamo in anticipo quanti passi servono. Sei decimali su $[0, 1]$ richiedono $\frac{1}{2^{n+1}} < 0.000\,000\,5$, cioè $2^{n+1} > 2\,000\,000$. Poiché $2^{21} = 2\,097\,152$, bastano venti passi.

::: example ex:rfc-bisect (La bisezione per $x e^x = 1$)
Sia $f(x) = x e^x - 1$. Allora $f(0) = -1$ e $f(1) = e - 1 = 1.718$, quindi c'è uno zero in $[0, 1]$, e per l'@ex:rfc-count è l'unico. La @fig:rfc-bisection mostra i primi passi.

| passo | intervallo | punto medio $m$ | $f(m)$ | si tiene |
|---|---|---|---|---|
| 1 | $[0, 1]$ | 0.5 | $-0.176$ | metà destra |
| 2 | $[0.5, 1]$ | 0.75 | $+0.588$ | metà sinistra |
| 3 | $[0.5, 0.75]$ | 0.625 | $+0.168$ | metà sinistra |
| 4 | $[0.5, 0.625]$ | 0.5625 | $-0.013$ | metà destra |
| 5 | $[0.5625, 0.625]$ | 0.59375 | $+0.075$ | metà sinistra |
| 6 | $[0.5625, 0.59375]$ | 0.578125 | $+0.031$ | metà sinistra |

Dopo sei passi lo zero sta in $[0.5625, 0.578125]$, di lunghezza $\frac{1}{64}$. Altri due passi danno $[0.5664, 0.5703]$, quindi $x = 0.57$ con due decimali. Venti passi danno $x = 0.567\,143$.
:::

::: figure fig:rfc-bisection {fig=s24-rfc-bisection width=0.65}
Il grafico di $y = x e^x - 1$ su $[0, 1]$ e i primi cinque intervalli del metodo di bisezione, numerati a partire da 0. Ogni barra è lunga metà di quella sopra, e ogni barra contiene lo zero vicino a $0.567$, indicato dalla linea tratteggiata.
:::

Venti passi su $\cos x - x$ e $[0, 1]$ danno $0.739\,085$, il numero del tasto del coseno nella @prop:sql-cos. Per $2^x = x + 2$ su $[-2, -1]$, danno $-1.690\,093$.

## Ancora l'iterazione

Il Capitolo 8 ha incontrato un secondo metodo. Per risolvere $x = g(x)$, ripeti $x_{n+1} = g(x_n)$ a partire da un valore iniziale $x_0$. Se i termini tendono a $L$ e $g$ è continua, allora $L = g(L)$ è un [[fixed-point-of-function|punto fisso]], come mostra il diagramma a ragnatela della @def:sql-cobweb.

::: example ex:rfc-iterate (Un'equazione, due modi di scriverla)
L'equazione $2^x = x + 2$ si può scrivere come $x = 2^x - 2$ oppure, per $x > -2$, come $x = \log_2(x + 2)$.

Con $g(x) = 2^x - 2$ e $x_0 = 0$, i termini sono
$$ 0, \quad -1, \quad -1.5, \quad -1.646, \quad -1.681, \quad -1.688, \quad -1.690, \ldots $$
Si avvicinano alla soluzione di sinistra, $-1.690$. Partendo da $x_0 = 2.1$, invece, scappano: $2.287$, $2.881$, $5.365$, $39.2$. L'altra soluzione, 2, le respinge.

Con $g(x) = \log_2(x + 2)$ e $x_0 = 1$, i termini sono $1.585$, $1.842$, $1.942$, $1.979$, $1.992$. Si avvicinano a 2, la soluzione che la prima forma non riusciva a raggiungere.
:::

Nell'intersezione in 2, il grafico di $2^x - 2$ è più ripido della retta $y = x$, e il diagramma a ragnatela si allontana. Il grafico di $\log_2(x + 2)$ lì è più piatto, e il diagramma a ragnatela si avvicina. N1 dimostra che l'iterazione converge vicino a un punto fisso dove la pendenza di $g$ ha modulo minore di 1. La bisezione ha bisogno solo di un cambio di segno e non fallisce mai, ma a ogni passo guadagna una sola cifra binaria.

::: pitfall pit:rfc-false-change (Un cambio di segno attraverso un buco, o un contatto senza cambio di segno)
La funzione $\frac{1}{x}$ vale $-1$ in $-1$ e $1$ in $1$, eppure non ha uno zero: non è definita in 0, e la bisezione si chiude sul buco. Controlla il dominio prima di fidarti di un cambio di segno. Al contrario, $(x - 1)^2 e^x = 0$ ha una soluzione dove il grafico tocca l'asse senza attraversarlo. Non c'è nessun cambio di segno, e la bisezione non può trovarla.
:::

::: check chk:rfc-equations
1. Dimostra che $x^3 + x = 1$ ha una soluzione in $[0, 1]$, e fai due passi del metodo di bisezione.
2. Quanti passi di bisezione su $[2, 3]$ garantiscono un errore inferiore a $0.001$?
3. La funzione $\tan x$ è negativa in $x = 2$ e positiva in $x = 4$. L'equazione $\tan x = 0$ ha una soluzione in $(2, 4)$? Il cambio di segno lo dimostra?
4. Usa un grafico per contare le soluzioni di $\ln x = x - 2$.
:::
