---
title: L'applicazione duale
source: content/A2-advanced-linear-algebra/03-duality/05-dual-map.md
source_hash: "f4b264fd"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare $T \colon V \to W$ sposta i vettori da $V$ a $W$. Sposta anche i funzionali, ma nella direzione opposta: un funzionale su $W$ diventa un funzionale su $V$ quando applichiamo prima $T$. Questa sezione definisce l'applicazione duale e mostra che la sua matrice è la trasposta.

## Definizione

::: definition def:dual-map (Applicazione duale)
Sia $T \colon V \to W$ lineare. L'**applicazione duale** di $T$ è
$$ T' \colon W^{*} \to V^{*}, \qquad T'(\psi) = \psi \circ T . $$
:::

::: lean def:dual-map
:::

La composizione $\psi \circ T$ è lineare da $V$ a $F$, quindi appartiene a $V^{*}$. L'applicazione $T'$ è lineare: $(\psi_1 + \psi_2) \circ T = \psi_1 \circ T + \psi_2 \circ T$, e $(c\psi) \circ T = c(\psi \circ T)$. La @fig:dual-map-diagram mostra la definizione come diagramma. Dato $\psi$ su $W$, c'è un solo modo ovvio di ottenere un funzionale su $V$, ed è proprio $T'$.

::: figure fig:dual-map-diagram {fig=a2-dual-map-diagram width=0.85}
L'applicazione duale. Un funzionale $\psi$ su $W$ e l'applicazione $T$ si combinano nel funzionale $\psi \circ T$ su $V$, la freccia curva. L'applicazione duale $T'$ è la regola $\psi \mapsto \psi \circ T$, e va da $W^{*}$ a $V^{*}$.
:::

L'applicazione duale è chiamata anche trasposta di $T$. Molti libri scrivono $T^{*}$ o $T^{t}$ per essa. Questo volume riserva $T^{*}$ all'aggiunta del Capitolo 8, un'applicazione che richiede un prodotto scalare.

::: example ex:dual-map-matrix-example (L'applicazione duale di un'applicazione da $\mathbb{R}^2$ a $\mathbb{R}^3$)
Sia $T \colon \mathbb{R}^2 \to \mathbb{R}^3$ definita da $T(x, y) = (x + y, 2y, x)$, e sia $\psi(u, v, w) = u - w$ su $\mathbb{R}^3$. Allora
$$ T'(\psi)(x, y) = \psi(x + y, 2y, x) = (x + y) - x = y . $$
Nelle righe: $\psi$ è la riga $(1, 0, -1)$, e $T'(\psi)$ è la riga $(0, 1)$. Questa è la riga di $\psi$ moltiplicata per la matrice di $T$:
$$ \begin{pmatrix} 1 & 0 & -1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 2 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 \end{pmatrix} . $$
:::

In generale, se $T$ è la moltiplicazione delle colonne per la matrice $A$ e $\psi$ è la riga $a$, allora $T'(\psi)$ è la riga $aA$. Scritto in colonne, questo è $A^{\mathsf T} a^{\mathsf T}$, quindi la matrice di $T'$ è $A^{\mathsf T}$. Il teorema seguente afferma questo per basi qualsiasi.

## La matrice dell'applicazione duale

::: theorem thm:dual-map-matrix (La matrice dell'applicazione duale è la trasposta)
Sia $T \colon V \to W$ lineare, siano $b_1, \dots, b_n$ una base di $V$ e $c_1, \dots, c_m$ una base di $W$, e sia $A$ la matrice di $T$ in queste basi. Allora la matrice di $T'$ nelle basi duali $\psi_1, \dots, \psi_m$ di $W^{*}$ e $\varphi_1, \dots, \varphi_n$ di $V^{*}$ è $A^{\mathsf T}$.
:::

::: proof
La matrice $A = (a_{ij})$ è definita da $T b_j = \sum_i a_{ij} c_i$. Applichiamo $T'(\psi_i)$ a $b_j$:
$$ T'(\psi_i)(b_j) = \psi_i(T b_j) = \psi_i \Big( \sum_k a_{kj} c_k \Big) = a_{ij} . $$
Per l'@eq:dual-expansions, un funzionale è la somma dei suoi valori sulla base multipli per la base duale, quindi $T'(\psi_i) = \sum_j a_{ij} \varphi_j$. La colonna della matrice di $T'$ che corrisponde a $\psi_i$ contiene le coordinate $a_{i1}, \dots, a_{in}$, che formano la riga $i$ di $A$. Quindi la matrice di $T'$ è $A^{\mathsf T}$.
:::

::: lean thm:dual-map-matrix
:::

Quindi la [[transpose|trasposta]] di A1 non è un trucco formale. È la matrice di un'applicazione che corre nella direzione opposta, tra gli spazi duali. La regola $(AB)^{\mathsf T} = B^{\mathsf T} A^{\mathsf T}$ di A1 ha allora un motivo, che la proposizione seguente fornisce.

::: proposition prop:dual-map-rules (Regole per le applicazioni duali)
Siano $T \colon U \to V$ e $S \colon V \to W$ lineari. Allora $(S T)' = T' S'$ e $I_V' = I_{V^{*}}$. Se $T$ è un isomorfismo, lo è anche $T'$, e $(T^{-1})' = (T')^{-1}$.
:::

::: proof
Per $\psi$ in $W^{*}$, $(ST)'(\psi) = \psi \circ S \circ T = T'(\psi \circ S) = T'(S'(\psi))$. L'identità è chiara. Se $T$ ha l'inversa $T^{-1}$, allora $T' (T^{-1})' = (T^{-1} T)' = I'$, e nello stesso modo $(T^{-1})' T' = I'$.
:::

::: lean prop:dual-map-rules
:::

L'ordine si inverte perché $T'$ va all'indietro. Per riportare un funzionale su $W$ a $U$, prima la si riporta a $V$ tramite $S$, poi a $U$ tramite $T$.

## Il nucleo dell'applicazione duale

Quali funzionali manda $T'$ a 0? Quelli con $\psi \circ T = 0$, cioè quelli che si annullano su ogni vettore $Tv$.

::: proposition prop:dual-map-kernel (Il nucleo dell'applicazione duale)
Per ogni applicazione lineare $T \colon V \to W$, di dimensione qualsiasi,
$$ \ker T' = (\operatorname{im} T)^0 . $$ {#eq:dual-kernel}
:::

::: proof
$T'(\psi) = 0$ significa $\psi(Tv) = 0$ per ogni $v$ in $V$, cioè $\psi$ è nullo su $\operatorname{im} T$.
:::

::: lean prop:dual-map-kernel
:::

Quindi $T'$ è iniettiva esattamente quando $\operatorname{im} T$ ha annullatore 0, cioè quando $T$ è suriettiva. Qui usiamo il fatto che un sottospazio diverso da $W$ ha un annullatore non nullo, cosa che il primo passo della dimostrazione della @prop:dual-annihilator-match mostra in dimensione qualsiasi. Un esercizio di livello 2 chiede l'enunciato speculare, che $T'$ è suriettiva esattamente quando $T$ è iniettiva.

::: example ex:dual-map-derivative (La duale della derivata)
Sia $D$ la derivata sullo spazio $\mathcal{P}_2$ dei polinomi di grado al massimo 2. Allora $D'(\operatorname{ev}_0)$ è il funzionale $p \mapsto p'(0)$, e $D'(I)$ per $I(p) = \int_0^1 p$ è $p \mapsto \int_0^1 p' = p(1) - p(0)$. Quindi $D'(I) = \operatorname{ev}_1 - \operatorname{ev}_0$: il teorema fondamentale del calcolo è un enunciato su un'applicazione duale. L'immagine di $D$ è $\mathcal{P}_1$, quindi $\ker D'$ è $\mathcal{P}_1^0$, la retta generata dal funzionale che legge il coefficiente di $x^2$.
:::

::: check chk:dual-map
1. Sia $T(x, y) = (2x - y, x + 3y)$ e $\psi(u, v) = u + v$. Calcola $T'(\psi)$.
2. Una matrice $A$ è $3 \times 5$. Tra quali spazi va l'applicazione duale di $x \mapsto Ax$, e qual è la sua matrice nelle basi canoniche duali?
3. Se $T$ è l'applicazione nulla, quanto vale $T'$?
:::
