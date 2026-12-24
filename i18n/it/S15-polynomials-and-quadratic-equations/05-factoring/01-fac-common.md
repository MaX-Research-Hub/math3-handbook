---
title: Fattori comuni e raccoglimento parziale
source: content/S15-polynomials-and-quadratic-equations/05-factoring/01-fac-common.md
source_hash: "a4a770ae"
translator: agent
reviewed_by: ""
---

Un rettangolo ha area $6x^2 + 9x$ e un lato $3x$. Quanto è lungo l'altro lato? Ci serve un polinomio $q$ tale che $3x \cdot q = 6x^2 + 9x$. Poiché $3x \cdot 2x = 6x^2$ e $3x \cdot 3 = 9x$, la proprietà distributiva dà
$$ 6x^2 + 9x = 3x(2x + 3). $$
Quindi l'altro lato è $2x + 3$ (@fig:fac-common).

::: figure fig:fac-common {fig=s15-fac-common width=0.75}
Un rettangolo di area $6x^2 + 9x$ con lato $3x$. Si divide in una parte $3x \cdot 2x = 6x^2$ e una parte $3x \cdot 3 = 9x$. L'altro lato è $2x + 3$.
:::

*Scomporre* un polinomio significa scriverlo come prodotto di due o più polinomi. Vogliamo fattori più semplici del polinomio: ogni fattore che non è un numero ha grado minore. Il termine viene dai libri precedenti, dove abbiamo scritto $12 = 2 \cdot 2 \cdot 3$ e $2a + 2b = 2(a + b)$.

## Il massimo comun divisore

In $6x^2 + 9x$ ogni termine è multiplo di $3x$. Un monomio che divide ogni termine di un polinomio è un *fattore comune* dei termini.

::: definition def:fac-gcf (Massimo comun divisore)
Consideriamo i termini di un polinomio a coefficienti interi. Il loro *massimo comun divisore* è il monomio che ha come coefficiente il massimo comun divisore dei coefficienti e che contiene ogni lettera con il più piccolo degli esponenti con cui compare nei termini.
:::

Per $6x^2 + 9x$ il massimo comun divisore di 6 e 9 è 3, e la più bassa potenza di $x$ è $x^1$. Quindi il massimo comun divisore è $3x$. Per raccoglierlo, dividi ogni termine per il fattore comune e scrivi i quozienti dentro una parentesi.

::: example ex:fac-gcf
(a) $10a^3 - 15a^2 = 5a^2(2a - 3)$.

(b) $4x^3y - 6x^2y^2 + 2x^2y = 2x^2y\left(2x - 3y + 1\right)$. L'ultimo termine $2x^2y$ è il fattore comune stesso, quindi il suo quoziente è 1.

(c) $-3x^2 + 12x = -3x(x - 4)$. Quando il coefficiente direttore è negativo, spesso raccogliamo un fattore negativo, così che la parentesi cominci con un termine positivo.

Verifica ogni risultato svolgendo il prodotto. Per (b): $2x^2y \cdot 2x - 2x^2y \cdot 3y + 2x^2y \cdot 1 = 4x^3y - 6x^2y^2 + 2x^2y$.
:::

::: pitfall pit:fac-lost-one
Quando un termine è uguale al fattore comune, il suo posto nella parentesi è 1, non 0. L'uguaglianza $2x^2y\left(2x - 3y\right) = 4x^3y - 6x^2y^2 + 2x^2y$ è falsa: lo sviluppo del membro di sinistra ha solo due termini. Conta i termini: la parentesi deve averne tanti quanti il polinomio.
:::

Lo stesso ragionamento vale per i numeri interi. Per calcolare $17 \cdot 23 + 17 \cdot 77$, raccogli 17: $17(23 + 77) = 17 \cdot 100 = 1700$.

## Un fattore comune che è una parentesi

Un fattore comune può essere un polinomio con più di un termine. In
$$ x(y + 2) - 3(y + 2) $$
entrambi i termini contengono la parentesi $y + 2$. La trattiamo come un unico blocco e la raccogliamo:
$$ x(y + 2) - 3(y + 2) = (y + 2)(x - 3). $$
È la proprietà distributiva $xB - 3B = B(x - 3)$ con $B = y + 2$.

A volte le parentesi differiscono solo per il segno. Poiché $2 - x = -(x - 2)$, possiamo renderle uguali:
$$ 5(x - 2) + y(2 - x) = 5(x - 2) - y(x - 2) = (x - 2)(5 - y). $$

::: pitfall pit:fac-sign-bracket
Le parentesi $a - b$ e $b - a$ non sono uguali: sono opposte. Prima di raccogliere una parentesi, controlla che sia la stessa in ogni termine, e, dove serve, cambia il segno con $b - a = -(a - b)$.
:::

## Raccoglimento parziale

Un polinomio con quattro termini potrebbe non avere un fattore comune a tutti e quattro, ma i suoi termini possono formare due gruppi con un fattore comune in ciascuno. Guarda
Guarda + 2x^2 + 3x + 6. $$
I primi due termini hanno fattore comune $x^2$, e gli ultimi due termini hanno fattore comune 3:
Guarda + 2x^2 + 3x + 6 = x^2(x + 2) + 3(x + 2). $$
Ora la parentesi $x + 2$ è comune ai due gruppi, e la raccogliamo:
$$ x^2(x + 2) + 3(x + 2) = (x + 2)\left(x^2 + 3\right). $$

::: definition def:fac-grouping (Raccoglimento parziale)
Il **raccoglimento parziale** è il metodo che suddivide i termini di un polinomio in gruppi e raccoglie un fattore comune da ogni gruppo. Poi si raccoglie una parentesi comune a tutti i gruppi.
:::

Il metodo funziona perché è lo sviluppo di un prodotto letto al contrario. Per quattro termini, lo sviluppo
$$ (a + b)(x + y) = ax + ay + bx + by $$
ha due gruppi, $a(x + y)$ e $b(x + y)$. La @fig:fac-grouping mostra i due gruppi come due rettangoli con un lato in comune.

::: figure fig:fac-grouping {fig=s15-fac-grouping width=0.85}
(a) Due rettangoli $a(x + y)$ e $b(x + y)$, ciascuno diviso in due parti. (b) Hanno il lato comune $x + y$, quindi insieme formano un rettangolo $(a + b)(x + y)$.
:::

::: example ex:fac-grouping
(a) $ax - ay + 2x - 2y = a(x - y) + 2(x - y) = (x - y)(a + 2)$.

(b) $x^3 - 3x^2 + 4x - 12 = x^2(x - 3) + 4(x - 3) = (x - 3)\left(x^2 + 4\right)$.

(c) $xy - 6 + 2x - 3y$. I primi due termini non hanno fattore comune. Cambia l'ordine: $xy + 2x - 3y - 6 = x(y + 2) - 3(y + 2) = (x - 3)(y + 2)$.

(d) $2ab - b - 10a + 5$. Raggruppa i primi due termini e gli ultimi due: $b(2a - 1) - 5(2a - 1) = (2a - 1)(b - 5)$. Nota il segno: $-10a + 5 = -5(2a - 1)$.
:::

In (c) il primo raccoglimento non funziona, ma un altro ordine dei termini aiuta. Se nessun ordine dei termini dà una parentesi comune, il raccoglimento parziale non aiuta.

::: example ex:fac-grouping-fail
Il polinomio $x^3 + x^2 + x + 2$ non si scompone per raccoglimento parziale. Il raccoglimento $x^2(x + 1) + (x + 2)$ dà due parentesi diverse. Anche il raccoglimento $\left(x^3 + x\right) + \left(x^2 + 2\right) = x\left(x^2 + 1\right) + \left(x^2 + 2\right)$ non funziona, e nemmeno $\left(x^3 + 2\right) + \left(x^2 + x\right)$. Infatti non ha alcun fattore $x - r$ con $r$ intero. Un fattore di questo tipo darebbe $x^3 + x^2 + x + 2 = (x - r)\left(x^2 + sx + t\right)$ con $s$ e $t$ interi. I termini noti danno $-rt = 2$, quindi $r$ divide 2. Il valore in $x = r$ sarebbe 0. Ma i valori in $1$, $-1$, $2$ e $-2$ sono $5$, $1$, $16$ e $-4$.
:::

## Una dimostrazione con la scomposizione

La scomposizione serve anche a dimostrare proprietà dei numeri interi.

::: proposition prop:fac-three-consecutive
Per ogni intero $n$, il numero $n^3 - n$ è divisibile per 6.
:::

::: proof
Raccogli il fattore comune $n$, poi usa la differenza di quadrati:
$$ n^3 - n = n\left(n^2 - 1\right) = (n - 1)n(n + 1). $$
Quindi $n^3 - n$ è il prodotto di tre interi consecutivi. Tra due numeri consecutivi uno è pari, quindi il prodotto è pari. Tra tre numeri consecutivi uno è multiplo di 3, quindi il prodotto è multiplo di 3. Un numero che è multiplo di 2 e di 3 è multiplo di 6.
:::

Per esempio, $5^3 - 5 = 120 = 4 \cdot 5 \cdot 6$ e $120 = 6 \cdot 20$.

::: check chk:fac-common
1. Raccogli il massimo comun divisore: $14x^2 - 21x$, $9a^3b^2 + 6a^2b^3 - 3a^2b^2$.
2. Scomponi $3x(x - 5) + 7(x - 5)$ e $a(b - 4) - 2(4 - b)$.
3. Scomponi per raccoglimento parziale: $x^3 + 5x^2 + 2x + 10$ e $ab + 3a - 2b - 6$.
4. Calcola a mente $37 \cdot 64 + 37 \cdot 36$.
:::
