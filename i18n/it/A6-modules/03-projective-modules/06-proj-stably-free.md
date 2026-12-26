---
title: Moduli stabilmente liberi
source: content/A6-modules/03-projective-modules/06-proj-stably-free.md
source_hash: "b8573e00"
translator: agent
reviewed_by: ""
---

## Liberi dopo l'aggiunta di un modulo libero

::: definition def:proj-stably-free (Modulo stabilmente libero)
Un $R$-modulo sinistro $P$ è un **modulo stabilmente libero** quando $P \oplus R^m \cong R^n$ per opportuni $m$ e $n$.
:::

::: lean def:proj-stably-free
:::

Un modulo libero di rango finito è stabilmente libero, con $m = 0$, e un modulo stabilmente libero è proiettivo, in quanto addendo diretto di $R^n$. L'ideale $I$ della @sec:proj-ideal è proiettivo e non stabilmente libero. Per il punto 3 del @thm:proj-steinitz, applicato a $I \oplus R^m = R^{(m + 1) - 1} \oplus I$ e $R^n = R^{n - 1} \oplus R$, un isomorfismo $I \oplus R^m \cong R^n$ richiederebbe $n = m + 1$ e $I = \lambda R$, ma $I$ non è principale. Quindi le tre classi sono diverse:
$$ \text{liberi di rango finito} \subsetneq \text{stabilmente liberi} \subsetneq \text{proiettivi finitamente generati} , $$
e questa sezione dimostra che la prima inclusione è stretta.

Su un anello commutativo $R$, una riga $a = (a_1, \dots, a_n)$ è unimodulare quando $a_1b_1 + \cdots + a_nb_n = 1$ per opportuni $b_1, \dots, b_n \in R$. Allora l'applicazione $a: R^n \to R$, $v \mapsto a_1v_1 + \cdots + a_nv_n$, è suriettiva, e $r \mapsto rb$, con $b$ la colonna dei $b_i$, è una sezione di essa, poiché $a(rb) = r$. Per il lemma di spezzamento,
$$ \ker a \oplus R \cong R^n . $$ {#eq:proj-unimodular}
Quindi il nucleo di una riga unimodulare è stabilmente libero. Per $n = 2$ è libero, con base $(-a_2, a_1)$ (@exr:proj-length-two). Per $n = 3$ può non esserlo.

## I vettori tangenti alla sfera

Sia $R = \mathbb{R}[x, y, z]/(x^2 + y^2 + z^2 - 1)$. Ogni elemento di $R$ è una funzione polinomiale sulla sfera $S^2 = \{p \in \mathbb{R}^3 : |p| = 1\}$, poiché il polinomio $x^2 + y^2 + z^2 - 1$ è $0$ su $S^2$. La riga $w = (x, y, z)$ è unimodulare, con $b = w$, poiché $x^2 + y^2 + z^2 = 1$ in $R$. Sia $K$ il nucleo di $w: R^3 \to R$. Un elemento $u = (u_1, u_2, u_3)$ di $K$ soddisfa $xu_1 + yu_2 + zu_3 = 0$, quindi in ogni punto $p$ della sfera il vettore $u(p)$ è ortogonale a $p$. Quindi $K$ è un modulo di campi vettoriali tangenti alla sfera, con coordinate polinomiali.

::: proposition prop:proj-sphere (Il modulo tangente della sfera) {lean="none: the proof needs the hairy ball theorem, which Mathlib does not have"}
Siano $R$, $w$ e $K$ come sopra. Allora $R^3 = K \oplus Rw$, quindi $K \oplus R \cong R^3$ e $K$ è stabilmente libero. Il modulo $K$ non è libero.
:::

::: proof
La prima parte è l'@eq:proj-unimodular con $b = w$: ogni $v \in R^3$ è $(v - (w \cdot v)w) + (w \cdot v)w$, con il primo termine in $K$.

Supponiamo che $K$ sia libero. È finitamente generato, come quoziente di $R^3$, quindi una base di $K$ è finita, diciamo con $m$ elementi. Allora $R^{m + 1} \cong R^3$, e $m = 2$ poiché gli anelli commutativi hanno numero di base invariante (@cor:lmod-ibn-commutative). Sia $u$, $v$ una base di $K$. Ogni vettore costante $c \in \mathbb{R}^3$ è un elemento di $R^3 = K \oplus Rw$, quindi $c = \alpha u + \beta v + \gamma w$ con $\alpha, \beta, \gamma \in R$. In un punto $p$ della sfera ciò diventa $c = \alpha(p)u(p) + \beta(p)v(p) + \gamma(p)p$. Quindi i tre vettori $u(p)$, $v(p)$ e $p$ generano $\mathbb{R}^3$, e in particolare $u(p) \neq 0$. Allora $p \mapsto u(p)$ è un campo vettoriale tangente su $S^2$ che non è mai $0$, e le sue coordinate sono polinomiali, quindi è liscio. Il teorema della palla pelosa afferma che non esiste un tale campo. Quindi $K$ non è libero.
:::

Il teorema della palla pelosa è un risultato di topologia, che G3 dimostra a partire dal teorema di Poincaré-Hopf; qui lo usiamo senza dimostrazione. La @fig:proj-sphere rappresenta il modulo.

::: figure fig:proj-sphere {fig=a6-proj-sphere width=0.9}
Sia $R = \mathbb{R}[x, y, z]/(x^2 + y^2 + z^2 - 1)$. Il nucleo $K$ di $(x\ y\ z): R^3 \to R$ è il modulo dei campi vettoriali tangenti polinomiali alla sfera. L'applicazione $r \mapsto r(x, y, z)$ spezza la successione, quindi $K \oplus R \cong R^3$ e $K$ è stabilmente libero. Il teorema della palla pelosa mostra che $K$ non è libero.
:::

Lo stesso modulo fornisce gli idempotenti promessi nella @sec:proj-idempotents. Indichiamo con $w$ anche la colonna $(x, y, z)^{\mathsf{T}}$, e sia $e = ww^{\mathsf{T}} \in M_3(R)$. Allora $e^2 = w(w^{\mathsf{T}}w)w^{\mathsf{T}} = e$, l'immagine $eR^3 = Rw$ è isomorfa a $R$, e il nucleo è $K$. L'idempotente $f = \operatorname{diag}(1, 0, 0)$ ha anch'esso immagine $R$ e nucleo $R^2$. Poiché $K \not\cong R^2$, gli idempotenti $e$ e $f$ non sono coniugati in $M_3(R)$.

## Il teorema di Quillen-Suslin

Sull'anello dei polinomi $\mathbb{R}[x, y, z]$ non esiste un esempio di questo tipo. Serre chiese nel 1955 se ogni modulo proiettivo finitamente generato su un anello polinomiale $k[x_1, \dots, x_n]$ su un campo sia libero [@serre1955]. Quillen e Suslin risposero alla domanda nel 1976, indipendentemente e con metodi diversi [@quillen1976; @suslin1976].

::: theorem thm:proj-quillen-suslin (Quillen-Suslin) {lean="none: the Quillen-Suslin theorem is not in Mathlib"}
Sia $k$ un campo. Ogni modulo proiettivo finitamente generato su $k[x_1, \dots, x_n]$ è libero.
:::

Enunciamo il teorema senza dimostrazione. Per $n = 1$ è il @thm:proj-pid-free. Per $n$ maggiore afferma che il fenomeno della sfera richiede la relazione $x^2 + y^2 + z^2 = 1$. Nell'anello dei polinomi, una riga unimodulare è la prima riga di una matrice invertibile, e il suo nucleo è libero (@exr:proj-unimodular-completion).

::: check chk:proj-stably-free
1. Su $R = \mathbb{Z}$, la riga $(2, 3)$ è unimodulare? Trova una base del suo nucleo.
2. Dimostra che $R \oplus R \oplus K \cong R^4$ per il modulo $K$ della @prop:proj-sphere.
3. Su $R = \mathbb{Z}/6$, il modulo proiettivo $3R$ è stabilmente libero?
:::
