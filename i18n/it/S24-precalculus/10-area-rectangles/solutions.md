---
title: Soluzioni
source: content/S24-precalculus/10-area-rectangles/solutions.md
source_hash: "f843f101"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:are-rectangles
1. $\Delta x = \frac12$, quindi $L_4 = \frac12(0 + \frac12 + 1 + \frac32) = 1.5$ e $R_4 = \frac12(\frac12 + 1 + \frac32 + 2) = 2.5$. Il triangolo ha area 2, la media delle due somme.
2. $\Delta x = 1$, quindi $L_2 = f(0) + f(1) = 1 + 2 = 3$ e $R_2 = f(1) + f(2) = 2 + 9 = 11$. La funzione cresce, quindi $R_2$ è maggiore dell'area.
3. Lo scarto è $\frac{(8 - 0) \cdot 2}{n} = \frac{16}{n}$, che è al massimo $0.01$ per $n \ge 1600$.
4. $\frac1x$ decresce, quindi la somma sinistra è maggiore: $L_2 = 1 + \frac12 = 1.5$ e $R_2 = \frac12 + \frac13 = 0.833$.
:::

::: answer chk:are-sums
1. $\frac{27}{3} = 9$, e $\frac{27 - 8}{3} = \frac{19}{3}$.
2. $\frac{16 - 1}{4} = \frac{15}{4}$.
3. $x^2 = 2x + 3$ dà $x = -1$ e $x = 3$. L'ampiezza è 4, quindi l'area è $\frac{4^3}{6} = \frac{32}{3}$.
4. Prendi $c = 3$ e $t = 2$ nella @prop:are-stretch: l'area da 3 a 6 è uguale all'area da 1 a 2.
:::

::: answer chk:are-midpoint-trapezoid
1. $\Delta x = 1$ e i punti medi sono $\frac12$ e $\frac32$, quindi $M_2 = \frac18 + \frac{27}{8} = 3.5$. $T_2 = \frac02 + 1 + \frac82 = 5$. L'area 4 sta tra loro: $M_2$ è troppo piccola di $0.5$ e $T_2$ è troppo grande di $1$.
2. $T_4 = 1 \cdot \left(\frac32 + 5 + 6 + 6 + \frac42\right) = 20.5$.
3. $\frac{1}{12n^2} < 10^{-6}$ quando $n^2 > 83\,333.3$, quindi $n \ge 289$.
4. Il grafico è una retta, quindi si applica la @prop:are-lines. $M_1 = 5 \cdot f(2.5) = 5 \cdot 6 = 30$, l'area del trapezio $\frac{1 + 11}{2} \cdot 5$.
:::

::: answer chk:are-distance
1. $20 \cdot 30 + 25 \cdot 40 = 1600$ metri. Il grafico ha due tratti orizzontali, alle altezze 20 e 25.
2. Con $\Delta t = 5$, $L_3 = 5(2 + 3 + 5) = 50$ e $R_3 = 5(3 + 5 + 6) = 70$. Lo spazio percorso sta tra 50 m e 70 m.
3. La velocità è negativa fino a $t = 2$, con un triangolo di area $\frac12 \cdot 2 \cdot 2 = 2$ sotto l'asse, e positiva dopo, con un triangolo di area $\frac12 \cdot 4 \cdot 4 = 8$ sopra. La variazione di posizione è $8 - 2 = 6$ m, e lo spazio percorso è $8 + 2 = 10$ m.
4. La velocità è 0 per $t = 2$, quindi la palla sale di $\frac12 \cdot 2 \cdot 20 = 20$ m. Da $t = 2$ a $4$ la velocità è negativa, con area $\frac12 \cdot 2 \cdot 20 = 20$. Per $t = 4$ la palla è tornata alla sua altezza iniziale.
:::

::: answer chk:are-area-function
1. $A(x) = 3(x - 1)$ per $x \ge 1$, un rettangolo. $A(x) = x^2$, un triangolo con base $x$ e altezza $2x$.
2. $\frac{81}{4} - \frac{16}{4} = \frac{65}{4}$.
3. $\frac{(x + h)^2 - x^2}{2h} = \frac{2xh + h^2}{2h} = x + \frac{h}{2}$, che tende a $x$.
4. $A(2) = 12 - 8 = 4$, quindi l'oggetto è 4 unità avanti rispetto al punto di partenza. La pendenza della corda da 2 a $2 + h$ è $\frac{A(2 + h) - 4}{h} = -3h - h^2$, che tende a 0. Quindi la velocità in $x = 2$ è 0: l'oggetto si ferma per un momento, poi $A$ decresce, quindi torna indietro.
:::

## Esercizi

::: solution exr:are-four-sums
$\Delta x = \frac12$ e i valori in $0, \frac12, 1, \frac32, 2$ sono $1, 1.25, 2, 3.25, 5$. Quindi $L_4 = \frac12(1 + 1.25 + 2 + 3.25) = 3.75$ e $R_4 = \frac12(1.25 + 2 + 3.25 + 5) = 5.75$. $T_4 = 4.75$, e con i punti medi $\frac14, \frac34, \frac54, \frac74$, $M_4 = \frac12(1.0625 + 1.5625 + 2.5625 + 4.0625) = 4.625$. L'area è $\frac83 + 2 = \frac{14}{3} = 4.667$. La funzione cresce e il suo grafico è concavo verso l'alto, quindi $L_4$ e $M_4$ sono sotto l'area, e $R_4$ e $T_4$ sopra.
:::

::: solution exr:are-line
$R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{kb}{n} = \frac{b^2}{n^2} \cdot \frac{n(n + 1)}{2} = \frac{b^2}{2}\left(1 + \frac1n\right)$ per la @prop:gau-first-n. La somma sinistra è la somma destra senza l'ultimo termine $\frac{b}{n} \cdot b$, quindi $L_n = \frac{b^2}{2}\left(1 + \frac1n\right) - \frac{b^2}{n} = \frac{b^2}{2}\left(1 - \frac1n\right)$. Entrambe tendono a $\frac{b^2}{2}$, l'area del triangolo con base $b$ e altezza $b$.
:::

::: solution exr:are-how-many
(a) Lo scarto è $\frac{e - 1}{n} \le 0.001$ per $n \ge 1719$. (b) La funzione decresce, e lo scarto è $\frac{(1 - 0.1) \cdot 9}{n} = \frac{8.1}{n}$, quindi $n \ge 8100$. (c) Lo scarto è $\frac{(8 - 1) \cdot 1}{n} = \frac7n$, quindi $n \ge 7000$.
:::

::: solution exr:are-areas
(a) $\frac{6^3}{3} = 72$. (b) $\frac{2^4}{4} = 4$. (c) Il triangolo sotto $y = x$ meno la regione sotto $x^2$: $\frac12 - \frac13 = \frac16$. (d) Ogni somma di $3x^2 + 2$ è 3 volte la stessa somma di $x^2$ più $2 \cdot 1$, poiché i termini $2\,\Delta x$ hanno somma 2. Per il @thm:sql-rules le somme tendono a $3 \cdot \frac13 + 2 = 3$, e il teorema del confronto dà l'area 3.
:::

::: solution exr:are-segment
(a) $x^2 = x + 2$ dà $x = -1$ e $x = 2$, quindi l'ampiezza è 3 e l'area è $\frac{27}{6} = \frac92$. (b) $x^2 = 4$ dà $x = \pm 2$, quindi l'area è $\frac{4^3}{6} = \frac{32}{3}$.
:::

::: solution exr:are-braking
La velocità decresce, quindi su ogni intervallo di 2 secondi è compresa tra le letture ai due estremi. Quindi lo spazio percorso sta tra $R_4 = 2(26 + 20 + 12 + 0) = 116$ m e $L_4 = 2(30 + 26 + 20 + 12) = 176$ m. La somma dei trapezi dà $T_4 = 146$ m. Le due stime sono sicure solo se tra una lettura e l'altra la velocità non fa che diminuire.
:::

::: solution exr:are-negative
Sia $a < 0 < b$. La riflessione rispetto all'asse $y$ trasforma la regione sotto $x^2$ da $a$ a 0 nella regione da 0 a $-a$, quindi la sua area è $\frac{(-a)^3}{3} = -\frac{a^3}{3}$. Aggiungendo l'area da 0 a $b$ si ottiene $\frac{b^3}{3} - \frac{a^3}{3}$. Sia $a < b \le 0$. La riflessione trasforma la regione da $a$ a $b$ nella regione da $-b$ a $-a$, con $0 \le -b < -a$. La sua area è $\frac{(-a)^3 - (-b)^3}{3} = \frac{b^3 - a^3}{3}$.
:::

::: solution exr:are-sqrt-exact
Il rettangolo $[0, 4] \times [0, 2]$ ha area 8. Il grafico di $y = \sqrt x$ lo divide nella regione sotto il grafico e nella regione dei punti con $0 \le y \le 2$ e $0 \le x \le y^2$. Scambiando i ruoli di $x$ e $y$, la seconda regione è la regione sotto $y^2$ da 0 a 2, di area $\frac83$. Quindi l'area sotto $\sqrt x$ è $8 - \frac83 = \frac{16}{3}$.
:::

::: solution exr:are-signed-cube
Il grafico è sotto l'asse da $-1$ a 0 e sopra da 0 a 2. La parte sotto è la riflessione rispetto all'origine della regione sotto $x^3$ da 0 a 1, quindi ha area $\frac14$. La parte sopra ha area $\frac{16}{4} = 4$. L'area con segno è $4 - \frac14 = \frac{15}{4}$, che è uguale a $\frac{16 - 1}{4}$. L'area totale è $4 + \frac14 = \frac{17}{4}$.
:::

::: solution exr:are-sketch
Per $0 \le x \le 2$ la regione è un trapezio con lati paralleli 2 e $2 - x$ e ampiezza $x$, quindi $A(x) = \frac{(2 + 2 - x)\,x}{2} = 2x - \frac{x^2}{2}$. Per $2 < x \le 4$ un triangolo di area $\frac{(x - 2)^2}{2}$ sta sotto l'asse, quindi $A(x) = 2 - \frac{(x - 2)^2}{2} = 2x - \frac{x^2}{2}$ di nuovo. Il grafico è un arco di parabola. $A$ cresce su $[0, 2]$, dove $f > 0$ aggiunge area, e decresce su $[2, 4]$, dove $f < 0$ la sottrae. È massima in $x = 2$, con $A(2) = 2$, e $A(4) = 0$.
:::

::: hint exr:are-simpson
Calcola entrambi i membri per ciascuna delle quattro potenze. Per l'ultimo punto, osserva che l'area, le somme e la regola rispettano tutte i multipli e le somme di funzioni.
:::

::: solution exr:are-simpson
Per $f = 1$: $\frac b6(1 + 4 + 1) = b$. Per $f = x$: $\frac b6\left(0 + 2b + b\right) = \frac{b^2}{2}$. Per $f = x^2$: $\frac b6\left(0 + b^2 + b^2\right) = \frac{b^3}{3}$. Per $f = x^3$: $\frac b6\left(0 + \frac{b^3}{2} + b^3\right) = \frac{b^4}{4}$. Tutte e quattro coincidono con il @thm:are-powers. Per $f = px^3 + qx^2 + rx + s$, ogni somma sinistra o destra di $f$ è $p$ volte la somma di $x^3$ più $q$ volte la somma di $x^2$, e così via. Per il @thm:sql-rules l'area di $f$ è $p\frac{b^4}{4} + q\frac{b^3}{3} + r\frac{b^2}{2} + sb$. La regola $\frac b6\left(f(0) + 4f\left(\frac b2\right) + f(b)\right)$ si spezza nello stesso modo, quindi dà lo stesso numero.
:::

::: hint exr:are-fourth
Scrivi la somma destra come $\frac{b^5}{n^5}$ per la somma delle quarte potenze, e dividi ogni fattore della formula per $n$.
:::

::: solution exr:are-fourth
$R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{k^4 b^4}{n^4} = \frac{b^5}{30}\left(1 + \frac1n\right)\left(2 + \frac1n\right)\left(3 + \frac3n - \frac{1}{n^2}\right)$, che tende a $\frac{b^5}{30} \cdot 1 \cdot 2 \cdot 3 = \frac{b^5}{5}$. La somma sinistra è $L_n = R_n - \frac{b^5}{n}$, con lo stesso limite. Per la @prop:are-between e il teorema del confronto, l'area è $\frac{b^5}{5}$. Con $b = 2$ e $b = 1$ questo dà l'area $\frac{31}{5}$ dell'@ex:are-fourth-power.
:::

::: hint exr:are-log3
Il grafico di $\frac1x$ è concavo verso l'alto, quindi la @sec:are-midpoint-trapezoid dice quale somma è troppo piccola.
:::

::: solution exr:are-log3
$\Delta x = \frac12$. I punti medi sono $1.25, 1.75, 2.25, 2.75$, quindi $M_4 = \frac12(0.8 + 0.5714 + 0.4444 + 0.3636) = 1.0898$. Gli estremi danno $T_4 = \frac12\left(\frac12 + \frac23 + \frac12 + \frac25 + \frac16\right) = 1.1167$. Il grafico è concavo verso l'alto, quindi $M_4 \le \ln 3 \le T_4$, e infatti $\ln 3 = 1.0986$. La regione da 1 a 9 è formata dalla regione da 1 a 3 e dalla regione da 3 a 9. Per la @prop:are-stretch con $c = 3$ e $t = 3$, la seconda ha la stessa area della prima.
:::

::: hint exr:are-harmonic
$H_n$ è la somma sinistra di $\frac1x$ su $[1, n + 1]$ con strisce di ampiezza 1, e $H_n - 1$ è la somma destra su $[1, n]$.
:::

::: solution exr:are-harmonic
La funzione $\frac1x$ decresce, quindi per la @prop:are-between la somma sinistra su $[1, n + 1]$ è almeno l'area: $H_n \ge \ln(n + 1)$. È strettamente maggiore, poiché il primo rettangolo sporge sopra la curva. La somma destra su $[1, n]$ è al massimo l'area: $\frac12 + \dots + \frac1n \le \ln n$, quindi $H_n \le 1 + \ln n$. Data una soglia $M$, $\ln(n + 1) > M$ per $n + 1 > e^M$, quindi $H_n \to \infty$. Per $n = 1000$: $6.909 < H_{1000} \le 7.908$. Infatti $H_{1000} = 7.485$.
:::

::: hint exr:are-circle
La funzione decresce su $[0, 1]$ da 1 a 0, quindi lo scarto tra le somme è $\frac1n$, e per $\pi$ è $\frac4n$.
:::

::: solution exr:are-circle
I valori in $\frac14, \frac12, \frac34, 1$ sono $0.9682, 0.8660, 0.6614, 0$. Quindi $R_4 = \frac14 \cdot 2.4956 = 0.6239$ e $L_4 = R_4 + \frac14 = 0.8739$. Moltiplicando per 4 si ottiene $2.496 < \pi < 3.496$. Lo scarto per $\pi$ è $\frac4n \le 0.01$ per $n \ge 400$. Il grafico è concavo verso il basso, quindi la somma dei punti medi è troppo grande ma molto più vicina: $4M_4 = 3.184$ e $4M_{20} = 3.1454$. Il suo errore qui diminuisce più lentamente di $\frac{1}{n^2}$, perché la circonferenza ha una tangente verticale in $x = 1$.
:::

::: hint exr:are-exp
La somma destra è $h\left(e^h + e^{2h} + \dots + e^{nh}\right)$, una serie geometrica di ragione $e^h$. Per il limite, la @prop:enum-chord racchiude tra due stime $e^h$ e $\frac{e^h - 1}{h}$.
:::

::: solution exr:are-exp
Con $h = \frac1n$, $R_n = h \sum_{k=1}^{n} e^{kh} = h\,e^h \cdot \frac{e^{nh} - 1}{e^h - 1} = (e - 1) \cdot \frac{h\,e^h}{e^h - 1}$, poiché $e^{nh} = e$. Per la @prop:enum-chord, per $n \ge 2$, $1 + h < e^h < \frac{1}{1 - h}$, quindi $e^h \to 1$ per il teorema del confronto. Inoltre $1 < \frac{e^h - 1}{h} < \frac{1}{1 - h}$, quindi $\frac{e^h - 1}{h} \to 1$. Per il @thm:sql-rules, $R_n \to (e - 1) \cdot \frac{1}{1} = e - 1$. La somma sinistra è $R_n - (e - 1)h$, con lo stesso limite, quindi l'area è $e - 1$. La funzione area da 0 è $e^x - 1$, e per il @thm:are-slope-height la sua pendenza in $x$ è $e^x$, l'altezza della curva.
:::
