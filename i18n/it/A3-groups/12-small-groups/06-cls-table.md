---
title: La tabella
source: content/A3-groups/12-small-groups/06-cls-table.md
source_hash: "8d89cd82"
translator: agent
reviewed_by: ""
---

Le sezioni precedenti hanno trovato ogni gruppo di ordine al più 15. Questa sezione li raccoglie tutti in una tabella e trasforma la tabella in un metodo: dato un gruppo di ordine al più 15, si calcola il suo profilo e se ne ricava il nome. Per esempio, $U(20)$ ha gli otto elementi $1, 3, 7, 9, 11, 13, 17, 19$. Elevando al quadrato modulo 20 si ottiene $9^2 = 11^2 = 19^2 = 1$, mentre $3^2 = 7^2 = 13^2 = 17^2 = 9$. Quindi il profilo è $1{:}1 \ 2{:}3 \ 4{:}4$ e $U(20) \cong \mathbb{Z}/4 \times \mathbb{Z}/2$.

## I 28 gruppi

::: theorem thm:cls-table (I gruppi di ordine al più 15)
A meno di isomorfismo esistono esattamente 28 gruppi di ordine al più 15, elencati nella tabella qui sotto. Ogni gruppo di ordine $n \leq 15$ è isomorfo a esattamente un gruppo di ordine $n$ nella tabella.
:::

::: proof
Per $n = 1$ c'è un solo gruppo. Per $n = 2, 3, 5, 7, 11, 13$ usiamo la @prop:cls-prime, per $n = 4, 9$ la @prop:cls-p-squared, per $n = 6, 10, 14$ la @prop:cls-2p e per $n = 15$ il @thm:cls-pq. Per $n = 8$ usiamo il @thm:cls-order-eight e per $n = 12$ il @thm:cls-order-twelve. Si ottengono $1 + 6 + 2 \cdot 2 + 3 \cdot 2 + 1 + 5 + 5 = 28$ gruppi.
:::

| $n$ | gruppo | profilo degli ordini | centro | sottogruppi | noto anche come |
| --- | --- | --- | --- | --- | --- |
| 1 | $\mathbb{Z}/1$ | $1{:}1$ | 1 | 1 | il gruppo banale |
| 2 | $\mathbb{Z}/2$ | $1{:}1 \ 2{:}1$ | 2 | 2 | $S_2$, $\{\pm 1\}$ |
| 3 | $\mathbb{Z}/3$ | $1{:}1 \ 3{:}2$ | 3 | 2 | le rotazioni di un triangolo |
| 4 | $\mathbb{Z}/4$ | $1{:}1 \ 2{:}1 \ 4{:}2$ | 4 | 3 | le rotazioni di un quadrato, $U(5)$ |
| 4 | $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3$ | 4 | 5 | le simmetrie di un rettangolo, $U(8)$ |
| 5 | $\mathbb{Z}/5$ | $1{:}1 \ 5{:}4$ | 5 | 2 | le rotazioni di un pentagono |
| 6 | $\mathbb{Z}/6$ | $1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$ | 6 | 4 | $U(7)$, $U(9)$ |
| 6 | $D_3$ | $1{:}1 \ 2{:}3 \ 3{:}2$ | 1 | 6 | $S_3$, le simmetrie di un triangolo |
| 7 | $\mathbb{Z}/7$ | $1{:}1 \ 7{:}6$ | 7 | 2 | le rotazioni di un ettagono |
| 8 | $\mathbb{Z}/8$ | $1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4$ | 8 | 4 | le rotazioni di un ottagono |
| 8 | $\mathbb{Z}/4 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3 \ 4{:}4$ | 8 | 8 | $U(20)$ |
| 8 | $(\mathbb{Z}/2)^3$ | $1{:}1 \ 2{:}7$ | 8 | 16 | $U(24)$, lo spazio vettoriale $\mathbb{F}_2^3$ |
| 8 | $D_4$ | $1{:}1 \ 2{:}5 \ 4{:}2$ | 2 | 10 | le simmetrie di un quadrato |
| 8 | $Q_8$ | $1{:}1 \ 2{:}1 \ 4{:}6$ | 2 | 6 | gli elementi invertibili dei quaternioni |
| 9 | $\mathbb{Z}/9$ | $1{:}1 \ 3{:}2 \ 9{:}6$ | 9 | 3 | le rotazioni di un poligono regolare di 9 lati |
| 9 | $\mathbb{Z}/3 \times \mathbb{Z}/3$ | $1{:}1 \ 3{:}8$ | 9 | 6 | lo spazio vettoriale $\mathbb{F}_3^2$ |
| 10 | $\mathbb{Z}/10$ | $1{:}1 \ 2{:}1 \ 5{:}4 \ 10{:}4$ | 10 | 4 | $U(11)$ |
| 10 | $D_5$ | $1{:}1 \ 2{:}5 \ 5{:}4$ | 1 | 8 | le simmetrie di un pentagono |
| 11 | $\mathbb{Z}/11$ | $1{:}1 \ 11{:}10$ | 11 | 2 | le rotazioni di un poligono regolare di 11 lati |
| 12 | $\mathbb{Z}/12$ | $1{:}1 \ 2{:}1 \ 3{:}2 \ 4{:}2 \ 6{:}2 \ 12{:}4$ | 12 | 6 | $U(13)$ |
| 12 | $\mathbb{Z}/2 \times \mathbb{Z}/6$ | $1{:}1 \ 2{:}3 \ 3{:}2 \ 6{:}6$ | 12 | 10 | $U(21)$ |
| 12 | $A_4$ | $1{:}1 \ 2{:}3 \ 3{:}8$ | 1 | 10 | le rotazioni di un tetraedro |
| 12 | $D_6$ | $1{:}1 \ 2{:}7 \ 3{:}2 \ 6{:}2$ | 2 | 16 | le simmetrie di un esagono, $S_3 \times \mathbb{Z}/2$ |
| 12 | $\mathrm{Dic}_3$ | $1{:}1 \ 2{:}1 \ 3{:}2 \ 4{:}6 \ 6{:}2$ | 2 | 8 | $\mathbb{Z}/3 \rtimes \mathbb{Z}/4$ |
| 13 | $\mathbb{Z}/13$ | $1{:}1 \ 13{:}12$ | 13 | 2 | le rotazioni di un poligono regolare di 13 lati |
| 14 | $\mathbb{Z}/14$ | $1{:}1 \ 2{:}1 \ 7{:}6 \ 14{:}6$ | 14 | 4 | le rotazioni di un poligono regolare di 14 lati |
| 14 | $D_7$ | $1{:}1 \ 2{:}7 \ 7{:}6$ | 1 | 10 | le simmetrie di un ettagono |
| 15 | $\mathbb{Z}/15$ | $1{:}1 \ 3{:}2 \ 5{:}4 \ 15{:}8$ | 15 | 4 | le rotazioni di un poligono regolare di 15 lati |

Le colonne danno il profilo degli ordini, il numero di elementi del centro e il numero di sottogruppi. Il programma dell'@exr:cls-compute costruisce tutti i 28 gruppi e controlla ogni casella. Ogni colonna è un invariante per isomorfismo, e la colonna del profilo distingue i gruppi di ciascun ordine senza bisogno delle altre.

::: proposition prop:cls-profiles-differ (Il profilo decide)
Due gruppi dello stesso ordine $n \leq 15$ sono isomorfi esattamente quando hanno lo stesso profilo degli ordini.
:::

::: proof
Gruppi isomorfi hanno lo stesso profilo (@prop:grp-isomorphism-invariants). Viceversa, siano $G$ e $H$ di ordine $n \leq 15$ e con lo stesso profilo. Per il @thm:cls-table, $G$ è isomorfo a un gruppo $G'$ di ordine $n$ nella tabella, e $H$ a un gruppo $H'$. Allora $G'$ e $H'$ hanno lo stesso profilo. Nella tabella i gruppi dello stesso ordine hanno profili diversi, quindi $G' = H'$, e dunque $G \cong H$.
:::

## Dare un nome a un gruppo

La proposizione trasforma la tabella in un metodo. Per gli ordini con un solo gruppo non c'è nulla da fare. Per gli ordini 4 e 9, si cerca un elemento di ordine $n$. Per gli ordini 6, 10 e 14, si contano gli elementi di ordine 2: ce n'è 1 in $\mathbb{Z}/2p$ e ce ne sono $p$ in $D_p$. Per gli ordini 8 e 12, la @fig:cls-decision richiede al più due domande.

::: figure fig:cls-decision {fig=a3-cls-decision width=0.95}
Dare un nome a un gruppo di ordine 8 o 12 a partire dal suo profilo. Si comincia dal numero $n_2$ di elementi di ordine 2. (a) Per l'ordine 8, se $n_2 = 3, 5, 7$ si nomina subito il gruppo, mentre se $n_2 = 1$ serve una domanda in più. (b) Per l'ordine 12, se $n_2 = 7$ si ha $D_6$; se $n_2 = 1$ e se $n_2 = 3$ serve una domanda in più, sull'esistenza di un elemento di ordine 12 oppure sul numero $n_3$ di elementi di ordine 3.
:::

Per esempio, le rotazioni di un prisma esagonale retto formano un gruppo di ordine 12: sei rotazioni attorno all'asse, e sei rotazioni di $180^\circ$ attorno ad assi contenuti nel piano medio. Le rotazioni di $180^\circ$ e la rotazione di $180^\circ$ attorno all'asse hanno ordine 2, quindi $n_2 = 7$ e il gruppo è $D_6$.

## Verificare l'isomorfismo con un programma

Il profilo risolve ogni domanda fino all'ordine 15, ma un programma che verifica direttamente l'isomorfismo funziona per due gruppi piccoli qualsiasi. Un isomorfismo $f$ da $S$ a $T$ è determinato dalle immagini di generatori $g_1, \dots, g_k$ di $S$, e ogni $f(g_i)$ deve avere lo stesso ordine di $g_i$. Quindi un programma può provare tutte le scelte delle immagini con gli ordini giusti. Per ogni scelta costruisce l'unica applicazione possibile e la verifica.

::: algorithm alg:cls-isomorphic (Isomorfismo tra gruppi piccoli)
Ingressi: le tabelle di due gruppi finiti $S$ e $T$. Output: un isomorfismo $S \to T$, oppure la risposta che non ne esiste nessuno.

1. Se $|S| \neq |T|$, non ne esiste nessuno. Altrimenti scegli dei generatori $g_1, \dots, g_k$ di $S$.
2. Per ogni elenco $h_1, \dots, h_k$ di elementi di $T$ tale che $h_i$ abbia l'ordine di $g_i$, esegui il passo 3. Se nessun elenco riesce, non esiste alcun isomorfismo.
3. Poni $f(e) = e$. Esplora $S$ a partire da $e$: quando $f(x)$ è noto, poni $f(x g_i) = f(x) h_i$ per ogni $i$. Se un elemento riceve due immagini diverse, o due elementi ricevono la stessa immagine, l'elenco non funziona. Altrimenti $f$ è un isomorfismo.
:::

Il percorso del passo 3 è il cuore del programma. Visita ogni elemento una volta sola e controlla ogni freccia del grafo di Cayley una volta sola.

```go file=examples/A3/smallgroups/smallgroups.go region=extend
for len(queue) > 0 {
    x := queue[0]
    queue = queue[1:]
    for i, g := range gens {
        y, fy := s[x][g], t[f[x]][img[i]]
        switch {
        case f[y] == fy:
        case f[y] >= 0 || used[fy]:
            return nil
        default:
            f[y], used[fy] = fy, true
            queue = append(queue, y)
        }
    }
}
```

Se l'esplorazione termina senza fallimenti, allora $f(x g_i) = f(x) f(g_i)$ per ogni $x$ e ogni $i$. Scrivere $y$ come prodotto di generatori dà $f(x y) = f(x) f(y)$, quindi $f$ è un omomorfismo, ed è iniettivo tra insiemi con lo stesso numero di elementi. La ricerca sugli elenchi è un ciclo con ritorno indietro.

```go file=examples/A3/smallgroups/smallgroups.go region=search
var try func(i int) []int
try = func(i int) []int {
    if i == len(gens) {
        return extend(s, t, gens, img)
    }
    for b := range t {
        if ElementOrder(t, b) == ElementOrder(s, gens[i]) {
            img[i] = b
            if f := try(i + 1); f != nil {
                return f
            }
        }
    }
    return nil
}
```

Ogni gruppo della tabella ha al più tre generatori nell'elenco che il programma sceglie, quindi ci sono al più $15^3$ elenchi e il test è veloce. I test del pacchetto costruiscono i 28 gruppi, controllano la tabella e verificano che a due a due non sono isomorfi.

::: check chk:cls-table
1. Nomina il gruppo di ordine 10 con cinque elementi di ordine 2.
2. Un gruppo di ordine 12 ha esattamente un elemento di ordine 2 e nessun elemento di ordine 12. Nominalo.
3. Quali gruppi della tabella della @sec:cls-table di ordine maggiore di 1 hanno un centro con un solo elemento?
:::
