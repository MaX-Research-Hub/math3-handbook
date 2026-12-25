---
title: "Predicati ricorsivi primitivi"
source: content/F5-computability/03-primitive-recursion/03-prec-predicates.md
source_hash: "af1d6c44"
translator: agent
reviewed_by: ""
---

Un test, come «$x$ è primo?», è una funzione con valori $0$ e $1$. Il Capitolo 1 ha chiamato decidibile un insieme quando la sua funzione indicatrice è calcolabile (@def:rgm-decidable). Questa sezione chiede quali test siano ricorsivi primitivi e scopre che i test abituali della teoria dei numeri lo sono, insieme a una forma limitata di ricerca.

::: definition def:prec-bounded-minimization (Predicato ricorsivo primitivo, minimizzazione limitata)
Un predicato $P \subseteq \mathbb{N}^k$ è un **predicato ricorsivo primitivo** quando la sua funzione indicatrice $\chi_P$, con $\chi_P(x) = 1$ quando $P(x)$ vale e $\chi_P(x) = 0$ altrimenti, è ricorsiva primitiva.

Per un predicato $P \subseteq \mathbb{N}^{k + 1}$, la **minimizzazione limitata** di $P$ è la funzione
$$ \mu y \le z \, [P(x, y)] = \begin{cases} \text{il più piccolo } y \le z \text{ con } P(x, y) & \text{se esiste,} \\ z + 1 & \text{altrimenti,} \end{cases} $$
rispetto ai $k + 1$ argomenti $x$ e $z$.
:::

::: lean def:prec-bounded-minimization
:::

La minimizzazione limitata è una ricerca che si ferma al massimo a $z$, quindi ha sempre un valore. Il valore $z + 1$ segnala che la ricerca è fallita. Il Capitolo 4 elimina il limite, e allora una ricerca può durare per sempre.

## Le regole di chiusura

::: theorem thm:prec-closure (Regole di chiusura) {lean="none: the proof is long and is left to a later pass"}
Siano $f \colon \mathbb{N}^{k + 1} \to \mathbb{N}$ e $b \colon \mathbb{N}^k \to \mathbb{N}$ funzioni ricorsive primitive, e siano $P, Q$ predicati ricorsivi primitivi.

1. La somma limitata $\sum_{y < z} f(x, y)$ e il prodotto limitato $\prod_{y < z} f(x, y)$ sono funzioni ricorsive primitive di $x$ e $z$.
2. I predicati $\neg P$, $P \wedge Q$ e $P \vee Q$, e le relazioni $x = y$, $x < y$ e $x \le y$, sono ricorsivi primitivi.
3. I predicati $\exists y < z \, P(x, y)$ e $\forall y < z \, P(x, y)$ di $x$ e $z$ sono ricorsivi primitivi, e lo sono anche le forme con $y \le z$.
4. Definizione per casi: se $P_1, \dots, P_n \subseteq \mathbb{N}^k$ sono predicati ricorsivi primitivi, di cui esattamente uno è soddisfatto da ogni $x$, e $f_1, \dots, f_n$ sono ricorsive primitive, allora la funzione uguale a $f_i(x)$ quando $P_i(x)$ vale è ricorsiva primitiva.
5. La minimizzazione limitata $\mu y \le z \, [P(x, y)]$ è ricorsiva primitiva, e lo è anche $x \mapsto \mu y \le b(x) \, [P(x, y)]$.
:::

::: proof
1. Sia $s(x, z) = \sum_{y < z} f(x, y)$. Allora $s(x, 0) = 0$ e $s(x, z + 1) = s(x, z) + f(x, z)$, una ricorsione primitiva. Il prodotto è analogo con $1$ come valore iniziale e un prodotto nel passo.
2. $\chi_{\neg P} = 1 \mathbin{\dot -} \chi_P$, $\chi_{P \wedge Q} = \chi_P \cdot \chi_Q$, e $P \vee Q$ è $\neg(\neg P \wedge \neg Q)$. La relazione $x = y$ ha come funzione indicatrice $\overline{\operatorname{sg}}(|x - y|)$, la relazione $x < y$ ha la funzione indicatrice $\operatorname{sg}(y \mathbin{\dot -} x)$, e $x \le y$ è $x < y \vee x = y$. Tutte queste sono composizioni di funzioni della @prop:prec-arithmetic.
3. $\exists y < z \, P(x, y)$ ha come funzione indicatrice $\operatorname{sg}\bigl(\sum_{y < z} \chi_P(x, y)\bigr)$, e $\forall y < z \, P(x, y)$ ha come funzione indicatrice $\prod_{y < z} \chi_P(x, y)$. Per $y \le z$, si sostituisce $z$ con $z + 1$.
4. La funzione è $\sum_{i = 1}^{n} f_i(x) \cdot \chi_{P_i}(x)$, poiché $\chi_{P_i}(x)$ vale $1$ per l'unico $i$ con $P_i(x)$ e $0$ per gli altri.
5. Affermiamo che
$$ \mu y \le z \, [P(x, y)] = \sum_{w \le z} \prod_{y \le w} \bigl(1 \mathbin{\dot -} \chi_P(x, y)\bigr). $$ {#eq:prec-mu-sum}
Il prodotto per $w$ vale $1$ quando nessun $y \le w$ soddisfa $P(x, y)$, e $0$ altrimenti. Se $y_0$ è il più piccolo $y \le z$ con $P(x, y)$, il prodotto vale $1$ esattamente per $w < y_0$, quindi la somma è $y_0$. Se non esiste un tale $y$, ogni prodotto vale $1$ e la somma è $z + 1$. Per i punti 1 e 2, il membro di destra è ricorsivo primitivo. Per il limite $b(x)$, si compone con $b$.
:::

Le regole ci permettono di scrivere definizioni ricorsive primitive nel linguaggio della matematica quotidiana: connettivi, quantificatori limitati, casi e «il più piccolo $y$ entro un limite tale che». Le formule limitate di F2 (@def:pa-delta-zero) sono costruite dalle formule atomiche $s = t$ e $s < t$ mediante i connettivi e i quantificatori limitati $\exists y < t$ e $\forall y < t$. Un termine $t$ dell'aritmetica denota una composizione di $0$, del successore, $+$ e $\cdot$, quindi è ricorsivo primitivo, e un limite $t$ è un limite ricorsivo primitivo $b(x)$. Perciò, per i punti 2 e 3, ogni insieme che una formula limitata definisce in $\mathbb{N}$ è un predicato ricorsivo primitivo.

## Divisione e primi

Per $d \ge 1$, il quoziente e il resto della divisione di $x$ per $d$ sono
$$ \operatorname{quot}(x, d) = \mu q \le x \, [\, x < (q + 1) \cdot d \,], \qquad \operatorname{rem}(x, d) = x \mathbin{\dot -} d \cdot \operatorname{quot}(x, d), $$
poiché $q = \operatorname{quot}(x, d)$ è il più piccolo $q$ con $x < (q + 1)d$, ed è al massimo $x$. Per $d = 0$ queste formule danno $x + 1$ e $x$; qualsiasi scelta fissa andrebbe bene. Con esse, $d \ge 1$ divide $x$ esattamente quando $\operatorname{rem}(x, d) = 0$.

::: proposition prop:prec-nth-prime (Primi) {lean="none: Mathlib has no proof that the n-th prime is primitive recursive"}
Le seguenti sono ricorsive primitive:

1. il predicato «$x$ è primo»;
2. la funzione $n \mapsto p_n$, dove $p_0 = 2$, $p_1 = 3$, $p_2 = 5, \dots$ elenca i primi in ordine crescente;
3. l'esponente $\operatorname{ex}(p, x)$ di $p$ in $x$, il più grande $e$ tale che $p^e$ divida $x$, per $p \ge 2$ e $x \ge 1$, e $0$ quando $x = 0$ o $p \le 1$.
:::

::: proof
1. $x$ è primo esattamente quando $x \ge 2$ e $\forall d < x \, [\, d \le 1 \vee \operatorname{rem}(x, d) \ne 0 \,]$. Questo è un quantificatore limitato su predicati ricorsivi primitivi.
2. Sia $p$ primo. Ogni primo $q \le p$ divide $p!$, quindi lascia resto $1$ in $p! + 1$. Il numero $p! + 1 \ge 2$ ha un fattore primo, che non è uno di quelli, quindi è un primo più grande di $p$ e al massimo $p! + 1$. Quindi il primo successivo a $p$ è
$$ \operatorname{next}(p) = \mu y \le p! + 1 \, [\, y > p \wedge y \text{ primo} \,], $$
una minimizzazione limitata con un limite ricorsivo primitivo. Allora $p_0 = 2$ e $p_{n + 1} = \operatorname{next}(p_n)$, la ricorsione $\operatorname{Rec}(2, g)$ con $g(n, p) = \operatorname{next}(p)$.
3. Per $p \ge 2$ e $x \ge 1$, si ha $p^e > e$, quindi $p^{x + 1}$ non divide $x$, e l'esponente è al massimo $x$. Quindi $\operatorname{ex}(p, x) = \mu e \le x \, [\, \operatorname{rem}(x, p^{e + 1}) \ne 0 \,]$, e una definizione a casi assegna il valore $0$ quando $x = 0$ o $p \le 1$.
:::

La @fig:prec-bounded rappresenta la ricerca di $\operatorname{next}(7)$. Il limite $7! + 1 = 5041$ è ben oltre la risposta $11$, ma il limite deve solo esistere: la ricerca si ferma alla prima occorrenza.

::: figure fig:prec-bounded {fig=f5-prec-bounded width=1.0}
La minimizzazione limitata $\mu y \le 7! + 1 \, [\, y > 7 \wedge y \text{ primo} \,]$ come scansione di $y = 0, 1, 2, \dots$. I primi $2$, $3$, $5$ e $7$ non superano il test $y > 7$, i numeri $8$, $9$ e $10$ non sono primi, e la scansione si ferma a $11$. La scansione raggiungerebbe il limite $5041 = 71^2$ soltanto se ogni $y$ più piccolo fallisse; il suo fattore primo $71$ è maggiore di $7$, come promette la dimostrazione della @prop:prec-nth-prime.
:::

## I codici sono ricorsivi primitivi

Il Capitolo 1 ha codificato una coppia con $\pi(m, n) = T(m + n) + n$ (@eq:rgm-pairing), e una sequenza finita con
$$ \operatorname{code}() = 0, \qquad \operatorname{code}(a_1, \dots, a_k) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_k)), $$
con la lunghezza $\operatorname{lh}(z)$ e gli elementi $\operatorname{entry}(z, i)$ (@thm:rgm-sequence-coding). Il Capitolo 1 ha dimostrato che queste funzioni sono calcolabili. Sono anche ricorsive primitive, il che è ciò di cui hanno bisogno il Capitolo 4 e il Capitolo 9.

::: proposition prop:prec-coding (La codifica è ricorsiva primitiva) {lean="none: the proof needs the n-th prime as a primitive recursive function, which this library has not stated yet"}
L'accoppiamento $\pi$, le sue componenti $\pi_1$ e $\pi_2$, la funzione $\operatorname{cons}(a, z) = 1 + \pi(a, z)$, le funzioni $(a_1, \dots, a_k) \mapsto \operatorname{code}(a_1, \dots, a_k)$ per ogni $k \ge 1$, la lunghezza $\operatorname{lh}$ e gli elementi $\operatorname{entry}$ sono ricorsivi primitivi.
:::

::: proof
$T(d) = \operatorname{quot}(d(d + 1), 2)$, quindi $\pi$ è ricorsiva primitiva. Poiché $T(m + n) \ge m + n$, sia $m$ che $n$ sono al massimo $\pi(m, n)$. Perciò
$$ \pi_1(z) = \mu m \le z \, [\, \exists n \le z \;\, \pi(m, n) = z \,], \qquad \pi_2(z) = \mu n \le z \, [\, \exists m \le z \;\, \pi(m, n) = z \,]. $$
Allora $\operatorname{cons}$ è una composizione, e $\operatorname{code}(a_1, \dots, a_k) = \operatorname{cons}(a_1, \operatorname{cons}(a_2, \dots \operatorname{cons}(a_k, 0) \dots))$ è una composizione di $k$ copie di $\operatorname{cons}$.

Per la decodifica, sia $\operatorname{hd}(z) = \pi_1(z \mathbin{\dot -} 1)$ e $\operatorname{tl}(z) = \pi_2(z \mathbin{\dot -} 1)$. Se $z = \operatorname{code}(a_1, \dots, a_k)$ con $k \ge 1$, allora $z - 1 = \pi(a_1, \operatorname{code}(a_2, \dots, a_k))$, quindi $\operatorname{hd}(z) = a_1$ e $\operatorname{tl}(z) = \operatorname{code}(a_2, \dots, a_k)$. Sia $\operatorname{tl}^{(i)}$ l'applicazione di $\operatorname{tl}$ $i$ volte, definita per ricorsione primitiva da $t(z, 0) = z$, $t(z, i + 1) = \operatorname{tl}(t(z, i))$. Per $i < k$, $\operatorname{tl}^{(i)}(z)$ è il codice della sequenza non vuota $(a_{i + 1}, \dots, a_k)$, che è almeno $1$, e $\operatorname{tl}^{(k)}(z) = 0$. Poiché $\operatorname{cons}(a, w) > w$, il codice $z$ è almeno $k$. Quindi
$$ \operatorname{lh}(z) = \mu i \le z \, [\, \operatorname{tl}^{(i)}(z) = 0 \,], $$
e $\operatorname{entry}(z, i)$ è $\operatorname{hd}(\operatorname{tl}^{(i - 1)}(z))$ quando $1 \le i \le \operatorname{lh}(z)$ e $0$ altrimenti, una definizione a casi.
:::

F2 ha numerato le formule dell'aritmetica (@def:inc-godel-number) e ha verificato mediante cicli limitati se un numero codifica una formula o una derivazione. I suoi codici sono prodotti di potenze di primi, con i primi contati da $p_1 = 2$ come nel Capitolo 1, una posizione più tardi rispetto a qui. Con il @thm:prec-closure, la @prop:prec-nth-prime e la @prop:prec-coding, ciascuna di queste verifiche è un predicato ricorsivo primitivo. Questa è la forma in cui Gödel l'ha usata, e il Capitolo 9 vi torna.

::: check chk:prec-predicates
1. Calcola $\mu y \le 10 \, [\, y^2 > 30 \,]$ e $\mu y \le 4 \, [\, y^2 > 30 \,]$.
2. Usa l'@eq:prec-mu-sum per calcolare $\mu y \le 3 \, [\, y \ge 2 \,]$ come somma di prodotti.
3. Calcola $\pi_1(7)$, $\pi_2(7)$ e $\operatorname{lh}(z)$ per $z = \operatorname{code}(1, 0)$.
:::
