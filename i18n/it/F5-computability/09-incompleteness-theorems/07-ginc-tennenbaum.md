---
title: Il teorema di Tennenbaum
source: content/F5-computability/09-incompleteness-theorems/07-ginc-tennenbaum.md
source_hash: "f535803f"
translator: agent
reviewed_by: ""
---

Esistono modelli non standard numerabili di $\mathsf{PA}$ (@thm:pa-nonstandard-exists), e ciascuno ha una copia il cui universo è $\mathbb{N}$. F2 ha affermato che nessuno di essi è calcolabile (@thm:pa-tennenbaum). Questo è il **teorema di Tennenbaum**, e questa sezione lo dimostra per l'addizione. La dimostrazione è una coppia inseparabile codificata in un unico elemento non standard.

Sia $p_x$ l'$x$-esimo primo, con $p_0 = 2$. Il suo grafo è definibile, e $\mathsf{PA}$ dimostra i fatti sui primi usati di seguito: la divisione con resto (@prop:pa-division) e il lemma di Euclide, secondo cui un primo che divide un prodotto divide un fattore. Sia $\varphi(x)$ una formula, eventualmente con parametri. Per induzione su $N$, $\mathsf{PA}$ dimostra che esiste un $a$ tale che $p_x \mid a \leftrightarrow (x < N \wedge \varphi(x))$ per ogni $x$. Per $N = 0$ si prende $a = 1$. Per il passo si mantiene $a$ quando $\varphi(N)$ non vale, e si prende $a \cdot p_N$ quando vale: per il lemma di Euclide, $p_x \mid a \cdot p_N$ esattamente quando $p_x \mid a$ oppure $x = N$.

::: theorem thm:ginc-tennenbaum (Teorema di Tennenbaum) {lean="none: the proof needs the coding of finite sets inside a nonstandard model, and it is long"}
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$ il cui universo è $\mathbb{N}$. Allora l'addizione $+^{\mathfrak{M}}$ non è calcolabile.
:::

::: proof
Siano $A$ e $B$ gli insiemi ricorsivamente inseparabili del @thm:cenum-inseparable, definiti da $\exists w \, \theta_A(x, w)$ e $\exists w \, \theta_B(x, w)$ con $\theta_A$, $\theta_B$ limitate. Sia $\delta(y)$ la formula limitata
$$ \forall x < y \; \neg \bigl( \exists w < y \; \theta_A(x, w) \wedge \exists w < y \; \theta_B(x, w) \bigr) . $$
Per ogni $n$ l'enunciato $\delta(\bar{n})$ è vero, poiché $A \cap B = \emptyset$, quindi $\mathfrak{M} \models \delta(\bar{n})$ per la @prop:pa-delta-zero-absolute. Per l'overspill (@thm:pa-overspill), $\mathfrak{M} \models \delta(N)$ per un certo $N$ non standard. Prendiamo $a \in \mathfrak{M}$ tale che $p_x \mid a \leftrightarrow (x < N \wedge \exists w < N \, \theta_A(x, w))$ per ogni $x$, e sia $C = \{ n : \mathfrak{M} \models p_{\bar{n}} \mid a \}$.

$C$ separa $A$ da $B$. Sia $n \in A$ con il testimone $w$. Allora $\mathfrak{M} \models \theta_A(\bar{n}, \bar{w})$, e $\bar{n}, \bar{w} < N$ poiché $N$ è non standard, quindi $n \in C$. Sia $n \in B$. Allo stesso modo $\mathfrak{M} \models \exists w < N \, \theta_B(\bar{n}, w)$, quindi $\delta(N)$ esclude $\exists w < N \, \theta_A(\bar{n}, w)$, e $n \notin C$. Quindi $C$ non è decidibile.

Ora supponiamo che $+^{\mathfrak{M}}$ sia calcolabile. I numerali sono calcolabili: $\bar{n}^{\mathfrak{M}}$ è una somma di $n$ copie del numero fisso $\bar{1}^{\mathfrak{M}}$. Per la divisione in $\mathfrak{M}$, $a = q \cdot \bar{p}_n + r$ con $r < \bar{p}_n$, e $r$ è uno tra $\bar{0}, \dots, \overline{p_n - 1}$ per la @prop:pa-numerals. Qui $q \cdot \bar{p}_n$ è la somma di $p_n$ copie di $q$. Quindi la ricerca di $q \in \mathbb{N}$ e $j < p_n$ tali che $a = q + \dots + q + \bar{j}$, calcolata con $+^{\mathfrak{M}}$, termina, e $n \in C$ esattamente quando $j = 0$. Questo decide $C$, una contraddizione.
:::

La @fig:ginc-tennenbaum illustra la dimostrazione. Tennenbaum dimostrò che anche $\cdot^{\mathfrak{M}}$ non è calcolabile (@thm:pa-tennenbaum) [@tennenbaum1959]. Un secondo elemento $b$ codifica gli $x < N$ con $p_x \nmid a$. Per ogni $n$, esattamente uno tra $a$ e $b$ è un prodotto $\bar{p}_n \cdot c$, e una ricerca con $\cdot^{\mathfrak{M}}$ determina quale. Il lavoro aggiuntivo consiste nel raggiungere i numerali $\bar{p}_n$ senza $+$ [@kaye1991].

::: figure fig:ginc-tennenbaum {fig=f5-ginc-tennenbaum width=1.0}
Un modello non standard: i numeri standard, poi blocchi di numeri non standard. L'overspill fornisce un $N$ non standard sotto il quale $A$ e $B$ restano disgiunti, e un elemento $a$ codifica $A$ sotto $N$ tramite i primi che lo dividono. I numeri standard $n$ con $p_n \mid a$ formano un insieme $C$ che contiene $A$ ed esclude $B$.
:::

L'ordine di un modello non standard è un'altra questione. Il suo tipo è $\mathbb{N}$ seguito da $\mathbb{Q}$ copie di $\mathbb{Z}$ (@thm:pa-order-type), e un programma può calcolare un ordine di questo tipo. Quindi un modello può avere un ordine calcolabile, ma mai un'addizione calcolabile. A meno di isomorfismo, il modello standard è l'unico modello di $\mathsf{PA}$ che un programma può calcolare.

::: check chk:ginc-tennenbaum
1. Dove la dimostrazione usa che $N$ è non standard?
2. Perché $\bar{n}^{\mathfrak{M}}$ è calcolabile da $n$ quando $+^{\mathfrak{M}}$ è calcolabile?
3. La funzione successore $S^{\mathfrak{M}}$ è calcolabile quando lo è $+^{\mathfrak{M}}$?
:::
