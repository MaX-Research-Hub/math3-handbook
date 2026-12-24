---
title: Esercizi
source: content/S17-functions-and-graphs/06-inverse/exercises.md
source_hash: "c3f8cd39"
translator: agent
reviewed_by: ""
---

::: exercise exr:finv-test {level=1}
Quali funzioni sono iniettive? Dai una dimostrazione, oppure due ingressi con la stessa uscita.

(a) $4 - 7x$ (b) $x^2 + 1$ (c) $x^3 - x$ (d) $\frac{1}{x + 2}$ (e) $|x|$ (f) $\sqrt x$
:::

::: exercise exr:finv-formula {level=1}
Trova l'inversa, con il suo dominio.

(a) $5x - 2$ (b) $\frac{x + 4}{3}$ (c) $x^3 - 8$ (d) $\frac1x + 2$ per $x \ne 0$
:::

::: exercise exr:finv-table {level=1}
Le funzioni $f$ e $g$ su $\{1, 2, 3, 4, 5\}$ hanno questi valori.

| $x$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $f(x)$ | 4 | 5 | 1 | 3 | 2 |
| $g(x)$ | 2 | 3 | 2 | 5 | 1 |

(a) Costruisci la tabella di $f^{-1}$, e trova $f^{-1}\big(f^{-1}(1)\big)$.

(b) Spiega perché $g$ non ha inversa.
:::

::: exercise exr:finv-values {level=1}
Sia $f(x) = 2x^3 + 1$. Trova $f^{-1}(17)$, $f^{-1}(1)$, $f^{-1}(-15)$ e $f^{-1}(-53)$ senza una formula per $f^{-1}$.
:::

::: exercise exr:finv-graph-points {level=1}
Una funzione crescente $f$ ha un grafico che passa per $(-2, -3)$, $(0, 1)$, $(1, 4)$ e $(3, 5)$.

(a) Indica quattro punti del grafico di $f^{-1}$, e trova $f^{-1}(4)$.

(b) Disegna i quattro punti di ciascun grafico e la retta $y = x$ in un'unica figura.
:::

::: exercise exr:finv-kelvin {level=1}
Una temperatura di $C$ gradi Celsius è $K = C + 273.15$ kelvin.

(a) Trova la funzione inversa, che porta i kelvin ai gradi Celsius.

(b) L'acqua bolle a 100 gradi Celsius al livello del mare. Quanti kelvin sono? Quanti gradi Celsius sono 0 kelvin?
:::

::: exercise exr:finv-fraction {level=2}
Sia $f(x) = \frac{2x - 1}{x + 3}$ con $x \ne -3$. Trova $f^{-1}$, l'immagine di $f$ e l'immagine di $f^{-1}$. Verifica che $f^{-1}(f(0)) = 0$.
:::

::: exercise exr:finv-restrict {level=2}
Sia $f(x) = x^2 + 6x$.

(a) Scrivi $f$ in forma canonica.

(b) Trova le inverse delle restrizioni di $f$ a $[-3, \infty)$ e a $(-\infty, -3]$, con i loro domini.

(c) Per la restrizione a $[-3, \infty)$, trova $f^{-1}(16)$ e fai la verifica.
:::

::: exercise exr:finv-increasing {level=2}
Sia $f(x) = x^3 + 3x$.

(a) Dimostra che $f$ è crescente.

(b) Trova $f^{-1}(4)$, $f^{-1}(14)$ e $f^{-1}(-36)$.

(c) Trova tutti i punti in cui i grafici di $f$ e $f^{-1}$ si incontrano.
:::

::: exercise exr:finv-compose {level=2}
Sia $f(x) = 2x + 1$ e $g(x) = x^3$.

(a) Trova $(g \circ f)^{-1}$ in due modi: risolvendo $y = (2x + 1)^3$, e con il @thm:finv-composite.

(b) Trova $(f \circ g)^{-1}$.
:::

::: exercise exr:finv-self {level=2}
(a) Dimostra che $f(x) = \frac{3x + 4}{x - 3}$ con $x \ne 3$ è la propria inversa.

(b) Trova il numero $k$ tale che $g(x) = \frac{kx + 1}{x - 2}$ con $x \ne 2$ sia la propria inversa.
:::

::: exercise exr:finv-meet {level=2}
(a) Trova i punti in cui il grafico di $y = x^2$ per $x \ge 0$ incontra il grafico della sua inversa.

(b) Dimostra che il grafico di $y = x^2 + 1$ per $x \ge 0$ non incontra il grafico della sua inversa. Disegna entrambi i grafici.
:::

::: exercise exr:finv-moved {level=2}
Sia $g(x) = (x - 2)^3 + 1$.

(a) Trova $g^{-1}$ risolvendo $y = g(x)$.

(b) Trova $g^{-1}$ con l'@ex:finv-moved, e confronta.

(c) Descrivi il grafico di $g^{-1}$ come una traslazione del grafico di $y = \sqrt[3]{x}$.
:::

::: exercise exr:finv-disc {level=2}
Un disco di raggio $r$ cm ha area $A(r) = \pi r^2$ centimetri quadrati.

(a) Perché prendiamo il dominio $[0, \infty)$ per $A$? Trova la funzione inversa, che porta l'area al raggio.

(b) Trova il raggio di un disco di area 50 cm², con un'approssimazione di 0.01 cm.
:::

::: exercise exr:finv-mobius {level=3}
Sia $f(x) = \frac{ax + b}{cx + d}$ con $c \ne 0$ e $ad - bc \ne 0$, per $x \ne -\frac dc$.

(a) Dimostra che $f^{-1}(x) = \frac{dx - b}{-cx + a}$ per $x \ne \frac ac$.

(b) Dimostra che $f$ è la propria inversa esattamente quando $a + d = 0$.

(c) Che cosa succede quando $ad - bc = 0$? Prova con $\frac{2x + 4}{x + 2}$.
:::

::: exercise exr:finv-root-sum {level=3}
Sia $f(x) = x + \sqrt x$ per $x \ge 0$.

(a) Dimostra che $f$ è crescente, e trova la sua immagine.

(b) Trova $f^{-1}(6)$ e $f^{-1}(12)$.

(c) Trova una formula per $f^{-1}$. Usa la funzione interna $u = \sqrt x$, come nel Capitolo 5.
:::

::: exercise exr:finv-pieces {level=3}
Sia $f(x) = 2x$ per $x \le 1$ e $f(x) = x + 1$ per $x > 1$.

(a) Dimostra che $f$ è crescente.

(b) Trova $f^{-1}$ come funzione definita a tratti.

(c) Disegna i grafici di $f$ e $f^{-1}$ in un'unica figura.
:::

::: exercise exr:finv-one-sided {level=3}
Sia $f(x) = \sqrt x$ per $x \ge 0$, e $g(x) = x^2$ per ogni $x$ reale.

(a) Dimostra che $g(f(x)) = x$ per ogni $x \ge 0$.

(b) Dimostra che $f(g(x)) = x$ è falso per qualche $x$.

(c) Spiega perché (a) e (b) non contraddicono la @prop:finv-check. Quale restrizione di $g$ è $f^{-1}$?

(d) Dimostra in generale: se $g(f(x)) = x$ per ogni $x$ nel dominio di $f$, allora $f$ è iniettiva.
:::

::: exercise exr:finv-cubic {level=3}
Sia $f(x) = x^3 + 3x^2 + 3x + 5$.

(a) Scrivi $f(x) = (x + p)^3 + q$ per opportuni numeri $p$ e $q$.

(b) Dimostra che $f$ è iniettiva, e trova $f^{-1}$.

(c) Trova $f^{-1}(12)$ e $f^{-1}(4)$.
:::

::: exercise exr:finv-herschel {level=4 source=miller2026trig}
Nel 1813 John Herschel introdusse l'esponente $-1$ per una funzione inversa. Questo esercizio mostra perché il segno si adatta alle iterate del Capitolo 5. Sia $f$ iniettiva con dominio $A$ e immagine $A$. Per $n \ge 1$ poni $f^{-n} = (f^{-1})^n$, l'$n$-esima iterata di $f^{-1}$.

(a) Dimostra che $f^n$ è iniettiva e $(f^n)^{-1} = f^{-n}$ per ogni $n \ge 1$.

(b) Dimostra che $f^m \circ f^{-n} = f^{m - n}$ per $m \ge n \ge 1$.

(c) Sia $f(x) = 2x + 1$. Dimostra che $f^n(x) + 1 = 2^n (x + 1)$ per ogni intero $n$: positivo, zero e negativo.

(d) Per $f(x) = 2x$, leggi per un momento $f^{-1}(x)$ come $\frac{1}{f(x)}$. Dimostra che allora $f\big(f^{-1}(x)\big) \ne x$ per $x = 2$. Quale regola delle iterate non vale più?
:::

## Parliamone

1. Indica esempi di processi della vita quotidiana che si possono annullare e di processi che non si possono annullare. Che cosa fa la differenza?
2. Perché una funzione iniettiva ha bisogno sia del dominio sia dell'immagine per avere un'inversa? Che cosa va storto se dimentichiamo l'immagine?
3. Il criterio della retta verticale e il criterio della retta orizzontale si somigliano. Che legame c'è tra i due attraverso la simmetria rispetto alla retta $y = x$?
4. Quando restringi una funzione per ottenere un'inversa, fai una scelta. Chi fa questa scelta per la radice quadrata? Un'altra scelta potrebbe essere utile?
