---
title: Unicità
source: content/A4-rings/09-pid-modules/07-snf-uniqueness.md
source_hash: "8a90ea83"
translator: agent
reviewed_by: ""
---

Un modulo ammette molte presentazioni, e le loro forme normali di Smith sono diverse. Le matrici $(2)$ e $\operatorname{diag}(1, 2)$ presentano entrambe $\mathbb{Z}/2$. Perciò la @prop:snf-minors, che afferma che una matrice ha un'unica forma normale di Smith, non dimostra che i fattori invarianti di un modulo sono ben definiti. Ci servono invarianti del modulo stesso. Il rango deriva dal sottomodulo di torsione e i divisori elementari dal conteggio delle dimensioni sui campi $R/(p)$.

::: theorem thm:snf-uniqueness (Unicità degli invarianti)
Sia $M$ un modulo finitamente generato su un dominio a ideali principali $R$. Nel @thm:snf-structure il rango $s$ e i fattori invarianti $d_1, \dots, d_t$, ciascuno a meno di un elemento invertibile, sono determinati da $M$. Nel @thm:snf-elementary i divisori elementari sono determinati da $M$, a meno di elementi invertibili e del loro ordine. Due $R$-moduli finitamente generati sono isomorfi esattamente quando hanno lo stesso rango e gli stessi fattori invarianti.
:::

::: proof
Sia $N = R^s \oplus T$ con $T = R/(d_1) \oplus \dots \oplus R/(d_t)$, e sia $M \cong N$.

Il rango. Un elemento $(v, x)$ di $N$ è un elemento di torsione esattamente quando $v = 0$. Infatti, se $r(v, x) = 0$ con $r \neq 0$, allora $rv = 0$ in $R^s$, quindi $v = 0$ poiché $R$ è un dominio. Viceversa, $d_t$ annulla ogni $x \in T$, e $d_t \neq 0$. Quindi $N_{\mathrm{tors}} = 0 \oplus T$, e $N / N_{\mathrm{tors}} \cong R^s$. Un isomorfismo manda elementi di torsione in elementi di torsione, quindi $M_{\mathrm{tors}} \cong T$ e $M / M_{\mathrm{tors}} \cong R^s$. Per il @thm:modh-rank, $s$ è determinato da $M$, e $T$ è determinato a meno di isomorfismo.

I divisori elementari. Scriviamo $T = R/(q_1) \oplus \dots \oplus R/(q_l)$ con potenze di primi $q_j$, per la @prop:snf-crt-split. Fissiamo un elemento irriducibile $p$ e un intero $k \geq 1$, e poniamo
$$ V_k(T) = p^{k-1}T / p^k T . $$
L'elemento $p$ annulla $V_k(T)$, quindi $V_k(T)$ è uno spazio vettoriale sul campo $R/(p)$ (@prop:ufd-pid-irreducible-maximal), con $(a + (p)) \cdot y = ay$. Un isomorfismo $T \to T'$ manda $p^j T$ su $p^j T'$ per ogni $j$, quindi induce un isomorfismo $V_k(T) \to V_k(T')$ di spazi vettoriali. Quindi $c_k(p) = \dim V_k(T)$ dipende solo da $M$.

Calcoliamo $c_k(p)$. Poiché $p^j(X \oplus Y) = p^j X \oplus p^j Y$, il $V_k$ di una somma diretta è la somma diretta dei $V_k$, e le dimensioni si sommano. Prendiamo un addendo $X = R/(q)$.

- Se $q = p'^e$ con $p'$ non associato a $p$, allora $p$ e $q$ hanno massimo comune divisore $1$, e $sp + uq = 1$ per alcuni $s, u \in R$. Quindi $p$ agisce su $X$ come un'applicazione invertibile, $p^j X = X$ per ogni $j$, e $V_k(X) = 0$.
- Se $q = p^e$ e $k > e$, allora $p^{k-1}X = 0$ e $V_k(X) = 0$.
- Se $q = p^e$ e $k \leq e$, allora $p^{k-1}X = (p^{k-1})/(p^e)$ e $p^k X = (p^k)/(p^e)$, quindi $V_k(X) \cong (p^{k-1})/(p^k)$. L'applicazione $a \mapsto p^{k-1}a$ da $R$ su $(p^{k-1})/(p^k)$ ha nucleo $(p)$, poiché $R$ è un dominio. Quindi $V_k(X) \cong R/(p)$, di dimensione $1$.

Quindi $c_k(p)$ è il numero di $j$ tali che $q_j \sim p^e$ per un certo $e \geq k$. Il numero di divisori elementari associati a $p^e$ è allora $c_e(p) - c_{e+1}(p)$, che dipende solo da $M$.

I fattori invarianti. Siano $d_1 \mid \dots \mid d_t$ non invertibili con divisori elementari $q_j$. Per ogni $p$, l'esponente di $p$ in $d_i$ non diminuisce al crescere di $i$. I suoi valori non nulli sono gli esponenti delle potenze di $p$ tra i $q_j$. Poiché $d_1$ non è invertibile, un certo $p$ divide $d_1$ e quindi ogni $d_i$, e nessun $p$ ha più di $t$ potenze. Quindi i $d_i$ sono determinati dalla regola del @thm:snf-elementary, punto 2, a partire dai $q_j$, e sono determinati da $M$.
:::

I numeri $c_k(p)$ hanno una rappresentazione grafica. Disegniamo i divisori elementari che sono potenze di $p$ come righe di uno schema, una riga di $e$ caselle per $p^e$, partendo dalla più lunga. Allora $c_k(p)$ è il numero di caselle nella colonna $k$, come nella @fig:snf-young. A3 ha dimostrato l'unicità per i gruppi abeliani finiti (@thm:fab-uniqueness) contando gli elementi annullati da $p^k$. Qui la dimostrazione conta le immagini anziché i nuclei, e vale su ogni dominio a ideali principali.

::: figure fig:snf-young {fig=a4-snf-young width=0.7}
I divisori elementari $p^3, p^2, p^2, p$ di un modulo come schema con righe di $3$, $2$, $2$ e $1$ caselle. La colonna $k$ ha $c_k(p) = \dim p^{k-1}T / p^k T$ caselle: $c_1 = 4$, $c_2 = 3$ e $c_3 = 1$. Le righe e le colonne contengono la stessa informazione.
:::

::: example ex:snf-not-isomorphic (Distinguere i gruppi)
1. Sia $T = \mathbb{Z}/4 \oplus \mathbb{Z}/4$ e $T' = \mathbb{Z}/2 \oplus \mathbb{Z}/8$, entrambi di ordine $16$. Con $p = 2$, $T/2T \cong (\mathbb{Z}/2)^2$ e $T'/2T' \cong (\mathbb{Z}/2)^2$, quindi $c_1 = 2$ per entrambi. Ma $2T/4T \cong (\mathbb{Z}/2)^2$, mentre $2T'/4T' \cong \mathbb{Z}/2$. Quindi $c_2 = 2$ per $T$ e $c_2 = 1$ per $T'$, e i gruppi non sono isomorfi.
2. Su $\mathbb{Q}[x]$, sia $T = \mathbb{Q}[x]/((x - 1)^2)$ e $T' = \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1)$. Entrambi hanno dimensione $2$ su $\mathbb{Q}$. Con $p = x - 1$, $T/pT$ ha dimensione $1$ e $T'/pT'$ ha dimensione $2$. Quindi i moduli non sono isomorfi. Nel linguaggio di A2, il blocco di Jordan $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ non è simile alla matrice identità.
:::

::: pitfall pit:snf-matrix-not-module (Una matrice non è un modulo)
Due matrici di presentazione di uno stesso modulo non sono necessariamente equivalenti. Possono avere dimensioni diverse e possono differire per elementi diagonali invertibili, come $(2)$ e $\operatorname{diag}(1, 2)$. Il @thm:snf-uniqueness riguarda le loro forme normali di Smith: gli elementi diagonali non nulli e non invertibili, ciascuna a meno di un elemento invertibile, e il numero di righe meno il rango sono gli stessi per tutte.
:::

::: check chk:snf-uniqueness
1. I gruppi $\mathbb{Z}/6 \oplus \mathbb{Z}/4$ e $\mathbb{Z}/12 \oplus \mathbb{Z}/2$ sono isomorfi?
2. Sia $T = \mathbb{Z}/8 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$. Calcola $c_1(2)$, $c_2(2)$, $c_3(2)$ e $c_1(3)$.
3. Dimostra che $\mathbb{Z}/9 \oplus \mathbb{Z}/3$ e $\mathbb{Z}/27$ non sono isomorfi confrontando $T/3T$.
:::
