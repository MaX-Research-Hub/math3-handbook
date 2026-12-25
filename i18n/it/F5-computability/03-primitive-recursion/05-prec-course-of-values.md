---
title: "Ricorsione sul decorso dei valori"
source: content/F5-computability/03-primitive-recursion/05-prec-course-of-values.md
source_hash: "78263ce2"
translator: agent
reviewed_by: ""
---

Lo schema dell'@eq:prec-schema dà $h(x, y + 1)$ a partire dal singolo valore $h(x, y)$. Molte ricorsioni guardano più indietro. I numeri di Fibonacci usano due valori precedenti, e i numeri di Catalan di D1 usano tutti i valori precedenti. Questa sezione mostra che tali ricorsioni restano dentro la classe: i codici del Capitolo 1 impacchettano molti valori in uno, e una ricorsione primitiva trasporta il pacchetto.

## Più funzioni insieme

Più funzioni possono essere definite insieme, ogni passo usando gli ultimi valori di tutte. Siano $f_1, \dots, f_n \colon \mathbb{N}^k \to \mathbb{N}$ e $g_1, \dots, g_n \colon \mathbb{N}^{k + 1 + n} \to \mathbb{N}$ ricorsive primitive, e sia
$$ h_j(x, 0) = f_j(x), \qquad h_j(x, y + 1) = g_j\bigl(x, y, h_1(x, y), \dots, h_n(x, y)\bigr) \quad (1 \le j \le n). $$
Allora ogni $h_j$ è ricorsiva primitiva. Infatti $H(x, y) = \operatorname{code}(h_1(x, y), \dots, h_n(x, y))$ soddisfa
$$ H(x, 0) = \operatorname{code}(f_1(x), \dots, f_n(x)), \qquad H(x, y + 1) = \operatorname{code}\bigl(g_1(x, y, e_1, \dots, e_n), \dots, g_n(x, y, e_1, \dots, e_n)\bigr), $$
con $e_i = \operatorname{entry}(H(x, y), i)$. Questa è una ricorsione primitiva per la @prop:prec-coding, e $h_j(x, y) = \operatorname{entry}(H(x, y), j)$. La dimostrazione del @thm:prec-loop usava lo stesso strumento per i registri di un ciclo.

I numeri di Fibonacci $F_0 = 0$, $F_1 = 1$, $F_{y + 2} = F_{y + 1} + F_y$ si ottengono così, come la coppia $a(y) = F_y$ e $b(y) = F_{y + 1}$:
$$ a(0) = 0, \quad b(0) = 1, \qquad a(y + 1) = b(y), \quad b(y + 1) = a(y) + b(y). $$
Il ciclo conserva gli ultimi due valori, come fa un programma, e richiede $y$ passi, mentre la chiamata ricorsiva di F1 per $F_y$ richiedeva un numero di chiamate che cresce come $F_y$.

## Tutti i valori precedenti

Per $h \colon \mathbb{N}^{k + 1} \to \mathbb{N}$, la *storia* di $h$ in $(x, y)$ è il codice di tutti i suoi valori precedenti, dal più recente al più antico:
$$ \overline{h}(x, y) = \operatorname{code}\bigl(h(x, y - 1), h(x, y - 2), \dots, h(x, 0)\bigr), $$
con $\overline{h}(x, 0) = \operatorname{code}() = 0$. Allora $\operatorname{entry}(\overline{h}(x, y), i) = h(x, y - i)$ per $1 \le i \le y$. Una definizione in cui $h(x, y)$ è dato da $x$, $y$ e $\overline{h}(x, y)$ è una definizione per **ricorsione sul decorso dei valori**. Per induzione forte su $y$ essa definisce al massimo una funzione, e la dimostrazione qui sotto mostra che ne definisce esattamente una.

::: proposition prop:prec-course-of-values (Ricorsione sul decorso dei valori) {lean="none: the proof needs the coding of sequences, which this library has not stated yet"}
Sia $g \colon \mathbb{N}^{k + 2} \to \mathbb{N}$ ricorsiva primitiva, e sia $h \colon \mathbb{N}^{k + 1} \to \mathbb{N}$ tale che
$$ h(x, y) = g\bigl(x, y, \overline{h}(x, y)\bigr) $$ {#eq:prec-course-of-values}
per tutti $x$ e $y$. Allora $h$ è ricorsiva primitiva. Lo stesso vale senza $x$, per $g \colon \mathbb{N}^2 \to \mathbb{N}$ e $h \colon \mathbb{N} \to \mathbb{N}$.
:::

::: proof
La storia cresce di un valore alla volta, inserito in testa:
$$ \overline{h}(x, 0) = 0, \qquad \overline{h}(x, y + 1) = \operatorname{cons}\bigl(h(x, y), \overline{h}(x, y)\bigr) = \operatorname{cons}\bigl(g(x, y, \overline{h}(x, y)), \overline{h}(x, y)\bigr). $$
La seconda equazione vale perché $\operatorname{code}(a_1, a_2, \dots, a_m) = \operatorname{cons}(a_1, \operatorname{code}(a_2, \dots, a_m))$. Il membro di destra è una funzione ricorsiva primitiva di $x$, $y$ e $\overline{h}(x, y)$, quindi $\overline{h}$ è definita per ricorsione primitiva ed è ricorsiva primitiva. Allora $h(x, y) = g(x, y, \overline{h}(x, y))$ è una composizione. Senza $x$, la ricorsione è $\operatorname{Rec}(0, \cdot)$.
:::

L'ordine con il valore più recente in testa rende il passo un singolo $\operatorname{cons}$. Con il valore più antico in testa, il passo dovrebbe inserire il nuovo valore in coda, il che è anch'esso ricorsivo primitivo ma richiede una dimostrazione più lunga.

Come esempio, i numeri di Catalan $C_0 = 1$ e $C_{y} = \sum_{i < y} C_i \, C_{y - 1 - i}$ per $y \ge 1$ contano gli alberi binari con $y$ nodi (D1, @def:catalan-number). Qui $C_i = \operatorname{entry}(\overline{C}(y), y - i)$ per $i < y$. Quindi il passo è
$$ g(y, z) = \begin{cases} 1 & \text{se } y = 0, \\ \sum_{i < y} \operatorname{entry}(z, y - i) \cdot \operatorname{entry}(z, i + 1) & \text{se } y \ge 1, \end{cases} $$
dato che $C_{y - 1 - i} = \operatorname{entry}(\overline{C}(y), i + 1)$. Si tratta di una somma limitata e di una definizione a casi, quindi $y \mapsto C_y$ è ricorsiva primitiva per la @prop:prec-course-of-values. I valori sono $1, 1, 2, 5, 14, 42, \dots$.

## Che cosa manca ancora

Ogni ricorsione di questo capitolo finora ricorre su un singolo argomento e scende fino a $0$ in un numero di passi noto in anticipo. Una ricorsione su due argomenti alla volta, in cui il valore in $(m + 1, n + 1)$ chiama la funzione in un punto il cui secondo argomento è a sua volta un valore della funzione, è di un altro genere. La sezione successiva mostra che una tale ricorsione annidata può uscire dalla classe.

::: check chk:prec-course-of-values
1. Scrivi $\overline{h}(3)$ per i numeri di Fibonacci $h(y) = F_y$, prima come lista e poi come $\operatorname{cons}$ applicato tre volte a $0$.
2. Definisci $h(0) = 1$ e $h(y) = h(0) + h(1) + \dots + h(y - 1)$ per $y \ge 1$. Scrivi il passo $g$ dell'@eq:prec-course-of-values e calcola $h(4)$.
3. Perché $\operatorname{entry}(\overline{h}(x, y), i) = h(x, y - i)$ solo per $1 \le i \le y$? Che cosa vale per $i > y$?
:::
