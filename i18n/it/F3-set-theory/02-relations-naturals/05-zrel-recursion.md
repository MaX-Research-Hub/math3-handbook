---
title: Induzione e ricorsione su omega
source: content/F3-set-theory/02-relations-naturals/05-zrel-recursion.md
source_hash: "bff2fd31"
translator: agent
reviewed_by: ""
---

In F1 l'induzione è un assioma su $\mathbb{N}$. In ZF è un teorema su $\omega$, e la sua dimostrazione è di una riga: $\omega$ è l'insieme induttivo minimo. Dall'induzione segue che $\omega$ con $\emptyset$ e $S$ è un sistema di Peano, e allora il teorema di ricorsione di F1 vale per $\omega$.

## Induzione

::: theorem thm:zrel-omega-induction (Induzione su omega)
Sia $A \subseteq \omega$. Se $0 \in A$ e $S(n) \in A$ per ogni $n \in A$, allora $A = \omega$.
:::

::: proof
Le ipotesi dicono che $A$ è un insieme induttivo. Ogni insieme induttivo contiene $\omega$, quindi $\omega \subseteq A$. Poiché $A \subseteq \omega$, segue $A = \omega$.
:::

::: lean thm:zrel-omega-induction
:::

In pratica dimostriamo una proprietà $\varphi(n)$ per ogni $n \in \omega$. La separazione dà l'insieme $A = \{n \in \omega : \varphi(n)\}$, e il teorema si applica ad $A$. Quindi l'induzione di F1 vale per ogni proprietà che una formula della teoria degli insiemi può enunciare. Abbiamo usato questa forma due volte nella dimostrazione della @prop:zrel-nat-transitive.

::: example ex:zrel-zero-or-successor (Ogni naturale diverso da 0 è un successore)
Sia $A$ l'insieme degli $n \in \omega$ tali che $n = 0$ oppure $n = S(m)$ per un certo $m \in \omega$. Allora $0 \in A$, e $S(n) \in A$ per ogni $n \in \omega$, in particolare per ogni $n \in A$. Per il @thm:zrel-omega-induction, $A = \omega$.
:::

## Un sistema di Peano

::: theorem thm:zrel-omega-peano (omega è un sistema di Peano)
Sia $s = \{(n, S(n)) : n \in \omega\}$. Allora $s$ è una funzione da $\omega$ a $\omega$, e $(\omega, 0, s)$ è un sistema di Peano.
:::

::: proof
L'insieme $s$ si ricava da $\omega \times \omega$ per separazione, poiché $S(n) \in \omega$ per ogni $n \in \omega$. Ogni $n$ ha esattamente un successore, quindi $s$ è una funzione da $\omega$ a $\omega$. Verifichiamo i tre assiomi della @def:peano-system.

1. $s$ è iniettiva. Sia $S(m) = S(n)$ con $m, n \in \omega$. Poiché $m \in S(m) = n \cup \{n\}$, si ha $m \in n$ oppure $m = n$. Allo stesso modo $n \in m$ oppure $n = m$. Se $m \ne n$, allora $m \in n$ e $n \in m$. Poiché $m$ è transitivo (@prop:zrel-nat-transitive), da $m \in n \in m$ segue $m \in m$, cosa che il @thm:zfc-no-self-member vieta. Quindi $m = n$.
2. $0$ non è un valore di $s$: $n \in S(n)$, quindi $S(n) \ne \emptyset$.
3. L'assioma di induzione è il @thm:zrel-omega-induction.
:::

::: lean thm:zrel-omega-peano
:::

La dimostrazione dell'iniettività usa l'assioma di fondazione, attraverso il @thm:zfc-no-self-member. Senza fondazione possiamo comunque dimostrare $n \notin n$ per ogni $n \in \omega$, per induzione (@exr:zrel-no-self-member-nat). Quindi anche ZF senza fondazione dimostra il teorema.

## Ricorsione

Il teorema di ricorsione di F1 dice che una funzione è determinata dal suo valore in 0 e da una regola per il valore successivo. In ZF si enuncia così.

::: theorem thm:zrel-recursion (Il teorema di ricorsione in ZF)
Sia $X$ un insieme, $a \in X$ e $g \colon X \to X$. Allora esiste esattamente una funzione $f \colon \omega \to X$ tale che
$$ f(0) = a \quad \text{e} \quad f(S(n)) = g(f(n)) \text{ per ogni } n \in \omega . $$
:::

::: proof
Per il @thm:zrel-omega-peano, $(\omega, 0, s)$ è un sistema di Peano, quindi il @thm:recursion-theorem di F1 dà esattamente una tale $f$. La sua dimostrazione è una dimostrazione in ZF. Gli insiemi chiusi di quella dimostrazione sono sottoinsiemi di $\omega \times X$, quindi sono elementi dell'insieme $\mathcal{P}(\omega \times X)$. L'insieme dei chiusi si ricava da $\mathcal{P}(\omega \times X)$ per separazione, e la loro intersezione è un insieme per la @prop:zfc-intersection-set. Ogni altro passo è un passo di logica o un uso degli assiomi di Peano.
:::

::: lean thm:zrel-recursion
:::

La dimostrazione di F1 costruisce $f$ dall'alto, come l'insieme minimo di coppie che obbedisce alle due regole. Una seconda dimostrazione costruisce $f$ dal basso, come unione dei suoi pezzi finiti. Chiamiamo *approssimazione* una funzione $h$ il cui dominio è $S(k)$ per un certo $k \in \omega$, tale che $h(0) = a$ e $h(S(i)) = g(h(i))$ per ogni $i \in k$. Quindi un'approssimazione è un pezzo di $f$ su $\{0, 1, \dots, k\}$. La @fig:zrel-recursion-approx mostra le approssimazioni per $a = 1$ e $g(x) = 2x$.

::: figure fig:zrel-recursion-approx {fig=f3-zrel-recursion-approx width=0.85}
Le approssimazioni della funzione $f$ con $f(0) = 1$ e $f(S(n)) = 2 f(n)$. L'approssimazione $f_k$ è l'insieme delle coppie $(i, 2^i)$ con $i \le k$. Ogni riga è un sottoinsieme della riga successiva, e l'unione di tutte, l'ultima riga, è $f$.
:::

La seconda dimostrazione ha tre passi, e l'@exr:zrel-recursion-proof ti chiede di scriverli.

1. Per ogni $k \in \omega$ esiste esattamente un'approssimazione $f_k$ con dominio $S(k)$. Dimostralo per induzione su $k$: $f_0 = \{(0, a)\}$, e $f_{S(k)} = f_k \cup \{(S(k), g(f_k(k)))\}$.
2. Due approssimazioni coincidono dove sono entrambe definite, quindi $f_j \subseteq f_k$ per $j \in k$.
3. Le approssimazioni sono elementi di $\mathcal{P}(\omega \times X)$, quindi formano un insieme $H$ per separazione. L'unione $f = \bigcup H$ è una funzione con dominio $\omega$, e soddisfa le due regole.

La seconda dimostrazione è quella che si generalizza. Nel Capitolo 4 il dominio è un ordinale invece di $\omega$. Lì, nel passo a un ordinale limite, non c'è un valore precedente, e l'unione dei pezzi è l'unico modo di procedere.

## Ricorsione con una funzione di classe

A volte nessun insieme $X$ contiene in anticipo tutti i valori. La torre della Sezione 1.5 ha $F(0) = \omega$ e $F(S(n)) = \mathcal{P}(F(n))$, e la regola $x \mapsto \mathcal{P}(x)$ è una funzione di classe su tutti gli insiemi. La seconda dimostrazione funziona ancora con una modifica. Ogni approssimazione è un insieme, poiché il suo dominio è finito, e la formula «$h$ è un'approssimazione con dominio $S(k)$» definisce esattamente un $h$ per ogni $k$. Il rimpiazzamento dà l'insieme $H$ di queste approssimazioni, e $\bigcup H$ è la funzione $F$. Quindi il @thm:zrel-recursion vale per funzioni di classe $g$, con il rimpiazzamento al posto dell'insieme $X$. È la formula che la Sezione 1.5 prometteva.

::: check chk:zrel-recursion
1. Dimostra per induzione che $0 \in n$ per ogni $n \in \omega$ diverso da $0$.
2. Sia $f(0) = 0$ e $f(S(n)) = S(S(f(n)))$. Scrivi le approssimazioni $f_0$, $f_1$, $f_2$ come insiemi di coppie.
3. Dove nella dimostrazione del @thm:zrel-omega-peano si usa che $m$ è transitivo?
:::
