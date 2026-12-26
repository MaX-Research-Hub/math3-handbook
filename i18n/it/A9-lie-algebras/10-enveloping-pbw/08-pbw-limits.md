---
title: Dove prosegue la teoria
source: content/A9-lie-algebras/10-enveloping-pbw/08-pbw-limits.md
source_hash: "0c0f15fa"
translator: agent
reviewed_by: ""
---

## Caratteristica p

Sia $k$ di caratteristica $p > 0$. Il teorema PBW vale, ma il centro di $U(L)$ diventa molto più grande. Il motivo è un solo calcolo.

::: lemma lem:pbw-p-power (Potenze di $\operatorname{ad} x$)
Sia $A$ un'algebra su un campo di caratteristica $p$ e siano $x, u \in A$. Allora $(\operatorname{ad} x)^p u = x^pu - ux^p$.
:::

::: proof
L'applicazione $\operatorname{ad} x$ è la differenza $\lambda - \rho$ della moltiplicazione a sinistra $\lambda$ e della moltiplicazione a destra $\rho$ per $x$. Queste due applicazioni commutano, quindi si può applicare il teorema binomiale. Per $0 < i < p$ il coefficiente $\binom pi$ è divisibile per $p$. Dunque $(\lambda - \rho)^p = \lambda^p + (-1)^p\rho^p = \lambda^p - \rho^p$. Per $p = 2$ l'ultimo passo usa $1 = -1$.
:::

::: lean lem:pbw-p-power
:::

::: proposition prop:pbw-char-p (Nuovi elementi centrali) {lean="none: needs the PBW theorem to show the elements are new, which Mathlib does not have"}
Sia $k$ di caratteristica $p$, ammettendo anche $p = 2$.

1. Gli elementi $e^p$, $f^p$ e $h^p - h$ appartengono al centro di $U(\mathfrak{sl}_2)$.
2. $U(\mathfrak{sl}_2)$ è un modulo libero di rango $p^3$ sull'algebra commutativa generata da questi tre elementi.
:::

::: proof
1. Per il lemma, $e^p$ è centrale quando $(\operatorname{ad} e)^p = 0$ su $\mathfrak{sl}_2$, poiché $\mathfrak{sl}_2$ genera $U(\mathfrak{sl}_2)$. L'applicazione $\operatorname{ad} e$ manda $f \mapsto h \mapsto -2e \mapsto 0$. Dunque $(\operatorname{ad} e)^3 = 0$, il che basta per $p \ge 3$. Per $p = 2$ si ha $-2e = 0$, quindi già $(\operatorname{ad} e)^2 = 0$. Il ragionamento per $f$ è lo stesso, con $e \mapsto -h \mapsto -2f \mapsto 0$. L'applicazione $\operatorname{ad} h$ ha autovalori $2, 0, -2$ su $e, h, f$. Stanno in $\mathbb{F}_p$, dove $a^p = a$ per il teorema di Fermat. Dunque $(\operatorname{ad} h)^p = \operatorname{ad} h$ su $\mathfrak{sl}_2$, e $h^p - h$ è centrale.
2. Consideriamo i prodotti
$$ (f^p)^a (h^p - h)^b (e^p)^c \, f^ih^je^l \qquad \text{con } a, b, c \ge 0 \text{ e } 0 \le i, j, l < p . $$
Il termine direttore di un prodotto di questo tipo in $\operatorname{gr} U(\mathfrak{sl}_2) = k[f, h, e]$ è $f^{pa+i}h^{pb+j}e^{pc+l}$, per il @lem:pbw-leading. Per la divisione con resto ogni monomio di $k[f, h, e]$ compare esattamente una volta. Dunque i prodotti formano una base di $U(\mathfrak{sl}_2)$, per induzione sul grado. Quindi i $p^3$ elementi $f^ih^je^l$ sono una base sull'algebra generata dai tre elementi.
:::

In caratteristica $0$ il centro è soltanto $k[c]$ (@exr:pbw-center-sl2) e $U(\mathfrak{sl}_2)$ è ben lontana dall'essere finita su di esso. In caratteristica $p$ la stessa costruzione funziona per un'algebra di Lie $L$ di matrici $n \times n$ che contiene la potenza di matrice $x^{[p]}$ di ogni $x \in L$. Per il lemma in $\mathfrak{gl}_n$, $(\operatorname{ad} x)^p = \operatorname{ad} x^{[p]}$ su $L$. Dunque $x^p - x^{[p]}$, con $x^p$ formata in $U(L)$, è centrale in $U(L)$. Per $\mathfrak{sl}_2$ si ha $e^{[p]} = f^{[p]} = 0$ e $h^{[p]} = h$.

## Una base dell'algebra di Lie libera

La formula di Witt dà le dimensioni $\ell_m$, ma nessuna base. Basi di $\mathcal{L}(X)$ costituite da parentesi iterate delle lettere sono note in tutti i gradi. Si chiamano basi di Hall, e le parentesi in esse sono scelte mediante una regola su un insieme ordinato di alberi. Non dimostriamo che esistono, e non le usiamo. La dimostrazione è in [@hall1950].

## Coomologia

Poiché i moduli su $L$ sono moduli su un anello, i metodi dell'algebra omologica si applicano a essi. I gruppi $\operatorname{Ext}$ dei moduli su $U(L)$, con $k$ come modulo banale, definiscono la coomologia dell'algebra di Lie $L$. Il lemma di Whitehead del Capitolo 5 (@prop:ssla-whitehead) è un enunciato sul primo di questi gruppi. Il volume *Algebra omologica* tratta questi gruppi. Lì il teorema PBW fornisce una risoluzione di $k$ mediante moduli liberi su $U(L)$.

::: check chk:pbw-limits
1. Per $p = 2$, dimostra direttamente che $h$ stesso è centrale in $U(\mathfrak{sl}_2)$.
2. Sia $L$ dotata della base $x, y$ con $[x, y] = y$ su un campo di caratteristica $p$. Trova due elementi centrali di $U(L)$ di grado $p$.
3. Sia $k$ di caratteristica $0$. Dimostra che $e^m$, con $m \ge 1$, non è centrale in $U(\mathfrak{sl}_2)$.
:::
