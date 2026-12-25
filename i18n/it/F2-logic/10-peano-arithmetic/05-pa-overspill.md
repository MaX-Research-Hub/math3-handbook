---
title: Overspill
source: content/F2-logic/10-peano-arithmetic/05-pa-overspill.md
source_hash: "8974549d"
translator: agent
reviewed_by: ""
---

In un modello non standard la parte standard contiene $0$ ed è chiusa rispetto a $S$, ma non è tutto il modello. Per lo schema di induzione, nessuna formula può definirla. Questa sezione trasforma questa osservazione in uno strumento per trovare elementi non standard.

::: theorem thm:pa-overspill (Overspill)
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$, sia $\varphi(x, y_1, \dots, y_m)$ una formula e siano $b_1, \dots, b_m \in M$. Se $\mathfrak{M} \models \varphi[\bar{n}^{\mathfrak{M}}, \bar{b}]$ per ogni $n \in \mathbb{N}$, allora esiste un $c$ non standard tale che $\mathfrak{M} \models \varphi[a, \bar{b}]$ per ogni $a \leq c$.
:::

::: proof
Sia $\psi(x)$ la formula $\forall z \, (z \leq x \to \varphi(z, \bar{b}))$, con parametri $\bar{b}$. Ogni elemento standard soddisfa $\psi$, poiché gli elementi più piccoli sono standard (@prop:pa-standard-initial). Se ogni elemento di $M$ soddisfa $\psi$, allora qualsiasi $c$ non standard va bene. Altrimenti, per il principio del minimo (@prop:pa-least-number), esiste un elemento minimo $e$ tale che $\neg \psi(e)$. Allora $e$ è non standard e $e \neq 0$, quindi $e = S(c)$ per un certo $c$ per Q3. Anche l'elemento $c$ è non standard, poiché $S$ manda elementi standard in elementi standard. Inoltre vale $\psi(c)$, perché $c < e$ e $e$ è il minimo. Quindi $\varphi$ vale per ogni $a \leq c$.
:::

Questa proprietà dei modelli non standard è detta **overspill**. Il nome dice che la formula, vera sull'intera parte standard, trabocca nella parte non standard. La @fig:pa-overspill mostra lo schema.

::: figure fig:pa-overspill {fig=f2-pa-overspill width=0.95}
Overspill. La formula $\varphi$ vale per ogni numero standard $0, 1, 2, \dots$, rappresentati come punti pieni. In un modello di $\mathsf{PA}$ la formula non può fermarsi esattamente alla fine della parte standard, quindi vale su un intervallo che raggiunge un elemento non standard $c$.
:::

::: proposition prop:pa-standard-not-definable (La parte standard non è definibile)
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$. La parte standard di $\mathfrak{M}$ non è definibile in $\mathfrak{M}$, nemmeno con parametri. Non lo è nemmeno l'insieme degli elementi non standard.
:::

::: proof
Se $\varphi(x, \bar{b})$ fosse vera esattamente sugli elementi standard, allora per il @thm:pa-overspill sarebbe vera anche per qualche elemento non standard. Se $\varphi(x, \bar{b})$ definisse l'insieme degli elementi non standard, allora $\neg \varphi(x, \bar{b})$ definirebbe la parte standard.
:::

L'insieme degli elementi non standard non è vuoto e non ha elemento minimo, per il @lem:pa-blocks. Ciò non contraddice il principio del minimo, che riguarda solo gli insiemi definibili. Allo stesso modo, la parte standard ha come maggiorante ogni elemento non standard, ma non ha estremo superiore (@exr:pa-no-sup). La @fig:pa-standard-cut mostra il taglio tra la parte standard e il resto.

::: figure fig:pa-standard-cut {fig=f2-pa-standard-cut width=0.95}
La parte standard come segmento iniziale. I numeri $0, 1, 2, \dots$ proseguono senza fine a sinistra. A destra, ogni elemento non standard $c$ ha un predecessore $c - 1$ che è a sua volta non standard, quindi non esiste un primo elemento dopo il taglio e nessuna formula lo indica.
:::

## Trovare elementi con l'overspill

L'overspill trasforma una famiglia di fatti finiti in un solo elemento non standard. I fatti finiti sono tipicamente enunciati $\Sigma_1$, veri in ogni modello di $\mathsf{PA}$ per la @prop:pa-delta-zero-absolute.

::: proposition prop:pa-divisible-element (Un elemento divisibile per tutti i numeri standard)
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$. Esiste un $d \in M$ non standard tale che $\bar{n}^{\mathfrak{M}}$ divide $d$ per ogni $n \geq 1$.
:::

::: proof
Sia $\varphi(x)$ la formula
$$ \exists y \, \bigl( y \neq 0 \wedge \forall z < S(x) \; (z \neq 0 \to \exists w < S(y) \; (z \cdot w = y)) \bigr) , $$
che dice che qualche $y \neq 0$ è divisibile per $1, 2, \dots, x$. Per ogni $n \in \mathbb{N}$, l'enunciato $\varphi(\bar{n})$ è vero in $\mathfrak{N}$, con $y = n!$. È $\Sigma_1$, quindi $\mathfrak{M} \models \varphi(\bar{n})$. Per il @thm:pa-overspill, $\mathfrak{M} \models \varphi[c]$ per un certo $c$ non standard. Sia $d$ un testimone per $y$. Ogni $\bar{n}$ standard con $n \geq 1$ è minore di $c$, quindi divide $d$. Inoltre $d$ è non standard: se $d = \bar{m}^{\mathfrak{M}}$, allora $\overline{m + 1}$ divide $\bar{m}$ in $\mathfrak{M}$, e per la @prop:pa-delta-zero-absolute $m + 1$ dividerebbe $m \neq 0$ in $\mathbb{N}$, che è falso.
:::

L'elemento $d + \bar{1}$ non ha allora divisori standard diversi da $\bar{1}$: se $\bar{n}$ con $n \geq 2$ dividesse sia $d$ sia $d + \bar{1}$, dividerebbe $\bar{1}$. Quindi un modello non standard ha numeri non standard privi di piccoli fattori primi. L'@exr:pa-nonstandard-prime trova un primo non standard nello stesso modo.

::: check chk:pa-overspill
1. Sia $\mathfrak{M}$ non standard e sia $d \in M$ non standard. Usa l'overspill per dimostrare che un $c$ non standard soddisfa $c \cdot c < d$.
2. Perché nella dimostrazione della @prop:pa-divisible-element è necessario $d \neq 0$?
3. L'insieme degli elementi pari è definibile in un modello non standard? È definibile l'insieme dei pari standard?
:::
