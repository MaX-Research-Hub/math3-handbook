---
title: Prime conseguenze
source: content/G17-geometric-group-theory/08-property-t/03-kazh-first.md
source_hash: "17271e5b"
translator: agent
reviewed_by: ""
---

Per usare la proprietà (T) servono rappresentazioni. Ogni azione di $G$ su un insieme $X$ ne dà una: $G$ agisce su $\ell^2(X)$ con $(\pi(g)f)(x) = f(g^{-1}x)$. Allora $\pi(g)\delta_x = \delta_{gx}$ per la funzione $\delta_x$ che vale $1$ in $x$ e $0$ altrove. Una funzione invariante è costante su ogni orbita, e vale $0$ su ogni orbita infinita.

::: theorem thm:kazh-generated (Finitamente generato)
Sia $(S, \varepsilon)$ una coppia di Kazhdan di $G$. Allora $S$ genera $G$. Quindi un gruppo con la proprietà (T) è finitamente generato.
:::

::: proof
Sia $H$ il sottogruppo generato da $S$, e fai agire $G$ su $\ell^2(G/H)$. Ogni $s \in S$ fissa $\delta_H$, poiché $sH = H$. Quindi $\delta_H$ è $(S, \varepsilon)$-invariante, ed esiste una funzione invariante $\neq 0$. Poiché $G/H$ è un'unica orbita, è finita. Sia $m$ il suo numero di punti.

Supponi che $m \geq 2$. Ora fai agire $G$ sullo spazio delle funzioni su $G/H$ di somma $0$. La funzione $\delta_H - \frac1m$ sta in questo spazio, non è $0$, e ogni $s \in S$ la fissa. Quindi lo spazio contiene una funzione invariante $\neq 0$. Ma questa funzione è costante e ha somma $0$: una contraddizione. Quindi $m = 1$ e $H = G$.
:::

La dimostrazione non usa nessuna ipotesi di numerabilità. Per esempio $\mathbb{Q}$, il gruppo $SL(3, \mathbb{Q})$ e il gruppo di tutte le permutazioni di $\mathbb{N}$ non hanno la proprietà (T).

::: proposition prop:kazh-quotient (Quozienti)
Sia $q \colon G \to Q$ un omomorfismo suriettivo. Se $(S, \varepsilon)$ è una coppia di Kazhdan di $G$, allora $(q(S), \varepsilon)$ è una coppia di Kazhdan di $Q$.
:::

::: proof
Sia $\pi$ una rappresentazione unitaria di $Q$. Allora $\pi \circ q$ è una rappresentazione di $G$ sullo stesso spazio. Ha gli stessi vettori invarianti, e un vettore $(q(S), \varepsilon)$-invariante di $\pi$ è $(S, \varepsilon)$-invariante per $\pi \circ q$.
:::

::: corollary cor:kazh-abelian (Abelianizzazione finita)
Se $G$ ha la proprietà (T), allora $G / [G, G]$ è finito. In particolare, non esiste un omomorfismo suriettivo $G \to \mathbb{Z}$.
:::

::: proof
Il gruppo $\mathbb{Z}$ non ha la proprietà (T). Per l'@eq:kazh-shift la sua rappresentazione su $\ell^2(\mathbb{Z})$ ha vettori quasi invarianti, e non ha vettori invarianti $\neq 0$. Quindi $\mathbb{Z}$ non è un quoziente di $G$. Il gruppo $G/[G, G]$ è abeliano e finitamente generato per il @thm:kazh-generated. Se fosse infinito, avrebbe $\mathbb{Z}$ come fattore diretto (@thm:fab-structure), e $\mathbb{Z}$ sarebbe un quoziente di $G$.
:::

Questo esclude i gruppi liberi non abeliani e i gruppi fondamentali delle superfici orientabili chiuse di genere almeno $1$. Non esclude $SL(2, \mathbb{Z})$, la cui abelianizzazione ha $12$ elementi (@cor:bsth-sl2-free). Torneremo su questo gruppo nella sezione successiva.

A meno di un fattore, le funzioni $f_n$ su $\mathbb{Z}$ sono le funzioni indicatrici di insiemi con bordo piccolo. I gruppi che hanno insiemi così sono i gruppi amenabili del Capitolo 7.

::: theorem thm:kazh-amenable (Gruppi amenabili con la proprietà (T))
Un gruppo amenabile con la proprietà (T) è finito.
:::

::: proof
Sia $(S, \varepsilon)$ una coppia di Kazhdan del gruppo amenabile $G$. Per il @thm:kazh-generated l'insieme $S$ genera $G$, e lo genera anche l'insieme simmetrico $S' = S \cup S^{-1}$. Per la @def:amen-group e il @thm:amen-invariant si ha $h(G, S') = 0$. Quindi esiste un insieme finito non vuoto $F \subseteq G$ con $|\partial F| < \frac12\varepsilon^2|F|$.

Fai agire $G$ su $\ell^2(G)$ con $(\rho(g)f)(x) = f(xg)$, e sia $f = |F|^{-1/2}\,1_F$. La funzione $\rho(s)1_F$ è la funzione indicatrice di $Fs^{-1}$. Gli insiemi $F$ e $Fs^{-1}$ hanno lo stesso numero di elementi, quindi per $s \in S'$ l'@eq:amen-count dà
$$ \| \rho(s)f - f \|^2 = \frac{|Fs^{-1} \setminus F| + |F \setminus Fs^{-1}|}{|F|} = \frac{2|Fs^{-1} \setminus F|}{|F|} \leq \frac{2|\partial F|}{|F|} < \varepsilon^2 . $$
Quindi $f$ è $(S, \varepsilon)$-invariante, ed esiste una funzione $\neq 0$ in $\ell^2(G)$ fissata da tutti i $\rho(g)$. È costante, quindi $G$ è finito.
:::

Vale anche di più: l'immagine di un gruppo con la proprietà (T) in un gruppo amenabile è finita, poiché l'immagine è amenabile e ha la proprietà (T). Esistono molti gruppi tra queste due classi. Il gruppo libero $F_2$ non è amenabile e non ha la proprietà (T).

::: check chk:kazh-first
1. Dimostra che $SL(3, \mathbb{Q})$ non è finitamente generato. Perché ne segue che non ha la proprietà (T)?
2. Il gruppo $\mathbb{Z}/2 * \mathbb{Z}/3$ ha abelianizzazione finita. Di quale ordine?
3. Sia $G$ un gruppo con la proprietà (T) e sia $f \colon G \to H$ un omomorfismo in un gruppo di crescita polinomiale. Che cosa puoi dire di $f(G)$?
:::
