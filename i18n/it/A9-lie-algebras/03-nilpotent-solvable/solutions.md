---
title: Soluzioni
source: content/A9-lie-algebras/03-nilpotent-solvable/solutions.md
source_hash: "bd10c6c4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nsol-opening
1. Con $a = E_{11} + E_{23}$ e $b = E_{12} + E_{33}$, si ha $ab = E_{12} + E_{23}$ e $ba = E_{13}$. Quindi $[a, b] = E_{12} - E_{13} + E_{23}$, con diagonale $0$.
2. $[N_1, N_2] \subseteq N_3 = kE_{14}$, e $[E_{12}, E_{24}] = E_{14}$. Quindi $[N_1, N_2] = kE_{14}$, con base $E_{14}$.
3. Sì. Per $b \in \mathfrak{b}_3$, si ha $bE_{13} = b_{11}E_{13}$ ed $E_{13}b = b_{33}E_{13}$, quindi $[b, E_{13}] = (b_{11} - b_{33})E_{13}$.
:::

::: answer chk:nsol-solvable
1. La retta $kx$ non è un ideale, poiché $[y, x] = -y \notin kx$. La retta $ky$ è un ideale, poiché $[x, y] = y$ e $[y, y] = 0$.
2. Il punto 1, poiché un ideale è una sottoalgebra.
3. Entrambe le algebre sono risolubili, quindi $\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$ e $\operatorname{Rad} \mathfrak{n}_3 = \mathfrak{n}_3$.
:::

::: answer chk:nsol-nilpotent
1. $L^1 = ky$ e $L^2 = [L, ky] = ky$, poiché $[x, y] = y$. La serie si ferma a $ky$, quindi $L$ non è nilpotente.
2. No, quando la caratteristica non è $2$. Allora $[E_{11} - E_{22}, E_{12}] = 2E_{12}$, quindi $(\operatorname{ad}(E_{11} - E_{22}))^j E_{12} = 2^j E_{12} \ne 0$ per ogni $j$. In caratteristica $2$, $E_{11} - E_{22} = E_{11} + E_{22}$ è l'identità, quindi $\operatorname{ad}(E_{11} - E_{22}) = 0$ e l'elemento è ad-nilpotente.
3. L'identità $I$, oppure una qualsiasi matrice scalare non nulla: $\operatorname{ad} I = 0$, ma $I^j = I \ne 0$.
:::

::: answer chk:nsol-engel
1. No. $[E_{12}, E_{23}] = E_{13}$ non appartiene al sottospazio generato.
2. Per il @cor:nsol-strict-triangular, $L \subseteq \mathfrak{n}_2$ in una base opportuna, e $\dim \mathfrak{n}_2 = 1$.
3. Sì. $\mathfrak{n}_3^2 = [\mathfrak{n}_3, [\mathfrak{n}_3, \mathfrak{n}_3]] = 0$, quindi $(\operatorname{ad} x)^2 y = [x, [x, y]] = 0$ per ogni $x$ e $y$.
:::

::: answer chk:nsol-lie
1. I multipli non nulli di $e_1$. Se $v = (v_1, v_2)$ è un autovettore di $E_{12}$, allora $E_{12}v = v_2 e_1$ è un multiplo di $v$, il che impone $v_2 = 0$. Ogni elemento di $\mathfrak{b}_2$ manda $e_1$ in un multiplo di $e_1$.
2. $U$ è invariante rispetto ad $a$ e rispetto a $x$, quindi $[a, x]|_U$ è il commutatore di $a|_U$ e $x|_U$. La traccia di un commutatore è $0$.
3. No. $[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$, che non è risolubile e quindi non è nilpotente. Il corollario richiede $L$ risolubile, e $\mathfrak{gl}_2$ non lo è.
:::

::: answer chk:nsol-limits
1. $x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ e $y = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}$. Allora $yx = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$ e $xy = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$, quindi $[y, x] = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, che è $x$ modulo $2$.
2. No. Un autovettore comune sarebbe un autovettore di $J$, e $J$ non ne ha in $\mathbb{R}^2$.
3. $(e + f)^2 = I$, quindi $e + f$ non è nilpotente. Ha autovalori $1$ e $-1$, quindi è coniugato a $h$, e $\operatorname{ad}(e + f)$ ha autovalori $2, 0, -2$. Quindi non è ad-nilpotente.
:::

::: answer chk:nsol-low-dimension
1. Nel punto 4, con $\mu = 1$. Lì $\operatorname{ad} x$ è l'identità su $D$.
2. $Z(L_\mu) = 0$. Se $u = ax + by + cz$ è centrale, allora $[x, u] = by + \mu cz = 0$ dà $b = c = 0$, e $[u, y] = ay = 0$ dà $a = 0$.
3. L'algebra abeliana e l'algebra di Heisenberg. Le altre hanno una serie centrale discendente che si ferma a $[L, L] \ne 0$.
:::

::: answer chk:nsol-semisimple
1. No. $L_\mu$ è risolubile, poiché $[L_\mu, L_\mu]$ è abeliano. Quindi $\operatorname{Rad} L_\mu = L_\mu$.
2. $\operatorname{Rad} L = \mathbb{C}z$. La retta $\mathbb{C}z$ è un ideale abeliano, e l'immagine di $\operatorname{Rad} L$ in $L/\mathbb{C}z \cong \mathfrak{sl}_2$ è un ideale risolubile, quindi è $0$.
3. $Z(L)$ è un ideale abeliano di $L$, quindi è $0$ per la @prop:nsol-no-abelian.
:::

::: solution exr:nsol-derived-b3
L'algebra $\mathfrak{b}_3$ ha base $E_{11}, E_{22}, E_{33}, E_{12}, E_{13}, E_{23}$. Ogni parentesi ha diagonale $0$, quindi $\mathfrak{b}_3^{(1)} \subseteq \mathfrak{n}_3$. Inoltre $[E_{11}, E_{12}] = E_{12}$, $[E_{11}, E_{13}] = E_{13}$ e $[E_{22}, E_{23}] = E_{23}$, quindi $\mathfrak{b}_3^{(1)} = \mathfrak{n}_3$, con base $E_{12}, E_{13}, E_{23}$. In $\mathfrak{n}_3$ l'unica parentesi non nulla tra vettori della base è $[E_{12}, E_{23}] = E_{13}$, quindi $\mathfrak{b}_3^{(2)} = kE_{13}$. Allora $\mathfrak{b}_3^{(3)} = [kE_{13}, kE_{13}] = 0$. Le dimensioni sono $6, 3, 1, 0$. I termini $kE_{13}$ e $0$ sono abeliani. I termini $\mathfrak{b}_3$ e $\mathfrak{n}_3$ non lo sono.
:::

::: solution exr:nsol-lower-central-n4
Per la regola dei livelli, $\mathfrak{n}_4^i \subseteq N_{i+1}$. Il termine $\mathfrak{n}_4^0 = N_1$ ha base $E_{12}, E_{13}, E_{14}, E_{23}, E_{24}, E_{34}$. Poiché $E_{13} = [E_{12}, E_{23}]$, $E_{24} = [E_{23}, E_{34}]$ e $E_{14} = [E_{12}, E_{24}]$, si ottiene $\mathfrak{n}_4^1 = N_2$, con base $E_{13}, E_{14}, E_{24}$. Inoltre $E_{14} = [E_{12}, E_{24}]$ appartiene a $[N_1, N_2]$, quindi $\mathfrak{n}_4^2 = N_3 = kE_{14}$. Infine $\mathfrak{n}_4^3 \subseteq N_4 = 0$. Le dimensioni sono $6, 3, 1, 0$.

La serie derivata inizia nello stesso modo, con $\mathfrak{n}_4^{(1)} = N_2$. Ma $\mathfrak{n}_4^{(2)} = [N_2, N_2] \subseteq N_4 = 0$. Quindi la serie derivata ha le dimensioni $6, 3, 0$ ed è più corta.
:::

::: solution exr:nsol-b2
1. $[\mathfrak{b}_2, \mathfrak{b}_2] = kE_{12}$, poiché ogni parentesi ha diagonale $0$ e $[E_{11}, E_{12}] = E_{12}$. Allora $L^{(2)} = 0$, quindi la serie derivata ha dimensioni $3, 1, 0$, e $L$ è risolubile. Per la serie centrale discendente, $L^1 = kE_{12}$ e $L^2 = [L, kE_{12}]$ contiene $[E_{11}, E_{12}] = E_{12}$. Quindi $L^i = kE_{12}$ per ogni $i \ge 1$, le dimensioni sono $3, 1, 1, \dots$, e $L$ non è nilpotente.
2. $\operatorname{ad} E_{11}$ manda $E_{11} \mapsto 0$, $E_{12} \mapsto E_{12}$ e $E_{22} \mapsto 0$. La sua matrice è $\operatorname{diag}(0, 1, 0)$, con autovalore $1$. Quindi $E_{11}$ non è ad-nilpotente. Ciò è coerente con il @thm:nsol-engel: poiché $L$ non è nilpotente, qualche elemento non è ad-nilpotente, ed $E_{11}$ è uno di questi.
:::

::: solution exr:nsol-ad-h
Da $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$, le matrici nella base $e, h, f$ sono

$$
\operatorname{ad} e = \begin{pmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}, \quad \operatorname{ad} h = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{pmatrix}, \quad \operatorname{ad} f = \begin{pmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{pmatrix}.
$$

Le applicazioni $\operatorname{ad} e$ e $\operatorname{ad} f$ sono strettamente triangolari, quindi sono nilpotenti, con $(\operatorname{ad} e)^3 = (\operatorname{ad} f)^3 = 0$. Per esempio $f \mapsto h \mapsto -2e \mapsto 0$. L'applicazione $\operatorname{ad} h$ ha autovalore $2 \ne 0$, quindi $h$ non è ad-nilpotente. Per il @thm:nsol-engel, $\mathfrak{sl}_2$ non è nilpotente.
:::

::: solution exr:nsol-solvable-closed
1. $K^0 = K \subseteq L = L^0$, e se $K^i \subseteq L^i$, allora $K^{i+1} = [K, K^i] \subseteq [L, L^i] = L^{i+1}$. Per un omomorfismo $\pi$, si ha $\pi([A, B]) = [\pi A, \pi B]$ per sottospazi $A$ e $B$, quindi per induzione $\pi(L^{i+1}) = [\pi L, \pi(L^i)] = [\pi L, (\pi L)^i] = (\pi L)^{i+1}$. Se $L^n = 0$, allora $K^n = 0$ e $(\pi L)^n = 0$. Un quoziente $L/I$ è l'immagine dell'applicazione $L \to L/I$.
2. $J = kE_{12}$ è abeliano, quindi nilpotente. In $\mathfrak{b}_2/J$ ogni parentesi di rappresentanti sta in $J$, quindi il quoziente è abeliano di dimensione $2$ e nilpotente. Ma $\mathfrak{b}_2$ non è nilpotente, per l'@exr:nsol-b2.
3. $Z(\mathfrak{b}_2) = kI$, per l'@exr:nsol-center. Ogni sottospazio di $Z(L)$ è un ideale, quindi gli ideali sono $0$ e $kI$. Il quoziente $L/0 = \mathfrak{b}_2$ non è nilpotente. In $L/kI$ le classi $\bar{E}_{11}$ e $\bar{E}_{12}$ formano una base, e $[\bar{E}_{11}, \bar{E}_{12}] = \bar{E}_{12} \ne 0$. Quindi $L/kI$ è l'algebra con $[x, y] = y$, che non è nilpotente. Questo è coerente con la @prop:nsol-center, punto 2: se $L/kI$ fosse nilpotente, allora $L/Z(L)$ sarebbe nilpotente, e lo sarebbe anche $L$.
:::

::: solution exr:nsol-center
1. Sia $z \in Z(\mathfrak{n}_n)$. La matrice $zE_{i,i+1}$ ha la colonna $i$ di $z$ nella colonna $i + 1$ e $0$ altrove. La matrice $E_{i,i+1}z$ ha la riga $i + 1$ di $z$ nella riga $i$ e $0$ altrove. Confrontiamo gli elementi $(r, i+1)$ con $r \ne i$: $z_{ri} = 0$. L'elemento $(i, i+1)$ dà $z_{ii} = z_{i+1,i+1}$, ed entrambi sono $0$. Quindi le colonne da $1$ a $n - 1$ di $z$ sono nulle. Allo stesso modo, confrontando la riga $i$ si ottiene che le righe da $2$ a $n$ sono nulle. Quindi $z \in kE_{1n}$. Viceversa $E_{ij}E_{1n} = 0$ e $E_{1n}E_{ij} = 0$ per $i < j$, poiché $j \ne 1$ e $i \ne n$.
2. Sia $z \in Z(\mathfrak{b}_n)$. Per $j \ne i$, l'elemento $(i, j)$ di $[E_{ii}, z]$ è $z_{ij}$, quindi $z$ è diagonale. Inoltre $[z, E_{i,i+1}] = (z_{ii} - z_{i+1,i+1})E_{i,i+1} = 0$, quindi tutti gli elementi diagonali sono uguali e $z \in kI$. Le matrici scalari sono centrali.
3. $\mathfrak{b}_2$ ha $Z(\mathfrak{b}_2) = kI \ne 0$ e non è nilpotente.
4. Per la regola dei livelli e per l'@ex:nsol-nilpotent-examples, $\mathfrak{n}_n^i \subseteq N_{i+1}$. Per l'inclusione inversa procediamo per induzione su $i$, partendo da $\mathfrak{n}_n^0 = N_1$. Se $\mathfrak{n}_n^i = N_{i+1}$, un elemento $E_{ab}$ di livello almeno $i + 2$ è $[E_{a,a+1}, E_{a+1,b}]$ con $E_{a+1,b} \in N_{i+1}$. Quindi $N_{i+2} \subseteq \mathfrak{n}_n^{i+1}$, e $\mathfrak{n}_n^i = N_{i+1}$ per ogni $i$. L'ultimo termine non nullo è $N_{n-1} = kE_{1n} = Z(\mathfrak{n}_n)$. In $L = \mathfrak{n}_3 \oplus kc$ con $c$ centrale, $L^1 = kE_{13}$ e $L^2 = 0$. L'ultimo termine non nullo è $kE_{13}$, ma $Z(L)$ è il sottospazio generato da $E_{13}$ e $c$.
:::

::: solution exr:nsol-ad-of-nilpotent
1. La dimostrazione del @lem:nsol-ad-of-nilpotent dà

$$
(\operatorname{ad} x)^j y = \sum_{i=0}^{j} (-1)^{j-i} \binom{j}{i} x^i y x^{j-i}.
$$

Qui $x^2 = E_{13}$ e $x^3 = 0$. Per $j = 4$ l'unico termine con $i \le 2$ e $4 - i \le 2$ è $i = 2$. Dà $\binom{4}{2} x^2 E_{31} x^2 = 6E_{13}E_{31}E_{13} = 6E_{13}$. Quindi $(\operatorname{ad} x)^4 \ne 0$, mentre $(\operatorname{ad} x)^5 = 0$ per il lemma con $n = 3$.
2. Ora $x^{n-1} = E_{1n}$ e $x^n = 0$. Per $j = 2n - 2$, l'unico termine con $i \le n - 1$ e $j - i \le n - 1$ è $i = n - 1$, con segno $(-1)^{n-1}$. Dà $(-1)^{n-1}\binom{2n-2}{n-1} E_{1n}E_{n1}E_{1n} = (-1)^{n-1}\binom{2n-2}{n-1} E_{1n}$. Per $n = 2, 3, 4, 5$ i coefficienti sono $-2, 6, -20, 70$. Quindi $(\operatorname{ad} x)^{2n-2} \ne 0$ su $\mathbb{Q}$.
:::

::: solution exr:nsol-sl2-nilpotent-basis
1. Ci sono $n(n-1)$ matrici $E_{ij}$ con $i \ne j$ e $n - 1$ matrici $u_i = h_i + E_{i,i+1} - E_{i+1,i}$, quindi in totale $n^2 - 1 = \dim \mathfrak{sl}_n$. Sono linearmente indipendenti. In una relazione di dipendenza, la parte diagonale è una combinazione degli $h_i$ indipendenti, quindi i coefficienti degli $u_i$ sono $0$. Allora anche quelli delle $E_{ij}$ sono $0$. Ogni $E_{ij}$ con $i \ne j$ ha quadrato $0$. La matrice $u_i$ è il blocco $\begin{pmatrix} 1 & 1 \\ -1 & -1 \end{pmatrix}$ nelle righe e colonne $i$ e $i + 1$, e questo blocco ha quadrato $0$.
2. Il sottospazio generato da $E_{12}$, $E_{21}$ e $h_1$ è una copia di $\mathfrak{sl}_2$, che non è risolubile. Per la @prop:nsol-solvable-closed, $\mathfrak{sl}_n$ non è risolubile, quindi non è nilpotente per la @prop:nsol-nilpotent-solvable. L'elemento $h_1$ soddisfa $[h_1, E_{12}] = 2E_{12}$, quindi non è ad-nilpotente.
3. Una matrice nilpotente ha polinomio caratteristico $t^n$, quindi la sua traccia è $0$. Dunque tutte le matrici nilpotenti stanno in $\mathfrak{sl}_n \ne \mathfrak{gl}_n$, e non generano $\mathfrak{gl}_n$.
:::

::: solution exr:nsol-irreducible-one
1. Un modulo di dimensione $1$ è un omomorfismo $\rho \colon L \to \mathfrak{gl}_1 = \mathbb{C}$, e $\mathfrak{gl}_1$ è abeliano. Quindi $\rho(E_{12}) = \rho([E_{11}, E_{12}]) = [\rho(E_{11}), \rho(E_{12})] = 0$. Viceversa, dato $(a, b)$, poniamo $\rho(E_{11}) = a$, $\rho(E_{22}) = b$ e $\rho(E_{12}) = 0$. Le parentesi $[E_{11}, E_{12}] = E_{12}$, $[E_{22}, E_{12}] = -E_{12}$ e $[E_{11}, E_{22}] = 0$ vengono tutti mandati in $0 = 0$, quindi $\rho$ è un omomorfismo.
2. $\mathfrak{b}_2$ è risolubile, quindi per il @cor:nsol-irreducible-one ogni modulo irriducibile di dimensione finita ha dimensione $1$, e il punto 1 lo descrive.
3. La retta $\mathbb{C}e_1$ è un sottomodulo, quindi $\mathbb{C}^2$ non è irriducibile. Un sottomodulo di dimensione $1$ è una retta di autovettori comuni, e per il @chk:nsol-lie l'unica è $\mathbb{C}e_1$. Quindi $\mathbb{C}^2$ non è somma di due rette di questo tipo.
:::

::: solution exr:nsol-dim-three-series
Nell'ordine della @prop:nsol-dim-three, con $\mu \ne 0$:

| Algebra | Serie derivata | Serie centrale discendente | $\dim Z(L)$ |
| --- | --- | --- | --- |
| abeliana | 3, 0 | 3, 0 | 3 |
| di Heisenberg | 3, 1, 0 | 3, 1, 0 | 1 |
| $[x, y] = y$ più una retta | 3, 1, 0 | 3, 1, 1 | 1 |
| $L_\mu$ | 3, 2, 0 | 3, 2, 2 | 0 |
| blocco di Jordan | 3, 2, 0 | 3, 2, 2 | 0 |
| $\mathfrak{sl}_2$ | 3, 3 | 3, 3 | 0 |

Per $L_\mu$ e l'algebra di Jordan, $L^2 = [L, D] = \operatorname{ad} x(D) = D$, poiché $\operatorname{ad} x|_D$ è invertibile. Tutte tranne $\mathfrak{sl}_2$ sono risolubili. Solo l'algebra abeliana e l'algebra di Heisenberg sono nilpotenti. Il test `TestDimThree` verifica questi numeri, con $\mu = 3$.
:::

::: solution exr:nsol-compute-series
Le funzioni forniscono i seguenti elenchi.

| $n$ | serie derivata di $\mathfrak{b}_n$ | serie centrale discendente di $\mathfrak{n}_n$ | serie derivata di $\mathfrak{n}_n$ |
| --- | --- | --- | --- |
| 3 | 6, 3, 1, 0 | 3, 1, 0 | 3, 1, 0 |
| 4 | 10, 6, 3, 0 | 6, 3, 1, 0 | 6, 3, 0 |
| 5 | 15, 10, 6, 1, 0 | 10, 6, 3, 1, 0 | 10, 6, 1, 0 |
| 6 | 21, 15, 10, 3, 0 | 15, 10, 6, 3, 1, 0 | 15, 10, 3, 0 |

La serie centrale discendente di $\mathfrak{b}_n$ si arresta in $\mathfrak{n}_n$, con le dimensioni $6, 3, 3$, poi $10, 6, 6$, poi $15, 10, 10$, poi $21, 15, 15$. La lunghezza derivata di $\mathfrak{n}_n$ è minore della sua lunghezza centrale per $n = 4, 5, 6$. Per $n = 3$ entrambe valgono $2$.
:::

::: solution exr:nsol-lean
```lean
import Mathlib

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] [FiniteDimensional K L]
    (h : ∀ x : L, IsNilpotent (LieAlgebra.ad K L x)) : LieRing.IsNilpotent L := by
  exact (LieAlgebra.isNilpotent_iff_forall (R := K)).mpr h
```

Il nome `LieAlgebra.isNilpotent_iff_forall` corrisponde al @thm:nsol-engel in Mathlib. L'argomento `(R := K)` nomina il campo, che Lean non riesce a determinare dall'obiettivo.
:::

::: solution exr:nsol-engel-common
1. Per $a \in K$, $\operatorname{ad} a$ manda $L$ in $L$ e $K$ in $K$, quindi agisce su $L/K \ne 0$. Per il @lem:nsol-ad-of-nilpotent, $\operatorname{ad} a$ è nilpotente su $\mathfrak{gl}(V)$, quindi è nilpotente su $L/K$. L'immagine di $K$ in $\mathfrak{gl}(L/K)$ è un'algebra di Lie di applicazioni nilpotenti di dimensione al più $\dim K < \dim L$. Per induzione essa annulla una qualche classe non nulla $y + K$. Quindi $y \notin K$ e $[a, y] \in K$ per ogni $a \in K$.
2. Se $L \ne 0$, prendiamo $K_1 = kx$ per un certo $x \ne 0$. Se $K_i \ne L$, il punto 1 dà $y \notin K_i$ con $[y, K_i] \subseteq K_i$. Allora $K_{i+1} = K_i + ky$ è chiuso rispetto alle parentesi di Lie, e $K_i$ è un ideale di esso. La dimensione aumenta di $1$ a ogni passo, quindi la catena raggiunge $L$.
3. Se $L = 0$, ogni vettore non nullo funziona. Altrimenti $W_0 = V \ne 0$. Supponiamo $W_i \ne 0$ e $K_{i+1} = K_i + ky$. Per $w \in W_i$ e $a \in K_i$, $a(yw) = y(aw) - [y, a]w = 0$, poiché $[y, a] \in K_i$. Quindi $y$ manda $W_i$ in $W_i$. È nilpotente lì, quindi annulla qualche $w \ne 0$ in $W_i$. Questo $w$ è annullato da $K_i$ e da $y$, quindi $w \in W_{i+1}$. Alla fine $W_m \ne 0$, e ogni vettore non nullo di $W_m$ è annullato da $L$.
:::

::: solution exr:nsol-invariance
1. La dimostrazione del @lem:nsol-invariance usa la caratteristica solo nell'ultima riga. Lì $m = \dim U \le n < p$ e $m \ge 1$, quindi $m \ne 0$ in $k$, e $m\lambda([a, x]) = 0$ dà comunque $\lambda([a, x]) = 0$.
2. La dimostrazione del @thm:nsol-lie usa tre fatti. Un'algebra risolubile $L \ne 0$ ha un ideale $K$ di codimensione $1$, il che vale su ogni campo. Il lemma vale per il punto 1, poiché ogni sottoalgebra agisce sullo stesso $V$. Inoltre ogni applicazione di uno spazio $W \ne 0$ ha un autovettore, poiché $k$ è algebricamente chiuso. Quindi la stessa induzione funziona.
3. Sulla chiusura algebrica di $\mathbb{F}_p$, la @prop:nsol-char-p fornisce una sottoalgebra risolubile di $\mathfrak{gl}(V)$ con $\dim V = p$ e senza autovettore comune.
:::

::: solution exr:nsol-char-p
1. Qui $x e_i = e_{i+1}$ con indici modulo $5$, quindi $x^5 = 1$. Un autovalore $c$ di $x$ soddisfa $c^5 = 1$, e $c^5 - 1 = (c - 1)^5$ in $\mathbb{F}_5$, quindi $c = 1$. Il vettore $v = \sum v_i e_i$ soddisfa $xv = \sum v_{i-1} e_i$. Quindi $xv = v$ significa $v_0 = v_1 = \dots = v_4$, e gli autovettori di $x$ sono i multipli non nulli di $u = e_0 + e_1 + e_2 + e_3 + e_4$. Gli autovalori $0, 1, 2, 3, 4$ di $y$ sono distinti, quindi gli autovettori di $y$ sono i multipli non nulli dei cinque vettori $e_i$. Il vettore $u$ ha cinque coordinate non nulle, quindi non è un multiplo di alcun $e_i$, e nessun autovettore è comune. La funzione Go `CommonEigenvectorsMod` trova le stesse rette.
2. Sia $W \ne 0$ un sottomodulo. È invariante rispetto a $y$, e $y$ è diagonale con autovalori distinti, quindi $W$ è generato dagli $e_i$ che contiene. Quindi qualche $e_i \in W$. Allora $x$ produce $e_{i+1}, e_{i+2}, \dots$, tutti gli indici presi modulo $p$, quindi $W = k^p$. Il modulo è irriducibile di dimensione $p > 1$, benché $L$ sia risolubile.
3. Poiché $\operatorname{ad} y$ è una derivazione, $[y, x^j] = [y, x]x^{j-1} + x[y, x^{j-1}] = x^j + (j - 1)x^j = jx^j$ per induzione. Un commutatore ha traccia $0$, quindi $j\operatorname{tr}(x^j) = 0$ e $\operatorname{tr}(x^j) = 0$ per $j \ge 1$. Quindi le somme di potenze degli autovalori di $x$ sono $0$. Per le identità di Newton tutti i coefficienti del polinomio caratteristico tranne quello dominante sono $0$, quindi esso è $t^n$ e $x$ è nilpotente. In caratteristica $p$ il ragionamento si rompe in due punti: $j\operatorname{tr}(x^j) = 0$ non dice nulla per $j = p$, e le identità di Newton dividono per gli interi fino a $n$. Infatti lo scorrimento di $k^p$ ha $\operatorname{tr}(x^j) = 0$ per ogni $j \ge 1$, poiché $x^j$ sposta ogni $e_i$ quando $p$ non divide $j$, e $x^j = 1$ con traccia $p = 0$ altrimenti. Ma non è nilpotente.
:::

::: solution exr:nsol-no-abelian
1. Un ideale nilpotente è risolubile, quindi appartiene a $\operatorname{Rad} L$. Dunque se $L$ è semisemplice, il suo unico ideale nilpotente è $0$. Viceversa, un ideale abeliano è nilpotente. Se non esiste un ideale nilpotente non nullo, non esiste un ideale abeliano non nullo, e per la @prop:nsol-no-abelian $L$ è semisemplice.
2. $[b, E_{12}] \in kE_{12}$ e $[b, I] = 0$ per $b \in \mathfrak{b}_2$, quindi $N$ è un ideale, ed è abeliano, dunque nilpotente. Sia $J$ un ideale nilpotente. Se $E_{12} \notin J$, allora $[\mathfrak{b}_2, J] \subseteq J \cap kE_{12} = 0$, quindi $J \subseteq Z(\mathfrak{b}_2) = kI \subseteq N$. Se $E_{12} \in J$ e $J \ne kE_{12}$, allora $J \ne \mathfrak{b}_2$, poiché $\mathfrak{b}_2$ non è nilpotente. Quindi $J$ è generato da $E_{12}$ e da qualche $v = aE_{11} + bE_{22}$. Allora $[v, E_{12}] = (a - b)E_{12}$. Se $a \ne b$, $J$ è l'algebra con $[x, y] = y$, che non è nilpotente. Quindi $a = b$ e $J = N$. Qui $\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$ è più grande di $N$.
:::

::: solution exr:nsol-weakly-closed
Per un sottoinsieme $S \subseteq W$, $S^*$ è un'algebra associativa, in generale senza identità. Per $a \in W$, $\{a\}^*$ è il sottospazio generato dalle potenze di $a$, che è nilpotente. Tra i sottoinsiemi $S$ di $W$ con $S^*$ nilpotente, scegliamo uno con $A = S^*$ di dimensione massima. Sia $A^N = 0$. Se $W \subseteq A$, allora $W^* = A$ e abbiamo finito. Supponiamo invece che qualche $b_0 \in W$ non appartenga ad $A$, e sia $S_0 = W \cap A$. Allora $S_0^* = A$.

Passo 1. Troviamo $b \in W$ con $b \notin A$ e $ba + \gamma ab \in A$ per ogni $a \in S_0$, con $\gamma = \gamma(b, a)$. Se $b_0$ non funziona, scegliamo $a_1 \in S_0$ con $b_1 = b_0 a_1 + \gamma_1 a_1 b_0 \notin A$. Allora $b_1 \in W$, poiché $W$ è debolmente chiuso. Ripetiamo con $b_1$. Per induzione, $b_j$ appartiene alla somma degli spazi $A^i b_0 A^{j - i}$, dove $A^0 b_0 A^j$ significa $b_0 A^j$. Per $j \ge 2N - 1$, ogni termine ha $i \ge N$ oppure $j - i \ge N$, quindi $b_j = 0 \in A$. Così il processo si ferma a qualche $b = b_j \notin A$ con la proprietà richiesta.

Passo 2. Allora $bA \subseteq Ab + A$. Infatti $A$ è generato da prodotti $a_1 \cdots a_r$ con $a_i \in S_0$, e $ba_1 = -\gamma a_1 b + c$ con $c \in A$. Per induzione su $r$, $ba_1 \cdots a_r = -\gamma a_1 (b a_2 \cdots a_r) + c a_2 \cdots a_r \in Ab + A$. Segue che $bA^i \subseteq A^i b + A^i$ per ogni $i \ge 1$.

Passo 3. Sia $V_i = A^i V$, con $V_0 = V$. Allora $V = V_0 \supseteq V_1 \supseteq \dots \supseteq V_N = 0$, $A$ manda $V_i$ in $V_{i+1}$, e $bV_i \subseteq A^i bV + A^i V \subseteq V_i$ per il passo 2. Tra $V_{i+1}$ e $V_i$ poniamo gli spazi $V_{i+1} + b^j V_i$ per $j = 0, 1, 2, \dots$. Poiché $b$ è nilpotente, essi scendono da $V_i$ a $V_{i+1}$. Otteniamo una catena di sottospazi da $V$ a $0$, e ogni elemento di $S_0 \cup \{b\}$ manda ogni spazio della catena nel successivo. Se la catena ha $M$ passi, ogni prodotto di $M$ elementi tali è $0$. Quindi $(S_0 \cup \{b\})^*$ è nilpotente. Contiene $A$ e $b \notin A$, quindi è più grande di $A$. Ciò contraddice la scelta di $A$. Quindi $W \subseteq A$ e $W^*$ è nilpotente.

Per il @thm:nsol-engel-common, prendiamo $W = L \subseteq \mathfrak{gl}(V)$, un insieme di applicazioni nilpotenti con $ab - ba \in L$, quindi $\gamma = -1$ funziona. Sia $A = W^*$ e sia $i$ il più grande indice con $A^i V \ne 0$. Allora $A$ annulla $A^i V$. Per il @thm:nsol-engel, prendiamo $W = \operatorname{ad} L$. Allora $(W^*)^N = 0$ dà $\operatorname{ad} x_1 \cdots \operatorname{ad} x_N = 0$ per ogni $x_i \in L$, quindi $L^N = 0$.
:::

::: solution exr:nsol-vector-fields
1. Sia $D_p$ l'applicazione $u \mapsto pu'$ di $\mathbb{C}[x]$. Allora $D_p D_q u - D_q D_p u = p(qu')' - q(pu')' = (pq' - p'q)u'$, quindi $[D_p, D_q] = D_{pq' - p'q}$. L'applicazione $p\,\partial \mapsto D_p$ è lineare e iniettiva, poiché $D_p(x) = p$. Quindi la parentesi coincide con il commutatore delle applicazioni e l'identità di Jacobi vale. I campi $x^j\,\partial$ sono linearmente indipendenti, quindi la dimensione è infinita.
2. $[e, h] = [\partial, -2x\,\partial] = -2\,\partial = -2e$, $[e, f] = [\partial, -x^2\,\partial] = -2x\,\partial = h$, e $[h, f] = [-2x\,\partial, -x^2\,\partial] = 2(2x^2 - x^2)\,\partial = 2x^2\,\partial = -2f$. Queste sono le parentesi di $\mathfrak{sl}_2$, e $e, h, f$ sono linearmente indipendenti.
3. Sia $L$ una sottoalgebra di dimensione $n$, e sia $D$ l'insieme dei gradi dei polinomi $p$ con $p\,\partial \in L$ e $p \ne 0$. La riduzione per righe mediante i termini direttori fornisce una base con gradi distinti, quindi $D$ ha $n$ elementi. Se $p = x^a + \dots$ e $q = x^b + \dots$, allora $pq' - p'q = (b - a)x^{a+b-1} + \dots$. Quindi se $a, b \in D$ e $a \ne b$, allora $a + b - 1 \in D$. Sia $m$ il più grande elemento di $D$. Se qualche $a \in D$ soddisfa $2 \le a < m$, allora $a + m - 1 > m$ appartiene a $D$, il che è impossibile. Quindi $D \subseteq \{0, 1, m\}$, e $n \le 3$.
:::
