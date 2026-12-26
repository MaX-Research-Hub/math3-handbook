---
title: Domini d'integrità
source: content/A4-rings/03-domains-fractions/01-idom-domains.md
source_hash: "9f4d87e7"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}$, se $3a = 3b$ allora $a = b$: puoi cancellare il fattore $3$. In $\mathbb{Z}/6$ non puoi, poiché $3 \cdot 1 = 3 \cdot 3 = 3 \cdot 5 = 3$. Il motivo è un divisore dello zero: $3 \cdot 2 = 0$ in $\mathbb{Z}/6$. Questa sezione introduce gli anelli in cui la cancellazione funziona.

## Domini

::: definition def:idom-domain (Dominio d'integrità)
Un **dominio d'integrità** è un anello commutativo $R$ con $1 \neq 0$ che non ha divisori dello zero. Quindi per ogni $a$ e $b$ in $R$, se $ab = 0$ allora $a = 0$ oppure $b = 0$.
:::

::: lean def:idom-domain
:::

Spesso diciamo semplicemente «dominio», come nel Capitolo 2. La condizione $1 \neq 0$ esclude l'anello nullo, nello stesso modo in cui il numero $1$ non è primo. Equivalentemente, per il @thm:rquo-prime-maximal, un anello commutativo $R$ è un dominio esattamente quando il suo ideale $(0)$ è un [[prime-ideal|ideale primo]].

::: example ex:idom-domains (Domini e anelli che non lo sono)
1. L'anello $\mathbb{Z}$ è un dominio: il prodotto di due interi non nulli è non nullo.
2. Ogni campo $F$ è un dominio. Se $ab = 0$ e $a \neq 0$, allora $b = a^{-1}ab = a^{-1}0 = 0$.
3. Un sottoanello di un dominio è un dominio. Un divisore dello zero del sottoanello sarebbe un divisore dello zero dell'anello più grande. Quindi ogni sottoanello di un campo è un dominio, per esempio $\mathbb{Z}[i]$ in $\mathbb{C}$ e $\mathbb{Z}[\sqrt 2]$ in $\mathbb{R}$.
4. L'anello $\mathbb{Z}/6$ non è un dominio, poiché $2 \cdot 3 = 0$. L'anello $\mathbb{Z} \times \mathbb{Z}$ non è un dominio, poiché $(1, 0)(0, 1) = (0, 0)$.
5. L'anello $C[0, 1]$ delle funzioni continue non è un dominio. Sia $f$ la funzione uguale a $0$ su $[0, \tfrac12]$ e $g$ la funzione uguale a $0$ su $[\tfrac12, 1]$, con $f(1) = g(0) = 1$, entrambe lineari a tratti. Allora $fg = 0$.
6. L'anello delle matrici $M_2(\mathbb{R})$ non è un dominio. Non è commutativo e ha divisori dello zero come $E_{12}E_{12} = 0$.
:::

Gli anelli di polinomi forniscono una vasta famiglia di domini. Sia $R$ un dominio e siano $f = a_m x^m + \dots + a_0$ e $g = b_n x^n + \dots + b_0$ polinomi non nulli in $R[x]$ con $a_m \neq 0$ e $b_n \neq 0$. Il termine di grado più alto di $fg$ è $a_m b_n x^{m + n}$, e $a_m b_n \neq 0$. Quindi $fg \neq 0$, e
$$ \deg(fg) = \deg f + \deg g . $$
Quindi $R[x]$ è un dominio quando $R$ è un dominio. In particolare, $\mathbb{Z}[x]$ e $F[x]$ per un campo $F$ sono domini. Su un anello con divisori dello zero la regola sui gradi non vale: in $(\mathbb{Z}/4)[x]$, $(2x + 1)^2 = 4x^2 + 4x + 1 = 1$.

## Cancellazione

::: proposition prop:idom-cancellation (Cancellazione)
Sia $R$ un anello commutativo con $1 \neq 0$. Allora $R$ è un dominio esattamente quando vale la cancellazione in $R$: per ogni $a$, $b$ e $c$ in $R$ con $c \neq 0$, se $ac = bc$ allora $a = b$.
:::

::: proof
Sia $R$ un dominio e sia $ac = bc$ con $c \neq 0$. Allora $(a - b)c = 0$, quindi $a - b = 0$ e $a = b$. Viceversa, supponiamo che valga la cancellazione e sia $ab = 0$ con $a \neq 0$. Allora $ba = 0 \cdot a$, e cancellando $a$ si ottiene $b = 0$.
:::

::: lean prop:idom-cancellation
:::

In altre parole, $R$ è un dominio esattamente quando l'applicazione $x \mapsto cx$ da $R$ a $R$ è iniettiva per ogni $c \neq 0$. La @fig:idom-cancellation mostra questa applicazione per $c = 3$ in $\mathbb{Z}/6$ e in $\mathbb{Z}/7$.

::: figure fig:idom-cancellation {fig=a4-idom-cancellation width=0.85}
L'applicazione $x \mapsto 3x$, dalla riga superiore alla riga inferiore. A sinistra: in $\mathbb{Z}/6$ l'applicazione è tre a uno. Le frecce da $1$, $3$ e $5$ arrivano tutte a $3$, quindi il fattore $3$ non si può cancellare, e quattro elementi in basso non ricevono alcuna freccia. A destra: in $\mathbb{Z}/7$ l'applicazione è una permutazione.
:::

::: proposition prop:idom-zn-domain (Quando Z/n è un dominio)
Sia $n \geq 2$. L'anello $\mathbb{Z}/n$ è un dominio esattamente quando $n$ è primo.
:::

::: proof
Se $n = ab$ con $1 < a, b < n$, allora $a \neq 0$ e $b \neq 0$ in $\mathbb{Z}/n$, ma $ab = 0$. Quindi $\mathbb{Z}/n$ non è un dominio. Sia $n = p$ primo e sia $ab = 0$ in $\mathbb{Z}/p$. Allora $p$ divide l'intero $ab$, quindi $p$ divide $a$ oppure $b$ per il lemma di Euclide (@thm:euclid-lemma). Quindi $a = 0$ oppure $b = 0$ in $\mathbb{Z}/p$.
:::

::: lean prop:idom-zn-domain
:::

Il Capitolo 2 ha dimostrato di più: $\mathbb{Z}/p$ è un campo (@cor:rquo-zn-field). Il teorema seguente spiega perché deve essere così. Un dominio finito non ha spazio per elementi senza inverso.

::: theorem thm:idom-finite-domain-field (Un dominio finito è un campo)
Ogni dominio d'integrità finito è un campo.
:::

::: proof
Sia $R$ un dominio finito e sia $a \neq 0$ in $R$. L'applicazione $x \mapsto ax$ da $R$ a $R$ è iniettiva per la @prop:idom-cancellation. Un'applicazione iniettiva da un insieme finito a sé stesso è suriettiva. Quindi esiste un $x$ tale che $ax = 1$, e anche $xa = 1$, poiché $R$ è commutativo. Quindi ogni elemento non nullo è un elemento invertibile e $R$ è un campo.
:::

::: lean thm:idom-finite-domain-field
:::

Questo è l'@exr:rng-finite-domain del Capitolo 1. La dimostrazione non determina l'inverso: mostra solo che l'inverso esiste. In $\mathbb{Z}/7$ l'applicazione $x \mapsto 3x$ della @fig:idom-cancellation raggiunge $1$ in $x = 5$, quindi $3^{-1} = 5$. L'aggettivo «finito» è necessario: $\mathbb{Z}$ e $F[x]$ sono domini infiniti che non sono campi.

::: example ex:idom-finite-domains (Domini finiti)
1. Ogni sottoanello finito di un campo è un campo. Per esempio, l'insieme $\{0, 1, \alpha, 1 + \alpha\}$ con $\alpha^2 = \alpha + 1$ in un campo dove $1 + 1 = 0$ è chiuso rispetto a somme e prodotti, quindi è un campo con quattro elementi, il campo $\mathbb{F}_4$ dell'@ex:rquo-f4.
2. Sia $P$ un ideale primo di un anello commutativo finito $R$. Allora $R/P$ è un dominio finito per il @thm:rquo-prime-maximal, quindi è un campo e $P$ è massimale. Quindi in un anello commutativo finito gli ideali primi e gli ideali massimali coincidono.
3. L'anello $\mathbb{Z}[i]/(3)$ ha $9$ elementi. Il Capitolo 2 lo ha identificato con il campo $\mathbb{F}_9$ (@ex:rquo-f9). Il @thm:idom-finite-domain-field fornisce una seconda dimostrazione che è un campo, una volta che si sa che non ha divisori dello zero.
:::

## Radici dei polinomi

In un dominio, un polinomio non ha più radici del suo grado. In altri anelli può averne più: in $\mathbb{Z}/8$, il polinomio $x^2 - 1$ ha le quattro radici $1, 3, 5, 7$, poiché $3^2 = 9$, $5^2 = 25$ e $7^2 = 49$ sono tutti congrui a $1$ modulo $8$.

::: proposition prop:idom-roots (Radici in un dominio)
Sia $R$ un dominio e sia $f \in R[x]$ un polinomio non nullo di grado $n$. Allora $f$ ha al più $n$ radici in $R$.
:::

::: proof
Osserviamo prima che per ogni $r$ in $R$ esiste un $q$ in $R[x]$ tale che $f(x) = (x - r)q(x) + f(r)$. Infatti $f(x) - f(r)$ è una somma di termini $a_k(x^k - r^k)$, e $x^k - r^k = (x - r)(x^{k-1} + x^{k-2}r + \dots + r^{k-1})$. Dimostriamo l'enunciato per induzione su $n$. Per $n = 0$, $f$ è una costante non nulla, senza radici. Sia $n \geq 1$ e sia $r$ una radice. Allora $f = (x - r)q$, e $\deg q = n - 1$ per la regola del grado. Se $s \neq r$ è un'altra radice, allora $(s - r)q(s) = 0$ con $s - r \neq 0$, quindi $q(s) = 0$. Per induzione $q$ ha al più $n - 1$ radici, quindi $f$ ne ha al più $n$.
:::

::: lean prop:idom-roots
:::

La @sec:idom-frobenius usa questo risultato per determinare gli elementi fissati dall'applicazione di Frobenius.

::: check chk:idom-domains
1. Quali di questi anelli sono domini: $\mathbb{Z}/9$, $\mathbb{Z}/11$, $\mathbb{Z}[x]/(x^2)$ e $\mathbb{Q} \times \mathbb{Q}$?
2. Trova $a$, $b$ e $c \neq 0$ in $\mathbb{Z}/12$ tali che $ac = bc$ e $a \neq b$.
3. Usa l'applicazione $x \mapsto 4x$ per trovare l'inverso di $4$ in $\mathbb{Z}/11$.
4. Trova le radici di $x^2 + x$ in $\mathbb{Z}/6$. Perché ciò non contraddice la @prop:idom-roots?
:::
