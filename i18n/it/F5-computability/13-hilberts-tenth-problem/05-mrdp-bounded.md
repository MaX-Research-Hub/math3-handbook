---
title: Quantificatori universali limitati
source: content/F5-computability/13-hilberts-tenth-problem/05-mrdp-bounded.md
source_hash: "19127c5c"
translator: agent
reviewed_by: ""
---

Congiunzione, disgiunzione ed $\exists$ trasformano relazioni diofantee in relazioni diofantee (@prop:mrdp-closure). Un quantificatore universale limitato $\forall k \le y$ è una congiunzione di $y + 1$ condizioni, ma $y$ è una variabile, quindi la congiunzione non ha una lunghezza fissa. Il teorema del quantificatore limitato impacchetta tutti i testimoni in un unico numero mediante il teorema cinese dei resti. Davis, Putnam e Robinson lo dimostrarono per le relazioni diofantee esponenziali [@davisputnamrobinson1961], e Davis diede la forma puramente diofantea qui sotto [@davis1973].

::: theorem thm:mrdp-bounded (Teorema del quantificatore limitato) {lean="none: the proof is long and is left to a later pass"}
Sia $P(y, u, k, x_1, \dots, x_m, a_1, \dots, a_n)$ un polinomio a coefficienti interi. Allora la relazione
$$ R(y, u, a) \iff \forall k \, (1 \le k \le y \to \exists x_1 \le u \cdots \exists x_m \le u \; P(y, u, k, x, a) = 0) $$
su $\mathbb{N}^{2 + n}$ è diofantea.
:::

::: proof
Sia $C$ la somma dei valori assoluti dei coefficienti di $P$, sia $D$ il suo grado e sia $Q = C (y + u + a_1 + \cdots + a_n + 1)^D + y + u$. Per $k \le y$ e $x_i \le u$, ogni monomio ha valore assoluto al massimo $(y + u + \sum a_i + 1)^D$, quindi $|P(y, u, k, x, a)| < Q$. Mostriamo che $R(y, u, a)$ vale esattamente quando esistono $c, t, e_1, \dots, e_m$ tali che

1. $t = Q!$,
2. $1 + c t = \prod_{k = 1}^{y} (1 + k t)$,
3. $1 + c t$ divide $\prod_{j = 0}^{u} (e_i - j)$ per $i = 1, \dots, m$,
4. $1 + c t$ divide $P(y, u, c, e_1, \dots, e_m, a)$ in $\mathbb{Z}$.

Supponiamo che valgano le condizioni da (1) a (4) e fissiamo $k$ con $1 \le k \le y$. Sia $p$ un fattore primo di $1 + kt$. Allora $p \nmid t$, quindi $p > Q$, poiché $t = Q!$. Per (2), $p \mid 1 + ct$, quindi $ct \equiv -1 \equiv kt \pmod p$ e $c \equiv k \pmod p$. Sia $x_i$ il resto di $e_i$ modulo $p$. Per (3), $p \mid e_i - j$ per un certo $j \le u < p$, quindi $x_i = j \le u$. Per (4), $P(y, u, k, x, a) \equiv P(y, u, c, e, a) \equiv 0 \pmod p$. Poiché $|P(y, u, k, x, a)| < Q < p$, si ha $P(y, u, k, x, a) = 0$.

Viceversa, supponiamo $R(y, u, a)$, con testimoni $x_{k, i} \le u$ per ogni $k$. Sia $t = Q!$. Poiché $\prod_k (1 + kt) \equiv 1 \pmod t$, la condizione (2) definisce $c$. I moduli $1 + kt$ sono coprimi a due a due: un primo che divide $1 + kt$ e $1 + lt$ con $k < l$ divide $l(1 + kt) - k(1 + lt) = l - k < Q$, quindi dividerebbe $t$, il che è impossibile. Inoltre $ct \equiv kt \pmod{1 + kt}$ e $\gcd(t, 1 + kt) = 1$, quindi $c \equiv k \pmod{1 + kt}$. Per il teorema cinese dei resti scegliamo $e_i$ con $e_i \equiv x_{k, i} \pmod{1 + kt}$ per ogni $k$. Allora $1 + kt$ divide il fattore $e_i - x_{k, i}$ del prodotto in (3), e $P(y, u, c, e, a) \equiv P(y, u, k, x_k, a) = 0 \pmod{1 + kt}$. Poiché i moduli sono coprimi a due a due, il loro prodotto $1 + ct$ divide entrambi, il che dà (3) e (4).

Ogni condizione è diofantea. In (1), $Q$ è un polinomio in $y, u, a$, e $t = Q!$ è diofanteo per la @prop:mrdp-binomial. Il prodotto in (2) ha la forma $\prod_{k = 1}^{y} (a + bk)$ con $a = 1$ e $b = t \ge 1$. Il prodotto in (3) è $0$ se $e_i \le u$, e $(u + 1)! \binom{e_i}{u + 1}$ se $e_i > u$. La divisibilità è diofantea (@sec:mrdp-problem). In $\mathbb{Z}$ significa $P = (1 + ct)(f - g)$ per opportuni $f, g \in \mathbb{N}$, un'equazione una volta che i termini negativi passano dall'altra parte, e la @prop:mrdp-closure combina le parti.
:::

La @fig:mrdp-bounded mostra l'impacchettamento per la relazione di esempio $\forall k \, (1 \le k \le 3 \to \exists x \; x = k^2)$, con $t = 6$ al posto di $Q!$, che sarebbe troppo grande da disegnare.

::: figure fig:mrdp-bounded {fig=f5-mrdp-bounded width=1.0}
Impacchettamento dei testimoni $1, 4, 9$ di $x = k^2$ per $k = 1, 2, 3$, con $t = 6$. I moduli sono $7, 13, 19$ e $1 + 6c = 1729$ dà $c = 288$, che rispetto a questi moduli vale $1, 2, 3$. Il testimone $e = 1681$ vale $1, 4, 9$ rispetto agli stessi moduli, quindi $1729 \mid e - c^2$, un'unica condizione al posto di tre.
:::

`Pack` nel pacchetto Go calcola $c$ ed $e$.

Il limite $u$ sui testimoni può essere eliminato, e $k$ può partire da $0$.

::: corollary cor:mrdp-bounded (Quantificatori universali limitati) {lean="none: the proof needs the bounded quantifier theorem, which this library has not stated yet"}
Se $R(k, y, a) \subseteq \mathbb{N}^{2 + n}$ è diofantea, allora anche $\{ (y, a) : \forall k \le y \; R(k, y, a) \}$ lo è.
:::

::: proof
Sia $R(k, y, a) \iff \exists x \, P(k, y, a, x) = 0$. Se $\forall k \le y \, R(k, y, a)$, sia $u$ il più grande tra i testimoni scelti per $k = 0, \dots, y$. Quindi $\forall k \le y \, R$ vale esattamente quando $\exists u \, \forall k \le y \, \exists x \le u \, P = 0$. Poniamo $y' = y + 1$ e $k' = k + 1$; allora $k'$ varia su $1, \dots, y'$, e $P(k' - 1, y' - 1, a, x)$ è un polinomio in $y', k', x, a$. Applichiamo il @thm:mrdp-bounded ed eliminiamo $u$ e $y'$ con una proiezione.
:::

Davis dimostrò nel 1953 che ogni insieme r.e. ha la forma $\{ a : \exists y \, \forall k \le y \, \exists x \, P(a, k, y, x) = 0 \}$, la sua forma normale [@davis1953]. Per il corollario, il suo $\forall$ limitato è innocuo una volta che l'elevamento a potenza è diofanteo. Davis, Putnam e Robinson dimostrarono nel 1961 che ogni insieme r.e. è diofanteo esponenziale [@davisputnamrobinson1961]. Robinson aveva mostrato nel 1952 che una relazione diofantea con crescita esponenziale renderebbe diofantea la relazione $m = n^k$ [@robinson1952]. Matiyasevich ne trovò una nel 1970, $v = F_{2u}$ con $F$ i numeri di Fibonacci [@matiyasevich1970].

::: check chk:mrdp-bounded
1. Nella dimostrazione, perché ogni fattore primo di $1 + kt$ deve superare $Q$?
2. Con $t = 6$ e $y = 3$, verifica che $c = 288$ soddisfa $c \equiv 3 \pmod{19}$.
3. Perché la dimostrazione ha bisogno del limite $u$?
:::
