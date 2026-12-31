---
title: Quali moduli hanno radici primitive
source: content/T1-elementary-number-theory/02-primitive-roots/04-ord-which-n.md
source_hash: "a1813754"
translator: agent
reviewed_by: ""
---

La @fig:ord-orders-table mostra le radici primitive modulo 9 e 18, e modulo 2 e 4, ma nessuna modulo 8, 12, 15, 16 e 20. Questa sezione spiega lo schema. Passiamo da un primo $p$ alle sue potenze $p^k$, poi a $2p^k$, e infine mostriamo che nessun altro modulo ha una radice primitiva.

## Da p alle sue potenze

Il passo da $p$ a $p^k$ si basa su un calcolo con la formula del binomio.

::: proposition prop:ord-lift-step (Elevare a potenza $p$ un numero 1 più un multiplo di una potenza di un primo)
Sia $p$ un primo, $m \geq 1$, e $x = 1 + p^m u$ con $p \nmid u$. Se $p$ è dispari, oppure se $p = 2$ e $m \geq 2$, allora $x^p = 1 + p^{m+1} u'$ con $p \nmid u'$.
:::

::: proof
Per la formula del binomio,
$$
x^p = 1 + p \cdot p^m u + \binom{p}{2} p^{2m} u^2 + \sum_{i=3}^{p} \binom{p}{i} p^{im} u^i.
$$
Il secondo termine è $p^{m+1} u$. Per $p$ dispari, $p$ divide $\binom{p}{2}$, quindi il terzo termine è divisibile per $p^{2m+1}$, e $2m + 1 \geq m + 2$. I termini con $i \geq 3$ sono divisibili per $p^{3m}$, e $3m \geq m + 2$. Quindi $x^p = 1 + p^{m+1}(u + pt)$ per un intero $t$, e $p \nmid u + pt$. Per $p = 2$ la somma è $x^2 = 1 + 2^{m+1} u + 2^{2m} u^2 = 1 + 2^{m+1}(u + 2^{m-1} u^2)$, e $u + 2^{m-1} u^2$ è dispari quando $u$ è dispari e $m \geq 2$.
:::

::: proposition prop:ord-lift-prime-power (Radici primitive modulo potenze di primi dispari)
Sia $p$ un primo dispari e $g$ una radice primitiva modulo $p$.

1. Se $g^{p-1} \not\equiv 1 \pmod{p^2}$, allora $g$ è una radice primitiva modulo $p^k$ per ogni $k \geq 1$.
2. Se $g^{p-1} \equiv 1 \pmod{p^2}$, allora $g + p$ è una radice primitiva modulo $p$ con $(g + p)^{p-1} \not\equiv 1 \pmod{p^2}$.

Quindi $p^k$ ha una radice primitiva per ogni $k \geq 1$.
:::

::: proof
1. Scrivi $g^{p-1} = 1 + pu$. Allora $p \nmid u$, poiché $g^{p-1} \not\equiv 1 \pmod{p^2}$. Applica la @prop:ord-lift-step $j$ volte: $g^{(p-1)p^j} = 1 + p^{j+1} u_j$ con $p \nmid u_j$. Ora sia $d$ l'ordine di $g$ modulo $p^k$. Da $g^d \equiv 1 \pmod{p^k}$ ottieni $g^d \equiv 1 \pmod p$, quindi $p - 1$ divide $d$. Inoltre $d$ divide $\varphi(p^k) = p^{k-1}(p - 1)$. Quindi $d = (p - 1)p^j$ con $j \leq k - 1$. Ma $g^{(p-1)p^j} \equiv 1 \pmod{p^k}$ richiede $j + 1 \geq k$. Quindi $j = k - 1$, e $d = \varphi(p^k)$.
2. Per la formula del binomio, $(g + p)^{p-1} \equiv g^{p-1} + (p - 1) g^{p-2} p \equiv 1 - p g^{p-2} \pmod{p^2}$, e $p g^{p-2} \not\equiv 0 \pmod{p^2}$, poiché $p \nmid g$. La classe di $g + p$ modulo $p$ è quella di $g$, quindi è una radice primitiva modulo $p$.
:::

::: pitfall pit:ord-lift-fails (Una radice primitiva modulo p può non essere primitiva modulo il suo quadrato)
Il caso della parte 2 si verifica, ma raramente. Il numero 10 è una radice primitiva modulo 487 e inoltre $10^{486} \equiv 1 \pmod{487^2}$. Quindi 10 ha ordine 486 modulo $487^2$, non $\varphi(487^2) = 486 \cdot 487$, mentre $10 + 487 = 497$ è una radice primitiva modulo ogni potenza di 487. Per la base 2, gli unici primi minori di $10^{15}$ tali che $2^{p-1} \equiv 1 \pmod{p^2}$ sono 1093 e 3511.
:::

Per $2p^k$, osserva che $\varphi(2p^k) = \varphi(p^k)$. Sia $g$ una radice primitiva modulo $p^k$, e sia $h$ il dispari tra $g$ e $g + p^k$. Allora $h$ è invertibile modulo $2p^k$, e $\operatorname{ord}_{2p^k}(h) = \operatorname{lcm}(\operatorname{ord}_2(h), \operatorname{ord}_{p^k}(h)) = \operatorname{lcm}(1, \varphi(p^k)) = \varphi(2p^k)$. Quindi $h$ è una radice primitiva modulo $2p^k$. Per esempio 2 è una radice primitiva modulo 9, quindi $2 + 9 = 11$ è una radice primitiva modulo 18.

## Le potenze di 2

Modulo 2 l'elemento invertibile 1 è una radice primitiva, e modulo 4 l'elemento invertibile 3 lo è. Da 8 in poi, nessun elemento invertibile lo è.

::: proposition prop:ord-two-power (Gli elementi invertibili modulo una potenza di 2)
Sia $k \geq 3$. Ogni $a$ dispari soddisfa $a^{2^{k-2}} \equiv 1 \pmod{2^k}$, e 5 ha ordine $2^{k-2}$ modulo $2^k$. Ogni elemento invertibile modulo $2^k$ è congruente a esattamente uno tra i numeri $\pm 5^j$ con $0 \leq j < 2^{k-2}$. In particolare $2^k$ non ha radici primitive.
:::

::: proof
Per $a$ dispari, $a^2 - 1 = (a - 1)(a + 1)$ è il prodotto di due numeri pari consecutivi, quindi $8 \mid a^2 - 1$. Se $x \equiv 1 \pmod{2^m}$ con $m \geq 1$, allora $x^2 - 1 = (x - 1)(x + 1)$ e $x + 1$ è pari, quindi $x^2 \equiv 1 \pmod{2^{m+1}}$. Partendo da $a^2 \equiv 1 \pmod 8$ ed elevando al quadrato $k - 3$ volte ottieni $a^{2^{k-2}} \equiv 1 \pmod{2^k}$.

Ora $5 = 1 + 2^2 \cdot 1$, e la @prop:ord-lift-step con $p = 2$ dà $5^{2^j} = 1 + 2^{j+2} u_j$ con $u_j$ dispari. Quindi $5^{2^{k-3}} \not\equiv 1 \pmod{2^k}$. L'ordine di 5 divide $2^{k-2}$ ma non $2^{k-3}$, quindi è $2^{k-2}$.

Le $2^{k-2}$ potenze $5^j$ con $0 \leq j < 2^{k-2}$ sono tutte distinte per la @prop:ord-divides, e sono tutte $\equiv 1 \pmod 4$. Anche le loro opposte sono tutte distinte, e sono tutte $\equiv 3 \pmod 4$. Questi sono $2^{k-1} = \varphi(2^k)$ elementi invertibili distinti, quindi sono tutti gli elementi invertibili. L'ordine massimo è $2^{k-2} < \varphi(2^k)$.
:::

La @fig:ord-power-cycles mostra il caso $k = 4$. Modulo 16, le potenze di 5 sono 1, 5, 9, 13, e le loro opposte 15, 11, 7, 3 danno gli altri elementi invertibili.

::: figure fig:ord-power-cycles {fig=t1-ord-power-cycles width=0.45}
Gli otto elementi invertibili modulo 16. Le potenze di 3 (blu) sono 1, 3, 9, 11, e le potenze di 5 (arancione) sono 1, 5, 9, 13. Tutti e due i cicli hanno lunghezza 4, metà di $\varphi(16) = 8$, e nessun elemento invertibile ha ordine 8.
:::

## Il teorema principale

::: theorem thm:ord-which-n (Quali moduli hanno radici primitive)
Sia $n \geq 2$. Esiste una radice primitiva modulo $n$ se e solo se $n$ è 2, 4, $p^k$ o $2p^k$, per un primo dispari $p$ e $k \geq 1$.
:::

::: proof
Per 2 e 4 abbiamo le radici primitive 1 e 3, e per $p^k$ e $2p^k$ abbiamo mostrato che una radice primitiva esiste. Ogni altro $n \geq 2$ è $2^k$ con $k \geq 3$, che non ne ha nessuna per la @prop:ord-two-power, oppure è un prodotto $n = m_1 m_2$ con $\gcd(m_1, m_2) = 1$, $m_1 > 2$ e $m_2 > 2$. Infatti una scomposizione di questo tipo esiste quando $n$ ha due fattori primi dispari, oppure quando $4 \mid n$ e $n$ ha un fattore primo dispari.

Nel secondo caso $\varphi(m_1)$ e $\varphi(m_2)$ sono tutti e due pari, poiché $\varphi(m)$ è pari per ogni $m > 2$. Sia $L = \operatorname{lcm}(\varphi(m_1), \varphi(m_2))$. I due numeri $\varphi(m_i)$ sono pari, quindi $L \leq \varphi(m_1)\varphi(m_2)/2 < \varphi(n)$. Per ogni elemento invertibile $a$ modulo $n$, il teorema di Eulero dà $a^L \equiv 1$ modulo $m_1$ e modulo $m_2$, quindi modulo $n$. Quindi ogni ordine è al più $L < \varphi(n)$.
:::

I moduli fino a 20 che non hanno radici primitive sono 8, 12, 15, 16 e 20, come mostra la @fig:ord-orders-table. Modulo 15, per esempio, $L = \operatorname{lcm}(2, 4) = 4$, e ogni elemento invertibile soddisfa $a^4 \equiv 1$.

::: check chk:ord-which-n
1. Quali tra 18, 25, 28, 50, 54 e 100 hanno una radice primitiva?
2. 2 è una radice primitiva modulo 3. È una radice primitiva anche modulo 9 e modulo 27?
3. Scrivi 7 modulo 16 nella forma $\pm 5^j$.
:::
