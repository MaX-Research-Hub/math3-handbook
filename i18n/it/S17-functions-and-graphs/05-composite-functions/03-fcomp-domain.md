---
title: "Dominio e immagine di una funzione composta"
source: content/S17-functions-and-graphs/05-composite-functions/03-fcomp-domain.md
source_hash: "cd92b168"
translator: agent
reviewed_by: ""
---

Una fila di macchine funziona solo quando ogni macchina può ricevere il proprio ingresso. L'uscita della prima macchina potrebbe essere un numero che la seconda macchina rifiuta. In questa sezione troviamo il dominio di una funzione composta e poi la sua immagine.

## Il dominio

Per la @def:fcomp-composition, il dominio di $g \circ f$ è formato dagli $x$ nel dominio di $f$ tali che $f(x)$ sia nel dominio di $g$. Lo troviamo in due passi. Prima scriviamo il dominio di $f$. Poi aggiungiamo la condizione che $f(x)$ sia un ingresso valido per $g$.

::: example ex:fcomp-domain-root (La radice di un polinomio di secondo grado)
Sia $f(x) = x^2 - 4$ e $g(u) = \sqrt u$. Trova $g \circ f$ e il suo dominio.

La regola è $(g \circ f)(x) = \sqrt{x^2 - 4}$. Il dominio di $f$ è $\mathbb{R}$ e quello di $g$ è $[0, \infty)$. Quindi deve essere $x^2 - 4 \ge 0$, cioè $x^2 \ge 4$, ossia $|x| \ge 2$. Il dominio è $(-\infty, -2] \cup [2, \infty)$. La @fig:fcomp-domain mostra il grafico. Non c'è grafico tra $-2$ e 2, perché lì la parabola $y = x^2 - 4$ sta sotto l'asse delle ascisse.
:::

::: figure fig:fcomp-domain {fig=s17-fcomp-domain width=0.7}
La parabola $y = x^2 - 4$ (tratteggiata) e il grafico di $y = \sqrt{x^2 - 4}$ (continuo). La composizione esiste solo dove la parabola è sull'asse $x$ o sopra, cioè per $|x| \ge 2$.
:::

Questo dominio è il dominio naturale della formula $\sqrt{x^2 - 4}$, nel senso della @def:dom-natural. In generale, il dominio naturale di una formula è il dominio della composizione che la formula descrive. Il metodo in due passi lo trova.

## Una formula può nascondere il dominio

Se semplifichiamo una formula per $g \circ f$, la formula semplificata può avere un dominio naturale più grande. Il dominio di $g \circ f$ non cambia quando semplifichiamo. Quindi dobbiamo trovare il dominio prima di semplificare e conservarlo.

::: example ex:fcomp-simplify (Una semiretta con un estremo)
Sia $f(x) = \sqrt x$ e $g(x) = x^2 - 4$. Trova $g \circ f$ e il suo dominio.

Il dominio di $f$ è $[0, \infty)$ e $g$ accetta ogni ingresso reale. Quindi il dominio di $g \circ f$ è $[0, \infty)$. Per $x \ge 0$ si ha $(\sqrt x)^2 = x$, quindi
$$ (g \circ f)(x) = (\sqrt x)^2 - 4 = x - 4 \quad \text{per } x \ge 0. $$
Il grafico non è tutta la retta $y = x - 4$. È la semiretta che parte dal punto $(0, -4)$, come nella @fig:fcomp-simplify. Nell'altro ordine, $(f \circ g)(x) = \sqrt{x^2 - 4}$, la funzione dell'@ex:fcomp-domain-root.
:::

::: figure fig:fcomp-simplify {fig=s17-fcomp-simplify width=0.7}
Il grafico di $y = (\sqrt x)^2 - 4$ è la parte della retta $y = x - 4$ con $x \ge 0$ (tratto continuo), con l'estremo $(0, -4)$. Il resto della retta (tratteggiato) non fa parte del grafico.
:::

::: pitfall pit:fcomp-root-square (Due composizioni diverse)
Le funzioni $(\sqrt x)^2$ e $\sqrt{x^2}$ sono diverse. La prima è la composizione «radice, poi quadrato». Il suo dominio è $[0, \infty)$, e lì coincide con $x$. La seconda è «quadrato, poi radice». Il suo dominio è $\mathbb{R}$ e, per la @prop:surd-sqrt-square, coincide con $|x|$. Per $x = -3$ la prima non è definita, mentre la seconda vale 3.
:::

## L'immagine

Per trovare l'immagine di $g \circ f$, prima troviamo le uscite di $f$. Poi vediamo quali valori assume $g$ su queste uscite.

::: proposition prop:fcomp-range (L'immagine di una funzione composta)
Sia $R$ l'immagine di $f$. L'immagine di $g \circ f$ è l'insieme di tutti i valori $g(u)$, dove $u$ sta in $R$ e nel dominio di $g$.
:::

::: proof
Sia $y$ nell'immagine di $g \circ f$. Allora $y = g(f(x))$ per qualche $x$ nel dominio di $g \circ f$. Poniamo $u = f(x)$. Allora $u$ sta in $R$, $u$ sta nel dominio di $g$ e $y = g(u)$.

Viceversa, sia $u$ in $R$ e nel dominio di $g$. Allora $u = f(x)$ per qualche $x$ nel dominio di $f$. Questo $x$ sta nel dominio di $g \circ f$, perché $f(x) = u$ sta nel dominio di $g$. Quindi $g(u) = (g \circ f)(x)$ sta nell'immagine di $g \circ f$.
:::

Quindi l'immagine di una funzione composta si trova in due passi. Prima si trovano le uscite $u$ della funzione interna. Poi si trovano i valori della funzione esterna soltanto su questi $u$.

::: example ex:fcomp-range-two (Due immagini)
(a) Trova l'immagine di $F(x) = \frac{1}{x^2 + 1}$.

La funzione interna $u = x^2 + 1$ ha immagine $[1, \infty)$, per la @prop:dom-quadratic-range. Per $u \ge 1$ si ha $0 < \frac1u \le 1$. Ogni $y$ con $0 < y \le 1$ è un valore: prendi $u = \frac1y$, allora $u \ge 1$ e $\frac1u = y$. Quindi l'immagine di $F$ è $(0, 1]$. La @fig:fcomp-range (a) mostra il grafico. Resta tra le rette $y = 0$ e $y = 1$, e raggiunge $y = 1$ solo in $x = 0$.

(b) Trova l'immagine di $G(x) = \sqrt{4 - x^2}$.

La funzione interna $u = 4 - x^2$ ha immagine $(-\infty, 4]$. La radice accetta solo ingressi $u \ge 0$, quindi i valori utili sono $0 \le u \le 4$. Su questi valori $\sqrt u$ assume tutti i valori da 0 a 2. Perciò l'immagine di $G$ è $[0, 2]$. Il grafico nella @fig:fcomp-range (b) è la semicirconferenza superiore di centro $(0, 0)$ e raggio 2: un punto $(x, y)$ con $y = \sqrt{4 - x^2}$ soddisfa $y \ge 0$ e $x^2 + y^2 = 4$.
:::

::: figure fig:fcomp-range {fig=s17-fcomp-range width=1}
(a) Il grafico di $y = \frac{1}{x^2 + 1}$, con immagine $(0, 1]$. (b) Il grafico di $y = \sqrt{4 - x^2}$, la semicirconferenza superiore, con immagine $[0, 2]$.
:::

::: pitfall pit:fcomp-range-vertex (Il vertice potrebbe essere fuori portata)
Trova l'immagine di $H(x) = x^4 + 2x^2$. Qui $H = g \circ f$ con $f(x) = x^2$ e $g(u) = u^2 + 2u = (u + 1)^2 - 1$. L'immagine di $g$ su tutto $\mathbb{R}$ è $[-1, \infty)$, ma questa non è l'immagine di $H$. La funzione interna fornisce solo $u \ge 0$, e il vertice $u = -1$ di $g$ non è tra questi. Per $u \ge 0$, $g(u) = u(u + 2) \ge 0$. Ogni $y \ge 0$ è un valore: il numero $u = \sqrt{1 + y} - 1$ è maggiore o uguale a 0, e $g(u) = (u + 1)^2 - 1 = y$. Quindi l'immagine di $H$ è $[0, \infty)$.
:::

::: check chk:fcomp-domain
1. Trova il dominio di $\sqrt{9 - x^2}$ e di $\frac{1}{x^2 - 9}$.
2. Sia $f(x) = \sqrt{x - 1}$ e $g(x) = x^2 + 1$. Trova $g \circ f$ con il suo dominio e disegna il grafico.
3. Trova l'immagine di $\sqrt{x^2 + 16}$ e di $x^4 - 2x^2$.
:::
