---
title: Quattro esempi
source: content/F6-category-theory/08-monads/01-mnd-examples.md
source_hash: "0d6117f1"
translator: agent
reviewed_by: ""
---

Questa sezione descrive quattro funtori $T \colon \mathsf{Set} \to \mathsf{Set}$. Ciascuno è dotato di un'applicazione $\eta_X \colon X \to T(X)$ e di un'applicazione $\mu_X \colon T(T(X)) \to T(X)$ per ogni insieme $X$. Verifichiamo tre equazioni per ciascuno di essi su un insieme con due elementi. La @sec:mnd-definition trasforma le equazioni in una definizione.

## Liste

Per un insieme $X$, sia $X^\ast$ l'insieme delle liste finite $[x_1, \dots, x_n]$ di elementi di $X$, con la lista vuota $[\,]$ per $n = 0$. Un'applicazione $f \colon X \to Y$ induce l'applicazione $f^\ast \colon X^\ast \to Y^\ast$ che applica $f$ a ogni elemento. Questo è un funtore, il funtore delle liste $T(X) = X^\ast$. L'applicazione $\eta_X$ manda $x$ nella lista $[x]$ di lunghezza uno. L'applicazione $\mu_X \colon (X^\ast)^\ast \to X^\ast$ appiattisce una lista di liste: scrive gli elementi della prima lista, poi quelli della seconda, e così via. La figura d'apertura del capitolo, la @fig:mnd-list, mostra $\mu_X$ su una lista di liste.

Sia $X = \{a, b\}$ e $w = [a, b]$. Valgono tre equazioni.

1. $\mu_X(\eta_{X^\ast}(w)) = \mu_X([[a, b]]) = [a, b]$. Avvolgere l'intera lista e poi appiattire non cambia nulla.
2. $\mu_X(\eta_X^\ast(w)) = \mu_X([[a], [b]]) = [a, b]$. Avvolgere ogni elemento e poi appiattire non cambia nulla.
3. Per una lista di liste di liste, non importa se si appiattisce prima il livello interno o quello esterno. Per $[[[a], [b]], [[a, b]]]$, il primo modo dà $[[a, b], [a, b]]$ e il secondo dà $[[a], [b], [a, b]]$. Entrambi si appiattiscono in $[a, b, a, b]$.

Le applicazioni $\eta$ e $\mu$ sono naturali. Rinominare gli elementi tramite $f$ e poi avvolgere è la stessa cosa che avvolgere e poi rinominare. Lo stesso vale per l'appiattimento.

## Valori che possono mancare

Per un insieme $X$, sia $X + 1 = X \sqcup \{\ast\}$, l'insieme $X$ con un nuovo punto. Un'applicazione $f \colon X \to Y$ induce l'applicazione $f + 1$ che coincide con $f$ su $X$ e manda $\ast$ in $\ast$. Chiamiamo $T(X) = X + 1$ il funtore Maybe («forse»), poiché un elemento di $T(X)$ è un elemento di $X$ o il nulla. L'applicazione $\eta_X \colon X \to X + 1$ è l'inclusione. L'insieme $T(T(X)) = X \sqcup \{\ast\} \sqcup \{\ast'\}$ ha due nuovi punti, quello interno $\ast$ e quello esterno $\ast'$. L'applicazione $\mu_X$ mantiene i punti di $X$ e manda sia $\ast$ sia $\ast'$ in $\ast$.

Per $X = \{a, b\}$, l'insieme $T(X) = \{a, b, \ast\}$ ha $3$ elementi e $T(T(X))$ ne ha $4$. L'applicazione $\mu_X \circ \eta_{T(X)}$ manda $a$, $b$ e $\ast$ in sé stessi, e lo stesso fa $\mu_X \circ T(\eta_X)$. Su $T(T(T(X)))$, che ha $5$ elementi, sia $\mu_X \circ T(\mu_X)$ sia $\mu_X \circ \mu_{T(X)}$ mantengono $a$ e $b$ e mandano i $3$ nuovi punti in $\ast$.

## Sottoinsiemi

L'[[power-set|insieme delle parti]] $\mathcal{P}(X)$ è l'insieme di tutti i sottoinsiemi di $X$. Un'applicazione $f$ induce l'applicazione immagine $\mathcal{P}(f)(A) = f(A)$. L'applicazione $\eta_X$ manda $x$ in $\{x\}$. Un elemento di $\mathcal{P}(\mathcal{P}(X))$ è un insieme $\mathcal{A}$ di sottoinsiemi, e $\mu_X(\mathcal{A}) = \bigcup \mathcal{A}$ è la loro unione. Per $X = \{a, b\}$, l'insieme $\mathcal{P}(X)$ ha $4$ elementi e $\mathcal{P}(\mathcal{P}(X))$ ne ha $16$. La @fig:mnd-power-set mostra l'applicazione unione su questi $16$ insiemi.

::: figure fig:mnd-power-set {fig=f6-mnd-power-set width=0.95}
La moltiplicazione della monade delle parti su $X = \{a, b\}$ è l'applicazione unione da $\mathcal{P}(\mathcal{P}(X))$ a $\mathcal{P}(X)$. Ciascuno dei $16$ insiemi di sottoinsiemi di $X$ si trova sopra la propria unione. Le fibre sopra $\varnothing$, $\{a\}$, $\{b\}$ e $X$ hanno $2$, $2$, $2$ e $10$ membri. Un insieme di sottoinsiemi ha unione $X$ quando contiene $X$, il che dà $8$, oppure quando contiene $\{a\}$ e $\{b\}$ ma non $X$, il che dà altri $2$. Il programma calcola l'unione di ciascuno dei $16$ insiemi di sottoinsiemi e conta le fibre.
:::

Le tre equazioni valgono. L'unione di $\{A\}$ è $A$, l'unione dei singoletti $\{x\}$ per $x \in A$ è $A$, e l'unione di unioni è l'unione di tutti gli insiemi coinvolti.

## Azioni di un gruppo

Sia $G$ un gruppo con identità $e$. Sia $T(X) = G \times X$, con $T(f)(g, x) = (g, f(x))$. Poniamo $\eta_X(x) = (e, x)$ e $\mu_X(h, (g, x)) = (hg, x)$. Per $G = \mathbb{Z}/2 = \{0, 1\}$ e $X = \{a, b\}$, l'insieme $T(X)$ ha $4$ elementi e $T(T(X))$ ne ha $8$. Per esempio $\mu_X(1, (1, a)) = (0, a)$. Le equazioni unitarie dicono $(e g, x) = (g, x) = (g e, x)$. La terza equazione dice $((kh)g, x) = (k(hg), x)$, la legge associativa di $G$.

## Ciò che gli esempi hanno in comune

In ogni esempio $T$ è un funtore, e $\eta$ e $\mu$ sono trasformazioni naturali. Le tre equazioni sono
$$ \mu_X \circ \eta_{T(X)} = 1_{T(X)} , \qquad \mu_X \circ T(\eta_X) = 1_{T(X)} , \qquad \mu_X \circ T(\mu_X) = \mu_X \circ \mu_{T(X)} . $$
Sembrano le leggi di un monoide, con $\mu$ come prodotto e $\eta$ come unità. Per la monade delle azioni sono le leggi del gruppo $G$. La prossima sezione le trasforma in una definizione.

::: check chk:mnd-examples
1. Calcola $\mu_X$ di $[[b], [\,], [a, b], [a]]$ per la monade delle liste, e calcola $\eta_X^\ast([b, a])$.
2. Nella monade delle parti su $\{a, b\}$, elenca i due insiemi di sottoinsiemi la cui unione è $\{a\}$.
3. Per la monade delle azioni con $G = \mathbb{Z}/3$, calcola $\mu_X(2, (2, x))$ e $\mu_X(\eta_{T(X)}(1, x))$.
:::
