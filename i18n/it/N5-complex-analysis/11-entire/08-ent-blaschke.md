---
title: I prodotti di Blaschke
source: content/N5-complex-analysis/11-entire/08-ent-blaschke.md
source_hash: "3cdc478a"
translator: agent
reviewed_by: ""
---

Sul disco unitario $\mathbb{D}$ l'[[disc-automorphism|automorfismo del disco]] $\varphi_a(z) = \frac{z - a}{1 - \bar a z}$ svolge il ruolo del fattore $z - a$. Ha uno zero, in $a$, e ha modulo $1$ sulla circonferenza. I prodotti di questi fattori danno funzioni sul disco con zeri assegnati e modulo $1$ sulla circonferenza.

## Prodotti finiti

::: definition def:ent-blaschke (Prodotto di Blaschke)
Un **prodotto di Blaschke finito** di grado $n \ge 1$ è una funzione
$$ B(z) = e^{i\theta} \prod_{k=1}^{n} \frac{z - a_k}{1 - \bar a_k z} , \qquad a_1, \dots, a_n \in \mathbb{D}, \quad \theta \in \mathbb{R} . $$ {#eq:ent-blaschke}
Per una successione $a_1, a_2, \dots$ in $\mathbb{D} \setminus \{0\}$ e $m \ge 0$, il **prodotto di Blaschke** infinito è
$$ B(z) = z^m \prod_{n=1}^{\infty} \frac{|a_n|}{a_n} \, \frac{a_n - z}{1 - \bar a_n z} , $$ {#eq:ent-blaschke-infinite}
quando il prodotto converge.
:::

::: lean def:ent-blaschke
:::

Un prodotto di Blaschke finito è una funzione olomorfa su un disco $D(0, R)$ con $R > 1$, ha gli zeri $a_k$, e $|B| = 1$ sulla circonferenza per la @prop:conf-phi. Per il principio del modulo massimo $|B| < 1$ su $\mathbb{D}$. Per $n = 1$ i prodotti di Blaschke finiti sono gli automorfismi del disco (@thm:conf-disc-automorphisms). La @fig:ent-blaschke ne mostra uno di grado $3$.

::: figure fig:ent-blaschke {fig=n5-ent-blaschke width=0.42}
Le curve di livello $|B| = 0.05$, $0.15$, $0.4$ e $0.8$ del prodotto di Blaschke $B$ di grado $3$ con zeri $0.5$, $-0.4 + 0.4i$ e $-0.2 - 0.6i$ (punti). Per i due livelli più piccoli la curva ha tre parti chiuse, una attorno a ciascuno zero. Le curve $|B| = 0.4$ e $0.8$ sono curve chiuse singole attorno a tutti e tre gli zeri, e la seconda è vicina alla circonferenza unitaria, dove $|B| = 1$.
:::

I prodotti di Blaschke finiti sono le uniche funzioni di questo tipo.

::: corollary cor:ent-finite-blaschke (Applicazioni del disco con modulo 1 sulla circonferenza) {lean="none: needs a product over the zeros in the disc and a count of the solutions; the proof is long"}
Sia $f$ continua su $\bar{\mathbb{D}}$, olomorfa su $\mathbb{D}$, e $|f(z)| = 1$ per $|z| = 1$. Allora $f$ è una costante di modulo $1$ oppure un prodotto di Blaschke finito. Un prodotto di Blaschke finito di grado $n$ assume ogni valore $w \in \mathbb{D}$ esattamente $n$ volte in $\mathbb{D}$, contate con l'ordine.
:::

::: proof
Per continuità, $|f| > \frac{1}{2}$ su una corona circolare $1 - \delta \le |z| \le 1$. Quindi gli zeri di $f$ stanno nel disco compatto $|z| \le 1 - \delta$. Sono isolati (@prop:cif-zeros-isolated), poiché $f$ non è identicamente nulla, quindi sono in numero finito. Se non ce ne sono, poni $B = 1$. Altrimenti sia $B$ il prodotto di Blaschke finito con gli zeri di $f$, ripetuti secondo i loro ordini, e $\theta = 0$.

I quozienti $f/B$ e $B/f$ hanno singolarità eliminabili negli zeri, per la @prop:cif-factor, e non hanno zeri in $\mathbb{D}$. Sono continui su $\bar{\mathbb{D}}$ e hanno modulo $1$ sulla circonferenza. Per il principio del modulo massimo (@cor:cif-maximum-boundary), $|f/B| \le 1$ e $|B/f| \le 1$ su $\mathbb{D}$. Quindi $|f/B| = 1$, e $f/B$ è una costante $e^{i\theta}$ per la @prop:hol-modulus-constant.

Sia $B$ di grado $n$ e sia $|w| < 1$. Sulla circonferenza $|z| = r$ con $r$ vicino a $1$, $|B| > |w|$, poiché $|B| \to 1$. Per il [[rouche-theorem|teorema di Rouché]] (@thm:argp-rouche), $B - w$ e $B$ hanno lo stesso numero di zeri in $D(0, r)$, che è $n$ per $r$ vicino a $1$.
:::

Quindi i prodotti di Blaschke finiti sono le applicazioni di $\mathbb{D}$ su $\mathbb{D}$ che sono continue fino alla circonferenza e la mandano in sé. Un polinomio di grado $n$ ricopre $n$ volte $\mathbb{C}$ con $\mathbb{C}$; un prodotto di Blaschke finito di grado $n$ fa lo stesso per $\mathbb{D}$.

## Zeri di funzioni limitate

Una funzione olomorfa limitata su $\mathbb{D}$ può avere infiniti zeri, ma gli zeri non possono avvicinarsi alla circonferenza troppo lentamente. La formula di Jensen dà la condizione esatta.

::: theorem thm:ent-blaschke-condition (La condizione di Blaschke) {lean="none: infinite Blaschke products are not in Mathlib; the proof is long"}
1. Sia $f$ olomorfa e limitata su $\mathbb{D}$, non identicamente nulla, e siano $a_1, a_2, \dots$ i suoi zeri, ripetuti secondo i loro ordini. Allora $\sum_n (1 - |a_n|) < \infty$.
2. Sia $a_n \in \mathbb{D} \setminus \{0\}$ con $\sum_n (1 - |a_n|) < \infty$. Allora il prodotto @eq:ent-blaschke-infinite converge localmente uniformemente su $\mathbb{D}$. I suoi zeri sono $0$, di ordine $m$, e gli $a_n$, e $|B| < 1$ su $\mathbb{D}$.
:::

Diamo un'idea della dimostrazione. Per il punto 1, dividi $f$ per $z^k$ e per una costante, in modo che $|f| \le 1$ e $f(0) \ne 0$. Allora l'@eq:ent-jensen dà $\sum_{|a_n| < r} \log \frac{r}{|a_n|} \le -\log |f(0)|$ per ogni $r < 1$, e $\log \frac{1}{x} \ge 1 - x$ dà la condizione. Per il punto 2, su $|z| \le r$ il fattore di $a$ differisce da $1$ al più di $\frac{1 + r}{1 - r} (1 - |a|)$, e si applica il @thm:ent-product-holomorphic.

Il fattore $\frac{|a_n|}{a_n}$ rende ogni fattore positivo in $0$; senza di esso il prodotto può divergere. Gli zeri $1 - \frac{1}{n^2}$ soddisfano la condizione, e gli zeri $1 - \frac{1}{n}$ non la soddisfano. Quindi nessuna funzione olomorfa limitata su $\mathbb{D}$ diversa da $0$ si annulla in tutti i punti $1 - \frac{1}{n}$, benché una funzione intera possa avere zeri qualsiasi senza punto di accumulazione. In N7, i prodotti di Blaschke scompongono ogni funzione olomorfa limitata in un prodotto con i suoi zeri e in un fattore senza zeri.

::: check chk:ent-blaschke
1. Trova il prodotto di Blaschke finito di grado $2$ con zeri $0$ e $\frac{1}{2}$ e $B'(0) > 0$.
2. Dimostra che $|B(z)| \to 1$ per $|z| \to 1$ per un prodotto di Blaschke finito $B$.
3. Una funzione olomorfa limitata su $\mathbb{D}$ può avere zeri $1 - 2^{-n}$ per ogni $n \ge 1$?
:::
