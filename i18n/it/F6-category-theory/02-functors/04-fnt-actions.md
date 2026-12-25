---
title: Le azioni di gruppi come funtori
source: content/F6-category-theory/02-functors/04-fnt-actions.md
source_hash: "6ba79b4c"
translator: agent
reviewed_by: ""
---

Un funtore da una categoria piccola è un ritratto di quella categoria disegnato in un'altra. Quando la categoria piccola è un gruppo, il ritratto è un'azione di gruppo. Quando è un insieme parzialmente ordinato, il ritratto è una famiglia di insiemi con applicazioni tra loro. Questa sezione legge entrambi i casi come funtori.

## Azioni

Sia $G$ un gruppo e $\mathsf{B}G$ la sua categoria con un solo oggetto $\ast$ (@ex:cat-monoid-category). Un funtore $F \colon \mathsf{B}G \to \mathsf{Set}$ dà un insieme $X = F(\ast)$ e, per ogni $g \in G$, un'applicazione $F(g) \colon X \to X$.

::: proposition prop:fnt-actions (Le azioni sono funtori)
Sia $G$ un gruppo. Un funtore $F \colon \mathsf{B}G \to \mathsf{Set}$ è la stessa cosa di un'azione di $G$ sull'insieme $X = F(\ast)$ (@def:act-action): l'azione è $g \cdot x = F(g)(x)$, e il funtore è $F(g) = (x \mapsto g \cdot x)$.
:::

::: proof
Le leggi di un funtore sono $F(1) = 1_X$ e $F(gh) = F(g) \circ F(h)$. Applicate a $x$, diventano $1 \cdot x = x$ e $(gh) \cdot x = g \cdot (h \cdot x)$, i due assiomi di un'azione. Ciascun $F(g)$ è una biiezione, con inversa $F(g^{-1})$, per la @prop:fnt-preserves-iso.
:::

::: lean prop:fnt-actions
:::

La @fig:fnt-action disegna l'azione di $S_3$ su $\{1, 2, 3\}$ in questo modo. Il funtore manda l'unico oggetto nell'insieme dei tre punti, e ogni elemento nella permutazione che gli corrisponde.

::: figure fig:fnt-action {fig=f6-fnt-action width=0.85}
L'azione di $S_3$ su tre punti come funtore $\mathsf{B}S_3 \to \mathsf{Set}$. A sinistra: l'unico oggetto $\ast$ e due dei suoi sei morfismi, $s = (1\,2)$ e $t = (1\,2\,3)$. A destra: l'immagine di $\ast$, l'insieme $\{1, 2, 3\}$, con $s$ disegnato in nero e $t$ nel colore d'accento come applicazioni dei punti. Il programma verifica $F(gh) = F(g) \circ F(h)$ per tutte le $36$ coppie.
:::

La stessa lettura funziona con altre destinazioni.

::: example ex:fnt-actions (Funtori da un gruppo)
1. Un funtore $\mathsf{B}G \to \mathsf{Vect}_K$ dà uno spazio $V$ e un isomorfismo lineare $\rho(g)$ di $V$ per ogni $g$, con $\rho(gh) = \rho(g)\rho(h)$. Questa è una rappresentazione lineare di $G$, un omomorfismo $G \to \mathrm{GL}(V)$. Per $V = K^n$ è un omomorfismo $G \to \mathrm{GL}_n(K)$.
2. Un funtore $\mathsf{B}G \to \mathsf{Top}$ è un'azione di $G$ su uno spazio per omeomorfismi, come quando $\mathbb{Z}$ agisce su $\mathbb{R}$ per traslazioni.
3. Un funtore $\mathsf{B}\mathbb{Z} \to \mathsf{Set}$ è determinato dalla biiezione $F(1)$, poiché $F(n) = F(1)^n$. Quindi è un insieme con una biiezione in sé stesso. Un funtore $\mathsf{B}(\mathbb{N}, +) \to \mathsf{Set}$ è un insieme con un'applicazione in sé stesso, che non è necessariamente una biiezione.
4. Un funtore $\mathsf{B}G \to \mathsf{B}H$ è un omomorfismo $G \to H$, per il punto 4 dell'@ex:fnt-functors. Un funtore $\mathsf{B}G \to \mathsf{Grp}$ è un'azione di $G$ su un gruppo $N$ per automorfismi, il dato di un prodotto semidiretto $N \rtimes G$.
:::

## Diagrammi di insiemi

Sia $P$ un insieme parzialmente ordinato, visto come categoria. Un funtore $F \colon P \to \mathsf{Set}$ dà un insieme $F(p)$ per ogni $p \in P$, e un'applicazione $F(p) \to F(q)$ ogni volta che $p \le q$. Le leggi dicono che l'applicazione per $p \le p$ è l'identità, e che l'applicazione per $p \le r$ è il composto delle applicazioni per $p \le q$ e $q \le r$. Quindi tutti i cammini di applicazioni da $F(p)$ a $F(r)$ coincidono.

::: example ex:fnt-diagrams (Funtori da un insieme parzialmente ordinato)
1. L'insieme parzialmente ordinato $\mathbb{N}$ con il suo ordine usuale. Un funtore $\mathbb{N} \to \mathsf{Set}$ è una successione di insiemi e applicazioni
$$ X_0 \xrightarrow{f_0} X_1 \xrightarrow{f_1} X_2 \xrightarrow{f_2} \cdots , $$
poiché l'applicazione per $m \le n$ deve essere il composto $f_{n-1} \circ \dots \circ f_m$. Qualsiasi successione di applicazioni dà un funtore in questo modo.
2. La categoria $\mathsf{2}$. Un funtore $\mathsf{2} \to \mathsf{Set}$ è un'applicazione $X_0 \to X_1$.
3. L'insieme parzialmente ordinato degli aperti di uno spazio $X$, ordinato per inclusione. La regola che manda $U$ nell'insieme delle applicazioni continue $U \to \mathbb{R}$, e $V \subseteq U$ nella restrizione da $U$ a $V$, inverte l'ordine. Quindi è un funtore dalla categoria opposta di questo insieme parzialmente ordinato a $\mathsf{Set}$. Il Capitolo 12 chiama un tale funtore un prefascio.
:::

In ogni caso un funtore da una categoria piccola $\mathcal{I}$ è un diagramma di forma $\mathcal{I}$ nella destinazione. Il Capitolo 5 prende i limiti di tali diagrammi.

::: check chk:fnt-actions
1. Quale funtore $\mathsf{B}G \to \mathsf{Set}$ dà l'azione di $G$ su sé stesso per moltiplicazione a sinistra? Su sé stesso per coniugio?
2. Un funtore $\mathsf{B}(\mathbb{Z}/2) \to \mathsf{Set}$ è un insieme con quale struttura aggiuntiva?
3. Sia $F \colon \mathbb{N} \to \mathsf{Set}$ con $F(n) = \{0, 1, \dots, n\}$ e le inclusioni come applicazioni. Qual è l'applicazione per $2 \le 5$?
:::
