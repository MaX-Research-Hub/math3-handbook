---
title: Gruppi abeliani in pratica
source: content/A3-groups/08-abelian-groups/06-fab-applications.md
source_hash: "44562334"
translator: agent
reviewed_by: ""
---

Ogni elemento invertibile modulo 7 è una potenza di 3:
$$ 3^1 = 3, \quad 3^2 = 2, \quad 3^3 = 6, \quad 3^4 = 4, \quad 3^5 = 5, \quad 3^6 = 1 \pmod 7 . $$
Quindi $U(7)$ è ciclico di ordine 6. Modulo 8 ogni elemento invertibile $u$ soddisfa $u^2 = 1$, poiché $1^2 = 1$, $3^2 = 9$, $5^2 = 25$ e $7^2 = 49$ sono tutti congrui a $1$ modulo 8. Quindi $U(8)$ non è ciclico, e $U(8) \cong \mathbb{Z}/2 \times \mathbb{Z}/2$. Questa sezione determina la struttura di ogni gruppo $U(n)$. Lo strumento principale è l'ordine massimo di un elemento.

## L'esponente

::: definition def:fab-exponent (Esponente)
L'**esponente** di un gruppo finito $G$ è il più piccolo intero $m \geq 1$ tale che $g^m = e$ per ogni $g \in G$. In notazione additiva la condizione è $mg = 0$.
:::

L'esponente è il minimo comune multiplo degli ordini degli elementi, poiché $g^m = e$ esattamente quando l'ordine di $g$ divide $m$ (@prop:grp-order-divides). Per il teorema di Lagrange (@thm:cos-lagrange) ogni ordine divide $|G|$, quindi l'esponente divide $|G|$. L'esponente di $S_3$ è $\operatorname{lcm}(1, 2, 3) = 6 = |S_3|$, ma $S_3$ non ha alcun elemento di ordine 6. Per i gruppi abeliani questo non può accadere.

::: proposition prop:fab-exponent-element (L'esponente è un ordine)
Sia $G$ un gruppo abeliano finito con fattori invarianti $d_1 \mid \dots \mid d_t$. Allora l'esponente di $G$ è $d_t$, e $G$ ha un elemento di ordine $d_t$. Quindi $G$ è ciclico esattamente quando il suo esponente è $|G|$.
:::

::: proof
Scriviamo $G = \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$. Ciascun $d_i$ divide $d_t$, quindi $d_t g = 0$ per ogni $g$, e l'esponente divide $d_t$. L'elemento $(0, \dots, 0, 1)$ ha ordine $d_t$, quindi l'esponente è $d_t$. Il gruppo è ciclico quando ha un elemento di ordine $|G|$, cioè quando $d_t = |G|$.
:::

L'@exr:fab-exponent-element fornisce una seconda dimostrazione, che non usa il teorema di struttura.

## Gruppi finiti di elementi invertibili in un campo

I gruppi $U(p)$ per un primo $p$ sono gli elementi non nulli del campo $\mathbb{Z}/p$ rispetto alla moltiplicazione. Usiamo un fatto sui polinomi a coefficienti in un campo $F$: un polinomio di grado $e \geq 1$ a coefficienti in $F$ ha al più $e$ radici in $F$.

::: proposition prop:fab-field-cyclic (I sottogruppi finiti di un campo sono ciclici)
Sia $F$ un campo e sia $H$ un sottogruppo finito del gruppo $F^\times$ degli elementi non nulli di $F$ rispetto alla moltiplicazione. Allora $H$ è ciclico. In particolare $U(p)$ è ciclico per ogni primo $p$.
:::

::: proof
Il gruppo $H$ è abeliano. Sia $e$ il suo esponente. Ogni $h \in H$ soddisfa $h^e = 1$, quindi è una radice di $x^e - 1$. Questo polinomio ha al più $e$ radici, quindi $|H| \leq e$. Poiché $e$ divide $|H|$, si ha $e = |H|$, e $H$ è ciclico per la @prop:fab-exponent-element.
:::

Un generatore di $U(p)$ è detto *radice primitiva* modulo $p$. La dimostrazione mostra che una radice primitiva esiste, ma non ne fornisce una. In pratica si provano $2, 3, \dots$ uno dopo l'altro: $a$ è una radice primitiva esattamente quando $a^{(p-1)/q} \neq 1$ per ogni primo $q$ che divide $p - 1$. Per $p = 7$ i primi sono $2$ e $3$, e $3^3 = 6$ e $3^2 = 2$, quindi $3$ è una radice primitiva, come all'inizio. Il numero $2$ non lo è, poiché $2^3 = 1$.

## I gruppi degli elementi invertibili

Per il @cor:sdp-units-crt, se $n = 2^a p_1^{a_1} \cdots p_k^{a_k}$ con primi dispari distinti $p_i$, allora
$$ U(n) \cong U(2^a) \times U(p_1^{a_1}) \times \dots \times U(p_k^{a_k}) . $$
Quindi basta determinare $U(p^k)$ per potenze di primi. Il gruppo $U(p^k)$ ha $\varphi(p^k) = p^{k-1}(p - 1)$ elementi (@def:euler-phi).

::: proposition prop:fab-units-structure (I gruppi degli elementi invertibili modulo una potenza di un primo)
1. Se $p$ è un primo dispari e $k \geq 1$, allora $U(p^k)$ è ciclico di ordine $p^{k-1}(p - 1)$.
2. $U(2)$ è banale e $U(4) \cong \mathbb{Z}/2$. Per $k \geq 3$,
   $$ U(2^k) = \langle -1 \rangle \times \langle 5 \rangle \cong \mathbb{Z}/2 \times \mathbb{Z}/2^{k-2} . $$
:::

La dimostrazione del punto 1 richiede l'ordine di $1 + p$.

::: lemma lem:fab-one-plus-p (Potenze di $1 + p$)
Sia $p$ un primo dispari. Per ogni $j \geq 0$,
$$ (1 + p)^{p^j} \equiv 1 + p^{j+1} \pmod{p^{j+2}} . $$
:::

::: proof
Per $j = 0$ entrambi i membri sono $1 + p$. Supponiamo che $(1 + p)^{p^j} = 1 + p^{j+1} u$ con $u \equiv 1 \pmod p$. Eleviamo entrambi i membri alla potenza $p$ mediante il teorema binomiale:
$$ (1 + p^{j+1} u)^p = 1 + p \cdot p^{j+1} u + \binom{p}{2} p^{2j+2} u^2 + \dots + p^{p(j+1)} u^p . $$
Poiché $p$ è dispari, $p$ divide $\binom{p}{2} = p(p-1)/2$, quindi il terzo termine è divisibile per $p^{2j+3}$. I termini successivi sono divisibili per $p^{3j+3}$. Entrambi gli esponenti sono almeno $j + 3$. Quindi la potenza è $1 + p^{j+2} u$ modulo $p^{j+3}$, e $p^{j+2} u \equiv p^{j+2}$ modulo $p^{j+3}$, poiché $u \equiv 1 \pmod p$.
:::

::: proof
Dimostrazione della @prop:fab-units-structure. Parte 1. Se $k = 1$, questo è il contenuto della @prop:fab-field-cyclic. Sia $k \geq 2$. Per il @lem:fab-one-plus-p con $j = k - 1$, $(1 + p)^{p^{k-1}} \equiv 1 \pmod{p^k}$, e con $j = k - 2$, $(1 + p)^{p^{k-2}} \equiv 1 + p^{k-1} \not\equiv 1 \pmod{p^k}$. Quindi l'ordine di $1 + p$ in $U(p^k)$ divide $p^{k-1}$ ma non divide $p^{k-2}$. È $p^{k-1}$.

Sia $g$ una radice primitiva modulo $p$ e sia $m$ l'ordine di $g$ in $U(p^k)$. Se $g^m \equiv 1 \pmod{p^k}$, allora lo stesso vale modulo $p$, quindi $p - 1$ divide $m$. Per la @prop:grp-order-of-power, $h = g^{m/(p-1)}$ ha ordine $p - 1$ in $U(p^k)$. Gli ordini $p - 1$ e $p^{k-1}$ di $h$ e $1 + p$ sono primi tra loro, e $U(p^k)$ è abeliano, quindi $h(1 + p)$ ha ordine $p^{k-1}(p - 1)$ (@prop:sdp-order-lcm). Questo è $|U(p^k)|$, quindi $U(p^k)$ è ciclico.

Parte 2. $U(2) = \{1\}$ e $U(4) = \{1, 3\}$. Per $k \geq 3$, l'@exr:fab-units-two mostra che $5$ ha ordine $2^{k-2}$ modulo $2^k$. Ogni potenza di $5$ è congrua a $1$ modulo 4, e ci sono esattamente $2^{k-2}$ classi modulo $2^k$ che sono congrue a $1$ modulo 4. Quindi $\langle 5 \rangle$ è l'insieme di queste classi. L'elemento invertibile $-1$ è congruo a $3$ modulo 4, quindi $\langle -1 \rangle \cap \langle 5 \rangle = \{1\}$. I due sottogruppi hanno $2 \cdot 2^{k-2} = 2^{k-1} = |U(2^k)|$ prodotti, e $U(2^k)$ è abeliano. Per il @thm:sdp-internal-direct, $U(2^k)$ è il loro prodotto diretto interno.
:::

::: corollary cor:fab-units-cyclic (Quando $U(n)$ è ciclico?)
Il gruppo $U(n)$ è ciclico esattamente quando $n$ è $1$, $2$, $4$, $p^k$ oppure $2p^k$ per un primo dispari $p$ e $k \geq 1$.
:::

::: proof
Per questi valori di $n$ il gruppo è ciclico per la @prop:fab-units-structure, poiché $U(2p^k) \cong U(2) \times U(p^k) \cong U(p^k)$. Un gruppo ciclico ha al più un elemento di ordine 2. Se $n$ non è nell'elenco, allora o $8$ divide $n$, oppure $n = m_1 m_2$ con $m_1, m_2 \geq 3$ primi tra loro. Nel primo caso $U(2^a)$ con $a \geq 3$ è un fattore, e ha tre elementi di ordine 2. Nel secondo caso $U(n) \cong U(m_1) \times U(m_2)$, e $-1$ è un elemento di ordine 2 in ciascun fattore, poiché $m_i \geq 3$. Se $x$ e $y$ hanno ordine 2, allora $(x, 1)$, $(1, y)$ e $(x, y)$ sono tre elementi di ordine 2 nel prodotto. In entrambi i casi $U(n)$ non è ciclico.
:::

La @fig:fab-units evidenzia i numeri $n \leq 60$ per cui $U(n)$ è ciclico. Diventano sempre più radi al crescere di $n$, poiché la maggior parte dei numeri grandi $n$ è prodotto di due fattori primi tra loro entrambi almeno 3.

::: figure fig:fab-units {fig=a3-fab-units width=0.8}
I numeri $n \leq 60$. La casella di $n$ è evidenziata quando $U(n)$ è ciclico, cioè quando $n$ è $1$, $2$, $4$, $p^k$ oppure $2p^k$ per un primo dispari $p$.
:::

::: example ex:fab-units (Gruppi degli elementi invertibili)
1. $U(72) \cong U(8) \times U(9) \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \times \mathbb{Z}/6$. I divisori elementari sono $2, 2, 2, 3$, i fattori invarianti sono $2, 2, 6$, e l'esponente è $6$. Quindi $u^6 \equiv 1 \pmod{72}$ per ogni $u$ primo con 72, il che è più forte del teorema di Eulero $u^{24} \equiv 1$.
2. $U(100) \cong U(4) \times U(25) \cong \mathbb{Z}/2 \times \mathbb{Z}/20$, con esponente 20. Quindi $u^{20} \equiv 1 \pmod{100}$ per $u$ primo con 10, e le ultime due cifre di $u^{20}$ sono $01$.
3. $U(54) \cong U(2) \times U(27)$ è ciclico di ordine 18. Si può verificare che $5$ lo genera.
:::

Il teorema di Eulero (@prop:euler-theorem) afferma che $u^{\varphi(n)} \equiv 1 \pmod n$. Gli esempi mostrano che l'esponente di $U(n)$, spesso molto più piccolo di $\varphi(n)$, funziona altrettanto bene. L'esponente di $U(n)$ è detto funzione di Carmichael di $n$.

::: check chk:fab-applications
1. Trova l'esponente di $\mathbb{Z}/4 \times \mathbb{Z}/6 \times \mathbb{Z}/10$ e un elemento di quell'ordine.
2. Dimostra che $2$ è una radice primitiva modulo 11.
3. Scrivi $U(45)$ e $U(50)$ come prodotti di gruppi ciclici e stabilisci quale dei due è ciclico.
:::
