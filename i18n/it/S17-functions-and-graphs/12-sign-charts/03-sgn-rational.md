---
title: Disequazioni razionali
source: content/S17-functions-and-graphs/12-sign-charts/03-sgn-rational.md
source_hash: "bb4dfc61"
translator: agent
reviewed_by: ""
---

Per quali valori di $x$ si ha $\frac{6}{x} > x - 1$? Nella Sezione 2 abbiamo visto che non si può moltiplicare per $x$ senza conoscerne il segno. In questa sezione non moltiplichiamo mai per un'espressione di segno sconosciuto. Invece portiamo tutti i termini da una parte e li scriviamo come un'unica frazione. Il segno di una frazione è il segno di un prodotto, per la @prop:sgn-quotient. Quindi lo schema dei segni della Sezione 1 completa il lavoro.

## Disequazioni razionali

::: definition def:sgn-rat-ineq (Disequazione razionale)
Una **disequazione razionale** è una disequazione tra due quozienti di polinomi, con $<$, $>$, $\le$ o $\ge$, in cui almeno un denominatore non è una costante. Un polinomio si considera un quoziente con denominatore 1. Il dominio della disequazione è l'insieme di tutti i valori di $x$ per cui nessun denominatore è 0.
:::

Per esempio, $\frac{6}{x} > x - 1$ e $\frac{2}{x - 1} \ge \frac{1}{x + 1}$ sono disequazioni razionali. Il dominio della prima è l'insieme di tutti gli $x \ne 0$, e quello della seconda è l'insieme di tutti gli $x$ tranne $1$ e $-1$. Un numero fuori dal dominio non è mai una soluzione, perché lì uno dei membri non ha valore.

::: proposition prop:sgn-rational (Un quoziente e un prodotto)
Siano $p$ e $q$ polinomi e sia $x$ un numero con $q(x) \ne 0$. Allora $\frac{p(x)}{q(x)}$ ha lo stesso segno di $p(x)q(x)$. Quindi le soluzioni di $\frac{p(x)}{q(x)} > 0$ sono le soluzioni di $p(x)q(x) > 0$. Le soluzioni di $\frac{p(x)}{q(x)} \ge 0$ sono le soluzioni di $p(x)q(x) \ge 0$ per cui $q(x) \ne 0$. Lo stesso vale per $<$ e $\le$.
:::

::: proof
La prima frase è la @prop:sgn-quotient con $a = p(x)$ e $b = q(x)$. Se $q(x) = 0$, allora $p(x)q(x) = 0$, quindi $x$ non è una soluzione di $p(x)q(x) > 0$ e non appartiene nemmeno al dominio di $\frac{p(x)}{q(x)} > 0$. Per $\ge$ dobbiamo rimuovere a mano questi numeri, poiché in essi $p(x)q(x) = 0 \ge 0$ è vero.
:::

Quindi in uno schema dei segni di $\frac{p(x)}{q(x)}$ i fattori di $p$ e di $q$ occupano le righe allo stesso modo. Gli zeri di $p$ danno 0 nell'ultima riga, e gli zeri di $q$ danno «indefinito».

Per risolvere una disequazione razionale seguiamo questi passi.

1. Trova il dominio: i numeri per cui nessun denominatore è 0.
2. Porta tutti i termini al membro di sinistra, in modo che quello di destra sia 0.
3. Scrivi il membro di sinistra come un'unica frazione $\frac{p(x)}{q(x)}$, con denominatore comune.
4. Scomponi completamente $p$ e $q$.
5. Costruisci uno schema dei segni con gli zeri di $p$ e di $q$.
6. Leggi l'insieme delle soluzioni. Aggiungi gli zeri di $p$ solo per $\ge$ e $\le$. Non aggiungere mai uno zero di $q$.

::: example ex:sgn-rat-first (La disequazione dell'inizio)
Risolvi $\frac{6}{x} > x - 1$.

Il dominio è $x \ne 0$. Portiamo i termini e usiamo il denominatore comune $x$:
$$ \frac{6}{x} - (x - 1) = \frac{6 - x^2 + x}{x} = \frac{-(x^2 - x - 6)}{x} = \frac{-(x - 3)(x + 2)}{x}. $$
Quindi la disequazione è $\frac{-(x - 3)(x + 2)}{x} > 0$. Gli zeri sono $-2$, 0 e 3, tutti distinti, e la costante è $-1$.

| | $(-\infty, -2)$ | $-2$ | $(-2, 0)$ | $0$ | $(0, 3)$ | $3$ | $(3, \infty)$ |
|---|---|---|---|---|---|---|---|
| $-(x - 3)$ | $+$ | $+$ | $+$ | $+$ | $+$ | $0$ | $-$ |
| $x + 2$ | $-$ | $0$ | $+$ | $+$ | $+$ | $+$ | $+$ |
| $x$ | $-$ | $-$ | $-$ | $0$ | $+$ | $+$ | $+$ |
| quoziente | $+$ | $0$ | $-$ | indefinito | $+$ | $0$ | $-$ |

L'insieme delle soluzioni è $(-\infty, -2) \cup (0, 3)$. Come verifica, per $x = -3$ il membro di sinistra è $-2$ e quello di destra è $-4$, e $-2 > -4$ è vero. La @fig:sgn-compare mostra i due grafici.
:::

::: figure fig:sgn-compare {fig=s17-sgn-compare width=0.8}
I grafici di $y = \frac{6}{x}$ e $y = x - 1$. Si incontrano in $x = -2$ e $x = 3$. Il grafico di $\frac{6}{x}$ sta sopra la retta su $(-\infty, -2)$ e su $(0, 3)$, intervalli segnati sull'asse $x$.
:::

::: example ex:sgn-rat-two (Due frazioni)
Risolvi $\frac{2}{x - 1} \ge \frac{1}{x + 1}$.

Il dominio è $x \ne 1$ e $x \ne -1$. Con denominatore comune $(x - 1)(x + 1)$,
$$ \frac{2}{x - 1} - \frac{1}{x + 1} = \frac{2(x + 1) - (x - 1)}{(x - 1)(x + 1)} = \frac{x + 3}{(x - 1)(x + 1)}. $$
Gli zeri sono $-3$, $-1$ e 1, tutti distinti, con costante 1. Per la @prop:sgn-rational e il @cor:sgn-alternate, i segni da destra a sinistra sono $+$, $-$, $+$, $-$. Quindi il quoziente è positivo su $(-3, -1)$ e su $(1, \infty)$, e vale 0 in $-3$. I numeri $-1$ e 1 non appartengono al dominio. L'insieme delle soluzioni è
$$ [-3, -1) \cup (1, \infty). $$
La @fig:sgn-rational mostra il grafico del quoziente.
:::

::: figure fig:sgn-rational {fig=s17-sgn-rational width=0.8}
Il grafico di $y = \frac{x + 3}{(x - 1)(x + 1)}$. Vale 0 in $-3$ e non ha valore in $-1$ e in 1, dove stanno le rette verticali tratteggiate. Sta sopra l'asse $x$ su $(-3, -1)$ e su $(1, \infty)$.
:::

Un fattore può stare sia al numeratore sia al denominatore. Possiamo semplificarlo, ma il suo zero resta fuori dal dominio.

::: example ex:sgn-rat-cancel (Un fattore semplificato)
Risolvi $\frac{x^2 - 1}{x - 1} > 0$.

Il dominio è $x \ne 1$. Per $x \ne 1$ si ha $\frac{x^2 - 1}{x - 1} = \frac{(x - 1)(x + 1)}{x - 1} = x + 1$. Quindi la disequazione dice $x + 1 > 0$ e $x \ne 1$. L'insieme delle soluzioni è $(-1, 1) \cup (1, \infty)$. Il Capitolo 11 mostra che il grafico di $\frac{x^2 - 1}{x - 1}$ è la retta $y = x + 1$ con un buco nel punto $(1, 2)$.
:::

Quando un denominatore non ha zeri, il suo segno è costante e possiamo moltiplicare per quel denominatore. Per esempio, $x^2 + 1 > 0$ per ogni $x$. Quindi $\frac{x}{x^2 + 1} \le \frac{1}{2}$ ha le stesse soluzioni di $2x \le x^2 + 1$, cioè $(x - 1)^2 \ge 0$. Ogni numero reale è una soluzione.

::: example ex:sgn-rat-non (Controesempio: una radice quadrata)
La disequazione $\frac{\sqrt{x}}{x - 4} > 0$ non è una disequazione razionale, poiché $\sqrt{x}$ non è un polinomio. Non possiamo applicare direttamente il metodo di questa sezione. Ma le regole sui segni restano utili. Per $x > 0$ il numero $\sqrt{x}$ è positivo, quindi il quoziente ha il segno di $x - 4$. In $x = 0$ il quoziente vale 0, e per $x < 0$ non ha valore. Quindi l'insieme delle soluzioni è $(4, \infty)$. La Sezione 4 tratta le radici quadrate.
:::

::: pitfall pit:sgn-multiply (Non moltiplicare per un'espressione di segno sconosciuto)
Un approccio comune a $\frac{6}{x} > x - 1$ consiste nel moltiplicare entrambi i membri per $x$. Si ottiene $6 > x^2 - x$, cioè $(x - 3)(x + 2) < 0$, con insieme delle soluzioni $(-2, 3)$. Questa risposta è sbagliata in tre modi. Contiene $x = -1$, per cui $-6 > -2$ è falso. Contiene $x = 0$, che non appartiene al dominio. E le manca $x = -3$, che invece è una soluzione. Moltiplicare per $x$ è corretto solo per $x > 0$; per $x < 0$ si inverte il verso (@prop:ine-moves). Confronta l'@ex:sgn-rat-first e la @fig:sgn-compare.
:::

::: check chk:sgn-rational
1. Risolvi $\frac{x - 4}{x + 2} \le 0$.
2. Risolvi $\frac{1}{x} < 1$.
3. Risolvi $\frac{x + 1}{x - 3} \ge 2$.
:::
