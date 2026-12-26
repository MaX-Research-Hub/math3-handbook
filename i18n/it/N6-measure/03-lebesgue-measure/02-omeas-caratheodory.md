---
title: Il criterio di Carathéodory
source: content/N6-measure/03-lebesgue-measure/02-omeas-caratheodory.md
source_hash: "8af80633"
translator: agent
reviewed_by: ""
---

Teniamo la misura esterna solo sugli insiemi che tagliano in modo netto ogni altro insieme. La @fig:omeas-split mostra il criterio. Un insieme $A$ taglia un insieme di prova $E$ in un pezzo dentro $A$ e un pezzo fuori da $A$. Supera il criterio se per ogni $E$ la somma delle misure esterne dei due pezzi è la misura di $E$.

::: figure fig:omeas-split {fig=n6-omeas-split width=0.95}
Il criterio di Carathéodory. A sinistra: un'ellisse $E$ di area $1.44\pi$ è tagliata da un disco $A$ (tratteggiato) nella parte scura $E \cap A$ e nella parte chiara $E \setminus A$, e la somma delle due aree è l'area di $E$. A destra: sulla retta, $E = [0.3, 1.6]$ è tagliato dalla semiretta $A = [1, \infty)$ in parti di lunghezze $0.7$ e $0.6$, la cui somma è $1.3$.
:::

Il riquadro destro è un conto che possiamo già fare con il @thm:omeas-interval: $1.3 = 0.7 + 0.6$. Superare il criterio per ogni $E$ è molto di più, e la @sec:omeas-lebesgue dimostra che le semirette lo fanno.

## Insiemi misurabili

::: definition def:omeas-caratheodory (Insieme misurabile secondo Carathéodory)
Sia $\mu^*$ una misura esterna su $X$. Un insieme $A \subseteq X$ è **misurabile secondo Carathéodory**, o $\mu^*$-misurabile, se
$$ \mu^*(E) = \mu^*(E \cap A) + \mu^*(E \setminus A) \quad \text{per ogni } E \subseteq X. $$ {#eq:omeas-caratheodory}
Scriviamo $\mathcal{M}_{\mu^*}$ per la famiglia degli insiemi $\mu^*$-misurabili.
:::

Due osservazioni rendono il criterio più facile da usare. La prima è che $E = (E \cap A) \cup (E \setminus A)$, quindi la subadditività dà sempre $\mu^*(E) \le \mu^*(E \cap A) + \mu^*(E \setminus A)$. Solo la disuguaglianza $\ge$ richiede una dimostrazione. La seconda è che se $\mu^*(E) = \infty$ questa disuguaglianza vale subito. Quindi $A$ è misurabile esattamente quando
$$ \mu^*(E \cap A) + \mu^*(E \setminus A) \le \mu^*(E) \quad \text{per ogni } E \text{ con } \mu^*(E) < \infty. $$ {#eq:omeas-caratheodory-half}

Basta un insieme di prova sfavorevole perché un insieme non superi il criterio. Riprendiamo le misure esterne dell'@ex:omeas-outer-examples.

::: example ex:omeas-caratheodory-examples
1. Per la misura esterna di conteggio ogni insieme supera il criterio: il numero di punti di $E$ è il numero di punti in $E \cap A$ più il numero di punti in $E \setminus A$.
2. Sia $\mu^*(E) = 1$ per ogni $E$ non vuoto su un insieme $X$ con almeno due punti. Prendi $A$ con $\varnothing \ne A \ne X$ e l'insieme di prova $E = X$. Allora $\mu^*(X \cap A) + \mu^*(X \setminus A) = 1 + 1 > 1 = \mu^*(X)$, quindi $A$ non supera il criterio. Solo $\varnothing$ e $X$ sono misurabili.
3. Sia $\mu^*(E) = 0$ per $E \subseteq \mathbb{R}$ numerabile e $1$ altrimenti. Un insieme numerabile $A$ supera il criterio: $\mu^*(E \cap A) = 0$, e $E \setminus A$ è numerabile esattamente quando $E$ lo è, quindi $\mu^*(E \setminus A) = \mu^*(E)$. Allo stesso modo un insieme con complementare numerabile supera il criterio. Un insieme $A$ tale che sia $A$ sia $\mathbb{R} \setminus A$ sono non numerabili non supera il criterio con l'insieme di prova $E = \mathbb{R}$. Quindi gli insiemi misurabili sono i numerabili e i loro complementari, una σ-algebra che abbiamo incontrato nel Capitolo 2.
:::

Gli insiemi di misura esterna $0$ superano sempre il criterio.

::: proposition prop:omeas-null-measurable
Se $\mu^*(N) = 0$, allora $N$ è $\mu^*$-misurabile, e lo è ogni suo sottoinsieme.
:::

::: proof
Per un insieme di prova $E$, per la monotonia $\mu^*(E \cap N) \le \mu^*(N) = 0$ e $\mu^*(E \setminus N) \le \mu^*(E)$. Quindi vale l'@eq:omeas-caratheodory-half. Un sottoinsieme di $N$ ha anch'esso misura esterna $0$.
:::

## Il teorema di Carathéodory

In ogni esempio dell'@ex:omeas-caratheodory-examples gli insiemi misurabili formavano una σ-algebra e $\mu^*$ vi era numerabilmente additiva. Questo vale sempre.

::: theorem thm:omeas-caratheodory (Carathéodory)
Sia $\mu^*$ una misura esterna su $X$. Allora $\mathcal{M}_{\mu^*}$ è una σ-algebra e la restrizione $\mu$ di $\mu^*$ a $\mathcal{M}_{\mu^*}$ è una misura. La misura $\mu$ è completa: ogni sottoinsieme di un insieme di misura $0$ appartiene a $\mathcal{M}_{\mu^*}$.
:::

Prima della dimostrazione, un caso semplice mostra il passo principale. Sulla retta prendi $A = [0, 1]$, $B = [0.5, 2]$ e l'insieme di prova $E = [-1, 3]$. Seziona prima $E$ con $A$ e poi taglia la parte fuori da $A$ con $B$. Si ottengono tre parti, $[0, 1]$, $(1, 2]$ e $[-1, 0) \cup (2, 3]$, di lunghezze $1$, $1$ e $2$. Le prime due insieme danno $E \cap (A \cup B) = [0, 2]$, e l'ultima è $E \setminus (A \cup B)$. Se $A$ e $B$ tagliano in modo netto, lo fa anche $A \cup B$. La dimostrazione fa questo con le misure esterne al posto delle lunghezze.

::: proof
Procediamo in quattro passi.

*Passo 1: complementari.* L'@eq:omeas-caratheodory non cambia se si sostituisce $A$ con $X \setminus A$, poiché $E \cap (X \setminus A) = E \setminus A$ e $E \setminus (X \setminus A) = E \cap A$. Inoltre $\varnothing$ supera il criterio. Quindi $\mathcal{M}_{\mu^*}$ contiene $\varnothing$ ed è chiuso per complementari.

*Passo 2: unioni finite.* Siano $A, B \in \mathcal{M}_{\mu^*}$ e sia $E \subseteq X$. Applica il criterio per $A$ con l'insieme di prova $E$, e poi il criterio per $B$ con l'insieme di prova $E \setminus A$:
$$ \mu^*(E) = \mu^*(E \cap A) + \mu^*(E \setminus A) = \mu^*(E \cap A) + \mu^*((E \setminus A) \cap B) + \mu^*(E \setminus (A \cup B)). $$
Gli insiemi $E \cap A$ e $(E \setminus A) \cap B$ formano insieme $E \cap (A \cup B)$, quindi per la subadditività la somma delle loro misure esterne è almeno $\mu^*(E \cap (A \cup B))$. Dunque $\mu^*(E) \ge \mu^*(E \cap (A \cup B)) + \mu^*(E \setminus (A \cup B))$, e $A \cup B$ supera il criterio. Con il passo 1, anche $A \cap B = X \setminus ((X \setminus A) \cup (X \setminus B))$ e $A \setminus B = A \cap (X \setminus B)$ lo superano. Quindi $\mathcal{M}_{\mu^*}$ è un'algebra.

*Passo 3: unioni numerabili disgiunte.* Siano $A_1, A_2, \dots \in \mathcal{M}_{\mu^*}$ a due a due disgiunti, $B_n = A_1 \cup \dots \cup A_n$ e $B = \bigcup_j A_j$. Affermiamo che per ogni $E$ e ogni $n$,
$$ \mu^*(E \cap B_n) = \sum_{j=1}^{n} \mu^*(E \cap A_j). $$ {#eq:omeas-finite-additive}
Per $n = 1$ è chiaro. Se vale per $n - 1$, applichiamo il criterio per $A_n$ con l'insieme di prova $E \cap B_n$. Poiché gli $A_j$ sono disgiunti, $(E \cap B_n) \cap A_n = E \cap A_n$ e $(E \cap B_n) \setminus A_n = E \cap B_{n-1}$, quindi $\mu^*(E \cap B_n) = \mu^*(E \cap A_n) + \mu^*(E \cap B_{n-1})$, e l'affermazione segue per induzione.

Per il passo 2, $B_n \in \mathcal{M}_{\mu^*}$. Poiché $E \setminus B_n \supseteq E \setminus B$, per la monotonia e per l'@eq:omeas-finite-additive si ha
$$ \mu^*(E) = \mu^*(E \cap B_n) + \mu^*(E \setminus B_n) \ge \sum_{j=1}^{n} \mu^*(E \cap A_j) + \mu^*(E \setminus B). $$
Questo vale per ogni $n$, quindi si può fare $n \to \infty$:
$$ \mu^*(E) \ge \sum_{j=1}^{\infty} \mu^*(E \cap A_j) + \mu^*(E \setminus B) \ge \mu^*(E \cap B) + \mu^*(E \setminus B), $$ {#eq:omeas-countable-step}
dove l'ultimo passo è la subadditività, poiché $E \cap B = \bigcup_j (E \cap A_j)$. Quindi $B \in \mathcal{M}_{\mu^*}$.

Un'unione numerabile di insiemi $C_1, C_2, \dots$ di un'algebra è l'unione disgiunta degli insiemi $A_j = C_j \setminus (C_1 \cup \dots \cup C_{j-1})$, che appartengono all'algebra per il passo 2. Quindi $\mathcal{M}_{\mu^*}$ è chiuso per unioni numerabili ed è una σ-algebra.

*Passo 4: la misura.* Nell'@eq:omeas-countable-step prendi $E = B$. I due membri sono uguali, quindi ogni disuguaglianza intermedia è un'uguaglianza:
$$ \mu^*(B) = \sum_{j=1}^{\infty} \mu^*(A_j). $$
Quindi $\mu$ è numerabilmente additiva su $\mathcal{M}_{\mu^*}$, e $\mu(\varnothing) = 0$. È una misura. La completezza è la @prop:omeas-null-measurable.
:::

La dimostrazione usa solo le tre proprietà di una misura esterna. Quindi lo stesso teorema dà la misura di Lebesgue (@sec:omeas-lebesgue), l'estensione delle premisure (@sec:omeas-extension) e le misure di Hausdorff del Capitolo 13.

## Che cosa significa il criterio

La definizione originale di Lebesgue era più vicina alla figura. Chiamava misurabile un insieme $A \subseteq [a, b]$ se la sua misura esterna coincide con la sua misura interna $(b - a) - m^*([a, b] \setminus A)$, cioè se
$$ m^*(A) + m^*([a, b] \setminus A) = b - a. $$ {#eq:omeas-lebesgue-original}
Questo è il criterio di Carathéodory per il singolo insieme di prova $E = [a, b]$, e per insiemi limitati le due definizioni coincidono (@exr:omeas-lebesgue-original). Il criterio con ogni $E$ non richiede intervalli né misura interna, quindi ha senso per ogni misura esterna su ogni insieme.

::: remark rem:omeas-vitali-fails
Un insieme di Vitali $V$ non è misurabile secondo Lebesgue. Se lo fosse, le sue traslazioni $V + q$ della @sec:omeas-outer sarebbero misurabili per la @sec:omeas-lebesgue, e il @thm:omeas-caratheodory renderebbe $m^*$ numerabilmente additiva su di esse, il che è impossibile.
:::

::: check chk:omeas-caratheodory
1. Sia $\mu^*$ la misura esterna di conteggio su $X$ moltiplicata per $\infty$: $\mu^*(\varnothing) = 0$ e $\mu^*(E) = \infty$ altrimenti. Quali insiemi sono misurabili?
2. Dimostra dalla definizione che se $A$ è $\mu^*$-misurabile e $\mu^*(A \triangle B) = 0$, allora $B$ è $\mu^*$-misurabile.
3. Nel passo 3, dove la dimostrazione usa che gli $A_j$ sono disgiunti?
:::
