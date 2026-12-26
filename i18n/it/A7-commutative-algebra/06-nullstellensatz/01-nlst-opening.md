---
title: Una curva senza punti
source: content/A7-commutative-algebra/06-nullstellensatz/01-nlst-opening.md
source_hash: "be3ebbbe"
translator: agent
reviewed_by: ""
---

Sia $k$ un campo e siano $f_1, \dots, f_m \in k[x_1, \dots, x_n]$. Uno zero comune di questi polinomi è un punto $a \in k^n$ tale che $f_1(a) = \dots = f_m(a) = 0$. Nella notazione della @def:noeth-variety, gli zeri comuni formano la varietà $V(J)$ dell'ideale $J = (f_1, \dots, f_m)$. Quando è vuoto?

## Certificati

Un primo motivo è puramente algebrico. Supponiamo che esistano polinomi $g_1, \dots, g_m$ tali che
$$ 1 = g_1 f_1 + g_2 f_2 + \dots + g_m f_m . $$ {#eq:nlst-certificate}
In uno zero comune $a$ il secondo membro varrebbe $0$, mentre il primo è $1$. Quindi non esiste nessuno zero comune. Chiamiamo l'@eq:nlst-certificate un certificato del fatto che il sistema non ha soluzioni. Esiste esattamente quando $J$ è tutto l'anello.

Per esempio, $f_1 = xy - 1$ e $f_2 = x$ non hanno zeri comuni, e
$$ 1 = (-1) \cdot (xy - 1) + y \cdot x . $$ {#eq:nlst-first-certificate}

Ogni sistema senza soluzioni ne ha uno? In altri termini, ogni ideale proprio $J$ soddisfa $V(J) \neq \emptyset$?

## Sui numeri reali la risposta è no

Sia $f = x^2 + y^2 + 1$ in $\mathbb{R}[x, y]$. Un multiplo non nullo di $f$ ha grado totale almeno $2$, quindi $1 \notin (f)$ e l'ideale è proprio. Ma $f(a, b) \geq 1$ per ogni $a$ e $b$ reali, quindi $V(f) = \emptyset$ (@fig:nlst-opening, a sinistra).

Su $\mathbb{C}$ ci sono molti zeri, poiché $y^2 = -1 - a^2$ ha una soluzione $y$ per ogni $a \in \mathbb{C}$.

Già con una variabile si vede che serve una condizione sul campo. Se $k$ non è algebricamente chiuso, esiste un $f \in k[x]$ non costante senza radici in $k$ (@def:aclo-closed). Allora $(f)$ è un ideale proprio di $k[x]$ senza zeri in $k$. Il Nullstellensatz afferma che questa sola condizione basta, con un numero qualsiasi di variabili.

## Punti e ideali massimali

Un punto $a$ di $V(J)$ determina un ideale che contiene $J$, l'ideale di tutti i polinomi che si annullano in $a$. È il nucleo dell'applicazione di valutazione $k[x_1, \dots, x_n] \to k$, $f \mapsto f(a)$, che è suriettiva. Quindi è un ideale massimale. Se $J$ è proprio, è contenuto in un ideale massimale $\mathfrak{m}$ (@prop:rquo-maximal-exists). Per trovare uno zero di $J$ basta sapere che $\mathfrak{m}$ proviene da un punto. Il quoziente $K = k[x_1, \dots, x_n]/\mathfrak{m}$ è un campo che contiene $k$ ed è generato come anello da $k$ e dalle immagini $a_1, \dots, a_n$ delle variabili. Il punto $(a_1, \dots, a_n) \in K^n$ è uno zero comune di $J$, ma con coordinate nel campo più grande $K$. Tutto dipende da quanto può essere grande $K$.

La prossima sezione dimostra che $K$ è un'estensione finita di $k$.

::: check chk:nlst-opening
1. Trova un certificato, su $\mathbb{Q}$, del fatto che $x^2 + y^2 - 1$ e $x^2 + y^2 - 4$ non hanno zeri comuni.
2. Dimostra che $x^2 + y^2 - 1$ e $x - 2$ non hanno zeri reali comuni. Esiste un certificato a coefficienti reali?
3. Trova un ideale proprio di $\mathbb{Q}[x]$ senza zeri in $\mathbb{Q}$, e uno di $\mathbb{F}_2[x]$ senza zeri in $\mathbb{F}_2$.
:::
