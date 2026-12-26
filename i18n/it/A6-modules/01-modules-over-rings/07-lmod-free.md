---
title: Moduli liberi e numero di base invariante
source: content/A6-modules/01-modules-over-rings/07-lmod-free.md
source_hash: "390a640b"
translator: agent
reviewed_by: ""
---

In A4 abbiamo definito i moduli liberi e dimostrato che su un anello commutativo tutte le basi di un modulo libero hanno lo stesso numero di elementi (@thm:modh-rank). La definizione di base funziona su qualsiasi anello. Il teorema no: questa sezione trova un anello $R$ con $R \cong R^2$.

## Basi e matrici

Una base di un $R$-modulo sinistro $M$ è una famiglia $(b_j)$ tale che ogni $m \in M$ sia $\sum r_jb_j$ per un'unica famiglia $(r_j)$ di elementi di $R$ con solo un numero finito di elementi non nulli. Un [[free-module|modulo libero]] è un modulo dotato di una base, e $R^n$, con la base standard $e_1, \dots, e_n$, è libero. Come in A4, un omomorfismo uscente da un modulo libero può mandare la base ovunque (@thm:modh-free-universal); la dimostrazione non ha usato la commutatività.

Scriviamo gli elementi di $R^n$ come righe e facciamo agire le matrici a destra, come nella dimostrazione del @thm:lmod-end-free. Allora un omomorfismo $R^m \to R^n$ è $u \mapsto uA$ per una matrice $A$ di tipo $m \times n$ su $R$, la cui riga $i$ è l'immagine di $e_i$, e il composto di $u \mapsto uA$ e poi $w \mapsto wB$ è $u \mapsto uAB$.

::: proposition prop:lmod-iso-matrices (Isomorfismi di moduli liberi)
$R^m \cong R^n$ come $R$-moduli sinistri esattamente quando esistono una matrice $A$ di tipo $m \times n$ e una matrice $B$ di tipo $n \times m$ su $R$ con $AB = I_m$ e $BA = I_n$.
:::

::: proof
Un isomorfismo $u \mapsto uA$ ha un omomorfismo inverso $w \mapsto wB$, e i due composti sono le identità, quindi $AB = I_m$ e $BA = I_n$. Viceversa tali matrici danno due omomorfismi inversi a vicenda.
:::

::: lean prop:lmod-iso-matrices
:::

::: definition def:lmod-ibn (Numero di base invariante)
Un anello $R$ ha **numero di base invariante** se $R^m \cong R^n$ come $R$-moduli sinistri solo quando $m = n$.
:::

::: lean def:lmod-ibn
:::

La proposizione mostra che questa è una proprietà delle matrici su $R$. Prendendo le trasposte, mostra anche che la stessa condizione per i moduli destri è una condizione su $R^{\mathrm{op}}$, e l'@exr:lmod-ibn-op ti chiede di verificare che le due condizioni coincidono.

## Anelli con numero di base invariante

::: theorem thm:lmod-ibn-division (Un omomorfismo in un anello a divisione dà il numero di base invariante)
Sia $R$ un anello e sia $\varphi : R \to D$ un omomorfismo di anelli in un [[division-ring|anello a divisione]] $D$. Allora $R$ ha numero di base invariante.
:::

::: proof
Supponiamo $R^m \cong R^n$. Per la @prop:lmod-iso-matrices esistono matrici con $AB = I_m$ e $BA = I_n$. Applichiamo $\varphi$ a ogni elemento. Poiché $\varphi$ conserva somme, prodotti e $1$, le matrici $\varphi(A)$ e $\varphi(B)$ su $D$ soddisfano le stesse equazioni, quindi $D^m \cong D^n$ come $D$-moduli sinistri. Ora $D^m$ è uno spazio vettoriale su $D$ con una base di $m$ elementi. Il lemma di scambio di A1 usa solo le somme e i prodotti di scalari e gli inversi di scalari non nulli, nell'ordine in cui sono scritti. Quindi vale alla lettera su $D$, e tutte le basi di uno spazio vettoriale sinistro su $D$ hanno lo stesso numero di elementi. Dunque $m = n$.
:::

::: lean thm:lmod-ibn-division
:::

::: corollary cor:lmod-ibn-commutative (Anelli commutativi)
Ogni anello commutativo non nullo ha numero di base invariante.
:::

::: proof
Sia $\mathfrak{m}$ un ideale massimale di $R$, che esiste per la @prop:rquo-maximal-exists. Allora $R \to R/\mathfrak{m}$ è un omomorfismo in un campo. Applichiamo il @thm:lmod-ibn-division.
:::

::: lean cor:lmod-ibn-commutative
:::

Questa è la dimostrazione del @thm:modh-rank in A4, con le matrici della @prop:lmod-iso-matrices al posto del quoziente $R^n/\mathfrak{m}R^n$, e in questa forma non richiede più la commutatività. Il teorema vale anche per gli anelli a divisione e le algebre di gruppo $k[G]$ (manda ogni $g$ a $1$ in $k$). Vale per l'anello triangolare $T_2(k)$ (manda una matrice al suo elemento $a_{11}$) e ogni algebra di cammini (manda ogni freccia a $0$, $e_1$ a $1$ e ogni altro $e_i$ a $0$). Gli anelli di matrici $M_d(D)$ non hanno omomorfismi in un anello a divisione quando $d \geq 2$, poiché hanno divisori dello zero e nessun ideale bilatero diverso da $0$ e dall'anello intero. Hanno comunque numero di base invariante, per il conteggio delle dimensioni in fondo a questa sezione.

## Un anello senza numero di base invariante

Sia $V$ uno spazio vettoriale su un campo $k$ con una base numerabile $v_0, v_1, v_2, \dots$, per esempio $V = k[x]$ con $v_i = x^i$. Sia $R = \operatorname{End}_k(V)$, con il prodotto dato dalla composizione. Definiamo quattro elementi di $R$ sulla base:
$$
\begin{aligned} &s_1(v_i) = v_{2i}, && t_1(v_{2i}) = v_i, && t_1(v_{2i+1}) = 0, \\ &s_2(v_i) = v_{2i+1}, && t_2(v_{2i}) = 0, && t_2(v_{2i+1}) = v_i. \end{aligned}
$$
Le applicazioni $s_1$ e $s_2$ copiano $V$ sui vettori di base pari e dispari, e $t_1$ e $t_2$ li rileggono (@fig:lmod-no-ibn).

::: figure fig:lmod-no-ibn {fig=a6-lmod-no-ibn width=0.9}
Le quattro applicazioni di traslazione sulla base $v_0, v_1, \dots, v_7$. In alto: $s_1$ manda $v_i$ in $v_{2i}$ e $s_2$ manda $v_i$ in $v_{2i+1}$, quindi insieme inseriscono due copie di $V$ in una sola. In basso: $t_1$ e $t_2$ leggono di nuovo le componenti sui vettori di base pari e dispari.
:::

Verifichiamo sulla base che
$$
t_1s_1 = 1, \quad t_2s_2 = 1, \quad t_1s_2 = 0, \quad t_2s_1 = 0, \quad s_1t_1 + s_2t_2 = 1.
$$ {#eq:lmod-cuntz}
Per esempio $t_1s_2(v_i) = t_1(v_{2i+1}) = 0$, e $s_1t_1 + s_2t_2$ manda $v_{2i}$ in $s_1(v_i) = v_{2i}$ e $v_{2i+1}$ in $s_2(v_i) = v_{2i+1}$.

::: proposition prop:lmod-no-ibn (Un anello senza numero di base invariante)
Sia $R = \operatorname{End}_k(V)$ per uno spazio vettoriale $V$ di dimensione numerabile. Allora $R \cong R^2$ come $R$-moduli sinistri, e $R^m \cong R^n$ per ogni $m, n \geq 1$.
:::

::: proof
Nel linguaggio della @prop:lmod-iso-matrices, prendiamo la matrice $A = (s_1 \ \ s_2)$ di tipo $1 \times 2$ e la matrice $B$ di tipo $2 \times 1$ con elementi $t_1$ e $t_2$. Allora $AB = s_1t_1 + s_2t_2 = 1$ e
$$
BA = \begin{pmatrix} t_1s_1 & t_1s_2 \\ t_2s_1 & t_2s_2 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}
$$
per l'@eq:lmod-cuntz. Quindi $R \cong R^2$, tramite $r \mapsto (rs_1, rs_2)$ con inverso $(r_1, r_2) \mapsto r_1t_1 + r_2t_2$. Allora $R^n = R^{n-1} \oplus R \cong R^{n-1} \oplus R^2 = R^{n+1}$ per ogni $n \geq 1$, e dunque $R^m \cong R^n$ per ogni $m, n \geq 1$.
:::

::: lean prop:lmod-no-ibn
:::

Per il @thm:lmod-ibn-division, questo anello $R$ non ha omomorfismi in alcun anello a divisione. Il risultato dice che una base di $V$ può essere divisa in due metà infinite, ciascuna in corrispondenza biunivoca con l'intera base; l'anello vede questo come $R \cong R^2$. Per uno spazio vettoriale di dimensione finita $d$, $\operatorname{End}_k(V) = M_d(k)$, e $M_d(k)^m \cong M_d(k)^n$ impone $m = n$ contando le dimensioni su $k$: un isomorfismo di $M_d(k)$-moduli è $k$-lineare, e i due lati hanno dimensioni $d^2m$ e $d^2n$. Lo stesso conteggio su $D$ funziona per $M_d(D)$.

::: pitfall pit:lmod-rank (Rango senza numero di base invariante)
Su un anello senza numero di base invariante, un modulo libero non ha un rango ben definito, e una matrice quadrata con un inverso unilaterale non è necessariamente invertibile: $t_1s_1 = 1$ mentre $s_1t_1 \neq 1$.
:::

::: check chk:lmod-free
1. Dimostra che $\mathbb{Z}^2 \not\cong \mathbb{Z}^3$ per il @cor:lmod-ibn-commutative con l'applicazione $\mathbb{Z} \to \mathbb{F}_2$.
2. In $R = \operatorname{End}_k(V)$, calcola $s_1t_1(v_5)$ e $s_2t_2(v_5)$.
3. Scrivi l'isomorfismo $R^2 \cong R^3$ della @prop:lmod-no-ibn come coppia di matrici.
:::
