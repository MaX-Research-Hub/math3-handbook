---
title: Variabili e codifiche
source: content/C5-data-analysis/01-data-as-matrices/02-dmx-variables.md
source_hash: "c200623f"
translator: agent
reviewed_by: ""
---

Una colonna del file dei pinguini può contenere tre tipi di valori. Una [variabile numerica]{.idx} ha valori che possiamo sommare e sottrarre, come la lunghezza della pinna in millimetri. Una [variabile ordinale]{.idx} ha valori in un ordine, ma gli intervalli tra loro non hanno una grandezza fissa. La qualità di un vino rosso è un voto da 0 a 10 assegnato dai degustatori, e nel file compaiono solo i voti da 3 a 8. Una [variabile categorica]{.idx} ha valori senza ordine, come la specie o l'isola di un pinguino. S13 ha chiamato questi valori [[categorical-data|dati categorici]].

Una matrice contiene numeri, quindi una colonna categorica deve diventare numerica prima di entrare in $X$. Scrivere le isole Biscoe, Dream e Torgersen come 1, 2 e 3 è una scelta sbagliata. Afferma che Dream si trova tra le altre due e che il passo da Biscoe a Dream è uguale al passo da Dream a Torgersen. Una distanza o un modello lineare usa poi questo ordine falso.

## Codifica one-hot

::: definition def:dmx-one-hot (Codifica one-hot)
Supponi che una variabile categorica assuma valori in un insieme di $k$ livelli $\{1, \ldots, k\}$, e sia $c_i$ il suo valore per l'elemento $i$. La **codifica one-hot** della variabile è la matrice $E \in \{0, 1\}^{n \times k}$ con $e_{ij} = 1$ se $c_i = j$ e $e_{ij} = 0$ altrimenti.
:::

::: lean def:dmx-one-hot
:::

Ogni riga di $E$ ha esattamente un elemento uguale a 1, quindi $E \mathbf{1} = \mathbf{1}$. Le somme delle colonne contano gli elementi per ogni livello. Per i 342 pinguini e l'isola, le somme delle colonne sono 167 per Biscoe, 124 per Dream e 51 per Torgersen. Tutte le distanze tra due righe di $E$ in livelli diversi sono $\sqrt 2$, quindi la codifica non avvicina nessun livello a un altro.

Le colonne di $E$ sono le [[indicator-variable|variabili indicatrici]] dei livelli. P2 le ha usate come regressori e ha messo in guardia dall'uso di un insieme completo accanto a un'intercetta (@pit:ols-dummy-trap).

::: proposition prop:dmx-one-hot-rank (Il rango di una codifica one-hot)
Sia $E \in \{0, 1\}^{n \times k}$ una codifica one-hot in cui ciascuno dei $k$ livelli compare almeno una volta. Allora $E$ ha rango $k$, e la matrice $[\mathbf{1} \ E]$ con $k + 1$ colonne ha anch'essa rango $k$. Se cancelliamo una qualsiasi colonna di $E$, la matrice rimanente $[\mathbf{1} \ E']$ ha rango $k$, quindi le sue $k$ colonne sono indipendenti.
:::

::: proof
Per ogni livello $j$ scegli un elemento $i_j$ con $c_{i_j} = j$. Le righe $i_1, \ldots, i_k$ di $E$ formano la matrice identità $k \times k$, quindi $E$ ha $k$ righe indipendenti e [[rank-of-matrix|rango]] $k$. La colonna $\mathbf{1}$ è uguale a $E \mathbf{1}$, una somma di colonne di $E$. Quindi $[\mathbf{1} \ E]$ ha lo stesso spazio delle colonne di $E$, e il suo rango è $k$. Le sue $k + 1$ colonne sono dipendenti, con il vettore non nullo $(1, -1, \ldots, -1)$ nel suo nucleo.

Cancella la colonna $j$ di $E$ e chiama il resto $E'$. La colonna $e_j$ è uguale a $\mathbf{1} - E' \mathbf{1}$, quindi lo spazio delle colonne di $[\mathbf{1} \ E']$ contiene tutte le colonne di $E$. È contenuto nello spazio delle colonne di $E$, quindi i due sono uguali e il rango è $k$. La matrice ha $k$ colonne, quindi sono indipendenti.
:::

::: lean prop:dmx-one-hot-rank
:::

Una [[design-matrix|matrice del disegno]] per un modello lineare con intercetta e una variabile categorica usa $k - 1$ indicatrici. Il livello la cui colonna si elimina è il livello di riferimento, e il coefficiente di un altro livello è la differenza tra la sua risposta media e quella del riferimento. I valori adattati non dipendono dal livello che si elimina, perché lo spazio delle colonne è lo stesso. L'@exr:dmx-one-hot-rank chiede il rango quando ci sono due variabili categoriche.

Alcuni metodi richiedono la matrice completa $E$. Una distanza tra elementi non ha un'intercetta, quindi usa tutte le $k$ colonne. Se eliminiamo una colonna, gli elementi nel livello di riferimento si trovano a distanza 1 da tutti gli altri, e gli elementi in altri due livelli si trovano a distanza $\sqrt 2$ l'uno dall'altro. Il livello eliminato appare quindi più vicino a ogni altro livello.

## L'anno e l'isola di un pinguino

L'anno di un pinguino è un numero, 2007, 2008 o 2009. Come colonna numerica in un modello lineare dà un coefficiente, la variazione della risposta per ogni anno. Come colonna categorica dà due indicatrici e consente tre medie qualsiasi. Le masse corporee medie dei tre anni sono 4124.5, 4266.7 e 4210.3 g. Queste tre medie non giacciono su una retta. Un anno numerico impone una tendenza lineare attraverso di esse, e un anno categorico le adatta esattamente.

La scelta dipende dalla domanda. Tre anni di lavoro sul campo non dicono che un pinguino del 2010 sarebbe più pesante, e i dati non possono distinguere una tendenza da tre stagioni separate. Quindi trattiamo l'anno come categorico. L'isola non ha alcun ordine, quindi deve essere categorica. Le masse medie nelle tre isole sono 4716.0 g a Biscoe, 3712.9 g a Dream e 3706.4 g a Torgersen. Tutti i pinguini Gentoo vivono a Biscoe, quindi gli effetti dell'isola e della specie sono confusi. Dei 167 uccelli a Biscoe, 123 sono Gentoo e 44 Adelie.

Una variabile ordinale può andare in entrambe le direzioni. I voti del vino da 3 a 8 compaiono 10, 53, 681, 638, 199 e 18 volte. Come numero, il voto entra in una regressione con una sola pendenza. Come categoria dà cinque indicatrici, e i voti rari 3 e 8 ricevono coefficienti basati su pochi vini. Il Capitolo 4 prevede il voto come numero.

::: check chk:dmx-variables
1. Scrivi la codifica one-hot dei livelli a, b, a, c, b.
2. Un modello ha un'intercetta, l'isola come tre indicatrici e la lunghezza della pinna. Perché le equazioni normali hanno più di una soluzione?
3. Il mese di una misurazione è numerico, ordinale o categorico? Dai un motivo per ogni scelta.
:::
