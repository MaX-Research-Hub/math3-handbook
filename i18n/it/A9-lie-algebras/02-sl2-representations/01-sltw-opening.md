---
title: Una scala di monomi
source: content/A9-lie-algebras/02-sl2-representations/01-sltw-opening.md
source_hash: "0936f408"
translator: agent
reviewed_by: ""
---

## Tre operatori sui polinomi

In questo capitolo $\mathfrak{sl}_2$ indica l'algebra di Lie $\mathfrak{sl}_2(\mathbb{C})$ con la base $e, h, f$ dell'@eq:lalg-efh e le parentesi dell'@eq:lalg-sl2-table, salvo quando una sezione indica un altro campo. Sui polinomi in $x$ e $y$ a coefficienti complessi poniamo
$$ e = x \frac{\partial}{\partial y}, \qquad h = x \frac{\partial}{\partial x} - y \frac{\partial}{\partial y}, \qquad f = y \frac{\partial}{\partial x} . $$ {#eq:sltw-operators}

Ciascuno di essi è una derivazione: soddisfa la regola del prodotto $D(pq) = D(p)q + pD(q)$. Il commutatore di due derivazioni è una derivazione, poiché i termini misti si cancellano in $D_1(D_2(pq)) - D_2(D_1(pq))$. Quindi i commutatori sono determinati dai loro valori su $x$ e $y$. Abbiamo
$$ e x = 0, \quad e y = x, \qquad h x = x, \quad h y = -y, \qquad f x = y, \quad f y = 0 . $$ {#eq:sltw-on-xy}
Allora $(ef - fe)x = ey = x$ e $(ef - fe)y = -fx = -y$, quindi $[e, f] = h$. Allo stesso modo $(he - eh)x = 0$ e $(he - eh)y = x + x = 2x$, quindi $[h, e] = 2e$. Infine, $(hf - fh)x = -y - y = -2y$ e $(hf - fh)y = 0$, quindi $[h, f] = -2f$. Queste sono le parentesi di $\mathfrak{sl}_2$, quindi i polinomi formano un [[lie-module|modulo]] di $\mathfrak{sl}_2$.

I tre operatori conservano il grado. Così per ogni $m \ge 0$ i polinomi omogenei di grado $m$, insieme al polinomio nullo, formano un modulo. Ha per base $x^m, x^{m-1}y, \dots, y^m$ e dimensione $m + 1$. Per $m = 1$ è il modulo naturale $\mathbb{C}^2$, con $x = \mathbf{e}_1$ e $y = \mathbf{e}_2$.

## Su e giù dalla scala

Su un monomio,
$$ \begin{aligned} h(x^{m-i}y^i) &= (m - 2i)\, x^{m-i}y^i, \\ e(x^{m-i}y^i) &= i\, x^{m-i+1}y^{i-1}, \\ f(x^{m-i}y^i) &= (m - i)\, x^{m-i-1}y^{i+1} . \end{aligned} $$ {#eq:sltw-on-monomials}
Quindi i monomi sono [[eigenvector|autovettori]] di $h$, con autovalori $m, m - 2, \dots, -m$. L'operatore $e$ compie un passo verso l'alto, verso $x^m$, e $f$ un passo verso il basso, verso $y^m$.

::: example ex:sltw-cubics (I polinomi di grado 3)
Per $m = 3$ la scala è $x^3$, $x^2y$, $xy^2$, $y^3$, con gli autovalori $3, 1, -1, -3$, come nella @fig:sltw-opening.

Questo modulo è irriducibile. Prendiamo un polinomio non nullo in un sottomodulo, per esempio $p = x^2y + 5xy^2$. Allora $e(p) = x^3 + 10x^2y$ e $e^2(p) = 10x^3$. Quindi $x^3$ appartiene al sottomodulo e applicando $f$ tre volte si ottengono $3x^2y$, $6xy^2$ e $6y^3$. Così il sottomodulo contiene tutta la base.
:::

Gli stessi passaggi funzionano per ogni $p \ne 0$ e per ogni grado, perché i coefficienti dell'@eq:sltw-on-monomials all'interno della scala non sono $0$.

Quindi $\mathfrak{sl}_2$ possiede un modulo irriducibile in ogni dimensione $m + 1 \ge 1$. Questi sono tutti i moduli irriducibili di dimensione finita su $\mathbb{C}$? La Sezione 2.3 risponde affermativamente. La dimostrazione trova, in un modulo arbitrario, il vettore che svolge il ruolo di $x^m$, e poi ricostruisce da esso la scala.

::: check chk:sltw-opening
1. Calcola $e$, $h$ ed $f$ di $x^4y$.
2. Quali polinomi di grado $3$ manda $e$ in $0$?
3. Il sottospazio generato da tutti i polinomi di grado al più $3$ è un modulo irriducibile?
:::
