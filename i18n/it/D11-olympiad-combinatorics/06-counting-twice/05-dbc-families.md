---
title: Famiglie di insiemi
source: content/D11-olympiad-combinatorics/06-counting-twice/05-dbc-families.md
source_hash: "6f7828e4"
translator: agent
reviewed_by: ""
---

Gli ultimi due conteggi riguardano famiglie di sottoinsiemi di $\{1, \dots, n\}$, cioè insiemi di elementi dell'[[power-set|insieme delle parti]]. In ogni caso contiamo coppie formate da un insieme della famiglia e da un oggetto ausiliario, una catena o una circonferenza. Ogni oggetto ausiliario contiene solo pochi insiemi della famiglia, e ogni insieme appartiene a molti oggetti ausiliari. Qui i due teoremi fanno da problemi; la loro sede naturale è il Capitolo 6 di D7, nella teoria estremale degli insiemi.

## Le catene e la stima di Sperner

Una famiglia di sottoinsiemi di $\{1, \dots, n\}$ è un antichain se nessun insieme della famiglia è un sottoinsieme proprio di un altro. Gli $\binom{n}{k}$ sottoinsiemi di cardinalità $k$ formano un antichain, poiché due insiemi diversi della stessa cardinalità non possono contenersi a vicenda. Quanto può essere grande un antichain? La risposta è il coefficiente binomiale massimo, $\binom{n}{\lfloor n/2 \rfloor}$, e la dimostrazione che segue conta le catene.

Una catena massimale è una successione di insiemi
$$ \varnothing = C_0 \subset C_1 \subset C_2 \subset \dots \subset C_n = \{1, \dots, n\} , $$
dove ogni $C_i$ ha $i$ elementi. Ogni passo aggiunge un elemento, quindi una catena massimale equivale a un ordinamento degli $n$ elementi: l'elemento aggiunto per primo, poi il secondo, e così via. Ci sono quindi $n!$ catene massimali. La @fig:dbc-chains disegna i 16 sottoinsiemi di $\{1, 2, 3, 4\}$ e le catene che passano per uno di essi.

::: figure fig:dbc-chains {fig=d11-dbc-chains}
I sottoinsiemi di $\{1, 2, 3, 4\}$ in cinque livelli per cardinalità, con un segmento tra due insiemi quando uno si ottiene dall'altro aggiungendo un elemento. Una catena massimale sale da $\varnothing$ a $\{1, 2, 3, 4\}$ lungo i segmenti; ce ne sono $4! = 24$. Le quattro catene che passano per $\{1, 2\}$ sono più spesse: i primi due passi aggiungono 1 e 2 in un ordine qualsiasi, e gli ultimi due aggiungono 3 e 4 in un ordine qualsiasi, quindi $2! \cdot 2! = 4$.
:::

Un insieme $A$ con $k$ elementi appartiene a esattamente $k! \, (n - k)!$ catene massimali. Sotto $A$, la catena aggiunge gli elementi di $A$ in un certo ordine, in $k!$ modi. Sopra $A$, aggiunge gli altri $n - k$ elementi in un certo ordine, in $(n - k)!$ modi.

::: theorem thm:dbc-lym (Disuguaglianza di LYM)
Sia $\mathcal{F}$ un antichain di sottoinsiemi di $\{1, \dots, n\}$. Allora
$$ \sum_{A \in \mathcal{F}} \frac{1}{\binom{n}{\lvert A \rvert}} \le 1 . $$
:::

::: proof
Contiamo le coppie $(\mathcal{C}, A)$ dove $\mathcal{C}$ è una catena massimale e $A \in \mathcal{F}$ è un insieme di $\mathcal{C}$.

Per catene: due insiemi di una catena sono confrontabili, poiché uno contiene l'altro. Quindi una catena contiene al più un insieme dell'anticatena $\mathcal{F}$, e il numero di coppie è al più $n!$.

Per insiemi: un insieme $A$ di cardinalità $k$ appartiene a $k! \, (n - k)!$ catene. Quindi il numero di coppie è $\sum_{A \in \mathcal{F}} \lvert A \rvert! \, (n - \lvert A \rvert)!$. Mettendo insieme,
$$ \sum_{A \in \mathcal{F}} \lvert A \rvert! \, (n - \lvert A \rvert)! \le n! . $$
Dividi per $n!$ e usa $\frac{k! \, (n - k)!}{n!} = 1 / \binom{n}{k}$.
:::

Ogni termine a sinistra è almeno $1 / \binom{n}{\lfloor n/2 \rfloor}$, poiché il coefficiente binomiale centrale è il più grande. Quindi il teorema dà la stima di Sperner: un antichain di sottoinsiemi di $\{1, \dots, n\}$ ha al più $\binom{n}{\lfloor n/2 \rfloor}$ insiemi. L'@exr:dbc-sperner sviluppa i dettagli e il caso di uguaglianza.

La dimostrazione è un conteggio con pesi travestito. Leggila come un valore atteso: scegli una catena massimale in modo casuale e sia $X$ il numero di insiemi di $\mathcal{F}$ che vi appartengono. Allora $X \le 1$ e per linearità $\mathbb{E}[X]$ è la somma su $A \in \mathcal{F}$ della probabilità che la catena passi per $A$, che è $1 / \binom{n}{\lvert A \rvert}$. Quindi il primo membro del teorema è $\mathbb{E}[X] \le 1$.

## La circonferenza di Katona

Una famiglia $\mathcal{F}$ di insiemi è intersecante se ogni coppia di insiemi di $\mathcal{F}$ ha un elemento in comune. Tutti i sottoinsiemi di cardinalità $k$ di $\{1, \dots, n\}$ che contengono l'elemento 1 formano una famiglia intersecante, la stella di 1, con $\binom{n - 1}{k - 1}$ insiemi. Quando $n < 2k$ ogni coppia di $k$-sottoinsiemi si interseca, quindi la stella non è la famiglia più grande. Quando $n \ge 2k$ lo è, e la dimostrazione che segue conta gli archi su una circonferenza.

Disponi gli elementi $1, \dots, n$ lungo una circonferenza in un certo ordine. Un ordine ciclico è una disposizione di questo tipo a meno di rotazioni; ce ne sono $(n - 1)!$. Un arco di un ordine ciclico è un insieme di $k$ elementi che sono vicini lungo la circonferenza. Ogni ordine ciclico ha esattamente $n$ archi, uno che inizia in ogni posizione. La @fig:dbc-katona mostra il caso $n = 7$ e $k = 3$.

::: figure fig:dbc-katona {fig=d11-dbc-katona}
La circonferenza di Katona per $n = 7$ e $k = 3$, con le posizioni $0, 1, \dots, 6$. L'arco spesso è $A = \{0, 1, 2\}$. Ogni altro arco che incontra $A$ inizia in 1 o 2, oppure finisce in 0 o 1. Questi archi formano due coppie di archi disgiunti, l'arco continuo e l'arco tratteggiato di ogni colore. Una famiglia intersecante di archi che contiene $A$ può contenere un arco di ogni coppia, quindi ha al più $1 + 2 = 3$ archi.
:::

::: lemma lem:dbc-katona (Archi di una circonferenza)
Sia $n \ge 2k$ e fissa un ordine ciclico di $\{1, \dots, n\}$. Una famiglia intersecante contiene al più $k$ dei suoi archi.
:::

::: proof
Supponi che la famiglia contenga un arco $A$; altrimenti non c'è niente da dimostrare. Numera le posizioni della circonferenza $0, 1, \dots, n - 1$, in modo che $A$ occupi le posizioni $0, 1, \dots, k - 1$. Qualsiasi altro arco della famiglia incontra $A$, quindi inizia in una delle posizioni $1, \dots, k - 1$, oppure finisce in una delle posizioni $0, \dots, k - 2$, come nella @fig:dbc-katona. Per $i = 1, \dots, k - 1$, accoppia l'arco che inizia in posizione $i$ con l'arco che finisce in posizione $i - 1$. Il primo occupa le posizioni $i, \dots, i + k - 1$, e il secondo le posizioni $i - k, \dots, i - 1$ lungo la circonferenza. Questi due archi sono disgiunti, poiché $n \ge 2k$ lascia spazio per $2k$ posizioni distinte. Quindi la famiglia contiene al più un arco di ciascuna delle $k - 1$ coppie, e al più $1 + (k - 1) = k$ archi in tutto.
:::

::: theorem thm:dbc-ekr (Teorema di Erdős-Ko-Rado)
Sia $n \ge 2k$ e sia $\mathcal{F}$ una famiglia intersecante di sottoinsiemi di cardinalità $k$ di $\{1, \dots, n\}$. Allora $\lvert \mathcal{F} \rvert \le \binom{n - 1}{k - 1}$.
:::

::: proof
Contiamo le coppie $(\pi, A)$ dove $\pi$ è un ordine ciclico e $A \in \mathcal{F}$ è un arco di $\pi$.

Per ordini ciclici: ce ne sono $(n - 1)!$, e per il @lem:dbc-katona ciascuno ha al più $k$ archi in $\mathcal{F}$. Quindi il numero di coppie è al più $k \, (n - 1)!$.

Per insiemi: un insieme $A$ di $k$ elementi è un arco di un ordine ciclico quando i suoi elementi sono contigui. Incollali in un unico blocco. Il blocco e gli altri $n - k$ elementi, $n - k + 1$ oggetti in tutto, hanno $(n - k)!$ ordini ciclici e, all'interno del blocco, gli elementi di $A$ hanno $k!$ ordini. Quindi $A$ è un arco di esattamente $k! \, (n - k)!$ ordini ciclici. Complessivamente,
$$ \lvert \mathcal{F} \rvert \, k! \, (n - k)! \le k \, (n - 1)! , \qquad \text{quindi} \qquad \lvert \mathcal{F} \rvert \le \frac{k \, (n - 1)!}{k! \, (n - k)!} = \frac{(n - 1)!}{(k - 1)! \, (n - k)!} = \binom{n - 1}{k - 1} . $$
:::

::: lean thm:dbc-ekr
:::

La dimostrazione ha la stessa struttura della dimostrazione del @thm:dbc-lym. Lì gli oggetti ausiliari erano gli $n!$ ordinamenti e le loro catene, qui sono gli $(n - 1)!$ ordini ciclici e i loro archi. In entrambi i casi una famiglia simmetrica di oggetti copre lo stesso numero di volte tutti gli insiemi della stessa cardinalità, e un singolo oggetto contiene solo pochi insiemi della famiglia. La stella di 1 mostra che la stima è ottimale, e l'@exr:dbc-ekr-star mostra che la condizione $n \ge 2k$ è necessaria.

::: check chk:dbc-families
1. Nella @fig:dbc-chains, verifica che gli insiemi di ogni livello appartengono in tutto a 24 catene, così che ogni livello raggiunga la stima della dimostrazione con uguaglianza.
2. Elenca gli $(4 - 1)! = 6$ ordini ciclici di $\{1, 2, 3, 4\}$ e per $k = 2$ trova gli ordini ciclici in cui $\{1, 2\}$ è un arco. Confronta con $k! \, (n - k)!$.
3. Per $n = 4$ e $k = 2$, trova una famiglia intersecante di tre insiemi di due elementi che non sia una stella.
:::
