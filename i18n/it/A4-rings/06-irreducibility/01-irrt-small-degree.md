---
title: Polinomi di piccolo grado
source: content/A4-rings/06-irreducibility/01-irrt-small-degree.md
source_hash: "e4b32e7d"
translator: agent
reviewed_by: ""
---

Un polinomio di grado 1 su un campo è sempre irriducibile. Per il grado 2 e 3 basta una sola domanda: il polinomio ha una radice? Questa sezione dimostra il criterio, lo applica su $\mathbb{Q}$ e su $\mathbb{F}_p$, e mostra dove si ferma.

## Radici e fattori di grado 1

::: theorem thm:irrt-degree-three (Grado 2 e 3)
Sia $F$ un campo e sia $f \in F[x]$ di grado 2 o 3. Allora $f$ è irriducibile su $F$ esattamente quando $f$ non ha radici in $F$.
:::

::: proof
Supponiamo che $f$ abbia una radice $c$ in $F$. Per il teorema del fattore (@prop:pring-factor-theorem), $f = (x - c)q$, e $q$ ha grado $\deg f - 1 \geq 1$. Quindi $f$ è prodotto di due polinomi di grado minore, e $f$ è riducibile.

Viceversa, supponiamo $f = gh$ con $1 \leq \deg g$ e $1 \leq \deg h$. La somma dei gradi è 2 o 3, quindi un fattore, diciamo $g$, ha grado 1. Allora $g = ax + b$ con $a \neq 0$, e $c = -b/a$ è una radice di $g$. Quindi $f(c) = g(c) h(c) = 0$, e $f$ ha una radice.
:::

::: lean thm:irrt-degree-three
:::

La dimostrazione usa solo il fatto che una scomposizione di un polinomio di grado al più 3 ha un fattore di grado 1. Per il grado 4 i fattori possono avere gradi 2 e 2, e una ricerca di radici non li vede.

Su $\mathbb{Q}$ troviamo le radici con il criterio delle radici razionali. Se $f = a_n x^n + \dots + a_0$ ha coefficienti interi e $r/s$ è una radice ridotta ai minimi termini, allora $r \mid a_0$ e $s \mid a_n$ (@cor:pring-rational-roots). Quindi solo un numero finito di frazioni richiede una verifica.

::: example ex:irrt-cubic-q (Un polinomio di terzo grado su Q)
Sia $f = x^3 - 3x - 1$. Una radice razionale $r/s$ soddisfa $r \mid -1$ e $s \mid 1$, quindi è $1$ oppure $-1$. Ma $f(1) = -3$ e $f(-1) = 1$. Quindi $f$ non ha radici razionali, e per il @thm:irrt-degree-three è irriducibile su $\mathbb{Q}$. Il suo contenuto è 1, quindi è anche irriducibile in $\mathbb{Z}[x]$ (@prop:pring-irreducible-over-fraction-field). Questo polinomio di terzo grado ha tre radici reali, tra cui $2\cos 20^\circ$, e la sua irriducibilità è il motivo per cui l'angolo di $60^\circ$ non può essere diviso in tre parti uguali con riga e compasso.
:::

I due anelli $\mathbb{Q}[x]$ e $\mathbb{Z}[x]$ possono dare risposte diverse per via delle costanti. Il polinomio $2x^2 + 4$ non ha radici razionali, quindi è irriducibile su $\mathbb{Q}$. In $\mathbb{Z}[x]$ è $2 \cdot (x^2 + 2)$, e $2$ non è un elemento invertibile di $\mathbb{Z}[x]$, quindi lì è riducibile. Per un polinomio primitivo i due anelli coincidono, per il lemma di Gauss. In questo capitolo la questione principale è «irriducibile su $\mathbb{Q}$», e un polinomio in $\mathbb{Z}[x]$ viene prima diviso per il suo contenuto.

## Grado piccolo su un campo finito

Su $\mathbb{F}_p$ ci sono solo $p$ candidati per una radice, e possiamo provarli tutti. Questo è il primo criterio finito del capitolo.

::: example ex:irrt-cubics-f5 (Tre polinomi di terzo grado su $\mathbb{F}_5$)
Prendi $p = 5$ e i tre polinomi di terzo grado
$$ f_1 = x^3 + x + 1 , \qquad f_2 = x^3 + 2x + 1 , \qquad f_3 = x^3 + x + 2 . $$
I loro valori in $0, 1, 2, 3, 4$ sono, modulo 5,
$$ f_1 : 1, 3, 1, 1, 4 ; \qquad f_2 : 1, 4, 3, 4, 3 ; \qquad f_3 : 2, 4, 2, 2, 0 . $$
Quindi $f_1$ e $f_2$ non hanno radici, e sono irriducibili su $\mathbb{F}_5$. Il polinomio di terzo grado $f_3$ ha la radice $4 = -1$, e la divisione per $x + 1$ dà $f_3 = (x + 1)(x^2 - x + 2)$. Il polinomio di secondo grado $x^2 - x + 2$ assume i valori $2, 2, 4, 3, 4$, quindi non ha radici ed è irriducibile (@fig:irrt-roots-cubic).
:::

::: figure fig:irrt-roots-cubic {fig=a4-irrt-roots-cubic width=0.95}
I valori di tre polinomi di terzo grado su $\mathbb{F}_5$ nei cinque punti di $\mathbb{F}_5$, disegnati come colonne sopra $0, 1, 2, 3, 4$. A sinistra: $x^3 + x + 1$. Al centro: $x^3 + 2x + 1$. A destra: $x^3 + x + 2$. Solo il polinomio di terzo grado di destra assume il valore $0$, in $x = 4$, quindi è l'unico dei tre con un fattore di grado 1.
:::

Per il grado 4 e 5 la stessa idea funziona con un passo in più. Una scomposizione di un polinomio di grado 4 o 5 ha un fattore di grado 1 oppure un fattore di grado 2. Quindi $f$ è irriducibile quando non ha radici né fattori irriducibili di grado 2. Su $\mathbb{F}_2$ c'è un solo polinomio di secondo grado irriducibile, $x^2 + x + 1$, poiché $x^2$, $x^2 + 1 = (x + 1)^2$ e $x^2 + x = x(x + 1)$ hanno radici.

::: example ex:irrt-quintic-f2 (Un polinomio di quinto grado su $\mathbb{F}_2$)
Sia $f = x^5 + x^2 + 1$ su $\mathbb{F}_2$. Allora $f(0) = 1$ e $f(1) = 1$, quindi $f$ non ha radici. Per dividere per $q = x^2 + x + 1$, osserva che $x^3 - 1 = (x - 1)q$, quindi $x^3 \equiv 1$ modulo $q$. Allora $x^5 = x^2 \cdot x^3 \equiv x^2$, e
$$ f \equiv x^2 + x^2 + 1 = 1 \pmod q . $$
Quindi $q$ non divide $f$, e $f$ è irriducibile su $\mathbb{F}_2$.
:::

## Dove il criterio si ferma

::: pitfall pit:irrt-degree-four (Nessuna radice non significa irriducibile)
Un polinomio di grado 4 o superiore può non avere radici e scomporsi comunque. Su $\mathbb{Q}$,
$$ x^4 + 4 = (x^2 + 2x + 2)(x^2 - 2x + 2) , $$
e nessuno dei due polinomi di secondo grado ha una radice reale, poiché i loro discriminanti sono $-4$. Su $\mathbb{F}_2$, il polinomio $x^4 + x^2 + 1$ non ha radici, ma è $(x^2 + x + 1)^2$. Il criterio del @thm:irrt-degree-three vale solo per il grado 2 e 3.
:::

L'identità per $x^4 + 4$ è dovuta a Sophie Germain. Deriva da $x^4 + 4 = (x^2 + 2)^2 - (2x)^2$, una differenza di due quadrati. Allo stesso modo $x^4 + 4a^4$ si scompone per ogni $a$.

Per gradi maggiori una ricerca completa dei fattori su $\mathbb{Z}$ è possibile in linea di principio. La @sec:irrt-factoring limita i coefficienti di un fattore, e quindi resta solo un numero finito di candidati. Ma il numero di candidati cresce in fretta, e i criteri delle due sezioni successive sono molto più rapidi quando si possono applicare.

::: check chk:irrt-small-degree
1. $x^3 + 2x + 3$ è irriducibile su $\mathbb{Q}$? Su $\mathbb{F}_5$?
2. Trova i polinomi di secondo grado irriducibili monici su $\mathbb{F}_3$.
3. Dimostra che $x^4 + 2$ non ha radici razionali. Perché questo non dimostra che è irriducibile?
4. Scomponi $x^3 + 1$ su $\mathbb{F}_2$ e su $\mathbb{F}_3$.
:::
