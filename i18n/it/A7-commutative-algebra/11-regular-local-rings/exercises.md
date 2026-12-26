---
title: Esercizi
source: content/A7-commutative-algebra/11-regular-local-rings/exercises.md
source_hash: "b59acc99"
translator: agent
reviewed_by: ""
---

::: exercise exr:rlr-cusp {level=1}
Sia $A$ l'anello locale della cuspide $y^2 = x^3$ nell'origine. Dimostra dalle definizioni che $\operatorname{edim} A = 2$ e $\dim A = 1$. Dai una catena di primi di lunghezza $1$.
:::

::: exercise exr:rlr-dvr-examples {level=1}
Mostra che $\mathbb{Z}_{(p)}$ e $k[[x]]$ sono anelli locali regolari di dimensione $1$. Per ciascuno dai due sistemi regolari di parametri diversi.
:::

::: exercise exr:rlr-cone-vertex {level=1}
Mostra che l'anello locale del cono $xz = y^2$ nell'origine ha dimensione di immersione $3$ e dimensione $2$. Poi calcola entrambi i numeri nel punto $(1, 1, 1)$.
:::

::: exercise exr:rlr-table {level=1}
Calcola $\dim A$ e $\operatorname{edim} A$ per quattro anelli locali, e indica quali sono regolari: $\mathbb{Z}/8$, le due rette $k[x, y]/(xy)$ in $(0, 0)$ e in $(1, 0)$, e $k[x, y]/(x^2, xy)$ in $(0, 0)$.
:::

::: exercise exr:rlr-polynomial-local {level=2}
Segui la dimostrazione della @prop:rlr-polynomial-local per il nucleo $\mathfrak{n}$ di $\mathbb{Q}[x, y, z] \to \mathbb{R}$ con $x \mapsto \sqrt 2$, $y \mapsto \sqrt 3$ e $z \mapsto \sqrt 6$.

1. Trova i campi $K_1$, $K_2$ e $K_3$, e generatori $h_1, h_2, h_3$ di $\mathfrak{n}$.
2. Nella dimostrazione generale, sia $K_{i-1}[x_i] \to K_i$ l'applicazione indotta. Mostra che il suo nucleo è generato dal polinomio minimo della classe di $x_i$ su $K_{i-1}$.
3. Deduci che $\dim_k P/\mathfrak{n}$ è il prodotto dei gradi di questi polinomi minimi.
:::

::: exercise exr:rlr-dimension-one {level=2}
Sia $A$ un anello locale noetheriano il cui ideale massimale $(\pi)$ è principale.

1. Mostra che ogni elemento non nullo di $A$ è della forma $u\pi^r$ con $u$ elemento invertibile e $r \ge 0$.
2. Supponi che $\pi^n = 0$ e $\pi^{n-1} \ne 0$. Elenca gli ideali di $A$, e mostra che $\dim A = 0$ e $\ell(A) = n$. Dai un esempio per ogni $n \ge 1$.
3. Dimostra di nuovo la @prop:rlr-dimension-one, a partire dal @thm:rlr-domain e dal @thm:dede-dvr.
:::

::: exercise exr:rlr-quotient {level=2}
Sia $A = k[x, y, z]_{(x, y, z)}$.

1. Stabilisci per la @prop:rlr-quotient quali tra $A/(x + yz, y)$, $A/(z - xy)$, $A/(xy, z)$ e $A/(x - y^2, x + y^2)$ sono regolari, dove $2 \ne 0$ in $k$.
2. Sia $B$ un anello locale regolare di dimensione $d$ e $x_1, \dots, x_d$ un sistema regolare di parametri. Dimostra che $(x_1, \dots, x_i)$ è un primo di altezza $i$ per ogni $i$.
3. Siano $I$ e $J$ ideali di $B$ tali che $B/I$ e $B/J$ siano regolari di dimensioni $a$ e $b$, e supponi che $I + J = \mathfrak{m}$. Dimostra che $a + b \le d$.
:::

::: exercise exr:rlr-node {level=2}
Sia $f = y^2 - x^2 - x^3$ su un campo algebricamente chiuso $k$. Trova tutti i punti di $f = 0$ dove la matrice jacobiana ha rango $0$. Tratta anche le caratteristiche $2$ e $3$. Poi trova la retta tangente in $(3, 6)$ in caratteristica $0$.
:::

::: exercise exr:rlr-twisted-cubic {level=2}
Sia $k$ algebricamente chiuso e $X = \{(t, t^2, t^3)\} \subset k^3$.

1. Mostra che $I(X) = (y - x^2, z - x^3)$ e $k[X] \cong k[t]$. Deduci senza derivate che $X$ è regolare in ogni punto.
2. I polinomi $y - x^2$ e $(z - x^3)^2$ hanno lo stesso insieme degli zeri $X$. Calcola il rango della loro matrice jacobiana nei punti di $X$. Perché questo non contraddice il @thm:rlr-jacobian?
:::

::: exercise exr:rlr-sqrt3 {level=2}
Sia $A = \mathbb{Z}[\sqrt{-3}]$ e $\mathfrak{p} = (2, 1 + \sqrt{-3})$.

1. Mostra che $A/\mathfrak{p} \cong \mathbb{F}_2$ e che $\mathfrak{p}^2 = 2\mathfrak{p}$.
2. Deduci che $\mathfrak{p}/\mathfrak{p}^2$ ha $4$ elementi, e che $A_{\mathfrak{p}}$ ha dimensione $1$ e dimensione di immersione $2$.
3. Fai lo stesso per $\mathfrak{q} = (2, 1 + \sqrt{-5})$ in $\mathbb{Z}[\sqrt{-5}]$. Mostra che $\mathfrak{q}^2 = (2)$, e che la localizzazione in $\mathfrak{q}$ è regolare.
:::

::: exercise exr:rlr-domain {level=3}
Dimostra di nuovo il @thm:rlr-domain, a partire dal @thm:rlr-graded. Sia $A$ un anello locale noetheriano e $G = \operatorname{gr}_{\mathfrak{m}}(A)$.

1. Mostra che ogni $a \in A$ non nullo ha un massimo $r$ tale che $a \in \mathfrak{m}^r$. La sua forma iniziale è la classe di $a$ in $\mathfrak{m}^r/\mathfrak{m}^{r+1}$.
2. Mostra che $A$ è un dominio se $G$ è un dominio, e deduci il teorema.
3. Mostra con la cuspide che $A$ può essere un dominio quando $G$ non lo è.
:::

::: exercise exr:rlr-graded {level=3}
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano di dimensione $d \ge 1$ con $\mathfrak{m} = (x_1, \dots, x_d)$. Questo esercizio riscrive il @thm:rlr-graded in termini di elementi.

1. Sia $g$ una forma di grado $s \ge 1$ in $S = k[X_1, \dots, X_d]$ con $g \neq 0$. Dimostra l'@eq:rlr-too-small sotto l'ipotesi che $\varphi(g) = 0$, e trova il termine direttore del suo secondo membro.
2. Sia $F \in A[X_1, \dots, X_d]$ una forma di grado $s$ con $F(x_1, \dots, x_d) = 0$. Mostra che tutti i coefficienti di $F$ appartengono a $\mathfrak{m}$.
3. Per $d = 2$, mostra che $ax_1 = bx_2$ in $A$ implica $a = cx_2$ e $b = cx_1$ per un certo $c \in A$.
:::

::: exercise exr:rlr-completion {level=3}
Sia $(A, \mathfrak{m}, k)$ un anello locale regolare di dimensione $d$ che contiene un campo $K$ che l'applicazione $A \to k$ manda isomorficamente su $k$. Sia $x_1, \dots, x_d$ un sistema regolare di parametri.

1. Mostra che $X_i \mapsto x_i$ definisce un omomorfismo $\psi : K[[X_1, \dots, X_d]] \to \hat A$.
2. Mostra che $\psi$ è suriettiva, trovando i termini di una serie grado per grado.
3. Mostra che $\psi$ è iniettiva, per il @thm:rlr-graded applicato a $\hat A$. Quindi $A$ si immerge in un anello di serie formali.
4. Scrivi $y$ come serie di potenze in $x$ fino all'ordine $3$ per la circonferenza $x^2 + (y - 1)^2 = 1$ nell'origine su $\mathbb{Q}$.
:::

::: exercise exr:rlr-hypersurface {level=3}
Sia $k$ algebricamente chiuso, $f \in P = k[x_1, \dots, x_n]$ irriducibile, e $X = V(f)$.

1. Mostra che $I(X) = (f)$ e $\dim k[X] = n - 1$. Dimostra il @thm:rlr-jacobian per $X$ dal @cor:rlr-hypersurface e dall'@eq:rlr-taylor.
2. Supponi che tutte le $\partial f/\partial x_j$ si annullino su $X$. Mostra che sono $0$ come polinomi.
3. Deduci che $\operatorname{char} k = p > 0$ e che $f$ è una $p$-esima potenza, il che è falso. Quindi $X$ ha un punto regolare.
:::

::: exercise exr:rlr-zariski {level=4 source=zariski1947}
Su un campo che non è perfetto, un anello locale può essere regolare anche quando non supera il criterio delle derivate. Sia $\operatorname{char} k = p > 0$, e sia $t \in k$ senza radice $p$-esima in $k$. Pon $f = y^2 - x^p + t$ in $P = k[x, y]$ e $\mathfrak{n} = (y, x^p - t)$.

1. Mostra che $\mathfrak{n}$ è un ideale massimale che contiene $f$, e che $(P/(f))_{\mathfrak{n}}$ è un DVR con uniformizzante $y$.
2. Mostra che $\partial f/\partial x$ e $\partial f/\partial y$ appartengono a $\mathfrak{n}$. Quindi il rango della matrice jacobiana su $P/\mathfrak{n}$ è $0$.
3. Sia $K$ una chiusura algebrica di $k$ e $\tau \in K$ con $\tau^p = t$. Mostra che l'anello locale di $K[x, y]/(f)$ in $(\tau, 0)$ non è regolare.
4. Sia $k$ un campo qualsiasi, $\mathfrak{n}$ un ideale massimale di $k[x_1, \dots, x_n]$ con campo residuo $\kappa$, e $I = (f_1, \dots, f_m) \subseteq \mathfrak{n}$. Sia $r$ il rango di $(\partial f_i/\partial x_j)$ su $\kappa$. Mostra che l'anello locale $A$ di $P/I$ in $\mathfrak{n}$ ha $\operatorname{edim} A \le n - r$. Quindi $r = n - \dim A$ implica che $A$ è regolare.
:::

::: exercise exr:rlr-ufd {level=4 source=auslanderbuchsbaum1959}
Auslander e Buchsbaum hanno dimostrato che ogni anello locale regolare è un dominio a fattorizzazione unica. Sia $(A, \mathfrak{m}, k)$ un anello locale regolare di dimensione $d \ge 2$ e $\mathfrak{p}$ un primo di altezza $1$.

1. Mostra che esiste $x \in \mathfrak{m}$ fuori da $\mathfrak{m}^2$ e fuori da $\mathfrak{p}$, e che $B = A/(x)$ è un anello locale regolare di dimensione $d - 1$.
2. Supponi che l'immagine di $\mathfrak{p}$ in $B$ sia un ideale principale. Mostra che $\mathfrak{p}$ è principale.
3. Sia $d = 2$. Mostra che $A$ è un dominio a fattorizzazione unica.
4. Quale passaggio del punto 3 non vale più per $d = 3$?
:::

::: exercise exr:rlr-compute {level=2 compute=true}
Prendi le curve $y^2 = x^3 + x^2$, $y^2 = x^3$ e $y^2 = x^3 - x$ su $\mathbb{Q}$.

1. Elenca i punti $(a, b)$ su ciascuna curva per cui i numeratori e i denominatori di $a$ e $b$ sono in valore assoluto al più $12$. Esegui l'@alg:rlr-jacobian in ciascuno di essi, e trova quelli singolari.
2. Questa ricerca controlla solo un numero finito di punti razionali. Mostra a mano che le curve non hanno altri punti singolari, nemmeno con coordinate in una chiusura algebrica di $\mathbb{Q}$.
3. In quali caratteristiche la terza curva ha un punto singolare?
:::

::: exercise exr:rlr-lean {level=2 lean=true}
Mathlib scrive lo spazio cotangente di un anello locale come `CotangentSpace`. Dimostra che è nullo esattamente quando l'anello locale noetheriano è un campo.

```lean
import Mathlib

open IsLocalRing

example (R : Type*) [CommRing R] [IsLocalRing R] [IsNoetherianRing R] :
    Module.finrank (ResidueField R) (CotangentSpace R) = 0 ↔ IsField R := by
  sorry
```
:::
