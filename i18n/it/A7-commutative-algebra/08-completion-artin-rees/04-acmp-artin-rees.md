---
title: Il lemma di Artin-Rees
source: content/A7-commutative-algebra/08-completion-artin-rees/04-acmp-artin-rees.md
source_hash: "e172cc1e"
translator: agent
reviewed_by: ""
---

Sia $N \subseteq M$. La topologia che $N$ eredita da $M$ è data dai sottomoduli $N \cap I^nM$. È la topologia $I$-adica di $N$? Si ha sempre $I^nN \subseteq N \cap I^nM$, quindi cerchiamo un'inclusione nella direzione opposta, con uno spostamento dell'indice. La dimostrazione raccoglie tutte le potenze di $I$ in un unico anello.

## L'algebra di Rees

::: definition def:acmp-rees-algebra (Algebra di Rees)
L'**algebra di Rees** dell'ideale $I$ è il sottoanello
$$ A[It] = \Big\{ \sum_{n} a_n t^n : a_n \in I^n \Big\} = A \oplus It \oplus I^2t^2 \oplus \cdots $$
dell'anello dei polinomi $A[t]$.
:::

::: lean def:acmp-rees-algebra
:::

È chiusa rispetto ai prodotti, poiché $I^m I^n \subseteq I^{m+n}$. La variabile $t$ registra la potenza di $I$ (@fig:acmp-rees). L'elemento $6t$ di $\mathbb{Z}[(2)t]$ ha grado $1$, e $6 = 6t^0$ è un altro elemento, di grado $0$. L'elemento $t$ non appartiene a $\mathbb{Z}[(2)t]$, poiché $1 \notin (2)$.

::: figure fig:acmp-rees {fig=a7-acmp-rees width=0.7}
L'algebra di Rees di $I = (2)$ in $\mathbb{Z}$ come una colonna di pezzi graduati $I^nt^n$. La riga $n$ segna i coefficienti in $I^n$ tra gli interi da $-8$ a $8$. La moltiplicazione per $2t$ porta da ogni riga alla successiva.
:::

::: proposition prop:acmp-rees-noetherian (Le algebre di Rees sono noetheriane)
Se $A$ è un anello noetheriano e $I$ è un ideale di $A$, allora $A[It]$ è un anello noetheriano.
:::

::: proof
Sia $I = (a_1, \dots, a_s)$. Ogni elemento di $I^n$ è una somma di termini $a\, a_{i_1} \cdots a_{i_n}$ con $a \in A$. Quindi $A[It]$ è generata come $A$-algebra da $a_1t, \dots, a_st$, e l'applicazione $A[x_1, \dots, x_s] \to A[It]$ con $x_i \mapsto a_it$ è suriettiva. Per il @cor:noeth-polynomials, l'anello $A[x_1, \dots, x_s]$ e i suoi quozienti sono noetheriani.
:::

::: lean prop:acmp-rees-noetherian
:::

Per una $I$-filtrazione $(M_n)$ di $M$, sia $M^* = \bigoplus_{n \ge 0} M_nt^n$ il gruppo delle somme finite $\sum m_nt^n$ con $m_n \in M_n$. È un modulo su $A[It]$ tramite $(at^i)(mt^n) = (am)\,t^{i+n}$, poiché $I^iM_n \subseteq M_{i+n}$.

::: lemma lem:acmp-stable-finite (Stabile vuol dire finitamente generato)
Sia $A$ un anello noetheriano, $M$ un $A$-modulo finitamente generato e $(M_n)$ una $I$-filtrazione di $M$. Allora $(M_n)$ è stabile esattamente quando $M^*$ è un $A[It]$-modulo finitamente generato.
:::

::: proof
Ogni $M_n$ è un $A$-modulo finitamente generato, per la @prop:noeth-fg-module. Se $IM_n = M_{n+1}$ per ogni $n \ge c$, allora $M_{n+c}t^{n+c} = (I^nt^n)(M_ct^c)$. Quindi un insieme finito di generatori di $M_0, M_1t, \dots, M_ct^c$ genera $M^*$.

Viceversa, sia $M^*$ finitamente generato. Le parti omogenee dei generatori formano anch'esse un insieme finito di generatori, quindi esiste un $c$ per cui $M_0, \dots, M_ct^c$ generano $M^*$. Per $n \ge c$, confrontiamo i termini di grado $n + 1$:
$$ M_{n+1} = \sum_{j=0}^{c} I^{n+1-j}M_j = I \sum_{j=0}^{c} I^{n-j}M_j \subseteq IM_n . $$
Quindi $M_{n+1} = IM_n$.
:::

::: lean lem:acmp-stable-finite
:::

## Il lemma

::: theorem thm:acmp-artin-rees (Lemma di Artin-Rees)
Sia $A$ un anello noetheriano, $I$ un ideale, $M$ un $A$-modulo finitamente generato e $N \subseteq M$ un sottomodulo. Allora la filtrazione $(N \cap I^nM)$ di $N$ è una $I$-filtrazione stabile. Esiste cioè un $c \ge 0$ tale che
$$ N \cap I^nM = I^{n-c}(N \cap I^cM) \qquad \text{per ogni } n \ge c , $$ {#eq:acmp-artin-rees}
e in particolare
$$ I^nN \subseteq N \cap I^nM \subseteq I^{n-c}N \qquad \text{per ogni } n \ge c . $$ {#eq:acmp-sandwich}
:::

::: proof
La filtrazione $(I^nM)$ è stabile, quindi $M^* = \bigoplus I^nM\,t^n$ è un $A[It]$-modulo finitamente generato per il @lem:acmp-stable-finite. Poniamo $N^* = \bigoplus (N \cap I^nM)\,t^n$. È chiuso rispetto alla moltiplicazione per $A[It]$, poiché $I^i(N \cap I^nM) \subseteq N \cap I^{i+n}M$. Quindi è un sottomodulo di $M^*$. Per la @prop:acmp-rees-noetherian l'anello $A[It]$ è noetheriano, dunque $N^*$ è finitamente generato (@prop:noeth-fg-module). Per il @lem:acmp-stable-finite, ora applicato al modulo finitamente generato $N$, la filtrazione $(N \cap I^nM)$ è stabile. Questo è l'@eq:acmp-artin-rees, e l'@eq:acmp-sandwich ne segue poiché $N \cap I^cM \subseteq N$.
:::

::: lean thm:acmp-artin-rees
:::

Questo enunciato è il **lemma di Artin-Rees**. Per l'@eq:acmp-sandwich la topologia che $N$ eredita da $M$ è la topologia $I$-adica di $N$. Chiamiamo **spostamento** il più piccolo $c$ per cui vale l'@eq:acmp-artin-rees.

::: example ex:acmp-artin-rees (Lo spostamento per un ideale principale)
Sia $M = A = \mathbb{Z}$, $I = (2)$ e $N = (12)$. Allora $N \cap I^n = (12)$ per $n \le 2$, e $N \cap I^n = (3 \cdot 2^n) = I^{n-2}N$ per $n \ge 2$. Lo spostamento è $c = 2$, l'esponente di $2$ in $12$ (@fig:acmp-artin-rees). Ora sia $A = k[x_1, \dots, x_m]$, $I = (x_1, \dots, x_m)$ e $N = (f)$, dove $f \neq 0$ ha termini di grado minimo $d$. I termini di grado minimo di un prodotto $gf$ sono il prodotto dei termini di grado minimo, poiché $A$ è un dominio. Quindi $gf \in I^n$ esattamente quando $g \in I^{n-d}$, per $n \ge d$, e $N \cap I^n = I^{n-d}N$. Lo spostamento è l'ordine di $f$ nell'origine.
:::

::: figure fig:acmp-artin-rees {fig=a7-acmp-artin-rees width=0.8}
Due filtrazioni di $N = (12)$ in $\mathbb{Z}$ per $I = (2)$. La colonna di sinistra mostra la filtrazione indotta $N \cap I^n$, e la colonna di destra la filtrazione $I^nN$. Da $n = 2$ in poi, ogni voce a sinistra è uguale alla voce di destra due righe più in alto.
:::

Entrambe le ipotesi sono necessarie. Prendiamo $M = \mathbb{Q}$ su $\mathbb{Z}$, $I = (2)$ e $N = \mathbb{Z}$. Allora $I^nM = \mathbb{Q}$, quindi $N \cap I^nM = \mathbb{Z}$ per ogni $n$, e questa filtrazione non è stabile. Qui $M$ non è finitamente generato. Un anello non noetheriano compare nell'@ex:acmp-roots-of-x.

::: check chk:acmp-artin-rees
1. Trova lo spostamento $c$ per $N = (40)$ in $\mathbb{Z}$ con $I = (2)$, e con $I = (5)$.
2. Sia $N = (y^2 - x^3)$ in $A = k[x, y]$ e $I = (x, y)$. Scrivi $N \cap I^5$ come prodotto di una potenza di $I$ per $N$.
3. Quali elementi di $k[x][t]$ appartengono all'algebra di Rees di $I = (x)$? Scrivila come anello di polinomi.
:::
