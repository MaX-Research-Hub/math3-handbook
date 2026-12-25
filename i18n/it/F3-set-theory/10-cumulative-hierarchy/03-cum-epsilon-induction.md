---
title: Induzione ∈ e ricorsione ∈
source: content/F3-set-theory/10-cumulative-hierarchy/03-cum-epsilon-induction.md
source_hash: "4ab0dc9a"
translator: agent
reviewed_by: ""
---

L'induzione su $\omega$ dimostra un enunciato per ogni numero naturale a partire dal caso dei numeri minori. La fondazione dà lo stesso principio per tutti gli insiemi, con $\in$ al posto di $<$.

::: theorem thm:cum-epsilon-induction (Induzione ∈)
Sia $\varphi(x)$ una formula, eventualmente con parametri. Supponiamo che per ogni insieme $x$, se $\varphi(y)$ vale per ogni $y \in x$, allora vale $\varphi(x)$. Allora $\varphi(x)$ vale per ogni insieme $x$.
:::

::: proof
Supponiamo che $\varphi(x)$ non valga per un certo $x$. Tra gli insiemi per cui $\varphi$ non vale, scegliamo uno di rango minimo, per il @thm:cum-foundation-hierarchy e il buon ordinamento degli ordinali; chiamiamolo $x$. Ogni $y \in x$ ha rango minore per la @prop:cum-rank-properties, quindi $\varphi(y)$ vale. Per l'ipotesi, $\varphi(x)$ vale, e questa è una contraddizione.
:::

::: lean thm:cum-epsilon-induction
:::

Il principio è l'**induzione ∈**. Puoi dimostrarlo anche con la chiusura transitiva al posto del rango: applica la fondazione all'insieme degli elementi di $\operatorname{TC}(\{x\})$ per cui $\varphi$ non vale. Ecco un primo uso.

::: example ex:cum-no-cycles (Nessun ciclo di appartenenza)
Nessun insieme $x$ soddisfa $x \in x$. Sia $\varphi(x)$ la formula che dice $x \notin x$. Supponiamo che $\varphi(y)$ valga per ogni $y \in x$. Se $x \in x$, allora $y = x$ è un elemento di $x$ con $y \in y$, il che contraddice $\varphi(y)$. Quindi $\varphi(x)$ vale, e $\varphi$ vale per tutti gli insiemi per il @thm:cum-epsilon-induction. Lo stesso ragionamento con $\varphi(x)$ che dice «non esiste un $y$ con $x \in y \in x$» esclude i cicli di lunghezza 2. Il @thm:zfc-no-self-member ha dimostrato il primo fatto direttamente dall'assioma di fondazione.
:::

La ricorsione segue dall'induzione, come nel Capitolo 4. La relazione $\in$ sulla classe $V$ è ben fondata (@prop:tfr-epsilon-well-founded), e gli elementi di un insieme formano un insieme. Quindi il @thm:tfr-recursion-wf si applica a essa.

*Ricorsione ∈.* Sia $G$ una funzione di classe su $V$. Esiste esattamente una funzione di classe $F$ su $V$ tale che
$$
F(x) = G(F \restriction x) \quad \text{per ogni insieme } x ,
$$ {#eq:cum-epsilon-recursion}
dove $F \restriction x = \{(y, F(y)) : y \in x\}$. Esistenza e unicità seguono entrambe dal @thm:tfr-recursion-wf per la relazione $\in$, e l'unicità segue anche dall'induzione ∈.

Il rango è una ricorsione di questo tipo. Per la @prop:cum-rank-properties, punto 3, il rango soddisfa l'@eq:cum-epsilon-recursion con $G(f) = \sup\{f(y) + 1 : y \in \operatorname{dom} f\}$. Altri libri prendono questa come definizione di rango, e allora la @prop:cum-rank-properties, punto 1 diventa un teorema. Anche la chiusura transitiva è una ricorsione:
$$
\operatorname{TC}(x) = x \cup \bigcup \{\operatorname{TC}(y) : y \in x\} .
$$ {#eq:cum-tc-recursion}
I due membri sono insiemi transitivi che contengono $x$, e ciascuno è contenuto in ogni insieme transitivo che contiene $x$. Quindi sono uguali, e i test della Sezione 10.2 verificano l'@eq:cum-tc-recursion sui codici minori di $16384$. Il collasso di Mostowski del @thm:tfr-mostowski, $\pi(x) = \{\pi(y) : y \mathrel{R} x\}$, è una ricorsione dello stesso tipo su una relazione ben fondata $R$.

::: check chk:cum-epsilon-induction
1. Sia $\varphi(x)$ la proprietà «$x$ appartiene a qualche stadio $V_\alpha$». Dimostra che $\varphi$ soddisfa l'ipotesi del @thm:cum-epsilon-induction senza usare l'assioma di fondazione. Quale assioma si usa in quel passo?
2. Definisci per ricorsione su $\in$ una funzione $F$ con $F(x) = 0$ per $x = \emptyset$ e $F(x) = \sup\{F(y) : y \in x\} + 1$ negli altri casi. $F$ è il rango?
:::
