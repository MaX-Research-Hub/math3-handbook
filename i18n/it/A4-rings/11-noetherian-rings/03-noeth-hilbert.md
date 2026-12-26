---
title: Il teorema della base di Hilbert
source: content/A4-rings/11-noetherian-rings/03-noeth-hilbert.md
source_hash: "674a8e98"
translator: agent
reviewed_by: ""
---

## Gli ideali dei coefficienti direttori

Sia $R$ un anello e $I$ un ideale di $R[x]$. Un polinomio non nullo $f = a_d x^d + \dots + a_0$ con $a_d \neq 0$ ha grado $d$ e *coefficiente direttore* $a_d$. Per ogni $d \geq 0$ sia
$$ L_d(I) = \{ 0 \} \cup \{ \text{coefficienti direttori dei polinomi di } I \text{ di grado } d \} . $$

::: lemma lem:noeth-leading (Gli ideali dei coefficienti direttori)
Ogni $L_d(I)$ è un ideale di $R$, e $L_0(I) \subseteq L_1(I) \subseteq L_2(I) \subseteq \cdots$.
:::

::: proof
Siano $a, b \in L_d(I)$ e $r \in R$. Se $a$ e $b$ non sono $0$, scegliamo $f, g \in I$ di grado $d$ con coefficienti direttori $a$ e $b$. Il polinomio $f - g$ appartiene a $I$ e il suo coefficiente di $x^d$ è $a - b$. Se $a - b \neq 0$, allora $f - g$ ha grado $d$ e coefficiente direttore $a - b$, quindi $a - b \in L_d(I)$. Se $a - b = 0$, allora $a - b \in L_d(I)$ comunque. I casi con $a = 0$ oppure $b = 0$ sono gli stessi, con $0$ al posto di $f$ o $g$. Allo stesso modo $rf \in I$ ha coefficiente $ra$ di $x^d$, quindi $ra \in L_d(I)$. Quindi $L_d(I)$ è un ideale. Se $f \in I$ ha grado $d$ e coefficiente direttore $a$, allora $xf \in I$ ha grado $d + 1$ e lo stesso coefficiente direttore. Quindi $L_d(I) \subseteq L_{d+1}(I)$.
:::

::: lean lem:noeth-leading
:::

::: example ex:noeth-leading (Coefficienti direttori negli interi)
Sia $I = (4, 2x + 2, x^2 + 3)$ in $\mathbb{Z}[x]$. Troviamo i primi ideali $L_d(I)$. L'omomorfismo $\mathbb{Z}[x] \to \mathbb{Z}/4$ con $x \mapsto 1$ annulla i tre generatori, quindi annulla $I$. Una costante $c$ in $I$ soddisfa quindi $c \equiv 0$ modulo $4$, e $L_0(I) = (4)$. Il polinomio $2x + 2$ dà $2 \in L_1(I)$. Se $x + c$ fosse in $I$, la sua immagine $x + c$ in $\mathbb{F}_2[x]$ apparterrebbe all'immagine di $I$, che è l'ideale $(x^2 + 1) = ((x + 1)^2)$ di $\mathbb{F}_2[x]$. Un polinomio di grado $1$ non è un multiplo di $(x + 1)^2$. Quindi $L_1(I) = (2)$. Infine, $x^2 + 3$ dà $1 \in L_2(I)$, e $L_d(I) = (1)$ per $d \geq 2$. La catena è
$$ (4) \subsetneq (2) \subsetneq (1) = (1) = \cdots , $$
come mostra la @fig:noeth-leading.
:::

::: figure fig:noeth-leading {fig=a4-noeth-leading width=0.85}
Gli ideali $L_d(I)$ dei coefficienti direttori per $I = (4, 2x + 2, x^2 + 3)$ in $\mathbb{Z}[x]$. La riga $d$ contrassegna gli interi da $-8$ a $8$ che appartengono a $L_d(I)$, e alla sua destra c'è un polinomio di $I$ di grado $d$ con il più piccolo coefficiente direttore positivo. La catena cresce da $(4)$ a $(2)$ e poi a $(1)$, e poi resta a $(1)$.
:::

## Il teorema

Il teorema seguente è il **teorema della base di Hilbert**. Afferma che la condizione della catena si trasmette da $R$ a $R[x]$.

::: theorem thm:noeth-hilbert-basis (Teorema della base di Hilbert)
Se $R$ è un anello noetheriano, allora $R[x]$ è un anello noetheriano.
:::

::: proof
Sia $I$ un ideale di $R[x]$. Mostriamo che $I$ è finitamente generato. Per il @lem:noeth-leading gli ideali $L_d = L_d(I)$ formano una catena ascendente in $R$. Si arresta, poiché $R$ è noetheriano: esiste un $N$ tale che $L_d = L_N$ per ogni $d \geq N$. Ciascuno degli ideali $L_0, \dots, L_N$ è finitamente generato. Per ogni $d \leq N$ scegliamo dei polinomi $f_{d,1}, \dots, f_{d,k_d}$ in $I$ di grado $d$ i cui coefficienti direttori generano $L_d$. Sia $J$ l'ideale generato da tutti gli $f_{d,j}$, un numero finito di polinomi. Allora $J \subseteq I$.

Mostriamo che ogni $f \in I$ appartiene a $J$, per induzione sul grado di $f$. Se $f = 0$, allora $f \in J$. Sia $f \neq 0$ di grado $e$ e con coefficiente direttore $a$, e supponiamo che ogni polinomio di $I$ di grado minore di $e$ appartenga a $J$. Poniamo $d = \min(e, N)$. Allora $a \in L_e = L_d$, quindi $a = r_1 c_1 + \dots + r_k c_k$ con $r_j \in R$, dove $c_j$ è il coefficiente direttore di $f_{d,j}$ e $k = k_d$. Il polinomio
$$ g = f - x^{e - d} (r_1 f_{d,1} + \dots + r_k f_{d,k}) $$
appartiene a $I$. Il polinomio sottratto ha grado al più $e$, e il suo coefficiente di $x^e$ è $r_1 c_1 + \dots + r_k c_k = a$. Quindi il termine $a x^e$ si annulla, e $g$ è $0$ oppure ha grado minore di $e$. Per l'ipotesi induttiva $g \in J$. Quindi $f = g + x^{e - d}(\dots)$ appartiene a $J$. Perciò $I = J$ è finitamente generato.
:::

::: lean thm:noeth-hilbert-basis
:::

Nell'@ex:noeth-leading possiamo prendere $N = 2$, e la dimostrazione restituisce i generatori $4$, $2x + 2$ e $x^2 + 3$. La dimostrazione dice qualcosa di più dell'enunciato. Se ogni ideale di $R$ ha al più $s$ generatori, ciò non limita il numero di generatori di un ideale di $R[x]$: se ne ottengono $k_0 + \dots + k_N$, e $N$ dipende da $I$.

La dimostrazione non è una costruzione. Non indica come trovare $N$ né i polinomi $f_{d,j}$ a partire da una data descrizione infinita di $I$. Su un campo, le basi di Gröbner e l'algoritmo di Buchberger la rendono costruttiva. Lo scaffale sul calcolo le tratta, e la @sec:noeth-dickson compie il primo passo.

## Polinomi in più variabili

::: corollary cor:noeth-polynomials (Gli anelli di polinomi sono noetheriani)
Se $R$ è noetheriano, allora anche $R[x_1, \dots, x_n]$ lo è. In particolare $F[x_1, \dots, x_n]$ per un campo $F$ e $\mathbb{Z}[x_1, \dots, x_n]$ sono noetheriani, e lo è ogni quoziente di questi anelli.
:::

::: proof
L'anello $R[x_1, \dots, x_n]$ è $R[x_1, \dots, x_{n-1}][x_n]$, un anello di polinomi in una variabile su un anello di polinomi in $n - 1$ variabili. Usiamo il @thm:noeth-hilbert-basis e l'induzione su $n$. I campi e $\mathbb{Z}$ sono noetheriani per la @prop:noeth-pid, e i quozienti sono noetheriani per la @prop:noeth-quotient.
:::

::: lean cor:noeth-polynomials
:::

Sono di questo tipo anche gli anelli che si ottengono da un anello noetheriano $R$ aggiungendo un numero finito di elementi. Sia $S$ un anello con un omomorfismo $R \to S$, e siano $s_1, \dots, s_n \in S$ tali che ogni elemento di $S$ sia un polinomio in $s_1, \dots, s_n$ con coefficienti nell'immagine di $R$. Diciamo allora che $S$ è un'*algebra finitamente generata* su $R$. L'omomorfismo $R[x_1, \dots, x_n] \to S$ che manda $x_i$ in $s_i$ è suriettivo, quindi $S$ è un quoziente di $R[x_1, \dots, x_n]$, e $S$ è noetheriano.

::: example ex:noeth-algebras (Algebre finitamente generate)
1. $\mathbb{Z}[i] \cong \mathbb{Z}[x]/(x^2 + 1)$ e $\mathbb{Z}[\sqrt{-5}] \cong \mathbb{Z}[x]/(x^2 + 5)$ sono noetheriani.
2. $\mathbb{Z}[\tfrac12]$ è generato su $\mathbb{Z}$ da $\tfrac12$, e $\mathbb{Z}[\tfrac12] \cong \mathbb{Z}[x]/(2x - 1)$. È noetheriano, benché non sia finitamente generato come $\mathbb{Z}$-modulo.
3. L'anello $\mathbb{C}[x, y]/(y^2 - x^3)$ delle funzioni polinomiali sulla curva $y^2 = x^3$ è noetheriano.
4. $\mathbb{Q}$ non è un'algebra finitamente generata su $\mathbb{Z}$: un numero finito di frazioni ha un numero finito di primi ai denominatori, e i polinomi in queste frazioni non hanno altri primi al denominatore. Ma $\mathbb{Q}$ è un campo, quindi è noetheriano. Il corollario fornisce una condizione sufficiente, non necessaria.
:::

Hilbert dimostrò il teorema nel 1890, per le forme, cioè i polinomi omogenei in più variabili [@hilbert1890]. Il suo obiettivo era la teoria degli invarianti, come raccontano le note in fondo al capitolo.

::: check chk:noeth-hilbert
1. Per $I = (2x, x^2)$ in $\mathbb{Z}[x]$, trova $L_0(I)$, $L_1(I)$ e $L_2(I)$.
2. Perché $\mathbb{Z}[x, y]/(x^2 - y^3, xy - 1)$ è un anello noetheriano?
3. Nella dimostrazione del @thm:noeth-hilbert-basis, perché servono i generatori di $L_d$ per ogni $d \leq N$, e non solo per $d = N$?
:::
