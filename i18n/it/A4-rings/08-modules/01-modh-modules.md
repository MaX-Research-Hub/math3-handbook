---
title: Moduli
source: content/A4-rings/08-modules/01-modh-modules.md
source_hash: "ca0ed92a"
translator: agent
reviewed_by: ""
---

In questo capitolo $R$ è un anello commutativo con $1$. La maggior parte delle definizioni funziona per un anello non commutativo, con un po' di attenzione al lato su cui agisce $R$. Le note in fondo al capitolo dicono dove è necessaria questa attenzione.

## La definizione

::: definition def:modh-module (Modulo)
Sia $R$ un anello commutativo. Un **modulo** su $R$, o un $R$-modulo, è un gruppo abeliano $(M, +)$ con un prodotto $R \times M \to M$, scritto $(r, m) \mapsto rm$, tale che per ogni $r, s \in R$ e $m, n \in M$:

1. $r(m + n) = rm + rn$;
2. $(r + s)m = rm + sm$;
3. $(rs)m = r(sm)$;
4. $1m = m$.
:::

::: lean def:modh-module
:::

Questi sono gli assiomi di uno spazio vettoriale, con il campo sostituito da un anello. Gli elementi di $R$ sono gli *scalari*. Le regole dei segni seguono dagli assiomi, come avviene per gli spazi vettoriali.

::: proposition prop:modh-signs (Regole dei segni)
In un $R$-modulo $M$, per ogni $r \in R$ e $m \in M$: $0m = 0$, $r0 = 0$, $(-r)m = -(rm)$ e $(-1)m = -m$.
:::

::: proof
Per l'assioma 2, $0m = (0 + 0)m = 0m + 0m$, e aggiungendo $-(0m)$ a entrambi i membri si ottiene $0m = 0$. Allo stesso modo l'assioma 1 dà $r0 = r0 + r0$, quindi $r0 = 0$. Poi $rm + (-r)m = (r + (-r))m = 0m = 0$, quindi $(-r)m = -(rm)$. Prendiamo $r = 1$ e usiamo l'assioma 4 per ottenere $(-1)m = -m$.
:::

::: lean prop:modh-signs
:::

## Esempi

::: example ex:modh-examples (Moduli ovunque)
1. Uno spazio vettoriale su un campo $F$ è un $F$-modulo, e un $F$-modulo è uno spazio vettoriale. Le definizioni coincidono.
2. L'anello $R$ è un $R$-modulo, con il prodotto di $R$ come prodotto per scalari. Lo è anche $R^n$, l'insieme delle colonne $(r_1, \dots, r_n)$, con la somma e il prodotto per scalari componente per componente.
3. Un ideale $I$ di $R$ è un $R$-modulo: è chiuso rispetto alle somme, e $ra \in I$ per $r \in R$ e $a \in I$. L'anello quoziente $R/I$ è un $R$-modulo, con $r(a + I) = ra + I$.
4. Se $\varphi: R \to S$ è un omomorfismo di anelli, allora ogni $S$-modulo $M$ è un $R$-modulo, con $rm = \varphi(r) m$. Quindi un $S$-modulo è anche un modulo su ogni sottoanello di $S$, e un modulo su $R/I$ è anche un modulo su $R$.
5. L'insieme delle funzioni da un insieme $X$ a $R$ è un $R$-modulo, con $(f + g)(x) = f(x) + g(x)$ e $(rf)(x) = r f(x)$.
:::

La seconda famiglia di esempi è quella dei gruppi abeliani. Sia $A$ un gruppo abeliano, scritto con $+$. Per un intero $n$ e $a \in A$ poniamo $na = a + \dots + a$ ($n$ termini) quando $n > 0$, $0a = 0$, e $na = -((-n)a)$ quando $n < 0$. Queste sono le potenze $a^n$ di A3, scritte in notazione additiva.

::: proposition prop:modh-abelian-z (I gruppi abeliani sono i moduli sugli interi)
Ogni gruppo abeliano $A$ è un $\mathbb{Z}$-modulo, con $na$ come sopra, e questo è l'unico prodotto $\mathbb{Z} \times A \to A$ che rende $A$ un $\mathbb{Z}$-modulo.
:::

::: proof
I quattro assiomi sono le leggi dei multipli: $n(a + b) = na + nb$ poiché $A$ è abeliano, $(n + k)a = na + ka$, $(nk)a = n(ka)$ e $1a = a$. Per l'unicità, supponiamo che $(n, a) \mapsto n * a$ sia un altro prodotto di questo tipo. Gli assiomi 4 e 2 danno $1 * a = a$ e $(n + 1) * a = n * a + a$, quindi per induzione $n * a = na$ per $n \geq 0$. Per la @prop:modh-signs, $(-n) * a = -(n * a) = -(na)$, quindi $n * a = na$ per ogni $n$.
:::

::: lean prop:modh-abelian-z
:::

Quindi un $\mathbb{Z}$-modulo non è altro che un gruppo abeliano. Tutto ciò che questo capitolo dimostra sui moduli vale per i gruppi abeliani, e A3, Capitolo 8 è il caso $R = \mathbb{Z}$ del Capitolo 9.

La terza famiglia proviene da A2, Capitolo 7. Sia $T$ un operatore lineare su uno spazio vettoriale $V$ su un campo $F$. Per un polinomio $f \in F[x]$ poniamo $f \cdot v = f(T) v$. Questo rende $V$ un $F[x]$-modulo, scritto $V_T$ (@def:rcf-module-of-operator). Gli assiomi valgono poiché $(fg)(T) = f(T) g(T)$ e $(f + g)(T) = f(T) + g(T)$. Le costanti agiscono come scalari, e $x$ agisce come $T$.

::: example ex:modh-rotation (La rotazione come modulo)
Sia $T$ la rotazione di $\mathbb{R}^2$ di un angolo retto, $T(a, b) = (-b, a)$. In $V_T$ la variabile $x$ agisce con $x \cdot v = Tv$, quindi $x^2 \cdot v = T^2 v = -v$ e $(x^2 + 1) \cdot v = 0$ per ogni $v$. Per esempio $(x + 2) \cdot (1, 0) = T(1, 0) + 2(1, 0) = (2, 1)$. La @fig:modh-operator disegna l'azione di $x$ su alcuni vettori.
:::

::: figure fig:modh-operator {fig=a4-modh-operator width=0.6}
Il piano come modulo $V_T$ su $\mathbb{R}[x]$, per la rotazione $T$ di un angolo retto. Ogni freccia va da un vettore $v$ a $x \cdot v = Tv$. Quattro passi riportano ogni vettore al punto di partenza, e $x^2 + 1$ manda ogni vettore a $0$.
:::

Il modulo $V_T$ ha più struttura dello spazio vettoriale $V$. Un sottospazio di $V$ è un sottomodulo di $V_T$ solo quando $T$ lo manda in sé stesso, come mostra la sezione seguente. La rotazione non manda in sé nessuna retta per $0$, quindi $V_T$ ha come sottomoduli solo $0$ e $V$.

## Omomorfismi

::: definition def:modh-homomorphism (Omomorfismo di moduli)
Siano $M$ e $N$ due $R$-moduli. Un **omomorfismo di moduli** $\varphi: M \to N$, o un'applicazione $R$-lineare, è un'applicazione tale che
$$ \varphi(m + m') = \varphi(m) + \varphi(m') \quad\text{e}\quad \varphi(rm) = r \varphi(m) $$
per ogni $m, m' \in M$ e $r \in R$. Un omomorfismo che è una biiezione è un *isomorfismo*, e $M \cong N$ significa che ne esiste uno.
:::

::: lean def:modh-homomorphism
:::

L'inversa di un isomorfismo è un omomorfismo, con la stessa breve dimostrazione che vale per le applicazioni lineari. La composizione di omomorfismi è un omomorfismo.

::: example ex:modh-homomorphisms (Omomorfismi nelle tre famiglie)
1. Su un campo $F$, gli omomorfismi sono le applicazioni lineari di A1.
2. Su $\mathbb{Z}$, un omomorfismo è un omomorfismo di gruppi abeliani. Ogni omomorfismo di gruppi $\varphi$ soddisfa $\varphi(na) = n\varphi(a)$, poiché $\varphi$ conserva le somme e gli opposti. Quindi la seconda condizione è automatica.
3. Su $F[x]$, un omomorfismo $L: V_T \to W_S$ è un'applicazione lineare con $L(x \cdot v) = x \cdot L(v)$, cioè $LT = SL$. Allora $L f(T) = f(S) L$ per ogni polinomio $f$. Quindi $V_T \cong W_S$ esattamente quando $S = LTL^{-1}$ per un'applicazione lineare invertibile $L$. Per le matrici quadrate, questo dice che $V_A \cong V_B$ esattamente quando $A$ e $B$ sono simili.
4. Per $r \in R$, l'applicazione $m \mapsto rm$ è un omomorfismo $M \to M$. Qui serve che $R$ sia commutativo: $r(sm) = (rs)m = (sr)m = s(rm)$.
:::

Il punto 3 è l'idea alla base di A2, Capitolo 7. Classificare gli operatori a meno di similitudine significa classificare i $F[x]$-moduli $V_T$ a meno di isomorfismo. Il Capitolo 10 lo fa con la teoria del Capitolo 9.

::: check chk:modh-modules
1. $\mathbb{Z}$ è un modulo su $\mathbb{Q}$, con il prodotto di $\mathbb{Q}$? $\mathbb{Q}$ è un modulo su $\mathbb{Z}$?
2. In $\mathbb{Z}/6$ come $\mathbb{Z}$-modulo, calcola $4 \cdot 5$ e $(-2) \cdot 3$.
3. Sia $T(a, b) = (b, 0)$ su $\mathbb{R}^2$. In $V_T$, calcola $(x^2 + 3x + 1) \cdot (1, 2)$.
4. L'applicazione $\mathbb{Z} \to \mathbb{Z}$, $n \mapsto n + 1$, è un omomorfismo? E $n \mapsto 3n$?
:::
