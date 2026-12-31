---
title: Il teorema di Mantel
source: content/D3-graph-theory/08-turan/01-tur-mantel.md
source_hash: "f90e15ce"
translator: agent
reviewed_by: ""
---

Un grafo senza triangoli può comunque avere molti archi: il grafo bipartito completo $K_{a,b}$ non ha nessun ciclo dispari, e ha $ab$ archi. Questa sezione mostra che nessun grafo senza triangoli fa meglio del migliore dei $K_{a,b}$.

## Numeri estremali

::: definition def:tur-extremal-number (Numero estremale)
Sia $H$ un grafo. Un grafo $G$ è [privo di $H$]{.idx} se nessun sottografo di $G$ è isomorfo a $H$. Il **numero estremale** $\operatorname{ex}(n, H)$ è il numero massimo di archi di un grafo privo di $H$ con $n$ vertici. Un grafo privo di $H$ con $n$ vertici con $\operatorname{ex}(n, H)$ archi è un [grafo estremale]{.idx} per $H$.
:::

::: lean def:tur-extremal-number
:::

Qui «sottografo» non significa sottografo indotto. Un grafo contiene $C_4$ se ha quattro vertici $a, b, c, d$ con gli archi $ab$, $bc$, $cd$, $da$, che $ac$ e $bd$ siano o no archi anche loro. Ogni grafo con $n$ vertici ha al più $\binom{n}{2}$ archi, quindi $\operatorname{ex}(n, H) \le \binom{n}{2}$, con uguaglianza quando $H$ ha più di $n$ vertici.

## Tre dimostrazioni

::: theorem thm:tur-mantel (Teorema di Mantel)
Un grafo con $n$ vertici senza triangoli ha al più $\lfloor n^2/4 \rfloor$ archi. L'unico grafo senza triangoli con $\lfloor n^2/4 \rfloor$ archi è $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$. Quindi $\operatorname{ex}(n, K_3) = \lfloor n^2/4 \rfloor$.
:::

::: lean thm:tur-mantel
:::

La prima dimostrazione guarda i due estremi di un arco. Se $uv$ è un arco di un grafo senza triangoli, nessun vertice è adiacente sia a $u$ sia a $v$, come mostra la @fig:tur-mantel. Quindi gli intorni $N(u)$ e $N(v)$ sono disgiunti, e $\deg u + \deg v \le n$.

::: figure fig:tur-mantel {fig=d3-tur-mantel width=0.62}
Un arco $uv$ in un grafo senza triangoli. Gli intorni di $u$ e $v$ sono insiemi di vertici disgiunti, quindi $\deg u + \deg v \le n$. Qui $\deg u + \deg v = 4 + 5 = 9$ e $n = 10$.
:::

::: proof
**Prima dimostrazione, per induzione su $n$.** Per $n \le 2$ la stima vale. Sia $n \ge 3$ e sia $G$ senza triangoli. Se $G$ non ha archi, non c'è nulla da dimostrare. Altrimenti prendi un arco $uv$. Il grafo $G - u - v$ non ha triangoli e ha $n - 2$ vertici, quindi ha al più $(n-2)^2/4$ archi. Gli archi incidenti in $u$ o $v$ sono $\deg u + \deg v - 1 \le n - 1$. Quindi
$$ e(G) \le \frac{(n-2)^2}{4} + n - 1 = \frac{n^2}{4} . $$
Poiché $e(G)$ è un intero, $e(G) \le \lfloor n^2/4 \rfloor$.

**Seconda dimostrazione, con l'insieme indipendente massimo.** Sia $A$ un insieme indipendente di $G$ di dimensione massima $\alpha$, e sia $B$ l'insieme degli altri $n - \alpha$ vertici. Per ogni vertice $v$, l'insieme $N(v)$ è indipendente, perché un arco interno a $N(v)$ chiuderebbe un triangolo con $v$. Quindi $\deg v \le \alpha$. Nessun arco ha entrambi gli estremi in $A$, quindi ogni arco ha un estremo in $B$, e
$$ e(G) \le \sum_{v \in B} \deg v \le (n - \alpha)\, \alpha \le \frac{n^2}{4} . $$ {#eq:tur-mantel-chain}
L'ultimo passo è $(n - 2\alpha)^2 \ge 0$.

Ora supponi $e(G) = \lfloor n^2/4 \rfloor$. Allora $(n - \alpha) \alpha = \lfloor n^2/4 \rfloor$, quindi $\alpha$ è $\lfloor n/2 \rfloor$ oppure $\lceil n/2 \rceil$. La prima disuguaglianza dell'@eq:tur-mantel-chain è un'uguaglianza, quindi nessun arco ha entrambi gli estremi in $B$. La seconda è un'uguaglianza, quindi ogni vertice di $B$ ha grado $\alpha$ ed è adiacente a tutti i vertici di $A$. Quindi $G$ è il grafo bipartito completo con lati $A$ e $B$.
:::

La terza dimostrazione conta gli archi nei due estremi di ogni arco. Ogni vertice $v$ è estremo di $\deg v$ archi, quindi
$$ \sum_{uv \in E} (\deg u + \deg v) = \sum_{v} (\deg v)^2 . $$ {#eq:tur-square-sum}
Per la disuguaglianza di Cauchy-Schwarz applicata ai vettori $(\deg v)_v$ e $(1, \dots, 1)$, e per il lemma delle strette di mano (@thm:handshake),
$$ \sum_v (\deg v)^2 \ge \frac{1}{n} \Big( \sum_v \deg v \Big)^2 = \frac{4 e(G)^2}{n} . $$ {#eq:tur-cs-degrees}
In un grafo senza triangoli ogni termine del primo membro dell'@eq:tur-square-sum è al più $n$, quindi $4e(G)^2/n \le n \, e(G)$, e $e(G) \le n^2/4$. Lo stesso conteggio dà di più quando il grafo ha triangoli.

## Triangoli oltre la stima

::: proposition prop:tur-triangle-count (Molti archi danno molti triangoli) {lean="none: a long counting argument over the edges"}
Un grafo $G$ con $n$ vertici e $m$ archi ha almeno $\dfrac{m (4m - n^2)}{3n}$ triangoli.
:::

::: proof
Per un arco $uv$, gli insiemi $N(u)$ e $N(v)$ stanno in un insieme di $n$ vertici, quindi hanno in comune almeno $\deg u + \deg v - n$ vertici. Ogni vicino comune $w$ dà il triangolo $uvw$. Somma sugli archi. Ogni triangolo è contato una volta per ciascuno dei suoi tre archi, quindi per l'@eq:tur-square-sum e l'@eq:tur-cs-degrees il numero $T$ di triangoli soddisfa
$$ 3T \ge \sum_{uv \in E} (\deg u + \deg v - n) = \sum_v (\deg v)^2 - mn \ge \frac{4m^2}{n} - mn . $$
:::

Per $n$ pari e $m = n^2/4 + 1$ la stima dà più di $n/3$ triangoli. Quindi un arco in più rispetto alla stima di Mantel obbliga ad avere molti triangoli, non uno. Il valore vero è $n/2$: Rademacher dimostrò che un grafo con $\lfloor n^2/4 \rfloor + 1$ archi ha almeno $\lfloor n/2 \rfloor$ triangoli, e $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$ con un arco in più mostra che questo è ottimale (@exr:tur-triangle-count).

::: check chk:tur-mantel
1. Trova $\operatorname{ex}(5, K_3)$ e il grafo estremale.
2. Dove la seconda dimostrazione usa che $G$ non ha triangoli?
3. Un grafo ha 6 vertici e 10 archi. Dimostra che ha almeno tre triangoli.
:::
