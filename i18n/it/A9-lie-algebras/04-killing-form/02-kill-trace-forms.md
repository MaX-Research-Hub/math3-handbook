---
title: Forme di traccia e invarianza
source: content/A9-lie-algebras/04-killing-form/02-kill-trace-forms.md
source_hash: "5886404f"
translator: agent
reviewed_by: ""
---

In questa sezione $k$ è un campo qualsiasi. Un modulo $V$ su un'algebra di Lie $L$ è dato da un omomorfismo $\rho \colon L \to \mathfrak{gl}(V)$, e scriviamo $x_V$ per l'applicazione $\rho(x)$.

## La forma di traccia di un modulo

::: definition def:kill-trace-form (Forma di traccia)
Sia $V$ un modulo su un'algebra di Lie $L$. La **forma di traccia** di $V$ è la forma bilineare (@def:form-bilinear) su $L$ data da
$$ \beta_V(x, y) = \operatorname{tr}(x_V y_V) . $$
:::

::: lean def:kill-trace-form
:::

È simmetrica, poiché $\operatorname{tr}(ab) = \operatorname{tr}(ba)$. Per un'algebra di matrici $L \subseteq \mathfrak{gl}_n$ e il modulo naturale $k^n$, essa è $\operatorname{tr}(xy)$.

::: definition def:kill-killing-form (Forma di Killing)
La **forma di Killing** di un'algebra di Lie $L$ è la forma di traccia del modulo aggiunto:
$$ \kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) \qquad (x, y \in L) . $$
Scriviamo $\kappa_L$ quando sono coinvolte più algebre di Lie.
:::

::: lean def:kill-killing-form
:::

## Invarianza

::: definition def:kill-invariant (Forma bilineare invariante)
Una forma bilineare $(\ ,\ )$ su un'algebra di Lie $L$ è una **forma bilineare invariante** quando
$$ ([x, y], z) = (x, [y, z]) \qquad \text{per ogni } x, y, z \in L . $$
:::

::: lean def:kill-invariant
:::

Scrivendo $[x, y] = -[y, x]$ nel primo membro, la condizione diventa
$$ (\operatorname{ad} y \, x, z) + (x, \operatorname{ad} y \, z) = 0 . $$ {#eq:kill-skew}
Quindi la forma è invariante esattamente quando ogni applicazione $\operatorname{ad} y$ è antisimmetrica rispetto ad essa. Su $\mathbb{R}^3$ con il prodotto vettoriale, il prodotto scalare è invariante: la condizione è $(u \times v) \cdot w = u \cdot (v \times w)$, ed entrambi i membri sono il determinante di $u$, $v$, $w$.

::: proposition prop:kill-invariant (Le forme di traccia sono invarianti)
Per ogni modulo $V$ su $L$, la forma di traccia $\beta_V$ è una forma bilineare simmetrica e invariante. In particolare la forma di Killing è invariante.
:::

::: proof
Siano $a = x_V$, $b = y_V$ e $c = z_V$. Poiché $\rho$ è un omomorfismo, $[x, y]_V = ab - ba$ e $[y, z]_V = bc - cb$. Quindi
$$ \beta_V([x, y], z) = \operatorname{tr}(abc) - \operatorname{tr}(bac), \qquad \beta_V(x, [y, z]) = \operatorname{tr}(abc) - \operatorname{tr}(acb) . $$
Spostiamo il fattore $b$ dall'inizio di $bac$ alla fine: $\operatorname{tr}(bac) = \operatorname{tr}(acb)$. Quindi i due membri sono uguali. La simmetria è stata dimostrata sopra.
:::

::: lean prop:kill-invariant
:::

L'invarianza permette di trovare valori di $\kappa$ senza tracce. Su $\mathfrak{sl}_2$ in caratteristica $0$, l'@eq:kill-skew con $y = h$ dà $4\kappa(e, e) = 0$. Inoltre $\kappa(h, h) = \kappa([e, f], h) = \kappa(e, [f, h]) = 2\kappa(e, f)$. L'@exr:kill-invariant trova ogni forma invariante su $\mathfrak{sl}_2$ in questo modo.

## Lo spazio ortogonale di un ideale

Sia $(\ ,\ )$ una forma bilineare simmetrica su $L$. Per un sottospazio $U$ di $L$ scriviamo
$$ U^{\perp} = \{x \in L : (x, u) = 0 \text{ per ogni } u \in U\} . $$
È un sottospazio, e $L^{\perp}$ è il radicale della forma. Per $\kappa$ scriviamo $\operatorname{rad} \kappa$ per $L^{\perp}$. Non va confuso con $\operatorname{Rad} L$, il più grande ideale risolubile.

::: proposition prop:kill-perp-ideal (Lo spazio ortogonale di un ideale)
Sia $(\ ,\ )$ una forma bilineare simmetrica e invariante su $L$, e sia $I$ un ideale di $L$. Allora $I^{\perp}$ è un ideale di $L$. In particolare il radicale della forma è un ideale.
:::

::: proof
Sia $x \in I^{\perp}$, $y \in L$ e $u \in I$. Allora $([x, y], u) = (x, [y, u]) = 0$, poiché $[y, u] \in I$. Quindi $[x, y] \in I^{\perp}$. Per $I = L$ si ottiene l'enunciato sul radicale.
:::

::: lean prop:kill-perp-ideal
:::

Un ideale può intersecare il proprio spazio ortogonale: per $\kappa$ su $\mathfrak{b}_2$, l'ideale $I = \operatorname{rad} \kappa$ ha $I^{\perp} = \mathfrak{b}_2$. La @fig:kill-perp mostra un ideale di $\mathfrak{gl}_2$ che non interseca il proprio spazio ortogonale.

::: figure fig:kill-perp {fig=a9-kill-perp width=0.5}
La forma invariante $\operatorname{tr}(xy)$ sulle matrici diagonali $\operatorname{diag}(a, b)$ in $\mathfrak{gl}_2$ su $\mathbb{R}$, rappresentata come il piano con coordinate $a$ e $b$. La retta $a = b$ è l'ideale $\mathbb{R}I$. La retta $a + b = 0$ è la parte diagonale di $(\mathbb{R}I)^{\perp} = \mathfrak{sl}_2$, e contiene $h$. I punti segnati sono $I$ e $h$.
:::

## Restrizione a un ideale

::: proposition prop:kill-ideal-restriction (La forma di Killing di un ideale)
Sia $I$ un ideale di $L$. Allora $\kappa_I(x, y) = \kappa_L(x, y)$ per ogni $x, y \in I$.
:::

::: proof
Scegliamo una base di $I$ ed estendiamola a una base di $L$. Per $x, y \in I$, l'applicazione $\varphi = \operatorname{ad}_L x \operatorname{ad}_L y$ manda $L$ in $I$, poiché $[x, L] \subseteq I$. Quindi la matrice di $\varphi$ ha righe nulle sotto le righe di $I$, e la sua traccia è la traccia della restrizione $\varphi|_I$. Tale restrizione è $\operatorname{ad}_I x \operatorname{ad}_I y$, la cui traccia è $\kappa_I(x, y)$.
:::

::: lean prop:kill-ideal-restriction
:::

::: pitfall
La proposizione non vale per una sottoalgebra che non è un ideale. In $\mathfrak{sl}_2$ sia $B$ il sottospazio generato da $h$ ed $e$. Su $B$ l'applicazione $\operatorname{ad} h$ ha autovalori $0$ e $2$, quindi $\kappa_B(h, h) = 4$. Ma $\kappa(h, h) = 8$ su $\mathfrak{sl}_2$, poiché $f$ aggiunge l'autovalore $-2$.
:::

::: check chk:kill-trace-forms
1. Sia $V$ un modulo di dimensione $1$ su $L$. Dimostra che $\beta_V$ si annulla quando uno dei suoi due argomenti appartiene a $[L, L]$.
2. Dimostra che il centro $Z(L)$ è contenuto in $\operatorname{rad} \kappa$.
3. Ogni sottospazio che contiene $[L, L]$ è un ideale? Usa questo fatto per trovare un ideale di $\mathfrak{b}_2$ di dimensione $2$ diverso da $\operatorname{rad} \kappa$.
:::
