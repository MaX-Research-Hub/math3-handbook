---
title: Soluzioni
source: content/A7-commutative-algebra/09-hilbert-samuel/solutions.md
source_hash: "6a3fc4b3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hsam-opening
1. $x^2, xz, z^2, xy, yz$, con immagini $u^4, u^2v^2, v^4, u^3v, uv^3$. Questi sono i cinque monomi di grado $4$ in $u, v$.
2. Il piano ha l'anello $k[x, y]$ e $n + 1$ forme. La retta ha $k[x]$ e una forma per ogni grado.
3. I monomi fuori da $(xy)$ sono $x^n$ e $y^n$. Quindi c'è $1$ forma per $n = 0$ e ce ne sono $2$ per ogni $n \ge 1$.
:::

::: answer chk:hsam-graded
1. Sì per il primo, poiché $(x + y^2, y^2) = (x, y^2)$. No per il secondo. Contiene $x + y^2$, ma la sua parte $x$ di grado $1$ non è un multiplo di $x + y^2$.
2. Lo strato $p^n\mathbb{Z}/p^{n + 1}\mathbb{Z}$ è generato dalla $n$-esima potenza della classe $T$ di $p$, e ha $p$ elementi. Quindi l'anello è $\mathbb{F}_p[T]$.
3. La forma iniziale di $y - x^2$ è $y$, quindi il cono tangente è la retta $y = 0$, la tangente. La forma iniziale di $x^2y - x^4 - y^4$ è $x^2y$. Il cono tangente è la retta $x = 0$, contata due volte, con la retta $y = 0$.
:::

::: answer chk:hsam-hilbert
1. Per l'@eq:hsam-hypersurface-series la serie è $(1 + t + t^2)/(1 - t)^2$. Quindi $H(n) = (n + 1) + n + (n - 1) = 3n$ per $n \ge 1$, e $P = 3n$. Per $n = 0$ la funzione vale $1$.
2. Per $(x^2)$ il numeratore è $1 - t^2$. Per $m = xy$, $(x^2 : xy) = (x)$ con numeratore $1 - t$. Quindi $N = 1 - t^2 - t^2(1 - t) = 1 - 2t^2 + t^3 = (1 - t)(1 + t - t^2)$. Diviso per $(1 - t)^2$ si ottiene la serie del terzo esempio.
3. Restano i monomi $1, x, y, xy$, quindi $H_S = 1, 2, 1, 0, 0, \dots$ e $P_S = 0$. La serie è $(1 + t)^2$, quindi $c = 0$.
:::

::: answer chk:hsam-samuel
1. L'anello $A/(x^n)$ ha come base $x^i, x^iy$ con $i < n$, quindi la sua lunghezza è $2n$. Il grado è $1$, come per $2n - 1$.
2. Per $\mathbb{Z}_{(p)}$ la lunghezza di $\mathbb{Z}/p^n$ è $n$. Per $k[x]/(x^3)$ è $\min(n, 3)$.
3. L'ordine è $s = 3$. Gli strati sono $1, 2, 3, 3, \dots$, quindi le lunghezze sono $0, 1, 3, 6, 9, \dots$. La lunghezza vale $3n - 3$ per $n \ge 2$.
:::

::: answer chk:hsam-three
1. Per $k[x, y]_{(x, y)}$ tutti e tre valgono $2$. La catena $0 \subset (x) \subset (x, y)$ dà $\dim \ge 2$, e $x, y$ generano $\mathfrak{m}$, quindi $\delta \le 2$. Per $k[x]/(x^3)$ tutti e tre valgono $0$.
2. $\ell(M/p^nM) = n + 1$ per $n \ge 1$, quindi $d(M) = 1$.
3. Qui $\chi_{\mathfrak{q}, M} = \chi_{\mathfrak{q}, N} = n$, e $L = k$ ha $\chi_{\mathfrak{q}, L} = 1$. Quindi $\rho = 1$, di grado $0 < 1$. Si ha $N \cap \mathfrak{q}^n = (x^n)$ per $n \ge 1$, mentre $\mathfrak{q}^nN = (x^{n + 1})$. Quindi $c = 0$ non vale e $c = 1$ funziona.
:::

::: answer chk:hsam-dimension
1. L'anello ha i primi minimali $(x)$ e $(y, z)$, con quozienti di dimensione $2$ e $1$, quindi la sua dimensione è $2$. Modulo $x$ si ottiene $k[y, z]$, di dimensione $2$, poiché $x$ appartiene al primo $(x)$. Modulo $y$ si ottiene $k[x, z]/(xz)$, di dimensione $1$. Modulo $x - y$ si ottiene $k[x, z]/(x^2, xz)$, di dimensione $1$.
2. L'anello locale di $k[x, y, z]$ nell'origine ha dimensione $3$. Usiamo due volte il punto 1 della @prop:hsam-hypersurface.
3. $\mathfrak{m}/\mathfrak{m}^2$ ha come base $x, y$, quindi dà $\dim A \le 2$. Non si ha l'uguaglianza, poiché $\dim A = 1$.
:::

::: answer chk:hsam-parameters
1. Per tutti. In $A/(x^a, z^b)$ le classi di $x$ e $z$ sono nilpotenti, e $y^2 = xz$, quindi anche $y$ è nilpotente.
2. Tutti e tre, uno alla volta, poiché $\dim A = 1$. I quozienti sono $k[y]/(y^2)$ modulo $x$, $k[x]/(x^2)$ modulo $y$ e $k[x]/(x^3)$ modulo $y - x$. Per $y$ osserviamo che $1 + x$ è invertibile.
3. La coppia $x + y, z$. Il quoziente è $k[x]/(x^2)$, e la dimensione è $2$.
:::

::: answer chk:hsam-multiplicity
1. Gli ordini sono $2$, $3$ e $1$.
2. $e((x), A) = \ell(k[y]/(y^2)) = 2$ e $e((y), A) = \ell(k[x]/(x^3)) = 3$. La retta $x = 0$ è generica, e $y = 0$ è il cono tangente.
3. $\sum_{i < n}(3i + 1) = (3n^2 - n)/2$. Il coefficiente direttore è $3/2$, quindi $e(A) = 2! \cdot 3/2 = 3$.
:::

## Esercizi

::: solution exr:hsam-plane
I monomi $x^ay^b$ con $a + b = n$ sono determinati da $a = 0, \dots, n$. Quindi $H(n) = n + 1$ per ogni $n \ge 0$, $P = n + 1$, e la serie è $1/(1 - t)^2$. Il modulo $(x, y)$ ha le stesse componenti tranne che in grado $0$, dove è nullo. Quindi la sua funzione è $0, 2, 3, 4, \dots$, il suo polinomio è di nuovo $n + 1$, e la sua serie è $1/(1 - t)^2 - 1 = (2t - t^2)/(1 - t)^2$.
:::

::: solution exr:hsam-two-lines
La funzione è $1, 2, 2, \dots$, e $1 + 2t/(1 - t) = (1 + t)/(1 - t)$. Il polinomio di Hilbert è $2$. I due differiscono solo per $n = 0$.
:::

::: solution exr:hsam-extra-point
Un monomio $x^ay^b$ sta fuori da $(x^2, xy)$ quando $a = 0$, oppure $a = 1$ e $b = 0$. Quindi in grado $1$ si ha $x$ e $y$, e in ogni altro grado $n$ si ha $y^n$. Per la seconda funzione teniamo anche $xy$. I monomi fuori da $(x^2, xy^2)$ sono gli $y^n$, $x$ e $xy$. Questo dà $1, 2, 2, 1, 1, \dots$.
:::

::: solution exr:hsam-cone
La moltiplicazione per $f = xz - y^2$ su $k[x, y, z]$ è iniettiva e alza i gradi di $2$. Quindi $H(n) = \binom{n + 2}{2} - \binom{n}{2} = 2n + 1$.

Per $(y^2)$ la ricorsione parte dal numeratore $1$ dell'ideale nullo, e $(0 : y^2) = 0$. Quindi $N = 1 - t^2$, e la serie è $(1 - t^2)/(1 - t)^3 = (1 + t)/(1 - t)^2$, con coefficienti $(n + 1) + n$. In un ordine monomiale con $y^2 > xz$, come l'ordine lessicografico con $y$ per primo, il monomio iniziale di $gf$ è quello di $g$ moltiplicato per $y^2$. Quindi i monomi iniziali di $(f)$ generano $(y^2)$. Per il ragionamento dopo l'@alg:hsam-monomial, i monomi fuori da $(y^2)$ danno una base di entrambi i quozienti.
:::

::: solution exr:hsam-node-cusp
1. Sul nodo $y^2 = x^2(1 + x)$, e sulla cuspide $y^2 = x \cdot x^2$. In entrambi i casi $y^2 \in (x^2)$. Quindi un monomio $x^{n - j}y^j$ con $j \ge 2$ appartiene a $(x^{n - j + 2}y^{j - 2})$. Ripetiamo fino a quando l'esponente di $y$ è $0$ o $1$.
2. Sia $B = k[x]_{(x)}$. L'anello $C = B[y]/(y^2 - g(x))$ con $g = x^2 + x^3$ oppure $g = x^3$ è libero su $B$ con base $1, y$. È intero su $B$, quindi ogni suo ideale massimale sta sopra l'ideale massimale di $B$ (@prop:intx-field) e contiene $x$. Poiché $C/xC = k[y]/(y^2)$, ce n'è solo uno. Quindi $C$ è locale, e $C = A$. Per il punto 1, $\mathfrak{m}^n = x^nB \oplus x^{n - 1}yB$ per $n \ge 1$. Dunque $\mathfrak{m}^n/\mathfrak{m}^{n + 1} \cong B/xB \oplus B/xB$, di lunghezza $2$. Con $\ell(A/\mathfrak{m}) = 1$ la somma è $1 + 2(n - 1) = 2n - 1$.
:::

::: solution exr:hsam-independent
1. Se $\deg F > \deg G$, allora $F(n)/G(n) \to \infty$, il che contraddice $F(n) \le G(n)$ per $n$ sufficientemente grande. Sia $M \ne 0$. Per $\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$ le lunghezze danno $\chi_{\mathfrak{m}, M}(n) \le \chi_{\mathfrak{q}, M}(n) \le \chi_{\mathfrak{m}, M}(Nn)$ per $n$ sufficientemente grande. Questi polinomi sono positivi per $n$ grande, per il lemma di Nakayama, quindi i loro coefficienti direttori sono positivi. Sostituendo $n$ con $Nn$ il grado non cambia, quindi i tre gradi coincidono. Per $M = 0$ tutti e tre i polinomi sono $0$.
2. $\mathfrak{m}^3 = (x^3, x^2y, xy^2, y^3) \subseteq \mathfrak{q}$, e $xy \notin \mathfrak{q}$. Quindi $N = 3$.
3. L'anello $k[x, y]$ è libero su $k[x^2, y^2]$ con base $1, x, y, xy$. Quindi $\ell(A/\mathfrak{q}^n) = 4\binom{n + 1}{2} = 2n(n + 1)$. Qui $\chi_{\mathfrak{m}, A} = \binom{n + 1}{2}$. I coefficienti direttori sono $2$ e $1/2$, che differiscono, benché i gradi coincidano.
:::

::: solution exr:hsam-d-le-delta
I prodotti di $i$ tra gli $r$ generatori generano $\mathfrak{q}^i$. Ce ne sono $\binom{i + r - 1}{r - 1}$ se $r \ge 1$, quindi $\mathfrak{q}^i/\mathfrak{q}^{i + 1}$ è un quoziente della somma diretta di altrettante copie di $A/\mathfrak{q}$. Sommando per $i < n$ si ottiene $\ell(A/\mathfrak{q}^n) \le \ell(A/\mathfrak{q})\binom{n + r - 1}{r}$. Il secondo membro ha grado $r$ in $n$, quindi $d(A) \le r$. Se $r = 0$, allora $\mathfrak{q} = 0$ e la lunghezza è $\ell(A)$ per ogni $n \ge 1$, quindi $d(A) = 0$. Con $r = \delta(A)$ si ottiene la tesi. Il fatto che $\chi_{\mathfrak{q}, A}$ sia un polinomio deriva comunque dal @thm:hsam-samuel.
:::

::: solution exr:hsam-cone-parameters
1. $\dim A = 2$, e $A/(x, z) = k[y]/(y^2)$ ha lunghezza $2$. Quindi $(x, z)$ è un ideale di definizione con due generatori. Ma $A/(x, y) = k[z]_{(z)}$ ha lunghezza infinita.
2. $\mathfrak{m}^2$ è generato dai prodotti di due tra $x, y, z$. Tutti tranne $y^2$ hanno un fattore in $\{x, z\}$, e $y^2 = xz \in \mathfrak{q}\mathfrak{m}$. Quindi $\mathfrak{m}^2 = \mathfrak{q}\mathfrak{m}$, e moltiplicando per $\mathfrak{m}^{n - 1}$ si ottiene $\mathfrak{m}^{n + 1} = \mathfrak{q}\mathfrak{m}^n$. Dunque $\mathfrak{m}^{n + 1} = \mathfrak{q}^n\mathfrak{m} \subseteq \mathfrak{q}^n \subseteq \mathfrak{m}^n$. Le lunghezze danno $n^2 \le \chi_{\mathfrak{q}, A}(n) \le (n + 1)^2$ per $n$ sufficientemente grande, quindi il coefficiente direttore è $1$ e $e(\mathfrak{q}, A) = 2 = e(A)$.
:::

::: solution exr:hsam-powers
Per $n$ sufficientemente grande, $\chi_{\mathfrak{q}^a, M}(n) = \ell(M/\mathfrak{q}^{an}M) = \chi_{\mathfrak{q}, M}(an)$. Il coefficiente di $n^d$ a destra è $a^d$ volte quello di $\chi_{\mathfrak{q}, M}$. Se $\mathfrak{m}^N \subseteq \mathfrak{q}$, allora il punto 3 della @prop:hsam-multiplicity-rules dà $e(\mathfrak{q}, A) \le e(\mathfrak{m}^N, A) = N^d e(A)$.
:::

::: solution exr:hsam-hilbert
Per $r = 0$ la funzione è $0$ per $n$ sufficientemente grande. Sia $r \ge 1$, sia $x$ l'ultimo generatore, e siano $K$ e $L$ il nucleo e il conucleo di $x$ su $M$. Sono moduli graduati finitamente generati su $S/xS$, generati da $r - 1$ elementi. Per induzione $H_K$ e $H_L$ sono polinomi di grado al più $r - 2$ per $n$ sufficientemente grande, oppure nulli. Per l'@eq:hsam-difference lo è anche $H_M(n + 1) - H_M(n)$. Ora il @lem:hsam-difference mostra che $H_M$ è un polinomio per $n$ sufficientemente grande, di grado al più $r - 1$.

Il grado $1$ di $x$ fa sì che si abbia una differenza tra valori consecutivi. Se $x$ ha grado $s$, si controlla solo $H_M(n + s) - H_M(n)$. Per $k[x, y]$ con gradi $1$ e $2$, i monomi $x^{n - 2b}y^b$ danno $H(n) = \lfloor n/2 \rfloor + 1$. Questo vale $(n + 2)/2$ per $n$ pari e $(n + 1)/2$ per $n$ dispari, un polinomio diverso su ciascuna classe modulo $2$.
:::

::: solution exr:hsam-dim-le-d
Sia $\mathfrak{p}$ un primo non nullo del dominio $A$ con $d(A) = 1$, e sia $0 \ne x \in \mathfrak{p}$. Per il @cor:hsam-drop, $d(A/xA) \le 0$. Quindi $\ell(A/(\mathfrak{m}^n + xA))$ è costante per $n$ sufficientemente grande. Allora due potenze consecutive dell'ideale massimale di $A/xA$ coincidono, e per il lemma di Nakayama sono nulle. Quindi $\mathfrak{m}^n \subseteq xA \subseteq \mathfrak{p}$ per un certo $n$, e $\mathfrak{p} = \mathfrak{m}$.

Il passo generale è quello nel testo: una catena $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_l$ di $A$ dà una catena di lunghezza $l - 1$ in $C = A/(\mathfrak{p}_0 + xA)$ con $x \in \mathfrak{p}_1 \setminus \mathfrak{p}_0$, e $d(C) \le d(A) - 1$.

In $A$ stesso $x$ può essere un divisore dello zero, e allora la crescita può non diminuire. Sia $A$ l'anello locale di $k[x, y, z]/(xy, xz)$ nell'origine, $\mathfrak{p}_0 = (y, z)$ e $\mathfrak{p}_1 = \mathfrak{m}$. L'elemento $x$ appartiene a $\mathfrak{p}_1$ e non a $\mathfrak{p}_0$. Ma $d(A) = 2$, e $A/xA = k[y, z]_{(y, z)}$ ha anch'esso $d = 2$. In $A/\mathfrak{p}_0 = k[x]_{(x)}$ la crescita scende da $1$ a $0$.
:::

::: solution exr:hsam-dimension
Le due proposizioni danno $\dim A \le d(A) \le \delta(A)$. Sia $d = \dim A = \operatorname{ht}(\mathfrak{m})$. Per il @thm:kpit-converse $\mathfrak{m}$ è minimale sopra un ideale $\mathfrak{q}$ con $d$ generatori. È quindi l'unico primo sopra $\mathfrak{q}$, perciò $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$ e $\delta(A) \le d$. Invece il @thm:kpit-height dà di nuovo $\dim A \le \delta(A)$, che non è la disuguaglianza che manca.

Per la seconda parte sia $\mathfrak{p}$ minimale sopra $I = (a_1, \dots, a_n)$ in $B$. Nell'anello locale noetheriano $B_{\mathfrak{p}}$ i primi sopra $IB_{\mathfrak{p}}$ corrispondono ai primi di $B$ compresi tra $I$ e $\mathfrak{p}$ (@thm:lclz-prime-correspondence). Resta solo $\mathfrak{p}$, quindi $IB_{\mathfrak{p}}$ è un ideale di definizione. Dunque $\operatorname{ht}(\mathfrak{p}) = \dim B_{\mathfrak{p}} \le \delta(B_{\mathfrak{p}}) \le n$, con la @prop:lclz-height per l'uguaglianza. Questo usa solo $\dim \le d \le \delta$ dalla @sec:hsam-three, e non il @thm:kpit-converse. Quindi si tratta di una nuova dimostrazione del teorema dell'altezza, senza circoli viziosi.
:::

::: solution exr:hsam-order
Il conucleo di $f \colon R \to R/\mathfrak{M}^n$ è $R/(fR + \mathfrak{M}^n) = A/\mathfrak{m}^n$. Il nucleo è formato dai $g$ tali che $fg \in \mathfrak{M}^n$. Gli ordini si sommano, quindi questo significa $\operatorname{ord}(g) \ge n - s$ oppure $g = 0$, cioè $g \in \mathfrak{M}^{n - s}$. Questa è la successione esatta. Ora $R/\mathfrak{M}^n$ ha come base i monomi di grado minore di $n$, quindi la sua lunghezza è $\binom{n + 1}{2}$. Per additività $\ell(A/\mathfrak{m}^n) = \binom{n + 1}{2} - \binom{n - s + 1}{2} = sn - \binom{s}{2}$ per $n \ge s$. Il grado è $1 = \dim A$, e $e(A) = 1! \cdot s$.
:::

::: solution exr:hsam-associativity
Sia $0 = M_0 \subsetneq \dots \subsetneq M_s = M$ con $M_i/M_{i - 1} \cong A/\mathfrak{p}_i$. Per il punto 2 della @prop:hsam-multiplicity-rules, $e(\mathfrak{q}, M) = \sum_i e(\mathfrak{q}, A/\mathfrak{p}_i)$. Per il punto 1 e il @cor:hsam-module-dimension contribuiscono solo gli $i$ con $\dim A/\mathfrak{p}_i = d$.

Sia $\mathfrak{p}$ un primo con $\dim A/\mathfrak{p} = d$. È un primo minimale, e ce ne sono in numero finito. Localizziamo la catena in $\mathfrak{p}$. Il fattore $(A/\mathfrak{p}_i)_{\mathfrak{p}}$ è nullo a meno che $\mathfrak{p}_i \subseteq \mathfrak{p}$, cioè a meno che $\mathfrak{p}_i = \mathfrak{p}$. In tal caso è il campo residuo di $A_{\mathfrak{p}}$, di lunghezza $1$. Quindi $\ell_{A_{\mathfrak{p}}}(M_{\mathfrak{p}})$ è il numero degli $i$ con $\mathfrak{p}_i = \mathfrak{p}$, e la formula segue.

Per $k[x, y]/(x^2y)$ i primi sono $(x)$ e $(y)$, con lunghezze $2$ e $1$, ed entrambi i quozienti hanno molteplicità $1$. La somma è $3$, l'ordine di $x^2y$.
:::

::: solution exr:hsam-samuel-theory
Una traccia. Un esempio è il parametro $x$ sul nodo, con $e((x), A) = \ell(k[y]/(y^2)) = 2$. Per una curva piana $f = 0$ di ordine $s$ su un campo infinito, scegliamo $a \in k$ con $f_s(1, a) \ne 0$. Questo è possibile: $f_s(1, T)$ è un polinomio non nullo, poiché $f_s$ è una forma non nulla, quindi ha un numero finito di radici. Con $u = y - ax$ il quoziente $A/(u)$ ha lunghezza $s$. In particolare $u$ non divide $f$ in $R$, e $u$ genera un primo di $R$. Se $uh \in fR$, scriviamo $uh = fg$. Allora $u$ divide $g$, e $h \in fR$. Quindi $u$ non è un divisore dello zero in $A$, e per l'@eq:hsam-one-parameter si ha $e((u), A) = s = e(A)$. Il risultato di Samuel per un anello locale noetheriano con campo residuo infinito dà un sistema di parametri che genera un ideale con la stessa molteplicità di $\mathfrak{m}$.
:::

::: solution exr:hsam-serre
Una traccia per $d = 1$. Il complesso di Koszul di $x$ su $M$ è $x \colon M \to M$, quindi $H_0 = M/xM$ e $H_1 = \{u \in M : xu = 0\}$. Le moltiplicazioni $x^n \colon M \to M$ hanno nuclei $K_n$, che crescono e quindi diventano costanti, $K_n = K$ per $n \ge N$. Su $M' = M/K$ l'elemento $x$ non è un divisore dello zero, quindi $\ell(M'/x^nM') = n\,\ell(M'/xM')$ e $e((x), M') = \ell(M'/xM')$. Questo vale anche per $M' = 0$. Il modulo $K$ è annullato da $x^N$, quindi ha lunghezza finita e $e((x), K) = 0$. La successione $0 \to H_1 \to K \to K \to K/xK \to 0$ dà $\ell(K/xK) = \ell(H_1)$. Se $xu \in K$ allora $u \in K$, quindi $K \cap xM = xK$ e $0 \to K/xK \to M/xM \to M'/xM' \to 0$ è esatta. Dunque $\ell(H_0) - \ell(H_1) = \ell(M'/xM') = e((x), M)$. Nella dimostrazione generale il lemma di Artin-Rees entra in gioco quando il complesso di Koszul è filtrato per potenze di $\mathfrak{q}$ e si confrontano le lunghezze per $n$ sufficientemente grande.
:::

::: solution exr:hsam-compute
I valori sono $1, 4, 7, 10, 13, 16, 19$ per $n = 0, \dots, 6$. Per esempio, per $n = 2$ ci sono $10$ monomi e i tre minori sono linearmente indipendenti, quindi ne restano $7$. Per $n = 3$ ci sono $20$ monomi e $12$ prodotti, di rango $10$. Le due relazioni tra i prodotti derivano dallo sviluppo lungo una riga ripetuta della matrice. Il test `TestTwistedCubic` in `examples/A7/hilbert` esegue l'algebra lineare sul campo con $101$ elementi, e `TestFunctionAndSeries` esegue entrambi gli algoritmi su $(y^2, yz, z^2)$.
:::

::: solution exr:hsam-lean
L'enunciato è nella libreria, per il polinomio `Polynomial.hilbertPoly p d`.

```lean
import Mathlib

example (F : Type*) [Field F] [CharZero F] (p : Polynomial F) (d : ℕ) :
    ∃! h : Polynomial F, ∃ N : ℕ, ∀ n > N,
      PowerSeries.coeff n (p * PowerSeries.invOneSubPow F d : PowerSeries F)
        = h.eval (n : F) := by
  exact Polynomial.existsUnique_hilbertPoly p d
```
:::
