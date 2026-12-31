---
title: Il metodo dei dodici modi completato
source: content/D1-discrete-mathematics/08-partitions-stirling/05-counting-table.md
source_hash: "81bc33ac"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha ordinato i modi di inserire $k$ palline in $n$ scatole mediante tre domande (@fig:twelvefold-way). Le palline sono distinte o identiche? E le scatole? Una scatola può contenere un numero qualsiasi di palline, al massimo una, o almeno una? Ha dimostrato otto dei dodici conteggi. Il Capitolo 5 ha trovato le suriezioni, e quattro caselle aspettavano questo capitolo: quelle con scatole identiche, nelle colonne «qualsiasi» e «almeno una». La @fig:ptn-counting-table dà la tabella completa.

::: figure fig:ptn-counting-table {fig=d1-counting-table width=1.0}
Il metodo dei dodici modi, completo: il numero di modi di inserire $k$ palline in $n$ scatole. D significa distinte e I significa identiche, prima per le palline e poi per le scatole. Ogni casella indica il capitolo che la dimostra, e le quattro caselle di questo capitolo sono evidenziate. Qui $p_{\le n}(k)$ è il numero di partizioni di $k$ in parti al più $n$, che è anche il numero di partizioni di $k$ in al più $n$ parti.
:::

## Le quattro nuove caselle

Come nel Capitolo 2, un inserimento è una funzione $f$ dall'insieme $K$ delle palline all'insieme $N$ delle scatole. Che le scatole siano identiche significa che due inserimenti sono uguali quando una permutazione delle scatole trasforma uno nell'altro. Allora conta solo l'insieme delle fibre non vuote $f^{-1}(y)$, che è una partizione di $K$.

::: proposition prop:ptn-identical-boxes (Scatole identiche)
Siano $k, n \ge 0$. Inserisci $k$ palline in $n$ scatole identiche.

1. Con palline distinte e nessuna scatola vuota, ci sono $S(k, n)$ inserimenti.
2. Con palline distinte e inserimenti qualsiasi, ci sono $\sum_{j=0}^{n} S(k, j)$ inserimenti.
3. Con palline identiche e nessuna scatola vuota, ci sono $p_n(k)$ inserimenti.
4. Con palline identiche e inserimenti qualsiasi, ci sono $\sum_{j=0}^{n} p_j(k)$ inserimenti, e questo vale $p_{\le n}(k)$, il numero di partizioni di $k$ in parti al più $n$.
:::

::: proof
1. Le fibre non vuote di un inserimento formano una partizione di $K$ in $n$ blocchi. Ogni partizione di $K$ in $n$ blocchi proviene da un inserimento, e due inserimenti con gli stessi blocchi differiscono solo per i nomi delle scatole. Quindi gli inserimenti sono le partizioni di $K$ in $n$ blocchi, e sono $S(k, n)$.

2. Se sono usate $j$ scatole, le fibre non vuote formano una partizione di $K$ in $j$ blocchi, e le scatole vuote sono tutte uguali tra loro. Quindi gli inserimenti con $j$ scatole usate sono $S(k, j)$ in numero, per $0 \le j \le n$, e la regola della somma conclude.

3. Con palline identiche conta solo il numero di palline in ogni scatola. Con scatole identiche conta solo l'elenco di questi numeri, non quale scatola contiene quale quantità. Ordinate in senso decrescente, le quantità di palline formano una partizione di $k$ in $n$ parti, e ogni partizione di questo tipo è un inserimento.

4. Come nella parte 2, somma la parte 3 sul numero $j \le n$ di scatole usate. Il risultato conta le partizioni di $k$ in al più $n$ parti. Per il @thm:conjugate-partition, queste sono tante quante le partizioni di $k$ in parti al più $n$.
:::

::: lean prop:ptn-identical-boxes
:::

Se $n \ge k$, il vincolo sul numero di blocchi o di parti non impone nulla. Allora la seconda casella è il numero di Bell $B_k$ e la quarta è $p(k)$.

::: example ex:ptn-books (Libri nelle scatole)
Sei libri distinti vengono inseriti in tre scatole identiche. Se una scatola può restare vuota, ci sono $S(6, 1) + S(6, 2) + S(6, 3) = 1 + 31 + 90 = 122$ modi. Se nessuna scatola può restare vuota, ce ne sono $S(6, 3) = 90$. Con sei copie di uno stesso libro invece, ci sono $p_1(6) + p_2(6) + p_3(6) = 1 + 3 + 3 = 7$ modi, e $p_3(6) = 3$ modi senza scatole vuote: $4 + 1 + 1$, $3 + 2 + 1$ e $2 + 2 + 2$.
:::

## Come sono legate tra loro le righe

Ogni riga della tabella dimentica più di quella che la precede. Un inserimento di palline distinte in scatole distinte è una funzione. Dimentica i nomi delle scatole, e più funzioni diventano un solo inserimento. Nella colonna «almeno una» ogni inserimento proviene da esattamente $n!$ funzioni, quindi i conteggi differiscono del fattore $n!$: $\operatorname{Sur}(k, n) = n! \, S(k, n)$. Nelle altre colonne un fattore così non esiste.

::: pitfall pit:ptn-divide (Non dividere per $n!$ in generale)
Nella colonna «qualsiasi», un inserimento in scatole identiche non proviene sempre da $n!$ funzioni. Due scatole vuote possono scambiarsi di posto e la funzione non cambia. Per $k = 4$ palline e $n = 3$ scatole, $3^4 / 3! = 13.5$ non è nemmeno un numero intero; il conteggio corretto è $S(4, 1) + S(4, 2) + S(4, 3) = 1 + 7 + 6 = 14$. Dividi per $n!$ solo quando ogni inserimento proviene da $n!$ funzioni diverse, come quando le palline sono distinte e nessuna scatola è vuota.
:::

Allo stesso modo, dimenticare i nomi delle palline trasforma una funzione nell'elenco delle quantità di palline nelle scatole. Allora il fattore dipende da quante palline contiene ogni scatola, e i conteggi nelle righe con palline identiche hanno formule di un altro tipo, coefficienti binomiali e numeri di partizione.

Per $k = 4$ e $n = 3$ i dodici conteggi sono i seguenti. Palline distinte e scatole distinte: $3^4 = 81$, $3^{\underline{4}} = 0$ e $3! \, S(4, 3) = 36$. Palline identiche e scatole distinte: $\binom{6}{4} = 15$, $\binom{3}{4} = 0$ e $\binom{3}{2} = 3$. Palline distinte e scatole identiche: 14, 0 e $S(4, 3) = 6$. Palline identiche e scatole identiche: $p_{\le 3}(4) = 4$, 0 e $p_3(4) = 1$.

::: check chk:ptn-table
1. In quanti modi 5 libri distinti possono essere inseriti in 2 scatole identiche, se una scatola può restare vuota? Confronta il risultato con $2^5 / 2$.
2. In quanti modi 7 dolcetti identiche possono essere inseriti in 3 sacchetti identiche, senza sacchetti vuoti? Elenca tutti i modi.
3. In quanti modi 4 palline identiche possono essere inserite in 4 scatole identiche, con qualsiasi inserimento consentito?
:::
