---
title: L'obiettivo
source: content/F5-computability/13-hilberts-tenth-problem/02-mrdp-goal.md
source_hash: "863d8b17"
translator: agent
reviewed_by: ""
---

Una delle due direzioni del teorema principale è facile: un'equazione polinomiale si può cercare. Questa sezione lo dimostra, enuncia il viceversa e trae le conseguenze per cui vale la pena di dimostrare il viceversa.

## Gli insiemi diofantei sono r.e.

::: theorem thm:mrdp-ce (Gli insiemi diofantei sono r.e.) {lean="none: Mathlib has no proof that Diophantine sets are computably enumerable"}
Ogni insieme diofanteo $S \subseteq \mathbb{N}^n$ è r.e.
:::

::: proof
Sia $p(a, x) = 0$ un'equazione che definisce $S$. La relazione $p(a, x) = 0$ è decidibile: valuta $p$. Quindi $S$ è una proiezione di una relazione decidibile, ed è r.e. per la @prop:cenum-projection, usata tramite la funzione coppia (@alg:rgm-pair).
:::

Un programma può elencare $S$ direttamente, con una ricerca in cubi sempre più grandi.

::: algorithm alg:mrdp-search (Elencare un insieme diofanteo)
Ingressi: un polinomio $p(a, x_1, \dots, x_k)$ e un limite $H$.

1. Per $h = 0, 1, \dots, H$: per ogni tupla $(a, x)$ con $\max(a, x_1, \dots, x_k) = h$, se $p(a, x) = 0$ e $a$ non è ancora elencato, elenca $a$.
:::

```go file=examples/F5/dioph/search.go region=search
for h := 0; h <= H; h++ {
    forTuples(v, h, 0, false, func() { // max(a, x) = h
        if !seen[v[0]] && e.Zero(v[0], v[1:]) {
            seen[v[0]] = true
            out = append(out, v[0])
        }
    })
}
```

Ogni $a \in S$ viene elencato quando $H$ raggiunge $\max(a, x_1, \dots, x_k)$ per una soluzione $x$ di $p(a, x) = 0$, quindi senza un limite la ricerca elenca $S$. Il test esegue `Search` con $H = 30$ sulle equazioni dei composti e dei non quadrati della @sec:mrdp-problem, e trova i $19$ composti e i $25$ non quadrati fino a $30$.

## Il teorema MRDP

::: theorem thm:mrdp-mrdp (Matiyasevich, Robinson, Davis, Putnam) {lean="none: the proof needs the arithmetization of runs and the bounded quantifier theorem, which this library has not stated yet"}
Un insieme $S \subseteq \mathbb{N}^n$ è diofanteo se e solo se è r.e.
:::

Questo è il **teorema MRDP**. Una direzione è il @thm:mrdp-ce, e la @sec:mrdp-theorem dimostra l'altra. Esso rafforza il @thm:ginc-ce-sigma-one: un insieme r.e. è definito da un'equazione polinomiale, senza quantificatori limitati. Traiamo ora quattro conseguenze.

::: theorem thm:mrdp-tenth (Il decimo problema di Hilbert è insolubile) {lean="none: the proof needs the theorem of Matiyasevich, Robinson, Davis and Putnam, which this library has not stated yet"}
Nessun algoritmo decide, per un polinomio $p(x_1, \dots, x_k)$ a coefficienti interi, se $p = 0$ ha una soluzione in $\mathbb{N}^k$. Nessun algoritmo decide se ha una soluzione in $\mathbb{Z}^k$.
:::

::: proof
$K$ è r.e. (@prop:cenum-k-ce), quindi per il @thm:mrdp-mrdp esiste $p(a, x)$ tale che $e \in K$ esattamente quando $p(e, x) = 0$ ha una soluzione in $\mathbb{N}$. Un metodo per il problema di Hilbert su $\mathbb{N}$, applicato a $p(e, x)$, deciderebbe $K$, in contrasto con il @thm:halt-halting. Le riduzioni della @sec:mrdp-problem estendono questo risultato a $\mathbb{Z}$.
:::

La dimostrazione dà di più: un singolo polinomio $p(e, x)$ per cui nessun algoritmo decide, dato $e$, se $p(e, x) = 0$ è risolvibile.

Un polinomio $U(e, a, x_1, \dots, x_\nu)$ è un'**equazione diofantea universale** se gli insiemi $\{ a : U(e, a, x) = 0 \text{ per qualche } x \}$, per $e = 0, 1, 2, \dots$, sono esattamente i sottoinsiemi diofantei di $\mathbb{N}$. Ne esiste uno. La relazione $\{ (e, a) : P_e \text{ si ferma su } a \}$ è r.e. per il @thm:halt-universal, quindi per il @thm:mrdp-mrdp è definita da qualche $U(e, a, x) = 0$, e la sua sezione per $e$ è $W_e$. Quindi ogni $W_e$ è diofanteo. Ogni insieme diofanteo è r.e. per il @thm:mrdp-ce, quindi è un $W_e$ per un certo $e$. Matiyasevich dimostrò nel 1975 che $\nu = 9$ incognite bastano, al prezzo di un grado elevatissimo [@matiyasevich1993]. Jones scrisse esplicitamente tali equazioni, tra cui una con $9$ incognite e una di grado $4$ con $58$ incognite [@jones1982].

::: proposition prop:mrdp-primes (Un polinomio per i primi) {lean="none: the proof needs the Diophantine form of factorials, which this library has not stated yet"}
Esiste un polinomio $q(x_1, \dots, x_k)$ a coefficienti interi i cui valori positivi su $\mathbb{N}^k$ sono esattamente i numeri primi.
:::

::: proof
I primi formano un insieme decidibile, quindi anche r.e., e per il @thm:mrdp-mrdp esiste un $p$ tale che $a$ è primo esattamente quando $p(a, x) = 0$ per un certo $x$. Sia $q(a, x) = a \, (1 - p(a, x)^2)$. Dove $p(a, x) = 0$ si ha $q = a$, un numero primo. Altrove $p^2 \ge 1$ e $q \le 0$.
:::

Il trucco è di Putnam [@putnam1960]. Jones, Sato, Wada e Wiens scrissero esplicitamente un tale polinomio [@jones1976]. Ha $26$ incognite $a, \dots, z$, grado $25$, e la forma $(k + 2)(1 - \alpha_1^2 - \cdots - \alpha_{14}^2)$, dove $\alpha_1 = 0, \dots, \alpha_{14} = 0$ sono le $14$ equazioni della @fig:mrdp-primes. Esse valgono per qualche valore delle altre $25$ incognite esattamente quando $k + 2$ è primo.

::: figure fig:mrdp-primes {fig=f5-mrdp-primes width=1.0}
Le $14$ equazioni di Jones, Sato, Wada e Wiens. L'incognita $k$ è fissata, e $k + 2$ è primo esattamente quando tutte le $14$ equazioni hanno una soluzione comune nelle altre incognite. Le equazioni da $4$ a $8$ e la $10$, in colore, hanno la forma di Pell $D y^2 + 1 - x^2 = 0$ della @sec:mrdp-pell, e quelle da $12$ a $14$ sono congruenze della forma della parte 3 della @prop:mrdp-congruences.
:::

L'ultima conseguenza riguarda le dimostrazioni. Esiste un polinomio $p(x_1, \dots, x_k)$ tale che $p = 0$ non ha soluzione in $\mathbb{N}$, mentre $\mathsf{PA}$ non dimostra l'enunciato $\forall x \, \neg (p^+(x) = p^-(x))$ che lo afferma, dove $p = p^+ - p^-$ con coefficienti naturali. Prendiamo $p(e, x)$ per $K$ come nella dimostrazione del @thm:mrdp-tenth. L'insieme $T$ degli $e$ per cui $\mathsf{PA}$ dimostra $\forall x \, \neg (p^+(\bar{e}, x) = p^-(\bar{e}, x))$ è r.e. per il @thm:cenum-theories. $\mathsf{PA}$ è vera in $\mathfrak{N}$, quindi $T \subseteq \overline{K}$. Poiché $\overline{K}$ non è r.e. (@prop:cenum-k-ce), qualche $e \in \overline{K}$ non appartiene a $T$.

La dimostrazione della direzione difficile ha quattro passi (@fig:mrdp-opening). La @sec:mrdp-pell studia le soluzioni di $x^2 - (a^2 - 1) y^2 = 1$. La @sec:mrdp-exponential le usa per mostrare che $m = n^k$ è diofanteo. La @sec:mrdp-bounded elimina i quantificatori universali limitati, e la @sec:mrdp-theorem mette insieme i passi.

::: check chk:mrdp-goal
1. Il complementare di un insieme diofanteo è sempre diofanteo?
2. Nel trucco di Putnam, perché $q$ ha il fattore $a$?
3. Nella dimostrazione del @thm:mrdp-tenth, perché basta considerare le soluzioni in $\mathbb{N}$?
:::
