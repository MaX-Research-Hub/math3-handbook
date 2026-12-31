---
title: Continuità dal basso e dall'alto
source: content/P1-probability/01-probability-spaces/05-ps-continuity.md
source_hash: "5dcc5744"
translator: agent
reviewed_by: ""
---

Lancia una moneta equilibrata più e più volte. Sia $A_n$ l'evento «esce testa nei primi $n$ lanci». Il suo complementare «i primi $n$ lanci danno tutti croce» ha probabilità $2^{-n}$, quindi $\mathbb{P}(A_n) = 1 - 2^{-n}$. Gli eventi crescono: $A_1 \subseteq A_2 \subseteq A_3 \subseteq \cdots$, e la loro unione è l'evento $A$ «esce testa prima o poi». È vero che $\mathbb{P}(A)$ è il limite $\lim_{n \to \infty} (1 - 2^{-n}) = 1$? La risposta è sì, e il motivo è l'additività numerabile.

## Il teorema

Diciamo che gli eventi $A_1, A_2, \ldots$ crescono se $A_1 \subseteq A_2 \subseteq A_3 \subseteq \cdots$, e che decrescono se $A_1 \supseteq A_2 \supseteq A_3 \supseteq \cdots$. La @fig:ps-cont-below e la @fig:ps-cont-above mostrano i due casi per un punto uniforme in $[0, 1]$, dove la probabilità di un intervallo è la sua lunghezza. La @sec:ps-uniform-interval costruisce questa probabilità.

::: figure fig:ps-cont-below {fig=p1-continuity-below width=0.9}
Continuità dal basso. Gli intervalli crescenti $A_n = [0, \frac{n}{n+1}]$ hanno probabilità $\frac12, \frac23, \frac34, \ldots$. La loro unione è $A = [0, 1)$, e $\mathbb{P}(A_n)$ cresce fino a $\mathbb{P}(A) = 1$. Il pallino vuoto mostra che $1$ non appartiene ad $A$.
:::

::: theorem thm:continuity-of-probability (Continuità della probabilità)
Sia $(\Omega, \mathcal{F}, \mathbb{P})$ uno spazio di probabilità.

1. (Dal basso) Se $A_1 \subseteq A_2 \subseteq \cdots$ sono eventi e $A = \bigcup_{n=1}^{\infty} A_n$, allora $\mathbb{P}(A_n) \to \mathbb{P}(A)$ per $n \to \infty$.
2. (Dall'alto) Se $A_1 \supseteq A_2 \supseteq \cdots$ sono eventi e $A = \bigcap_{n=1}^{\infty} A_n$, allora $\mathbb{P}(A_n) \to \mathbb{P}(A)$ per $n \to \infty$.
:::

::: proof
1. Spezza l'unione in anelli, come nella dimostrazione del @thm:union-bound. Poni $B_1 = A_1$ e $B_k = A_k \setminus A_{k-1}$ per $k \ge 2$. Poiché gli eventi crescono, $B_k$ è l'insieme degli esiti che entrano al passo $k$. Gli anelli sono a due a due disgiunti: se $j < k$, allora $B_j \subseteq A_j \subseteq A_{k-1}$, e $B_k$ non contiene punti di $A_{k-1}$. I primi $n$ anelli formano $A_n$, cioè $A_n = B_1 \cup \cdots \cup B_n$, per induzione su $n$. Quindi l'unione di tutti gli anelli è $A$. L'additività numerabile e l'additività finita danno
$$ \mathbb{P}(A) = \sum_{k=1}^{\infty} \mathbb{P}(B_k) = \lim_{n \to \infty} \sum_{k=1}^{n} \mathbb{P}(B_k) = \lim_{n \to \infty} \mathbb{P}(A_n) . $$
Il passaggio centrale è la definizione di somma di una serie come limite delle somme parziali.
2. Passa ai complementari. Gli eventi $A_n^c$ crescono, e per le leggi di De Morgan (@prop:sets-de-morgan-families) la loro unione è $\left(\bigcap_n A_n\right)^c = A^c$. Per la parte 1, $\mathbb{P}(A_n^c) \to \mathbb{P}(A^c)$. Per la regola del complementare (@thm:probability-properties) questo dice $1 - \mathbb{P}(A_n) \to 1 - \mathbb{P}(A)$, quindi $\mathbb{P}(A_n) \to \mathbb{P}(A)$.
:::

::: lean thm:continuity-of-probability
:::

Il nome dice che cosa significa il teorema. Se gli eventi tendono ad $A$ dall'interno o dall'esterno, allora le loro probabilità tendono a $\mathbb{P}(A)$. La probabilità è continua lungo le successioni monotone di eventi. Per la monotonia, i numeri $\mathbb{P}(A_n)$ crescono nella parte 1 e decrescono nella parte 2, quindi i limiti sono un [[supremum|estremo superiore]] e un estremo inferiore.

::: figure fig:ps-cont-above {fig=p1-continuity-above width=0.9}
Continuità dall'alto. Gli intervalli $A_n$ hanno centro $\frac12$ e lunghezza $\frac1n$, quindi si restringono. La loro intersezione è il solo punto $\frac12$, e $\mathbb{P}(A_n) = \frac1n$ decresce fino a $\mathbb{P}(\{\frac12\}) = 0$.
:::

## Esempi

::: example ex:ps-head-eventually (Esce testa, quasi certamente)
Per la moneta dell'introduzione, $A_n$ cresce verso $A$ «esce testa prima o poi». Per la continuità dal basso, $\mathbb{P}(A) = \lim (1 - 2^{-n}) = 1$. Quindi l'evento $N = A^c$ «non esce mai testa» ha probabilità 0, come abbiamo trovato nell'@ex:ps-never-head con una maggiorazione. La stessa dimostrazione funziona per una moneta con $\mathbb{P}(\text{testa}) = p > 0$ a ogni lancio: allora $\mathbb{P}(A_n) = 1 - (1 - p)^n \to 1$.
:::

::: example ex:ps-point-zero (Un punto ha probabilità 0)
Nella @fig:ps-cont-above, $A_n = [\frac12 - \frac{1}{2n}, \frac12 + \frac{1}{2n}]$. Questi intervalli decrescono, e la loro intersezione è $\{\frac12\}$: il punto $\frac12$ appartiene a ogni $A_n$, e un punto $x \ne \frac12$ sta fuori da $A_n$ non appena $\frac{1}{2n} < |x - \frac12|$. Per la continuità dall'alto, $\mathbb{P}(\{\frac12\}) = \lim \frac1n = 0$.
:::

::: example ex:ps-worked-limit (Un limite di probabilità)
Un esempio svolto del metodo. Si lancia più e più volte un dado equilibrato. Trova la probabilità che non esca mai un sei.

Passo 1: nomina gli eventi monotoni. Sia $C_n$ l'evento «nessun sei nei primi $n$ lanci». Allora $C_1 \supseteq C_2 \supseteq \cdots$, poiché nessun sei in $n + 1$ lanci implica nessun sei in $n$ lanci.

Passo 2: identifica l'evento limite. L'intersezione $\bigcap_n C_n$ è «nessun sei in nessun lancio», l'evento che cerchiamo.

Passo 3: calcola e passa al limite. $\mathbb{P}(C_n) = (5/6)^n$, quindi la probabilità è $\lim (5/6)^n = 0$.
:::

::: pitfall pit:ps-continuity-needs-finite (La continuità dall'alto richiede massa totale finita)
La dimostrazione della parte 2 usa $\mathbb{P}(\Omega) = 1$ con la regola del complementare. Per una funzione di insiemi numerabilmente additiva che assume il valore $\infty$ su $\Omega$, la continuità dall'alto non vale. Sia $\mu(A)$ il numero di elementi di $A \subseteq \mathbb{N}$. Questa funzione è numerabilmente additiva, ma $\mu(\mathbb{N}) = \infty$. Gli insiemi $A_n = \{n, n + 1, n + 2, \ldots\}$ decrescono a $\varnothing$, ma $\mu(A_n) = \infty$ per ogni $n$, e $\mu(\varnothing) = 0$. Inoltre, il teorema richiede eventi monotoni: per eventi che salgono e scendono, $\mathbb{P}(A_n)$ può non convergere.
:::

La continuità è equivalente all'additività numerabile, purché valga l'additività finita. L'@exr:ps-continuity-full ti chiede di dimostrarlo. Quindi l'assioma dell' additività numerabile equivale all'enunciato «la probabilità è continua», che spesso è la forma più facile da accettare.

::: check chk:ps-continuity
1. Per un punto uniforme in $[0, 1]$, gli intervalli $[\frac1n, 1]$ crescono. Qual è la loro unione, e che cosa dà la continuità dal basso?
2. In infiniti lanci di una moneta equilibrata, sia $D_n$ l'evento «i primi $n$ lanci si alternano $H, T, H, T, \ldots$». Trova $\mathbb{P}(D_n)$ e la probabilità che tutti i lanci si alternino, cominciando con $H$.
3. Perché non possiamo applicare la continuità a $A_n = [0, \frac12]$ per $n$ dispari e $A_n = [\frac12, 1]$ per $n$ pari?
:::
