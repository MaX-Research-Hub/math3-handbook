---
title: Cambio di campo
source: content/A2-advanced-linear-algebra/01-vector-spaces/07-fld-change-of-field.md
source_hash: "e4dc4b4e"
translator: agent
reviewed_by: ""
---

Uno spazio su $\mathbb{C}$ è anche uno spazio su $\mathbb{R}$: smettiamo di usare gli scalari complessi che non sono reali. Questa sezione esamina che cosa succede a basi e dimensione quando il campo si restringe. La risposta è una formula prodotto, la legge della torre, e ha una conseguenza rapida per i campi finiti.

## Restrizione degli scalari

::: definition def:fld-restriction-of-scalars (Restrizione degli scalari)
Sia $F$ un sottocampo di $K$ e sia $V$ uno spazio su $K$. Lo stesso insieme $V$, con la stessa addizione e con i multipli $cv$ solo per $c$ in $F$, è uno spazio su $F$. Il passo dallo spazio su $K$ a questo spazio su $F$ è la **restrizione degli scalari**.
:::

::: lean def:fld-restriction-of-scalars
:::

Le regole di uno spazio con scalari in $F$ sono tra le regole per gli scalari in $K$, quindi non c'è nulla da dimostrare. Un sottospazio su $K$ è un sottospazio su $F$, e un'applicazione lineare su $K$ è lineare su $F$. Il viceversa non vale: ci sono più sottospazi su $F$ e più applicazioni lineari su $F$.

::: example ex:fld-c-over-r (I numeri complessi come piano reale)
Restringiamo gli scalari di $\mathbb{C}$ da $\mathbb{C}$ a $\mathbb{R}$. I numeri $1$ e $i$ formano una base su $\mathbb{R}$: ogni $z$ è $a \cdot 1 + b \cdot i$ con $a$, $b$ reali in un modo solo. Quindi $\mathbb{C}$ su $\mathbb{R}$ è il piano $\mathbb{R}^2$, e $z = 3 + 2i$ ha coordinate $(3, 2)$, come nella @fig:fld-c-over-r (a).

La moltiplicazione per $w = 1 + i$ è lineare su $\mathbb{C}$, quindi è lineare su $\mathbb{R}$. Manda $1$ in $1 + i$ e $i$ in $i - 1$, quindi nella base $1$, $i$ la sua matrice è
$$ M = \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix} = \sqrt{2} \begin{bmatrix} \cos 45^\circ & -\sin 45^\circ \\ \sin 45^\circ & \cos 45^\circ \end{bmatrix} , $$
una rotazione di $45^\circ$ moltiplicata per $\sqrt{2}$. In generale, la moltiplicazione per $a + bi$ ha matrice $\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$. La coniugazione complessa $z \mapsto \bar z$ è lineare su $\mathbb{R}$, con matrice $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$, ma non è lineare su $\mathbb{C}$, poiché $\overline{iz} = -i\bar z$. Le applicazioni lineari su $\mathbb{R}$ del piano che sono lineari su $\mathbb{C}$ sono esattamente le moltiplicazioni, le cui matrici hanno la forma qui sopra.
:::

::: figure fig:fld-c-over-r {fig=a2-fld-c-over-r width=0.95}
I numeri complessi come spazio su $\mathbb{R}$. (a) La base $1$, $i$, e $z = 3 \cdot 1 + 2 \cdot i$ con le coordinate $(3, 2)$. (b) La moltiplicazione per $1 + i$ è lineare su $\mathbb{R}$. Manda il quadrato unitario, tratteggiato, di vertici $0$, $1$, $1 + i$, $i$, nel quadrato di vertici $0$, $1 + i$, $2i$, $-1 + i$: una rotazione di $45^\circ$ e una dilatazione per $\sqrt{2}$.
:::

Lo stesso vale per $\mathbb{C}^n$. Se $e_1, \dots, e_n$ è una base su $\mathbb{C}$, allora $e_1, ie_1, \dots, e_n, ie_n$ è una base su $\mathbb{R}$, e $\mathbb{C}^n$ su $\mathbb{R}$ è una copia di $\mathbb{R}^{2n}$. Una matrice complessa $n \times n$ diventa una matrice reale $2n \times 2n$ fatta di blocchi $2 \times 2$ della forma qui sopra. Il Capitolo 8 la usa quando confronta i prodotti scalari reali e complessi.

## La legge della torre

::: definition def:fld-extension-degree (Grado di un'estensione di campi)
Sia $F$ un sottocampo di $K$. Il **grado dell'estensione** è $[K : F] = \dim_F K$, la dimensione di $K$ come spazio su $F$. L'estensione è finita quando il suo grado è finito.
:::

::: lean def:fld-extension-degree
:::

Quindi $[\mathbb{C} : \mathbb{R}] = 2$, $[\mathbb{Q}(\sqrt{2}) : \mathbb{Q}] = 2$, e $[\mathbb{R} : \mathbb{Q}]$ è infinito per la @prop:fld-r-over-q. Il teorema seguente è il motivo della parola «torre».

::: theorem thm:fld-tower (Legge della torre)
Sia $F$ un sottocampo di $K$ e sia $V$ uno spazio su $K$. Se $(a_i)_{i \in I}$ è una base di $K$ su $F$ e $(v_j)_{j \in J}$ è una base di $V$ su $K$, allora i prodotti $(a_iv_j)_{(i, j) \in I \times J}$ formano una base di $V$ su $F$. In dimensione finita,
$$ \dim_F V = [K : F] \cdot \dim_K V . $$ {#eq:fld-tower}
:::

::: proof
I prodotti generano. Ogni $v$ è $\sum_j c_jv_j$ con $c_j$ in $K$, e ogni $c_j$ è $\sum_i d_{ij}a_i$ con $d_{ij}$ in $F$, quindi $v = \sum_{i, j} d_{ij}(a_iv_j)$, una combinazione con coefficienti in $F$ e supporto finito.

I prodotti sono indipendenti. Sia $\sum_{i, j} d_{ij}a_iv_j = 0$ con $d_{ij}$ in $F$, a supporto finito. Raggruppiamo i termini per $j$: $\sum_j \left(\sum_i d_{ij}a_i\right) v_j = 0$. Le somme interne sono elementi di $K$, e i $v_j$ sono indipendenti su $K$, quindi $\sum_i d_{ij}a_i = 0$ per ogni $j$. Gli $a_i$ sono indipendenti su $F$, quindi ogni $d_{ij} = 0$. Il conteggio $|I \times J| = |I| \cdot |J|$ dà l'@eq:fld-tower.
:::

::: lean thm:fld-tower
:::

Prendi $V$ un campo $L$ che contiene $K$. Allora la legge della torre dice $[L : F] = [L : K] \cdot [K : F]$.

::: example ex:fld-tower-sqrt2-sqrt3 (Una torre di grado quattro)
Sia $K = \mathbb{Q}(\sqrt{2})$ e sia $L$ l'insieme dei numeri $u + v\sqrt{3}$ con $u$, $v$ in $K$. Come nell'@ex:fld-q-sqrt2, $L$ è un campo, purché $\sqrt{3}$ non stia in $K$. Infatti $(a + b\sqrt{2})^2 = 3$ con $a$, $b$ razionali dà $a^2 + 2b^2 = 3$ e $2ab = 0$. Se $b = 0$, allora $a^2 = 3$. Se $a = 0$, allora $2b^2 = 3$, e $(2b)^2 = 6$. Entrambi sono impossibili, poiché $\sqrt{3}$ e $\sqrt{6}$ sono irrazionali. Quindi $[L : K] = 2$, con base $1$, $\sqrt{3}$, e la legge della torre dà $[L : \mathbb{Q}] = 2 \cdot 2 = 4$, con base data dai prodotti $1$, $\sqrt{2}$, $\sqrt{3}$, $\sqrt{6}$, mostrata nella @fig:fld-tower.
:::

::: figure fig:fld-tower {fig=a2-fld-tower width=0.95}
Una torre di campi. (a) $\mathbb{Q} \subset \mathbb{Q}(\sqrt{2}) \subset \mathbb{Q}(\sqrt{2}, \sqrt{3})$, con grado 2 in ogni passo e grado $2 \cdot 2 = 4$ per tutta la torre. (b) La base di $\mathbb{Q}(\sqrt{2}, \sqrt{3})$ su $\mathbb{Q}$: ogni prodotto di un vettore di base $1$ o $\sqrt{2}$ del passo inferiore con un vettore di base $1$ o $\sqrt{3}$ del passo superiore.
:::

La legge della torre mostra anche che cosa è impossibile. Una costruzione con riga e compasso produce numeri con radici quadrate, quindi ogni numero che produce sta in una torre di passi di grado 2, un campo il cui grado su $\mathbb{Q}$ è una potenza di 2. Il numero $\sqrt[3]{2}$ sta in un campo di grado 3 su $\mathbb{Q}$, e 3 non divide una potenza di 2. Questa è la dimostrazione classica che nessuna costruzione con riga e compasso raddoppia il cubo. I dettagli appartengono alla teoria dei campi, in A5 Teoria di Galois.

## La cardinalità di un campo finito

::: proposition prop:fld-finite-field-size (Cardinalità di un campo finito)
Un campo finito $F$ ha $p^n$ elementi, dove $p = \operatorname{char} F$ è un primo e $n = [F : \mathbb{F}_p]$.
:::

::: proof
Se la caratteristica fosse 0, i multipli $m \cdot 1$ per $m = 1, 2, 3, \dots$ sarebbero tutti distinti e $F$ sarebbe infinito. Quindi la caratteristica è un primo $p$ per la @prop:fld-char-prime, e il campo primo di $F$ è una copia di $\mathbb{F}_p$ (@def:fld-prime-field). Restringiamo gli scalari di $F$ a quella copia di $\mathbb{F}_p$. Allora $F$ è uno spazio su $\mathbb{F}_p$. È finito, quindi ha una base finita $a_1, \dots, a_n$, e i suoi elementi sono le combinazioni $c_1a_1 + \dots + c_na_n$ con $c_i$ in $\mathbb{F}_p$, ottenute una sola volta ciascuna. Esistono $p^n$ combinazioni di questo tipo.
:::

::: lean prop:fld-finite-field-size
:::

Quindi nessun campo ha 6 o 10 elementi. Un campo con 4 elementi esiste, ma non è $\mathbb{Z}/4\mathbb{Z}$. L'@exr:fld-four-elements lo costruisce come insieme $\{0, 1, a, a + 1\}$ con $a^2 = a + 1$. In effetti esiste un campo con $p^n$ elementi per ogni primo $p$ e ogni $n \ge 1$, ed è unico a meno di isomorfismo. La dimostrazione richiede i polinomi; A4 Anelli la dà, e la dà anche [@lidl1997, Capitolo 2]. Su un tale campo $\mathbb{F}_q$ il conteggio della @prop:fld-count-subspaces vale come enunciato, poiché la sua dimostrazione usava solo il numero $q$ di elementi.

::: check chk:fld-change-of-field
1. Trova una base di $\mathbb{C}^2$ su $\mathbb{R}$, e le coordinate di $(1 + i, 2)$ in essa.
2. Qual è la matrice di $z \mapsto (2 - 3i)z$ come applicazione di $\mathbb{R}^2$?
3. Un campo con 8 elementi può contenere un sottocampo con 4 elementi? Usa la legge della torre.
:::
