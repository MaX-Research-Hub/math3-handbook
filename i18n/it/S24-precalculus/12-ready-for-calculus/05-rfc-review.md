---
title: "Uno sguardo indietro, uno sguardo avanti"
source: content/S24-precalculus/12-ready-for-calculus/05-rfc-review.md
source_hash: "45c039db"
translator: agent
reviewed_by: ""
---

Questo libro ha quattro parti. I Capitoli 1-3 hanno messo insieme una cassetta degli attrezzi per le funzioni. I Capitoli 4-7 hanno disegnato curve. I Capitoli 8-10 hanno posto le due domande dell'analisi. Il Capitolo 11 ha scelto funzioni per dati e leggi. Questa sezione ripercorre le quattro parti e finisce con una mappa di quello che viene dopo.

## Funzioni

Il Capitolo 1 ha riunito dodici funzioni da riconoscere a colpo d'occhio: $x$, $x^2$, $x^3$, $\frac1x$, $\sqrt x$, $e^x$, $\ln x$, $\sin x$, $\cos x$, $|x|$, $\lfloor x \rfloor$ e la funzione logistica. Il Capitolo 2 ne ha costruite di nuove, e il Capitolo 3 ha dato le regole delle disequazioni e la disuguaglianza tra le medie (@thm:ieq-mean), che trova certi massimi e minimi senza nessun grafico. Lo schizzo di $x^2 e^{-x}$ nella @sec:rfc-sketch ha usato tutto questo: il segno veniva dai fattori, il comportamento agli estremi dalla scala di crescita e il massimo dalle disuguaglianze.

## Curve

I Capitoli 4 e 5 hanno presentato le coniche come sezioni di un cono, come equazioni e come curve con un fuoco e una direttrice. I Capitoli 6 e 7 hanno disegnato curve nel tempo e in coordinate polari. L'ellisse di questo capitolo ha un nome in ognuna di queste lingue.

::: example ex:rfc-three-languages (Un'ellisse, quattro descrizioni)
L'ellisse con $a = 3$ e $b = 2$ ha $c = \sqrt{a^2 - b^2} = \sqrt5$ ed eccentricità $e = \frac{c}{a} = \frac{\sqrt5}{3} = 0.745$.

- *Un'equazione in $x$ e $y$*, dal @thm:con-ellipse-equation: $\frac{x^2}{9} + \frac{y^2}{4} = 1$.
- *Una somma di distanze*: i punti le cui distanze da $(-\sqrt5, 0)$ e $(\sqrt5, 0)$ danno somma $2a = 6$.
- *Una curva parametrica*, come nella @sec:pmc-motion: $x = 3\cos t$, $y = 2\sin t$.
- *Una curva polare* con un fuoco nel polo, dal @thm:plr-conic. Se si porta il fuoco sinistro nel polo, $ep = \frac{b^2}{a} = \frac43$, e
$$ r = \frac{4/3}{1 - \frac{\sqrt5}{3}\cos\theta} = \frac{4}{3 - \sqrt5\cos\theta}. $$
Per $\theta = 0$ si ottiene $r = 3 + \sqrt5$, la distanza del fuoco dal vertice lontano, e per $\theta = \pi$ si ottiene $r = 3 - \sqrt5$, la distanza dal vertice vicino.
:::

L'equazione permette di controllare se un punto sta sulla curva, la forma parametrica fornisce punti senza radici quadrate, e la forma polare descrive un pianeta attorno al Sole in un fuoco.

## Limiti, pendenze e aree

Il Capitolo 8 ha reso preciso il limite di una successione con la @def:sql-limit. I Capitoli 9 e 10 hanno chiesto quanto è ripida una curva e quanta area c'è sotto, ed entrambe le risposte sono limiti. Anche l'area dell'ellisse richiede un limite, e una dilatazione la riconduce a un'area nota.

::: proposition prop:rfc-ellipse-area (L'area di un'ellisse)
L'ellisse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ racchiude l'area $\pi ab$. L'ellisse di questo capitolo ha area $6\pi = 18.85$.
:::

::: proof
Il cerchio di raggio $a$ è formato dai punti con $|y| \le \sqrt{a^2 - x^2}$, e l'ellisse dai punti con $|y| \le \frac{b}{a}\sqrt{a^2 - x^2}$. Dividiamo entrambe le regioni in $n$ strisce verticali della stessa larghezza, e in ogni striscia prendiamo il rettangolo più alto che ci sta. Ogni rettangolo dell'ellisse ha la stessa larghezza di quello del cerchio e un'altezza $\frac{b}{a}$ volte maggiore. Quindi la somma per l'ellisse è $\frac{b}{a}$ volte la somma per il cerchio, per ogni $n$. Lo stesso vale per i rettangoli più piccoli che coprono ogni striscia. Al crescere di $n$, le somme tendono alle aree, come nel Capitolo 10, quindi l'area dell'ellisse è $\frac{b}{a}$ volte l'area $\pi a^2$ del cerchio, cioè $\pi ab$. N1 dimostra che queste somme tendono all'area.
:::

Il perimetro di un'ellisse è più difficile: nessuna formula lo esprime con le dodici funzioni.

## Modelli

Il Capitolo 11 ha scelto funzioni adatte a dati e leggi: una retta, un'esponenziale, una curva logistica, un seno (@sec:fit-laws). Gli strumenti di questo capitolo servono ai modelli. Uno schizzo dice che cosa prevede un modello a lungo andare, il metodo di bisezione trova quando raggiunge un dato livello, e l'approssimazione lineare dà regole pratiche come la regola del 70.

## Mettiti alla prova

Ogni esercizio qui sotto usa una parte del libro. Se un esercizio ti sembra difficile, cerca nel capitolo indicato nell'ultima colonna.

| esercizio | capitolo |
|---|---|
| Riconosci il grafico di $\ln x$ tra dodici grafici e indicane il dominio. | 1 |
| Trova il dominio di $\frac{\ln(4 - x^2)}{x - 1}$. | 2 |
| Dimostra che $x + \frac{1}{x} \ge 2$ per $x > 0$. | 3 |
| Trova i fuochi di $\frac{x^2}{9} + \frac{y^2}{4} = 1$. | 4 |
| Trova la direttrice della parabola $y = \frac{x^2}{8}$. | 5 |
| Elimina $t$ da $x = 3\cos t$, $y = 2\sin t$. | 6 |
| Disegna la rosa $r = \cos 2\theta$. | 7 |
| Stabilisci se $\frac{n^{10}}{2^n}$ tende a 0. | 8 |
| Stima la pendenza di $y = x^3$ in $x = 2$. | 9 |
| Stima l'area sotto $y = x^2$ su $[0, 2]$. | 10 |
| Adatta un'esponenziale ai dati $120$, $180$, $270$. | 11 |
| Disegna $y = x^2 e^{-x}$, risolvi $x e^x = 1$, stima $\sqrt{101}$. | 12 |

## Che cosa viene dopo

La @fig:rfc-map mostra dove portano le parti di questo libro.

::: figure fig:rfc-map {fig=s24-rfc-map width=0.85}
Le quattro parti di questo libro e i tre libri che lo seguono. Le funzioni, le curve e le domande su pendenze e aree portano a N1, *Analisi*. I modelli portano ad A1, *Algebra lineare*, che adatta rette con i minimi quadrati, e a F1, *Dimostrazioni*.
:::

N1, *Analisi*, rende esatti i Capitoli 8-10: la pendenza diventa derivata e l'area diventa integrale. L'approssimazione lineare si sviluppa in serie di Taylor, e alla bisezione si aggiunge il metodo di Newton, che segue la retta tangente fino all'asse. A1, *Algebra lineare*, estende vettori e sistemi a molte incognite, e trova la retta migliore per i dati con i minimi quadrati. F1, *Dimostrazioni*, rende preciso il linguaggio delle dimostrazioni, come i due quantificatori in «per ogni tolleranza esiste un punto».

::: check chk:rfc-review
1. Scrivi la circonferenza $x^2 + y^2 = 4$ come curva parametrica e come curva polare con il centro nel polo.
2. Trova l'area dell'ellisse $\frac{x^2}{25} + \frac{y^2}{16} = 1$.
3. Quali capitoli usa l'esercizio «risolvi $\cos x = x$ con tre decimali»?
:::
