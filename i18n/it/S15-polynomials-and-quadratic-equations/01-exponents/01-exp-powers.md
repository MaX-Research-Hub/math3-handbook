---
title: Potenze
source: content/S15-polynomials-and-quadratic-equations/01-exponents/01-exp-powers.md
source_hash: "0599ac27"
translator: agent
reviewed_by: ""
---

Un quadrato di lato 5 cm ha area $5 \times 5 = 25$ cm². Un cubo di spigolo 5 cm ha volume $5 \times 5 \times 5 = 125$ cm³. In entrambi i casi moltiplichiamo un numero per sé stesso più volte. Prodotti come questi capitano così spesso che hanno un nome breve e una notazione breve.

::: definition def:exp-power (Potenza)
Sia $a$ un numero e sia $n$ un numero intero con $n \ge 1$. La **potenza** $n$-esima di $a$ è il prodotto di $n$ fattori, tutti uguali ad $a$:
$$ a^n = \underbrace{a \cdot a \cdot \ldots \cdot a}_{n \text{ fattori}}. $$
Il numero $a$ è la **base** della potenza e il numero $n$ è il suo **esponente**.
:::

Quindi $5^3 = 5 \cdot 5 \cdot 5 = 125$, con base 5 ed esponente 3. La prima potenza è il numero stesso: $a^1 = a$, un prodotto con un solo fattore. $a^n$ si legge «$a$ elevato alla $n$» oppure «$a$ alla $n$». La seconda potenza $a^2$ è il quadrato di $a$ e la terza potenza $a^3$ è il cubo di $a$. Questi nomi vengono dall'area di un quadrato e dal volume di un cubo (@fig:exp-square-cube).

::: figure fig:exp-square-cube {fig=s15-exp-square-cube width=0.9}
(a) Un quadrato di lato 3 contiene $3^2 = 9$ quadratini unitari. (b) Un cubo di spigolo 3 contiene $3^3 = 27$ cubetti unitari: 3 strati di 9.
:::

L'esponente conta i fattori, non i termini. La somma $a + a + a$ è $3a$, ma il prodotto $a \cdot a \cdot a$ è $a^3$.

::: example ex:exp-compute
Calcola le potenze.

(a) $2^6 = 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 \cdot 2 = 64$.

(b) $10^4 = 10 \cdot 10 \cdot 10 \cdot 10 = 10\,000$. Una potenza di 10 con esponente $n$ è 1 seguito da $n$ zeri.

(c) $\left(\frac{2}{3}\right)^3 = \frac{2}{3} \cdot \frac{2}{3} \cdot \frac{2}{3} = \frac{8}{27}$.

(d) $(0.1)^3 = 0.1 \cdot 0.1 \cdot 0.1 = 0.001$.

(e) $1^{50} = 1$ e $0^{7} = 0$, perché ogni fattore è 1, oppure ogni fattore è 0.
:::

::: example ex:exp-not-power
L'espressione $2 \cdot 3 \cdot 3$ non è una potenza di un numero nel senso della @def:exp-power, perché i suoi fattori non sono tutti uguali. Possiamo scriverla come $2 \cdot 3^2 = 18$. Inoltre $3^4$ e $4^3$ sono numeri diversi: $3^4 = 81$ e $4^3 = 64$. La base e l'esponente non si possono scambiare.
:::

## Potenze di numeri negativi

La base può essere negativa. In tal caso il segno della potenza dipende dall'esponente.

::: example ex:exp-negative-base
(a) $(-2)^2 = (-2)(-2) = 4$.

(b) $(-2)^3 = (-2)(-2)(-2) = 4 \cdot (-2) = -8$.

(c) $(-2)^4 = (-8)(-2) = 16$ e $(-2)^5 = 16 \cdot (-2) = -32$.
:::

I segni nell'@ex:exp-negative-base si alternano: più, meno, più, meno (@fig:exp-signs). L'enunciato che segue dice che questo succede sempre.

::: figure fig:exp-signs {fig=s15-exp-signs width=0.85}
I punti $(n, (-2)^n)$ da $n = 1$ a $5$. Gli esponenti pari danno punti sopra l'asse, quelli dispari danno punti sotto. La distanza dall'asse raddoppia a ogni passo.
:::

::: proposition prop:exp-sign (Il segno di una potenza)
Sia $a > 0$ e sia $n \ge 1$ un numero intero. Allora $(-a)^n = a^n$ quando $n$ è pari e $(-a)^n = -a^n$ quando $n$ è dispari. In particolare, la potenza di un numero negativo è positiva se l'esponente è pari e negativa se l'esponente è dispari.
:::

::: proof
La potenza $(-a)^n$ è un prodotto di $n$ fattori uguali a $-a$. Ciascun fattore è $(-1) \cdot a$. Riordiniamo i fattori, come permettono le proprietà commutativa e associativa:
$$ (-a)^n = \underbrace{(-1) \cdot \ldots \cdot (-1)}_{n \text{ fattori}} \cdot \underbrace{a \cdot \ldots \cdot a}_{n \text{ fattori}} = (-1)^n a^n. $$
Ora troviamo $(-1)^n$. Raggruppiamo i fattori $-1$ a due a due. Ciascuna coppia dà $(-1)(-1) = 1$. Se $n$ è pari, tutti i fattori sono in coppie, quindi $(-1)^n = 1$. Se $n$ è dispari, avanza un fattore $-1$, quindi $(-1)^n = 1 \cdot (-1) = -1$. Perciò $(-a)^n = a^n$ per $n$ pari e $(-a)^n = -a^n$ per $n$ dispari. L'ultima affermazione segue perché $a^n > 0$, come prodotto di numeri positivi.
:::

La dimostrazione mostra anche che il quadrato di un numero qualsiasi non è mai negativo. Se $a > 0$, allora $a^2 > 0$; se $a < 0$, allora $a^2 = (-a)^2 > 0$; e $0^2 = 0$. Quindi $x^2 \ge 0$ per ogni numero $x$, e $x^2 = 0$ solo per $x = 0$. Useremo questo fatto molte volte in questo libro.

## Potenze e ordine delle operazioni

In un'espressione calcoliamo le potenze prima dei prodotti e delle somme. L'esponente appartiene solo al simbolo che lo precede immediatamente, a meno che le parentesi indichino altro. Quindi $2 \cdot 3^2 = 2 \cdot 9 = 18$, ma $(2 \cdot 3)^2 = 6^2 = 36$.

::: pitfall pit:exp-minus-square ($-3^2$ è uguale a 9?)
No. In $-3^2$ l'esponente appartiene solo al 3. Prima si eleva al quadrato, poi si prende l'opposto: $-3^2 = -(3^2) = -9$. Con le parentesi, $(-3)^2 = (-3)(-3) = 9$. Allo stesso modo, $-x^2$ significa $-(x^2)$. Per $x = -3$ ha valore $-(-3)^2 = -9$, non 9. Quando sostituisci una lettera con un numero negativo, scrivilo tra parentesi.
:::

::: example ex:exp-order
Calcola il valore di ogni espressione per $x = -2$.

(a) $x^2 + 3x = (-2)^2 + 3(-2) = 4 - 6 = -2$.

(b) $-x^3 = -\left((-2)^3\right) = -(-8) = 8$.

(c) $(3x)^2 = (-6)^2 = 36$, ma $3x^2 = 3 \cdot 4 = 12$.

(d) $2x^4 - x = 2 \cdot 16 - (-2) = 34$.
:::

## Confronto tra potenze

Per una base maggiore di 1, le potenze crescono al crescere dell'esponente: $2 < 4 < 8 < 16$. Per una base tra 0 e 1, invece, diventano più piccole: $\frac{1}{2} > \frac{1}{4} > \frac{1}{8}$. Il motivo è che $a^{n+1} = a^n \cdot a$. Se $a > 1$, il numero positivo $a^n$ viene moltiplicato per un numero maggiore di 1, quindi diventa maggiore. Se $0 < a < 1$, viene moltiplicato per un numero minore di 1, quindi diventa minore.

Le potenze con lo stesso esponente seguono l'ordine delle loro basi: se $0 \le x < y$, allora $x^n < y^n$ per ogni numero intero $n \ge 1$. Qui lo dimostriamo per $n = 2$; il caso generale lo dimostri tu nell'@exr:exp-compare-powers. Se $0 \le x < y$, allora $x \cdot x \le x \cdot y < y \cdot y$. Il primo passaggio vale perché $x \le y$ e $x \ge 0$, e il secondo perché $x < y$ e $y > 0$. Quindi $x^2 < y^2$.

::: example ex:exp-compare
Qual è maggiore, $2^{10}$ o $10^3$? Abbiamo $2^{10} = 1024$ e $10^3 = 1000$, quindi $2^{10}$ è un po' maggiore. Per questo un kilobyte di memoria del computer era una volta di 1024 byte e non 1000: 1024 è una potenza di 2 vicina a 1000.
:::

::: check chk:exp-powers
1. Calcola $3^5$, $(-1)^{9}$, $\left(-\frac{1}{2}\right)^4$ e $(0.2)^3$.
2. Calcola il valore di $-x^2 + x^3$ per $x = -1$ e per $x = 2$.
3. $(-5)^{6}$ è positivo o negativo? E $-5^{6}$? Spiega perché.
4. Qual è maggiore, $3^4$ o $4^3$?
:::
