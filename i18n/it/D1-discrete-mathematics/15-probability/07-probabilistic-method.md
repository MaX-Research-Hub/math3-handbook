---
title: Il metodo probabilistico
source: content/D1-discrete-mathematics/15-probability/07-probabilistic-method.md
source_hash: "08941700"
translator: agent
reviewed_by: ""
---

La probabilità può dimostrare che un oggetto esiste senza costruirlo. Scegli un oggetto a caso. Se possiede la proprietà desiderata con probabilità positiva, allora qualche oggetto possiede quella proprietà. Questo è il **metodo probabilistico**, che P. Erdős ha trasformato in uno strumento centrale della combinatoria. La sua forma più semplice richiede solo la linearità del valore atteso.

## Due principi

::: proposition prop:dp-first-moment (Due principi del metodo)
Sia $X$ una variabile aleatoria su uno spazio finito.

1. Esiste un esito $\omega$ tale che $X(\omega) \ge \mathbb{E}[X]$, ed esiste un esito tale che $X(\omega) \le \mathbb{E}[X]$.
2. Se $X$ assume valori in $\{0, 1, 2, \dots\}$ e $\mathbb{E}[X] < 1$, allora $\mathbb{P}(X = 0) > 0$, quindi esiste un esito tale che $X(\omega) = 0$.
:::

::: proof
Parte 1: se $X(\omega) < \mathbb{E}[X]$ per ogni esito, allora $\mathbb{E}[X] = \sum_\omega p(\omega) X(\omega) < \sum_\omega p(\omega) \, \mathbb{E}[X] = \mathbb{E}[X]$, il che è impossibile. L'altra metà è analoga con le disuguaglianze invertite. Parte 2: per la @prop:dp-markov con $a = 1$, $\mathbb{P}(X \ge 1) \le \mathbb{E}[X] < 1$, e $X \ge 1$ ovunque $X \ne 0$.
:::

::: lean prop:dp-first-moment
:::

La Parte 1 afferma che una variabile aleatoria non può stare sempre sotto la propria media. La Parte 2 afferma che se il numero atteso di eventi avversi è minore di 1, allora con probabilità positiva nessuno di essi si verifica.

## Un taglio grande

::: definition def:dp-cut (Taglio)
Sia $G$ un grafo con insieme dei vertici $V$. Per un sottoinsieme $S \subseteq V$, il **taglio** $(S, V \setminus S)$ è l'insieme degli archi con un estremo in $S$ e l'altro in $V \setminus S$. La sua dimensione è il numero di questi archi.
:::

::: lean def:dp-cut
:::

Quanto è grande, almeno, il taglio più grande di un grafo? Un grafo bipartito ha un taglio che contiene tutti i suoi archi. Il grafo completo $K_3$ non ha un taglio con più di 2 dei suoi 3 archi. Un insieme casuale $S$ dà una stima generale.

::: proposition prop:large-cut (Ogni grafo ha un taglio grande)
Ogni grafo con $m$ archi ha un taglio con almeno $m/2$ archi.
:::

::: proof
Metti ogni vertice in $S$ con probabilità $1/2$, in modo indipendente: lo spazio è lo spazio uniforme su tutti i sottoinsiemi $S \subseteq V$. Sia $X$ la dimensione del taglio $(S, V \setminus S)$. Per un arco $uv$, sia $A_{uv}$ l'evento che $u$ e $v$ stiano su lati diversi. Delle quattro scelte equiprobabili dei lati di $u$ e $v$, due li separano, quindi $\mathbb{P}(A_{uv}) = 1/2$. Ora $X$ conta gli eventi $A_{uv}$ che si verificano, quindi $\mathbb{E}[X] = m/2$ per l'@eq:dp-count-mean. Per la parte 1 della @prop:dp-first-moment qualche insieme $S$ ha $X \ge m/2$.
:::

::: lean prop:large-cut
:::

La @fig:large-cut mostra un taglio casuale del grafo di Petersen. La dimostrazione non dà una regola per trovare $S$, ma il valore atteso aiuta anche a questo. Se esegui `RandomCut` in `examples/D1/simulate` alcune volte, metà degli archi è un risultato tipico, e qualche tentativo trova un taglio almeno così grande. L'@exr:dp-cut-greedy dà un metodo che trova un taglio così senza alcuna casualità.

::: figure fig:large-cut {fig=d1-large-cut width=0.95}
Un taglio casuale del grafo di Petersen, che ha 15 archi. (a) Una moneta equilibrata mette ogni vertice sul lato chiaro o su quello scuro; i 9 archi spessi uniscono i due lati. (b) La distribuzione della dimensione del taglio su tutte le $2^{10}$ scelte dei lati. La sua media è $15/2$, indicata dalla linea tratteggiata, quindi qualche taglio ha almeno 8 archi. Il taglio più grande ha 12 archi.
:::

## Grafi senza clique grande e senza insieme indipendente grande

Una clique di dimensione $k$ in un grafo è un insieme di $k$ vertici adiacenti a due a due. Un insieme indipendente di dimensione $k$ è un insieme di $k$ vertici senza archi tra loro. Il teorema di Ramsey del Capitolo 14 afferma che ogni grafo con abbastanza vertici ha uno dei due. Quanti vertici bastano? Erdős dimostrò nel 1947 che la risposta cresce esponenzialmente in $k$. Il suo ragionamento è la prima applicazione del metodo probabilistico.

::: proposition prop:dp-random-graph (Un grafo con nessuno dei due)
Sia $k \ge 3$ e $n \le 2^{k/2}$. Allora esiste un grafo su $n$ vertici senza clique di dimensione $k$ e senza insieme indipendente di dimensione $k$.
:::

::: proof
Prendi i vertici $1, \dots, n$, e considera ciascuna delle $\binom{n}{2}$ coppie come un arco con probabilità $1/2$, in modo indipendente. Quindi ciascuno dei $2^{\binom{n}{2}}$ grafi su questi vertici ha lo stesso peso. Per un insieme $K$ di $k$ vertici, sia $A_K$ l'evento che $K$ sia una clique o un insieme indipendente. Le $\binom{k}{2}$ coppie interne a $K$ devono essere tutte archi o tutte non-archi, quindi $\mathbb{P}(A_K) = 2 \cdot 2^{-\binom{k}{2}}$.

Sia $X$ il numero degli eventi $A_K$ che si verificano. Per l'@eq:dp-count-mean,
$$ \mathbb{E}[X] = \binom{n}{k} 2^{1 - \binom{k}{2}} < \frac{n^k}{k!} \cdot 2^{1 - k(k-1)/2} \le \frac{2^{k^2/2}}{k!} \cdot 2^{1 - k^2/2 + k/2} = \frac{2^{1 + k/2}}{k!} . $$
Qui abbiamo usato $\binom{n}{k} \le n^k / k!$ e $n^k \le 2^{k^2/2}$. Per $k \ge 3$ il secondo membro è minore di 1, poiché $k! \ge 2^{1 + k/2}$ vale per $k = 3$ e il primo membro cresce più in fretta. Per la parte 2 della @prop:dp-first-moment qualche grafo ha $X = 0$.
:::

::: lean prop:dp-random-graph
:::

Nel linguaggio del Capitolo 14 questo dimostra che $R(k, k) > 2^{k/2}$, che è il @thm:erdos-lower-bound. Per $k = 20$ dà un grafo su 1024 vertici senza clique e senza insieme indipendente di dimensione 20. Nessuno sa come costruire un grafo così per $k$ grande: le migliori costruzioni esplicite sono molto più deboli di quella casuale.

::: remark rem:dp-method-limits (Che cosa dà il metodo)
Il metodo dimostra l'esistenza, e spesso dà di più: nella @prop:large-cut un insieme casuale è buono con una probabilità non piccola, quindi qualche tentativo casuale ne trova uno. Nella @prop:dp-random-graph il valore atteso è molto minore di 1 per $k$ grande, quindi quasi ogni grafo funziona. Tuttavia, per verificare un dato grafo di 1024 vertici rispetto alle clique di dimensione 20, dovresti esaminare circa $\binom{1024}{20}$ insiemi.
:::

::: check chk:dp-method
1. Che cosa dà la @prop:large-cut per il grafo completo $K_4$? Trova un taglio di $K_4$ di quella dimensione.
2. Nella dimostrazione della @prop:dp-random-graph con $k = 4$ e $n = 4$, calcola $\mathbb{E}[X]$.
3. Una variabile aleatoria con valori interi ha media $2.5$. Dimostra che assume un valore almeno pari a 3 per qualche esito.
:::
