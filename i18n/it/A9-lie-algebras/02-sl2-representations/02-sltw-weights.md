---
title: Pesi e vettori primitivi
source: content/A9-lie-algebras/02-sl2-representations/02-sltw-weights.md
source_hash: "cf85c105"
translator: agent
reviewed_by: ""
---

## Autovalori di h

Sia $V$ un modulo su $\mathfrak{sl}_2$. Come nel Capitolo 1, scriviamo $xv$ per l'azione di $x \in \mathfrak{sl}_2$ su $v \in V$. Una parola come $ef$ significa allora l'operatore composto $v \mapsto e(fv)$, e $f^k$ significa $f$ applicato $k$ volte.

::: definition def:sltw-weight (Pesi di un modulo su $\mathfrak{sl}_2$)
Sia $V$ un modulo su $\mathfrak{sl}_2$ e sia $\lambda \in \mathbb{C}$. Poniamo
$$ V_\lambda = \{ v \in V : hv = \lambda v \} . $$
Se $V_\lambda \ne 0$, allora $\lambda$ è un [peso]{.idx} di $V$, e $V_\lambda$ è il suo spazio di peso.
:::

::: lean def:sltw-weight
:::

Quindi un peso è un [[eigenvalue|autovalore]] di $h$, e uno spazio di peso è un autospazio. Usiamo la parola peso perché il Capitolo 6 sostituisce $h$ con un'intera sottoalgebra di elementi che commutano, e lì un peso è una funzione lineare su di essa.

::: proposition prop:sltw-raise-lower (Salita e discesa)
Sia $V$ un modulo su $\mathfrak{sl}_2$ e $\lambda \in \mathbb{C}$. Allora $eV_\lambda \subseteq V_{\lambda + 2}$ e $fV_\lambda \subseteq V_{\lambda - 2}$.
:::

::: proof
Sia $hv = \lambda v$. Per la regola del modulo $h(ev) - e(hv) = [h, e]v = 2ev$, si ha $h(ev) = \lambda ev + 2ev = (\lambda + 2)ev$. Allo stesso modo $h(fv) = f(hv) + [h, f]v = (\lambda - 2)fv$.
:::

::: lean prop:sltw-raise-lower
:::

Si usano solo le parentesi di Lie, quindi la proposizione vale per moduli di qualsiasi dimensione, su qualsiasi campo. Il vettore $ev$ può essere $0$. La proposizione non afferma che $\lambda + 2$ sia un peso.

## Vettori annullati da e

::: definition def:sltw-primitive (Vettore primitivo)
Un **vettore primitivo** di peso $\lambda$ in un modulo $V$ su $\mathfrak{sl}_2$ è un vettore non nullo $v \in V$ tale che $hv = \lambda v$ e $ev = 0$.
:::

::: lean def:sltw-primitive
:::

Nel modulo dei polinomi di grado $m$, il monomio $x^m$ è un vettore primitivo di peso $m$. Molti testi lo chiamano vettore di peso massimo o vettore massimale.

::: proposition prop:sltw-primitive-exists (Esistenza di vettori primitivi)
Ogni modulo non nullo $V$ di dimensione finita su $\mathfrak{sl}_2(\mathbb{C})$ contiene un vettore primitivo.
:::

::: proof
Poiché $\mathbb{C}$ è algebricamente chiuso, $h$ ha un autovettore $v$, con $hv = \lambda v$. Per la @prop:sltw-raise-lower i vettori $v, ev, e^2v, \dots$ appartengono a $V_\lambda, V_{\lambda+2}, V_{\lambda+4}, \dots$. I numeri $\lambda + 2j$ sono tutti diversi tra loro. Gli autovettori relativi ad autovalori diversi sono linearmente indipendenti, quindi al più $\dim V$ dei vettori $e^jv$ sono non nulli. Sia $j$ l'indice più grande tale che $e^jv \ne 0$. Allora $e^jv$ è un vettore primitivo di peso $\lambda + 2j$.
:::

::: lean prop:sltw-primitive-exists
:::

::: example ex:sltw-primitive-adjoint (Vettori primitivi in due moduli)
Nel [[adjoint-representation|modulo aggiunto]] di $\mathfrak{sl}_2$ i pesi sono $2, 0, -2$, con vettori di peso $e, h, f$. Poiché $[e, e] = 0$, $[e, h] = -2e$ e $[e, f] = h$, il nucleo di $\operatorname{ad} e$ è $\mathbb{C}e$. Quindi $e$ è l'unico vettore primitivo a meno di uno scalare, e il suo peso è $2$.

In $\mathbb{C}^2 \otimes \mathbb{C}^2$ indichiamo con $x, y$ la base di ogni fattore, come nell'@eq:sltw-on-xy. L'azione $e(v \otimes w) = ev \otimes w + v \otimes ew$ dà $e(x \otimes x) = 0$ e $e(x \otimes y - y \otimes x) = x \otimes x - x \otimes x = 0$. Quindi $x \otimes x$ è primitivo di peso $2$, e $x \otimes y - y \otimes x$ è primitivo di peso $1 - 1 = 0$.
:::

## Far passare e attraverso f

::: lemma lem:sltw-commutation (Regole di commutazione)
Nell'algebra degli operatori lineari su un modulo $V$ su $\mathfrak{sl}_2$, per ogni intero $k \ge 1$,
$$ [h, f^k] = -2k f^k, \qquad [e, f^k] = k f^{k-1}(h - k + 1) . $$ {#eq:sltw-commutation}
:::

::: proof
Entrambe le regole usano l'identità $[a, bc] = [a, b]c + b[a, c]$ per operatori, e induzione su $k$. Per $k = 1$ sono $[h, f] = -2f$ e $[e, f] = h$.

Supponiamo che valgano per $k$. Per la prima, $[h, f^{k+1}] = [h, f^k]f + f^k[h, f] = -2kf^{k+1} - 2f^{k+1} = -2(k+1)f^{k+1}$. Per la seconda,
$$ [e, f^{k+1}] = [e, f^k]f + f^k[e, f] = kf^{k-1}(h - k + 1)f + f^kh . $$
Poiché $hf = fh - 2f = f(h - 2)$, il primo termine è $kf^k(h - 2 - k + 1) = kf^k(h - k - 1)$. La somma è $f^k(kh - k(k + 1) + h) = (k + 1)f^k(h - k)$, che è la regola per $k + 1$.
:::

::: lean lem:sltw-commutation
:::

La dimostrazione non usa divisioni, quindi il lemma vale su ogni campo. Su un vettore primitivo $v$ di peso $\lambda$ il termine $f^kev$ è $0$, e la seconda regola diventa
$$ e f^k v = k(\lambda - k + 1) f^{k-1} v . $$ {#eq:sltw-ef-primitive}
Su $\mathbb{C}$ il coefficiente $k(\lambda - k + 1)$ è $0$ per un certo $k \ge 1$ solo se $\lambda = k - 1$, un intero maggiore o uguale a $0$.

Come verifica, prendiamo $v = x^3$ e $k = 2$. Allora $f^2v = 6xy^2$ e $e(6xy^2) = 12x^2y$. La formula dà $2(3 - 1)f(x^3) = 4 \cdot 3x^2y = 12x^2y$.

::: check chk:sltw-weights
1. Sia $v$ un vettore di peso $5$. Quali sono i pesi di $f^3v$ ed $e^2fv$, se questi vettori non sono $0$?
2. $x^2y$ è un vettore primitivo? E $x^3 + x^2$?
3. Calcola $ef^4v$ per un vettore primitivo $v$ di peso $3$.
:::
