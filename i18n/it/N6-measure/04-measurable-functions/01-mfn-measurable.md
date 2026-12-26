---
title: Applicazioni misurabili
source: content/N6-measure/04-measurable-functions/01-mfn-measurable.md
source_hash: "9a10935c"
translator: agent
reviewed_by: ""
---

Per misurare i gradini della scala nella @fig:mfn-opening dobbiamo misurare gli insiemi in cui $f$ è compresa tra due quote. Questa sezione fa proprio questo, e mostra che pochi insiemi di questo tipo bastano.

## Un caso svolto

Sia $f$ la funzione su $[0, 3)$ che prende il valore $1$ su $[0, 1)$, il valore $3$ su $[1, 2)$ e il valore $2$ su $[2, 3)$. Per un insieme $B$ di valori, la [[preimage|controimmagine]] $f^{-1}(B) = \{x : f(x) \in B\}$ è l'unione dei pezzi il cui valore appartiene a $B$. Così $f^{-1}([2, 5]) = [1, 3)$, $f^{-1}(\{1\}) = [0, 1)$ e $f^{-1}((3.5, 4)) = \emptyset$. Ogni controimmagine è una delle $8$ unioni dei tre pezzi, e ognuna è un insieme di Borel.

Gli insiemi $\{f > t\} = f^{-1}((t, \infty))$ sono di meno:
$$ \{f > t\} = \begin{cases} [0, 3) & t < 1, \\ [1, 3) & 1 \le t < 2, \\ [1, 2) & 2 \le t < 3, \\ \emptyset & t \ge 3. \end{cases} $$
Non danno direttamente tutte le unioni di pezzi, ma le altre si ottengono con operazioni tra insiemi. Per esempio $f^{-1}(\{1\}) = \{f > 0\} \setminus \{f > 1\}$, e $f^{-1}(\{2\}) = [2, 3) = \{f > 1\} \setminus \{f > 2\}$. Mostriamo ora che questo funziona sempre.

## Applicazioni misurabili

::: definition def:mfn-measurable (Applicazione misurabile)
Siano $(X, \mathcal{A})$ e $(Y, \mathcal{B})$ spazi misurabili. Un'applicazione $f : X \to Y$ è un'**applicazione misurabile** se $f^{-1}(B) \in \mathcal{A}$ per ogni $B \in \mathcal{B}$. Quando $Y = \mathbb{R}$ con gli insiemi di Borel, chiamiamo $f$ una funzione misurabile. Quando $X$ è uno spazio topologico con i suoi insiemi di Borel $\mathcal{B}(X)$ e $Y = \mathbb{R}$, diciamo che $f$ è **misurabile secondo Borel**.
:::

Quindi la misurabilità dipende dalle due σ-algebre. Se la σ-algebra su $X$ è l'insieme delle parti, ogni applicazione è misurabile. Se è $\{\emptyset, X\}$, solo le funzioni reali costanti sono misurabili. L'[[indicator-function|indicatrice]] $\mathbf{1}_E$ di un insieme $E \subseteq X$ è misurabile esattamente quando $E \in \mathcal{A}$: le sue controimmagini sono $\emptyset$, $E$, $E^c$ e $X$.

Il fatto che usiamo di continuo è che le controimmagini rispettano le operazioni di una σ-algebra:
$$ f^{-1}(Y \setminus B) = X \setminus f^{-1}(B), \qquad f^{-1}\Big(\bigcup_n B_n\Big) = \bigcup_n f^{-1}(B_n) . $$
Quindi per ogni applicazione $f : X \to Y$ la famiglia $\{B \subseteq Y : f^{-1}(B) \in \mathcal{A}\}$ è una σ-algebra su $Y$. Ne segue il criterio che usiamo più spesso.

::: proposition prop:mfn-test-sets (I generatori bastano)
Sia $f : X \to Y$ un'applicazione tra spazi misurabili, e sia $\mathcal{B} = \sigma(\mathcal{C})$ per una famiglia $\mathcal{C}$ di sottoinsiemi di $Y$. Allora $f$ è misurabile esattamente quando $f^{-1}(C) \in \mathcal{A}$ per ogni $C \in \mathcal{C}$. In particolare una funzione $f : X \to \mathbb{R}$ è misurabile esattamente quando $\{f > t\} \in \mathcal{A}$ per ogni $t$ razionale, e lo stesso vale con $\{f \ge t\}$, $\{f < t\}$ o $\{f \le t\}$ al posto di $\{f > t\}$.
:::

::: proof
La famiglia $\mathcal{D} = \{B : f^{-1}(B) \in \mathcal{A}\}$ è una σ-algebra su $Y$. Se contiene $\mathcal{C}$, allora contiene $\sigma(\mathcal{C}) = \mathcal{B}$ per la @def:salg-generated. Per le funzioni reali, le semirette $(-\infty, t]$ con $t$ razionale generano $\mathcal{B}(\mathbb{R})$ per la @prop:salg-borel-generators. I loro complementari $(t, \infty)$ generano la stessa σ-algebra. Quindi gli insiemi $\{f > t\}$ bastano, e così pure gli insiemi $\{f \le t\}$. Per le altre due forme, osserva che $\{f \ge t\} = \bigcap_{k} \{f > t - 1/k\}$ e $\{f < t\} = \{f \ge t\}^c$, e viceversa $\{f > t\} = \bigcup_k \{f \ge t + 1/k\}$.
:::

La @fig:mfn-preimage mostra il criterio per una funzione di due variabili. L'insieme $\{f > t\}$ è la parte del piano sopra la quale il grafico è più alto di $t$. Per una funzione continua $f$ è la regione aperta all'interno di una curva di livello.

::: figure fig:mfn-preimage {fig=n6-mfn-preimage width=0.95}
A sinistra: il grafico di $f(x, y) = e^{-(x^2 + 2y^2)} + 0.6 e^{-((x - 1.8)^2 + y^2)/0.3}$ lungo la retta $y = 0$, tagliato all'altezza $t = 0.5$. A destra: l'insieme $\{f > 0.5\}$ nel piano, l'interno della curva di livello $f = 0.5$, che qui è formato da due pezzi.
:::

## Funzioni continue e monotone

::: proposition prop:mfn-continuous-borel (Le applicazioni continue sono misurabili secondo Borel)
Siano $X$ e $Y$ spazi topologici con le loro σ-algebre di Borel. Ogni applicazione continua $f : X \to Y$ è misurabile. Ogni funzione monotona $f : \mathbb{R} \to \mathbb{R}$ è misurabile secondo Borel.
:::

::: proof
Per un insieme aperto $U \subseteq Y$, la controimmagine $f^{-1}(U)$ è aperta in $X$, quindi è un insieme di Borel. Gli insiemi aperti generano $\mathcal{B}(Y)$, quindi si applica la @prop:mfn-test-sets. Se $f$ è crescente e $f(x) > t$, allora $f(y) > t$ per ogni $y \ge x$. Quindi $\{f > t\}$ è vuoto, è tutto $\mathbb{R}$, oppure è una semiretta $(a, \infty)$ o $[a, \infty)$. Ciascuno di questi è un insieme di Borel. Per $f$ decrescente si usa $-f$, i cui insiemi $\{-f > t\} = \{f < -t\}$ si trattano con lo stesso criterio.
:::

Quindi le [[continuous-function|funzioni continue]] di N1 sono misurabili secondo Borel. Una funzione crescente può avere salti in infiniti punti ed essere comunque misurabile secondo Borel.

Le applicazioni misurabili si compongono come le applicazioni continue.

::: proposition prop:mfn-composition (Composizioni)
Siano $f : X \to Y$ e $g : Y \to Z$ applicazioni misurabili tra spazi misurabili. Allora $g \circ f : X \to Z$ è misurabile. In particolare, se $f : X \to \mathbb{R}$ è misurabile e $g : \mathbb{R} \to \mathbb{R}$ è misurabile secondo Borel, allora $g \circ f$ è misurabile.
:::

::: proof
Per un insieme misurabile $C \subseteq Z$, l'insieme $g^{-1}(C)$ è misurabile in $Y$, e $(g \circ f)^{-1}(C) = f^{-1}(g^{-1}(C))$ è misurabile in $X$.
:::

Quindi $|f|$, $f^2$, $e^f$ e $\arctan f$ sono misurabili quando $f$ lo è.

Le applicazioni in $\mathbb{R}^n$ si riducono alle loro coordinate. Un'applicazione $F = (f_1, \dots, f_n) : X \to \mathbb{R}^n$ è misurabile rispetto a $\mathcal{B}(\mathbb{R}^n)$ esattamente quando ogni $f_i$ è misurabile. Un'implicazione vale perché ogni coordinata è $f_i = \pi_i \circ F$ con la proiezione continua $\pi_i$. Per l'altra, i rettangoli $(a_1, b_1] \times \dots \times (a_n, b_n]$ generano $\mathcal{B}(\mathbb{R}^n)$ per la @prop:salg-dyadic, e $F^{-1}$ di un rettangolo di questo tipo è $\bigcap_i \{a_i < f_i \le b_i\}$.

::: check chk:mfn-measurable
1. Sia $X = \{1, 2, 3, 4\}$ con la σ-algebra $\{\emptyset, \{1, 2\}, \{3, 4\}, X\}$. Quali delle funzioni $f = \mathbf{1}_{\{1\}}$, $g = 5 \cdot \mathbf{1}_{\{3, 4\}}$ e $h(x) = x$ sono misurabili?
2. Trova gli insiemi $\{f > t\}$ per $f(x) = x^2$ su $\mathbb{R}$, e verifica che ciascuno sia un insieme di Borel.
3. Sia $E \subseteq \mathbb{R}$ un insieme che non è di Borel. La funzione $\mathbf{1}_E$ è misurabile secondo Borel? E $\mathbf{1}_E - \mathbf{1}_E$?
:::
