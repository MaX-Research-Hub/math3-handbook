---
title: Esercizi
source: content/A6-modules/09-length-krull-schmidt/exercises.md
source_hash: "ca972787"
translator: agent
reviewed_by: ""
---

::: exercise exr:flen-z360 {level=1}
Trova la lunghezza di $\mathbb{Z}/360$, i suoi fattori di composizione e una serie di composizione.
:::

::: exercise exr:flen-kx3 {level=1}
Sia $k$ un campo. Trova una serie di composizione di $k[x]/(x^3)$ come $k[x]$-modulo e dimostra che è l'unica. Poi trova due serie di composizione di $\mathbb{Q}[x]/(x^3 - x)$.
:::

::: exercise exr:flen-prufer-fg {level=1}
Dimostra che $\mathbb{Z}(p^\infty)$ non è finitamente generato. Usa il fatto che ogni sottoinsieme finito è contenuto in qualche $H_k$.
:::

::: exercise exr:flen-which-finite {level=1}
Quali tra i $\mathbb{Z}$-moduli $\mathbb{Z}/8 \oplus \mathbb{Z}/9$, $\mathbb{Q}$, $\mathbb{Z}(2^\infty) \oplus \mathbb{Z}/2$ e $\mathbb{Q}/\mathbb{Z}$ hanno lunghezza finita? Scrivi la lunghezza quando è finita.
:::

::: exercise exr:flen-matrix-length {level=2}
Sia $k$ un campo e $R = M_2(k)$.

1. Dimostra che le matrici con seconda colonna $0$ formano un ideale sinistro $C_1$ e che $C_1$ è semplice.
2. Trova $\ell({}_R R)$. Per $k = \mathbb{F}_q$, dimostra che $R$ ha esattamente $q + 1$ serie di composizione come modulo sinistro.
:::

::: exercise exr:flen-z8 {level=2}
1. Dimostra che ogni endomorfismo di $\mathbb{Z}/8$ è nilpotente o invertibile, e trova quelli nilpotenti.
2. Trova un endomorfismo di $\mathbb{Z}/12$ che non è né nilpotente né invertibile, e spiega la differenza con il @cor:flen-nilpotent-or-unit.
:::

::: exercise exr:flen-fitting-matrix {level=2}
Sia $A = \begin{bmatrix} 1 & 1 & 0 \\ -1 & -1 & 0 \\ 0 & 1 & 3 \end{bmatrix}$ su $\mathbb{Q}$. Trova i ranghi di $A$, $A^2$ e $A^3$, l'$n$ del @thm:flen-fitting, e basi di $\ker A^n$ e $A^n(\mathbb{Q}^3)$. Scrivi la matrice di $A$ in una base formata dall'unione delle due basi.
:::

::: exercise exr:flen-t2-ideals {level=2}
Siano $k$ un campo e $T_2(k)$ l'anello delle matrici triangolari superiori $2 \times 2$.

1. Trova tutti gli ideali sinistri di $T_2(k)$ di dimensione $1$ su $k$.
2. Quali di essi sono anche ideali destri?
:::

::: exercise exr:flen-local-examples {level=2}
Decidi quali anelli sono locali e trova $\mathfrak{m}$ per quelli che lo sono: $\mathbb{Z}/27$, $\mathbb{Z}/12$, $\mathbb{R}[x]/(x^2 + 1)$, $\mathbb{R}[x]/(x^2 - 1)$, $\mathbb{Q}[[x]]$ e l'anello $M_2(k)$.
:::

::: exercise exr:flen-length-lattice {level=3}
Siano $N$ e $K$ sottomoduli di un modulo $M$ di lunghezza finita.

1. Per il secondo teorema di isomorfismo, $(N + K)/K \cong N/(N \cap K)$. Deduci
$$ \ell(N + K) + \ell(N \cap K) = \ell(N) + \ell(K) . $$
2. Verifica la formula per $M = \mathbb{Z}/60$, $N = (4)$ e $K = (6)$.
:::

::: exercise exr:flen-noetherian-onto {level=3}
1. Sia $M$ noetheriano e $f : M \to M$ suriettivo. Dimostra che $f$ è iniettivo. Usa la catena $\ker f^k$.
2. Sia $M$ artiniano e $f : M \to M$ iniettivo. Dimostra che $f$ è suriettivo. Usa la catena $f^k(M)$.
3. Trova esempi che mostrano che le due ipotesi non si possono scambiare.
:::

::: exercise exr:flen-cancel {level=3}
Siano $M$, $N$ e $N'$ di lunghezza finita, con $M \oplus N \cong M \oplus N'$. Usa il @thm:flen-krull-schmidt per dimostrare che $N \cong N'$. Mostra che la cancellazione non vale per i $\mathbb{Z}$-moduli $M = \mathbb{Z}^{(\mathbb{N})}$, la somma diretta di una quantità numerabile di copie di $\mathbb{Z}$, $N = \mathbb{Z}$ e $N' = 0$.
:::

::: exercise exr:flen-local-one-minus {level=3}
Sia $R \neq 0$ un anello.

1. Dimostra che $R$ è locale esattamente quando, per ogni $x \in R$, $x$ oppure $1 - x$ è un elemento invertibile.
2. Dimostra che $R$ è locale esattamente quando $R$ ha esattamente un ideale sinistro massimale.
:::

::: exercise exr:flen-length-two {level=3}
Sia $p$ un primo. Trova tutti i $\mathbb{Z}$-moduli di lunghezza $2$ i cui due fattori di composizione sono $\mathbb{Z}/p$, a meno di isomorfismo. Quali di essi sono indecomponibili? Fai lo stesso per i $k[x]$-moduli con entrambi i fattori $k[x]/(x)$.
:::

::: exercise exr:flen-remak1911 {level=4 source=remak1911}
Remak dimostrò che i fattori indecomponibili di un gruppo finito, come prodotto diretto, sono unici a meno di isomorfismo [@remak1911]. Krull dimostrò lo stesso per i gruppi abeliani con operatori e condizioni sulle catene, che sono moduli di lunghezza finita [@krull1925].

1. Dimostra che $\mathbb{Z}/4 \oplus \mathbb{Z}/2$ è la somma diretta di un sottogruppo indecomponibile di ordine $4$ e uno di ordine $2$ in esattamente quattro modi.
2. Dimostra che gli addendi di ordine $2$ nel punto 1 non sono tutti lo stesso sottogruppo, ma sono tutti isomorfi.
3. Deduci il teorema di Remak per i gruppi abeliani finiti dal @thm:flen-krull-schmidt.
:::

::: exercise exr:flen-lam2001 {level=4 source=lam2001}
Lam mostra che il ragionamento di scambio richiede anelli di endomorfismi locali [@lam2001]. Sia $R$ un dominio d'integrità con campo delle frazioni $F$, e $I \neq 0$ un ideale.

1. Dimostra che ogni applicazione $R$-lineare $f : I \to I$ è la moltiplicazione per un elemento $q \in F$, con $qI \subseteq I$. Deduci che $\operatorname{End}_R(I) \cong R$ quando $I$ è principale.
2. Dimostra che $\operatorname{End}_R(I)$ non è locale per $R = \mathbb{Z}$ e $I = 6\mathbb{Z}$, e per $R = \mathbb{Z}[\sqrt{-5}]$ e $I = (2, 1 + \sqrt{-5})$.
3. Sia $M = \mathbb{Z} \oplus \mathbb{Z} = M_1 \oplus M'$ con $M_1 = \mathbb{Z} \oplus 0$ e $M' = 0 \oplus \mathbb{Z}$. Inoltre $M = N_1 \oplus N_2$ con $N_1 = \mathbb{Z}(2, 1)$ e $N_2 = \mathbb{Z}(3, 2)$. Dimostra che né $N_1 \oplus M'$ né $N_2 \oplus M'$ è $M$, quindi la conclusione del @lem:flen-exchange non vale.
:::

::: exercise exr:flen-compute {level=2 compute=true}
Usa `Factors` e `PolyLength` di `examples/A6/length`, oppure un programma tuo che segua l'@alg:flen-length.

1. Elenca i gruppi abeliani di ordine $n \leq 200$ secondo i loro fattori invarianti, con la lunghezza e i fattori di composizione di ciascuno.
2. Verifica che la lunghezza e i fattori dipendono solo da $n$. Quale $n \leq 200$ ha il maggior numero di gruppi?
3. Trova $\ell(\mathbb{F}_2[x]/(x^{15} - 1))$ e $\ell(\mathbb{F}_3[x]/(x^{8} - 1))$.
:::

::: exercise exr:flen-lean {level=2 lean=true}
In Mathlib, `IsNilpotent x` significa che $x^n = 0$ per un certo $n$. Dimostra che $2$ è nilpotente in $\mathbb{Z}/8$. Scrivi l'esponente e lascia che `decide` verifichi la potenza.

```lean
example : IsNilpotent (2 : ZMod 8) := by
  sorry
```
:::
