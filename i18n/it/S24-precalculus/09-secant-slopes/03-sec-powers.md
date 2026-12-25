---
title: "Pendenze di potenze e radici"
source: content/S24-precalculus/09-secant-slopes/03-sec-powers.md
source_hash: "810d9bd0"
translator: agent
reviewed_by: ""
---

Quanto è ripido il grafico di $y = x^3$ nel punto $(2, 8)$? La pendenza della retta secante per il passo $h \ne 0$ è
$$ \frac{(2 + h)^3 - 8}{h} = \frac{12h + 6h^2 + h^3}{h} = 12 + 6h + h^2. $$
Per $h = 0.1$ vale $12.61$, per $h = -0.1$ vale $11.41$, e per $h = \pm 0.01$ vale $12.0601$ e $11.9401$. Se $h_n \to 0$, allora $6h_n \to 0$ e $h_n^2 \to 0$ per il @thm:sql-rules, quindi le pendenze tendono a 12. La pendenza è 12. Gli stessi passi valgono per ogni potenza, con il teorema del binomio di S21 al posto dello sviluppo di $(2 + h)^3$.

## Potenze intere

::: theorem thm:sec-power (La pendenza di una potenza)
Sia $n \ge 1$ un numero intero. Il grafico di $y = x^n$ ha pendenza $n a^{n-1}$ nel punto $(a, a^n)$.
:::

::: proof
Per $n = 1$ ogni retta secante di $y = x$ è la retta stessa, con pendenza $1 = 1 \cdot a^0$. Sia $n \ge 2$. Per il [[binomial-theorem-school|teorema del binomio]],
$$ (a + h)^n = a^n + n a^{n-1} h + \binom{n}{2} a^{n-2} h^2 + \dots + h^n. $$
Sottraiamo $a^n$ e dividiamo per $h \ne 0$:
$$ \frac{(a + h)^n - a^n}{h} = n a^{n-1} + h \left( \binom{n}{2} a^{n-2} + \binom{n}{3} a^{n-3} h + \dots + h^{n-2} \right). $$
Sia $h_k \ne 0$ e $h_k \to 0$ per $k \to \infty$. Ogni potenza $h_k^j$ con $j \ge 1$ tende a 0 per la regola del prodotto, quindi la parentesi tende a $\binom{n}{2} a^{n-2}$ per le regole sulle somme. Allora il prodotto di $h_k$ per la parentesi tende a $0 \cdot \binom{n}{2} a^{n-2} = 0$, e le pendenze delle secanti tendono a $n a^{n-1}$.
:::

La dimostrazione mostra qualcosa di più del limite. La pendenza della secante è il numero $n a^{n-1}$ più un termine con fattore $h$, ed è questo il termine che sparisce quando il passo tende a 0. La @fig:sec-powers mostra le tangenti in $(1, 1)$, dove la pendenza di $x^n$ è $n$.

::: figure fig:sec-powers {fig=s24-sec-powers width=0.95}
(a) I grafici di $y = x^2$, $y = x^3$ e $y = x^4$ passano tutti per $(1, 1)$. Le loro tangenti in quel punto, tratteggiate, hanno pendenze 2, 3 e 4. (b) I grafici di $y = \sqrt x$ e di $y = \frac1x$ passano anch'essi per $(1, 1)$, con tangenti di pendenza $\frac12$ e $-1$.
:::

::: pitfall pit:sec-binomial (La potenza di una somma)
$(a + h)^n$ non è $a^n + h^n$. Con questo errore la pendenza della secante di $x^n$ sarebbe $\frac{h^n}{h} = h^{n-1}$, che tende a 0 per $n \ge 2$, e ogni potenza sarebbe piatta ovunque. Sono i termini intermedi dello sviluppo a dare la pendenza.
:::

## Somme e multipli

Un polinomio è una somma di multipli di potenze, quindi serve un'altra regola.

::: proposition prop:sec-sum-rule (Pendenze di somme e multipli)
Supponiamo che i grafici di $f$ e $g$ abbiano pendenze $p$ e $q$ in $x = a$, e sia $c$ un numero. Allora il grafico di $f + g$ ha pendenza $p + q$ in $a$, e il grafico di $cf$ ha pendenza $cp$. Una funzione costante ha pendenza 0 ovunque.
:::

::: proof
Per $h \ne 0$, la pendenza della secante di $f + g$ è
$$ \frac{f(a + h) + g(a + h) - f(a) - g(a)}{h} = \frac{f(a + h) - f(a)}{h} + \frac{g(a + h) - g(a)}{h}, $$
cioè la somma delle pendenze delle secanti di $f$ e $g$. Per una successione $h_n \to 0$ di passi non nulli, le due parti tendono a $p$ e $q$, e la regola della somma del @thm:sql-rules dà $p + q$. Per $cf$ la pendenza della secante è $c$ volte la pendenza della secante di $f$, e la regola del multiplo dà $cp$. Per una funzione costante ogni secante è orizzontale, con pendenza 0.
:::

::: example ex:sec-cubic (Una tangente a una cubica)
Sia $f(x) = x^3 - 3x$. Per il @thm:sec-power e la @prop:sec-sum-rule il suo grafico ha pendenza $3a^2 - 3$ in $x = a$. Nel punto $(2, 2)$ la pendenza è $3 \cdot 4 - 3 = 9$, e la tangente è $y = 2 + 9(x - 2)$, cioè $y = 9x - 16$. In $x = 1$ e $x = -1$ la pendenza è 0, e le tangenti in quei punti sono orizzontali.
:::

## Il reciproco e la radice quadrata

Per $\frac1x$ e $\sqrt x$ non c'è un teorema del binomio in S21, ma la pendenza della secante si semplifica in un altro modo.

::: proposition prop:sec-reciprocal (La pendenza di 1 su x)
Sia $a \ne 0$. Il grafico di $y = \frac1x$ ha pendenza $-\frac{1}{a^2}$ nel punto $\left(a, \frac1a\right)$.
:::

::: proof
Prendiamo un intervallo aperto attorno ad $a$ che non contenga 0. Per un passo $h \ne 0$ con $a + h$ in questo intervallo, portiamo le frazioni a denominatore comune:
$$ \frac{1}{h}\left(\frac{1}{a + h} - \frac{1}{a}\right) = \frac{1}{h} \cdot \frac{a - (a + h)}{a(a + h)} = -\frac{1}{a(a + h)}. $$
Se $h_n \to 0$, allora $a(a + h_n) \to a^2 \ne 0$, e la regola del quoziente del @thm:sql-rules dà $-\frac{1}{a(a + h_n)} \to -\frac{1}{a^2}$.
:::

::: proposition prop:sec-root (La pendenza della radice quadrata)
Sia $a > 0$. Il grafico di $y = \sqrt x$ ha pendenza $\frac{1}{2\sqrt a}$ nel punto $(a, \sqrt a)$.
:::

::: proof
Per un passo $h \ne 0$ con $a + h > 0$, moltiplichiamo numeratore e denominatore della pendenza della secante per il coniugato $\sqrt{a + h} + \sqrt a$. La [[difference-of-squares|differenza di due quadrati]] dà
$$ \frac{\sqrt{a + h} - \sqrt a}{h} = \frac{(a + h) - a}{h\left(\sqrt{a + h} + \sqrt a\right)} = \frac{1}{\sqrt{a + h} + \sqrt a}. $$
Se $h_n \to 0$, allora $a + h_n \to a$, e $\sqrt{a + h_n} \to \sqrt a$ per la @prop:sql-inside. Il denominatore tende a $2\sqrt a > 0$, e la regola del quoziente dà la pendenza $\frac{1}{2\sqrt a}$.
:::

I due risultati sono coerenti con la regola del @thm:sec-power. Con $n = -1$ la regola $n a^{n-1}$ dà $-a^{-2} = -\frac{1}{a^2}$, e con $n = \frac12$ dà $\frac12 a^{-1/2} = \frac{1}{2\sqrt a}$. N1 dimostra la regola per ogni esponente reale.

In $a = 0$ la radice quadrata non ha pendenza. Le sue pendenze della secante sono $\frac{\sqrt h}{h} = \frac{1}{\sqrt h}$ per $h > 0$, e crescono senza limite al diminuire di $h$: il grafico parte dall'origine dritto verso l'alto, lungo l'asse $y$. La tangente in quel punto è verticale, e una retta verticale non ha pendenza.

::: check chk:sec-powers
1. Trova la pendenza di $y = x^5$ in $(-1, -1)$ e in $(2, 32)$.
2. Trova la retta tangente a $y = x^3 - 2x^2 + 4$ nel punto con $x = 2$.
3. Trova la pendenza di $y = \frac1x$ in $\left(2, \frac12\right)$ e di $y = \sqrt x$ in $(9, 3)$.
4. Dove il grafico di $y = x^3 - 12x$ ha una tangente orizzontale?
:::
