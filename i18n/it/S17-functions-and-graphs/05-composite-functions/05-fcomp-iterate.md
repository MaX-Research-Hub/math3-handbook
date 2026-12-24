---
title: "Iterate e punti fissi"
source: content/S17-functions-and-graphs/05-composite-functions/05-fcomp-iterate.md
source_hash: "2cbcef88"
translator: agent
reviewed_by: ""
---

Una macchina può stare in fila con copie di sé stessa. Allora l'uscita di ogni copia diventa l'ingresso della copia successiva. Lo si vede con una calcolatrice: scrivi un numero e premi più volte il tasto della radice quadrata. In questa sezione studiamo file di questo tipo.

## Iterate

::: definition def:fcomp-iterate (Iterate)
Sia $f$ una funzione. Poniamo $f^1 = f$ e, per ogni $n \ge 1$, poniamo $f^{n + 1} = f \circ f^n$. La funzione $f^n$ è l'$n$-esima iterata di $f$. Poniamo anche $f^0 = \mathrm{id}$.
:::

Quindi $f^2 = f \circ f$ e $f^3 = f \circ f \circ f$, e $f^n(x)$ è il risultato di $n$ passi della macchina $f$ sull'ingresso $x$. Le **iterate** di $f$ a partire da un valore iniziale $x_0$ formano una lista $x_0, x_1, x_2, \dots$ con $x_{n + 1} = f(x_n)$. Allora $x_n = f^n(x_0)$.

::: example ex:fcomp-iterates (Iterate di una funzione lineare)
Sia $f(x) = 2x + 1$. Allora $f^2(x) = 2(2x + 1) + 1 = 4x + 3$ e $f^3(x) = 2(4x + 3) + 1 = 8x + 7$. Partendo da $x_0 = 0$ le iterate sono $0, 1, 3, 7, 15, \dots$ Ognuna è una potenza di 2 diminuita di 1: $f^n(0) = 2^n - 1$.
:::

::: pitfall pit:fcomp-iterate-power (L'iterata non è la potenza)
In questo libro $f^2(x)$ significa $f(f(x))$. Non significa $\big(f(x)\big)^2$. Per $f(x) = 2x + 1$, $f^2(x) = 4x + 3$, ma $\big(f(x)\big)^2 = 4x^2 + 4x + 1$. Per $x = 1$ il primo vale 7 e il secondo vale 9. Alcuni libri usano $f^2$ per il quadrato di $f$ in casi particolari. Noi scriviamo sempre il quadrato con le parentesi.
:::

## Punti fissi

::: definition def:fcomp-fixed (Punto fisso)
Un numero $p$ nel dominio di $f$ è un punto fisso di $f$ quando $f(p) = p$.
:::

I **punti fissi** di $f$ sono gli ingressi che la macchina non cambia. Se $p$ è un punto fisso, allora $f^2(p) = f(f(p)) = f(p) = p$, e allo stesso modo $f^n(p) = p$ per ogni $n$. Quindi le iterate che partono da un punto fisso vi restano.

::: proposition prop:fcomp-fixed-graph (Punti fissi sul grafico)
Un numero $p$ è un punto fisso di $f$ esattamente quando il punto $(p, p)$ appartiene al grafico di $f$. Quindi i punti fissi di $f$ sono le prime coordinate dei punti in cui il grafico di $f$ incontra la retta $y = x$.
:::

::: proof
Il punto $(p, p)$ appartiene al grafico di $f$ esattamente quando $p$ è nel dominio di $f$ e $f(p) = p$. I punti della retta $y = x$ sono esattamente i punti $(p, p)$.
:::

Per trovare i punti fissi per via algebrica, risolvi l'equazione $f(x) = x$. Per $f(x) = x^2$ si ottiene $x^2 - x = 0$, quindi i punti fissi sono 0 e 1. Per $f(x) = x + 1$ non c'è alcun punto fisso: la retta $y = x + 1$ è parallela a $y = x$.

## Iterate di una funzione lineare

Per le funzioni lineari possiamo scrivere ogni iterata con una sola formula. Il punto fisso è il centro della formula.

::: theorem thm:fcomp-linear-iterate (Iterate di una funzione lineare)
Sia $f(x) = ax + b$ con $a \ne 1$ e sia $p = \frac{b}{1 - a}$. Allora $p$ è l'unico punto fisso di $f$ e, per ogni $x$ e ogni $n \ge 1$,
$$ f^n(x) - p = a^n (x - p). $$
:::

::: proof
L'equazione $ax + b = x$ equivale a $(1 - a)x = b$. Poiché $a \ne 1$, questa equazione ha esattamente una soluzione, $x = \frac{b}{1 - a} = p$. Quindi $p$ è l'unico punto fisso e $ap + b = p$.

Ora sottraiamo $p = ap + b$ da $f(x) = ax + b$. Si ottiene $f(x) - p = a(x - p)$ per ogni $x$, che è la formula per $n = 1$. Supponiamo che la formula valga per un certo $n \ge 1$. Applichiamo il caso $n = 1$ al numero $f^n(x)$:
$$ f^{n + 1}(x) - p = f\big(f^n(x)\big) - p = a\big(f^n(x) - p\big) = a \cdot a^n (x - p) = a^{n + 1}(x - p). $$
Quindi la formula vale per $n + 1$. Per induzione vale per ogni $n \ge 1$.
:::

Il teorema dice che ogni passo di $f$ moltiplica la distanza da $p$ per $|a|$. Se $|a| < 1$ la distanza si riduce e le iterate si avvicinano sempre di più a $p$. Se $|a| > 1$ la distanza cresce e le iterate si allontanano da $p$, a meno che non partano da $p$. Se $a < 0$ il segno di $x_n - p$ cambia a ogni passo, quindi le iterate saltano da un lato di $p$ all'altro. Nell'@ex:fcomp-iterates si ha $a = 2$ e $p = -1$, e infatti $f^n(0) + 1 = 2^n$.

::: example ex:fcomp-tank (Un serbatoio d'acqua)
Un serbatoio contiene 100 litri d'acqua. Ogni giorno si usa metà dell'acqua e poi si aggiungono 10 litri. Quanta acqua c'è nel serbatoio dopo $n$ giorni?

La quantità $w$ in litri cambia secondo la macchina $f(w) = \frac w2 + 10$. Qui $a = \frac12$ e $b = 10$, quindi $p = \frac{10}{1/2} = 20$. Per il @thm:fcomp-linear-iterate, $f^n(100) - 20 = \frac{80}{2^n}$, quindi dopo $n$ giorni il serbatoio contiene $20 + \frac{80}{2^n}$ litri. Le quantità sono 60, 40, 30, 25, 22.5 e così via. A lungo andare il serbatoio contiene circa 20 litri. Un serbatoio con 20 litri resta a 20: ne perde 10 e ne riceve 10.
:::

## Diagrammi a ragnatela

Un diagramma a ragnatela mostra le iterate sul grafico. Disegna il grafico di $f$ e la retta $y = x$. Parti dal punto $(x_0, x_0)$ sulla retta. Spostati in verticale fino al grafico di $f$: si ottiene il punto $(x_0, x_1)$, poiché $x_1 = f(x_0)$. Spostati in orizzontale fino alla retta $y = x$: si ottiene $(x_1, x_1)$. Ripeti: in verticale fino al grafico, in orizzontale fino alla retta. La @fig:fcomp-cobweb mostra due percorsi di questo tipo.

::: figure fig:fcomp-cobweb {fig=s17-fcomp-cobweb width=0.7}
Il diagramma a ragnatela di $f(x) = \frac x2 + 1$, con la retta $y = x$ (tratteggiata). Partendo da $x_0 = 6$ le iterate sono $6, 4, 3, 2.5, \dots$ e partendo da $x_0 = -2$ sono $-2, 0, 1, 1.5, \dots$ Entrambi i percorsi si avvicinano al punto fisso $(2, 2)$.
:::

Lì la funzione è $f(x) = \frac x2 + 1$, con punto fisso $p = 2$. I passi del percorso diventano sempre più corti, poiché ogni passo moltiplica la distanza da 2 per $\frac12$. La @fig:fcomp-away mostra altri due casi. Nel pannello (a), $f(x) = 2x - 2$ ha punto fisso 2 e il percorso che parte da 2.5 si allontana. Nel pannello (b), $f(x) = -\frac x2 + 3$ ha punto fisso 2 e il percorso che parte da 4 salta da un lato all'altro e si avvicina a 2 lungo una spirale squadrata.

::: figure fig:fcomp-away {fig=s17-fcomp-away width=1}
(a) $f(x) = 2x - 2$: partendo da $x_0 = 2.5$ le iterate $2.5, 3, 4, 6$ si allontanano dal punto fisso 2. (b) $f(x) = -\frac x2 + 3$: partendo da $x_0 = 4$ le iterate $4, 1, 2.5, 1.75, 2.125, \dots$ si alternano attorno al punto fisso 2 e vi si avvicinano.
:::

## Una macchina che trova una radice

Le iterate possono calcolare numeri. Prendi $f(x) = \frac12\left(x + \frac2x\right)$ per $x > 0$. Un punto fisso soddisfa $x = \frac12\left(x + \frac2x\right)$, quindi $2x = x + \frac2x$, $x = \frac2x$ e $x^2 = 2$. L'unico punto fisso positivo è $\sqrt 2$. Partendo da $x_0 = 1$ le iterate sono
$$ 1, \quad 1.5, \quad 1.41666\dots, \quad 1.4142156\dots, \quad 1.41421356\dots $$
e l'ultima di queste coincide con $\sqrt 2 = 1.41421356\dots$ in tutte le cifre mostrate. Qui $f$ non è lineare, ma le iterate si avvicinano rapidamente al punto fisso. Nell'@exr:fcomp-heron spieghi perché.

::: check chk:fcomp-iterate
1. Sia $f(x) = 3 - x$. Calcola $f^2(x)$ e $f^{100}(5)$.
2. Trova i punti fissi di $f(x) = x^2 - 6$ e di $f(x) = \frac x4 + 3$.
3. Sia $f(x) = \frac x3 + 2$. Trova il punto fisso $p$ e una formula per $f^n(0)$.
:::
