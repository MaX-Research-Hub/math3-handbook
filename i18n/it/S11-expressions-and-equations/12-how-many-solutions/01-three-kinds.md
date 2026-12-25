---
title: Tre tipi di equazione
source: content/S11-expressions-and-equations/12-how-many-solutions/01-three-kinds.md
source_hash: "1367a441"
translator: agent
reviewed_by: ""
---

Prendi le tre equazioni delle carte: $2x + 3 = 5$, $2x + 3 = 2x + 5$ e $2(x + 3) = 2x + 6$. Costruisci una [[table-of-values|tabella dei valori]] per ogni membro, come nella @fig:how-tables. Una colonna in cui le due righe coincidono dà una soluzione.

::: figure fig:how-tables {fig=s11-how-tables width=0.8}
Tabelle dei valori per i due membri di ogni equazione, da $x = -1$ a $3$. Le colonne evidenziate sono quelle in cui i due membri coincidono. (a) Una colonna coincide. (b) Nessuna colonna coincide. (c) Ogni colonna coincide.
:::

Nella tabella (a) le due righe coincidono solo per $x = 1$. Nella tabella (b) la riga in basso è sempre $2$ in più di quella in alto. Nella tabella (c) le due righe sono identiche. Una tabella prova solo pochi numeri, quindi suggerisce la risposta ma non la dimostra. In questa sezione dimostriamo ogni caso per ogni numero.

## Una soluzione e nessuna soluzione

L'equazione $2x + 3 = 5$ è una [[linear-equation|equazione di primo grado]] del tipo solito. Togli $3$ da entrambi i membri e dividi entrambi i membri per $2$:

$$
\begin{aligned} 2x + 3 &= 5 && \text{l'equazione} \\ 2x &= 2 && \text{Passo 1: togli } 3 \text{ da entrambi i membri} \\ x &= 1 && \text{Passo 2: dividi entrambi i membri per } 2 \end{aligned}
$$

Ogni passo conserva l'[[solution-set|insieme delle soluzioni]], quindi l'insieme delle soluzioni è $\{1\}$.

Ora prova le stesse mosse su $2x + 3 = 2x + 5$. Togli $2x$ da entrambi i membri. L'incognita scompare e resta l'equazione $3 = 5$. Questa frase è falsa e non contiene lettere, quindi è falsa per ogni numero. La mossa ha conservato l'insieme delle soluzioni, quindi anche l'equazione iniziale è falsa per ogni numero.

::: example ex:how-never (Nessuna soluzione, un passo alla volta)
Dimostra che $3(x + 1) = 3x + 1$ non ha soluzioni.

$$
\begin{aligned} 3(x + 1) &= 3x + 1 && \text{l'equazione} \\ 3x + 3 &= 3x + 1 && \text{Passo 1: sviluppa il primo membro} \\ 3 &= 1 && \text{Passo 2: togli } 3x \text{ da entrambi i membri} \end{aligned}
$$

Passo 3: leggi il risultato. La frase $3 = 1$ è falsa per ogni numero. Le equazioni nella catena sono [[equivalent-equations|equazioni equivalenti]], quindi l'equazione iniziale ha insieme delle soluzioni $\{\ \}$.
:::

Un grafico mostra la stessa cosa. Disegna il grafico di ogni membro, come nel Capitolo 7. Una soluzione è la $x$ di un punto in cui i due grafici si incontrano. La @fig:how-lines disegna i grafici per le tre equazioni delle carte.

::: figure fig:how-lines {fig=s11-how-lines width=0.95}
I grafici dei due membri. (a) Le rette $y = 2x + 3$ e $y = 5$ si incontrano in un punto, $(1, 5)$. (b) Le rette $y = 2x + 3$ e $y = 2x + 5$ hanno la stessa pendenza, quindi non si incontrano mai. (c) I due membri danno una sola retta.
:::

Quando l'incognita ha lo stesso coefficiente in entrambi i membri, le due rette hanno la stessa pendenza. Allora non si incontrano mai, oppure sono la stessa retta.

## Ogni numero

Ora prendi $2(x + 3) = 2x + 6$. Sviluppa il primo membro e ottieni $2x + 6 = 2x + 6$. I due membri sono la stessa espressione. Quindi per ogni numero $x$ i due membri hanno lo stesso valore, e ogni numero risolve l'equazione. La @fig:how-area mostra il perché con un'area: un rettangolo di lato $2$ e lato $x + 3$ si divide nelle parti $2x$ e $6$.

::: figure fig:how-area {fig=s11-how-area width=0.45}
Un rettangolo di altezza $2$ e larghezza $x + 3$. La sua area è $2(x + 3)$, che è anche $2x + 6$, la somma delle due parti. Questo vale per ogni larghezza $x$.
:::

::: definition def:how-identity (Identità)
Un'equazione è un'**identità** se ogni numero è una soluzione. Un'equazione è un'identità esattamente quando i suoi due membri sono [[equivalent-expressions|espressioni equivalenti]].
:::

::: lean def:how-identity
:::

Quindi $2(x + 3) = 2x + 6$ è un'identità, e lo è anche $x + x = 2x$ del Capitolo 5. L'insieme delle soluzioni di un'identità è l'insieme di tutti i numeri. Per dimostrare che un'equazione è un'identità, trasforma un membro, passo dopo passo, nell'altro membro usando le proprietà del Capitolo 3. Ogni passo dà un'espressione equivalente.

::: example ex:how-identity-proof (Un'identità, un passo alla volta)
Dimostra che $3(x - 2) + x = 4x - 6$ è un'identità.

$$
\begin{aligned} 3(x - 2) + x &= 3x - 6 + x && \text{Passo 1: sviluppa le parentesi} \\ &= 4x - 6 && \text{Passo 2: riduci i termini simili} \end{aligned}
$$

Passo 3: confronta. Il primo membro è equivalente a $4x - 6$, che è il secondo membro. Quindi ogni numero risolve l'equazione. Per sicurezza prova un numero: per $x = 5$ il primo membro è $3 \cdot 3 + 5 = 14$ e il secondo membro è $20 - 6 = 14$.
:::

Se togli gli stessi termini da entrambe le parti, un'identità diventa $0 = 0$. Per esempio, togli $2x + 6$ da entrambi i membri di $2x + 6 = 2x + 6$. La frase $0 = 0$ è vera per ogni numero, quindi l'insieme delle soluzioni è l'insieme di tutti i numeri.

::: example ex:how-not-identity (Un caso diverso: vera per due numeri, non per tutti)
L'equazione $x^2 = 3x - 2$ è un'identità? Prova $x = 1$: $1 = 1$. Prova $x = 2$: $4 = 4$. Le due prove riescono, ma prova $x = 0$: il primo membro è $0$ e il secondo membro è $-2$. Un numero per cui i membri sono diversi è un controesempio. Quindi l'equazione non è un'identità. Il suo insieme delle soluzioni è $\{1, 2\}$, e non è un'equazione di primo grado.
:::

## I tre tipi a confronto

Ecco i tre tipi di equazione di primo grado:

- una soluzione: le mosse conducono a un'equazione come $x = 1$;
- nessuna soluzione: le mosse conducono a una frase falsa come $3 = 5$, e l'insieme delle soluzioni è $\{\ \}$;
- ogni numero: le mosse conducono a una frase vera come $0 = 0$, e l'equazione è un'identità.

::: pitfall pit:how-zero-equals-zero (0 = 0 non significa x = 0)
Quando le mosse conducono a $0 = 0$, alcuni studenti scrivono «$x = 0$». Ma la frase $0 = 0$ non dice nulla su $x$. È vera per ogni numero. Scrivi «ogni numero è una soluzione». Per $2(x + 3) = 2x + 6$, anche il numero $x = 4$ è una soluzione: $14 = 14$.
:::

::: pitfall pit:how-false-sentence (Una frase falsa alla fine è una risposta)
Quando le mosse conducono a $3 = 5$, non hai sbagliato, se ogni passo è corretto. Il risultato ti dice che l'equazione non ha soluzioni. Controlla i passi una volta, poi scrivi l'insieme delle soluzioni $\{\ \}$. Non scrivere $x = 0$: il numero $0$ non è una soluzione di $2x + 3 = 2x + 5$, perché $3 \ne 5$.
:::

::: pitfall pit:how-table-not-proof (Una tabella non è una dimostrazione)
Nell'equazione $x^2 = 3x - 2$ i due membri coincidono per $x = 1$ e per $x = 2$, ma non è un'identità. Una tabella può mostrare che un'equazione non è un'identità: basta una colonna che non coincide. Per dimostrare che è un'identità, serve un motivo valido per ogni numero, come una catena di espressioni equivalenti.
:::

::: check chk:how-three-kinds
1. Di' a quale tipo appartiene ogni equazione: $4x - 1 = 7$, $4x - 1 = 4x + 7$, $4(x - 1) = 4x - 4$.
2. Dimostra che $5(x + 2) - 3x = 2x + 10$ è un'identità.
3. Uno studente risolve un'equazione e ottiene $0 = 0$, poi scrive $x = 0$. Che cosa c'è di sbagliato?
4. Cambia un numero in $6x + 2 = 6x + 9$ in modo che diventi un'identità.
:::
