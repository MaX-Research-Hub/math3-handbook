---
title: Soluzioni
source: content/A6-modules/10-semisimple-modules/solutions.md
source_hash: "ba0da700"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ssm-simple
1. $\mathbb{Z}/6$ non è semplice, poiché $(2)$ è un sottomodulo. $\mathbb{Q}[x]/(x^2 - 2)$ è semplice, poiché $x^2 - 2$ è irriducibile su $\mathbb{Q}$. $\mathbb{C}[x]/(x^2 + 1)$ non è semplice, poiché $x^2 + 1 = (x - i)(x + i)$ e $(x - i)/(x^2 + 1)$ è un sottomodulo proprio diverso da $0$.
2. No. Una matrice triangolare superiore manda $e_1$ in un multiplo di $e_1$, quindi la retta $k e_1$ è un sottomodulo.
3. $\operatorname{Ann}(e_2)$ è l'insieme delle matrici con seconda colonna $0$. L'applicazione $A \mapsto A e_2$ manda $M_2(k)$ suriettivamente sul modulo semplice $k^2$, quindi il suo nucleo è un ideale sinistro massimale.
:::

::: answer chk:ssm-schur
1. L'immagine di un'applicazione $\mathbb{Z}/p \to \mathbb{Z}/q$ ha ordine che divide $p$ e $q$, quindi l'applicazione è $0$. $\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/p) \cong \mathbb{Z}/p$, un campo.
2. Il modulo è il campo $\mathbb{Q}(\sqrt 2)$, e un'applicazione $\mathbb{Q}[x]$-lineare commuta con $\sqrt 2$, l'azione di $x$. Quindi è la moltiplicazione per un elemento di $\mathbb{Q}(\sqrt 2)$, e l'anello è $\mathbb{Q}(\sqrt 2)$.
3. $S \cong \mathbb{C}[x]/(p)$ con $p$ irriducibile, quindi $p = x - \lambda$. Allora $x$ agisce su $S$ come $\lambda$.
:::

::: answer chk:ssm-semisimple
1. $\mathbb{Z}/30 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/5$ è semisemplice. $\mathbb{Z}/12$ non lo è, poiché il suo sottomodulo $(3) \cong \mathbb{Z}/4$ non è semisemplice (@prop:ssm-sub-quotient).
2. $0 \oplus \mathbb{Z}/2$ e la diagonale $\{(0, 0), (1, 1)\}$.
3. No. Un sottogruppo semplice ha ordine primo, e $\mathbb{Q}$ non ha elementi di ordine finito diversi da $0$. Quindi $\mathbb{Q} \neq 0$ non è una somma di sottomoduli semplici.
:::

::: answer chk:ssm-operators
1. Sì. Gli autovalori $1$ e $2$ sono distinti, quindi $m_A = (x - 1)(x - 2)$ non ha fattori quadrati.
2. $m_N = x^m$ per un certo $m$, e $m \geq 2$ poiché $N \neq 0$. Quindi $m_N$ ha un fattore quadrato, e si applica il @thm:ssm-operator.
3. Sì. $m_A$ divide $x^2 + 1$, che è irriducibile su $\mathbb{R}$. Quindi $m_A = x^2 + 1$, senza fattori quadrati.
:::

::: answer chk:ssm-cyclic
1. $\mathbb{C}[C_3] \cong \mathbb{C}^3$ e $\mathbb{Q}[C_3] \cong \mathbb{Q} \times \mathbb{Q}(\omega)$, con $\omega$ radice cubica primitiva dell'unità.
2. $\mathbb{F}_3[C_3]$ non è semisemplice, poiché $3$ divide $3$. $\mathbb{F}_2[C_3] \cong \mathbb{F}_2 \times \mathbb{F}_4$ è semisemplice.
3. I divisori di $8$ sono $1, 2, 4, 8$, quindi le dimensioni sono $\varphi(d) = 1, 1, 2, 4$.
:::

::: answer chk:ssm-isotypic
1. Le componenti sono $\mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus 0$ e $0 \oplus 0 \oplus \mathbb{Z}/3$. L'anello degli endomorfismi è $M_2(\mathbb{F}_2) \times \mathbb{F}_3$.
2. $\operatorname{soc}(\mathbb{Z}/100) = (10)$, di ordine $10$. $\operatorname{soc}(\mathbb{Z}/4 \oplus \mathbb{Z}/2) = (2) \oplus \mathbb{Z}/2$, di ordine $4$.
3. $3^2 + 1^2 = 10$.
:::

::: answer chk:ssm-rings
1. $\mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$ è semisemplice. $\mathbb{Z}/12$ non lo è, poiché i suoi ideali sono i suoi sottogruppi, e $\mathbb{Z}/12$ non è un $\mathbb{Z}$-modulo semisemplice.
2. Due: $\mathbb{C}^2$, su cui il fattore $\mathbb{C}$ agisce come $0$, e $\mathbb{C}$, su cui $M_2(\mathbb{C})$ agisce come $0$.
3. Per una retta $W \subseteq k^2$, le matrici le cui righe appartengono a $W$ formano un ideale sinistro $L_W \cong k^2$, che è semplice. Questi sono gli ideali sinistri semplici. Allora $M_2(k) = L_{k(1,0)} \oplus L_{k(0,1)} = L_{k(1,0)} \oplus L_{k(1,1)}$.
:::

## Esercizi

::: solution exr:ssm-z12
1. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/3$. Il gruppo $\mathbb{Z}/4$ ha un unico sottogruppo minimale, $(2)$. Due addendi diversi da $0$ lo conterrebbero entrambi, quindi la loro intersezione non sarebbe $0$.
2. Non è semisemplice, poiché $\mathbb{Z}/4$ non lo è. Il soccolo è $(2)$, per la @prop:ssm-socle-zn. Un complemento di $(6)$ ha ordine $6$, e l'unico sottogruppo di ordine $6$ è $(2)$, che contiene $(6)$.
3. Sono $\mathbb{Z}/12$ modulo i suoi ideali massimali $(2)$ e $(3)$ (@prop:ssm-simple-cyclic), quindi $\mathbb{Z}/2$ e $\mathbb{Z}/3$.
:::

::: solution exr:ssm-char2
Quando $\operatorname{char} k \neq 2$, i fattori $x - 1$ e $x + 1$ sono distinti, e il @thm:rcrt-crt dà $M \cong k[x]/(x - 1) \oplus k[x]/(x + 1)$. Gli addendi sono le rette di $x + 1$ e $x - 1$ in $M$. Quando $\operatorname{char} k = 2$, $x^2 - 1 = (x + 1)^2$ ha un fattore quadrato, quindi $M$ non è semisemplice per il @thm:ssm-operator.
:::

::: solution exr:ssm-z36
$\operatorname{soc}(\mathbb{Z}/36) = (6) = (18) \oplus (12)$, con componenti di ordini $2$ e $3$. $\operatorname{soc}(\mathbb{Z}/6 \oplus \mathbb{Z}/36) = \mathbb{Z}/6 \oplus (6)$. Le sue componenti sono $(3) \oplus (18) \cong (\mathbb{Z}/2)^2$ e $(2) \oplus (12) \cong (\mathbb{Z}/3)^2$.
:::

::: solution exr:ssm-which-simple
1. $\mathbb{Q}$ su $\mathbb{Z}$ non è semplice, poiché $\mathbb{Z} \subset \mathbb{Q}$. Su $\mathbb{Q}$ è semplice, con anello degli endomorfismi $\mathbb{Q}$.
2. Su $k(t)$ è semplice, con anello degli endomorfismi $k(t)$. Su $k[t]$ non lo è, poiché $k[t] \subset k(t)$.
3. $x$ soddisfa $x^2 - x + 1 = 0$, che non ha radici reali. Quindi il modulo è $\mathbb{R}[x]/(x^2 - x + 1) \cong \mathbb{C}$, che è semplice, con anello degli endomorfismi $\mathbb{C}$.
:::

::: solution exr:ssm-quaternion-matrix
1. $\mathbb{H}^2$ è semplice per la @prop:ssm-matrix-simple, e la sua dimensione reale è $8$.
2. Per l'@ex:ssm-end-column, gli endomorfismi sono le moltiplicazioni a destra per elementi di $\mathbb{H}$, quindi l'anello è $\mathbb{H}^{\mathrm{op}}$. L'applicazione $q \mapsto \bar q$ inverte i prodotti, quindi $\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$.
3. $\dim_{\mathbb{R}} R = 16$, e ${}_R R = C_1 \oplus C_2$ con $C_j \cong \mathbb{H}^2$. Quindi ci sono $2$ copie.
:::

::: solution exr:ssm-q-c4
1. $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$, quindi $\mathbb{Q}[C_4] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$, con dimensioni $1, 1, 2$.
2. $x^2 + 1$ non ha radici modulo $3$, quindi $\mathbb{F}_3[C_4] \cong \mathbb{F}_3^2 \times \mathbb{F}_9$. Modulo $5$, $x^4 - 1$ ha le quattro radici $1, 2, 3, 4$, quindi $\mathbb{F}_5[C_4] \cong \mathbb{F}_5^4$.
3. In caratteristica $2$, $x^4 - 1 = (x + 1)^4$. Per la @prop:ssm-socle-zn il soccolo è la retta di $(x + 1)^3$.
:::

::: solution exr:ssm-f2-dim3
Un modulo semisemplice è una somma di $\mathbb{F}_2[x]/(p)$ con $p$ irriducibile, e gli addendi sono unici a meno di isomorfismo (@thm:flen-krull-schmidt). Gli irriducibili $p$ di grado al più $3$ sono $x$, $x + 1$, $x^2 + x + 1$, $x^3 + x + 1$ e $x^3 + x^2 + 1$. Ci sono $3$ schemi di gradi, $1 + 1 + 1$, $1 + 2$ e $3$, e danno $4 + 2 + 2 = 8$ scelte di polinomi:

1. tre di grado $1$: $\operatorname{diag}(0,0,0)$, $\operatorname{diag}(0,0,1)$, $\operatorname{diag}(0,1,1)$, $\operatorname{diag}(1,1,1)$;
2. uno di grado $1$ e uno di grado $2$: $\operatorname{diag}(0, C)$ e $\operatorname{diag}(1, C)$, con $C$ la matrice compagna di $x^2 + x + 1$;
3. uno di grado $3$: le matrici compagne di $x^3 + x + 1$ e $x^3 + x^2 + 1$.
:::

::: solution exr:ssm-no-nilpotent-ideal
1. Sia $x \in I$. Allora $x = xe + xf$, con $x - xe \in I$ e $xf \in J$. Quindi $xf \in I \cap J = 0$, e $x = xe$. Per $x = e$ si ottiene $e^2 = e$, e $I = Ie \subseteq Re \subseteq I$.
2. Se $I = Re$ e $I^n = 0$, allora $e = e^n \in I^n = 0$, quindi $I = 0$.
3. In $T_2(k)$, la retta $kE_{12}$ è un ideale sinistro con quadrato $0$. In $\mathbb{Z}/8$, l'ideale $(2)$ ha cubo $0$.
:::

::: solution exr:ssm-submodules-count
1. I sottomoduli sono i sottospazi su $\mathbb{F}_p$: $0$, l'intero modulo, e $(p^2 - 1)/(p - 1) = p + 1$ rette.
2. $\mathbb{Q}[C_6] \cong S_1 \oplus S_2 \oplus S_3 \oplus S_4$ con quattro addendi semplici, nessuno isomorfo agli altri, poiché i loro annullatori $(\Phi_d)$ sono diversi. Un sottomodulo $N$ è semisemplice per la @prop:ssm-sub-quotient. Per la @prop:ssm-isotypic, $N$ è la somma delle sue componenti isotipiche, e ogni $N_S$ è contenuto nella componente di tipo $S$ di $\mathbb{Q}[C_6]$, che è un singolo $S_i$. Poiché $S_i$ è semplice, $N_S$ è $0$ o $S_i$. Quindi $N$ è la somma di alcuni degli $S_i$, e le scelte sono $2^4 = 16$. L'anello è commutativo, quindi ogni sottomodulo è un ideale.
:::

::: solution exr:ssm-multiplicities
$M \cong (\mathbb{Z}/2)^2 \oplus (\mathbb{Z}/3)^2 \oplus (\mathbb{Z}/5)^2$, poiché $\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$ e così via. Le componenti isotipiche sono i sottogruppi degli elementi di ordine che divide $2$, $3$ e $5$, ciascuno di molteplicità $2$. I $v$ con $2v = 0$ sono $(3a, 5b, 0)$, quattro elementi, che formano $(\mathbb{Z}/2)^2$, di dimensione $2$ su $\mathbb{F}_2$. Per il @thm:ssm-end-isotypic, $\operatorname{End}(M) \cong M_2(\mathbb{F}_2) \times M_2(\mathbb{F}_3) \times M_2(\mathbb{F}_5)$, di ordine $2^4 \cdot 3^4 \cdot 5^4 = 810000$.
:::

::: solution exr:ssm-real-blocks
1. $A = \operatorname{diag}(J, J, 1)$ con $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$.
2. $S_1$ e $S_2$ sono semplici e non isomorfi, $\operatorname{End}(S_1) \cong \mathbb{C}$ per la @sec:ssm-schur, e $\operatorname{End}(S_2) = \mathbb{R}$. Quindi il @thm:ssm-end-isotypic dà $M_2(\mathbb{C}) \times \mathbb{R}$, di dimensione reale $8 + 1 = 9$. Le matrici che commutano con $A$ sono le applicazioni $\mathbb{R}[x]$-lineari di $M$, quindi formano uno spazio di dimensione $9$.
3. Sono $\operatorname{diag}(B, c)$ con $c \in \mathbb{R}$ e $B$ una matrice $4 \times 4$ fatta di quattro blocchi $2 \times 2$ della forma $aI + bJ$.
:::

::: solution exr:ssm-c2xc2
1. In $\mathbb{F}_3$, $2$ è un elemento invertibile. Per $s = \pm 1$, l'elemento $u_s =  (1 + sa)/2$ soddisfa $u_s^2 = u_s$, $u_1 + u_{-1} = 1$ e $u_1 u_{-1} = 0$. Lo stesso vale per $v_t = (1 + tb)/2$. Quindi i quattro prodotti $u_s v_t = (1 + sa)(1 + tb)/4$ sono idempotenti con somma $1$ e prodotti $0$. Ciascun $u_s v_t$ genera una retta su cui $a$ agisce come $s$ e $b$ come $t$. Quindi $\mathbb{F}_3[G] \cong \mathbb{F}_3^4$.
2. Sia $S$ un sottomodulo semplice. Poiché $(1 + a)^2 = 0$, il nucleo di $1 + a$ su $S$ è un sottomodulo diverso da $0$, quindi è $S$. Lo stesso vale per $1 + b$. Quindi $S$ è contenuto nell'insieme dei vettori fissati da $G$, che formano la retta di $1 + a + b + ab = (1 + a)(1 + b)$. Questa retta è il soccolo. Non è tutto $\mathbb{F}_2[G]$, quindi $\mathbb{F}_2[G]$ non è semisemplice.
:::

::: solution exr:ssm-socle-essential
Il sottomodulo $N \neq 0$ ha lunghezza finita, quindi un sottomodulo di $N$ diverso da $0$ di lunghezza minima è semplice. Appartiene a $N \cap \operatorname{soc}(M)$. Se $f$ è iniettiva sul soccolo e $\ker f \neq 0$, allora $\ker f$ interseca il soccolo in un sottomodulo diverso da $0$, ed è una contraddizione. Il $\mathbb{Z}$-modulo $\mathbb{Z}$ ha soccolo $0$, poiché ogni sottogruppo $n\mathbb{Z} \neq 0$ contiene $2n\mathbb{Z}$.
:::

::: solution exr:ssm-tensor-split
Per la @prop:tnsm-cc, $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$. Un prodotto di due campi è la somma di due ideali semplici, quindi è semisemplice. I suoi moduli semplici sono $\mathbb{C}$ con il primo fattore che agisce e $\mathbb{C}$ con il secondo fattore che agisce. L'algebra $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}[x]/(x^2)$ è $\mathbb{C}[x]/(x^2)$, poiché $1, x$ è una base. Il suo unico ideale proprio diverso da $0$ è $(x)$, che non ha complemento. Quindi non è semisemplice.
:::

::: solution exr:ssm-schur1905
1. $\rho(h) \bar X \rho(h)^{-1} = \sum_g \rho(hg) X \rho(hg)^{-1} = \bar X$, poiché $hg$ percorre $G$.
2. Quindi $\bar X$ è $\mathbb{C}[G]$-lineare sul modulo semplice $\mathbb{C}^n$, e la @prop:ssm-schur-closed dà $\bar X = cI$. Ciascun termine ha traccia $\operatorname{tr} X$, quindi $cn = |G| \operatorname{tr} X$.
3. Qui $n = 1$ e ogni termine è $X$, quindi $\bar X = 4X = (4 \operatorname{tr} X / 1) I$.
:::

::: solution exr:ssm-maschke1899
1. Per $h \in G$, $h \bar\pi h^{-1} = \frac{1}{|G|} \sum_g (hg) \pi (hg)^{-1} = \bar\pi$, quindi $\bar\pi$ è $k[G]$-lineare. Ciascun termine manda $V$ in $gW = W$. Per $w \in W$, $g^{-1} w \in W$, quindi $g \pi g^{-1} w = w$, e $\bar\pi w = w$.
2. Quindi $\bar\pi^2 = \bar\pi$ con immagine $W$. Allora $V = W \oplus \ker \bar\pi$, e il nucleo è un sottomodulo. Ogni sottomodulo ha quindi un complemento, e si applica il @thm:ssm-equivalent.
3. Qui $1/|G| = 1/2$ non esiste. La somma $\pi + g \pi g^{-1}$ manda $1 + g$ in $2(1 + g) = 0$, quindi non è una proiezione su $W$.
:::

::: solution exr:ssm-compute
1. Le dimensioni sono $\varphi(d)$ per i divisori $d$ di $n$, una per ogni divisore. Per esempio $n = 12$ dà $1, 1, 2, 2, 2, 4$.
2. Per $n = 1, 3, 5, \dots, 21$ i numeri sono $1, 2, 2, 3, 3, 2, 2, 5, 3, 2, 6$. Il numero è $2$ per $n = 3, 5, 11, 13, 19$. Questi sono i primi $n$ per cui $2$ ha ordine $n - 1$ modulo $n$.
3. Dodici delle sedici matrici danno un $V_A$ semisemplice. Le quattro eccezioni sono $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$, $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ e $\begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$.
:::

::: solution exr:ssm-lean
Questo è `LinearMap.bijective_of_ne_zero` in Mathlib.

```lean
example {R M N : Type*} [Ring R] [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    [IsSimpleModule R M] [IsSimpleModule R N] (f : M →ₗ[R] N) (h : f ≠ 0) :
    Function.Bijective f :=
  LinearMap.bijective_of_ne_zero h
```
:::
