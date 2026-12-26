---
title: Filtrazioni e algebre graduate
source: content/A9-lie-algebras/10-enveloping-pbw/03-pbw-filtrations.md
source_hash: "945a0a99"
translator: agent
reviewed_by: ""
---

## Grado al più $p$

L'algebra tensoriale ha un grado: $T(L)$ è la somma diretta delle parti $T^p(L)$. La relazione $xy - yx = [x, y]$ mescola i gradi $2$ e $1$, quindi questa decomposizione non passa a $U(L)$ quando qualche parentesi non è $0$. Ciò che sopravvive è l'enunciato che un elemento ha grado al più $p$.

::: definition def:pbw-filtered (Algebra filtrata)
Un'**algebra filtrata** è un'algebra $A$ con sottospazi $A_0 \subseteq A_1 \subseteq A_2 \subseteq \cdots$ tali che $1 \in A_0$, $\bigcup_p A_p = A$ e $A_pA_q \subseteq A_{p+q}$ per ogni $p, q \ge 0$. Poniamo $A_{-1} = 0$.
:::

::: lean def:pbw-filtered
:::

I polinomi in $n$ variabili sono filtrati per grado. L'algebra di Weyl $A_1(k)$ (@def:lmod-weyl-algebra) è filtrata per ordine di un operatore differenziale, cioè per la più alta potenza di $\partial$ che vi compare. Per $U(L)$ poniamo
$$ U_p(L) = \text{il sottospazio generato dai prodotti } \iota(x_1) \cdots \iota(x_q) \text{ con } q \le p \text{ e } x_i \in L . $$ {#eq:pbw-filtration}
Questa è l'immagine di $T^0(L) \oplus \dots \oplus T^p(L)$, e il prodotto vuoto è $1$. Il prodotto di $T(L)$ somma i gradi, quindi le condizioni della definizione sono soddisfatte. Abbiamo $U_0(L) = k$ e $U_1(L) = k + \iota(L)$.

## L'algebra graduata associata

Il termine direttore di un polinomio di grado $p$ è ciò che resta quando si ignorano i termini di grado minore di $p$. La definizione successiva fa questo in un'algebra filtrata.

::: definition def:pbw-graded (Algebra graduata associata) {lean="none: Mathlib has no associated graded algebra of a filtered algebra in the book form"}
Sia $A$ un'algebra filtrata. L'**algebra graduata associata** di $A$ è
$$ \operatorname{gr} A = \bigoplus_{p \ge 0} A_p/A_{p-1} \quad \text{con} \quad (a + A_{p-1})(b + A_{q-1}) = ab + A_{p+q-1} $$
per $a \in A_p$ e $b \in A_q$. Scriviamo $\operatorname{gr}_p A$ per $A_p/A_{p-1}$.
:::

Il prodotto è ben definito: se $a$ varia di un elemento di $A_{p-1}$, allora $ab$ varia di un elemento di $A_{p-1}A_q \subseteq A_{p+q-1}$, e lo stesso vale per $b$. È associativa perché lo è il prodotto di $A$, e la sua identità è la classe di $1$ in $A_0$. Se le dimensioni sono finite, allora
$$ \dim A_p = \sum_{q=0}^{p} \dim \operatorname{gr}_q A . $$ {#eq:pbw-gr-dim}
Quindi $\operatorname{gr} A$ ha la stessa dimensione di $A$, ma il suo prodotto conserva solo i termini direttori.

::: example ex:pbw-weyl-graded (L'algebra graduata dell'algebra di Weyl)
Sia $k$ di caratteristica $0$. In $A = A_1(k)$ gli operatori $x^i\partial^j$ formano una base. Infatti sia $D = \sum_j g_j(x)\partial^j$ un operatore non nullo, e sia $j$ l'indice più piccolo con $g_j \neq 0$. Allora $D(x^j) = j!\, g_j \neq 0$. Quindi $A_p$ ha per base gli $x^i\partial^j$ con $j \le p$. Poiché $\partial x - x\partial = 1 \in A_0$, la classe $\xi$ di $\partial$ in $\operatorname{gr}_1 A$ commuta con $x$. Quindi $\operatorname{gr} A = k[x, \xi]$. L'algebra $A$ non è commutativa, ma $\operatorname{gr} A$ è un anello di polinomi.
:::

Lo stesso accade per $U(L)$, perché la parentesi di due elementi ha grado minore del loro prodotto.

::: proposition prop:pbw-surjection (Dai polinomi all'algebra graduata) {lean="none: needs the associated graded algebra of the enveloping algebra, which Mathlib does not have"}
Sia $L$ un'algebra di Lie, e sia $\operatorname{gr} U(L)$ costruita dalla filtrazione dell'@eq:pbw-filtration.

1. L'algebra $\operatorname{gr} U(L)$ è commutativa ed è generata dalle classi degli elementi $\iota(x)$ in $\operatorname{gr}_1 U(L)$.
2. Esiste un unico omomorfismo di algebre $\varphi \colon S(L) \to \operatorname{gr} U(L)$ che manda $x \in L$ nella classe di $\iota(x)$ in $\operatorname{gr}_1 U(L)$. Esso manda $S^p(L)$ su $\operatorname{gr}_p U(L)$ per ogni $p$.
:::

::: proof
1. Sia $\bar x$ la classe di $\iota(x)$ in $\operatorname{gr}_1 U(L)$. Per l'@eq:pbw-filtration, $U_p(L)$ è generato da $U_{p-1}(L)$ e dai prodotti $\iota(x_1) \cdots \iota(x_p)$. La classe di un prodotto di questo tipo in $\operatorname{gr}_p U(L)$ è $\bar x_1 \cdots \bar x_p$. Quindi le classi $\bar x$ generano l'algebra. Inoltre $\iota(x)\iota(y) - \iota(y)\iota(x) = \iota([x, y])$ sta in $U_1(L)$, quindi la sua classe in $\operatorname{gr}_2 U(L) = U_2(L)/U_1(L)$ è $0$. Questo dice che $\bar x\bar y = \bar y\bar x$. I generatori commutano, quindi l'algebra è commutativa.
2. L'applicazione $x \mapsto \bar x$ è lineare e a valori in un'algebra commutativa. Per la prima parte del @thm:talg-polynomials essa si estende a un unico omomorfismo $\varphi$ su $S(L)$. Manda $x_1 \cdots x_p$ in $\bar x_1 \cdots \bar x_p$, e per il punto 1 questi elementi generano $\operatorname{gr}_p U(L)$.
:::

::: example ex:pbw-upper-bound (Un maggiorante per le dimensioni)
Sia $\dim L = n$. Allora $\dim S^p(L) = \binom{n+p-1}{p}$ per il @thm:talg-polynomials. Quindi la proposizione e l'@eq:pbw-gr-dim danno
$$ \dim U_p(L) \le \sum_{q=0}^{p} \binom{n+q-1}{q} = \binom{n+p}{p} . $$
Per $\mathfrak{sl}_2$, $n = 3$ e i limiti per $p = 0, 1, 2, 3$ sono $1$, $4$, $10$, $20$. La @fig:pbw-filtration mostra i monomi che generano questi spazi. La sezione successiva dimostra che i limiti sono le dimensioni.
:::

::: figure fig:pbw-filtration {fig=a9-pbw-filtration width=0.95}
I primi quattro pezzi della filtrazione di $U(\mathfrak{sl}_2)$, uno dentro l'altro. Ogni fascia mostra i monomi che vi compaiono per la prima volta: $1$, $3$, $6$ e $10$ rispettivamente. Quindi i pezzi sono generati da $1$, $4$, $10$ e $20$ monomi.
:::

## Termini direttori e divisori dello zero

Le algebre graduate aiutano a trasferire proprietà. Sia $A$ un'algebra filtrata. Per $a \neq 0$ in $A$ sia $p$ l'indice più piccolo con $a \in A_p$. La classe di $a$ in $\operatorname{gr}_p A$ non è $0$. Chiamiamo $p$ il grado di $a$ e questa classe il termine direttore $\operatorname{lt}(a)$.

::: lemma lem:pbw-leading (I termini direttori si moltiplicano) {lean="none: needs the associated graded algebra of the enveloping algebra, which Mathlib does not have"}
Sia $A$ un'algebra filtrata tale che $\operatorname{gr} A$ non abbia divisori dello zero. Allora $A$ non ha divisori dello zero. Per $a, b \neq 0$ in $A$ si ha $\deg(ab) = \deg a + \deg b$ e $\operatorname{lt}(ab) = \operatorname{lt}(a)\operatorname{lt}(b)$.
:::

::: proof
Siano $a$ di grado $p$ e $b$ di grado $q$. Allora $ab \in A_{p+q}$, e la sua classe in $\operatorname{gr}_{p+q} A$ è $\operatorname{lt}(a)\operatorname{lt}(b) \neq 0$. Quindi $ab \notin A_{p+q-1}$. Questo dimostra che $ab \neq 0$, che il suo grado è $p + q$ e qual è il suo termine direttore.
:::

Per l'@ex:pbw-weyl-graded l'algebra di Weyl in caratteristica $0$ non ha divisori dello zero. Per $U(L)$ dobbiamo prima conoscere $\operatorname{gr} U(L)$.

::: check chk:pbw-filtrations
1. Sia $L$ come nell'@ex:pbw-affine. Trova il termine direttore di $xy - yx - y + 2yx^2$ in $\operatorname{gr} U(L)$, come polinomio in $\bar x$ e $\bar y$, se $\operatorname{gr} U(L)$ è $k[\bar x, \bar y]$.
2. Quali limiti dà l'@ex:pbw-upper-bound per $\mathfrak{sl}_3$ con $p = 1, 2$?
3. Sia $A = k[t]/(t^2)$ con $A_0 = k$ e $A_p = A$ per $p \ge 1$. Trova $\operatorname{gr} A$.
:::
