---
title: Scegliere un metodo
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/04-qf-choosing.md
source_hash: "e4375b8f"
translator: agent
reviewed_by: ""
---

La formula risolutiva risolve ogni equazione di secondo grado. Ma non è sempre il modo più rapido. Per $x^2 - 9 = 0$, la formula dà $x = \frac{0 \pm \sqrt{36}}{2} = \pm 3$, dopo un po' di lavoro. L'equazione $x^2 = 9$ dà la stessa risposta in una riga. Chi è bravo a risolvere prima guarda l'equazione e poi sceglie.

## Guarda prima di calcolare

Ecco le domande da porsi, in ordine (@fig:qf-methods).

1. $b = 0$? Allora l'equazione è $ax^2 + c = 0$, cioè $x^2 = -\frac{c}{a}$. Estrai le radici quadrate, come nel Capitolo 2.
2. $c = 0$? Allora l'equazione è $ax^2 + bx = 0$, cioè $x(ax + b) = 0$. Le radici sono $0$ e $-\frac{b}{a}$.
3. Il membro di sinistra si scompone subito? Allora usa la legge di annullamento del prodotto del Capitolo 6.
4. $b$ è pari? Allora usa la formula ridotta della Sezione 3.
5. In tutti gli altri casi, usa la formula risolutiva.

Prima di iniziare, dividi anche per un divisore comune di $a$, $b$ e $c$, e moltiplica per $-1$ se $a$ è negativo. Numeri più piccoli significano meno errori.

::: figure fig:qf-methods {fig=s15-qf-methods width=0.9}
Uno schema per risolvere $ax^2 + bx + c = 0$. Ogni domanda porta o a un metodo rapido o alla domanda successiva. La formula in fondo funziona in ogni caso.
:::

::: example ex:qf-choose
Risolvi ogni equazione con un metodo rapido.

(a) $3x^2 - 27 = 0$. Qui $b = 0$. Quindi $x^2 = 9$, e $x = 3$ oppure $x = -3$.

(b) $5x^2 + 7x = 0$. Qui $c = 0$. Quindi $x(5x + 7) = 0$, e $x = 0$ oppure $x = -\frac{7}{5}$.

(c) $x^2 - x - 12 = 0$. I numeri $-4$ e $3$ hanno prodotto $-12$ e somma $-1$. Quindi $(x - 4)(x + 3) = 0$, e $x = 4$ oppure $x = -3$.

(d) $x^2 + 10x + 7 = 0$. Qui $b = 10$ è pari, con $b' = 5$. Quindi $D' = 25 - 7 = 18$, e $x = -5 \pm \sqrt{18} = -5 \pm 3\sqrt{2}$.

(e) $-4x^2 + 10x - 2 = 0$. Dividi per $-2$: $2x^2 - 5x + 1 = 0$. Ora $D = 25 - 8 = 17$, e $x = \frac{5 \pm \sqrt{17}}{4}$.
:::

Nel caso (c) la formula funzionerebbe comunque: $D = 1 + 48 = 49$ e $x = \frac{1 \pm 7}{2}$. I due metodi concordano, come deve essere. La scomposizione è stata più rapida, perché abbiamo visto subito la coppia $-4$, $3$.

::: pitfall pit:qf-search-long
Cercare una scomposizione può richiedere tempo. Se dopo un breve tentativo non trovi nessuna coppia di fattori, fermati e usa la formula. La parte successiva di questa sezione mostra che il discriminante dice in anticipo se la ricerca può avere successo.
:::

## Quando le radici sono frazioni?

Le radici in (c) sono numeri interi, e le radici in (d) e (e) contengono radici quadrate. Da che cosa dipende? Per le equazioni a coefficienti interi, la risposta è di nuovo il discriminante.

Un numero è *razionale* se è una frazione $\frac{p}{q}$ di due interi con $q \ne 0$. Un *quadrato perfetto* è il quadrato di un intero: $0, 1, 4, 9, 16, \dots$. Prima serve un fatto sulle radici quadrate. È l'@exr:surd-whole-or-surd del Capitolo 2, e ne diamo qui una dimostrazione breve.

::: lemma lem:qf-sqrt-rational
Sia $n \ge 0$ un intero. Se $\sqrt{n}$ è razionale, allora $\sqrt{n}$ è un intero e $n$ è un quadrato perfetto.
:::

::: proof
Supponi che $\sqrt{n}$ sia razionale ma non un numero intero. Tra tutti i modi di scrivere $\sqrt{n} = \frac{p}{q}$ con $p$ e $q > 0$ interi, scegli quello con il denominatore $q$ più piccolo. Allora $p^2 = nq^2$, quindi $p\sqrt{n} = \frac{p^2}{q} = nq$.

Sia $k$ l'intero tale che $k < \sqrt{n} < k + 1$. Questo $k$ esiste, perché $\sqrt{n}$ non è intero. Poniamo $q' = p - kq$. È un intero, e $q' = q\left(\sqrt{n} - k\right)$, quindi $0 < q' < q$.

Ora $q'\sqrt{n} = p\sqrt{n} - kq\sqrt{n} = nq - kp$. Questo è un intero; chiamiamolo $p'$. Quindi $\sqrt{n} = \frac{p'}{q'}$ con denominatore positivo $q' < q$. Questo contraddice la scelta di $q$. Quindi $\sqrt{n}$ è un intero $m$, e $n = m^2$ è un quadrato perfetto.
:::

Per esempio, $\sqrt{2}$, $\sqrt{17}$ e $\sqrt{18}$ non sono razionali, perché 2, 17 e 18 non sono quadrati perfetti. Il Capitolo 2 ha dimostrato questo fatto per $\sqrt{2}$ in un altro modo (@thm:surd-root2).

::: proposition prop:qf-rational-roots (Radici razionali)
Siano $a$, $b$ e $c$ interi con $a \ne 0$, e sia $D = b^2 - 4ac \ge 0$. Allora le radici di $ax^2 + bx + c = 0$ sono razionali esattamente quando $D$ è un quadrato perfetto.
:::

::: proof
Se $D = m^2$ per un intero $m \ge 0$, allora $\sqrt{D} = m$, e le radici $\frac{-b \pm m}{2a}$ sono frazioni di interi. Quindi sono razionali.

Viceversa, sia $r = \frac{-b + \sqrt{D}}{2a}$ razionale. Allora $\sqrt{D} = 2ar + b$ è razionale, come prodotto e somma di numeri razionali. Per il @lem:qf-sqrt-rational, $D$ è un quadrato perfetto. Lo stesso ragionamento vale per l'altra radice, con $\sqrt{D} = -(2ar + b)$.
:::

::: example ex:qf-rational
(a) $6x^2 - x - 2 = 0$. $D = 1 + 48 = 49 = 7^2$. Le radici sono razionali: $x = \frac{1 \pm 7}{12}$, quindi $x = \frac{2}{3}$ oppure $x = -\frac{1}{2}$.

(b) $2x^2 + 3x - 1 = 0$. $D = 9 + 8 = 17$, che non è un quadrato perfetto. Le radici $\frac{-3 \pm \sqrt{17}}{4}$ non sono razionali.

(c) $x^2 - 6x + 9 = 0$. $D = 0 = 0^2$. La radice doppia 3 è razionale.
:::

## Il test per la scomposizione

Nel Capitolo 5 cercavamo due interi $m$ e $n$ con $m + n = b$ e $mn = ac$. Quando esistono, il trinomio si spezza e si scompone. Il discriminante dice in anticipo se la ricerca può avere successo.

::: proposition prop:qf-split-test (Il discriminante e la scissione)
Siano $a$, $b$ e $c$ interi con $a \ne 0$. Esistono interi $m$ e $n$ con $m + n = b$ e $mn = ac$ esattamente quando $D = b^2 - 4ac$ è un quadrato perfetto.
:::

::: proof
Supponi che $m + n = b$ e $mn = ac$. Allora
$$ D = b^2 - 4ac = (m + n)^2 - 4mn = m^2 - 2mn + n^2 = (m - n)^2. $$
Quindi $D$ è un quadrato perfetto.

Viceversa, poni $D = d^2$ con $d \ge 0$ intero. I numeri $b^2$ e $d^2 = b^2 - 4ac$ differiscono di un multiplo di 4, quindi sono entrambi pari o entrambi dispari. Un numero pari ha quadrato pari e un numero dispari ha quadrato dispari. Quindi $b$ e $d$ sono entrambi pari o entrambi dispari, e $b + d$ e $b - d$ sono pari. Quindi
$$ m = \frac{b + d}{2} \quad\text{e}\quad n = \frac{b - d}{2} $$
sono numeri interi. La loro somma è $b$ e il loro prodotto è $\frac{b^2 - d^2}{4} = \frac{4ac}{4} = ac$.
:::

Per la @prop:fac-split-converse, ogni scomposizione $(px + q)(rx + s)$ con coefficienti interi dà una coppia di questo tipo. Quindi se $D$ non è un quadrato perfetto, il trinomio non si scompone con coefficienti interi. Per $2x^2 + 3x - 1$, $D = 17$, e la ricerca del Capitolo 5 doveva fallire. Quando $D$ è un quadrato perfetto, la dimostrazione dà addirittura la coppia: $m$ e $n$ sono $\frac{b \pm \sqrt{D}}{2}$.

::: example ex:qf-split-test
Scomponi $12x^2 + 7x - 12$.

$D = 49 + 576 = 625 = 25^2$. Quindi la coppia esiste: $m = \frac{7 + 25}{2} = 16$ e $n = \frac{7 - 25}{2} = -9$. Verifica: $16 + (-9) = 7$ e $16 \cdot (-9) = -144 = 12 \cdot (-12)$. Spezza il termine centrale e raccogli:
$$ 12x^2 + 16x - 9x - 12 = 4x(3x + 4) - 3(3x + 4) = (3x + 4)(4x - 3). $$
:::

Le coppie con prodotto $-144$ e primo numero positivo sono 15. Il discriminante ha trovato subito quella giusta.

::: pitfall pit:qf-perfect-square-integer
Il test vale per coefficienti interi. L'equazione $x^2 - \frac{1}{4} = 0$ ha $D = 1$ e le radici razionali $\pm\frac{1}{2}$. Ma $x^2 - 2\sqrt{2}\,x + 1 = 0$ ha $D = 8 - 4 = 4 = 2^2$, e le radici $\sqrt{2} \pm 1$ non sono razionali. Prima di usare il test, rendi i coefficienti interi.
:::

::: check chk:qf-choosing
1. Scegli un metodo e risolvi: (a) $7x^2 - 28 = 0$ (b) $x^2 - 7x + 10 = 0$ (c) $x^2 - 4x - 1 = 0$ (d) $3x^2 + x - 1 = 0$.
2. Senza risolvere, di' quali equazioni hanno radici razionali: (a) $x^2 + x - 6 = 0$ (b) $2x^2 + 5x + 1 = 0$ (c) $4x^2 - 4x - 3 = 0$.
3. Usa il discriminante per trovare la coppia di scissione di $10x^2 - 11x - 6$, e scomponi il trinomio.
:::
