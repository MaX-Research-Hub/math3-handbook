---
title: Usi della compattezza
source: content/F2-logic/08-compactness-lowenheim-skolem/02-lsk-uses.md
source_hash: "aa8d100f"
translator: agent
reviewed_by: ""
---

Questa sezione applica quattro volte lo schema della @sec:lsk-compactness. I primi due risultati riguardano la grandezza dell'universo. Il terzo trasporta gli enunciati dai campi di caratteristica $0$ ai campi di caratteristica prima grande. Il quarto costruisce un modello degli enunciati veri dell'aritmetica che non è i numeri naturali.

## Modelli finiti e infiniti

::: proposition prop:lsk-large-finite-models (Modelli finiti grandi danno un modello infinito)
Sia $T$ un insieme di enunciati tale che per ogni $n$ esiste un modello finito di $T$ con almeno $n$ elementi. Allora $T$ ha un modello infinito.
:::

::: proof
Sia $T' = T \cup \{\lambda_n : n \geq 1\}$, con gli enunciati $\lambda_n$ della @prop:fol-at-least-n. Un sottoinsieme finito $T_0$ di $T'$ contiene $\lambda_n$ solo per $n$ fino a un certo limite $m$. Per ipotesi, $T$ ha un modello finito con almeno $m$ elementi, e per la @prop:fol-at-least-n tale modello soddisfa $\lambda_n$ per ogni $n \leq m$. Quindi è un modello di $T_0$. Per il @thm:lsk-compactness, $T'$ ha un modello $\mathfrak{A}$. È un modello di $T$ e soddisfa ogni $\lambda_n$, quindi il suo universo è infinito per il punto 3 della @prop:fol-at-least-n. La @fig:lsk-finite-models mostra il caso dell'@ex:lsk-infinite.
:::

::: lean prop:lsk-large-finite-models
:::

::: figure fig:lsk-finite-models {fig=f2-lsk-finite-models width=0.95}
I modelli della teoria dell'@ex:lsk-infinite. I suoi modelli finiti hanno $2$, $4$, $6$, $\dots$ elementi, a coppie. Un sottoinsieme finito di $T \cup \{\lambda_n : n \geq 1\}$ contiene solo un numero finito di $\lambda_n$, e uno dei modelli finiti li soddisfa tutti. A destra c'è il modello infinito che la @prop:lsk-large-finite-models fornisce, con infinite coppie.
:::

La @fig:lsk-finite-models mostra la dimostrazione per la teoria dell'@ex:lsk-infinite. Una conseguenza è che «finito» non si può esprimere in logica del primo ordine, né con un enunciato solo né con più enunciati.

::: proposition prop:lsk-finite-not-axiomatizable (La finitezza non è esprimibile in logica del primo ordine)
Sia $\mathcal{L}$ un linguaggio. Non esiste un insieme $T$ di enunciati di $\mathcal{L}$ i cui modelli siano esattamente le $\mathcal{L}$-strutture con universo finito. Non esiste nemmeno un solo enunciato i cui modelli siano esattamente le strutture con universo infinito.
:::

::: proof
Supponiamo che i modelli di $T$ siano le strutture finite. Per ogni $n$, una struttura con $n$ elementi e qualsiasi interpretazione dei simboli di $\mathcal{L}$ è un modello di $T$. Per la @prop:lsk-large-finite-models, $T$ ha un modello infinito, e questo contraddice l'ipotesi. Supponiamo ora che i modelli di un enunciato $\sigma$ siano le strutture infinite. Allora i modelli di $\{\neg \sigma\}$ sono le strutture finite, il che è escluso dalla prima parte.
:::

::: lean prop:lsk-finite-not-axiomatizable
:::

Quindi l'insieme $\{\lambda_n : n \geq 1\}$ dice «infinito», ma nessuna parte finita lo dice. Una teoria senza modelli finiti può comunque dire qualcosa su ciascuna dimensione finita. Questo è il contenuto della @prop:lsk-large-finite-models: i modelli finiti di una teoria o si fermano a una certa dimensione, oppure la teoria ha anche un modello infinito.

## Campi di caratteristica 0 e di caratteristica p

Sia $\mathcal{L}_{\mathrm{ring}} = \{0, 1, +, -, \cdot\}$ con simboli di costante $0$ e $1$, un simbolo di funzione unario $-$ e simboli di funzione binari $+$ e $\cdot$. Gli assiomi dei campi sono enunciati di questo linguaggio. Sia $F$ l'insieme degli enunciati seguenti, con $x + y$ per $+(x, y)$ e così via:
$$ \forall x \, \forall y \, \forall z \, ((x + y) + z = x + (y + z)), \quad \forall x \, \forall y \, (x + y = y + x), \quad \forall x \, (x + 0 = x), \quad \forall x \, (x + (-x) = 0), $$
$$ \forall x \, \forall y \, \forall z \, ((x \cdot y) \cdot z = x \cdot (y \cdot z)), \quad \forall x \, \forall y \, (x \cdot y = y \cdot x), \quad \forall x \, (x \cdot 1 = x), $$
$$ \forall x \, \forall y \, \forall z \, (x \cdot (y + z) = x \cdot y + x \cdot z), \quad \neg (0 = 1), \quad \forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1)) . $$
Un modello di $F$ è un campo, e ogni campo, con il suo $0$, $1$, l'opposto, la somma e il prodotto, è un modello di $F$. Per $n \geq 1$ sia $\chi_n$ l'enunciato $1 + 1 + \cdots + 1 = 0$ con $n$ termini $1$. Un campo ha *caratteristica* $p$, per un primo $p$, quando soddisfa $\chi_p$, e *caratteristica* $0$ quando soddisfa $\neg \chi_n$ per ogni $n \geq 1$. In un campo, il più piccolo $n$ con $\chi_n$, se esiste, è un numero primo. Se $n = ab$ con $a, b < n$, allora il prodotto di $a \cdot 1$ e $b \cdot 1$ è $n \cdot 1 = 0$, ma un campo non ha due elementi non nulli con prodotto $0$. Quindi ogni campo ha caratteristica $0$ o una caratteristica prima. Il campo $\mathbb{Q}$ ha caratteristica $0$, e gli interi modulo un primo $p$ formano un campo $\mathbb{F}_p$ di caratteristica $p$.

::: proposition prop:lsk-char-p (Dalla caratteristica 0 alla caratteristica grande)
Sia $\sigma$ un enunciato di $\mathcal{L}_{\mathrm{ring}}$ vero in ogni campo di caratteristica $0$. Allora esiste un numero $N$ tale che $\sigma$ è vero in ogni campo di caratteristica $p$, per ogni primo $p > N$.
:::

::: proof
I campi di caratteristica $0$ sono i modelli di $F \cup \{\neg \chi_n : n \geq 1\}$. Quindi $F \cup \{\neg \chi_n : n \geq 1\} \models \sigma$. Per il @cor:lsk-compactness-consequence esiste un sottoinsieme finito con la stessa conseguenza, contenuto in $F \cup \{\neg \chi_n : n \leq N\}$ per un certo $N$. Sia $K$ un campo di caratteristica $p > N$. Allora $K$ soddisfa $\neg \chi_n$ per ogni $n \leq N$, poiché il più piccolo $n$ con $\chi_n$ in $K$ è $p$. Quindi $K$ è un modello di $F \cup \{\neg \chi_n : n \leq N\}$, e $K \models \sigma$.
:::

::: lean prop:lsk-char-p
:::

Il viceversa non vale. L'enunciato
$$ \exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0) $$
è vero in ogni campo di caratteristica prima $p$. Infatti $\mathbb{F}_p$ è contenuto in un campo così, e in $\mathbb{F}_p$ i $(p + 1)/2$ quadrati $x^2$ e i $(p + 1)/2$ valori $-1 - y^2$ non possono essere tutti distinti, per $p$ dispari. Per $p = 2$ prendi $x = 1$ e $y = 0$. Ma l'enunciato è falso in $\mathbb{Q}$, dove $x^2 + y^2 + 1 > 0$. L'@exr:lsk-compute fornisce altri dati di questo tipo.

## Un modello non standard dell'aritmetica

Sia $\mathcal{L}_A = \{0, S, +, \cdot, <\}$ con un simbolo di costante $0$, un simbolo di funzione unario $S$, due simboli di funzione binari e un simbolo di relazione binario. Sia $\mathfrak{N}$ la $\mathcal{L}_A$-struttura con universo $\mathbb{N}$, il numero $0$, l'applicazione $n \mapsto n + 1$, somma, prodotto e l'ordine usuale. Per ogni $n \in \mathbb{N}$ il *numerale* $\bar{n}$ è il termine chiuso $S(S(\cdots S(0) \cdots))$ con $n$ simboli $S$, e il suo valore in $\mathfrak{N}$ è $n$. Per una struttura $\mathfrak{A}$, la *teoria* di $\mathfrak{A}$ è l'insieme $\operatorname{Th}(\mathfrak{A})$ di tutti gli enunciati veri in $\mathfrak{A}$. Quindi $\operatorname{Th}(\mathfrak{N})$ è l'insieme degli enunciati veri dell'aritmetica.

::: definition def:lsk-nonstandard-model (Modello non standard)
Un **modello non standard** dell'aritmetica è un modello di $\operatorname{Th}(\mathfrak{N})$ che non è isomorfo a $\mathfrak{N}$.
:::

::: proposition prop:lsk-nonstandard-n (Esistono modelli non standard)
Esiste un modello $\mathfrak{M}$ di $\operatorname{Th}(\mathfrak{N})$ con un elemento $c$ tale che $\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} c$ per ogni $n \in \mathbb{N}$. Ogni $\mathfrak{M}$ così è un modello non standard, e si può sceglierne uno numerabile.
:::

::: proof
Aggiungi un nuovo simbolo di costante $c$ a $\mathcal{L}_A$, e sia $T = \operatorname{Th}(\mathfrak{N}) \cup \{\bar{n} < c : n \in \mathbb{N}\}$. Un sottoinsieme finito di $T$ contiene $\bar{n} < c$ solo per $n$ fino a un certo $m$. La struttura $\mathfrak{N}$ con $c$ interpretato come $m + 1$ è un modello del sottoinsieme. Per il @thm:lsk-compactness, $T$ ha un modello, e poiché il linguaggio è numerabile, ha un modello numerabile per il @cor:henk-countable-model. Dimentichiamo l'interpretazione di $c$, chiamiamo il risultato $\mathfrak{M}$ e scriviamo $c$ per l'elemento $c^{\mathfrak{M}}$.

Supponiamo che $h$ sia un isomorfismo da $\mathfrak{N}$ a $\mathfrak{M}$. Per induzione su $n$, $h(n) = \bar{n}^{\mathfrak{M}}$: $h(0) = 0^{\mathfrak{M}}$, e $h(n + 1) = S^{\mathfrak{M}}(h(n))$. Quindi ogni elemento di $\mathfrak{M}$ è il valore di un numerale. Ma $c$ non lo è: se $c = \bar{n}^{\mathfrak{M}}$, allora $\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} \bar{n}^{\mathfrak{M}}$, mentre $\neg (\bar{n} < \bar{n})$ è vero in $\mathfrak{N}$ e quindi in $\mathfrak{M}$.
:::

Il modello $\mathfrak{M}$ soddisfa ogni enunciato vero dell'aritmetica. Per esempio, $\forall x \, (x = 0 \vee \exists y \, (x = S(y)))$ è vero in $\mathfrak{N}$, quindi $c$ ha un predecessore in $\mathfrak{M}$, e quel predecessore è di nuovo sopra tutti i numerali. Vale anche l'enunciato che dice «$<$ è un ordine lineare con elemento minimo $0$, e $S(x)$ è l'elemento che segue $x$». Il Capitolo 10 studia l'ordine di questi modelli. Nemmeno l'insieme di tutti gli enunciati veri individua $\mathbb{N}$.

::: check chk:lsk-uses
1. La teoria degli ordini lineari ha modelli di ogni dimensione finita. Che cosa dà la @prop:lsk-large-finite-models? Conoscevi già un modello così?
2. Sia $\sigma$ l'enunciato $\forall x \, (x + x = 0 \to x = 0)$. È vero in ogni campo di caratteristica $0$? Per quali primi $p$ è vero in $\mathbb{F}_p$? Confronta con la @prop:lsk-char-p.
3. Nel modello $\mathfrak{M}$ della @prop:lsk-nonstandard-n, l'elemento $c + c$ sta sopra tutti i numerali? Esiste un elemento $d$ con $d + d = c$ oppure $d + d = S(c)$? Usa un enunciato vero in $\mathfrak{N}$.
:::
