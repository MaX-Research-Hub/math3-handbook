---
title: Il teorema cinese dei resti come applicazione
source: content/T1-elementary-number-theory/01-integers-mod-n/04-zn-crt.md
source_hash: "52557b5e"
translator: agent
reviewed_by: ""
---

F1 ha dimostrato che un sistema $x \equiv a \pmod m$, $x \equiv b \pmod n$ con $\gcd(m, n) = 1$ ha esattamente una soluzione modulo $mn$ (@thm:chinese-remainder). Qui leggiamo il teorema come un'applicazione tra due insiemi di classi e vediamo che l'applicazione conserva somme, prodotti ed elementi invertibili. Così ogni problema modulo $n$ si riduce a problemi modulo le potenze di primi di $n$.

## L'applicazione

Siano $m, n \geq 2$. Mandiamo una classe $x$ modulo $mn$ alla coppia delle sue classi modulo $m$ e modulo $n$:
$$ \rho(x) = (x \bmod m, \; x \bmod n) . $$
L'applicazione è ben definita: se $x \equiv x' \pmod{mn}$, allora $x \equiv x'$ modulo $m$ e modulo $n$. Definiamo somma e prodotto tra coppie componente per componente, così che $\mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$ sia un anello.

::: theorem thm:zn-crt-map (L'applicazione del teorema cinese dei resti)
Siano $m, n \geq 2$ con $\gcd(m, n) = 1$. L'applicazione $\rho$ da $\mathbb{Z}/mn\mathbb{Z}$ a $\mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$ è una biiezione, e vale $\rho(x + y) = \rho(x) + \rho(y)$, $\rho(xy) = \rho(x) \rho(y)$ e $\rho(1) = (1, 1)$. Una classe $x$ è invertibile modulo $mn$ se e solo se tutte e due le componenti di $\rho(x)$ sono invertibili.
:::

::: proof
L'applicazione è suriettiva, poiché ogni coppia $(a, b)$ è $\rho(x)$ per una soluzione $x$ del sistema del @thm:chinese-remainder. Tutti e due gli insiemi hanno $mn$ elementi, quindi un'applicazione suriettiva è una biiezione. Le regole per somme e prodotti valgono perché la riduzione modulo $m$ e modulo $n$ conserva somme e prodotti (@prop:pc-congruence-arithmetic).

Per gli elementi invertibili, sia $x y \equiv 1 \pmod{mn}$. Allora $\rho(x) \rho(y) = \rho(1) = (1, 1)$, quindi tutte e due le componenti di $\rho(x)$ sono invertibili. Viceversa, sia $\rho(x) = (a, b)$ con $a$ e $b$ elementi invertibili. Prendi $y$ con $\rho(y) = (a^{-1}, b^{-1})$, che esiste poiché $\rho$ è suriettiva. Allora $\rho(xy) = (1, 1) = \rho(1)$, e $xy = 1$ perché $\rho$ è iniettiva.
:::

La @fig:zn-crt-units disegna l'applicazione per $15 = 3 \cdot 5$. Le classi modulo 15 sono disposte in una griglia 3 per 5, con le righe date dalla classe modulo 3 e le colonne dalla classe modulo 5. Gli elementi invertibili riempiono le righe degli elementi invertibili modulo 3 e le colonne degli elementi invertibili modulo 5, quindi ce ne sono $2 \cdot 4 = 8$.

::: figure fig:zn-crt-units {fig=t1-zn-crt-units width=0.55}
Le classi modulo 15 disposte secondo i resti modulo 3 (righe) e modulo 5 (colonne). Ogni cella contiene una classe, quindi l'applicazione $\rho$ è una biiezione. Gli otto elementi invertibili (blu) sono le celle la cui riga è 1 o 2 e la cui colonna è 1, 2, 3 o 4.
:::

Contare gli elementi invertibili nei due modi mostra di nuovo che la funzione di Eulero è moltiplicativa (@prop:pc-phi-multiplicative): $\varphi(mn) = \varphi(m) \varphi(n)$ quando $\gcd(m, n) = 1$. Con più di due moduli, la stessa dimostrazione dà una biiezione da $\mathbb{Z}/n\mathbb{Z}$ al prodotto dei $\mathbb{Z}/p^k\mathbb{Z}$ sulle potenze di primi $p^k$ di $n$ (@cor:pc-crt-many).

## Contare le soluzioni

Sia $f$ un polinomio a coefficienti interi. Allora $f(x) \equiv 0 \pmod{mn}$ esattamente quando $f(x) \equiv 0$ modulo $m$ e modulo $n$, poiché $\rho$ conserva somme e prodotti. Quindi la biiezione $\rho$ mette in corrispondenza le radici di $f$ modulo $mn$ con le coppie di radici modulo $m$ e modulo $n$.

::: proposition prop:zn-root-count (Conteggio delle radici con il teorema cinese dei resti)
Sia $f$ un polinomio a coefficienti interi e sia $N(n)$ il numero di $x$ in $\mathbb{Z}/n\mathbb{Z}$ tali che $f(x) = 0$. Se $\gcd(m, n) = 1$, allora $N(mn) = N(m) N(n)$. Quindi per $n = p_1^{k_1} \cdots p_r^{k_r}$,
$$ N(n) = N(p_1^{k_1}) \cdots N(p_r^{k_r}) . $$
:::

Per esempio, $x^2 \equiv 1$ ha le due radici $\pm 1$ modulo 3 e modulo 5. Quindi ha quattro radici modulo 15, cioè 1, 4, 11 e 14. La @fig:zn-root-counts mostra $N(n)$ per questa congruenza e $n \leq 100$. Nelle due sezioni successive calcoliamo $N(p^k)$.

## Moduli non coprimi

Se $\gcd(m, n) > 1$, l'applicazione $\rho$ non è iniettiva. Da $\mathbb{Z}/12\mathbb{Z}$ a $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$ manda sia 0 sia 6 in $(0, 0)$. Un sistema può allora non avere soluzioni, come avvertito nel @pit:pc-crt-coprime, ma la condizione di esistenza è facile da verificare.

::: proposition prop:zn-crt-general (Sistemi con moduli qualsiasi)
Siano $m, n \geq 1$, $g = \gcd(m, n)$ e $L = \operatorname{lcm}(m, n)$. Il sistema $x \equiv a \pmod m$, $x \equiv b \pmod n$ ha una soluzione se e solo se $a \equiv b \pmod g$. In tal caso le sue soluzioni formano una classe modulo $L$.
:::

::: proof
Se $x$ è una soluzione, allora $g$ divide $x - a$ e $x - b$, quindi $g \mid a - b$. Viceversa, sia $g \mid a - b$. Dobbiamo trovare $x = a + mt$ con $a + mt \equiv b \pmod n$, cioè $mt \equiv b - a \pmod n$. Per il @thm:zn-linear-congruence questa ha una soluzione $t$, poiché $g \mid b - a$. Se $x$ e $x'$ sono due soluzioni, allora $m$ e $n$ dividono $x - x'$. Un multiplo comune di $m$ e $n$ ha, per ogni primo, almeno il maggiore degli esponenti (@prop:pc-divisors), quindi $L$ divide $x - x'$. E ogni $x'$ con $L \mid x - x'$ è di nuovo una soluzione.
:::

::: example ex:zn-crt-nonprime (Moduli 4 e 6)
Per $x \equiv 3 \pmod 4$ e $x \equiv 5 \pmod 6$, $g = 2$ divide $5 - 3$. Scrivi $x = 3 + 4t$; allora $4t \equiv 2 \pmod 6$, quindi $2t \equiv 1 \pmod 3$ e $t \equiv 2$. Così $x = 11$, e le soluzioni sono la classe di 11 modulo $L = 12$. Il sistema $x \equiv 1 \pmod 4$, $x \equiv 2 \pmod 6$ non ha soluzioni: $x$ sarebbe dispari e pari.
:::

::: check chk:zn-crt
1. Calcola $\rho(7)$ e $\rho^{-1}(2, 3)$ per $\rho$ da $\mathbb{Z}/15\mathbb{Z}$ a $\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/5\mathbb{Z}$.
2. Quante radici ha $x^2 \equiv 1 \pmod{105}$?
3. Risolvi $x \equiv 2 \pmod 9$, $x \equiv 5 \pmod{12}$.
:::
