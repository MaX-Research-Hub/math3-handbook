---
title: "Dalla velocità alla distanza"
source: content/S24-precalculus/10-area-rectangles/04-are-distance.md
source_hash: "d7207737"
translator: agent
reviewed_by: ""
---

Il tachimetro di un'automobile indica la velocità in ogni istante, e il contachilometri conta la distanza. Come si ricava la distanza dalle velocità? In S9 un oggetto che si muove a velocità costante $v$ per un tempo $t$ percorre la distanza $vt$. Nel grafico della velocità in funzione del tempo, $vt$ è l'area di un rettangolo di altezza $v$ e base $t$. Questa sezione mostra che lo stesso vale quando la velocità cambia: la distanza è l'area sotto il grafico della velocità.

## Tratti quasi costanti

Una velocità vera non fa salti: cambia con continuità. Ma su un intervallo di tempo breve cambia poco, e allora è quasi costante. Se la velocità è almeno $m$ e al massimo $M$ durante un intervallo di tempo $\Delta t$, allora la distanza percorsa è compresa tra $m\,\Delta t$ e $M\,\Delta t$. Questo è l'unico fatto sul moto che usiamo.

::: example ex:are-car (Un'automobile accelera)
Un'automobile parte da ferma e un passeggero legge il tachimetro ogni 10 secondi:

| $t$ (s) | 0 | 10 | 20 | 30 | 40 | 50 | 60 |
|---|---:|---:|---:|---:|---:|---:|---:|
| $v$ (m/s) | 0 | 8 | 14 | 19 | 23 | 26 | 28 |

La velocità aumenta continuamente, quindi durante ogni intervallo di 10 secondi è compresa tra le letture ai due estremi. La distanza nel primo minuto è quindi compresa tra le somme sinistra e destra:
$$ L_6 = 10(0 + 8 + 14 + 19 + 23 + 26) = 900, \qquad R_6 = 10(8 + 14 + 19 + 23 + 26 + 28) = 1180. $$
La somma dei trapezi $T_6 = \frac{900 + 1180}{2} = 1040$ è una stima migliore: l'automobile ha percorso circa un chilometro. La differenza $R_6 - L_6 = 10 \cdot 28 = 280$ è la colonna unica della @fig:are-slivers. Per ridurla, il passeggero deve leggere il tachimetro più spesso.
:::

Il ragionamento dell'esempio è la dimostrazione della @prop:are-between, detta con il moto invece che con l'area. Dà la regola generale.

::: proposition prop:are-distance (La distanza è l'area sotto la velocità)
Un oggetto si muova lungo una retta con una velocità $v(t) \ge 0$ crescente, oppure decrescente, nell'intervallo di tempo $[a, b]$. Allora la distanza percorsa dall'istante $a$ all'istante $b$ è compresa tra le somme sinistra e destra di $v$ per ogni $n$. Quindi la distanza è uguale all'area sotto il grafico di $v$ da $a$ a $b$.
:::

::: proof
Supponiamo che $v$ cresca e dividiamo $[a, b]$ in $n$ intervalli di lunghezza $\Delta t$. Durante il $k$-esimo intervallo la velocità è compresa tra $v(t_{k-1})$ e $v(t_k)$, quindi la distanza percorsa in quell'intervallo è compresa tra $v(t_{k-1})\,\Delta t$ e $v(t_k)\,\Delta t$. Sommando sugli $n$ intervalli, la distanza $D$ soddisfa $L_n \le D \le R_n$. L'area $A$ sotto $v$ soddisfa le stesse disuguaglianze per la @prop:are-between. Quindi $|D - A| \le R_n - L_n = \frac{(v(b) - v(a))(b - a)}{n}$ per ogni $n$. Il secondo membro tende a 0, quindi $|D - A|$ è minore di ogni numero positivo, e $D = A$. Per una velocità decrescente si scambiano $L_n$ e $R_n$.
:::

::: example ex:are-galileo (Un sasso che cade)
Un sasso lasciato cadere da fermo ha velocità $v(t) = 9.8\,t$ metri al secondo dopo $t$ secondi, se trascuriamo la resistenza dell'aria. Il grafico di $v$ è una retta per l'origine, e la regione sotto la retta da 0 a $t$ è un triangolo con base $t$ e altezza $9.8\,t$. Quindi in $t$ secondi il sasso cade di
$$ \frac12 \cdot t \cdot 9.8\,t = 4.9\,t^2 \ \text{metri}. $$
In 1, 2 e 3 secondi cade di 4.9, 19.6 e 44.1 metri. Le distanze crescono come i quadrati dei tempi, come scoprì Galileo facendo rotolare delle sfere lungo un piano inclinato.
:::

## Velocità e area con segno

Un tachimetro non segna mai valori negativi: indica il modulo della velocità. Ma un oggetto su una retta può muoversi in avanti o all'indietro, e la *velocità* ne tiene conto con un segno: è positiva quando l'oggetto si muove in avanti, negativa quando si muove all'indietro. Una palla lanciata ha velocità positiva nella salita e velocità negativa nella discesa. La variazione di posizione è la distanza in avanti meno la distanza all'indietro.

Le somme sinistra e destra fanno questa sottrazione da sole. Se $v(t_k) < 0$, il termine $v(t_k)\,\Delta t$ è negativo e conta il moto all'indietro con segno meno. I rettangoli di questi termini pendono sotto l'asse. Da qui viene la definizione seguente.

::: definition def:are-signed (Area con segno)
Sia $f$ una funzione su $[a, b]$ il cui grafico sta in parte sopra e in parte sotto l'asse $x$. L'**area con segno** tra il grafico di $f$ e l'asse $x$ da $a$ a $b$ è l'area delle parti sopra l'asse meno l'area delle parti sotto.
:::

Per $f \ge 0$ l'area con segno è l'area sotto $f$. Per $f \le 0$ è meno l'area tra il grafico e l'asse. Le somme sinistra, destra, dei punti medi e dei trapezi, con termini negativi dove $f$ è negativa, tendono all'area con segno. Le dimostrazioni delle sezioni precedenti si applicano a ogni pezzo su cui $f$ mantiene lo stesso segno.

La @fig:are-velocity mostra una velocità che cambia segno.

::: figure fig:are-velocity {fig=s24-are-velocity width=0.48}
La velocità $v(t) = 6 - 2t$ in metri al secondo per $0 \le t \le 5$. Il triangolo sopra l'asse ha area 9: l'oggetto si muove di 9 m in avanti. Il triangolo sotto ha area 4 e conta come $-4$: si muove di 4 m all'indietro. L'area con segno è 5.
:::

::: example ex:are-back-and-forth (Avanti e indietro)
Un oggetto si muove con la velocità $v(t) = 6 - 2t$ per $0 \le t \le 5$. La velocità è positiva fino a $t = 3$ e negativa dopo. Da $t = 0$ a $3$, l'oggetto si sposta in avanti di una distanza uguale all'area del triangolo superiore, $\frac12 \cdot 3 \cdot 6 = 9$ metri. Da $t = 3$ a $5$, si sposta all'indietro di una distanza uguale all'area del triangolo inferiore, $\frac12 \cdot 2 \cdot 4 = 4$ metri. Quindi:

1. la sua posizione cambia dell'area con segno $9 - 4 = 5$ metri, e finisce 5 metri davanti al punto di partenza;
2. la distanza percorsa, come la conterebbe un contachilometri, è l'area totale $9 + 4 = 13$ metri.

Le somme sono d'accordo. Con $n = 5$ strisce di 1 secondo, $L_5 = 6 + 4 + 2 + 0 - 2 = 10$ e $R_5 = 4 + 2 + 0 - 2 - 4 = 0$. La somma dei trapezi è $T_5 = 5$, esatta per la @prop:are-lines.
:::

::: proposition prop:are-net (Variazione di posizione e distanza percorsa)
Per un oggetto che si muove lungo una retta con la velocità $v(t)$ dall'istante $a$ all'istante $b$:

1. la variazione di posizione è l'area con segno tra il grafico di $v$ e l'asse $t$;
2. la distanza percorsa è l'area tra il grafico di $v$ e l'asse, contata tutta come positiva, cioè l'area sotto il modulo della velocità $|v(t)|$.
:::

La proposizione segue dalla @prop:are-distance, applicata a ogni intervallo su cui l'oggetto si muove solo in avanti o solo all'indietro.

::: pitfall pit:are-net-total (L'area con segno non è la distanza totale)
Un atleta che corre 400 metri su una pista e finisce dove è partito ha una variazione di posizione nulla e ha corso 400 metri. L'area con segno sotto la sua velocità è 0, e l'area sotto il modulo della sua velocità è 400. Prima di calcolare un'area, chiediti quale delle due vuole la domanda. In una somma, cerca i termini con segno meno: nell'area con segno tolgono qualcosa ai termini positivi, nell'area totale si aggiungono.
:::

## Altri tassi

Lo stesso ragionamento funziona ogni volta che si conosce il tasso con cui cresce una quantità. Se in un serbatoio entrano $r(t)$ litri d'acqua al minuto, allora il volume che entra dall'istante $a$ all'istante $b$ è l'area sotto il grafico di $r$. Se una casa assorbe una potenza elettrica di $P(t)$ kilowatt, allora l'energia che consuma, in kilowattora, è l'area sotto il grafico di $P$ in funzione del tempo in ore.

::: check chk:are-distance
1. Un'automobile viaggia a 20 m/s per 30 s e poi a 25 m/s per 40 s. Quanta distanza percorre? Disegna il grafico della sua velocità.
2. La velocità di una bicicletta aumenta, con letture $v = 2, 3, 5, 6$ m/s a $t = 0, 5, 10, 15$ s. Dai una stima per difetto e una per eccesso della distanza da $t = 0$ a $t = 15$.
3. Un oggetto si muove con la velocità $v(t) = t - 2$ per $0 \le t \le 6$. Trova la variazione della sua posizione e la distanza percorsa.
4. Una palla viene lanciata verso l'alto con la velocità $v(t) = 20 - 10t$ m/s. A che altezza arriva, e dove si trova per $t = 4$?
:::
