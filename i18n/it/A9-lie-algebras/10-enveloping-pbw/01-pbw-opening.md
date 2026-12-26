---
title: Un'algebra associativa dietro L
source: content/A9-lie-algebras/10-enveloping-pbw/01-pbw-opening.md
source_hash: "59bd469b"
translator: agent
reviewed_by: ""
---

## Una regola per tutti i moduli

Un modulo $V$ su un'algebra di Lie $L$ determina un'applicazione lineare $\rho \colon L \to \operatorname{End}(V)$ che soddisfa una regola:
$$ \rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x) \qquad (x, y \in L) . $$ {#eq:pbw-rule}
Il primo membro usa la parentesi di $L$. Il secondo membro usa il prodotto di $\operatorname{End}(V)$, e questo prodotto non esiste in $L$.

Nel Capitolo 2 abbiamo calcolato con questi prodotti in continuazione. La regola $ef = fe + h$ vale su ogni modulo di $\mathfrak{sl}_2$. Lo stesso vale per $[e, f^k] = kf^{k-1}(h - k + 1)$ (@lem:sltw-commutation), e $c = ef + fe + \tfrac12 h^2$ commuta con $e$, $h$ e $f$ su ogni modulo (@prop:sltw-c-central). Nessuna di queste dimostrazioni ha guardato il modulo. Hanno usato solo le parentesi e la legge associativa. Si tratta quindi di calcoli in un'algebra, in cui $e$, $h$ e $f$ sono simboli e le uniche regole sono quelle imposte dalle parentesi.

## L'algebra con questa regola

Costruiamo questa algebra. Partiamo dall'algebra tensoriale $T(L)$ (@def:talg-tensor-algebra). In essa possiamo moltiplicare liberamente elementi di $L$, e nessuna regola li lega. Per il @thm:talg-universal l'applicazione lineare $\rho$ si estende a un omomorfismo di algebre $T(L) \to \operatorname{End}(V)$. Per l'@eq:pbw-rule questo omomorfismo manda in $0$ ciascuno degli elementi
$$ x \otimes y - y \otimes x - [x, y] \qquad (x, y \in L) $$ {#eq:pbw-relators}
Quindi manda in $0$ l'ideale $J$ che essi generano. Il quoziente $U(L) = T(L)/J$ agisce su $V$, per ogni modulo $V$.

Se tutte le parentesi sono $0$, gli elementi nell'@eq:pbw-relators sono $x \otimes y - y \otimes x$. Allora il quoziente è l'algebra simmetrica $S(L)$ (@def:talg-symmetric-algebra). Per una base $x_1, \dots, x_n$ di $L$ è l'algebra dei polinomi in $n$ variabili. In generale $U(L)$ è una versione deformata dei polinomi: scambiare due lettere produce una parentesi.

::: example ex:pbw-affine (L'algebra con $[x, y] = y$)
Sia $L$ l'algebra di Lie con base $x, y$ con $[x, y] = y$. In $U(L)$ si ha $xy = yx + y = y(x + 1)$. Quindi $x$ attraversa $y$ e diventa $x + 1$:
$$ x\, y^b = y^b (x + b), \qquad g(x)\, y^b = y^b g(x + b) $$ {#eq:pbw-affine}
per ogni polinomio $g$. Per esempio $x^2y = y(x + 1)^2 = yx^2 + 2yx + y$. Per l'@eq:pbw-affine ogni prodotto delle lettere $x$ e $y$ è una combinazione dei monomi $y^b x^a$.
:::

## Quanto è grande?

L'esempio lascia aperta una domanda. I monomi $y^bx^a$ sono linearmente indipendenti in $U(L)$? L'ideale $J$ è grande: contiene $u(x \otimes y - y \otimes x - [x, y])v$ per tutti $u, v \in T(L)$. I suoi elementi potrebbero combinarsi in una relazione di basso grado che nessuno si aspetta. Una relazione di grado $1$ sarebbe il caso peggiore, perché allora qualche $x \neq 0$ di $L$ sarebbe $0$ in $U(L)$, e agirebbe come $0$ su ogni modulo.

Questo accade effettivamente quando la parentesi non è una parentesi di Lie.

::: example ex:pbw-no-jacobi (L'identità di Jacobi è necessaria)
Sia $M$ lo spazio con base $x, y, z$, con la parentesi bilineare alternante data da $[x, y] = x$, $[y, z] = 0$ e $[z, x] = y$. La somma di Jacobi è
$$ [x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0 + [y, y] + [z, x] = y , $$
quindi $M$ non è un'algebra di Lie. Sia $A$ il quoziente di $T(M)$ per gli elementi @eq:pbw-relators. In un'algebra associativa il commutatore soddisfa l'identità di Jacobi. Quindi l'immagine di $y$ in $A$ è $0$. Allora anche l'immagine di $x = [x, y]$ è $0$. Lo spazio $M$ di dimensione $3$ si riduce alla retta di $z$, e $A = k[z]$.
:::

Quindi la dimensione del quoziente dipende dall'identità di Jacobi. Il resto del capitolo pone due domande. L'algebra $L$ è contenuta in $U(L)$? Qual è una base di $U(L)$? La Sezione 10.4 risponde a entrambe: per un'algebra di Lie non compare mai nessuna relazione inattesa.

::: check chk:pbw-opening
1. Sia $L$ come nell'@ex:pbw-affine. Scrivi $xyx$ e $x^2y^2$ come combinazioni dei monomi $y^bx^a$.
2. Quale algebra è $U(L)$ per l'algebra di Lie $L = k$ di dimensione $1$?
3. Nell'@ex:pbw-no-jacobi, trova un'applicazione lineare non nulla $\rho \colon M \to k$ che soddisfa l'@eq:pbw-rule.
:::
