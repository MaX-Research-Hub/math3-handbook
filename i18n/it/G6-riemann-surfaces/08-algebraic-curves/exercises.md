---
title: Esercizi
source: content/G6-riemann-surfaces/08-algebraic-curves/exercises.md
source_hash: "6b08f7d8"
translator: agent
reviewed_by: ""
---

::: exercise exr:acrv-p1-field {level=1}
1. Sia $f = z^2 + z^{-2}$ su $\mathbb{P}^1$. Trova $[\mathbb{C}(z) : \mathbb{C}(f)]$ e un'equazione di $z$ su $\mathbb{C}(f)$.
2. Trova tutti gli automorfismi del campo $\mathbb{C}(z)$ su $\mathbb{C}$.
:::

::: exercise exr:acrv-degree-two {level=1}
Sia $X$ la superficie compatta $y^2 = x^5 - 1$.

1. Trova una funzione di grado $2$ su $X$ il cui unico polo è il punto $(1, 0)$.
2. Siano $p, q \in X$ distinti. Quando esiste una funzione di grado $2$ con poli in $p$ e $q$?
3. Esiste una funzione di grado $1$, oppure una di grado $3$?
:::

::: exercise exr:acrv-quintic {level=1}
Sia $C$ una curva proiettiva piana liscia di grado $5$, con divisore $H$ di una retta.

1. Trova il genere di $C$ e $l(2H)$.
2. Dimostra che ogni divisore canonico effettivo su $C$ è tagliato da una conica. Usa la @prop:rroc-plane-differentials.
:::

::: exercise exr:acrv-genus-table {level=1}
Applica l'@alg:acrv-genus al grado $d$ e all'elenco dei numeri $\delta$: $(5; 4)$, $(4; 1, 1)$, $(6;)$, $(3; 1)$, $(4; 3, 1)$. Che cosa significa l'ultimo risultato?
:::

::: exercise exr:acrv-two-functions {level=2}
Siano $f$ e $w$ funzioni meromorfe su una superficie di Riemann compatta $X$. Dimostra senza il @thm:acrv-finite-extension che esiste un $R \in \mathbb{C}[x, y]$ non nullo con $R(f, w) = 0$: prendi un divisore effettivo $D$ di grado $d \geq 1$ con $f, w \in L(D)$, e conta i monomi $f^i w^j$ con $0 \leq i, j \leq 2d - 1$.
:::

::: exercise exr:acrv-base-points {level=2}
Sia $X$ di genere $g$.

1. Dimostra che $|D|$ è privo di punti base se $\deg D \geq 2g$. Quindi un divisore di grado $2g + 1$ non ha punti base.
2. Per $g \geq 1$ dai un divisore di grado $2g - 1$ con un punto base.
:::

::: exercise exr:acrv-not-plane {level=2}
1. Per quali $g \leq 10$ esiste una curva proiettiva piana liscia di genere $g$?
2. Sia $d \geq 4$. Dimostra che una curva proiettiva piana liscia di grado $d$ non è iperellittica.
:::

::: exercise exr:acrv-cusp {level=2}
Sia $C$ la curva $y^2 z^3 = x^5$ in $\mathbb{P}^2$.

1. Dimostra che $s \mapsto (s^2 : s^5 : 1)$ si estende a un'applicazione iniettiva da $\mathbb{P}^1$ su $C$. Quindi $\mathbb{P}^1$ è la normalizzazione.
2. Trova i punti singolari e i loro numeri $\delta$.
3. Confronta con l'@eq:acrv-delta-genus.
:::

::: exercise exr:acrv-two-branches {level=2}
Siano due punti della normalizzazione che stanno sopra $q$. In certe coordinate affini $a, b$ centrate in $q$, siano le immagini dei loro intorni i grafici $b = \beta_1(a)$ e $b = \beta_2(a)$, dove $\beta_1 - \beta_2$ ha uno zero di ordine $m \geq 1$ in $0$.

1. Dimostra che $\delta_q = m$.
2. Trova $\delta$ nel punto $(0 : 1 : 0)$ della chiusura di $y^2 = x^4 - 1$, e confronta il genere con la @prop:brc-hyperelliptic-genus.
:::

::: exercise exr:acrv-origin {level=2}
Sia $C$ una cubica piana liscia. Per $P, Q \in C$ sia $P \ast Q$ il terzo punto sulla retta per $P$ e $Q$ (la tangente se $P = Q$). Sia $O \in C$ un punto qualsiasi.

1. Dimostra che $P + Q = O \ast (P \ast Q)$ è l'addizione che $A$ porta da $\mathbb{C}/\Lambda$ a $C$, dove $A$ ha punto base $O$.
2. Dimostra che la retta per due flessi distinti incontra $C$ in un terzo flesso, diverso da tutti e due.
:::

::: exercise exr:acrv-prove-extension {level=3}
Dimostra il @thm:acrv-finite-extension dal @lem:acrv-symmetric e dal @lem:acrv-values in un altro modo.

1. Sia $w$ con $n$ valori finiti distinti su una fibra sopra $t_1 \in \mathbb{C}$. Dimostra che l'equazione @eq:acrv-characteristic di $w$ è irriducibile su $\mathbb{C}(f)$, e che $\mathbb{C}(f, w)$ ha grado $n$ su $\mathbb{C}(f)$.
2. Sia $h \in \mathcal{M}(X)$. Dimostra che esiste una fibra su cui $w + c h$ ha $n$ valori finiti distinti per tutti tranne un numero finito di $c \in \mathbb{C}$, e che $\mathbb{C}(f, w, h)$ è un'estensione finita di $\mathbb{C}(f)$.
3. Concludi con l'elemento primitivo di questa estensione: puoi usare che è generato da $w + c h$ per tutti tranne un numero finito di $c \in \mathbb{C}$.
:::

::: exercise exr:acrv-prove-embedding {level=3}
Dimostra direttamente il @thm:acrv-very-ample. Sia $\deg D \geq 2g + 1$.

1. Calcola $l(D - p)$ e $l(D - p - q)$ dal @thm:rroc-riemann-roch.
2. Dimostra che $\varphi_D$ è iniettiva e che la sua derivata non è mai $0$.
:::

::: exercise exr:acrv-prove-canonical {level=3}
Sia $X$ di genere $g \geq 2$. Dimostra il @thm:acrv-canonical con i differenziali: supponi che ogni $\omega \in \Omega(X)$ con uno zero in $p$ abbia anche uno zero in $q$ (uno zero doppio in $p$ se $p = q$), e trova una funzione di grado $2$. Poi dimostra il viceversa.
:::

::: exercise exr:acrv-genus-three-quartic {level=3}
Sia $X$ di genere $3$, e supponi che non sia iperellittica. Sia $\omega_1, \omega_2, \omega_3$ una base di $\Omega(X)$, con $x = \omega_1/\omega_3$ e $y = \omega_2/\omega_3$. Questa è una dimostrazione della @prop:acrv-genus-three con un conteggio.

1. Dimostra che i $15$ monomi di grado $4$ in $x, y, 1$ stanno in $L(4K)$ con $K = \operatorname{div} \omega_3$, e che soddisfano una relazione lineare $F(x, y, 1) = 0$ con $F$ di grado $4$.
2. Dimostra che nessun polinomio omogeneo non nullo di grado minore di $4$ si annulla in $(x, y, 1)$. Usa il fatto che una retta generica incontra la curva canonica in $4$ punti distinti.
3. Deduci che $F$ è irriducibile, e che la curva canonica è $F = 0$.
:::

::: exercise exr:acrv-noether {level=4 source=noether1880}
Sia $X$ una superficie di genere $g \geq 3$ non iperellittica. Il teorema di Noether dice che per ogni $k \geq 1$ i prodotti di $k$ differenziali olomorfi generano lo spazio $L(kK) \, \omega^k$ dei differenziali olomorfi di ordine $k$, dove $K = \operatorname{div} \omega$.

1. Verifica il caso $g = 3$, $k = 2$.
2. Sia $g = 4$. Dimostra che la curva canonica $C \subset \mathbb{P}^3$ ha grado $6$, che sta su una quadrica irriducibile $Q = 0$, e che una certa forma cubica si annulla su $C$ e non è un multiplo di $Q$.
3. Usa il teorema di Noether per trovare il numero di quadriche indipendenti per la curva canonica per ogni $g \geq 3$.
:::

::: exercise exr:acrv-chow {level=4 source=chow1949}
Chiama un insieme chiuso $A \subseteq \mathbb{P}^n$ analitico se ogni punto di $A$ ha un intorno in cui $A$ è l'insieme degli zeri comuni di un numero finito di funzioni olomorfe.

1. Dimostra il teorema di Chow per $n = 1$: $A$ è un insieme finito (anche vuoto) oppure $\mathbb{P}^1$.
2. Sia $A \subset \mathbb{P}^n$ l'immagine di un embedding di una superficie di Riemann compatta. Quale risultato di questo capitolo è il teorema di Chow per $A$?
3. Dimostra che nessun polinomio non nullo si annulla sul grafico $w = e^z$ in $\mathbb{C}^2$. Quale condizione del teorema di Chow viola l'insieme dei punti $(z : e^z : 1)$ in $\mathbb{P}^2$?
:::

::: exercise exr:acrv-compute {level=2 compute=true}
Usa la funzione `Relations` del pacchetto `curves`.

1. Per $\wp$ e $\wp'$ con $G_4 = \frac{1}{15}$ e $G_6 = 0$ prendi $N = 6$. Per $x$ e $y$ su $y^2 = x^5 - 1$ prendi $N = 10$. Confronta con il testo.
2. Per $x$ e $y$ prendi $N = 12$. Quanti monomi e quante relazioni indipendenti ci sono? Spiega il secondo numero.
3. Trova la relazione tra $\wp$ e $\wp''$ per i numeri della parte 1.
:::

::: exercise exr:acrv-lean {level=2 lean=true}
Dimostra in Lean i calcoli del genere per una quartica piana liscia e per la chiusura di $y^2 = x^5 - 1$.

```lean
import Mathlib.Tactic.NormNum

example : (4 - 1) * (4 - 2) / 2 = 3 ∧ (5 - 1) * (5 - 2) / 2 - 4 = 2 := by
  sorry
```
:::
