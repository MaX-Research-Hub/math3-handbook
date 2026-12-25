---
title: "L'area come funzione"
source: content/S24-precalculus/10-area-rectangles/05-are-area-function.md
source_hash: "da3b12cf"
translator: agent
reviewed_by: ""
---

Finora l'intervallo $[a, b]$ era fisso e l'area era un numero. Ora teniamo fisso l'estremo sinistro $a$ e facciamo muovere quello destro. L'area dipende allora dall'estremo destro, e diventa una funzione. Questa funzione nasconde il fatto più profondo del capitolo: la sua pendenza è l'altezza della curva.

## La funzione area

::: definition def:are-area-function (Funzione area)
Sia $f$ una funzione su un intervallo che contiene $a$. La **funzione area** di $f$ a partire da $a$ è la funzione $A$ il cui valore $A(x)$, per $x \ge a$, è l'area con segno tra il grafico di $f$ e l'asse $x$ da $a$ a $x$. Poniamo $A(a) = 0$.
:::

Quando la disegniamo, chiamiamo $t$ la variabile di $f$, e teniamo la lettera $x$ per l'estremo destro mobile, come nella @fig:are-area-function. Le sezioni precedenti danno subito le funzioni area di diverse funzioni.

| $f(t)$ | inizio $a$ | $A(x)$ | motivo |
|---|---|---|---|
| $c$ (una costante $\ge 0$) | 0 | $cx$ | un rettangolo |
| $t$ | 0 | $\frac{x^2}{2}$ | un triangolo |
| $t^2$ | 0 | $\frac{x^3}{3}$ | @thm:are-powers |
| $t^3$ | 0 | $\frac{x^4}{4}$ | @thm:are-powers |
| $\frac1t$ | 1 | $\ln x$ | @sec:are-sums |
| $9.8\,t$ | 0 | $4.9\,x^2$ | @ex:are-galileo |

Per una velocità, la funzione area a partire dall'inizio è la variazione di posizione fino all'istante $x$. Quindi la funzione area di una velocità è la posizione, misurata a partire dall'inizio. Per una portata, è il volume nel serbatoio. Una funzione area è un totale accumulato, come la lettura di un contachilometri.

::: figure fig:are-area-function {fig=s24-are-area-function width=0.8}
A sinistra, la regione sotto $f(t) = t^2$ da 0 a $x$, la cui area è $A(x) = \frac{x^3}{3}$. A destra, il grafico di $A$ con la retta che lo tocca in $x = 1$. Quella retta ha pendenza 1, che è $f(1)$.
:::

## La pendenza della funzione area

Guarda di nuovo la tabella: la funzione area di $t^2$ è $\frac{x^3}{3}$, e quella di $t^3$ è $\frac{x^4}{4}$. Dove $f$ è grande, $A$ cresce in fretta; dove $f$ è piccola, $A$ cresce lentamente. Dove $f$ è negativa, $A$ diminuisce. Quanto rapidamente cresce $A$ in $x$? Sposta l'estremo destro da $x$ a $x + h$, per un piccolo $h > 0$. L'area aumenta della striscia sottile di regione da $x$ a $x + h$, e questa striscia è quasi un rettangolo di altezza $f(x)$ e larghezza $h$:
$$ A(x + h) - A(x) \approx f(x)\,h, \qquad \text{quindi} \qquad \frac{A(x + h) - A(x)}{h} \approx f(x). $$
Il primo membro è la pendenza della corda del grafico di $A$ da $x$ a $x + h$, come nella @sec:sec-average-rate. Il teorema successivo rende preciso il «quasi» per una funzione $f$ crescente.

::: theorem thm:are-slope-height (La pendenza dell'area è l'altezza)
Sia $f \ge 0$ crescente su un intervallo, sia $A$ la sua funzione area a partire da $a$, e siano $x$ e $x + h$ nell'intervallo, con $h > 0$. Allora
$$ f(x) \le \frac{A(x + h) - A(x)}{h} \le f(x + h). $$
Quindi se $f(x + h)$ si avvicina quanto vogliamo a $f(x)$ al diminuire di $h$, la pendenza della corda di $A$ da $x$ a $x + h$ tende a $f(x)$.
:::

::: proof
La differenza $A(x + h) - A(x)$ è l'area della striscia della regione da $x$ a $x + h$. Questa è la @prop:are-between con una striscia: la striscia sta tra il rettangolo di altezza $f(x)$ e il rettangolo di altezza $f(x + h)$, entrambi di larghezza $h$. Quindi $f(x)\,h \le A(x + h) - A(x) \le f(x + h)\,h$. Dividiamo per $h > 0$. Per la seconda affermazione, poniamo $h = \frac1n$. Il quoziente è compreso tra $f(x)$ e $f\big(x + \frac1n\big)$, quindi tende a $f(x)$ per il @thm:sql-squeeze purché $f\big(x + \frac1n\big) \to f(x)$.
:::

Lo stesso vale per una $f$ decrescente, con le disuguaglianze invertite, e per $h < 0$. Per le funzioni di questo libro, la condizione su $f(x + h)$ è soddisfatta. Un salto nel grafico può farla cadere; N1 studia questa condizione sotto il nome di continuità.

::: example ex:are-cube-slope (La pendenza di x al cubo su 3)
Per $A(x) = \frac{x^3}{3}$, la funzione area di $t^2$, la pendenza della corda è
$$ \frac{A(x + h) - A(x)}{h} = \frac{(x + h)^3 - x^3}{3h} = \frac{3x^2 h + 3x h^2 + h^3}{3h} = x^2 + xh + \frac{h^2}{3}. $$
Per $h = \frac1n \to 0$ questa tende a $x^2 = f(x)$, come prevede il @thm:sec-power. In $x = 1$ la pendenza è 1, che la @fig:are-area-function mostra come la retta tangente al grafico di $A$ in $\left(1, \frac13\right)$.
:::

## Aree dalle pendenze

Il teorema si può usare in due direzioni: dà le pendenze a partire dalle aree, e anche le aree a partire dalle pendenze. Supponi di cercare la funzione area di una qualche $f$ e di indovinare una funzione $G$ la cui pendenza in ogni $x$ sia $f(x)$. Allora la funzione area $A$ e la funzione $G$ hanno la stessa pendenza ovunque. Due funzioni con la stessa pendenza ovunque differiscono di una costante, fatto che N1 dimostra. Poiché $A(a) = 0$,
$$ A(x) = G(x) - G(a), \qquad \text{e l'area da } a \text{ a } b \text{ è } G(b) - G(a). $$

::: example ex:are-fourth-power (L'area sotto t alla quarta)
Proviamo $G(x) = \frac{x^5}{5}$ per $f(t) = t^4$. La pendenza della sua corda è
$$ \frac{(x + h)^5 - x^5}{5h} = x^4 + 2x^3 h + 2x^2 h^2 + x h^3 + \frac{h^4}{5}, $$
per il teorema del binomio, e questa tende a $x^4$ quando $h \to 0$. Quindi l'area sotto $t^4$ da 1 a 2 è $\frac{32}{5} - \frac15 = \frac{31}{5} = 6.2$. La somma dei punti medi con dieci strisce dà $6.1883$, in buon accordo.
:::

Questo è il legame tra le due domande del Capitolo 9 e di questo capitolo. Il Capitolo 9 chiede la pendenza di una curva, e questo capitolo chiede l'area sotto di essa. Il teorema dice che le due domande sono una l'inversa dell'altra: la pendenza della funzione area è la funzione originale. L'analisi si fonda su questo legame, e N1 lo dimostra in piena generalità.

::: pitfall pit:are-start (L'inizio conta)
La funzione area dipende dal suo punto di partenza. La funzione area di $t$ a partire da 0 è $\frac{x^2}{2}$, e a partire da 2 è $\frac{x^2}{2} - 2$. Entrambe hanno pendenza $x$ in $x$. Punti di partenza diversi danno funzioni che differiscono di una costante, e la differenza è l'area tra i due punti di partenza. Quando calcoli un'area come $G(b) - G(a)$, va bene qualsiasi $G$ con la pendenza giusta, poiché la costante si cancella.
:::

::: check chk:are-area-function
1. Scrivi la funzione area di $f(t) = 3$ a partire da $a = 1$, e di $f(t) = 2t$ a partire da $a = 0$.
2. Usa la tabella per trovare l'area sotto $t^3$ da 2 a 3.
3. Calcola la pendenza della corda di $A(x) = \frac{x^2}{2}$ da $x$ a $x + h$, e il suo limite per $h \to 0$.
4. La funzione area di una velocità $v$ a partire da 0 è $A(x) = 3x^2 - x^3$ per $0 \le x \le 3$. Dove si trova l'oggetto per $x = 2$? In quell'istante si muove in avanti?
:::
