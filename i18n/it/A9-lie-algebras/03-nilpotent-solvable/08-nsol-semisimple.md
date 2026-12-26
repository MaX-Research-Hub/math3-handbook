---
title: Il radicale e le algebre semisemplici
source: content/A9-lie-algebras/03-nilpotent-solvable/08-nsol-semisimple.md
source_hash: "8776e984"
translator: agent
reviewed_by: ""
---

Il campo $k$ è un campo qualsiasi fino agli esempi, che sono su $\mathbb{C}$.

::: definition def:nsol-semisimple (Algebra di Lie semisemplice)
Un'algebra di Lie $L$ di dimensione finita è un'**algebra di Lie semisemplice** quando $L \ne 0$ e $\operatorname{Rad} L = 0$.
:::

::: lean def:nsol-semisimple
:::

::: example ex:nsol-semisimple-examples (Semisemplice o no)
1. Sia $L$ semplice, come nel Capitolo 1: $L$ non è abeliana e i suoi unici ideali sono $0$ e $L$. Allora $[L, L]$ è un ideale non nullo, quindi $[L, L] = L$ e $L^{(i)} = L$ per ogni $i$. Dunque $L$ non è risolubile e $\operatorname{Rad} L$ è $0$. Così ogni algebra di Lie semplice è semisemplice. In particolare $\mathfrak{sl}_2$ è semisemplice quando $k$ ha caratteristica diversa da $2$.
2. Un'algebra risolubile $L \ne 0$, come $\mathfrak{b}_n$ o $\mathfrak{n}_n$, ha $\operatorname{Rad} L = L$, quindi non è semisemplice.
3. Le matrici scalari $kI$ formano un ideale abeliano di $\mathfrak{gl}_n$, quindi $\mathfrak{gl}_n$ non è semisemplice.
:::

::: pitfall
L'ipotesi sulla caratteristica nel punto 1 è importante. Se $k$ ha caratteristica $2$, allora $[h, e] = 2e = 0$ e $[h, f] = -2f = 0$ in $\mathfrak{sl}_2$, e $[e, f] = h$. Quindi $h$ è centrale e $\mathfrak{sl}_2$ è l'algebra di Heisenberg. È nilpotente e $\operatorname{Rad} \mathfrak{sl}_2 = \mathfrak{sl}_2$.
:::

::: proposition prop:nsol-quotient-semisimple (Il quoziente per il radicale) {lean="none: Mathlib has the radical but does not state that the quotient by it is semisimple"}
Sia $L$ un'algebra di Lie di dimensione finita non risolubile. Allora $L/\operatorname{Rad} L$ è semisemplice.
:::

::: proof
Scriviamo $R = \operatorname{Rad} L$. Poiché $L$ non è risolubile, $R \ne L$, quindi $L/R \ne 0$. Sia $\bar{J}$ un ideale risolubile di $L/R$. Per la corrispondenza degli ideali del Capitolo 1, $\bar{J} = J/R$ per un ideale $J$ di $L$ che contiene $R$. Sia $R$ sia $J/R$ sono risolubili, quindi $J$ è risolubile per il punto 3 della @prop:nsol-solvable-closed. Dunque $J \subseteq R$ e $\bar{J} = 0$.
:::

::: proposition prop:nsol-no-abelian (Nessun ideale abeliano)
Sia $L \ne 0$ un'algebra di Lie di dimensione finita. Allora $L$ è semisemplice se e solo se $L$ non ha ideali abeliani non nulli.
:::

::: proof
Un ideale abeliano è risolubile, quindi è contenuto in $\operatorname{Rad} L$. Dunque se $L$ è semisemplice, ogni ideale abeliano è $0$. Viceversa, supponiamo che $R = \operatorname{Rad} L \ne 0$. Poiché $R$ è risolubile, qualche termine della serie derivata $R^{(m)}$ non è $0$ mentre $R^{(m+1)} = 0$. Ciascun $R^{(i)}$ è un ideale di $L$, per induzione su $i$, poiché $[I, J]$ è un ideale di $L$ quando $I$ e $J$ sono ideali (@sec:nsol-solvable). Quindi $R^{(m)}$ è un ideale non nullo di $L$, e $[R^{(m)}, R^{(m)}] = R^{(m+1)} = 0$ mostra che è abeliano.
:::

::: lean prop:nsol-no-abelian
:::

L'@exr:nsol-no-abelian sostituisce gli ideali abeliani con quelli nilpotenti.

::: example ex:nsol-radical-gl2 (Il radicale dell'algebra lineare generale)
Sia $k = \mathbb{C}$. Definiamo $\pi \colon \mathfrak{gl}_2 \to \mathfrak{sl}_2$ ponendo

$$
\pi(x) = x - \frac{\operatorname{tr} x}{2} I.
$$

È lineare e suriettiva, con nucleo $\mathbb{C}I$. Rispetta le parentesi di Lie, poiché $I$ è centrale: $[\pi(x), \pi(y)] = [x, y]$, e $[x, y]$ ha traccia $0$, quindi $\pi([x, y]) = [x, y]$. Dunque $\mathfrak{gl}_2/\mathbb{C}I \cong \mathfrak{sl}_2$. Ora $\pi(\operatorname{Rad} \mathfrak{gl}_2)$ è un ideale risolubile di $\mathfrak{sl}_2$, per la @prop:nsol-solvable-closed, quindi è $0$. Così $\operatorname{Rad} \mathfrak{gl}_2 \subseteq \mathbb{C}I$. La retta $\mathbb{C}I$ è un ideale abeliano, quindi $\operatorname{Rad} \mathfrak{gl}_2 = \mathbb{C}I$ (@fig:nsol-radical). Qui $\mathfrak{gl}_2 = \mathfrak{sl}_2 \oplus \mathbb{C}I$ come spazi vettoriali, e $\mathfrak{sl}_2$ è una sottoalgebra che va su tutto il quoziente.
:::

::: figure fig:nsol-radical {fig=a9-nsol-radical width=0.9}
L'algebra $\mathfrak{gl}_2$ come una scatola di dimensione $4$, suddivisa nel radicale $\mathbb{C}I$ di dimensione $1$ e nella sottoalgebra $\mathfrak{sl}_2$ di dimensione $3$. La freccia $\pi$ manda $\mathfrak{gl}_2$ su $\mathfrak{sl}_2$ e invia $\mathbb{C}I$ in $0$.
:::

La scomposizione di $\mathfrak{gl}_2$ è un caso di un teorema generale di Levi. Sia $L$ un'algebra di Lie di dimensione finita su un campo di caratteristica $0$. Allora il teorema di Levi afferma che $L$ ha una sottoalgebra $S$ con $L = S \oplus \operatorname{Rad} L$ come spazi vettoriali. Tale $S$ va su tutto $L/\operatorname{Rad} L$ con nucleo $S \cap \operatorname{Rad} L = 0$, quindi $S$ è isomorfa a $L/\operatorname{Rad} L$. Per la @prop:nsol-quotient-semisimple, $S$ è $0$ o semisemplice. Enunciamo il teorema senza dimostrazione. Una dimostrazione si trova in [@jacobson1962]. Il Capitolo 5 tornerà su di esso con il teorema di Weyl sulla completa riducibilità.

La sottoalgebra $S$ può non commutare con $\operatorname{Rad} L$, come mostra l'esempio seguente. Quindi $L$ può non essere la somma diretta di $S$ e $\operatorname{Rad} L$ come algebre di Lie.

::: example ex:nsol-levi-affine (Una scomposizione di Levi che non è un prodotto)
In $\mathfrak{gl}_3$ su $\mathbb{C}$, sia $L$ l'insieme delle matrici con un blocco $a \in \mathfrak{sl}_2$ in alto a sinistra. Gli elementi nella colonna $3$ sopra la diagonale sono liberi, e tutti gli altri sono $0$. Sia $V$ il sottospazio generato da $E_{13}$ ed $E_{23}$, e sia $S$ la copia di $\mathfrak{sl}_2$ nel blocco. Per $a \in S$, la parentesi $[a, E_{i3}]$ è la colonna $a e_i$ posta nella colonna $3$, e $[E_{13}, E_{23}] = 0$. Quindi $V$ è un ideale abeliano e $L/V \cong \mathfrak{sl}_2$. Come nell'@ex:nsol-radical-gl2, $\operatorname{Rad} L = V$, e $L = S \oplus V$. Ma $[E_{11} - E_{22}, E_{13}] = E_{13}$, quindi $S$ agisce su $V$ come sul modulo naturale $\mathbb{C}^2$, e $[S, V] = V$.
:::

::: check chk:nsol-semisimple
1. L'algebra $L_\mu$ della @prop:nsol-dim-three è semisemplice? Determinane il radicale.
2. Sia $L = \mathfrak{sl}_2 \oplus \mathbb{C}z$ con $z$ centrale. Trova $\operatorname{Rad} L$.
3. Dimostra che un'algebra $L$ semisemplice ha $Z(L) = 0$.
:::
