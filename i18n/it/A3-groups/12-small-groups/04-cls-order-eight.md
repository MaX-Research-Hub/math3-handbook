---
title: Ordine 8
source: content/A3-groups/12-small-groups/04-cls-order-eight.md
source_hash: "6b05b229"
translator: agent
reviewed_by: ""
---

L'ordine 8 è il primo ordine con un gruppo non abeliano e non diedrale. La @fig:cls-profiles-eight mostra i profili dei cinque gruppi che conosci. Sono tutti diversi, quindi a due a due questi cinque gruppi non sono isomorfi. Questa sezione dimostra che ogni gruppo di ordine 8 è uno di essi.

::: figure fig:cls-profiles-eight {fig=a3-cls-profiles-eight width=0.95}
I profili degli ordini dei cinque gruppi di ordine 8. Ogni barra conta gli elementi di ordine $d = 1, 2, 4, 8$. I grafici blu sono gruppi abeliani e quelli arancioni non lo sono. Il numero di elementi di ordine 2 è 1, 3, 7, 5 e 1, e i due gruppi con un solo elemento di ordine 2 differiscono negli elementi di ordine 8.
:::

## Il gruppo dei quaternioni

Dei cinque gruppi, $Q_8$ è il meno familiare. I suoi elementi sono $\pm 1$, $\pm i$, $\pm j$ e $\pm k$, con le regole della @def:cos-quaternion. La @fig:cls-q8-units dà un modo per memorizzarle. Mettiamo $i$, $j$ e $k$ su una circonferenza con le frecce $i \to j \to k \to i$. Il prodotto di due di essi nel verso delle frecce è il terzo, e il prodotto contro le frecce è meno il terzo: $ij = k$ e $ji = -k$.

::: figure fig:cls-q8-units {fig=a3-cls-q8-units width=0.9}
Il gruppo dei quaternioni. (a) La regola per i prodotti: $ij = k$, $jk = i$, $ki = j$, e contro le frecce cambia segno. (b) Ciascuno tra $i$, $j$, $k$ genera un sottogruppo ciclico $\{1, u, -1, -u\}$ di ordine 4, disegnato come un rombo $1 \to u \to -1 \to -u \to 1$. Tutti e tre condividono gli elementi $1$ e $-1$.
:::

L'elemento $-1$ è l'unico elemento di ordine 2, e i tre sottogruppi $\langle i \rangle$, $\langle j \rangle$ e $\langle k \rangle$ di ordine 4 lo contengono tutti. Quindi $Q_8$ ha sei sottogruppi: $\{1\}$, $\{\pm 1\}$, i tre di ordine 4 e $Q_8$. Ciascuno di essi è normale, benché $Q_8$ non sia abeliano: un sottogruppo di ordine 4 ha indice 2, e $\{\pm 1\}$ è il centro.

## La classificazione

::: theorem thm:cls-order-eight (Gruppi di ordine 8)
Ogni gruppo di ordine 8 è isomorfo a esattamente uno tra
$$ \mathbb{Z}/8, \qquad \mathbb{Z}/4 \times \mathbb{Z}/2, \qquad \mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2, \qquad D_4, \qquad Q_8 . $$
:::

::: proof
I cinque gruppi hanno i profili
$$ 1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4, \quad 1{:}1 \ 2{:}3 \ 4{:}4, \quad 1{:}1 \ 2{:}7, \quad 1{:}1 \ 2{:}5 \ 4{:}2, \quad 1{:}1 \ 2{:}1 \ 4{:}6 , $$
che sono tutti diversi, quindi a due a due i gruppi non sono isomorfi. Resta da dimostrare che ogni gruppo $G$ di ordine 8 è isomorfo a uno di essi.

Se $G$ è abeliano, allora per la @prop:fab-count-p-power è uno dei $p(3) = 3$ gruppi abeliani $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$ e $(\mathbb{Z}/2)^3$, uno per ciascuna delle partizioni $3$, $2 + 1$ e $1 + 1 + 1$.

Sia $G$ non abeliano. Allora $G$ non ha elementi di ordine 8, perché genererebbero $G$. Non ogni elemento soddisfa $g^2 = e$, altrimenti $G$ sarebbe abeliano (@exr:grp-exponent-two). Per il teorema di Lagrange gli ordini sono 1, 2 o 4, quindi esiste un elemento $x$ di ordine 4. Sia $N = \langle x \rangle$. Ha indice 2, quindi è normale. Prendiamo un qualsiasi $y \notin N$. Allora $G = N \cup N y$, e ogni elemento è $x^m y^n$ con $0 \leq m < 4$ e $0 \leq n \leq 1$.

Poiché $N$ è normale, $y x y^{-1}$ sta in $N$, e ha ordine 4, quindi è $x$ oppure $x^3$. Se fosse $x$, allora $y$ commuterebbe con $x$ e $G$ sarebbe abeliano, poiché $x$ e $y$ lo generano. Quindi $y x y^{-1} = x^{-1}$, cioè $y x = x^{-1} y$.

Per il @lem:cos-index-two-squares, $y^2 \in N$. L'elemento $y^2$ commuta con $y$, quindi $y y^2 y^{-1} = y^2$. Ma il coniugio per $y$ inverte ogni elemento di $N$, quindi $y^2 = y^{-2}$, e $y^4 = e$. Gli elementi di $N$ uguali al proprio inverso sono $e$ e $x^2$. Quindi ci sono due casi.

1. *$y^2 = e$.* Le regole $x^4 = e$, $y^2 = e$ e $y x = x^{-1} y$ danno il prodotto di due elementi qualsiasi $x^m y^n$ nella forma $x^{m'} y^{n'}$. Gli elementi $r$ e $s$ di $D_4$ soddisfano le stesse tre regole (@prop:pres-dihedral). Quindi l'applicazione $x^m y^n \mapsto r^m s^n$ rispetta i prodotti ed è una biiezione, quindi $G \cong D_4$.
2. *$y^2 = x^2$.* Le regole ora sono $x^4 = e$, $y^2 = x^2$ e $y x = x^{-1} y$. In $Q_8$ gli elementi $i$ e $j$ le soddisfano: $i^4 = 1$, $j^2 = -1 = i^2$, e $j i = -k = i^{-1} j$, poiché $i^{-1} j = -ij = -k$. Come nel caso 1, $x^m y^n \mapsto i^m j^n$ è un isomorfismo, e $G \cong Q_8$.
:::

La dimostrazione riduce un gruppo di ordine 8 ad alcune relazioni tra due generatori. Il caso 1 è la presentazione $\langle x, y \mid x^4, y^2, (yx)^2 \rangle$ di $D_4$, e il caso 2 è la presentazione di $Q_8$ nell'@exr:pres-quaternion. Il passo che impone $y^2 \in \{e, x^2\}$ usa solo il fatto che il coniugio per $y$ inverte $N$.

## Sottogruppi

I cinque gruppi differiscono anche nei sottogruppi, e la @fig:cls-lattices-eight li disegna. Il gruppo ciclico $\mathbb{Z}/8$ ha un sottogruppo per ciascun ordine 1, 2, 4, 8 (@thm:cos-cyclic-subgroups). Il gruppo $(\mathbb{Z}/2)^3$ ne ha il maggior numero. Ciascuno dei suoi sette elementi di ordine 2 dà un sottogruppo di ordine 2, e i sottogruppi di ordine 4 sono i sette piani dello spazio vettoriale $(\mathbb{Z}/2)^3$ sul campo $\mathbb{Z}/2$.

::: figure fig:cls-lattices-eight {fig=a3-cls-lattices-eight width=0.95}
I sottogruppi dei cinque gruppi di ordine 8, in righe per ordine 1, 2, 4, 8. Un segmento unisce due sottogruppi quando uno ha indice 2 nell'altro. I numeri di sottogruppi sono 4, 8, 16, 10 e 6. Il gruppo banale e il gruppo intero sono blu.
:::

I numeri di sottogruppi 4, 8, 16, 10, 6 sono di nuovo tutti diversi, quindi danno una seconda conferma che i cinque gruppi non sono isomorfi. Sono più difficili da calcolare a mano rispetto al profilo, e il pacchetto `smallgroups` li conta.

::: check chk:cls-order-eight
1. Trova il profilo degli ordini di $D_4$ dalle otto simmetrie di un quadrato.
2. In $Q_8$, calcola $(i j)^2$, $i j i^{-1}$ e $k j$.
3. Il gruppo $U(24)$ ha ordine 8. Dimostra che $x^2 = 1$ per ogni $x$ in esso, e di' quale gruppo è.
:::
