---
title: Moduli proiettivi
source: content/A6-modules/03-projective-modules/02-proj-lifting.md
source_hash: "c3cdea63"
translator: agent
reviewed_by: ""
---

## La proprietà di sollevamento

::: definition def:proj-projective (Modulo proiettivo)
Un $R$-modulo sinistro $P$ è un **modulo proiettivo** quando per ogni omomorfismo suriettivo $p: M \to N$ di $R$-moduli sinistri e ogni omomorfismo $f: P \to N$ esiste un omomorfismo $g: P \to M$ tale che $pg = f$.
:::

::: lean def:proj-projective
:::

Per il @lem:proj-free-lift ogni modulo libero è proiettivo. In generale il sollevamento non è unico, e la definizione richiede solo che ne esista uno. Un modulo che non è proiettivo richiede una suriezione e un'applicazione senza sollevamento. Il modulo $\mathbb{Z}/2$ su $\mathbb{Z}$ è un tale modulo (@fig:proj-opening): un sollevamento dell'identità di $\mathbb{Z}/2$ attraverso $\mathbb{Z} \to \mathbb{Z}/2$ sarebbe un omomorfismo $g: \mathbb{Z}/2 \to \mathbb{Z}$ con $g(1) \neq 0$, ma $2g(1) = g(0) = 0$ impone $g(1) = 0$.

## Quattro forme di una definizione

::: theorem thm:proj-equivalent (Quattro forme della proiettività)
Per un $R$-modulo sinistro $P$ le seguenti condizioni sono equivalenti.

1. $P$ è proiettivo.
2. Ogni successione esatta breve $0 \to K \to M \xrightarrow{p} P \to 0$ si spezza.
3. $P$ è un addendo diretto di un modulo libero: esistono un modulo libero $F$ e un modulo $Q$ tali che $F \cong P \oplus Q$.
4. Esistono un modulo libero $F$ e un idempotente $e \in \operatorname{End}_R(F)$ tali che $P \cong eF$.

Se $P$ è generato da $n$ elementi, allora $F$ in 3 e 4 può essere $R^n$.
:::

::: proof
1 implica 2. Solleviamo l'identità di $P$ attraverso $p$. Questo dà $s: P \to M$ con $ps = \mathrm{id}_P$, quindi la successione si spezza (@thm:modh-split, che vale su un anello qualsiasi per il Capitolo 2).

2 implica 3. Scegliamo un'applicazione suriettiva $p: F \to P$ da un modulo libero, con $F = R^n$ se $P$ è generato da $n$ elementi. La successione $0 \to \ker p \to F \to P \to 0$ si spezza per 2, quindi $F \cong P \oplus \ker p$.

3 implica 1. Siano $i: P \to F$ e $\pi: F \to P$ l'inclusione e la proiezione della somma, in modo che $\pi i = \mathrm{id}_P$. Sia $p: M \to N$ suriettiva e $f: P \to N$. L'applicazione $f\pi: F \to N$ si solleva a $h: F \to M$ con $ph = f\pi$, per il @lem:proj-free-lift. Allora $g = hi$ soddisfa $pg = phi = f\pi i = f$.

3 e 4 sono equivalenti per il @thm:lmod-summands-idempotents. Una scomposizione $F = P \oplus Q$ dà la proiezione $e$ su $P$ lungo $Q$, un idempotente con $eF = P$. Un idempotente $e$ dà $F = eF \oplus (1 - e)F$.
:::

::: lean thm:proj-equivalent
:::

Ogni forma ha il suo uso. La prima è la definizione ed è quella da verificare quando si ha un'applicazione. La seconda afferma che una suriezione su un modulo proiettivo ammette sempre una sezione. La terza fornisce esempi, e la quarta trasforma un modulo proiettivo finitamente generato in una matrice quadrata $e$ con $e^2 = e$, con la quale si calcola nella @sec:proj-idempotents.

La seconda forma spiega anche la conclusione della @sec:proj-free. La successione $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ non si spezza, quindi $\mathbb{Z}/2$ non è proiettivo su $\mathbb{Z}$. La successione $0 \to Se_{22} \to S \to k^2 \to 0$ su $S = M_2(k)$ si spezza, e nella @sec:proj-examples il modulo delle colonne $k^2$ risulta proiettivo.

::: pitfall pit:proj-sub-quotient (Sottomoduli e quozienti)
Un sottomodulo o un quoziente di un modulo proiettivo non è necessariamente proiettivo. L'anello $\mathbb{Z}/4$ è libero su se stesso, e il suo sottomodulo $2\mathbb{Z}/4\mathbb{Z} \cong \mathbb{Z}/2$ non è proiettivo su $\mathbb{Z}/4$ (@exr:proj-z2-z4). Ogni modulo è un quoziente di un modulo libero, quindi i quozienti possono essere qualsiasi cosa. Solo gli addendi diretti sono al sicuro, per la forma 3.
:::

## Somme di moduli proiettivi

::: proposition prop:proj-direct-sum (Somme dirette)
Una somma diretta $P = \bigoplus_{i \in I} P_i$ di $R$-moduli sinistri è proiettiva esattamente quando ogni $P_i$ è proiettivo.
:::

::: proof
Supponiamo che ogni $P_i$ sia proiettivo. Sia $p: M \to N$ suriettiva e $f: P \to N$. Per ogni $i$, la restrizione $f_i$ di $f$ a $P_i$ si solleva a $g_i: P_i \to M$ con $pg_i = f_i$. Un omomorfismo da una somma diretta è determinato da una qualsiasi famiglia di omomorfismi dagli addendi, quindi esiste $g: P \to M$ che si riduce a $g_i$ su ogni $P_i$. Allora $pg$ e $f$ coincidono su ogni $P_i$, quindi $pg = f$.

Viceversa, supponiamo che $P$ sia proiettivo e fissiamo $j$. Per la forma 3, $P \oplus Q = F$ con $F$ libero. Allora $P_j \oplus \bigl(\bigoplus_{i \neq j} P_i \oplus Q\bigr) = F$, quindi $P_j$ è un addendo diretto di $F$, ed è proiettivo per la forma 3.
:::

::: lean prop:proj-direct-sum
:::

In particolare, un addendo diretto di un modulo proiettivo è proiettivo, e $P \oplus Q$ è proiettivo quando $P$ e $Q$ lo sono. L'insieme degli indici $I$ può essere infinito. Un modulo proiettivo non finitamente generato è un addendo diretto di un modulo libero di rango infinito.

::: check chk:proj-lifting
1. Usa la forma 2 del @thm:proj-equivalent per mostrare che $\mathbb{Z}/3$ non è proiettivo su $\mathbb{Z}$.
2. Siano $P$ e $Q$ moduli con $P \oplus Q$ libero. Dimostra che $Q$ è proiettivo.
3. Su un campo $k$, perché ogni $k$-modulo è proiettivo?
:::
