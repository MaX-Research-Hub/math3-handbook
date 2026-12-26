---
title: La normalizzazione di Noether
source: content/A7-commutative-algebra/06-nullstellensatz/05-nlst-normalization.md
source_hash: "c2d7c70c"
translator: agent
reviewed_by: ""
---

Questa sezione mostra che ogni algebra affine non nulla è finita su un anello di polinomi.

## Perché alcune proiezioni non funzionano

Sia $k$ algebricamente chiuso e consideriamo due curve sopra l'asse $x$.

La cuspide $y^2 = x^3$ ha anello $A = k[x, y]/(y^2 - x^3)$. L'equazione è monica in $y$, quindi ogni polinomio si può ridurre a $p(x) + q(x)y$, e $A$ è finita su $k[x]$ con base $1, y$. La proiezione $(x, y) \mapsto x$ manda la cuspide sulla retta. Sopra $x = 0$ c'è un punto, e sopra ogni $x \neq 0$ ce ne sono due se la caratteristica di $k$ non è $2$ (@fig:nlst-normalization).

::: figure fig:nlst-normalization {fig=a7-nlst-normalization width=0.6}
I punti reali della cuspide $y^2 = x^3$, proiettati sull'asse $x$. Per ogni $x > 0$ ci sono due punti reali, e per $x = 0$ ce n'è uno. Per $x < 0$ i due punti sopra $x$ non sono reali, quindi non compaiono nella figura.
:::

L'iperbole $xy = 1$ si comporta diversamente. Qui $A = k[x, 1/x]$, e $1/x$ non è intero sull'anello integralmente chiuso $k[x]$ (@prop:intx-ufd-normal). Quindi $A$ non è finita su $k[x]$, e sopra $x = 0$ non ci sono punti. Ora proiettiamo con $u = x - y$. Ponendo $x = y + u$ l'equazione diventa
$$ y^2 + uy - 1 = 0 , $$ {#eq:nlst-hyperbola}
che è monica in $y$. Quindi $A = k[u, y]$ è finita su $k[u]$, con base $1, y$, e c'è un punto sopra ogni valore di $u$ (@fig:nlst-bad-projection).

::: figure fig:nlst-bad-projection {fig=a7-nlst-bad-projection width=0.95}
Due proiezioni dell'iperbole $xy = 1$, disegnate con i suoi punti reali. A sinistra si proietta sull'asse $x$ lungo rette verticali, e nessun punto sta sopra $x = 0$. A destra la stessa curva è disegnata nelle coordinate $u = x - y$ e $y$, dove la sua equazione è $y^2 + uy - 1 = 0$. Ora esattamente due punti reali stanno sopra ogni $u$ reale.
:::

Il cambio di variabili ha reso il polinomio monico in $y$. Questo si può fare sempre.

::: lemma lem:nlst-monic (Rendere un polinomio monico)
Sia $f \in P = k[x_1, \dots, x_n]$ un polinomio non nullo, di grado totale $e$.

1. Se $k$ è infinito, esistono $c_1, \dots, c_{n-1} \in k$ tali che la sostituzione $x_i \mapsto x_i + c_i x_n$ per $i < n$, $x_n \mapsto x_n$, trasforma $f$ in $c\,x_n^e + (\text{termini di grado inferiore in } x_n)$ con una costante $c \in k$, $c \neq 0$.
2. Per ogni campo $k$, sia $r$ un intero maggiore di ogni esponente in $f$. La sostituzione $x_i \mapsto x_i + x_n^{r^i}$ per $i < n$, $x_n \mapsto x_n$, trasforma $f$ in $c\,x_n^s + (\text{termini di grado inferiore in } x_n)$ per un opportuno $s \geq 0$, con una costante $c \in k$, $c \neq 0$.
:::

::: proof
1. Sia $f_e$ la somma dei termini di $f$ di grado totale $e$. Dopo la sostituzione il grado totale è ancora al più $e$. Il coefficiente di $x_n^e$ proviene solo da $f_e$ ed è $f_e(c_1, \dots, c_{n-1}, 1)$. Il polinomio $f_e(x_1, \dots, x_{n-1}, 1)$ non è nullo, poiché monomi diversi di grado $e$ restano diversi ponendo $x_n$ uguale a $1$. Un polinomio non nullo su un campo infinito assume un valore non nullo. Questo segue per induzione sul numero delle variabili, perché un polinomio non nullo in una variabile su un dominio ha un numero finito di radici (@thm:pring-roots). Quindi possiamo scegliere i $c_i$ con $c = f_e(c_1, \dots, c_{n-1}, 1) \neq 0$.
2. Un monomio $x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ diventa un polinomio monico in $x_n$, di grado
$$ \alpha_n + \alpha_1 r + \alpha_2 r^2 + \dots + \alpha_{n-1} r^{n-1} . $$
Poiché $0 \leq \alpha_i < r$, gli esponenti $\alpha_n, \alpha_1, \dots, \alpha_{n-1}$ sono le cifre di questo numero in base $r$. Quindi monomi diversi di $f$ danno gradi diversi. Il grado massimo $s$ si presenta per un solo monomio, e il suo coefficiente in $f$ è la costante $c$.
:::

::: lean lem:nlst-monic
:::

::: algorithm alg:nlst-normalize (Un cambio lineare che rende $f$ monico in $x_n$)
Ingressi: un $f \in \mathbb{Q}[x_1, \dots, x_n]$ non nullo di grado totale $e$, con $n \leq 4$. Uscita: interi $c_1, \dots, c_{n-1}$ e il polinomio $g$ che la sostituzione $x_i \mapsto x_i + c_i x_n$ produce da $f$, con coefficiente costante in $x_n^e$.

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=normalize
e := f.Degree()
c := make([]int64, n-1)
for {
    g := f.Substitute(c)          // x_i -> x_i + c_i x_n for i < n
    if g.Lead(n, e).Sign() != 0 { // the coefficient of x_n^e, equal to f_e(c, 1)
        return c, g
    }
    next(c, int64(e)) // the next vector with entries 0, 1, ..., e
}
```
:::

Le componenti $0, 1, \dots, e$ sono sufficienti, poiché $f_e(x_1, \dots, x_{n-1}, 1)$ ha grado al più $e$ in ogni variabile. Come nel punto 1 del lemma, una scelta opportuna di queste componenti dà un valore non nullo. Per $xy - 1$ i test in `examples/A7/nullstellensatz` trovano $c_1 = 1$. La sostituzione $x \mapsto x + y$ dà $y^2 + xy - 1$, che è l'@eq:nlst-hyperbola con $x$ al posto di $u$.

## Il teorema

La **normalizzazione di Noether** ripete questo cambio di variabili finché non resta nessuna relazione.

::: theorem thm:nlst-noether-normalization (Normalizzazione di Noether)
Sia $k$ un campo infinito e $A = k[a_1, \dots, a_n]$ un'algebra affine con $A \neq 0$. Esistono elementi $y_1, \dots, y_d \in A$ con $0 \leq d \leq n$ algebricamente indipendenti su $k$, tali che $A$ è un'algebra finita sull'anello di polinomi $k[y_1, \dots, y_d]$. Gli $y_j$ si possono scegliere come combinazioni lineari di $a_1, \dots, a_n$ con coefficienti in $k$.
:::

::: proof
Procediamo per induzione su $n$. Per $n = 0$ abbiamo $A = k$ e $d = 0$. Sia $n \geq 1$. Se $a_1, \dots, a_n$ sono algebricamente indipendenti, prendiamo $y_i = a_i$ e $d = n$. Altrimenti esiste un $f \in k[x_1, \dots, x_n]$ non nullo con $f(a_1, \dots, a_n) = 0$. Non è costante, poiché $A \neq 0$. Sia $e \geq 1$ il suo grado totale. Scegliamo $c_1, \dots, c_{n-1}$ per il punto 1 del @lem:nlst-monic, e poniamo
$$ b_i = a_i - c_i a_n \quad (i < n) , \qquad A' = k[b_1, \dots, b_{n-1}] . $$
Allora $a_i = b_i + c_i a_n$, quindi
$$ 0 = f(b_1 + c_1 a_n, \dots, b_{n-1} + c_{n-1} a_n, a_n) = c\,a_n^e + (\text{termini di grado inferiore in } a_n) , $$
con coefficienti in $A'$. Dividendo per $c$ si vede che $a_n$ è intero su $A'$. Quindi $A = A'[a_n]$ è un'algebra finita su $A'$. Per induzione, $A'$ è finita su un anello di polinomi $k[y_1, \dots, y_d]$ con $d \leq n - 1$, dove gli $y_j$ sono combinazioni lineari dei $b_i$, quindi degli $a_i$. Un'algebra finita su un'algebra finita è finita, quindi $A$ è finita su $k[y_1, \dots, y_d]$.
:::

::: lean thm:nlst-noether-normalization
:::

::: proposition prop:nlst-finite-field-normalization (Normalizzazione su un campo qualsiasi)
Sia $k$ un campo qualsiasi e $A = k[a_1, \dots, a_n]$ un'algebra affine con $A \neq 0$. Esistono $y_1, \dots, y_d \in A$ con $0 \leq d \leq n$ algebricamente indipendenti su $k$, tali che $A$ è un'algebra finita su $k[y_1, \dots, y_d]$.
:::

::: proof
Ripetiamo la dimostrazione del teorema usando il punto 2 del @lem:nlst-monic. Nel passo induttivo poniamo $b_i = a_i - a_n^{r^i}$ per $i < n$. La relazione $f(a_1, \dots, a_n) = 0$ diventa un'equazione in $a_n$ con coefficienti in $A' = k[b_1, \dots, b_{n-1}]$ e un coefficiente direttore costante non nullo $c$. Il suo grado $s$ in $a_n$ è positivo, poiché $c \neq 0$ in $A$. Il resto non cambia, tranne che gli $y_j$ sono polinomi negli $a_i$ e non necessariamente lineari.
:::

::: lean prop:nlst-finite-field-normalization
:::

::: example ex:nlst-f2 (Nessuna normalizzazione lineare su $\mathbb{F}_2$)
Sia $A = \mathbb{F}_2[x, y]/(xy(x + y))$, l'anello di tre rette per l'origine. Supponiamo che $A$ sia finita su $\mathbb{F}_2[y_1, \dots, y_d]$ con $y_j$ combinazioni lineari di $x$ e $y$ algebricamente indipendenti. Allora $d \neq 0$, poiché $A$ non è un insieme finito. E $d \neq 2$, perché allora $x$ e $y$ sarebbero algebricamente indipendenti in $A$. Quindi $d = 1$, e $y_1$ è uno tra $x$, $y$, $x + y$. Questi tre sono tutte le combinazioni lineari non nulle su $\mathbb{F}_2$. Poiché $y_1$ divide $xy(x + y)$, l'anello $A/(y_1)$ è $\mathbb{F}_2[x, y]/(y_1)$, un anello di polinomi in una variabile. Ma $A/(y_1)$ è un'algebra finita su $\mathbb{F}_2[y_1]/(y_1) = \mathbb{F}_2$, una contraddizione. La proposizione trova una normalizzazione con $y_1 = x + y^3$, per esempio. Qui $r = 3$ è maggiore di ogni esponente di $x^2 y + x y^2$, e $\mathbb{F}_2[x, y] = \mathbb{F}_2[y_1, y]$.
:::

## Il significato geometrico

::: proposition prop:nlst-projection (Proiezioni finite)
Sia $k$ un campo algebricamente chiuso e $X \subseteq k^n$ una varietà affine non vuota. Esistono forme lineari $\ell_1, \dots, \ell_d$ in $x_1, \dots, x_n$ tali che l'applicazione
$$ \pi : X \to k^d , \qquad \pi(a) = (\ell_1(a), \dots, \ell_d(a)) $$
sia suriettiva, e ogni punto di $k^d$ abbia solo un numero finito di preimmagini.
:::

::: proof
Il campo $k$ è infinito: se fosse finito, $1 + \prod_{c \in k}(x - c)$ non avrebbe radici in $k$, contro la @def:aclo-closed. Per il @thm:nlst-noether-normalization, $A = k[X]$ è finita su un anello di polinomi $P' = k[y_1, \dots, y_d]$, dove $y_j$ è la classe di una forma lineare $\ell_j$. Sia $b \in k^d$, e sia $\mathfrak{n}_b \subseteq P'$ il suo ideale massimale. I punti $a \in X$ sono gli ideali massimali di $A$, e l'ideale massimale di $a$ interseca $P'$ nei polinomi che si annullano in $\pi(a)$. Quindi i punti sopra $b$ sono gli ideali massimali di $A$ che stanno sopra $\mathfrak{n}_b$. Per il @thm:intx-lying-over esiste un primo di $A$ sopra $\mathfrak{n}_b$, ed è massimale per la @prop:intx-field. Quindi $\pi$ è suriettiva. Gli ideali massimali sopra $\mathfrak{n}_b$ sono gli ideali massimali di $A/\mathfrak{n}_b A$. Questo quoziente è un'algebra finita su $P'/\mathfrak{n}_b = k$, quindi ha solo un numero finito di ideali massimali, per la @prop:nart-finite-algebra.
:::

::: lean prop:nlst-projection
:::

::: check chk:nlst-normalization
1. $k[x, y]/(y^2 - x^3)$ è finita su $k[y]$? Se lo è, dai una base.
2. Trova un cambio lineare di variabili che renda $x^2 y + x y^2 + 1$ monico in $y$ su $\mathbb{Q}$.
3. Trova una normalizzazione di Noether di $k[x, y]/(x^2 - x)$. Quanti punti stanno sopra ogni punto di $k^d$?
:::
