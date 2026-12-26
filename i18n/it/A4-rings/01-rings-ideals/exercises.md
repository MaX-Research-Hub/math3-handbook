---
title: Esercizi
source: content/A4-rings/01-rings-ideals/exercises.md
source_hash: "8671bd0a"
translator: agent
reviewed_by: ""
---

::: exercise exr:rng-z18 {level=1}
Nell'anello $\mathbb{Z}/18$:

1. elenca gli elementi invertibili con le loro inverse;
2. elenca i divisori dello zero e per ciascuno trova un $b$ non nullo tale che $ab = 0$;
3. elenca gli elementi nilpotenti e gli idempotenti.
:::

::: exercise exr:rng-subring-sets {level=1}
Quali di questi insieme sono sottogruppi? Motiva ogni risposta.

1. $\{a + b\sqrt{2} : a, b \in \mathbb{Q}\}$ in $\mathbb{R}$.
2. I razionali $a/b$ con $b$ dispari, in $\mathbb{Q}$.
3. I polinomi $f$ con $f(0) = 0$, in $\mathbb{R}[x]$.
4. I polinomi $f$ con $f'(0) = 0$, in $\mathbb{R}[x]$.
5. Le matrici $\begin{bmatrix} a & 2b \\ 2c & d \end{bmatrix}$ con $a, b, c, d \in \mathbb{Z}$, in $M_2(\mathbb{Z})$.
:::

::: exercise exr:rng-kernel-product {level=1}
Sia $\varphi : \mathbb{Z} \to \mathbb{Z}/6 \times \mathbb{Z}/4$ che manda $a$ in $(a \bmod 6, a \bmod 4)$. Dimostra che $\varphi$ è un omomorfismo di anelli e trova il suo nucleo. Quanti elementi ha la sua immagine? $\varphi$ è suriettivo?
:::

::: exercise exr:rng-square-of-sum {level=1}
Trova due matrici $A$ e $B$ in $M_2(\mathbb{Z})$ tali che $(A + B)^2 \neq A^2 + 2AB + B^2$. Dimostra che in ogni anello $(a + b)^2 = a^2 + 2ab + b^2$ esattamente quando $ab = ba$.
:::

::: exercise exr:rng-nilpotents-zn {level=2}
Sia $n \geq 2$ e scrivi $n = p_1^{e_1} \cdots p_r^{e_r}$ con primi distinti $p_i$.

1. Dimostra che $a$ è nilpotente in $\mathbb{Z}/n$ esattamente quando $p_1 p_2 \cdots p_r$ divide $a$.
2. Deduci che $\mathbb{Z}/n$ ha $n/(p_1 \cdots p_r)$ elementi nilpotenti. Verifica con la @fig:rng-nilpotent.
3. Dimostra che un elemento nilpotente $a$ soddisfa $a^e = 0$, dove $e$ è il più grande tra $e_1, \dots, e_r$, e che $e \leq n$.
:::

::: exercise exr:rng-complement-idempotent {level=2}
Sia $e$ un elemento idempotente di un anello $R$.

1. Dimostra che $1 - e$ è idempotente e che $e(1 - e) = (1 - e)e = 0$.
2. Accoppia gli idempotenti di $\mathbb{Z}/12$, $\mathbb{Z}/36$ e $\mathbb{Z}/72$ nella @fig:rng-nilpotent come $e$ e $1 - e$.
3. Sia $R$ commutativo. Dimostra che $a \mapsto (ae, a(1 - e))$ è un'applicazione biiettiva $R \to Re \times R(1 - e)$ che rispetta somme e prodotti. Qui $Re = \{ae : a \in R\}$ è un anello con identità $e$.
:::

::: exercise exr:rng-gaussian-units {level=2}
Per $z = a + bi$ in $\mathbb{Z}[i]$, poni $N(z) = a^2 + b^2 = z\bar z$.

1. Dimostra che $N(zw) = N(z)N(w)$.
2. Dimostra che $z$ è un elemento invertibile di $\mathbb{Z}[i]$ esattamente quando $N(z) = 1$.
3. Deduci che $\mathbb{Z}[i]^{\times} = \{1, -1, i, -i\}$ e che questo gruppo è ciclico di ordine $4$.
:::

::: exercise exr:rng-finite-domain {level=2}
Sia $R$ un anello commutativo finito con $1 \neq 0$ e senza divisori dello zero. Dimostra che $R$ è un campo. (Suggerimento: per $a \neq 0$, l'applicazione $x \mapsto ax$ da $R$ a $R$ è iniettiva.) Fai un esempio che mostri che la parola «finito» è necessaria.
:::

::: exercise exr:rng-ideals-zn {level=2}
Sia $n \geq 1$ e sia $\pi : \mathbb{Z} \to \mathbb{Z}/n$ la riduzione.

1. Sia $I$ un ideale di $\mathbb{Z}/n$. Dimostra che $J = \{a \in \mathbb{Z} : \pi(a) \in I\}$ è un ideale di $\mathbb{Z}$ che contiene $n\mathbb{Z}$.
2. Deduci che $I = (d)$ per un divisore positivo $d$ di $n$, e che $d$ è unico.
3. Elenca gli ideali di $\mathbb{Z}/30$ e disegnali come nella @fig:rng-ideal-lattice.
:::

::: exercise exr:rng-nilpotent-unit {level=3}
Sia $a$ un elemento nilpotente di un anello $R$.

1. Dimostra che $1 + a$ e $1 - a$ sono elementi invertibili. (Suggerimento: pensa alla serie geometrica.)
2. Sia $R$ commutativo e sia $u$ un elemento invertibile. Dimostra che $u + a$ è invertibile.
3. Trova l'inverso di $1 + 6$ in $\mathbb{Z}/72$ usando il punto 1, e l'inversa di $I_3 + N$ in $M_3(\mathbb{R})$, dove $N$ ha $1$ nelle posizioni $(1, 2)$ e $(2, 3)$ e $0$ altrove.
4. Dimostra con un esempio in $M_2(\mathbb{R})$ che il punto 2 non vale senza commutatività.
:::

::: exercise exr:rng-matrix-ideals {level=3}
Dimostra la @prop:rng-matrix-ideals per ogni $n \geq 1$. Poi mostra che per un anello commutativo $R$, gli ideali bilateri di $M_n(R)$ sono gli insiemi $M_n(I)$ di matrici con elementi in un ideale $I$ di $R$. Quali sono gli ideali bilateri di $M_2(\mathbb{Z})$?
:::

::: exercise exr:rng-boolean {level=3}
Un anello $R$ è booleano quando $a^2 = a$ per ogni $a$ in $R$, come nell'anello dei sottoinsiemi di un insieme.

1. Dimostra che $a + a = 0$ per ogni $a$ in un anello booleano. (Suggerimento: sviluppa $(a + a)^2$.)
2. Dimostra che un anello booleano è commutativo. (Suggerimento: sviluppa $(a + b)^2$.)
3. Dimostra che un anello booleano senza divisori dello zero è $\mathbb{Z}/2$.
:::

::: exercise exr:rng-gaussian-to-z5 {level=3}
Sia $m \geq 2$.

1. Dimostra che un omomorfismo di anelli $\varphi : \mathbb{Z}[i] \to \mathbb{Z}/m$ è determinato da $x = \varphi(i)$, e che $x^2 = -1$ in $\mathbb{Z}/m$.
2. Viceversa, sia $x^2 = -1$ in $\mathbb{Z}/m$. Dimostra che $a + bi \mapsto a + bx \bmod m$ è un omomorfismo di anelli.
3. Trova tutti gli omomorfismi di anelli $\mathbb{Z}[i] \to \mathbb{Z}/5$, $\mathbb{Z}[i] \to \mathbb{Z}/3$ e $\mathbb{Z}[i] \to \mathbb{Z}/13$.
:::

::: exercise exr:rng-quaternions-division {level=3}
Per i quaternioni $p$ e $q$, mostra che $\overline{pq} = \bar q \bar p$ e $q\bar q = \bar q q = N(q)$, dove $N(q) = a^2 + b^2 + c^2 + d^2$ per $q = a + bi + cj + dk$. Deduci che $N(pq) = N(p)N(q)$ e che $\mathbb{H}$ è un anello a divisione. Trova l'inverso di $1 + i + j + k$.
:::

::: exercise exr:rng-hamilton {level=4 source=hamilton1844}
Hamilton scrisse le sue regole per le unità $i$, $j$ e $k$ come $i^2 = j^2 = k^2 = ijk = -1$.

1. Supponiamo che il prodotto dei quaternioni sia associativo e che $\pm 1$ commutino con $i$, $j$ e $k$. Dalle quattro equazioni, deduci $ij = k$, $jk = i$, $ki = j$ e $ji = -k$, $kj = -i$, $ik = -j$.
2. Dimostra che $(bi + cj + dk)^2 = -(b^2 + c^2 + d^2)$. Deduci che il polinomio $x^2 + 1$ ha infinite radici in $\mathbb{H}$. Perché ciò non può accadere in un campo?
3. Usa $N(pq) = N(p)N(q)$ per mostrare che un prodotto di due somme di quattro quadrati di interi è una somma di quattro quadrati di interi.
4. Hamilton tentò inizialmente di moltiplicare terne $a + bi + cj$. Mostra che non esiste un prodotto su $\mathbb{R}^3$ che lo renda un anello a divisione con $\mathbb{R}$ come sottoanello centrale e con $i^2 = -1$. (Suggerimento: per $ij = x + yi + zj$, moltiplica a sinistra per $i$ e confronta i coefficienti.)
:::

::: exercise exr:rng-wedderburn {level=4 source=witt1931}
Il teorema di Wedderburn afferma che un anello a divisione finito $D$ è commutativo. La dimostrazione di Witt usa l'equazione delle classi di A3 (@thm:act-class-equation). Sia $Z$ il centro di $D$.

1. Mostra che $Z$ è un campo, con $q$ elementi per un certo $q \geq 2$. Mostra che $D$ è uno spazio vettoriale su $Z$, così che $|D| = q^n$ per un certo $n \geq 1$.
2. Per $a$ in $D$, mostra che $C(a) = \{x \in D : xa = ax\}$ è un anello a divisione che contiene $Z$, con $q^d$ elementi per un certo $d$ che divide $n$.
3. Scrivi l'equazione delle classi del gruppo $D^{\times}$ come $q^n - 1 = (q - 1) + \sum_a (q^n - 1)/(q^{d_a} - 1)$, una somma sui rappresentanti delle classi con più di un elemento, con $d_a < n$.
4. Sia $\Phi_n(x) = \prod (x - \zeta)$ sui numeri complessi $\zeta$ di ordine esattamente $n$ in $\mathbb{C}^{\times}$. Ammetti che $\Phi_n$ ha coefficienti interi, e che $x^n - 1 = \prod_{e \mid n} \Phi_e(x)$. Mostra che l'intero $\Phi_n(q)$ divide $q - 1$.
5. Mostra che $|\Phi_n(q)| > q - 1$ quando $n \geq 2$, e concludi che $n = 1$ e $D = Z$.
:::

::: exercise exr:rng-classify-compute {level=2 compute=true}
Usa il pacchetto `zn` dell'@alg:rng-classify.

1. Per ogni $n \leq 100$, conta gli elementi invertibili, i divisori dello zero, i nilpotenti e gli idempotenti di $\mathbb{Z}/n$. Confronta i conti con la @prop:rng-zn-unit-or-zero-divisor, con l'@exr:rng-nilpotents-zn e con la regola che $\mathbb{Z}/n$ ha $2^r$ idempotenti quando $n$ ha $r$ fattori primi distinti.
2. Quali $n \leq 100$ danno il maggior numero di nilpotenti, e quali il maggior numero di idempotenti?
3. Per quali $n \leq 100$ ci sono più divisori dello zero che elementi invertibili? Descrivi questi $n$ e dimostra la tua descrizione.
:::

## Parliamone

- Gli interi formano un anello con pochi elementi invertibili e senza divisori dello zero, mentre $\mathbb{Z}/12$ ne ha molti di entrambi i tipi. Discuti con un amico perché la riduzione modulo $n$ fa comparire divisori dello zero e perché un $n$ primo non ne produce nessuno.
- Spiega a un amico che conosce i gruppi perché un omomorfismo di anelli deve mandare $1$ in $1$, usando come esempio l'applicazione $a \mapsto (a, 0)$. Chiedigli se un omomorfismo di gruppi richieda una regola analoga.
- Gli ideali non sono sottoanelli e l'unico ideale che contiene $1$ è l'anello intero. Ragiona sul perché il nucleo, e non l'immagine, sia il modello giusto di un ideale.
- Un piccolo progetto: disegna gli ideali di $\mathbb{Z}/n$ per vari $n$, come nella @fig:rng-ideal-lattice. Per quali $n$ gli ideali formano una catena e per quali $n$ formano lo schema dei sottoinsiemi di un insieme?
