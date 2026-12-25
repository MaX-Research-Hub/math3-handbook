---
title: Il problema
source: content/F5-computability/13-hilberts-tenth-problem/01-mrdp-problem.md
source_hash: "7b5795e1"
translator: agent
reviewed_by: ""
---

Questa sezione espone il problema di Hilbert, fissa le incognite come variabili in $\mathbb{N}$ e definisce gli insiemi descritti da equazioni polinomiali.

## La domanda di Hilbert

Il decimo dei problemi che Hilbert pose a Parigi nel 1900 riguarda un'equazione diofantea con un numero qualsiasi di incognite e coefficienti interi [@hilbert1902b]. Hilbert chiese «un processo secondo cui si possa determinare con un numero finito di operazioni se l'equazione è risolvibile in interi razionali». In nostre parole, voleva un algoritmo che, preso in ingresso un polinomio $p(x_1, \dots, x_k)$ a coefficienti interi stabilisca se $p = 0$ ha una soluzione in $\mathbb{Z}^k$. Hilbert si aspettava una risposta positiva; una risposta negativa richiede la nozione di algoritmo dei Capitoli da 1 a 6.

In questo capitolo ogni polinomio ha coefficienti interi e le incognite variano in $\mathbb{N}$, salvo diversa indicazione. Le due versioni del problema sono equivalenti. L'equazione $p = 0$ ha una soluzione in $\mathbb{Z}$ esattamente quando il prodotto dei $2^k$ polinomi $p(\pm x_1, \dots, \pm x_k)$ ha uno zero in $\mathbb{N}$. Viceversa, $p = 0$ ha una soluzione in $\mathbb{N}$ esattamente quando $p(y_1^2 + z_1^2 + u_1^2 + v_1^2, \dots) = 0$ ne ha una in $\mathbb{Z}$, poiché le somme di quattro quadrati sono i numeri naturali (@thm:sqs-four-squares). Quindi un metodo per una versione fornisce un metodo per l'altra.

## Insiemi diofantei

::: definition def:mrdp-diophantine (Insieme diofanteo)
Un insieme $S \subseteq \mathbb{N}^n$ è un **insieme diofanteo** se esiste un polinomio $p(a_1, \dots, a_n, x_1, \dots, x_k)$ a coefficienti interi tale che per ogni $a \in \mathbb{N}^n$
$$ a \in S \iff p(a, x) = 0 \text{ per qualche } x \in \mathbb{N}^k . $$
Per $n \ge 2$ diciamo anche relazione diofantea. Gli $a_i$ sono i parametri e gli $x_j$ le incognite.
:::

::: lean def:mrdp-diophantine
:::

Quattro esempi, con incognite in $\mathbb{N}$:

1. $a$ è composto se e solo se $a = (x_1 + 2)(x_2 + 2)$ per opportuni $x_1, x_2$.
2. $a \le b$ se e solo se $a + x_1 = b$, e $a < b$ se e solo se $a + x_1 + 1 = b$, per un certo $x_1$.
3. $a \mid b$ se e solo se $b = a x_1$ per un certo $x_1$.
4. $a$ non è un quadrato se e solo se $x_1^2 < a < (x_1 + 1)^2$ per un certo $x_1$, cioè $a = x_1^2 + x_2 + 1$ e $(x_1 + 1)^2 = a + x_3 + 1$ per opportuni $x_1, x_2, x_3$.

L'ultimo esempio usa due equazioni. Su $\mathbb{N}$, come su $\mathbb{Z}$, le equazioni $p = 0$ e $q = 0$ valgono insieme esattamente quando $p^2 + q^2 = 0$. La @fig:mrdp-examples mostra il primo esempio.

::: figure fig:mrdp-examples {fig=f5-mrdp-examples width=1.0}
I composti come valori di $(x_1 + 2)(x_2 + 2)$. A sinistra: il valore in ogni punto $(x_1, x_2)$ con $x_1, x_2 \le 6$. A destra: i numeri fino a $40$, dove sono segnati i valori assunti nei punti con $x_1, x_2 \le 18$. Sono esattamente i composti, poiché ogni composto fino a $40$ ha una coppia di fattori con entrambi i fattori compresi tra $2$ e $20$.
:::

::: proposition prop:mrdp-closure (Proprietà di chiusura)
1. Se $R, S \subseteq \mathbb{N}^n$ sono diofantei, anche $R \cap S$ e $R \cup S$ lo sono.
2. Se $R \subseteq \mathbb{N}^{n + 1}$ è diofanteo, anche la sua proiezione $\{ a : (a, y) \in R \text{ per qualche } y \}$ lo è.
3. Se $R \subseteq \mathbb{N}^m$ è diofanteo e $q_1, \dots, q_m$ sono polinomi in $a_1, \dots, a_n$ a coefficienti naturali, allora $\{ a : (q_1(a), \dots, q_m(a)) \in R \}$ è diofanteo.
:::

::: proof
Sia $R$ definito da $p(a, x) = 0$ e $S$ da $q(a, z) = 0$, con incognite disgiunte. Allora $p^2 + q^2 = 0$ definisce $R \cap S$, poiché una somma di quadrati è $0$ solo quando ogni quadrato lo è, e $pq = 0$ definisce $R \cup S$. Per la parte 2, si consideri $y$ come incognita. Per la parte 3, si ponga $q_i(a)$ al posto dell'$i$-esimo parametro di $p$.
:::

::: lean prop:mrdp-closure
:::

Quindi un elenco di equazioni e condizioni come $a < b$ e $a \mid b$, combinate con «e» e «o» e precedute da un «esiste», definisce una relazione diofantea.

## Un'equazione di grado quattro

Il grado si può ridurre fino a un massimo di $4$. Scrivi $p = p^+ - p^-$, con $p^+$ e $p^-$ a coefficienti naturali. Calcola $p^+$ e $p^-$ passo per passo con $+$ e $\cdot$, e assegna a ogni valore intermedio una nuova incognita $u$, con un'equazione $u = v + w$, $u = v w$ oppure $u = c$ di grado al massimo $2$. Aggiungi l'equazione che afferma che le due incognite finali sono uguali. Queste equazioni valgono esattamente quando le nuove incognite hanno i valori previsti e $p = 0$. La somma dei loro quadrati ha grado al massimo $4$.

::: check chk:mrdp-problem
1. Scrivi come insiemi diofantei l'insieme dei numeri pari e quello dei numeri $a \equiv 1 \pmod 3$.
2. Dimostra che $\{ (a, b) : a \ne b \}$ è diofanteo.
3. Perché il primo esempio usa $x_1 + 2$ e non $x_1$?
:::
