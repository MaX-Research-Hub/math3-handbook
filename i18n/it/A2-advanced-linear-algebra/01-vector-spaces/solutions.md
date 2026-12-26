---
title: Soluzioni
source: content/A2-advanced-linear-algebra/01-vector-spaces/solutions.md
source_hash: "5028f0a9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fld-fields
1. $5 + 4 = 9 = 2$, $5 \cdot 4 = 20 = 6$, $-3 = 4$ e $3^{-1} = 5$, poiché $3 \cdot 5 = 15 = 1$.
2. Per l'@eq:fld-inverse-sqrt2, $1/(1 + \sqrt{2}) = -1 + \sqrt{2}$ e $1/(3 - 2\sqrt{2}) = (3 + 2\sqrt{2})/(9 - 8) = 3 + 2\sqrt{2}$.
3. $2 \cdot 3 = 6 = 0$ in $\mathbb{Z}/6\mathbb{Z}$, quindi per la dimostrazione del @thm:fld-fp-field l'elemento 2 non ha inverso. Gli elementi invertibili sono quelli primi rispetto a 6, cioè 1 e 5, con $5 \cdot 5 = 25 = 1$.
:::

::: answer chk:fld-spaces
1. I multipli $t(1, 3)$ sono $(0, 0)$, $(1, 3)$, $(2, 1)$, $(3, 4)$, $(4, 2)$. Il piano $\mathbb{F}_5^2$ ha $5 + 1 = 6$ rette per l'origine.
2. $x^3 - x$, oppure $x^3 + 2x$: i suoi valori in 0, 1, 2 sono $0$, $0$ e $8 - 2 = 6 = 0$.
3. Il determinante è $-2$. Il rango è 2 su $\mathbb{Q}$ e su $\mathbb{F}_3$, dove $-2 = 1 \neq 0$. Su $\mathbb{F}_2$ la matrice è $\begin{bmatrix} 1 & 0 \\ 1 & 0 \end{bmatrix}$, di rango 1.
:::

::: answer chk:fld-families
1. La famiglia è dipendente, poiché $v_1 - v_3 = 0$. L'insieme $\{v_1, v_2, v_3\}$ è $\{(1, 0), (0, 1)\}$, che è indipendente.
2. Sia $p_k = 1 + x + \dots + x^k$. Allora $1 = p_0$ e $x^k = p_k - p_{k - 1}$, quindi i $p_k$ generano $F[x]$. In una combinazione $\sum c_k p_k$ di supporto finito con $c_K \neq 0$ per il più grande indice $K$ di questo tipo, il coefficiente di $x^K$ è $c_K$, quindi la combinazione non è nulla.
3. No. Una combinazione finita degli $e_k$ è nulla da un certo punto in poi, e questa successione non lo è.
:::

::: answer chk:fld-zorn
1. La prima è una catena, poiché $\{1\} \subseteq \{1, 2\} \subseteq \{1, 2, 3\}$. La seconda non lo è, poiché né $\{1\}$ né $\{2\}$ contiene l'altro.
2. Per esempio $(1, 1, 0)$, $(0, 1, 0)$, $(0, 0, 1)$: questi generano, poiché $(1, 0, 0) = (1, 1, 0) - (0, 1, 0)$, e tre vettori che generano $\mathbb{R}^3$ formano una base.
3. La dimostrazione richiede un elemento della catena che contenga un dato insieme finito. Gli insiemi $\{(1, 0)\}$ e $\{(2, 0)\}$ sono indipendenti, ma la loro unione è dipendente.
:::

::: answer chk:fld-dimension
1. $\dim_{\mathbb{R}} \mathbb{C}^3 = 6$, e $\dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2})^2 = 2 \cdot 2 = 4$ per il @thm:fld-tower.
2. $(8 - 1)/(2 - 1) = 7$ rette e $\binom{3}{2}_2 = (7 \cdot 6)/(3 \cdot 2) = 7$ piani.
3. Sì. È l'immagine di $\mathbb{Q} \times \mathbb{Q}$, che è numerabile per la @prop:card-product-countable.
:::

::: answer chk:fld-hom
1. $3 \cdot 4 = 12$, e $3 \cdot 3 = 9$, poiché $\dim \mathcal{P}_2 = 3$.
2. $E_{11} + 2E_{12} - E_{22} + 3E_{23}$.
3. No. Un'applicazione lineare $T$ soddisfa $T(1, 1) = T(1, 0) + T(0, 1) = 7$.
:::

::: answer chk:fld-change-of-field
1. La base $(1, 0)$, $(i, 0)$, $(0, 1)$, $(0, i)$. Poiché $(1 + i, 2) = 1 \cdot (1, 0) + 1 \cdot (i, 0) + 2 \cdot (0, 1) + 0 \cdot (0, i)$, le coordinate sono $(1, 1, 2, 0)$.
2. La moltiplicazione per $a + bi$ ha matrice $\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$, quindi qui $\begin{bmatrix} 2 & 3 \\ -3 & 2 \end{bmatrix}$.
3. No. Se $K$ con 4 elementi fosse contenuto in $F$ con 8, allora $F$ sarebbe uno spazio su $K$ di una qualche dimensione $d$, con $4^d = 8$ elementi, e nessun intero $d$ lo soddisfa.
:::

## Esercizi

::: solution exr:fld-arithmetic
1. $3 + 4 = 2$, $3 \cdot 4 = 2$, $3 - 4 = -1 = 4$ e $2^{-1} = 3$. Da $3x + 4 = 1$ si ottiene $3x = -3 = 2$, quindi $x = 2 \cdot 3^{-1} = 2 \cdot 2 = 4$. Verifica: $12 + 4 = 16 = 1$.
2. $1^{-1} = 1$, $2^{-1} = 4$, $3^{-1} = 5$, $4^{-1} = 2$, $5^{-1} = 3$, $6^{-1} = 6$.
3. $2^6 = 64 = 9 \cdot 7 + 1 = 1$, e $3^6 = 729 = 104 \cdot 7 + 1 = 1$, come afferma il piccolo teorema di Fermat (@thm:fermat-little).
:::

::: solution exr:fld-solve-f5
1. Sottrai la riga 1 dalle righe 2 e 3: $y + 2z = 1$ e $2y + 3z = 2$. Sottrai 2 volte la prima dalla seconda: $-z = 0$. Quindi $z = 0$, $y = 1$ e $x = -y - z = -1 = 4$. La soluzione è $(4, 1, 0)$.
2. La seconda equazione dà $x = -2y = y$. La prima dà allora $z = 1 - 2y = 1 + y$. Con $y$ libera ci sono 3 soluzioni: $(0, 0, 1)$, $(1, 1, 2)$ e $(2, 2, 0)$.
3. Due volte la prima equazione meno la seconda dà $5y = -1$. Su $\mathbb{Q}$, $y = -\frac15$ e $x = \frac45$. Su $\mathbb{F}_5$ si legge $0 = -1$, quindi non esiste soluzione. Su $\mathbb{F}_7$, $5^{-1} = 3$, quindi $y = -3 = 4$ e $2x = 1 - 12 = 3$, quindi $x = 3 \cdot 4 = 12 = 5$. La soluzione $(5, 4)$ è la riduzione di $(\frac45, -\frac15)$ modulo 7.
:::

::: solution exr:fld-plane-design
1. Una retta è $p + \operatorname{span}(v)$ con $v \neq 0$. L'applicazione $t \mapsto p + tv$ è iniettiva, poiché $tv = sv$ dà $(t - s)v = 0$ e $t = s$. Quindi la retta ha $q$ punti.
2. Una retta per il punto $P$ è $P + \operatorname{span}(v)$, poiché una retta $p + \operatorname{span}(v)$ che contiene $P$ coincide con $P + \operatorname{span}(v)$. Quindi le rette per $P$ corrispondono alle $q + 1$ rette per l'origine.
3. Per $q = 3$ ci sono $\binom{9}{2} = 36$ coppie di punti. Ci sono 12 rette, ciascuna con $\binom{3}{2} = 3$ coppie, quindi $12 \cdot 3 = 36$, come deve essere quando ogni coppia sta su esattamente una retta.
:::

::: solution exr:fld-euclid-inverses
1. I resti sono $101, 17, 16, 1, 0$ con i quozienti $5, 1, 16$. I coefficienti sono $s = 0, 1, -5, 6$, quindi l'inverso è 6. Verifica: $17 \cdot 6 = 102 = 101 + 1$.
2. $7^{-1} = 9$, poiché $7 \cdot 9 = 63 = 2 \cdot 31 + 1$.
3. All'inizio $r_0 = n \equiv 0 \cdot a$ e $r_1 = a = 1 \cdot a$. Se $r_0 \equiv s_0a$ e $r_1 \equiv s_1a$, allora $r_0 - qr_1 \equiv (s_0 - qs_1)a$, che è la relazione per la nuova coppia.
:::

::: solution exr:fld-dim-hom
1. $\dim \mathcal{P}_3 = 4$, quindi $\dim \operatorname{Hom}(\mathbb{R}^2, \mathcal{P}_3) = 2 \cdot 4 = 8$. $\dim \mathbb{R}^{2 \times 2} = 4$, quindi $\dim \operatorname{End}(\mathbb{R}^{2 \times 2}) = 16$.
2. Un'applicazione per ogni matrice $3 \times 2$ su $\mathbb{F}_2$: $2^6 = 64$.
3. Un operatore è invertibile quando le sue due colonne sono indipendenti. La prima colonna è uno qualsiasi dei 3 vettori non nulli, e la seconda è un qualsiasi vettore esterno al sottospazio generato dalla prima, $4 - 2 = 2$ scelte. Quindi 6 dei 16 sono invertibili. Su $\mathbb{F}_q$ lo stesso conteggio dà $(q^2 - 1)(q^2 - q)$.
:::

::: solution exr:fld-q-sqrt2-field
1. $\dfrac{1}{3 + \sqrt{2}} = \dfrac{3 - \sqrt{2}}{9 - 2} = \dfrac37 - \dfrac17\sqrt{2}$.
2. I due numeri generano $\mathbb{Q}(\sqrt{2})$ per definizione. Se $a + b\sqrt{2} = 0$ con $b \neq 0$, allora $\sqrt{2} = -a/b$ sarebbe razionale. Quindi $b = 0$, e allora $a = 0$.
3. Supponi $c^2 = a + bc$ con $a$, $b$ razionali. Moltiplica per $c$: $2 = ac + bc^2 = ac + b(a + bc) = ab + (a + b^2)c$. Se $a + b^2 \neq 0$, allora $c = (2 - ab)/(a + b^2)$ è razionale, il che è falso. Quindi $a = -b^2$ e $ab = 2$, da cui $b^3 = -2$ e $b = -c$, di nuovo irrazionale. Quindi $c^2$ non è della forma $a + bc$, e il campo generato da $c$ richiede la base $1$, $c$, $c^2$.
:::

::: solution exr:fld-rank-mod-p
1. $\det A = 1(50 - 48) - 2(40 - 42) + 3(32 - 35) = 2 + 4 - 9 = -3$, quindi il rango su $\mathbb{Q}$ è 3.
2. Il rango cala solo quando $p$ divide $\det A = -3$, quindi solo per $p = 3$. Modulo 3 le righe sono $(1, 2, 0)$, $(1, 2, 0)$ e $(1, 2, 1)$. Le prime due sono uguali, la prima e la terza sono indipendenti, quindi il rango è 2.
3. Sia $s$ il rango su $\mathbb{F}_p$. Allora alcune $s$ righe si riducono a $s$ righe indipendenti modulo $p$, e la loro matrice $s \times n$ ha una sottomatrice $s \times s$ con determinante non nullo modulo $p$. Quel determinante è un intero che non è multiplo di $p$, quindi non è zero. Quindi quelle $s$ righe sono indipendenti anche su $\mathbb{Q}$, e il rango su $\mathbb{Q}$ è almeno $s$.
:::

::: solution exr:fld-gaussian-binomial
1. Scrivi $q^n - q^i = q^i(q^{n - i} - 1)$ e $q^k - q^i = q^i(q^{k - i} - 1)$. Le potenze $q^i$ si annullano, e con $[m]! = (q - 1)(q^2 - 1) \cdots (q^m - 1)$,
$$ \binom{n}{k}_q = \frac{(q^n - 1) \cdots (q^{n - k + 1} - 1)}{(q^k - 1) \cdots (q - 1)} = \frac{[n]!}{[k]!\,[n - k]!} , $$
che non cambia quando $k$ e $n - k$ si scambiano di posto.
2. I sottospazi interni a $H$, una copia di $\mathbb{F}_q^{n - 1}$, sono in numero $\binom{n - 1}{k}_q$. Se $W \not\subseteq H$, l'applicazione $x \mapsto x_n$ su $W$ è suriettiva su $\mathbb{F}_q$, quindi $U = W \cap H$ ha dimensione $k - 1$ per il teorema del rango. Fissa un tale $U$ in $H$. Un $W$ di dimensione $k$ con $W \cap H = U$ è $U + \operatorname{span}(v)$ per un $v$ esterno a $H$. Ci sono $q^n - q^{n - 1}$ tali $v$, e ogni $W$ ne contiene $q^k - q^{k - 1}$, i vettori di $W$ esterni a $U$. Quindi ogni $U$ è contenuto in $q^{n - 1}(q - 1)/(q^{k - 1}(q - 1)) = q^{n - k}$ tali $W$, e la somma è $\binom{n - 1}{k}_q + q^{n - k}\binom{n - 1}{k - 1}_q$.
3. $1 + 7 + 7 + 1 = 16$.
:::

::: solution exr:fld-r-over-q
1. Per l'@ex:fld-tower-sqrt2-sqrt3, $1$, $\sqrt{2}$, $\sqrt{3}$, $\sqrt{6}$ è una base di un campo su $\mathbb{Q}$. Una parte di una famiglia indipendente è indipendente.
2. Sia $a\ln 2 + b\ln 3 = 0$ con $a$, $b$ razionali. Moltiplica per un denominatore comune per rendere $a$, $b$ interi. Allora $2^a3^b = 1$, e l'unicità della scomposizione in primi dà $a = b = 0$.
3. Una combinazione finita $\sum c_p \ln p = 0$ con $c_p$ interi dà $\prod p^{c_p} = 1$, quindi tutti i $c_p$ sono nulli per l'unicità della scomposizione in primi. Ci sono infiniti primi, quindi $\mathbb{R}$ ha una famiglia infinita indipendente su $\mathbb{Q}$. Per il lemma di scambio, nessuna lista finita la genera.
:::

::: solution exr:fld-four-elements
1. Scrivi $b = a + 1$. In caratteristica 2, $a \cdot a = a + 1 = b$, $a \cdot b = a^2 + a = 1$ e $b \cdot b = a^2 + 2a + 1 = a^2 + 1 = a$. Con $1 \cdot x = x$ e $0 \cdot x = 0$ questa è tutta la tavola, e gli inversi sono $1^{-1} = 1$, $a^{-1} = b$, $b^{-1} = a$. Le altre regole valgono perché questo è il prodotto di polinomi in $a$ con $a^2$ sostituito da $a + 1$ (A4 Anelli).
2. $2 \cdot 2 = 0$ in $\mathbb{Z}/4\mathbb{Z}$, quindi 2 non ha inverso (@thm:fld-fp-field).
3. Un campo con $2^m$ elementi ha grado $m$ su $\mathbb{F}_2$, per la dimostrazione della @prop:fld-finite-field-size. Se $K \subseteq L$ con $[L : \mathbb{F}_2] = 3$ e $[K : \mathbb{F}_2] = 2$, la legge della torre darebbe $3 = [L : K] \cdot 2$. Allo stesso modo $4 = [L : K] \cdot 3$ è impossibile.
:::

::: solution exr:fld-complements
1. Sia $(u_j)_{j \in J}$ una base di $U$. Per il @thm:fld-basis-exists essa si estende a una base $(u_j)_{j \in J} \cup (w_k)_{k \in K}$ di $V$. Sia $W$ il sottospazio generato dai $w_k$. Allora $U + W = V$, poiché l'intera base sta in $U + W$. Se $v$ sta in $U \cap W$, allora $v = \sum a_ju_j = \sum b_kw_k$, e l'indipendenza dell'intera base dà $a_j = b_k = 0$ per ogni $j$ e $k$, quindi $v = 0$.
2. Ogni retta per l'origine diversa da $U$ incontra $U$ solo in 0, e insieme a $U$ genera $\mathbb{R}^2$. Ci sono infinite rette di questo tipo.
3. $\mathbb{F}_2^2$ ha 3 rette, quindi una retta ha 2 complementi. $\mathbb{F}_q^2$ ha $q + 1$ rette, quindi una retta ha $q$ complementi.
:::

::: solution exr:fld-hamel-cauchy
1. $f(0) = f(0 + 0) = 2f(0)$, quindi $f(0) = 0$, e allora $f(-x) = -f(x)$. Per induzione $f(nx) = nf(x)$ per interi $n \ge 0$, e con i negativi anche per tutti gli interi $n$. Per $q = n/m$, $mf(qx) = f(mqx) = f(nx) = nf(x)$, quindi $f(qx) = qf(x)$.
2. Per il punto 1, $f(q) = qf(1) = cq$ per $q$ razionale. Ogni reale $x$ è limite di razionali $q_k$, e la continuità dà $f(x) = \lim f(q_k) = \lim cq_k = cx$.
3. Un'applicazione $\mathbb{Q}$-lineare è additiva. I suoi valori sono razionali, poiché $f(x)$ è la coordinata di $x$ rispetto a $h_1$. Se $f$ fosse continua, il punto 2 darebbe $f(x) = f(1)x = x$, e $f(\sqrt{2}) = \sqrt{2}$ non sarebbe razionale.
4. Se $f$ è continua in $x_0$, allora per ogni $y$, $f(x) - f(y) = f(x - y + x_0) - f(x_0)$, che tende a 0 per $x \to y$. Quindi $f$ è continua ovunque. Il punto 3 esclude questa possibilità per la sua funzione.
:::

::: solution exr:fld-dehn
1. Se $a\pi + b\theta = 0$ con $a$, $b$ razionali e $b \neq 0$, allora $\theta = -(a/b)\pi$, un multiplo razionale di $\pi$, il che è falso. Quindi $b = 0$, e allora $a = 0$. Per il @thm:fld-basis-exists, $\{\pi, \theta\}$ si estende a una base di $\mathbb{R}$ su $\mathbb{Q}$. Per il @thm:fld-free-on-basis esiste un'applicazione $\mathbb{Q}$-lineare $f$ con $f(\pi) = 0$, $f(\theta) = 1$ e $f = 0$ sugli altri vettori della base. I suoi valori sono razionali.
2. Tutti i 12 angoli diedri di un cubo sono $\pi/2$, e $f(\pi/2) = \frac12 f(\pi) = 0$. Quindi $D_f = 0$ per ogni cubo.
3. Il tetraedro ha 6 spigoli di lunghezza 1, tutti con l'angolo $\theta$, quindi $D_f = 6f(\theta) = 6$. Poiché $6 \neq 0$, nessuna suddivisione del tetraedro in pezzi poliedrici può essere ricomposta in un cubo.
:::

::: solution exr:fld-count-subspaces-f2
Le due funzioni coincidono. I numeri dei sottospazi di dimensione $k = 0, \dots, n$ sono:

| $n$ | per dimensione | totale |
| --- | --- | --- |
| 1 | 1, 1 | 2 |
| 2 | 1, 3, 1 | 5 |
| 3 | 1, 7, 7, 1 | 16 |
| 4 | 1, 15, 35, 15, 1 | 67 |
| 5 | 1, 31, 155, 155, 31, 1 | 374 |
| 6 | 1, 63, 651, 1395, 651, 63, 1 | 2825 |

Il metodo per forza bruta esamina $2^{nk}$ liste, quindi per $k = n/2$ il suo tempo cresce come $2^{n^2/2}$. Per $n = 6$ e $k = 3$ sono $2^{18}$ liste, pochi secondi. Per $n = 8$ e $k = 4$ sarebbero $2^{32}$, troppe. La formula richiede $k$ passi per ogni $n$.
:::

::: solution exr:fld-lean-zmod5
Ogni enunciato riguarda un numero finito di elementi, quindi `decide` lo verifica per calcolo.

```lean
import Mathlib

example : (3 : ZMod 5) * 2 = 1 := by decide
example : (3 : ZMod 5) + 4 = 2 := by decide
example : ∀ a : ZMod 5, a ≠ 0 → ∃ b : ZMod 5, a * b = 1 := by decide
example : ¬ ∀ a : ZMod 4, a ≠ 0 → ∃ b : ZMod 4, a * b = 1 := by decide
example : ∀ a : ZMod 5, a ^ 5 = a := by decide
```

La terza riga verifica 4 elementi e, per ciascuno, 5 candidati per $b$. In `ZMod 4` l'elemento 2 non ha inverso, poiché $2b$ è 0 oppure 2. L'ultima riga è il piccolo teorema di Fermat per $p = 5$.
:::
