---
title: Modelli non standard
source: content/F2-logic/10-peano-arithmetic/04-pa-nonstandard.md
source_hash: "1523c263"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha costruito un modello di $\operatorname{Th}(\mathfrak{N})$ non isomorfo a $\mathfrak{N}$. Questa sezione determina l'ordine di ciascun modello numerabile di questo tipo, usando solo gli assiomi di $\mathsf{PA}$.

## Elementi standard e non standard

::: definition def:pa-standard-element (Elemento standard)
Sia $\mathfrak{M}$ un modello di $\mathsf{PA}$. Un elemento di $M$ è *standard* quando è il valore $\bar{n}^{\mathfrak{M}}$ di un numerale, e *non standard* altrimenti. L'insieme degli elementi standard è la *parte standard* di $\mathfrak{M}$. Il modello è *non standard* quando ha un elemento non standard.
:::

::: lean def:pa-standard-element
:::

::: proposition prop:pa-standard-initial (La parte standard è un segmento iniziale)
Sia $\mathfrak{M} \models \mathsf{PA}$.

1. L'applicazione $n \mapsto \bar{n}^{\mathfrak{M}}$ è iniettiva e conserva $0$, $S$, $+$, $\cdot$ e $<$.
2. Se $b < \bar{n}^{\mathfrak{M}}$, allora $b$ è standard. Ogni elemento non standard sta sopra ogni elemento standard.
3. $\mathfrak{M} \cong \mathfrak{N}$ se e solo se $\mathfrak{M}$ non è non standard.
:::

::: proof
Il punto 1 è la @prop:pa-numerals. Nel punto 2, $b$ è uno dei valori di $\bar{0}, \dots, \overline{n - 1}$, per il punto 3 della @prop:pa-numerals. Se $c$ è non standard e $n \in \mathbb{N}$, allora $c \neq \bar{n}^{\mathfrak{M}}$, e $c < \bar{n}^{\mathfrak{M}}$ renderebbe $c$ standard. Quindi $\bar{n}^{\mathfrak{M}} < c$ per il punto 2 della @prop:pa-order. Per il punto 3: se ogni elemento è standard, l'applicazione del punto 1 è suriettiva, quindi è un isomorfismo. Se $h \colon \mathfrak{N} \to \mathfrak{M}$ è un isomorfismo, allora $h(n) = \bar{n}^{\mathfrak{M}}$ per induzione su $n$, quindi ogni elemento è standard.
:::

Quindi un modello di $\mathsf{PA}$ inizia con una copia di $\mathbb{N}$, e i suoi elementi non standard, se esistono, stanno sopra questa copia. Esistono per la compattezza.

::: theorem thm:pa-nonstandard-exists (Esistono modelli non standard)
Sia $T$ un insieme di enunciati di $\mathcal{L}_A$ veri in $\mathfrak{N}$, per esempio $\mathsf{PA}$ o $\operatorname{Th}(\mathfrak{N})$. Allora $T$ ha un modello numerabile non standard.
:::

::: proof
È la dimostrazione della @prop:lsk-nonstandard-n con $T$ al posto di $\operatorname{Th}(\mathfrak{N})$. Aggiungiamo una costante $c$, e sia $T' = T \cup \{ \bar{n} < c : n \in \mathbb{N} \}$. Una parte finita di $T'$ menziona $\bar{n} < c$ solo per $n \leq m$, e $\mathfrak{N}$ con $c = m + 1$ ne è un modello. Per il @thm:lsk-compactness e il @cor:henk-countable-model, $T'$ ha un modello numerabile. In quel modello $c$ sta sopra ogni elemento standard, quindi è non standard.
:::

::: lean thm:pa-nonstandard-exists
:::

## Blocchi

Fissiamo un modello non standard $\mathfrak{M}$ di $\mathsf{PA}$. Un elemento non standard $c$ sta sopra $\bar{n}$, quindi per Q8 e la @prop:pa-add-commutative, si ha $c = d + \bar{n}$ per un elemento $d$, che è unico per cancellazione. Scriviamo $c - \bar{n}$ per $d$. Scriviamo $a \sim b$ quando $b = a + \bar{n}$ oppure $a = b + \bar{n}$ per un certo $n \in \mathbb{N}$: i due elementi distano una quantità finita. Le classi di $\sim$ sono i *blocchi* di $\mathfrak{M}$.

::: lemma lem:pa-blocks (Blocchi)
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$.

1. La relazione $\sim$ è una relazione di equivalenza, e la parte standard è una delle sue classi.
2. Sia $c$ non standard. L'applicazione $k \mapsto c + \bar{k}$ per $k \geq 0$ e $k \mapsto c - \overline{(-k)}$ per $k < 0$ è un isomorfismo di ordini da $(\mathbb{Z}, <)$ al blocco di $c$.
3. Se $a < b$ e $a \not\sim b$, allora $a' < b'$ per ogni $a' \sim a$ e ogni $b' \sim b$.
:::

::: proof
1. Vale $a = a + \bar{0}$, la definizione è simmetrica, e $(a + \bar{m}) + \bar{n} = a + \overline{m + n}$ per associatività e la @prop:pa-numerals. Gli elementi standard sono $0 + \bar{n}$.
2. L'applicazione conserva l'ordine per il punto 5 della @prop:pa-order. Ogni $b \sim c$ è $c + \bar{n}$ oppure $c - \bar{n}$, quindi l'applicazione è suriettiva. Nessun elemento sta strettamente tra $c + \bar{k}$ e $c + \overline{k + 1} = S(c + \bar{k})$, per il punto 3 della @prop:pa-order.
3. Prima di tutto vale $a + \bar{n} < b$ per ogni $n$. Altrimenti $a < b \leq a + \bar{n}$, quindi $b = a + S(z)$ con $S(z) \leq \bar{n}$. Allora $S(z)$ è standard per la @prop:pa-standard-initial, e $a \sim b$. Ora $a' \leq a + \bar{m}$ e $b' \geq b - \bar{n}$ per certi $m$ e $n$, dove $b$ è non standard perché sta sopra $a$ in un altro blocco. Se $b - \bar{n} \leq a + \bar{m}$, allora $b \leq a + \overline{m + n}$, che è escluso. Quindi $a' \leq a + \bar{m} < b - \bar{n} \leq b'$.
:::

Per il punto 3 i blocchi sono ordinati: un blocco sta sotto un altro quando tutti i suoi elementi stanno sotto. La parte standard è il blocco più basso. La @fig:pa-z-blocks mostra un elemento non standard e i blocchi intorno.

::: figure fig:pa-z-blocks {fig=f2-pa-z-blocks width=0.95}
Tre blocchi di un modello non standard. Il blocco di $c$ contiene $\dots, c - 1, c, c + 1, \dots$, una copia di $\mathbb{Z}$. Sotto di esso sta il blocco di $d$, dove $c = d + d$ oppure $c = d + d + 1$, e sopra il blocco di $c + c$. Tra due qualsiasi di questi blocchi ce ne sono infiniti altri.
:::

## Il tipo d'ordine

Dotiamo $\mathbb{Q} \times \mathbb{Z}$ dell'ordine in cui $(p, k) < (p', k')$ quando $p < p'$, oppure $p = p'$ e $k < k'$. Questa è una copia di $\mathbb{Z}$ per ogni numero razionale, con le copie nell'ordine di $\mathbb{Q}$. Sia $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$ l'ordine con $\mathbb{N}$ per primo e $\mathbb{Q} \times \mathbb{Z}$ sopra.

::: theorem thm:pa-order-type (Tipo d'ordine di un modello numerabile non standard)
Sia $\mathfrak{M}$ un modello numerabile non standard di $\mathsf{PA}$. Allora $(M, <^{\mathfrak{M}})$ è isomorfo a $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$.
:::

::: proof
Sia $B$ l'insieme dei blocchi diversi dalla parte standard, ordinato come sopra. È numerabile e non vuoto. Mostriamo che è un ordine denso senza estremi.

*Nessun blocco minimo.* Sia $c$ non standard. Per la @prop:pa-division vale $c = d + d$ oppure $c = d + d + \bar{1}$ per un certo $d$. Allora $d$ è non standard, poiché una somma di elementi standard è standard. Se $d \sim c$, allora $c = d + \bar{n}$ per un certo $n$, e per cancellazione $d = \bar{n}$ oppure $d + \bar{1} = \bar{n}$. In entrambi i casi $d$ risulta standard. Quindi il blocco di $d$ sta sotto il blocco di $c$.

*Nessun blocco massimo.* Se $c + c = c + \bar{n}$, allora $c = \bar{n}$ per cancellazione. Quindi $c + c \not\sim c$, e il blocco di $c + c$ sta sopra quello di $c$.

*Densità.* Sia $a < b$ in blocchi non standard diversi, e sia $b = a + e$. Allora $e$ è non standard, poiché $a \not\sim b$. Scriviamo $e = f + f$ oppure $e = f + f + \bar{1}$, e sia $d = a + f$. Come nel primo passo, $f$ è non standard. Ora $d = a + f$, e $b = d + f$ oppure $b = d + f + \bar{1}$. Quindi $d$ dista una quantità non standard da $a$ e una quantità non standard da $b$, e il suo blocco sta strettamente tra i blocchi di $a$ e di $b$.

Per il teorema di Cantor (@thm:dfn-cantor) esiste un isomorfismo $g \colon (\mathbb{Q}, <) \to B$. Scegliamo un elemento $c_p$ nel blocco $g(p)$ per ogni $p \in \mathbb{Q}$. Mandiamo $n \in \mathbb{N}$ in $\bar{n}^{\mathfrak{M}}$ e $(p, k)$ nell'elemento di $g(p)$ dato dal punto 2 del @lem:pa-blocks con $c = c_p$. Questa applicazione è una biiezione, poiché ogni elemento appartiene a esattamente un blocco. Conserva l'ordine all'interno di ogni blocco per il @lem:pa-blocks, e tra i blocchi per la scelta di $g$.
:::

La dimostrazione usa $\mathsf{PA}$ solo attraverso le leggi dell'addizione, l'ordine e la divisione per $\bar{2}$. Per i modelli più che numerabili i blocchi formano ancora un ordine denso senza estremi, che però può non essere più una copia di $\mathbb{Q}$.

::: check chk:pa-nonstandard
1. Sia $c$ non standard. Dimostra che $c - \bar{1}$ è non standard. Esiste un elemento non standard minimo?
2. Nella dimostrazione del @thm:pa-order-type, perché una somma di due elementi standard è standard?
3. Sia $c$ non standard. $c$ e $c \cdot c$ appartengono allo stesso blocco?
:::
