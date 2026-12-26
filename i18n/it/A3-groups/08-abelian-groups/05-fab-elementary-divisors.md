---
title: Divisori elementari
source: content/A3-groups/08-abelian-groups/05-fab-elementary-divisors.md
source_hash: "84907000"
translator: agent
reviewed_by: ""
---

I fattori invarianti scrivono un gruppo abeliano finito con il minor numero possibile di fattori ciclici. Esiste una seconda forma normale con il maggior numero possibile di fattori. Deriva dal teorema cinese dei resti nella forma del @thm:sdp-crt: $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ quando $\gcd(m, n) = 1$. Il pannello sinistro della @fig:fab-crt-grid mostra $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$: i multipli $k(1, 1)$ visitano ogni casella della griglia. Nel pannello destro lo stesso percorso in $\mathbb{Z}/2 \times \mathbb{Z}/6$ ritorna al punto di partenza dopo 6 passi, poiché $\gcd(2, 6) = 2$, e questo gruppo non è ciclico.

::: figure fig:fab-crt-grid {fig=a3-fab-crt-grid width=0.85}
I multipli $k(1, 1)$ per $k = 0, 1, 2, \dots$, scritti nella casella $(k \bmod m, k \bmod n)$. (a) In $\mathbb{Z}/4 \times \mathbb{Z}/3$ riempiono tutte le 12 caselle, quindi il gruppo è ciclico. (b) In $\mathbb{Z}/2 \times \mathbb{Z}/6$ riempiono solo 6 caselle.
:::

## Fattorizzazione per primi

Sia $d = p_1^{a_1} \cdots p_k^{a_k}$ la scomposizione di $d \geq 2$ in primi distinti (@thm:fundamental-theorem-arithmetic). Le potenze di primi $p_i^{a_i}$ sono a due a due prime tra loro, quindi applicando $k - 1$ volte il @thm:sdp-crt si ottiene
$$ \mathbb{Z}/d \cong \mathbb{Z}/p_1^{a_1} \times \dots \times \mathbb{Z}/p_k^{a_k} . $$
Per esempio, $\mathbb{Z}/360 \cong \mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$. Se scomponiamo ogni fattore invariante in questo modo, otteniamo la seguente forma.

::: corollary cor:fab-elementary (Fattori a potenza di primo)
Ogni gruppo abeliano finito è isomorfo a un prodotto di gruppi ciclici di ordine potenza di primo,
$$ G \cong \mathbb{Z}/p_1^{a_1} \times \dots \times \mathbb{Z}/p_k^{a_k} , $$
dove i primi $p_i$ possono ripetersi. L'elenco delle potenze di primi $p_i^{a_i}$ è determinato da $G$, a meno dell'ordine.
:::

::: proof
Scomponi ogni fattore $\mathbb{Z}/d_j$ del @thm:fab-structure come sopra. L'unicità è data dal @thm:fab-uniqueness qui sotto.
:::

::: definition def:fab-elementary-divisors (Divisori elementari)
Le potenze di primi $p_1^{a_1}, \dots, p_k^{a_k}$ del @cor:fab-elementary, elencate con le loro ripetizioni, sono i **divisori elementari** di $G$.
:::

Per un primo $p$, gli elementi di $G$ il cui ordine è una potenza di $p$ formano il prodotto dei fattori $\mathbb{Z}/p_i^{a_i}$ con $p_i = p$. L'ordine di questo sottogruppo è la massima potenza di $p$ che divide $|G|$, quindi il sottogruppo è il $p$-sottogruppo di Sylow di $G$, ed è unico poiché $G$ è abeliano. Quindi un gruppo abeliano finito è il prodotto dei suoi sottogruppi di Sylow, ed è sufficiente studiare i gruppi abeliani di ordine potenza di primo.

## Da una forma all'altra

Dai fattori invarianti ai divisori elementari, scomponi ogni fattore invariante in potenze di primi. I fattori invarianti $2, 6, 12$ danno
$$ \mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}/12 \cong \mathbb{Z}/2 \times (\mathbb{Z}/2 \times \mathbb{Z}/3) \times (\mathbb{Z}/4 \times \mathbb{Z}/3) , $$
con i divisori elementari $2, 2, 4, 3, 3$.

Dai divisori elementari ai fattori invarianti, scrivi le potenze di ogni primo in una riga, dalla più piccola alla più grande, e spingi le righe verso destra. Il prodotto dell'ultima colonna è $d_t$, il prodotto della colonna precedente è $d_{t-1}$, e così via. Un posto vuoto conta come $1$. Per i divisori elementari $2, 2, 4, 3, 3$ otteniamo

| primo | | | |
| --- | --- | --- | --- |
| 2 | 2 | 2 | 4 |
| 3 | | 3 | 3 |
| prodotto | 2 | 6 | 12 |

e i fattori invarianti $2, 6, 12$ di nuovo. Ogni colonna divide la successiva, poiché ogni riga cresce verso destra. La @fig:fab-two-forms fa questo per i sei gruppi abeliani di ordine 72.

::: figure fig:fab-two-forms {fig=a3-fab-two-forms width=1.0}
I sei gruppi abeliani di ordine $72 = 2^3 \cdot 3^2$. In ogni tabella la riga superiore contiene i divisori elementari che sono potenze di 2, e quella centrale quelli che sono potenze di 3. La riga inferiore contiene i prodotti delle colonne, che sono i fattori invarianti $d_i$.
:::

## Gli elementi annullati da $p^j$

Ora dimostriamo che i divisori elementari sono determinati dal gruppo. L'idea è contare gli elementi. Per un gruppo abeliano $G$ e un intero $m \geq 1$ poniamo
$$ G[m] = \{ g \in G : mg = 0 \} . $$
È un sottogruppo, e un isomorfismo $G \to H$ manda $G[m]$ su $H[m]$. Quindi $|G[m]|$ dipende solo dalla classe di isomorfismo di $G$.

In $\mathbb{Z}/p^a$ un elemento $x$ soddisfa $p^j x = 0$ esattamente quando $p^a$ divide $p^j x$. Per $j \leq a$ questo significa che $p^{a - j}$ divide $x$, e ci sono $p^j$ resti di questo tipo. Per $j \geq a$ ogni $x$ va bene. Quindi
$$ |(\mathbb{Z}/p^a)[p^j]| = p^{\min(a, j)} . $$ {#eq:fab-killed}
In $\mathbb{Z}/q^b$ con un primo $q \neq p$, solo $0$ è annullato da $p^j$, poiché $p^j$ è un elemento invertibile modulo $q^b$.

::: theorem thm:fab-uniqueness (Unicità dei divisori elementari)
Sia $G$ un gruppo abeliano finito con i divisori elementari $p^{a_1}, \dots, p^{a_k}$ per un primo $p$, insieme a divisori elementari che sono potenze di altri primi. Allora per ogni $j \geq 1$
$$ |G[p^j]| = p^{\min(a_1, j) + \dots + \min(a_k, j)} , $$
e il numero di indici $i$ con $a_i \geq j$ è
$$ c_j = \log_p |G[p^j]| - \log_p |G[p^{j-1}]| . $$
Quindi gli esponenti $a_1, \dots, a_k$ sono determinati da $G$, e così pure i divisori elementari e i fattori invarianti.
:::

::: proof
In un prodotto, $(g_1, \dots, g_l)$ è annullato da $p^j$ esattamente quando ogni $g_i$ lo è. Quindi $G[p^j]$ è il prodotto dei sottogruppi $(\mathbb{Z}/q^b)[p^j]$ dei fattori. Per l'@eq:fab-killed e l'osservazione dopo di essa, il suo ordine è $p^{\sum_i \min(a_i, j)}$. Ora $\min(a_i, j) - \min(a_i, j - 1)$ vale $1$ quando $a_i \geq j$ e $0$ altrimenti, il che dà la formula per $c_j$. I numeri $c_1 \geq c_2 \geq \dots$ dipendono solo da $G$. L'esponente $j$ compare tra gli $a_i$ esattamente $c_j - c_{j+1}$ volte. Facendo questo per ogni primo si ottengono tutti i divisori elementari. I fattori invarianti del @thm:fab-structure si scompongono in questi divisori elementari, e la regola della sottosezione precedente li ricostruisce dai divisori elementari. Quindi anche i fattori invarianti sono determinati.
:::

Per esempio, i tre gruppi abeliani di ordine 8 si distinguono per $|G[2]|$:

| $G$ | $\mathbb{Z}/8$ | $\mathbb{Z}/2 \times \mathbb{Z}/4$ | $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$ |
| --- | --- | --- | --- |
| $\lvert G[2] \rvert$ | 2 | 4 | 8 |
| $\lvert G[4] \rvert$ | 4 | 8 | 8 |

## Contare i gruppi abeliani

Una *partizione* di un intero positivo $n$ è un modo di scrivere $n$ come somma $a_1 + \dots + a_k$ di interi positivi con $a_1 \geq a_2 \geq \dots \geq a_k$. Indichiamo con $p(n)$ il numero di partizioni di $n$. Per esempio, $p(4) = 5$, da $4$, $3 + 1$, $2 + 2$, $2 + 1 + 1$ e $1 + 1 + 1 + 1$.

::: proposition prop:fab-count-p-power (Gruppi abeliani di ordine $p^n$)
Sia $p$ un primo. I gruppi abeliani di ordine $p^n$, a meno di isomorfismo, corrispondono alle partizioni di $n$: la partizione $a_1 + \dots + a_k$ dà $\mathbb{Z}/p^{a_1} \times \dots \times \mathbb{Z}/p^{a_k}$. Quindi ce ne sono $p(n)$. Se $n = p_1^{e_1} \cdots p_r^{e_r}$ con primi distinti $p_i$, allora il numero di gruppi abeliani di ordine $n$ è $p(e_1) \cdots p(e_r)$.
:::

::: proof
Per il @cor:fab-elementary, un gruppo abeliano di ordine $p^n$ è un prodotto di gruppi $\mathbb{Z}/p^{a_i}$ con $a_1 + \dots + a_k = n$. Ordinando gli $a_i$ si ottiene una partizione. Per il @thm:fab-uniqueness, partizioni diverse danno gruppi non isomorfi. Per un $n$ generale, il gruppo è il prodotto dei suoi sottogruppi di Sylow, e questi possono essere scelti indipendentemente, un gruppo abeliano di ordine $p_i^{e_i}$ per ogni $i$.
:::

La lettera $p$ ha qui due significati, un primo e il numero di partizioni; l'argomento di $p(\cdot)$ li distingue. La @fig:fab-partitions mostra le sette partizioni di 5 e i gruppi di ordine $p^5$. La @fig:fab-count-orders mostra il conteggio per tutti gli ordini fino a 100. Ogni gruppo abeliano il cui ordine non è divisibile per un quadrato maggiore di 1 è ciclico, e le barre più alte corrispondono a ordini con una grande potenza di un primo.

::: figure fig:fab-partitions {fig=a3-fab-partitions width=1.0}
I sette gruppi abeliani di ordine $p^5$. Una riga di $a$ caselle rappresenta un fattore $\mathbb{Z}/p^a$, e sotto ogni diagramma sono riportati gli ordini dei fattori.
:::

::: figure fig:fab-count-orders {fig=a3-fab-count-orders width=1.0}
Il numero di gruppi abeliani di ordine $n$ per $n = 1, \dots, 100$. Le barre di altezza 1, in grigio, sono i valori di $n$ per cui ogni gruppo abeliano di ordine $n$ è ciclico. La barra più alta è $n = 64 = 2^6$, con $p(6) = 11$ gruppi.
:::

::: example ex:fab-order-72 (I gruppi abeliani di ordine 72)
Poiché $72 = 2^3 \cdot 3^2$, ci sono $p(3) \, p(2) = 3 \cdot 2 = 6$ gruppi abeliani di ordine 72. Le partizioni $3$, $2 + 1$ e $1 + 1 + 1$ danno $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$ e $(\mathbb{Z}/2)^3$, e le partizioni $2$ e $1 + 1$ danno $\mathbb{Z}/9$ e $(\mathbb{Z}/3)^2$. I sei gruppi e i loro fattori invarianti sono:

| divisori elementari | fattori invarianti |
| --- | --- |
| $8, 9$ | $72$ |
| $8, 3, 3$ | $3, 24$ |
| $4, 2, 9$ | $2, 36$ |
| $4, 2, 3, 3$ | $6, 12$ |
| $2, 2, 2, 9$ | $2, 2, 18$ |
| $2, 2, 2, 3, 3$ | $2, 6, 6$ |

La @fig:fab-two-forms mostra le stesse sei conversioni.
:::

::: check chk:fab-elementary-divisors
1. Trova i divisori elementari di $\mathbb{Z}/12 \times \mathbb{Z}/18$, e i suoi fattori invarianti.
2. Quanti gruppi abeliani di ordine 32 esistono? Elencali.
3. $\mathbb{Z}/6 \times \mathbb{Z}/20$ è isomorfo a $\mathbb{Z}/10 \times \mathbb{Z}/12$? È isomorfo a $\mathbb{Z}/2 \times \mathbb{Z}/60$?
:::
