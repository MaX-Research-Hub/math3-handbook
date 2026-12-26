---
title: Soluzioni
source: content/A6-modules/04-pid-modules-at-work/solutions.md
source_hash: "e512fa7f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pidm-by-hand
1. $\operatorname{diag}(2, 12)$, con $P = \begin{pmatrix} 1 & 1 \\ 3 & 2 \end{pmatrix}$ e $Q = \begin{pmatrix} -1 & 3 \\ 1 & -2 \end{pmatrix}$. Entrambe hanno determinante $-1$, e $P \operatorname{diag}(4, 6) Q = \operatorname{diag}(2, 12)$.
2. Il massimo comune divisore degli elementi è $\Delta_1 = 2$. I minori $2 \times 2$ sono $4$, $8$ e $8$, quindi $\Delta_2 = 4$ e $d_2 = 4/2 = 2$. La forma è $\begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \end{pmatrix}$.
3. Sì. Gli elementi diagonali sono monici e $x - 1$ divide $(x - 1)^2$.
:::

::: answer chk:pidm-abelian
1. Usiamo $e_3 = -e_1 - e_2$. Allora $6e_3 = 0$ dà $6e_1 + 6e_2 = 0$, cioè $2e_2 = 0$, poiché $6e_1 = 0$ e $4e_2 = 0$. Quindi il gruppo è $\langle e_1, e_2 \mid 2e_1, 2e_2 \rangle = \mathbb{Z}/2 \oplus \mathbb{Z}/2$, e la forma normale di Smith della matrice $3 \times 4$ delle relazioni è $\operatorname{diag}(1, 2, 2)$ seguita da una colonna di zeri.
2. $(16)$, $(2, 8)$, $(4, 4)$, $(2, 2, 4)$ e $(2, 2, 2, 2)$, una per ogni partizione di $4$.
3. Gli elementi il cui ordine divide $2$ formano $(\mathbb{Z}/2)^3$, quindi $7$ hanno ordine $2$. Solo $\mathbb{Z}/30$ ha elementi di ordine $5$, e ce ne sono $4$.
:::

::: answer chk:pidm-hermite
1. Le righe $(6, 4) - (4, 6) = (2, -2)$ e $(4, 6) - 2(2, -2) = (0, 10)$ generano lo stesso sottogruppo. Riduciamo $-2$ modulo $10$: $\begin{pmatrix} 2 & 8 \\ 0 & 10 \end{pmatrix}$.
2. Sì. $(3, 4) - 3(1, 2) = (0, -2)$, e $(1, 2) + (0, -2) = (1, 0)$, quindi entrambe le coppie hanno forma di Hermite $\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$.
3. Dividiamo per $2$: $2x + 3y = 5$, con soluzione $(1, 1)$ e nucleo generato da $(3, -2)$. Quindi $x = 1 + 3t$, $y = 1 - 2t$, $t \in \mathbb{Z}$.
:::

::: answer chk:pidm-critical
1. Con i vertici $1, 2, 3$ in fila e $q = 3$, $L_q = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$ ha determinante $1$, quindi $K = 0$.
2. $L_q = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$, con determinante $3$. Entrambi i vertici hanno grado $2$, quindi le configurazioni stabili sono $(0, 0)$, $(1, 0)$, $(0, 1)$ e $(1, 1)$. La prova aggiunge $(1, 1)$. Da $(1, 1)$ si ottiene $(2, 2)$, poi $(0, 3)$, poi $(1, 1)$, e ogni vertice scatta una volta. Da $(0, 1)$ si ottiene $(1, 2)$, $(2, 0)$, $(0, 1)$. Il caso $(1, 0)$ è analogo, e $(0, 0)$ dà $(1, 1)$, che è stabile. Quindi $3$ sono ricorrenti, come $|K(K_3)| = 3$.
3. Lo scatto di $v$ cambia $c$ di $-Le_v$, quindi lo scatto di tutti i vertici la cambia di $-L\mathbf{1} = 0$, poiché ogni riga di $L$ ha somma $0$.
:::

::: answer chk:pidm-canonical
1. $xI - J_2(5) = \begin{pmatrix} x - 5 & -1 \\ 0 & x - 5 \end{pmatrix}$ ha $\Delta_1 = 1$ e $\Delta_2 = (x - 5)^2$, quindi la sua forma è $\operatorname{diag}(1, (x - 5)^2)$. La matrice $xI - 5I = \operatorname{diag}(x - 5, x - 5)$ è in forma di Smith. Le forme differiscono, quindi le matrici non sono simili.
2. La forma razionale è $C(x) \oplus C(x^2) = (0) \oplus \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$, e la forma di Jordan è $J_1(0) \oplus J_2(0)$.
3. No. I fattori invarianti si dividono a vicenda in ordine, e $x - 1$ non divide $(x - 2)^2$.
:::

::: answer chk:pidm-recurrences
1. $x^2 - 6x + 9 = (x - 3)^2$, quindi $a_n = (c_0 + c_1n)3^n$. Allora $c_0 = 1$ e $3(1 + c_1) = 6$, quindi $a_n = (1 + n)3^n$.
2. L'equazione è $(D - 1)^3g = 0$, con base $e^t$, $te^t$, $t^2e^t$.
3. Le combinazioni di $e^t$ e $te^t$.
:::

::: answer chk:pidm-beyond
1. $r = xy + y^2$ e $s = -x^2$.
2. No, e sì. Un generatore di $(2, x)$ dividerebbe $2$ e $x$, quindi sarebbe $\pm 1$, ma ogni elemento di $(2, x)$ ha termine costante pari. Quindi l'ideale non è principale, e la dimostrazione della @prop:pidm-xy-not-free funziona nel dominio $\mathbb{Z}[x]$.
3. Per $a = p/2^m$ e $b = r/2^n$ non nulli, $2^mr \cdot a = pr = 2^np \cdot b \neq 0$. Quindi due sottogruppi non nulli si intersecano, e $\mathbb{Z}[\tfrac12]$ è indecomponibile. Non è ciclico, poiché $\mathbb{Z}c$ non contiene $c/2$.
:::

## Esercizi

::: solution exr:pidm-smith-three
Sottraiamo due volte la colonna $1$ dalle colonne $2$ e $3$, poi aggiungiamo $3$ volte la riga $1$ alla riga $2$ e sottraiamo $5$ volte la riga $1$ dalla riga $3$. Si ottiene $(2) \oplus \begin{pmatrix} 18 & 24 \\ -24 & -36 \end{pmatrix}$. Nel blocco, sottraiamo la colonna $1$ dalla colonna $2$ e scambiamo le colonne: $\begin{pmatrix} 6 & 18 \\ -12 & -24 \end{pmatrix}$. Sottraiamo $3$ volte la colonna $1$ dalla colonna $2$ e aggiungiamo due volte la riga $1$ alla riga $2$: $\operatorname{diag}(6, 12)$. Quindi la forma è $\operatorname{diag}(2, 6, 12)$. Minori: tutti gli elementi sono pari e $2$ compare, quindi $\Delta_1 = 2$; il massimo comune divisore dei minori $2 \times 2$ è $\Delta_2 = 12 = 2 \cdot 6$; e $|\det| = 144 = 2 \cdot 6 \cdot 12$. Il gruppo è $\mathbb{Z}/2 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/12$, di ordine $144$.
:::

::: solution exr:pidm-order-72
1. $72 = 2^3 \cdot 3^2$. Le partizioni $3$, $2 + 1$, $1 + 1 + 1$ dell'esponente di $2$ e $2$, $1 + 1$ dell'esponente di $3$ danno $(72)$, $(2, 36)$, $(2, 2, 18)$, $(3, 24)$, $(6, 12)$, $(2, 6, 6)$.
2. $\mathbb{Z}/4 \oplus \mathbb{Z}/18 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/9$, che è $(2, 36)$. Il gruppo $\mathbb{Z}/6 \oplus \mathbb{Z}/12$ è $(6, 12)$.
3. Un gruppo con $s$ fattori invarianti pari ha $2^s - 1$ elementi di ordine $2$, e uno con $t$ fattori divisibili per $3$ ne ha $3^t - 1$ di ordine $3$. Nell'ordine del punto 1, i conteggi di ordine $2$ sono $1, 3, 7, 1, 3, 7$, e di ordine $3$ sono $2, 2, 2, 8, 8, 8$.
:::

::: solution exr:pidm-relations-two
La matrice delle relazioni $\begin{pmatrix} 2 & 6 \\ 4 & 2 \end{pmatrix}$, con una colonna per ogni relazione, ha $\Delta_1 = 2$ e $|\det| = 20$, quindi la sua forma è $\operatorname{diag}(2, 10)$ e il gruppo è $\mathbb{Z}/2 \oplus \mathbb{Z}/10$.
:::

::: solution exr:pidm-hermite-two
La riga $2$ meno la riga $1$ è $(1, -1, -3)$, e la riga $1$ meno $3$ volte questa è $(0, 9, 18)$. Aggiungiamo $(0, 9, 18)$ a $(1, -1, -3)$ per portare l'elemento sopra il pivot $9$ in $[0, 9)$: $H = \begin{pmatrix} 1 & 8 & 15 \\ 0 & 9 & 18 \end{pmatrix}$. Se $(1, 2, 3) = a(1, 8, 15) + b(0, 9, 18)$, allora $a = 1$ e $9b = -6$, che non ha soluzione intera. Quindi $(1, 2, 3)$ non appartiene al sottogruppo.
:::

::: solution exr:pidm-cycle-four
1. I vertici $1, 2, 3$ hanno grado $2$, quindi le configurazioni stabili sono gli otto vettori in $\{0, 1\}^3$.
2. La prova aggiunge $\beta = (1, 0, 1)$. Da $(0, 1, 1)$: $(1, 1, 2)$; il vertice $3$ scatta, $(1, 2, 0)$; il vertice $2$ scatta, $(2, 0, 1)$; il vertice $1$ scatta, $(0, 1, 1)$. Ognuno è scattato una volta, quindi $(0, 1, 1)$ è ricorrente. Da $(1, 0, 0)$: $(2, 0, 1)$, poi $(0, 1, 1)$, e i vertici $2, 3$ non scattano mai. Da $(0, 1, 0)$: $(1, 1, 1)$, che è stabile. Nessuno dei due è ricorrente.
3. Allo stesso modo $(1, 1, 1)$, $(0, 1, 1)$, $(1, 0, 1)$, $(1, 1, 0)$ sono ricorrenti, e le configurazioni con due o tre vertici vuoti non lo sono.
:::

::: solution exr:pidm-integer-solutions
$6 + 10 - 15 = 1$, quindi $(7, 7, -7)$ è una soluzione. Se $6a + 10b + 15c = 0$, allora $5 \mid 6a$, quindi $a = 5s$. Allora $6s + 2b + 3c = 0$, quindi $c$ è pari, $c = -2t$, e $b = 3t - 3s$. Quindi $(a, b, c) = s(5, -3, 0) + t(0, 3, -2)$, con $s, t$ unici, e questi due vettori formano una base. Le soluzioni sono $(7, 7, -7) + s(5, -3, 0) + t(0, 3, -2)$ con $s, t \in \mathbb{Z}$.
:::

::: solution exr:pidm-square-diagonal
1. I gradi sono $3, 2, 3, 2$, e $L_4 = \begin{pmatrix} 3 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 3 \end{pmatrix}$.
2. Scambiamo le righe $1$ e $2$, aggiungiamo $3$ volte la nuova riga $1$ alla riga $2$ e sottraiamola dalla riga $3$, poi azzeriamo la riga $1$ con le colonne. Si ottiene $(-1) \oplus \begin{pmatrix} 5 & -4 \\ -3 & 4 \end{pmatrix}$. Aggiungiamo la riga $2$ alla riga $1$ del blocco: $\begin{pmatrix} 2 & 0 \\ -3 & 4 \end{pmatrix}$, poi aggiungiamo la riga $1$ alla riga $2$: $\begin{pmatrix} 2 & 0 \\ -1 & 4 \end{pmatrix}$. Scambiamo le righe, aggiungiamo due volte la riga $1$ alla riga $2$ e $4$ volte la colonna $1$ alla colonna $2$: $\operatorname{diag}(-1, 8)$. Sistemati i segni, la forma è $\operatorname{diag}(1, 1, 8)$, quindi $K(G) \cong \mathbb{Z}/8$.
3. Ci sono $3 \cdot 2 \cdot 3 = 18$ configurazioni stabili. La prova aggiunge $\beta = (1, 0, 1)$, e quelle ricorrenti sono $(0, 1, 2)$, $(1, 0, 2)$, $(1, 1, 2)$, $(2, 0, 1)$, $(2, 0, 2)$, $(2, 1, 0)$, $(2, 1, 1)$, $(2, 1, 2)$. I test di `examples/A6/pidwork` le contano.
:::

::: solution exr:pidm-jordan-four
1. Il polinomio caratteristico è il prodotto $(x - 2)^2(x - 3)^2$, e il polinomio minimo è l'ultimo fattore $(x - 2)(x - 3)^2$.
2. La forma razionale è $C(x - 2) \oplus C(x^3 - 8x^2 + 21x - 18)$. I divisori elementari sono $x - 2$, $x - 2$, $(x - 3)^2$, quindi la forma di Jordan è $J_1(2) \oplus J_1(2) \oplus J_2(3)$.
3. $A - 2I$ è $0$ sui due blocchi $J_1(2)$ e invertibile su $J_2(3)$, quindi il suo rango è $2$. $A - 3I$ è invertibile sui blocchi per $2$ e ha rango $1$ su $J_2(3)$, quindi il suo rango è $3$.
:::

::: solution exr:pidm-repeated-root
$f = x^3 + x^2 - x - 1 = (x - 1)(x + 1)^2$. Per il @thm:pidm-recurrence, $a_n = c_0 + (c_1 + c_2n)(-1)^n$. Le condizioni iniziali danno $c_0 + c_1 = 1$, $c_0 - c_1 - c_2 = 0$, $c_0 + c_1 + 2c_2 = 3$, quindi $c_2 = 1$, $c_0 = 1$, $c_1 = 0$, e $a_n = 1 + n(-1)^n$: $1, 0, 3, -2, 5, \dots$ La formula dà $a_3 = -3 + 0 + 1 = -2$.
:::

::: solution exr:pidm-system-ode
1. $\chi_A = x^2 - 4x + 4 = (x - 2)^2$ e $A - 2I = \begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix} \neq 0$, quindi la forma di Jordan è $J_2(2)$.
2. $m_A = (x - 2)^2$, quindi le coordinate sono combinazioni di $e^{2t}$ e $te^{2t}$.
3. $e^{tA} = e^{2t}(I + t(A - 2I))$, poiché $(A - 2I)^2 = 0$. Quindi $x(t) = e^{2t}(1 - t, -t)$. Verifichiamo: $x' = e^{2t}(1 - 2t, -1 - 2t)$ e $Ax = e^{2t}\bigl((1 - t) - t, -(1 - t) - 3t\bigr)$, che è la stessa cosa.
:::

::: solution exr:pidm-compute
Il programma fornisce, per $n = 3, \dots, 12$, i fattori invarianti $(4, 4)$, $(3, 15)$, $(11, 11)$, $(8, 40)$, $(29, 29)$, $(21, 105)$, $(76, 76)$, $(55, 275)$, $(199, 199)$, $(144, 720)$. Per $n$ dispari sono $L_n, L_n$, e per $n$ pari sono $F_n, 5F_n$. Quindi $K(W_n) \cong (\mathbb{Z}/L_n)^2$ per $n$ dispari e $\mathbb{Z}/F_n \oplus \mathbb{Z}/5F_n$ per $n$ pari, e in entrambi i casi l'ordine è $L_{2n} - 2$. Biggs lo ha dimostrato per ogni $n$ [@biggs1999].
:::

::: solution exr:pidm-lean
Applichiamo `ZMod.chineseRemainder` con $m = 2$ e $n = 3$. Lean riduce `2 * 3` a `6`, e `decide` dimostra che $2$ e $3$ sono coprimi.

```lean
example : ZMod 6 ≃+* ZMod 2 × ZMod 3 :=
  ZMod.chineseRemainder (m := 2) (n := 3) (by decide)
```
:::

::: solution exr:pidm-hermite-count
1. Un sottogruppo $\Lambda$ di indice $N$ è libero di rango $3$ (@thm:snf-submodule-free), e la matrice di una base ha $|\det| = N$ (@prop:fab-index-det). Per il @thm:pidm-hermite tutte queste matrici di $\Lambda$ hanno la stessa forma di Hermite $H$, e $\Lambda$ è generato dalle sue righe. Qui $H$ è triangolare superiore con diagonale positiva $d_1, d_2, d_3$, quindi $\det H = d_1d_2d_3 = N$.
2. Sopra il pivot $d_j$ ci sono $j - 1$ elementi, ciascuno in $[0, d_j)$. Per $N = p$ le diagonali $(p, 1, 1)$, $(1, p, 1)$, $(1, 1, p)$ danno $1$, $p$ e $p^2$ matrici.
3. Sono $\{x : x_1 \text{ pari}\}$ e i sei sottogruppi $\{x : x_3 \equiv ax_1 + bx_2 \pmod 2\}$ e $\{x : x_2 \equiv ax_1 \pmod 2\}$, uno per ogni $(a, b)$ e per ogni $a$. Insieme, sono i nuclei delle sette applicazioni non nulle $\mathbb{Z}^3 \to \mathbb{Z}/2$.
:::

::: solution exr:pidm-local-global
Una soluzione intera è una soluzione modulo ogni $N$. Viceversa, sia $D = PAQ$ la forma di Smith e $c = Pb$. Poiché $P$ e $Q$ sono invertibili modulo $N$, $Ax \equiv b$ ha una soluzione modulo $N$ esattamente quando $Dy \equiv c$ ne ha una. Se $Ax = b$ non ha soluzione intera, il @thm:pidm-integer-systems fornisce un $i \leq r$ con $d_i \nmid c_i$, oppure un $i > r$ con $c_i \neq 0$. Nel primo caso la riga $i$ modulo $N = d_i$ dice $0 \equiv c_i$, che è falso. Nel secondo caso prendiamo $N = |c_i| + 1$, e la riga $i$ dice $0 \equiv c_i$, che è anch'esso falso. L'equazione $2x = 1$ ha la soluzione razionale $\tfrac12$, nessuna soluzione intera, e nessuna soluzione modulo $2$.
:::

::: solution exr:pidm-critical-tree
1. La riga $u$ di $L_q$ ha $1$ in posizione $u$ e, se $w \neq q$, $-1$ in posizione $w$. Se $w = q$, riga e colonna $u$ sono già $(1)$ e zeri. Se $w \neq q$, aggiungiamo la colonna $u$ alla colonna $w$, poi la riga $u$ alla riga $w$. Riga e colonna $u$ diventano $(1)$ e zeri, e l'elemento $(w, w)$ diventa $\deg w - 1$, il grado di $w$ in $T - u$. Il resto è $L_q(T - u)$.
2. Per induzione sul numero di vertici, $L_q(T)$ ha forma di Smith $I$: per l'albero con un solo lato, $L_q = (1)$. Quindi $K(T) = 0$ e, per il @thm:pidm-recurrent-group, $T$ ha una sola configurazione ricorrente. La configurazione $m$ con $m_v = \deg v - 1$ è ricorrente. Dopo aver aggiunto $\beta$, i vertici scattano in ordine di distanza da $q$, cominciando dai vicini di $q$. Infatti ogni vertice riceve un gettone dal suo vicino più vicino a $q$ e ha quindi $\deg v$ gettoni. Ogni vertice scatta una volta.
:::

::: solution exr:pidm-recurrence-module
1. $(x^j \cdot u)_i = u_{i+j}$. Per $i, j < d$ questo vale $0$ quando $i + j < d - 1$ e $1$ quando $i + j = d - 1$. Quindi la matrice $d \times d$ dei primi $d$ termini di $u, x \cdot u, \dots, x^{d-1} \cdot u$ ha $1$ sull'antidiagonale e $0$ al di sopra, dunque il suo determinante è $\pm 1$ ed è invertibile. Una successione in $S_f$ è determinata dai suoi primi $d$ termini, quindi questi $d$ vettori sono una base.
2. L'applicazione $g \mapsto g \cdot u$ è $k[x]$-lineare e suriettiva su $S_f$ per il punto 1. Annulla $f$, poiché $u \in S_f$, quindi si fattorizza attraverso $k[x]/(f)$. Entrambi gli spazi hanno dimensione $d$, quindi l'applicazione $k[x]/(f) \to S_f$ è un isomorfismo.
3. L'annullatore di $k[x]/(f)$ è $(f)$.
:::

::: solution exr:pidm-hermite1851
1. Come nell'@exr:pidm-hermite-count, i sottogruppi di indice $N$ corrispondono alle forme di Hermite $n \times n$ con diagonale $d_1, \dots, d_n$ e $d_1 \cdots d_n = N$. La colonna $j$ ha $j - 1$ elementi liberi sopra il pivot, ciascuno con $d_j$ valori. Quindi la diagonale $(d_1, \dots, d_n)$ dà $d_2 d_3^2 \cdots d_n^{n-1}$ forme.
2. Per $n = 2$ la somma è $\sum_{d_1d_2 = N} d_2 = \sigma(N)$.
3. Le diagonali con prodotto $p^2$ sono $(p^2, 1, 1)$, $(1, p^2, 1)$, $(1, 1, p^2)$, $(p, p, 1)$, $(p, 1, p)$, $(1, p, p)$, con i conteggi $1$, $p^2$, $p^4$, $p$, $p^2$, $p \cdot p^2$. La somma è $1 + p + 2p^2 + p^3 + p^4$, e $1 + 2 + 8 + 8 + 16 = 35$.
:::

::: solution exr:pidm-sandpile
1. Il vertice $v$ perde $\deg v$ gettoni e ne guadagna uno da ogni vicino diverso da $q$, cioè $\deg v - \beta_v$ gettoni. Quindi $c$ diventa $c - \beta$. Se $c$ è ricorrente, la stabilizzazione di $c + \beta$ fa scattare ogni vertice una volta e termina in $c + \beta - \beta = c$.
2. Lo scatto di $v \neq q$ sottrae a $c$ la colonna $v$ di $L_q$; il gettone inviato a $q$ non è in $c$.
3. La configurazione $(1, 0, 1)$ ha un vertice vuoto, quindi è ricorrente per l'@exr:pidm-cycle-four, e $(1, 0, 1) = L_q(1, 1, 1)$. L'applicazione $\varphi(c) = c_1 + 2c_2 + 3c_3$ annulla le colonne $(2, -1, 0)$, $(-1, 2, -1)$, $(0, -1, 2)$ modulo $4$, e assume i valori $0, 1, 2, 3$ su $(1, 0, 1)$, $(0, 1, 1)$, $(1, 1, 1)$, $(1, 1, 0)$.
4. Su $K_3$, $c \mapsto c_1 + 2c_2 \bmod 3$ annulla le colonne di $L_q$, e assume i valori $0, 2, 1$ sulle configurazioni ricorrenti $(1, 1)$, $(0, 1)$, $(1, 0)$ del @chk:pidm-critical, una in ogni classe laterale.
:::
