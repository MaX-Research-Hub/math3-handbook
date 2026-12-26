---
title: Esercizi
source: content/A6-modules/03-projective-modules/exercises.md
source_hash: "9832885e"
translator: agent
reviewed_by: ""
---

::: exercise exr:proj-z2-z4 {level=1}
Sia $R = \mathbb{Z}/4$ e sia $p: R \to \mathbb{Z}/2$ la riduzione $n \mapsto n \bmod 2$, un omomorfismo di $R$-moduli su $\mathbb{Z}/2$.

1. Dimostra che $\ker p = 2R = \{0, 2\}$ e che $2R \cong \mathbb{Z}/2$ come $R$-moduli.
2. Dimostra che $p$ non ha sezione: non esiste alcun omomorfismo $s: \mathbb{Z}/2 \to R$ con $ps = \mathrm{id}$. (Suggerimento: $s(1)$ deve soddisfare $2s(1) = 0$.)
3. Deduci che $\mathbb{Z}/2$ non è proiettivo su $\mathbb{Z}/4$, benché sia un sottomodulo del modulo libero $R$.
:::

::: exercise exr:proj-z2-z6 {level=1}
1. Su $R = \mathbb{Z}/6$, trova una sezione della riduzione $R \to \mathbb{Z}/2$ e dimostra che $\mathbb{Z}/2$ è un $R$-modulo proiettivo.
2. Su $R = \mathbb{Z}/12$, dimostra che $9$ è idempotente e che $9R \cong \mathbb{Z}/4$. $\mathbb{Z}/4$ è proiettivo su $\mathbb{Z}/12$?
3. $\mathbb{Z}/2$ è proiettivo su $\mathbb{Z}/12$?
:::

::: exercise exr:proj-zn-not-projective {level=1}
Sia $n \geq 2$. Dimostra in tre modi che $\mathbb{Z}/n$ non è un $\mathbb{Z}$-modulo proiettivo.

1. Con la forma 2 del @thm:proj-equivalent, con la successione $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$.
2. Con il @thm:proj-pid-free.
3. Con la definizione: dimostra che l'identità di $\mathbb{Z}/n$ non si solleva attraverso $\mathbb{Z} \to \mathbb{Z}/n$, poiché ogni omomorfismo $\mathbb{Z}/n \to \mathbb{Z}$ è $0$.
:::

::: exercise exr:proj-trace-rank {level=1}
Sia $e = \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & 3 \\ 0 & 0 & 0 \end{pmatrix}$, che agisce sulle colonne $\mathbb{Q}^3$.

1. Verifica che $e^2 = e$ e trova la traccia e il rango di $e$.
2. Trova l'immagine e il nucleo di $e$.
3. Trova una $g$ invertibile tale che $g^{-1}eg = \operatorname{diag}(1, 1, 0)$.
4. Riduci gli elementi di $e$ modulo $2$. Il risultato è idempotente su $\mathbb{F}_2$? Quali sono la sua traccia e il suo rango in questo caso?
:::

::: exercise exr:proj-sum-projective {level=1}
1. Su $R = \mathbb{Z}/6$, dimostra che $3R \oplus 4R$ è libero, benché nessuno dei due addendi sia libero.
2. Su $\mathbb{Z}$, dimostra che $\mathbb{Z} \oplus \mathbb{Z}/2$ non è proiettivo.
3. Su $S = M_2(k)$, dimostra che $V \oplus V$ è libero di rango $1$, dove $V = k^2$ è il modulo delle colonne.
:::

::: exercise exr:proj-rank-one-q {level=2}
Sia $e = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in M_2(\mathbb{Q})$.

1. Dimostra che $e$ è idempotente di rango $1$ esattamente quando $d = 1 - a$ e $a(1 - a) = bc$. (Suggerimento: usa la @prop:proj-trace-rank e l'identità $e^2 - (\operatorname{tr} e)e + (\det e)I = 0$.)
2. Elenca gli idempotenti di rango $1$ con $a = 0$.
3. Dimostra che due idempotenti di rango $1$ in $M_2(\mathbb{Q})$ sono coniugati, e trova $g$ tale che $g^{-1}\begin{pmatrix} 0 & 1 \\ 0 & 1 \end{pmatrix}g = \operatorname{diag}(1, 0)$.
:::

::: exercise exr:proj-q-not-projective {level=2}
Dimostra che $\mathbb{Q}$ non è un $\mathbb{Z}$-modulo proiettivo. (Suggerimento: se $\mathbb{Q}$ è un addendo diretto di un modulo libero $F$ con base $(b_j)$, scrivi l'immagine di $x = 1$ in $F$ come $\sum c_j b_j$. Usa il fatto che $x = 2^t y_t$ per un elemento $y_t \in \mathbb{Q}$, per ogni $t \geq 1$.)
:::

::: exercise exr:proj-triangular {level=2}
Sia $R = T_2(k)$ l'anello delle matrici $2 \times 2$ triangolari superiori su un campo $k$.

1. Dimostra che $R = Re_{11} \oplus Re_{22}$ e trova le dimensioni dei due addendi su $k$.
2. Dimostra che nessuno dei due addendi è libero e che non sono isomorfi.
3. Sia $S_2 = k$, con $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$ che agisce come la moltiplicazione per $d$. Dimostra che $S_2$ è un quoziente di $Re_{22}$ e che non è proiettivo. (Suggerimento: una sezione manderebbe $1$ in un elemento $v$ di $Re_{22}$ con $kv$ sottomodulo.)
:::

::: exercise exr:proj-length-two {level=2}
Sia $R$ commutativo e sia $(a_1, a_2)$ una riga unimodulare, con $a_1b_1 + a_2b_2 = 1$.

1. Dimostra che il nucleo di $(a_1\ a_2): R^2 \to R$ è libero con base $(-a_2, a_1)$. (Suggerimento: per $(u, v)$ nel nucleo, poni $t = b_1v - b_2u$.)
2. Dimostra che $\begin{pmatrix} a_1 & a_2 \\ -b_2 & b_1 \end{pmatrix}$ è invertibile, quindi la riga è la prima riga di una matrice invertibile.
3. Applica 1 e 2 alla riga $(1 + x, x)$ su $\mathbb{Q}[x]$.
:::

::: exercise exr:proj-resolve-z4 {level=2}
Sia $R = \mathbb{Z}/4$.

1. Dimostra che $\cdots \xrightarrow{2} R \xrightarrow{2} R \xrightarrow{2} R \to \mathbb{Z}/2 \to 0$, con ogni applicazione dopo la riduzione data dalla moltiplicazione per $2$, è una risoluzione libera di $\mathbb{Z}/2$.
2. Dimostra che $\mathbb{Z}/2$ non ha alcuna risoluzione libera di lunghezza finita con $R$-moduli liberi finitamente generati. (Suggerimento: @lem:exsq-alternating-product.)
:::

::: exercise exr:proj-compute-ideal {level=2 compute=true}
Sia $R = \mathbb{Z}[\sqrt{-5}]$ e $Q = (3, 1 + \sqrt{-5})$.

1. Dimostra che $Q = \{a + b\sqrt{-5} : a \equiv b \pmod 3\}$.
2. Sia $\psi(r, s) = 3r + (1 + \sqrt{-5})s$ e $\varphi(x) = \bigl(x, \tfrac{-1 + \sqrt{-5}}{3}x\bigr)$. Dimostra che $\varphi$ manda $Q$ in $R^2$ e che $\psi\varphi = \mathrm{id}_Q$.
3. Trova la matrice $e$ di $\varphi\psi$ e verifica con `examples/A6/projective`, oppure con un programma tuo, che $e^2 = e$, che $\operatorname{tr} e = 1$ e che $e$ ha rango $1$.
4. Confronta $e$ con l'idempotente dell'@eq:proj-ideal-idempotent.
:::

::: exercise exr:proj-lean-projective {level=2 lean=true}
In Mathlib, `Module.Projective R P` afferma che $P$ è un $R$-modulo proiettivo, e l'istanza `Module.Projective.of_free` rende ogni modulo libero proiettivo. Dimostra che $\mathbb{Z}^2$ è un $\mathbb{Z}$-modulo proiettivo.

```lean
example : Module.Projective ℤ (ℤ × ℤ) := by
  sorry
```
:::

::: exercise exr:proj-dual-basis {level=3}
Dimostra che un $R$-modulo sinistro $P$ è proiettivo esattamente quando esistono elementi $x_j \in P$ e omomorfismi $f_j: P \to R$, per $j$ in un insieme $J$, con la seguente proprietà. Per ogni $x \in P$ solo un numero finito di $f_j(x)$ è non nullo, e $x = \sum_j f_j(x)x_j$. Trova tali $x_1$, $x_2$, $f_1$, $f_2$ per l'ideale $I$ della @sec:proj-ideal.
:::

::: exercise exr:proj-ideal-three {level=3}
Sia $R = \mathbb{Z}[\sqrt{-5}]$, $I = (2, 1 + \sqrt{-5})$ e $Q = (3, 1 + \sqrt{-5})$.

1. Dimostra che $Q$ non è principale.
2. Dimostra che l'applicazione $x \mapsto \frac{1 + \sqrt{-5}}{2}x$ manda $I$ su $Q$ e deduci che $I \cong Q$ come $R$-moduli.
3. Deduci che $Q$ è proiettivo e non libero.
:::

::: exercise exr:proj-not-projective-m {level=3}
Sia $R = k[x, y]$ con $k$ un campo e sia $\mathfrak{m} = (x, y)$. Per un $R$-modulo $M$, il quoziente $M/\mathfrak{m}M$ è uno spazio vettoriale su $k = R/\mathfrak{m}$.

1. Dimostra che $\dim_k R^n/\mathfrak{m}R^n = n$ e $\dim_k \mathfrak{m}/\mathfrak{m}^2 = 2$.
2. Dimostra che $(M \oplus N)/\mathfrak{m}(M \oplus N) \cong M/\mathfrak{m}M \oplus N/\mathfrak{m}N$.
3. Usa il @thm:proj-koszul per dimostrare che se $\mathfrak{m}$ fosse proiettivo, allora $R^2 \cong \mathfrak{m} \oplus R$. Deduci che $\mathfrak{m}$ non è proiettivo, benché sia un sottomodulo di $R$.
:::

::: exercise exr:proj-conjugate {level=3}
Siano $e, f \in M_n(R)$ idempotenti con $R^n e \cong R^n f$ e $R^n(1 - e) \cong R^n(1 - f)$.

1. Incolla i due isomorfismi in un omomorfismo biiettivo $\theta: R^n \to R^n$ e dimostra che $\theta(u) = ug$ per una $g \in M_n(R)$ invertibile.
2. Dimostra che $eg = gf$, quindi $f = g^{-1}eg$.
3. Deduci l'ultima frase della @prop:proj-trace-rank.
:::

::: exercise exr:proj-kaplansky {level=4 source=kaplansky1958}
Un anello commutativo $R$ è locale quando i suoi elementi non invertibili formano un ideale $\mathfrak{m}$. Sia $R$ locale e $k = R/\mathfrak{m}$.

1. Dimostra il lemma di Nakayama per $R$: se $M$ è un $R$-modulo finitamente generato con $M = \mathfrak{m}M$, allora $M = 0$. (Suggerimento: prendi un elenco di generatori il più corto possibile $m_1, \dots, m_n$ e scrivi $m_1 = r_1m_1 + \cdots + r_nm_n$ con $r_i \in \mathfrak{m}$; allora $1 - r_1$ è un elemento invertibile.)
2. Sia $P$ finitamente generato e proiettivo e siano $x_1, \dots, x_n \in P$ che mandano su una base di $P/\mathfrak{m}P$ su $k$. Dimostra che $x_1, \dots, x_n$ generano $P$.
3. Sia $p: R^n \to P$ l'applicazione che manda $e_i$ in $x_i$. Dimostra che $R^n \cong P \oplus \ker p$ e usa 1 e le dimensioni su $k$ per dimostrare che $\ker p = 0$. Quindi $P$ è libero.
4. Dimostra che $\mathbb{Z}/4$ e $k[x]/(x^2)$ sono locali e deduci di nuovo il punto 3 dell'@exr:proj-z2-z4.
:::

::: exercise exr:proj-unimodular-completion {level=4 source=suslin1976}
Sia $R$ commutativo e $a = (a_1, \dots, a_n)$ una riga unimodulare.

1. Supponi che $a$ sia la prima riga di una matrice invertibile $g \in M_n(R)$. Dimostra che il nucleo di $a: R^n \to R$ è libero con base $g^{-1}e_2, \dots, g^{-1}e_n$.
2. Deduci che la riga $(x, y, z)$ sull'anello della @prop:proj-sphere non è la prima riga di una matrice $3 \times 3$ invertibile.
3. Supponi che $a_1b_1 + a_2b_2 = 1$. Dimostra che $\begin{pmatrix} a_1 & a_2 & a_3 \\ -b_2 & b_1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ ha determinante $1$.
4. Usa il @thm:proj-quillen-suslin per dimostrare che ogni riga unimodulare su $k[x_1, \dots, x_m]$ è la prima riga di una matrice invertibile.
:::
