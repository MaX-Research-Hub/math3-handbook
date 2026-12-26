---
title: Il polinomio generale
source: content/A5-galois-theory/09-quintic/01-quin-general.md
source_hash: "8f558783"
translator: agent
reviewed_by: ""
---

Una formula come quella di Cardano tratta i coefficienti di un polinomio come lettere. Funziona per ogni polinomio di terzo grado perché funziona per il polinomio di terzo grado i cui coefficienti sono indeterminati. Questa sezione trasforma quel polinomio, e il suo analogo di ogni grado, in un'estensione di campi, e ne calcola il gruppo di Galois.

## Le radici come indeterminate

Sia $K$ un campo e siano $t_1, \dots, t_n$ indeterminate. Scriviamo $F = K(t_1, \dots, t_n)$ per il campo delle funzioni razionali in queste indeterminate. Ricordiamo i polinomi simmetrici elementari della @def:splf-symmetric:
$$ e_1 = \sum_i t_i , \quad e_2 = \sum_{i < j} t_it_j , \quad \dots , \quad e_n = t_1t_2 \cdots t_n . $$
Sia $E = K(e_1, \dots, e_n)$, un sottocampo di $F$. Il polinomio
$$ f = (x - t_1)(x - t_2) \cdots (x - t_n) = x^n - e_1x^{n-1} + e_2x^{n-2} - \dots + (-1)^ne_n $$
ha i suoi coefficienti in $E$ e le sue radici $t_1, \dots, t_n$ in $F$. La @fig:quin-general mostra i due campi per $n = 3$.

::: figure fig:quin-general {fig=a5-quin-general width=0.9}
Il polinomio generale di terzo grado. A sinistra: il campo $F = K(t_1, t_2, t_3)$ sopra $E = K(e_1, e_2, e_3)$, di grado $3! = 6$. A destra: i sei elementi di $S_3$ agiscono su $F$ permutando $t_1, t_2, t_3$, i vertici del triangolo. Ciascun elemento fissa $e_1 = t_1 + t_2 + t_3$, $e_2 = t_1t_2 + t_1t_3 + t_2t_3$ e $e_3 = t_1t_2t_3$.
:::

Ogni $\pi \in S_n$ permuta le indeterminate e quindi determina un automorfismo dell'anello $K[t_1, \dots, t_n]$ che fissa $K$. Questo automorfismo si estende al campo delle frazioni tramite $\pi(p/q) = \pi(p)/\pi(q)$. Così $S_n$ agisce su $F$ mediante automorfismi che fissano $K$, e ciascuno di essi fissa ogni $e_i$. L'automorfismo associato a $\pi \neq 1$ sposta qualche $t_i$, quindi l'azione è fedele.

::: theorem thm:quin-general-group (Il gruppo del polinomio generale) {lean="none: Mathlib does not compute the Galois group of the general polynomial over the field of symmetric functions, and the computation is left to a later pass"}
Sia $K$ un campo, $F = K(t_1, \dots, t_n)$ ed $E = K(e_1, \dots, e_n)$. Allora:

1. $F$ è un campo di spezzamento di $f = \prod_i (x - t_i)$ su $E$;
2. $E$ è il campo fisso $F^{S_n}$, $[F : E] = n!$ e $\operatorname{Gal}(F/E) = S_n$, che agisce sulle radici $t_1, \dots, t_n$ mediante tutte le permutazioni;
3. gli $e_i$ sono algebricamente indipendenti su $K$: se $q \in K[y_1, \dots, y_n]$ e $q(e_1, \dots, e_n) = 0$, allora $q = 0$.
:::

::: proof
1. Le radici di $f$ sono $t_1, \dots, t_n$, e generano $F$ su $K$, quindi anche su $E$. Così $F$ è un campo di spezzamento di $f$ su $E$, e $[F : E] \leq n!$ per la @prop:splf-degree-bound. Il punto 2 mostra che vale l'uguaglianza.

2. Il gruppo $S_n$ agisce fedelmente su $F$, quindi è un gruppo finito di automorfismi di $F$. Sia $F^{S_n}$ il suo campo fisso. Per il teorema di Artin (@thm:ftgt-artin), $[F : F^{S_n}] = n!$ e $\operatorname{Gal}(F/F^{S_n}) = S_n$. Ciascun $e_i$ è fissato da $S_n$, quindi $E \subseteq F^{S_n}$. Per la legge della torre,
$$ n! \geq [F : E] = [F : F^{S_n}]\,[F^{S_n} : E] = n!\,[F^{S_n} : E] . $$
Quindi $[F^{S_n} : E] = 1$, cioè $E = F^{S_n}$, e $[F : E] = n!$. Allora $\operatorname{Gal}(F/E) = S_n$.

3. È l'unicità nel @thm:splf-symmetric-fundamental. Il polinomio $0 \in K[t_1, \dots, t_n]$ è simmetrico, ed è uguale sia a $0(e_1, \dots, e_n)$ sia a $q(e_1, \dots, e_n)$, quindi $q = 0$.
:::

Il punto 2 contiene un enunciato sulle funzioni razionali. Una funzione razionale in $t_1, \dots, t_n$ che non cambia per nessuna permutazione è una funzione razionale in $e_1, \dots, e_n$. Il teorema fondamentale sui polinomi simmetrici dice lo stesso per i polinomi, ed è la fonte del punto 3.

## Il polinomio generale

Il punto 3 dice che i coefficienti di $f$ si comportano come lettere indipendenti. Quindi il polinomio i cui coefficienti sono lettere ha lo stesso gruppo di Galois.

::: definition def:quin-general-polynomial (Polinomio generale)
Sia $K$ un campo e siano $s_1, \dots, s_n$ indeterminate. Il **polinomio generale** di grado $n$ su $K$ è
$$ g = x^n - s_1x^{n-1} + s_2x^{n-2} - \dots + (-1)^ns_n $$
in $K(s_1, \dots, s_n)[x]$.
:::

::: lean def:quin-general-polynomial
:::

Per il punto 3 del @thm:quin-general-group, l'applicazione di anelli $K[s_1, \dots, s_n] \to K[e_1, \dots, e_n]$ con $s_i \mapsto e_i$ è suriettiva e ha kernel 0. È un isomorfismo, quindi si estende a un isomorfismo di campi $K(s_1, \dots, s_n) \to E$ che manda $g$ in $f$. Per l'unicità del campo di spezzamento (@thm:splf-uniqueness), il polinomio generale $g$ ha gruppo di Galois $S_n$ su $K(s_1, \dots, s_n)$. Le sue radici sono $n$ elementi nuovi $t_1, \dots, t_n$, e ogni permutazione di essi è un automorfismo.

Per $n = 2$ si ritrova la formula risolutiva di secondo grado. Il campo $E(\sqrt{\Delta})$ con $\Delta = (t_1 - t_2)^2 = e_1^2 - 4e_2$ coincide con tutto $F$, poiché $t_1 = (e_1 + \sqrt\Delta)/2$. Per $n = 3$ il gruppo $S_3$ è risolubile con la catena $S_3 \supset A_3 \supset 1$, e il @thm:kumm-cubic segue questa catena.

::: pitfall pit:quin-specialize (Una specializzazione può avere un gruppo più piccolo)
Sostituendo le lettere $s_i$ con numeri il gruppo può diventare più piccolo. Il polinomio generale di secondo grado ha gruppo $S_2$, ma $x^2 - 3x + 2 = (x - 1)(x - 2)$ ha il gruppo banale su $\mathbb{Q}$. Un teorema sul polinomio generale riguarda le formule nelle lettere $s_i$, non ogni singolo polinomio con coefficienti numerici.
:::

::: check chk:quin-general
1. Per $n = 3$, scrivi $t_1^2 + t_2^2 + t_3^2$ come polinomio in $e_1, e_2, e_3$.
2. Quale sottogruppo di $S_3$ fissa $\delta = (t_1 - t_2)(t_1 - t_3)(t_2 - t_3)$? Qual è il grado di $E(\delta)$ su $E$?
3. Perché la dimostrazione del @thm:quin-general-group richiede il teorema di Artin invece del teorema fondamentale della teoria di Galois?
:::
