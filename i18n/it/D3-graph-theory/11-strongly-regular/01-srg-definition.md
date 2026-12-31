---
title: Grafi fortemente regolari
source: content/D3-graph-theory/11-strongly-regular/01-srg-definition.md
source_hash: "db22c52d"
translator: agent
reviewed_by: ""
---

Un grafo regolare ha lo stesso numero di vicini in ogni vertice. Un grafo fortemente regolare richiede di più: lo stesso numero di vicini comuni per ogni coppia di vertici dello stesso tipo.

::: definition def:srg-strongly-regular (Grafo fortemente regolare)
Sia $G$ un grafo con $n$ vertici, né completo né privo di archi. $G$ è un **grafo fortemente regolare** con parametri $(n, k, a, c)$ se:

1. ogni vertice ha grado $k$;
2. ogni coppia di vertici adiacenti ha esattamente $a$ vicini comuni;
3. ogni coppia di vertici distinti non adiacenti ha esattamente $c$ vicini comuni.
:::

::: lean def:srg-strongly-regular
:::

Escludiamo $K_n$ e il suo complemento, perché per loro uno tra $a$ e $c$ non ha significato.

## Esempi

Il ciclo $C_5$ è fortemente regolare con parametri $(5, 2, 0, 1)$. Due vertici adiacenti non hanno alcun vicino comune, e due vertici non adiacenti hanno come vicino comune il vertice che li separa.

I vertici del grafo di Petersen sono i 2-sottoinsiemi di $\{1, \dots, 5\}$, e sottoinsiemi disgiunti sono adiacenti (@def:graph-petersen). Due sottoinsiemi disgiunti $A$ e $B$ coprono quattro dei cinque elementi, quindi nessun 2-sottoinsieme è disgiunto da entrambi. Due sottoinsiemi $A$ e $B$ con un elemento in comune coprono tre elementi, e gli altri due elementi formano l'unico 2-sottoinsieme disgiunto da entrambi. Quindi il grafo di Petersen ha parametri $(10, 3, 0, 1)$.

Il **grafo delle torri** della scacchiera $m \times m$ ha le $m^2$ caselle come vertici, e due caselle sono adiacenti quando si trovano sulla stessa riga o sulla stessa colonna. Quindi una torre si muove lungo gli archi. Ogni casella ha $2(m - 1)$ vicini. Due caselle sulla stessa riga hanno come vicini comuni le altre $m - 2$ caselle della riga. Le caselle $(i, j)$ e $(i', j')$ con $i \ne i'$ e $j \ne j'$ hanno i due vicini comuni $(i, j')$ e $(i', j)$. Quindi i parametri sono $(m^2, 2(m - 1), m - 2, 2)$.

Il **grafo triangolare** $T(m)$ per $m \ge 4$ è il grafo delle linee di $K_m$ (@def:ecol-line-graph). I suoi vertici sono i 2-sottoinsiemi di $\{1, \dots, m\}$, e due sottoinsiemi sono adiacenti quando hanno intersezione non vuota. Il sottoinsieme $\{i, j\}$ incontra altri $2(m - 2)$ sottoinsiemi. I vertici adiacenti $\{i, j\}$ e $\{i, l\}$ hanno come vicini comuni $\{j, l\}$ e $\{i, x\}$ per gli $m - 3$ elementi $x \notin \{i, j, l\}$. I sottoinsiemi disgiunti $\{i, j\}$ e $\{l, x\}$ hanno i quattro vicini comuni $\{i, l\}$, $\{i, x\}$, $\{j, l\}$ e $\{j, x\}$. Quindi $T(m)$ ha parametri $(m(m - 1)/2, 2(m - 2), m - 2, 4)$. Due sottoinsiemi hanno intersezione non vuota in $T(5)$ esattamente quando non sono adiacenti nel grafo di Petersen, quindi $T(5)$ è il complemento del grafo di Petersen. La @fig:srg-examples mostra tre di questi grafi.

::: figure fig:srg-examples {fig=d3-srg-examples width=0.9}
Tre grafi fortemente regolari e i loro parametri. Primo riquadro: il ciclo $C_5$, $(5, 2, 0, 1)$. Secondo: il grafo delle torri della scacchiera $3 \times 3$, $(9, 4, 1, 2)$. Terzo: il grafo triangolare $T(5)$, $(10, 6, 3, 4)$, con il vertice $ij$ per il sottoinsieme $\{i, j\}$.
:::

Il grafo di Clebsch ha le 16 parole binarie di lunghezza 4 come vertici, e due parole sono adiacenti quando differiscono in una posizione o in tutte e quattro. Ha parametri $(16, 5, 0, 2)$ (@exr:srg-clebsch). Due famiglie di grafi sono fortemente regolari in modo degenere. Un'unione disgiunta di due o più copie di $K_r$ con $r \ge 2$ ha $c = 0$, e il suo complemento, un grafo multipartito completo, ha $c = k$ (@exr:srg-disconnected).

## Il complemento e la relazione tra parametri

::: proposition prop:srg-complement (Il complemento)
Il complemento di un grafo fortemente regolare con parametri $(n, k, a, c)$ è fortemente regolare con parametri $(n, n - k - 1, n - 2k + c - 2, n - 2k + a)$.
:::

::: proof
Il complemento $\bar G$ è $(n - k - 1)$-regolare e non è né completo né privo di archi. Siano $u$ e $v$ distinti. Un vicino comune di $u$ e $v$ in $\bar G$ è un vertice diverso da $u$ e $v$ che non appartiene a $N(u) \cup N(v)$. Se $u$ e $v$ sono adiacenti in $\bar G$, allora $N(u) \cup N(v)$ ha $2k - c$ elementi, nessuno dei quali è $u$ o $v$, e restano $n - 2 - (2k - c)$ vertici. Se $u$ e $v$ sono adiacenti in $G$, allora $N(u) \cup N(v)$ ha $2k - a$ elementi, di cui $u$ e $v$, e restano $n - 2 - (2k - a - 2)$ vertici.
:::

::: lean prop:srg-complement
:::

Per il grafo di Petersen si ottiene $(10, 6, 3, 4)$, i parametri di $T(5)$, come dev'essere. I quattro parametri non sono indipendenti.

::: theorem thm:srg-parameter-relation (La relazione tra parametri)
Un grafo fortemente regolare con parametri $(n, k, a, c)$ soddisfa
$$ k(k - a - 1) = (n - k - 1)c . $$ {#eq:srg-relation}
:::

::: proof
Fissa un vertice $v$. Sia $N$ l'insieme dei suoi $k$ vicini e $M$ l'insieme degli altri $n - k - 1$ vertici non adiacenti a $v$. Contiamo gli archi tra $N$ e $M$ in due modi (@fig:srg-double-count). Un vertice $w \in N$ ha $k$ vicini: $v$, poi $a$ vertici in $N$, poiché questi sono i vicini comuni di $v$ e $w$, e gli altri $k - a - 1$ in $M$. Un vertice $x \in M$ ha esattamente $c$ vicini in $N$, i vicini comuni di $v$ e $x$. Quindi il numero di archi è $k(k - a - 1) = (n - k - 1)c$.
:::

::: lean thm:srg-parameter-relation
:::

::: figure fig:srg-double-count {fig=d3-srg-double-count width=0.55}
Il doppio conteggio del @thm:srg-parameter-relation per il grafo di Petersen. Ciascuno dei $k = 3$ vicini di $v$ ha $k - a - 1 = 2$ archi verso gli altri sei vertici, e ciascuno di questi ha $c = 1$ arco verso l'alto. Quindi $3 \cdot 2 = 6 \cdot 1$.
:::

Quindi $n = 1 + k + k(k - a - 1)/c$ quando $c > 0$, e tre parametri determinano il quarto.

## Un test

La funzione `Parameters` in `examples/D3/srg` verifica se un grafo è fortemente regolare. Conta i vicini comuni di ogni coppia di vertici e ricorda il primo conteggio di ciascun tipo:

```go file=examples/D3/srg/srg.go region=parameters
for u := 0; u < n; u++ {
    if g.Degree(u) != p.K {
        return p, false
    }
    for v := u + 1; v < n; v++ {
        common := 0
        for w := 0; w < n; w++ {
            common += m[u][w] * m[v][w]
        }
        x := &p.C // the slot for this pair: a if u and v are adjacent, c if not
        if m[u][v] == 1 {
            x = &p.A
        }
        if *x >= 0 && *x != common {
            return p, false
        }
        *x = common
    }
}
```

Questo richiede un tempo proporzionale a $n^3$. I test lo eseguono sugli esempi di questa sezione e sui loro complementi, e confrontano il risultato con la @prop:srg-complement.

::: check chk:srg-definition
1. $K_{3,3}$ è fortemente regolare? Se sì, trova i suoi parametri.
2. Trova i parametri del complemento di $C_5$. Quale grafo è?
3. Un grafo fortemente regolare ha $k = 4$, $a = 1$ e $c = 2$. Trova $n$.
:::
