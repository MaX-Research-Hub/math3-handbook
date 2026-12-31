---
title: Colorazioni degli archi
source: content/D1-discrete-mathematics/13-colorings-planar/08-edge-colorings.md
source_hash: "fac9d0fe"
translator: agent
reviewed_by: ""
---

Otto squadre giocano un torneo in cui ogni squadra incontra ogni altra squadra una volta, e in ogni turno ogni squadra gioca una partita. Quanti turni sono necessari? Considera le squadre come i vertici di $K_8$ e le partite come i suoi archi. Un turno è un insieme di partite in cui nessuna squadra gioca due volte, cioè un accoppiamento (@def:matching), quindi un calendario suddivide i 28 archi di $K_8$ in accoppiamenti. Ogni squadra gioca 7 partite, una per turno, quindi sono necessari almeno 7 turni. Mostriamo che 7 turni sono sufficienti.

## Colorazioni degli archi

::: definition def:edge-coloring (Colorazione degli archi)
Sia $G$ un grafo e $k \ge 1$. Una **colorazione degli archi** di $G$ con $k$ colori è una funzione dagli archi di $G$ a $\{1, \dots, k\}$ tale che due archi con un estremo comune abbiano colori diversi. L'**indice cromatico** $\chi'(G)$ è il più piccolo $k$ per cui $G$ ammette una colorazione degli archi con $k$ colori.
:::

::: lean def:edge-coloring
:::

In un vertice di grado $d$, i $d$ archi richiedono $d$ colori diversi. Quindi
$$ \chi'(G) \ge \Delta(G) . $$ {#eq:col-index-lower}
Un metodo goloso colora ogni arco con il colore più piccolo non usato ai suoi due estremi. Un arco condivide un estremo con al più $2\Delta(G) - 2$ altri archi, quindi questo metodo usa al più $2\Delta(G) - 1$ colori. La verità è molto più vicina alla stima dal basso, come dimostrò V. G. Vizing nel 1964.

::: theorem thm:col-vizing (Teorema di Vizing)
Ogni grafo $G$ soddisfa $\Delta(G) \le \chi'(G) \le \Delta(G) + 1$.
:::

::: lean thm:col-vizing
:::

Per una dimostrazione vedi [@west2001, Section 7.1]. Entrambi i valori si verificano. Un ciclo pari ha $\chi' = 2 = \Delta$. Un ciclo dispari $C_n$ ha $\chi' = 3 = \Delta + 1$, poiché ogni classe di colore è un accoppiamento con al massimo $(n - 1)/2$ archi tra gli $n$, quindi due classi non possono contenerli tutti.

## Un girone all'italiana

::: proposition prop:col-round-robin (Colorazioni degli archi dei grafi completi)
Sia $n \ge 2$. Allora $\chi'(K_n) = n - 1$ quando $n$ è pari, e $\chi'(K_n) = n$ quando $n$ è dispari.
:::

::: proof
Sia $n$ pari e $m = n - 1$, che è dispari. Numera i vertici $0, 1, \dots, m - 1$ e $\infty$. Per ogni turno $r \in \{0, \dots, m - 1\}$, sia $M_r$ l'insieme degli archi $\{i, j\}$ con $i \ne j$, $i, j < m$ e $i + j \equiv 2r \pmod{m}$, insieme all'arco $\{r, \infty\}$.

Mostriamo che $M_r$ è un accoppiamento perfetto. Poiché $m$ è dispari, 2 ha un inverso modulo $m$. Prendi un vertice $i < m$. Il suo partner in $M_r$ deve essere il $j$ con $j \equiv 2r - i \pmod m$, e questo $j$ è unico. Coincide con $i$ esattamente quando $2i \equiv 2r$, cioè quando $i = r$. Quindi ogni $i \ne r$ ha esattamente un partner $j \ne i$ minore di $m$, e $r$ non ne ha nessuno lì; $r$ è accoppiato con $\infty$. Ogni arco appartiene a esattamente un $M_r$, poiché $r$ è determinato da $2r \equiv i + j$, oppure da $r = i$ per l'arco $\{i, \infty\}$. Quindi gli $m$ turni danno una colorazione degli archi con $m = n - 1$ colori. Per l'@eq:col-index-lower, $\chi'(K_n) \ge \Delta = n - 1$.

Sia $n$ dispari. Un accoppiamento in $K_n$ ha al massimo $(n - 1)/2$ archi, quindi $k$ accoppiamenti contengono al più $k(n - 1)/2$ archi. Tutti gli $n(n - 1)/2$ archi devono essere coperti, quindi $k \ge n$. Per la stima dall'alto, aggiungi un vertice per ottenere $K_{n+1}$, colora i suoi archi con $n$ colori e togli di nuovo il vertice aggiunto.
:::

::: lean prop:col-round-robin
:::

La funzione Go seguente costruisce il calendario. Usa il fatto che $(m + 1)/2$ è l'inverso di 2 modulo $m$, poiché $2 \cdot (m + 1)/2 = m + 1 \equiv 1$.

```go file=examples/D1/coloring/coloring.go region=roundrobin
m := n - 1 // the number of rounds; n is even
col := make([][]int, n)
for i := range col {
    col[i] = make([]int, n)
}
for i := 0; i < m; i++ {
    for j := i + 1; j < m; j++ {
        r := (i + j) * (m + 1) / 2 % m // the r with 2r = i + j mod m
        col[i][j], col[j][i] = r, r
    }
    col[i][m], col[m][i] = i, i // i meets m in round i, the one round without a partner
}
return col
```

Per le otto squadre dell'inizio della sezione, $m = 7$, e la squadra 7 gioca il ruolo di $\infty$. Nel turno 0, la squadra 0 gioca contro la squadra 7, e le altre partite sono $\{1, 6\}$, $\{2, 5\}$ e $\{3, 4\}$, le coppie con somma 7, che è 0 modulo 7.

::: example ex:col-index-examples (Indici cromatici)
1. Una stella con $d$ foglie ha $\chi' = d$: tutti gli archi condividono il centro, e $d$ colori sono sufficienti.
2. Il grafo bipartito completo $K_{3,3}$ ha $\chi' = 3$. Chiama i lati $\{u_0, u_1, u_2\}$ e $\{w_0, w_1, w_2\}$, e da' all'arco $u_i w_j$ il colore $i + j \bmod 3$.
:::

Il secondo esempio è un caso di un teorema di D. Kőnig del 1916: ogni grafo bipartito ha $\chi'(G) = \Delta(G)$. L'@exr:col-konig-edge ti chiede di dimostrarlo per i grafi bipartiti regolari.

::: pitfall pit:col-index-not-chromatic (L'indice cromatico non è il numero cromatico)
I simboli $\chi(G)$ e $\chi'(G)$ si assomigliano ma misurano cose diverse. La stella con $d$ foglie ha $\chi = 2$ e $\chi' = d$. Il grafo completo $K_4$ ha $\chi = 4$ e $\chi' = 3$. Le stime per l'uno non valgono per l'altro.
:::

::: check chk:col-edge
1. Quanto vale $\chi'(K_6)$? Scrivi il turno 0 del calendario della dimostrazione.
2. Trova $\chi'(C_7)$ e $\chi'(K_7)$.
3. Un grafo ha un vertice di grado 5. Che cosa puoi dire sul suo indice cromatico?
:::
