---
title: Raffinamenti
source: content/A3-groups/09-composition-series/03-jh-refinement.md
source_hash: "f2271a2e"
translator: agent
reviewed_by: ""
---

La dimostrazione del @thm:jh-jordan-holder procede per induzione su $|G|$, quindi richiede un gruppo finito. Otto Schreier trovò una dimostrazione che confronta due serie subnormali qualsiasi, non solo serie di composizione, e che vale in ogni gruppo. Si inseriscono altri termini in entrambe le serie, finché non hanno gli stessi fattori.

::: definition def:jh-refinement (Raffinamento)
Un **raffinamento** di una serie subnormale è una serie subnormale che contiene tutti i termini della prima, nello stesso ordine, ed eventualmente altri termini tra essi.
:::

La serie $\mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \{0\}$ è un raffinamento di $\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$. Un raffinamento può ripetere un termine, e allora ha un fattore banale. Ogni serie è un raffinamento di sé stessa.

## Lemma di Zassenhaus

Lo strumento per confrontare due serie è un lemma su quattro sottogruppi. Per sottogruppi $H$ e $N$ di un gruppo con $N$ normale, $HN = \{hn : h \in H, n \in N\}$ è un sottogruppo (@thm:hom-second-isomorphism). Nel lemma, $A^*$ è normale in $A$, e $A \cap B$ e $A \cap B^*$ sono sottogruppi di $A$. Quindi $A^*(A \cap B)$ e $A^*(A \cap B^*)$ sono sottogruppi di $A$, e allo stesso modo $B^*(A \cap B)$ e $B^*(A^* \cap B)$ sono sottogruppi di $B$.

::: lemma lem:jh-zassenhaus (Lemma di Zassenhaus)
Siano $A$ e $B$ sottogruppi di un gruppo $G$, e sia $A^*$ un sottogruppo normale di $A$ e $B^*$ un sottogruppo normale di $B$. Allora $A^*(A \cap B^*)$ è normale in $A^*(A \cap B)$, $B^*(A^* \cap B)$ è normale in $B^*(A \cap B)$, e
$$ \frac{A^*(A \cap B)}{A^*(A \cap B^*)} \cong \frac{B^*(A \cap B)}{B^*(A^* \cap B)} . $$
:::

::: proof
Poniamo $C = A \cap B$ e $D = (A^* \cap B)(A \cap B^*)$. Per $c \in C$ e $x \in A \cap B^*$ si ha $c x c^{-1} \in A$, e $c x c^{-1} \in B^*$ poiché $B^*$ è normale in $B$. Quindi $A \cap B^*$ è normale in $C$. Allo stesso modo $A^* \cap B$ è normale in $C$, quindi $D$ è un sottogruppo di $C$, ed è normale in $C$ in quanto prodotto di due sottogruppi normali.

Definiamo $f : A^* C \to C/D$ ponendo $f(ac) = cD$ per $a \in A^*$ e $c \in C$. Se $ac = a'c'$, allora $a'^{-1} a = c' c^{-1}$ appartiene ad $A^* \cap C = A^* \cap B$, che è parte di $D$. Quindi $c'D = cD$, e $f$ è ben definita. Per due elementi $ac$ e $a'c'$,
$$ (ac)(a'c') = \bigl(a \cdot c a' c^{-1}\bigr) \cdot c c' , $$
e $c a' c^{-1} \in A^*$ poiché $c \in A$ e $A^*$ è normale in $A$. Quindi $f((ac)(a'c')) = cc'D = f(ac) f(a'c')$, e $f$ è un omomorfismo su $C/D$.

Il nucleo di $f$ è l'insieme dei $ac$ con $c \in D$. Scriviamo $c$ come $c = uv$ con $u \in A^* \cap B$ e $v \in A \cap B^*$. Allora $ac = (au)v$ appartiene ad $A^*(A \cap B^*)$. Viceversa, un elemento $av$ con $a \in A^*$ e $v \in A \cap B^*$ soddisfa $f(av) = vD = D$, poiché $v \in D$. Quindi il nucleo è $A^*(A \cap B^*)$, che risulta normale in $A^*C$, e il primo teorema di isomorfismo (@thm:hom-first-isomorphism) dà
$$ A^*(A \cap B) / A^*(A \cap B^*) \cong (A \cap B)/D . $$
Il sottogruppo $D$ non cambia quando si scambiano $A$ con $B$ e $A^*$ con $B^*$. Quindi lo stesso ragionamento dà $B^*(A \cap B)/B^*(A^* \cap B) \cong (A \cap B)/D$, e i due quozienti sono isomorfi.
:::

Per la forma della @fig:jh-butterfly il lemma si chiama anche lemma della farfalla. La dimostrazione mostra che le due ali sono isomorfe al corpo $(A \cap B)/D$.

::: figure fig:jh-butterfly {fig=a3-jh-butterfly width=0.75}
I sottogruppi del lemma di Zassenhaus, ciascuno unito da una linea ai sottogruppi più grandi accanto ad esso, con $D = (A^* \cap B)(A \cap B^*)$. Le tre linee spesse sono l'ala sinistra, il corpo e l'ala destra della farfalla. I loro tre gruppi fattore sono isomorfi.
:::

## Teorema di Schreier

::: theorem thm:jh-schreier (Teorema di raffinamento di Schreier)
Due serie subnormali qualsiasi di un gruppo hanno raffinamenti equivalenti.
:::

::: proof
Siano $G = H_0 \supseteq \dots \supseteq H_m = \{e\}$ e $G = K_0 \supseteq \dots \supseteq K_n = \{e\}$ due serie subnormali. Per $0 \leq i < m$ e $0 \leq j \leq n$, e per $0 \leq j < n$ e $0 \leq i \leq m$, poniamo
$$ H_{i,j} = H_{i+1} (H_i \cap K_j), \qquad K_{j,i} = K_{j+1} (K_j \cap H_i) . $$
Allora $H_{i,0} = H_{i+1} H_i = H_i$ e $H_{i,n} = H_{i+1}$, e gli $H_{i,j}$ decrescono al crescere di $j$. Applichiamo il @lem:jh-zassenhaus con $A = H_i$, $A^* = H_{i+1}$, $B = K_j$ e $B^* = K_{j+1}$. Il lemma afferma che $H_{i,j+1}$ è normale in $H_{i,j}$, che $K_{j,i+1}$ è normale in $K_{j,i}$, e che
$$ H_{i,j} / H_{i,j+1} \cong K_{j,i} / K_{j,i+1} . $$ {#eq:jh-schreier-match}
Quindi la catena
$$ G = H_{0,0} \supseteq H_{0,1} \supseteq \dots \supseteq H_{0,n} = H_{1,0} \supseteq H_{1,1} \supseteq \dots \supseteq H_{m-1,n} = \{e\} $$
è un raffinamento della prima serie di lunghezza $mn$. Allo stesso modo i $K_{j,i}$ danno un raffinamento della seconda serie di lunghezza $nm$. Per l'@eq:jh-schreier-match il fattore del primo raffinamento in posizione $(i, j)$ è isomorfo al fattore del secondo in posizione $(j, i)$. Quindi i due raffinamenti sono equivalenti.
:::

::: example ex:jh-schreier-z60 (Due serie di $\mathbb{Z}/60$)
Prendiamo le serie di ordini $60, 10, 1$ e $60, 15, 3, 1$ della @fig:jh-refinement-grid. In $\mathbb{Z}/60$ la somma dei sottogruppi di ordini $a$ e $b$ ha ordine $\operatorname{lcm}(a, b)$, e la loro intersezione ha ordine $\gcd(a, b)$. Leggendo gli ordini dei termini $H_{i,j}$ riga per riga si ottiene il raffinamento
$$ 60, \ 30, \ 30, \ 10, \ 5, \ 1, \ 1 $$
della prima serie, con i fattori $\mathbb{Z}/2, \{0\}, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/5, \{0\}$. I termini $K_{j,i}$ hanno ordini $60, 30, 15, 15, 3, 1, 1$, con i fattori $\mathbb{Z}/2, \mathbb{Z}/2, \{0\}, \mathbb{Z}/5, \mathbb{Z}/3, \{0\}$. Sono gli stessi sei fattori, abbinati casella per casella nella griglia.
:::

::: figure fig:jh-refinement-grid {fig=a3-jh-refinement-grid width=0.9}
La costruzione di Schreier per le serie $\mathbb{Z}/60 \supseteq \langle 6 \rangle \supseteq \{0\}$ e $\mathbb{Z}/60 \supseteq \langle 4 \rangle \supseteq \langle 20 \rangle \supseteq \{0\}$. Le righe sono i passi della prima serie, le colonne i passi della seconda. La casella nella riga $i$ e colonna $j$ contiene il fattore $H_{i,j}/H_{i,j+1}$, che è isomorfo a $K_{j,i}/K_{j,i+1}$. Le caselle chiare sono fattori banali.
:::

## Jordan-Hölder per ogni gruppo

::: corollary cor:jh-any-group (Jordan-Hölder per ogni gruppo)
Se un gruppo $G$ ha una serie di composizione, allora due serie di composizione qualsiasi di $G$ sono equivalenti.
:::

::: proof
Siano $G_i$ i termini di una serie di composizione, e prendiamo un suo raffinamento. Il termine $M$ immediatamente dopo $G_i$ nel raffinamento è normale in $G_i$ e contiene $G_{i+1}$. Per il @lem:jh-maximal-simple è $G_i$ oppure $G_{i+1}$. Procedendo lungo il raffinamento, si vede che ogni nuovo termine è uguale a qualche $G_i$. Quindi i fattori non banali del raffinamento sono i fattori della serie di composizione, e gli altri sono banali. Per il @thm:jh-schreier due serie di composizione di $G$ hanno raffinamenti equivalenti. Nell'accoppiamento, un fattore banale corrisponde a un fattore banale. Togliamo i fattori banali da entrambe le parti: ciò che resta fa corrispondere i fattori delle due serie di composizione.
:::

Alcuni gruppi non hanno affatto serie di composizione.

::: proposition prop:jh-z-no-series (I numeri interi)
Il gruppo $\mathbb{Z}$ non ha serie di composizione.
:::

::: proof
Supponiamo che $\mathbb{Z} = G_0 \supseteq \dots \supseteq G_n = \{0\}$ sia una serie di composizione. Allora $n \geq 1$ poiché $\mathbb{Z} \neq \{0\}$, e l'ultimo fattore $G_{n-1}/\{0\} \cong G_{n-1}$ è semplice. Per il @thm:cos-subgroups-of-z, $G_{n-1} = m\mathbb{Z}$ per un certo $m \geq 1$, e $2m\mathbb{Z}$ è un sottogruppo normale di $m\mathbb{Z}$ diverso da $\{0\}$ e $m\mathbb{Z}$. Quindi $G_{n-1}$ non è semplice, una contraddizione.
:::

Il gruppo $\mathbb{Z}$ ha molte serie subnormali, come $\mathbb{Z} \supseteq 4\mathbb{Z} \supseteq \{0\}$, con i fattori $\mathbb{Z}/4$ e $4\mathbb{Z} \cong \mathbb{Z}$. Qualsiasi suo raffinamento termina comunque con un passo $m\mathbb{Z} \supseteq \{0\}$ con un fattore infinito.

::: check chk:jh-refinement
1. Esegui la costruzione di Schreier per $\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$ e $\mathbb{Z}/12 \supseteq \langle 6 \rangle \supseteq \{0\}$, e abbina i fattori.
2. Dimostra che $\mathbb{Q}$ con l'addizione non ha serie di composizione.
3. Prendi $A^* = \{e\}$, $B = G$ e $B^* = N$, un sottogruppo normale di $G$, nel @lem:jh-zassenhaus. Dimostra che il lemma dà il secondo teorema di isomorfismo.
:::
