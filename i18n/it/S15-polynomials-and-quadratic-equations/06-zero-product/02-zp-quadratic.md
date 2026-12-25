---
title: Equazioni di secondo grado
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/02-zp-quadratic.md
source_hash: "f661c04b"
translator: agent
reviewed_by: ""
---

L'apertura del capitolo ha risolto $x(x + 2) = 24$ in tre passaggi: ha portato tutti i termini al membro di sinistra, ha scomposto e ha usato la legge di annullamento del prodotto. Questa sezione dà un nome agli oggetti di questo metodo e dimostra che trova tutte le soluzioni.

## Equazioni di secondo grado e loro radici

L'equazione $x^2 + 2x - 24 = 0$ è un esempio del tipo di equazione che studiamo nel resto di questo libro.

::: definition def:zp-quadratic-equation (Equazione di secondo grado)
Un'**equazione di secondo grado** nell'incognita $x$ è un'equazione che si può scrivere nella forma
$$ ax^2 + bx + c = 0, $$ {#eq:zp-standard}
dove $a$, $b$ e $c$ sono numeri e $a \ne 0$. I numeri $a$, $b$ e $c$ sono i coefficienti dell'equazione, e @eq:zp-standard è la sua forma normale.
:::

Il membro di sinistra dell'@eq:zp-standard è un polinomio di secondo grado, come nel Capitolo 3. La condizione $a \ne 0$ è importante. Se $a = 0$, l'equazione è $bx + c = 0$, che è lineare, e in S11 l'abbiamo risolta.

::: definition def:zp-root (Radice)
Un numero $r$ è una **radice** di un polinomio $p$ quando $p(r) = 0$. Le radici di $p$ sono le soluzioni dell'equazione $p(x) = 0$, e le chiamiamo anche **radici** di questa equazione.
:::

Quindi «radice» e «soluzione» significano la stessa cosa per un'equazione della forma $p(x) = 0$. Per esempio, 4 e $-6$ sono le radici di $x^2 + 2x - 24$, perché $16 + 8 - 24 = 0$ e $36 - 12 - 24 = 0$. Il numero 1 non è una radice, perché $1 + 2 - 24 = -21$. La parola viene dai vecchi libri di algebra, dove l'incognita era la «radice» del proprio quadrato (vedi le Note).

::: example ex:zp-which
Quali di queste equazioni sono di secondo grado? Per ciascuna di quelle di secondo grado, scrivi la forma normale e i coefficienti.

(a) $3x^2 - 5x + 2 = 0$. È già in forma normale, con $a = 3$, $b = -5$ e $c = 2$.

(b) $x^2 = 7x$. Sottrai $7x$ da entrambi i membri: $x^2 - 7x = 0$. È di secondo grado, con $a = 1$, $b = -7$ e $c = 0$.

(c) $(x - 1)(x + 3) = 5$. Sviluppa e sottrai 5: $x^2 + 2x - 8 = 0$. È di secondo grado, con $a = 1$, $b = 2$ e $c = -8$.

(d) $(x + 1)^2 = x^2 + 4$. Sviluppa: $x^2 + 2x + 1 = x^2 + 4$. Quando sottrai $x^2$ da entrambi i membri, il quadrato scompare e si ottiene $2x - 3 = 0$. Questa equazione è lineare, non di secondo grado, anche se all'inizio contiene $x^2$. La sua unica soluzione è $x = \frac{3}{2}$.

(e) $x^3 - x = 0$ non è di secondo grado: contiene il cubo dell'incognita. La Sezione 5 la risolve.
:::

## Risolvere per scomposizione

L'esempio iniziale mostra un metodo. Scriviamolo passo per passo.

1. Porta tutti i termini da una parte, in modo che dall'altra ci sia 0. Scrivi l'equazione in forma normale.
2. Scomponi il membro di sinistra in fattori di grado 1.
3. Usa la legge di annullamento del prodotto: uno dei fattori è 0.
4. Risolvi ciascuna delle equazioni lineari.
5. Verifica ogni soluzione nella prima equazione.

Il passaggio 5 non è necessario per la logica, perché ogni passaggio porta a un'equazione equivalente. Ma serve a trovare errori di calcolo, e costa poco.

::: example ex:zp-factor-1
Risolvi $x^2 - x - 6 = 0$.

Servono due numeri con prodotto $-6$ e somma $-1$: sono $-3$ e 2. Quindi
$$ x^2 - x - 6 = (x - 3)(x + 2) = 0, $$
e $x = 3$ oppure $x = -2$. Verifica: $9 - 3 - 6 = 0$ e $4 + 2 - 6 = 0$.
:::

Le radici si vedono anche in un disegno. Il grafico della funzione $y = x^2 - x - 6$ è l'insieme dei punti $(x, y)$ con $y = x^2 - x - 6$. Una radice è un numero $x$ per cui $y = 0$, quindi è un punto in cui il grafico interseca l'asse $x$ (@fig:zp-roots-graph). Il Capitolo 9 studia questi grafici, le parabole.

::: figure fig:zp-roots-graph {fig=s15-zp-roots-graph width=0.5}
Il grafico di $y = x^2 - x - 6$ interseca l'asse $x$ nelle due radici, $-2$ e 3. Interseca l'asse $y$ nel termine noto, $-6$.
:::

::: example ex:zp-factor-2
Risolvi $2x^2 + 5x = 3$.

Passaggio 1: $2x^2 + 5x - 3 = 0$. Passaggio 2: con il metodo del Capitolo 5, cerchiamo due numeri con prodotto $2 \cdot (-3) = -6$ e somma 5. Sono 6 e $-1$, quindi
$$ 2x^2 + 5x - 3 = 2x^2 + 6x - x - 3 = 2x(x + 3) - (x + 3) = (2x - 1)(x + 3). $$
Passaggi 3 e 4: $2x - 1 = 0$ oppure $x + 3 = 0$, quindi $x = \frac{1}{2}$ oppure $x = -3$.

Passaggio 5: $2 \cdot \frac{1}{4} + \frac{5}{2} = \frac{1}{2} + \frac{5}{2} = 3$, e $2 \cdot 9 - 15 = 3$.
:::

::: example ex:zp-factor-3
Risolvi $x^2 = 16$ e $9x^2 - 4 = 0$.

Entrambi i membri di sinistra sono differenze di quadrati (Capitolo 4). Per la prima, $x^2 - 16 = (x - 4)(x + 4) = 0$, quindi $x = 4$ oppure $x = -4$. Per la seconda, $9x^2 - 4 = (3x - 2)(3x + 2) = 0$, quindi $x = \frac{2}{3}$ oppure $x = -\frac{2}{3}$.
:::

::: example ex:zp-factor-4
Risolvi $x^2 - 10x + 25 = 0$.

Il membro di sinistra è un quadrato perfetto: $(x - 5)^2 = 0$. Entrambi i fattori danno $x = 5$, quindi 5 è l'unica radice. Diciamo che 5 è una radice doppia, perché il fattore $x - 5$ compare due volte. Il Capitolo 8 riprende le radici doppie.
:::

::: example ex:zp-factor-5
Risolvi $6x^2 = 15x$.

Porta i termini da una parte: $6x^2 - 15x = 0$. Il fattore comune è $3x$, quindi $3x(2x - 5) = 0$. Il fattore 3 non è mai 0. Quindi $x = 0$ oppure $x = \frac{5}{2}$.
:::

## Non più di due radici

Alcune equazioni di secondo grado hanno due radici, come nell'@ex:zp-factor-1. Alcune ne hanno una, come nell'@ex:zp-factor-4. Alcune non ne hanno nessuna: per ogni numero reale $x$ si ha $x^2 \ge 0$, quindi $x^2 + 1 \ge 1$, e l'equazione $x^2 + 1 = 0$ non ha radici reali. E tre radici? La proposizione seguente dice che non è possibile.

::: proposition prop:zp-at-most-two (Al più due radici)
Un'equazione di secondo grado $ax^2 + bx + c = 0$ con $a \ne 0$ ha al massimo due radici diverse.
:::

::: proof
Supponi che l'equazione abbia due radici diverse $r$ e $s$. Dimostriamo che ogni radice $t$ è uguale a $r$ oppure a $s$.

Poiché $r$ e $s$ sono radici,
$$ ar^2 + br + c = 0 \qquad \text{e} \qquad as^2 + bs + c = 0. $$
Sottrai la seconda equazione dalla prima. I termini $c$ si annullano:
$$ a(r^2 - s^2) + b(r - s) = 0. $$
Per la differenza di quadrati, $r^2 - s^2 = (r - s)(r + s)$, quindi possiamo raccogliere il fattore comune $r - s$:
$$ (r - s)\bigl(a(r + s) + b\bigr) = 0. $$
Poiché $r \ne s$, il primo fattore non è 0. Per il @thm:zp-zero-product, il secondo fattore è 0: $a(r + s) + b = 0$. Poiché $a \ne 0$, possiamo dividere per $a$:
$$ r + s = -\frac{b}{a}. $$ {#eq:zp-sum-of-roots}
Ora sia $t$ una radice e supponi che $t \ne r$. Lo stesso calcolo con le due radici diverse $r$ e $t$ dà $r + t = -\frac{b}{a}$. Quindi $r + t = r + s$, e $t = s$. Quindi ogni radice è $r$ oppure $s$, e l'equazione non ha una terza radice.
:::

La dimostrazione dà più di quanto prometteva. L'equazione @eq:zp-sum-of-roots dice che la somma di due radici diverse è sempre $-\frac{b}{a}$. Per $x^2 - x - 6 = 0$, le radici 3 e $-2$ hanno somma $1 = -\frac{-1}{1}$. Il Capitolo 11 riguarda questa somma e il prodotto delle radici.

Quindi quando abbiamo trovato due radici diverse di un'equazione di secondo grado, le abbiamo trovate tutte. È per questo che l'apertura del capitolo ha un solo riquadro.

::: pitfall pit:zp-half-answer (Metà della risposta)
Da $x^2 = 16$, molti studenti scrivono solo $x = 4$. Ma anche $(-4)^2 = 16$. Scomponi, come nell'@ex:zp-factor-3, e ottieni entrambe le radici. Il Capitolo 2 ha scritto le due radici di $x^2 = c$ per $c > 0$ come $\pm\sqrt{c}$.
:::

::: pitfall pit:zp-standard-first (Scomporre la forma normale)
In $x^2 + 2x = 24$, il membro di sinistra si scompone come $x(x + 2)$, ma questo non aiuta: il membro di destra è 24, non 0. Porta sempre l'equazione alla forma «polinomio $= 0$» prima di scomporre. La Sezione 3 mostra che cosa succede se non lo fai.
:::

::: check chk:zp-quadratic
1. Scrivi $x(2x - 1) = 3$ in forma normale e indica $a$, $b$ e $c$.
2. $(x - 2)^2 = x^2 + 1$ è un'equazione di secondo grado? Risolvila.
3. Risolvi $x^2 + 3x - 10 = 0$ e $3x^2 = 12$.
4. $-1$ è una radice di $x^2 + 4x + 3$? E 1?
:::
