---
title: Esercizi
source: content/A4-rings/11-noetherian-rings/exercises.md
source_hash: "da358912"
translator: agent
reviewed_by: ""
---

::: exercise exr:noeth-generators-monomial {level=1}
Sia $I = (x^3 y, x^2 y^2, x y^4, x^5, x^2 y^3)$ in $F[x, y]$.

1. Disegna i monomi di $I$ come punti di $\mathbb{N}^2$ e trova i generatori minimali di $I$.
2. $x^4 y + x y^5$ appartiene a $I$? E $x^4 + x y^5$?
3. Qualche potenza di $y$ appartiene a $I$? Che cosa ci dice questo sulla dimensione di $F[x, y]/I$?
:::

::: exercise exr:noeth-is-noetherian {level=1}
Stabilisci quali anelli sono noetheriani e giustifica ogni risposta.

1. $\mathbb{Z}[x, y]/(x^2 - y^3)$.
2. $\mathbb{Q}[x_1, x_2, \dots]$, con infinite variabili.
3. $\mathbb{Z}[\tfrac13, i]$.
4. $\mathbb{F}_2[x]/(x^5)$.
5. L'anello dei numeri razionali $a/b$ con $b$ dispari.
:::

::: exercise exr:noeth-small-varieties {level=1}
Disegna queste varietà affini in $\mathbb{R}^2$.

1. $V(x^2 - y^2)$ e $V(x^2 + y^2)$.
2. $V(xy, x - 1)$ e $V(xy, x^2 + y^2 - 4)$.
3. $V(y - x^2, y - 1)$ e $V((y - x^2)(y - 1))$.
:::

::: exercise exr:noeth-fractions {level=2}
Sia $R$ un dominio noetheriano con campo delle frazioni $K$, e sia $S \subseteq R$ un insieme di elementi non nulli con $1 \in S$ e $st \in S$ per ogni $s, t \in S$. Sia $S^{-1}R \subseteq K$ l'anello di frazioni $a/s$ con $a \in R$ e $s \in S$, come nella @def:idom-ring-of-fractions.

1. Per un ideale $J$ di $S^{-1}R$, dimostra che $J \cap R$ è un ideale di $R$ e che $J$ è l'insieme delle frazioni $a/s$ con $a \in J \cap R$ e $s \in S$.
2. Concludi che $S^{-1}R$ è noetheriano. Quindi $\mathbb{Z}_{(p)}$ e $\mathbb{Z}[\tfrac1n]$ sono noetheriani.
:::

::: exercise exr:noeth-minimal-generators {level=2}
Sia $I = (x^3, x^2 y, y^4, x y^3) + (x^2 y^2)$ in $F[x, y]$.

1. Trova i generatori minimali di $I$ e disegna la scalinata.
2. Elenca i monomi standard e trova la dimensione di $F[x, y]/I$.
3. Trova un ideale monomiale di $F[x, y]$ con quattro generatori minimali il cui quoziente ha dimensione $6$.
:::

::: exercise exr:noeth-surjective-injective {level=2}
Sia $M$ un modulo noetheriano e $\varphi : M \to M$ un omomorfismo suriettivo.

1. Dimostra che $\ker \varphi \subseteq \ker \varphi^2 \subseteq \ker \varphi^3 \subseteq \cdots$ e che la catena si ferma a un certo $\ker \varphi^n$.
2. Sia $\varphi(m) = 0$. Scrivi $m = \varphi^n(m')$ e dimostra che $m = 0$. Quindi $\varphi$ è iniettivo.
3. Trova un omomorfismo suriettivo del $\mathbb{Z}$-modulo $\mathbb{Z}[\tfrac12]/\mathbb{Z}$ in sé stesso che non sia iniettivo. Quale ipotesi non è soddisfatta?
:::

::: exercise exr:noeth-z-x-squared {level=2}
Sia $R = \mathbb{Z}[x]/(x^2)$ e indica con $\varepsilon$ la classe di $x$.

1. Dimostra che $R$ è noetheriano in due modi: per il @cor:noeth-polynomials, e come $\mathbb{Z}$-modulo con base $1, \varepsilon$, per la @prop:noeth-fg-module.
2. Dimostra che l'ideale $(2, \varepsilon)$ non è principale.
3. $(\varepsilon)$ è un ideale primo? Un ideale primario?
:::

::: exercise exr:noeth-ideal-of-points {level=2}
Sia $F$ un campo.

1. Dimostra che $I(\{a\}) = (x_1 - a_1, \dots, x_n - a_n)$ per un punto $a \in F^n$, e che è un ideale massimale.
2. Dimostra che ogni insieme finito $X \subseteq F^n$ è una varietà affine, con $V(I(X)) = X$.
3. Trova due polinomi $f, g \in \mathbb{R}[x, y]$ tali che $V(f, g) = \{ (0, 0), (1, 0), (0, 1) \}$.
:::

::: exercise exr:noeth-power-series {level=3}
Sia $R$ un anello noetheriano. Dimostra che l'anello $R[[x]]$ delle serie formali di potenze è noetheriano. Segui la dimostrazione del @thm:noeth-hilbert-basis, con il termine di grado più basso al posto del termine direttore.

1. Per un ideale $I$ di $R[[x]]$ e $d \geq 0$, sia $L_d$ l'insieme degli $a \in R$ tali che $I$ contenga un elemento $a x^d + (\text{termini di grado superiore})$, insieme allo $0$. Dimostra che $L_0 \subseteq L_1 \subseteq \cdots$ sono ideali di $R$, e scegli $N$ e gli elementi $f_{d,j}$ come nella dimostrazione.
2. Sia $f \in I$. Sottrai combinazioni degli $f_{d,j}$ per eliminare uno dopo l'altro i termini di $f$ di grado $0, 1, \dots, N - 1$.
3. Per grado $e \geq N$, i coefficienti delle combinazioni, grado per grado, formano delle serie di potenze. Dimostra che convergono in $R[[x]]$ e che $f$ appartiene all'ideale generato dagli $f_{N,j}$ e dagli $f_{d,j}$ con $d < N$.
:::

::: exercise exr:noeth-hilbert-contradiction {level=3}
Fornisci una seconda dimostrazione del @thm:noeth-hilbert-basis. Supponiamo che $I \subseteq R[x]$ non sia finitamente generato. Scegli $f_1 \in I$ di grado minimo, poi $f_{k+1} \in I \setminus (f_1, \dots, f_k)$ di grado minimo.

1. Dimostra che $\deg f_1 \leq \deg f_2 \leq \cdots$.
2. Sia $a_k$ il coefficiente direttore di $f_k$. Dimostra che la catena $(a_1) \subseteq (a_1, a_2) \subseteq \cdots$ si ferma, quindi $a_{k+1} = \sum_{j \leq k} r_j a_j$ per un certo $k$ e $r_j \in R$.
3. Dimostra che $f_{k+1} - \sum_{j \leq k} r_j x^{\deg f_{k+1} - \deg f_j} f_j$ contraddice la scelta di $f_{k+1}$.
:::

::: exercise exr:noeth-dickson-induction {level=3}
Dimostra il punto 2 del @thm:noeth-dickson senza anelli, per induzione su $n$.

1. Dimostra che ogni successione infinita di numeri naturali ha una sottosuccessione infinita non decrescente.
2. Sia $\alpha(1), \alpha(2), \dots$ una successione in $\mathbb{N}^n$. Passa a una sottosuccessione le cui prime componenti non decrescono e usa l'ipotesi induttiva per le altre $n - 1$ componenti.
3. Deduci il punto 1 del @thm:noeth-dickson dal punto 2: se un ideale monomiale non avesse un insieme finito di generatori, potresti scegliere monomi $x^{\alpha(1)}, x^{\alpha(2)}, \dots$ di $I$ con $x^{\alpha(k+1)} \notin (x^{\alpha(1)}, \dots, x^{\alpha(k)})$.
:::

::: exercise exr:noeth-subring-not-noetherian {level=3}
Sia $F$ un campo e $S = F[x, xy, xy^2, xy^3, \dots]$, il sottoanello di $F[x, y]$ generato da $F$ e dai monomi $xy^k$.

1. Dimostra che un monomio $x^a y^b$ appartiene a $S$ esattamente quando $a = b = 0$ oppure $a \geq 1$.
2. Sia $I_k = (x, xy, \dots, xy^k)$ in $S$. Dimostra che $xy^{k+1} \notin I_k$, quindi la catena degli $I_k$ non si ferma.
3. Concludi che un sottoanello di un anello noetheriano non è necessariamente noetheriano.
:::

::: exercise exr:noeth-two-decompositions {level=3}
Sia $I = (x^2, xy)$ in $F[x, y]$.

1. Sia $M$ un ideale massimale di un anello $R$ e $k \geq 1$. Dimostra che ogni elemento di $M$ è nilpotente modulo $M^k$ e che ogni elemento di $R$ fuori da $M$ è un elemento invertibile modulo $M^k$. Concludi che $M^k$ è $M$-primario.
2. Dimostra che $I = (x) \cap (x^2, y) = (x) \cap (x, y)^2$. Entrambe sono scomposizioni primarie con radicali $(x)$ e $(x, y)$.
3. Dimostra che $I = (x) \cap (x^2, y + cx)$ per ogni $c \in F$. Quindi $I$ ha infinite scomposizioni primarie quando $F$ è infinito.
:::

::: exercise exr:noeth-hilbert1890 {level=4 source=hilbert1890}
Hilbert enunciò il teorema della base per le forme, cioè i polinomi omogenei. Da ogni successione infinita $F_1, F_2, \dots$ di forme in $x_1, \dots, x_n$ si possono scegliere $m$ forme in modo che ogni forma della successione sia $A_1 F_1 + \dots + A_m F_m$ con polinomi $A_i$.

1. Deduci questo enunciato dal @cor:noeth-polynomials.
2. Viceversa, supponi l'enunciato di Hilbert per un numero qualsiasi di variabili. Dimostra prima che un ideale generato da un insieme di forme è generato da un numero finito di esse. Sia $I$ un ideale di $F[x_1, \dots, x_n]$. Per $f$ di grado $d$, sia $f^h = x_0^d f(x_1/x_0, \dots, x_n/x_0)$, una forma in $x_0, \dots, x_n$. Applica il primo passo alle forme $f^h$ con $f \in I$, poni $x_0 = 1$ e dimostra che $I$ è finitamente generato.
3. Dimostra che l'enunciato di Hilbert non vale per polinomi in un numero infinito di variabili.
:::

::: exercise exr:noeth-noether1921 {level=4 source=noether1921}
Noether costruì la sua teoria degli ideali sulla condizione della catena. La sua dimostrazione del @thm:noeth-lasker-noether passa per gli ideali irriducibili, come in questo capitolo.

1. Dimostra che ogni ideale primo è irriducibile.
2. Dimostra che gli ideali irriducibili di $\mathbb{Z}$ sono $(0)$ e gli $(p^k)$. Quindi in $\mathbb{Z}$ coincidono con gli ideali primari.
3. Dimostra che $(x, y)^2 = (x^2, y) \cap (x, y^2)$ in $F[x, y]$. Quindi un ideale primario non è necessariamente irriducibile.
:::

::: exercise exr:noeth-lasker1905 {level=4 source=lasker1905}
Lasker dimostrò la scomposizione del @thm:noeth-lasker-noether per anelli di polinomi, sedici anni prima della dimostrazione di Noether per ogni anello con condizione della catena.

1. Dimostra che $(x^2 y, x y^2) = (x) \cap (y) \cap (x^2, y^2)$ in $F[x, y]$ e che ogni ideale a destra è primario.
2. Dimostra che nessun ideale a destra può essere omesso.
3. Trova $V(x^2 y, x y^2)$ in $\mathbb{R}^2$. Quale ideale della scomposizione resta invisibile alla varietà?
:::

::: exercise exr:noeth-compute {level=2 compute=true}
Sia $I = (x^4, y^3, z^2, x^2 y^2, xyz, x^3 z, x^2 y^2 z)$ in $F[x, y, z]$.

1. Usa `MinimalGenerators` per trovare i generatori minimali di $I$. Quale generatore viene eliminato e perché?
2. Usa `StandardMonomials` per trovare la dimensione di $F[x, y, z]/I$. Disegna i monomi standard come cubi, un livello per ogni potenza di $z$.
3. Aggiungi il generatore $y z$. Quanti monomi standard restano?
:::

## Parliamone

- La condizione della catena è una condizione di finitezza che non dice nulla sulle dimensioni dell'anello. Discuti con un amico perché $\mathbb{C}[x, y]$, con infiniti elementi, la soddisfa, mentre $\mathbb{F}_2[x_1, x_2, \dots]$ no.
- La dimostrazione del teorema della base non spiega come trovare i generatori. Discuti quanto valga una dimostrazione di esistenza quando nessuno può calcolare gli oggetti.
- Il lemma di Dickson è un enunciato sulle successioni di vettori, senza anelli. Cerca altri risultati in matematica o informatica in cui un buon quasi-ordine garantisce che un processo si fermi.
- La scomposizione primaria è unica in $\mathbb{Z}$ e non unica in $F[x, y]$. Spiega a un amico quale parte di essa sopravvive e perché la varietà di $(x^2, xy)$ non riesce a distinguere l'ideale $(x^2, y)$.
