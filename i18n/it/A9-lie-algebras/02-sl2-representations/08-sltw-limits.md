---
title: Dove la teoria si ferma
source: content/A9-lie-algebras/02-sl2-representations/08-sltw-limits.md
source_hash: "a09ba97a"
translator: agent
reviewed_by: ""
---

Le dimostrazioni usavano tre fatti: $\dim V$ è finita, $h$ ha un autovettore, e nessun intero $k \ge 1$ è $0$ nel campo.

## Caratteristica 3

Sia $K$ un campo di caratteristica $3$. Gli operatori dell'@eq:sltw-operators hanno senso su $K$ e fanno dei polinomi di grado $3$ un modulo su $\mathfrak{sl}_2(K)$. Le formule dell'@eq:sltw-on-monomials valgono, con gli interi letti in $K$. Due dei coefficienti sulla scala sono ora $0$:
$$ f(x^3) = 3x^2y = 0, \qquad e(y^3) = 3xy^2 = 0 . $$
Inoltre $e(x^3) = 0$, $f(y^3) = 0$, e $h(x^3) = 3x^3 = 0$, $h(y^3) = -3y^3 = 0$. Quindi tutti e tre annullano il sottospazio $T =  \langle x^3, y^3 \rangle$, e $T$ è un sottomodulo di dimensione $2$ (@fig:sltw-char-three). Il modulo dei polinomi cubici non è irriducibile.

::: figure fig:sltw-char-three {fig=a9-sltw-char-three width=0.95}
I polinomi di grado $3$ su un campo di caratteristica $3$. I coefficienti che erano $3$ sono $0$, quindi nessuna freccia esce da $x^3$ o $y^3$. I monomi in ombra generano il sottomodulo $T$.
:::

Le frecce verso $T$ restano: $e(x^2y) = x^3$ e $f(xy^2) = y^3$. Nel quoziente per $T$ le classi di $x^2y$ e $xy^2$ hanno gli autovalori di $h$ rispettivamente $1$ e $-1$, con $f(x^2y) = 2xy^2$ e $e(xy^2) = 2x^2y$. Questi coefficienti non sono $0$ in $K$. Il quoziente è il modulo naturale $K^2$: basta mandare $x^2y$ in $\mathbf{e}_1$ e $xy^2$ in $2\mathbf{e}_2$, e usare $2 \cdot 2 = 1$ in $K$. Quindi i polinomi cubici hanno una catena con quozienti $T$ e $K^2$. L'@exr:sltw-char-three mostra che $T$ non ha un complemento, quindi il modulo non è semisemplice.

Due dimostrazioni si fermano qui. Nella dimostrazione della @prop:sltw-primitive-exists i numeri $\lambda, \lambda + 2, \lambda + 4, \lambda + 6 = \lambda$ si ripetono. Nella dimostrazione del @thm:sltw-classification il vettore $v_i = f^iv_0/i!$ non ha senso per $i \ge 3$. La funzione Go `Generated` trova il sottomodulo generato da un polinomio su $\mathbb{F}_p$. Su $\mathbb{F}_3$, $x^3$ genera un sottomodulo di dimensione $1$ e $x^2y$ uno di dimensione $4$, mentre su $\mathbb{F}_5$ il polinomio $x^3$ genera tutte le $4$ dimensioni.

## Dimensione infinita

Torniamo su $\mathbb{C}$, le formule dell'@eq:sltw-action hanno senso per ogni $\lambda \in \mathbb{C}$, e i vettori non devono fermarsi.

::: proposition prop:sltw-infinite (Moduli irriducibili di dimensione infinita) {lean="none: a construction of modules of infinite dimension in an explicit basis; Mathlib has no such modules"}
Sia $\lambda \in \mathbb{C}$ e sia $M$ lo spazio vettoriale complesso con base $v_0, v_1, v_2, \dots$. Poniamo $v_{-1} = 0$ e facciamo agire $e$, $h$, $f$ tramite l'@eq:sltw-action. Allora $M$ è un modulo su $\mathfrak{sl}_2$. Se $\lambda$ non è un intero $\ge 0$, allora $M$ è irriducibile.
:::

::: proof
Verifichiamo le parentesi sui $v_i$. Intanto,
$$ (ef - fe)v_i = (i + 1)(\lambda - i)v_i - i(\lambda - i + 1)v_i = (\lambda - 2i)v_i = hv_i . $$
Questo vale anche per $i = 0$, poiché il secondo termine è allora $0$. Il vettore $ev_i$ è un multiplo di $v_{i-1}$, il cui autovalore per $h$ è maggiore di $2$, quindi $(he - eh)v_i = 2ev_i$. Allo stesso modo $(hf - fh)v_i = -2fv_i$. Quindi $M$ è un modulo.

Sia $\lambda$ non un intero $\ge 0$ e sia $W \ne 0$ un sottomodulo. Prendiamo $w = a_0v_0 + \dots + a_Nv_N \in W$ con $a_N \ne 0$. Come nell'@eq:sltw-climb, $e^Nw = a_N\lambda(\lambda - 1) \cdots (\lambda - N + 1)v_0$. Nessun fattore è $0$, quindi $v_0 \in W$. Allora $f^iv_0 = i!\, v_i \in W$ per ogni $i$, e $W = M$.
:::

Se $\lambda = m$ è un intero $\ge 0$, la catena si spezza. Poiché $ev_{m+1} = (m - m)v_m = 0$, i vettori $v_{m+1}, v_{m+2}, \dots$ generano un sottomodulo, e il quoziente per esso è $V(m)$. L'@exr:sltw-verma mostra che questo sottomodulo non ha un complemento, quindi anche la @prop:sltw-complete-reducibility non vale in dimensione infinita. Il Capitolo 11 chiama $M$ un modulo di Verma.

## Altri campi di caratteristica 0

Sia $K$ un campo di caratteristica $0$, per esempio $\mathbb{Q}$ o $\mathbb{R}$, e sia $V \ne 0$ un modulo di dimensione finita su $\mathfrak{sl}_2(K)$. Estendiamo gli scalari a un campo algebricamente chiuso $\overline{K}$ che contiene $K$. Tutte le dimostrazioni di questo capitolo valgono per $\overline{K}$ al posto di $\mathbb{C}$. Quindi il polinomio caratteristico di $h$ ha solo radici intere. Queste radici stanno in $K$, quindi $h$ ha un autovettore in $V$ stesso, e le dimostrazioni funzionano su $K$, con l'@exr:sltw-c-scalar al posto del lemma di Schur. Quindi $\mathfrak{sl}_2(\mathbb{R})$ ha gli stessi moduli irriducibili $V(m)$, con coefficienti reali.

Questo ragionamento usava gli elementi $e$, $h$, $f$ nell'algebra su $K$. Un'algebra di Lie reale può non averli anche se diventa $\mathfrak{sl}_2$ su $\mathbb{C}$. Per la @prop:lalg-so4, $\mathfrak{so}_3(\mathbb{C}) \cong \mathfrak{sl}_2(\mathbb{C})$. Nell'algebra reale $\mathfrak{so}_3(\mathbb{R})$, per la @prop:lalg-so3-cross, $\operatorname{ad} u$ con $u = \hat{\mathbf{u}}$ è l'applicazione $w \mapsto \mathbf{u} \times w$ di $\mathbb{R}^3$. Se $\mathbf{u} \times w = \mu w$ con $\mu$ reale e $w \ne 0$, allora
$$ \mu\, (w \cdot w) = (\mathbf{u} \times w) \cdot w = 0 , $$
quindi $\mu = 0$. Nessun $\operatorname{ad} u$ ha un autovalore reale diverso da $0$. In una terna sl2 $(x, t, y)$, definita su $\mathbb{R}$ con le stesse regole dell'@eq:sltw-triple, l'applicazione $\operatorname{ad} t$ ha l'autovalore $2$. Quindi $\mathfrak{so}_3(\mathbb{R})$ non contiene una terna sl2, e non esiste una scala di autovettori reali. Il modulo aggiunto $\mathbb{R}^3$ è irriducibile: un sottomodulo con $w \ne 0$ contiene $w$ e tutti i $\mathbf{u} \times w$, che riempiono il piano $w^\perp$, quindi è $\mathbb{R}^3$. Diventa $V(2)$ solo su $\mathbb{C}$.

::: check chk:sltw-limits
1. In caratteristica $5$, quali coefficienti sulla scala dei polinomi di grado $5$ sono $0$?
2. Il modulo $M$ della @prop:sltw-infinite è irriducibile per $\lambda = -2$? Quale scalare è $c$ su di esso?
3. Trova un vettore primitivo nel modulo $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}^3$ di $\mathfrak{so}_3(\mathbb{C})$, con $e' = L_1 + iL_2$ e $h' = 2iL_3$ come nella @prop:lalg-so4.
:::
