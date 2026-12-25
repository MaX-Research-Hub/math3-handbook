---
title: Soluzioni
source: content/F1-proofs/06-relations/solutions.md
source_hash: "a9116392"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rel-pairs
1. $R = \{(1, 2), (1, 3), (2, 3)\}$. Il prodotto $A \times A$ ha 9 coppie e 3 di esse appartengono a $R$.
2. $A \times A$ ha 4 coppie e una relazione è un qualsiasi sottoinsieme di esso, quindi ci sono $2^4 = 16$ relazioni.
3. $R^{-1} = \{(2, 1), (2, 2), (1, 3)\}$. $R$ è il grafico di una funzione, poiché ciascuno tra 1, 2, 3 è la prima componente di esattamente una coppia. $R^{-1}$ non lo è: 2 è la prima componente di due coppie e 3 di nessuna.
:::

::: answer chk:rel-properties
1. È riflessiva, simmetrica e transitiva, ma non antisimmetrica, poiché $(1, 2)$ e $(2, 1)$ vi appartengono entrambe. Le sue classi sono $\{1, 2\}$ e $\{3\}$.
2. Riflessiva: $a + a = 2a$ è pari. Simmetrica: $b + a = a + b$. Transitiva: se $a + b$ e $b + c$ sono pari, allora $a + c = (a + b) + (b + c) - 2b$ è pari.
3. Non è riflessiva, poiché $A$ ha un elemento $a$ e $(a, a)$ manca. È simmetrica e transitiva, poiché le premesse delle implicazioni non sono mai vere.
:::

::: answer chk:rel-equivalence
1. $\{0\}$, $\{-1, 1\}$ e $\{-2, 2\}$.
2. $17 - 5 = 12$, $-3 - 5 = -8$, $29 - 5 = 24$ e $100 - 5 = 95$. Quindi 17 e 29 appartengono a $[5]$, mentre $-3$ e 100 no.
3. Due classi: gli interi pari $[0]$ e gli interi dispari $[1]$.
:::

::: answer chk:rel-partitions
1. La prima è una partizione. La seconda no, poiché i blocchi $\{1, 4\}$ e $\{3, 4, 5\}$ hanno in comune 4.
2. $\{(a, a), (b, b), (b, c), (c, b), (c, c)\}$.
3. La partizione negli interi pari e negli interi dispari.
:::

::: answer chk:rel-quotients
1. $[5] + [9] = [14] = [2]$ e $[5] \cdot [9] = [45] = [9]$, poiché $45 = 3 \cdot 12 + 9$.
2. La prima è ben definita: se $a - a' = 6k$, allora $2a - 2a' = 6 \cdot 2k$. La seconda no: $[0] = [6]$ in $\mathbb{Z}_6$, ma $[0] \neq [6] = [2]$ in $\mathbb{Z}_4$.
3. $(0, 5)$, poiché $2 + 5 = 7 + 0$. La classe è l'intero $-5$.
:::

::: answer chk:rel-orders
1. Sì. È riflessiva per «$a = b$». È antisimmetrica, poiché $a < b - 1$ e $b < a - 1$ non possono valere entrambi. È transitiva: se $a < b - 1$ e $b < c - 1$, allora $a < c - 2 < c - 1$, e i casi con uguaglianza sono immediati. Non è totale, poiché 1 e 2 non sono confrontabili.
2. I divisori sono $1, 2, 3, 6, 9, 18$. In basso 1; sopra di esso 2 e 3; sopra 3 il numero 9 e sopra 2 e 3 il numero 6; in cima 18, collegato a 6 e 9. Gli archi sono $(1, 2)$, $(1, 3)$, $(2, 6)$, $(3, 6)$, $(3, 9)$, $(6, 18)$ e $(9, 18)$.
3. $\varnothing$, $\{1\}$, $\{1, 2\}$, $\{1, 3\}$ e $\{1, 2, 3\}$.
:::

::: answer chk:rel-bounds
1. I maggioranti sono i numeri $u \geq 1$, e l'estremo superiore è 1. L'insieme non ha elemento massimo, poiché $1 - \frac{1}{n} < 1 - \frac{1}{n + 1}$ per ogni $n$.
2. L'estremo superiore è 6 e l'estremo inferiore è 1.
3. $[0, 1]$ ha estremo superiore 1, che appartiene all'insieme. $[0, 1)$ ha estremo superiore 1, che non vi appartiene.
:::

## Esercizi

::: solution exr:rel-test-properties
1. Riflessiva, poiché $a \leq a + 1$. Non simmetrica: $0 \leq 5 + 1$, ma non $5 \leq 0 + 1$. Non antisimmetrica: $0 \leq 1 + 1$ e $1 \leq 0 + 1$, ma $0 \neq 1$. Non transitiva: $2 \leq 1 + 1$ e $1 \leq 0 + 1$, ma non $2 \leq 0 + 1$.
2. Non riflessiva, poiché $0 \cdot 0 = 0$. Simmetrica. Non antisimmetrica: $1 \cdot 2 > 0$ e $2 \cdot 1 > 0$. Transitiva: $xy > 0$ significa che $x$ e $y$ sono non nulli con lo stesso segno, quindi $xy > 0$ e $yz > 0$ danno lo stesso segno a $x$, $y$ e $z$, e $xz > 0$.
3. Riflessiva, poiché $x^2 \geq 0$. Simmetrica. Non antisimmetrica, come al punto 2. Non transitiva: $1 \cdot 0 \geq 0$ e $0 \cdot (-1) \geq 0$, ma $1 \cdot (-1) < 0$.
4. Questa è la congruenza modulo 5: riflessiva, simmetrica e transitiva per l'@ex:rel-congruence. Non antisimmetrica: $0$ e $5$ sono in relazione in entrambi i versi.
5. Riflessiva, non simmetrica (poiché $(3, 1)$ manca), antisimmetrica e transitiva. L'unico cammino di due frecce tra elementi distinti è $1 \to 3 \to 4$, e $(1, 4)$ è presente. Quindi $R$ è un ordine parziale: la catena $1, 3, 4$ e l'elemento 2 isolato. Non è totale, poiché 2 non è confrontabile con 1.
6. Riflessiva, simmetrica e transitiva, poiché ogni persona ha esattamente una via. Non antisimmetrica quando due persone abitano nella stessa via.
:::

::: solution exr:rel-tables-graphs
1. La tabella ha uni nelle posizioni $(1, 2)$, $(2, 2)$, $(2, 3)$, $(3, 4)$ e $(4, 1)$, e zeri altrove. Il grafo è il ciclo $1 \to 2 \to 3 \to 4 \to 1$ con un cappio in 2.
2. $R^{-1} = \{(2, 1), (3, 2), (4, 3), (1, 4), (2, 2)\}$, lo stesso ciclo percorso all'indietro, con il cappio in 2.
3. Per la riflessività aggiungi $(1, 1)$, $(3, 3)$ e $(4, 4)$. Per la simmetria aggiungi $(2, 1)$, $(3, 2)$, $(4, 3)$ e $(1, 4)$.
4. No: 2 è la prima componente di due coppie. Né lo è $R^{-1}$: 2 è la prima componente di $(2, 1)$ e $(2, 2)$.
:::

::: solution exr:rel-classes-compute
1. $[0] = \{\dots, -5, 0, 5, 10, \dots\}$, $[1] = \{\dots, -4, 1, 6, 11, \dots\}$ e allo stesso modo $[2]$, $[3]$ e $[4]$.
2. $[0] = \mathbb{Z}$, $[\frac12] = \{n + \frac12 : n \in \mathbb{Z}\}$ e $[\pi] = \{n + \pi : n \in \mathbb{Z}\}$. Il rappresentante in $[0, 1)$ di $[x]$ è $x - \lfloor x \rfloor$, quindi $0$, $\frac12$ e $\pi - 3$.
3. Le classi sono le circonferenze centrate nell'origine, e l'insieme $\{(0, 0)\}$ che contiene solo l'origine.
4. $(0, 2)$, $(1, 3)$, $(2, 4)$ e $(3, 5)$.
:::

::: solution exr:rel-hasse-draw
1. I divisori sono $1, 2, 3, 5, 6, 10, 15, 30$. Il diagramma è un cubo: 1 in basso, poi 2, 3, 5, poi 6, 10, 15, poi 30. Ha la forma della @fig:hasse-subsets, perché un divisore di $30 = 2 \cdot 3 \cdot 5$ è il prodotto di un sottoinsieme di $\{2, 3, 5\}$, e $d \mid d'$ esattamente quando il sottoinsieme di $d$ è contenuto in quello di $d'$.
2. Le relazioni di copertura sono $(1, 2)$, $(1, 3)$, $(1, 5)$, $(1, 7)$, $(2, 4)$, $(2, 6)$, $(3, 6)$ e $(4, 8)$. Gli elementi massimali sono 5, 6, 7 e 8, e l'unico elemento minimale è 1, che è l'elemento minimo. Non esiste un elemento massimo.
3. Una catena verticale $1, 2, 3, 4$.
:::

::: solution exr:rel-bounds-compute
1. Maggioranti $u \geq 1$, minoranti $\ell \leq 0$; $\sup = 1$ è l'elemento massimo; $\inf = 0$, e non esiste un elemento minimo.
2. Maggioranti $u \geq 1$, minoranti $\ell \leq 0$; $\sup = 1$, l'elemento massimo; $\inf = 0$, e non esiste un elemento minimo, poiché $\frac{1}{n + 1} < \frac{1}{n}$.
3. L'insieme è $(-2, 2)$: $\sup = 2$ e $\inf = -2$, e non esiste né un elemento massimo né uno minimo.
4. L'insieme è $\{-1, 1\}$: $\sup = 1$ e $\inf = -1$, che sono rispettivamente il suo elemento massimo e quello minimo.
5. $\mathbb{Z}$ non ha maggioranti né minoranti, quindi non ha estremo superiore né estremo inferiore.
:::

::: solution exr:rel-five-equivalences
1. Ogni relazione contiene le tre coppie $(a, a)$. La partizione $\{\{1\}, \{2\}, \{3\}\}$ dà solo queste. La partizione $\{\{1, 2\}, \{3\}\}$ aggiunge $(1, 2), (2, 1)$; $\{\{1, 3\}, \{2\}\}$ aggiunge $(1, 3), (3, 1)$; $\{\{2, 3\}, \{1\}\}$ aggiunge $(2, 3), (3, 2)$; e $\{\{1, 2, 3\}\}$ dà tutte le 9 coppie.
2. Blocco da $4$: una partizione. $3 + 1$: quattro, una per ogni scelta dell'elemento da solo. $2 + 2$: tre, poiché il blocco contenente 1 ha uno tra tre compagni possibili e il resto forma l'altro blocco. $2 + 1 + 1$: sei, una per ogni coppia. $1 + 1 + 1 + 1$: una. In totale $1 + 4 + 3 + 6 + 1 = 15$.
3. Una relazione riflessiva contiene le 3 coppie $(a, a)$ e un qualsiasi sottoinsieme delle altre 6 coppie: $2^6 = 64$ relazioni. Per quelle riflessive e simmetriche, le altre coppie si dividono in 3 gruppi di due coppie simmetriche, e per ogni gruppo scegli se includerlo o no: $2^3 = 8$ relazioni.
:::

::: solution exr:rel-congruence-classes
1. Scrivi $a = qn + r$ e $b = q'n + r'$ con $0 \leq r, r' < n$. Allora $a - b = (q - q')n + (r - r')$. Se $r = r'$, allora $n \mid a - b$. Viceversa, se $n \mid a - b$, allora $n \mid r - r'$. Ma $-n < r - r' < n$, e l'unico multiplo di $n$ in questo intervallo è 0, quindi $r = r'$.
2. Le righe per $[0], [1], [2], [3]$ sono $[0], [0], [0], [0]$; poi $[0], [1], [2], [3]$; poi $[0], [2], [0], [2]$; poi $[0], [3], [2], [1]$.
3. Dalla tabella, $[a]^2$ è $[0]$ o $[1]$ per ciascuna delle quattro classi, quindi $a^2 \equiv 0$ o $1 \pmod{4}$. Una somma di due quadrati è quindi congrua a $0$, $1$ o $2$ modulo 4, mai a 3.
:::

::: solution exr:rel-kernel-equivalence
1. L'uguaglianza in $B$ è riflessiva, simmetrica e transitiva, quindi lo stesso vale per $f(a) = f(a')$.
2. $x \in [a]$ significa $f(x) = f(a)$, cioè $f(x) \in \{f(a)\}$, cioè $x \in f^{-1}(\{f(a)\})$.
3. L'ipotesi della @prop:well-defined-quotient-map è la definizione di $\sim$, quindi $\bar f$ è una funzione. Se $\bar f([a]) = \bar f([a'])$, allora $f(a) = f(a')$, quindi $a \sim a'$ e $[a] = [a']$.
4. L'immagine di $\bar f$ è l'insieme dei valori $f(a)$, che è $f(A)$. Quindi $\bar f$, con codominio $f(A)$, è iniettiva e suriettiva.
:::

::: solution exr:rel-intersection-union
1. Ogni proprietà vale per $R$ e per $S$, quindi vale per $R \cap S$. Per esempio, se $(a, b)$ e $(b, c)$ appartengono a $R \cap S$, allora $(a, c)$ appartiene a $R$ e a $S$. La classe di $a$ rispetto a $R \cap S$ è l'intersezione della sua classe rispetto a $R$ e della sua classe rispetto a $S$.
2. Sia $R$ con le classi $\{1, 2\}, \{3\}$ e $S$ con le classi $\{1\}, \{2, 3\}$. Allora $(1, 2)$ e $(2, 3)$ appartengono a $R \cup S$, ma $(1, 3)$ no. La transitività non vale, mentre riflessività e simmetria valgono sempre per l'unione.
3. Sì. Riflessività e transitività si ereditano come al punto 1, e l'antisimmetria si eredita perché $R \cap S \subseteq R$.
:::

::: solution exr:rel-well-defined
1. Ben definita: se $6 \mid a - a'$, allora $3 \mid a - a'$.
2. Non ben definita: $[0] = [3]$ in $\mathbb{Z}_3$, ma $[0] \neq [3]$ in $\mathbb{Z}_6$.
3. Ben definita: se $a - a' = 6k$, allora $3a - 3a' = 6 \cdot 3k$.
4. Ben definita, per le regole dell'@ex:rel-addition-mod-n: $a^3 + 2a$ è costruito da $a$ tramite somme e prodotti.
5. Non ben definita: $[0] = [4]$ in $\mathbb{Z}_4$, ma $2^0 = 1$ e $2^4 = 16$, e $[1] \neq [16] = [0]$.
:::

::: solution exr:rel-lean-equivalence
La riga mancante è `exact hab.trans hbc`. Qui `hab : a % 3 = b % 3` e `hbc : b % 3 = c % 3`, e `hab.trans hbc` le compone in `a % 3 = c % 3`. Per il resto della divisione per 7, cambia `3` in `7` nella prima riga; il resto della dimostrazione resta invariato, poiché non usa mai il numero.
:::

## Suggerimenti

::: hint exr:rel-rationals-quotient
1. Riflessiva e simmetrica sono immediate. Per la transitività siano $ad = bc$ e $cf = de$. Allora $adf = bcf = bde$, quindi $d(af - be) = 0$, e $d \neq 0$ dà $af = be$.
2. $bd \neq 0$ poiché $b \neq 0$ e $d \neq 0$. Cambia una coppia: sia $ab' = a'b$. Dimostra $(ad + bc)b'd = (a'd + b'c)bd$ moltiplicando ed espandendo.
3. Se $ab' = a'b$, allora $(ac)(b'd) = (a'c)(bd)$.
4. $(1, 2) \sim (2, 4)$, ma i valori sono 1 e 2.
:::

::: hint exr:rel-maximal-finite
1. Ogni passo porta a un elemento strettamente più grande. Per la transitività e l'antisimmetria nessun elemento appare due volte nel cammino, quindi il cammino si interrompe dopo al massimo $\lvert S \rvert$ passi, in un elemento massimale.
2. Sia $m$ l'unico elemento massimale e $x \in A$. Sali da $x$ come al punto 1. Il cammino termina in un elemento massimale, che è $m$, quindi $x \preceq m$ per transitività.
3. Ogni $n \in \mathbb{N}$ ha $n < n + 1$, quindi non è massimale. Nulla sta sopra $m$, quindi $m$ è massimale. L'elemento $m$ non è massimo, poiché $0 \not\preceq m$.
:::

::: hint exr:rel-int-pairs-multiplication
1. $(a - b)(c - d) = (ac + bd) - (ad + bc)$, quindi $(e, f) = (ac + bd, ad + bc)$.
2. Sia $(a, b) \sim (a', b')$, quindi $a + b' = b + a'$. Moltiplica questa equazione per $c$ e per $d$, e somma i risultati in due modi, per ottenere $(ac + bd) + (a'd + b'c) = (ad + bc) + (a'c + b'd)$. Poi cambia la seconda coppia nello stesso modo.
3. $(e, f) = (0 \cdot 0 + 1 \cdot 1, 0 \cdot 1 + 1 \cdot 0) = (1, 0)$.
:::

::: hint exr:rel-lub-lcm
1. Sia $m$ il minimo comune multiplo. È un maggiorante di $\{a, b\}$. Ogni maggiorante è un multiplo comune, quindi un multiplo di $m$, e dunque $m$ lo divide.
2. Un maggiorante sarebbe un intero positivo divisibile per ogni intero positivo, in particolare per sé stesso più uno. Un tale numero non esiste, quindi non esiste un estremo superiore.
3. Un insieme finito non vuoto di interi positivi ha come estremo superiore il minimo comune multiplo. Un insieme che contiene 0, e un insieme infinito, hanno 0 come unico maggiorante. L'insieme vuoto ha estremo superiore 1.
:::

::: hint exr:rel-lean-dvd-trans
Scrivi `obtain ⟨l, hl⟩ := h2`, così `hl : c = b * l`. Il fattore dell'obiettivo è `k * l`: `exact ⟨k * l, by rw [hl, hk, Nat.mul_assoc]⟩`. Le riscritture trasformano l'obiettivo `c = a * (k * l)` in `a * k * l = a * (k * l)`, che è `Nat.mul_assoc`. La dimostrazione in una riga è `dvd_trans h1 h2`.
:::

::: hint exr:rel-szpilrajn
1. Per l'@exr:rel-maximal-finite, con l'ordine invertito, ogni insieme finito non vuoto ha un elemento minimale, quindi esiste la lista $a_1, \dots, a_n$. Se $a_i \preceq a_j$ con $i > j$, allora $a_i$ appartiene ad $A \setminus \{a_1, \dots, a_{j - 1}\}$ e $a_i \prec a_j$, quindi $a_j$ non era minimale lì. Perciò $a_i \preceq a_j$ implica $i \leq j$.
2. Ogni ordine inizia con 1 e finisce con 12. In mezzo, 2 viene prima di 4 e 6, e 3 viene prima di 6. Ci sono cinque ordini: $2, 3, 4, 6$; $2, 3, 6, 4$; $2, 4, 3, 6$; $3, 2, 4, 6$; $3, 2, 6, 4$.
3. Diciamo che $S$ precede $T$ quando $S \neq T$ e l'elemento massimo di $(S \setminus T) \cup (T \setminus S)$ appartiene a $T$. Questo confronta i numeri binari $\sum_{i \in S} 2^i$ e $\sum_{i \in T} 2^i$. Se $S \subsetneq T$, allora tutti gli elementi della differenza appartengono a $T$. Il teorema completo di Szpilrajn richiede l'assioma della scelta, nella forma del lemma di Zorn.
:::
