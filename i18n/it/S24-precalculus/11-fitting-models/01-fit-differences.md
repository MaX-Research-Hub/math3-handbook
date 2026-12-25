---
title: "Le tabelle e le loro differenze"
source: content/S24-precalculus/11-fitting-models/01-fit-differences.md
source_hash: "793f20e5"
translator: agent
reviewed_by: ""
---

I dati spesso arrivano come una tabella: velocità e spazi di arresto, orari e temperature, anni e popolazioni. Prima di scegliere una funzione, guardiamo come cambiano i valori da una riga all'altra. In S20 le differenze di una successione ci dicevano se la sua formula era lineare o quadratica. Qui lo stesso criterio ricava un modello da una tabella di dati.

## Tabelle con passi uguali

Una tabella elenca i valori $x_1, x_2, \dots, x_n$ di una variabile e i valori misurati $y_1, y_2, \dots, y_n$. Diciamo che la tabella ha *passi uguali* se $x_{i+1} - x_i = h$ per ogni $i$, con lo stesso passo $h > 0$. Allora $x_i = x_1 + (i - 1)h$, e i valori $y_1, y_2, \dots$ formano una successione.

::: definition def:fit-differences (Differenze di una tabella)
Sia data una tabella con passi uguali. Le sue *prime differenze* sono i numeri $y_{i+1} - y_i$, e le sue *seconde differenze* sono le differenze delle prime differenze. Allo stesso modo, le differenze $k$-esime sono le differenze delle differenze $(k-1)$-esime.
:::

Queste sono le [[difference-sequence|differenze]] e le [[second-differences|seconde differenze]] di S20, applicate alla colonna dei $y$. Una tabella con $n$ righe ha $n - 1$ prime differenze e $n - 2$ seconde differenze.

## Prime differenze costanti

::: proposition prop:fit-linear (Rette dalle tabelle)
Sia data una tabella con passi uguali $h$. I suoi punti $(x_i, y_i)$ stanno su una retta $y = mx + c$ esattamente quando tutte le sue prime differenze sono uguali a un numero $d$. In tal caso la pendenza è $m = \frac{d}{h}$.
:::

::: proof
Se $y_i = mx_i + c$ per ogni $i$, allora $y_{i+1} - y_i = m(x_i + h) + c - (mx_i + c) = mh$ per ogni $i$. Quindi tutte le prime differenze valgono $d = mh$.

Viceversa, siano tutte le prime differenze uguali a $d$. Per la @prop:npt-linear di S20, $y_i = y_1 + (i - 1)d$. Poiché $i - 1 = \frac{x_i - x_1}{h}$, si ottiene
$$ y_i = y_1 + \frac{d}{h}\,(x_i - x_1), $$
quindi ogni punto sta sulla retta per $(x_1, y_1)$ con pendenza $\frac{d}{h}$.
:::

## Seconde differenze costanti

::: theorem thm:fit-quadratic (Parabole dalle tabelle)
Sia data una tabella con passi uguali $h$. I suoi punti stanno sul grafico di una funzione di secondo grado $y = ax^2 + bx + c$ con $a \ne 0$ esattamente quando tutte le sue seconde differenze sono uguali a un numero $s \ne 0$. In tal caso $a = \frac{s}{2h^2}$.
:::

::: proof
Sia $y_i = ax_i^2 + bx_i + c$. Allora
$$ y_{i+1} - y_i = a(x_i + h)^2 + b(x_i + h) - ax_i^2 - bx_i = 2ah\,x_i + ah^2 + bh. $$
Le prime differenze sono i valori della funzione lineare $2ah\,x + ah^2 + bh$ nei punti $x_i$, che hanno passi uguali $h$. Per la @prop:fit-linear hanno differenze costanti $2ah \cdot h = 2ah^2$. Quindi tutte le seconde differenze valgono $s = 2ah^2$, e $s \ne 0$.

Viceversa, siano tutte le seconde differenze uguali a $s$. Per il @thm:npt-second di S20 esistono numeri $q$ e $r$ tali che $y_i = \frac{s}{2}i^2 + qi + r$ per ogni $i$. Con $i = \frac{x_i - x_1}{h} + 1$, $y_i$ diventa un'espressione di secondo grado in $x_i$, in cui il coefficiente di $x_i^2$ è $\frac{s}{2} \cdot \frac{1}{h^2} = \frac{s}{2h^2}$.
:::

La dimostrazione di S20 è anche un metodo. Trova $a = \frac{s}{2h^2}$, sottrai $ax_i^2$ da ogni $y_i$ e trova la retta per ciò che resta.

::: example ex:fit-stopping (Spazi di arresto)
Una scuola guida pubblica lo spazio di arresto $d$, in metri, di un'automobile alla velocità $v$, in chilometri orari.

| $v$ | 20 | 40 | 60 | 80 | 100 | 120 |
|---|---|---|---|---|---|---|
| $d$ | 8 | 20 | 36 | 56 | 80 | 108 |

Le prime differenze sono 12, 16, 20, 24 e 28, e le seconde differenze sono tutte 4. Il passo è $h = 20$, quindi $a = \frac{4}{2 \cdot 400} = 0.005$. Sottraendo $0.005v^2$ dalle distanze restano $6, 12, 18, 24, 30, 36$, che sono i valori di $0.3v$. Quindi
$$ d = 0.3v + 0.005v^2. $$
I due termini hanno un significato. In un secondo un'auto a $v$ km/h percorre $\frac{v}{3.6}$ metri, quindi $0.3v$ metri è la distanza percorsa in circa 1.1 secondi, mentre il guidatore reagisce. Il termine $0.005v^2$ è lo spazio di frenata: quando la velocità raddoppia, diventa il quadruplo.
:::

La @fig:fit-stopping mostra la tabella in entrambi i modi. Le distanze stanno su una parabola, e le loro prime differenze, disegnate al centro di ogni passo, stanno su una retta.

::: figure fig:fit-stopping {fig=s24-fit-stopping width=0.9}
(a) Gli spazi di arresto dell'@ex:fit-stopping sulla parabola $d = 0.3v + 0.005v^2$. (b) Le prime differenze, disegnate al centro di ogni passo, stanno su una retta che cresce di 4 a ogni passo di 20.
:::

## Differenze di ordine superiore

Lo stesso ragionamento vale per ogni polinomio. Le terze differenze di un polinomio di terzo grado sono costanti, e in generale le differenze $k$-esime di un polinomio di grado $k$ sono costanti.

::: proposition prop:fit-degree (Differenze di un polinomio)
Sia $p(x) = ax^k + \dots$ un polinomio di grado $k \ge 1$ con coefficiente direttore $a$, e sia data una tabella con passi uguali $h$ e $y_i = p(x_i)$. Allora tutte le differenze $k$-esime della tabella valgono $k!\,a\,h^k$.
:::

::: proof
Usiamo l'[[mathematical-induction|induzione]] su $k$. Per $k = 1$, la @prop:fit-linear dà le differenze $ah$. Sia $k \ge 2$. Per il [[binomial-theorem-school|teorema del binomio]], $(x + h)^k = x^k + kh\,x^{k-1} + \dots$, dove i puntini rappresentano potenze inferiori di $x$. Quindi $q(x) = p(x + h) - p(x)$ è un polinomio di grado $k - 1$ con coefficiente direttore $kah$. Le prime differenze della tabella sono i valori $q(x_i)$. Per l'ipotesi induttiva, le differenze $(k-1)$-esime di questi valgono $(k - 1)!\,(kah)\,h^{k-1} = k!\,a\,h^k$. Queste sono le differenze $k$-esime della tabella.
:::

Per $k = 2$ la proposizione dà $2ah^2$, come nel @thm:fit-quadratic.

## Quando le differenze non si stabilizzano

Alcune tabelle non danno mai differenze costanti. Un deposito di 1000 euro al 10 per cento annuo dà 1000, 1100, 1210, 1331, con le differenze 100, 110, 121 e poi 10, 11. Ogni riga è un decimo della riga precedente, quindi nessuna riga è costante. La @sec:fit-ratios mostra che cosa fare in questi casi.

::: pitfall pit:fit-equal-steps (Le differenze richiedono passi uguali)
La tabella con $x = 0, 1, 2, 4, 8$ e $y = 1, 3, 5, 9, 17$ ha prime differenze $2, 2, 4, 8$. Non sono costanti, eppure ogni punto sta sulla retta $y = 2x + 1$. I passi di $x$ sono $1, 1, 2, 4$. Quando i passi sono diversi, confronta invece le pendenze $\frac{y_{i+1} - y_i}{x_{i+1} - x_i}$. Qui valgono tutte 2.
:::

::: pitfall pit:fit-noise (Le differenze misurate oscillano)
I valori misurati contengono piccoli errori. Se ogni valore è sbagliato al massimo di $e$, una prima differenza è sbagliata al massimo di $2e$ e una seconda differenza al massimo di $4e$. Cerca differenze quasi costanti, a meno degli errori.
:::

::: check chk:fit-differences
1. La tabella ha $x = 0, 1, 2, 3, 4$ e $y = 5, 8, 11, 14, 17$. Trova un modello.
2. La tabella ha $x = 0, 2, 4, 6, 8$ e $y = 1, 9, 33, 73, 129$. Trova un modello.
3. Quali sono le terze differenze di $y = x^3$ in $x = 0, 2, 4, 6, 8$?
4. Perché le differenze di $1, 2, 4, 8, 16, \dots$ non diventano mai costanti, per quante volte si ripeta l'operazione?
:::
