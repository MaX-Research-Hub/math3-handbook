---
title: Di nuovo il teorema di Cayley
source: content/F6-category-theory/04-yoneda/01-yon-cayley.md
source_hash: "971f31ff"
translator: agent
reviewed_by: ""
---

Due vecchi risultati collocano una struttura dentro una struttura fatta di insiemi. Il teorema di Cayley colloca un gruppo dentro un gruppo di permutazioni. Un insieme parzialmente ordinato si immerge nei suoi sottoinsiemi, ordinati per inclusione. Questa sezione legge entrambi i risultati nel linguaggio delle categorie e si chiede se lo stesso funzioni per ogni categoria.

## Gruppi

Sia $G$ un gruppo. Per $g \in G$, la moltiplicazione a sinistra $\lambda_g \colon G \to G$ è $h \mapsto g h$. Il teorema di Cayley (@thm:act-cayley) dice che $g \mapsto \lambda_g$ è un omomorfismo iniettivo da $G$ al gruppo $S_G$ delle biiezioni di $G$. È un omomorfismo perché $\lambda_g \lambda_k (h) = g k h = \lambda_{gk}(h)$, ed è iniettivo perché $\lambda_g(1) = g$. La @fig:yon-cayley disegna $\lambda_s$ e $\lambda_t$ per due elementi $s$ e $t$ di $S_3$.

L'immagine di $g \mapsto \lambda_g$ ha una descrizione esatta. Per $k \in G$, sia $\rho_k \colon G \to G$ la moltiplicazione a destra $h \mapsto h k$.

::: theorem thm:yon-cayley (Teorema di Cayley, forma esatta)
Sia $G$ un gruppo. Una biiezione $\sigma \colon G \to G$ commuta con ogni moltiplicazione a destra, $\sigma \circ \rho_k = \rho_k \circ \sigma$ per ogni $k \in G$, esattamente quando $\sigma = \lambda_g$ per un certo $g \in G$. Allora $g = \sigma(1)$. Quindi $G$ è isomorfo al gruppo delle biiezioni di $G$ che commutano con tutte le moltiplicazioni a destra.
:::

::: proof
Per prima cosa, $\lambda_g(h k) = g h k = \lambda_g(h) k$, quindi $\lambda_g \circ \rho_k = \rho_k \circ \lambda_g$. Viceversa, supponiamo che $\sigma$ commuti con tutti i $\rho_k$ e sia $g = \sigma(1)$. Per ogni $k \in G$,
$$ \sigma(k) = \sigma(\rho_k(1)) = \rho_k(\sigma(1)) = g k = \lambda_g(k) . $$
Dunque $\sigma = \lambda_g$, e $g$ è determinato da $\sigma$ come $\sigma(1)$. Insieme al teorema di Cayley, $g \mapsto \lambda_g$ è un isomorfismo da $G$ a questo gruppo di biiezioni.
:::

::: lean thm:yon-cayley
:::

La dimostrazione ricava $\sigma$ da un solo valore, $\sigma(1)$, perché le moltiplicazioni a destra mandano $1$ in ogni elemento. Questo passo è il cuore del lemma di Yoneda.

## Insiemi parzialmente ordinati

Sia $(P, \le)$ un insieme parzialmente ordinato. Un sottoinsieme $D \subseteq P$ è un *insieme discendente* quando $y \le x$ e $x \in D$ implica $y \in D$. Per $x \in P$, l'insieme $\mathord{\downarrow} x = \{ y \in P : y \le x \}$ è un insieme discendente: è l'insieme discendente di $x$.

::: proposition prop:yon-down-sets (L'immersione degli insiemi discendenti)
Sia $P$ un insieme parzialmente ordinato. Per ogni $x, x' \in P$, $x \le x'$ esattamente quando $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$. Quindi $x \mapsto \mathord{\downarrow} x$ è un isomorfismo di insiemi parzialmente ordinati da $P$ alla sua immagine negli insiemi discendenti di $P$, ordinati per inclusione.
:::

::: proof
Sia $x \le x'$. Se $y \le x$, allora $y \le x'$ per transitività, quindi $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$. Viceversa, $x \in \mathord{\downarrow} x$ perché $x \le x$, quindi $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$ dà $x \le x'$. L'applicazione è iniettiva, perché $\mathord{\downarrow} x = \mathord{\downarrow} x'$ dà $x \le x'$ e $x' \le x$, e quindi $x = x'$.
:::

::: lean prop:yon-down-sets
:::

La @fig:yon-down-sets mostra i divisori di $12$, ordinati per divisibilità (@ex:cat-divisors). Questo insieme parzialmente ordinato ha $10$ insiemi discendenti. Sei di essi sono della forma $\mathord{\downarrow} x$, e gli altri quattro, come $\{1, 2, 3\}$, non lo sono.

::: figure fig:yon-down-sets {fig=f6-yon-down-sets width=0.85}
A sinistra: i divisori di $12$, ordinati per divisibilità. A destra: i $10$ insiemi discendenti di questo insieme parzialmente ordinato, ordinati per inclusione, con un arco per ogni inclusione che aggiunge un elemento. I sei insiemi discendenti $\mathord{\downarrow} x$, nel colore d'accento, formano una copia dell'insieme parzialmente ordinato a sinistra. Il programma elenca gli insiemi discendenti, controlla che ce ne siano $10$ e controlla che $x$ divida $x'$ esattamente quando $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$.
:::

## La domanda

Entrambi i risultati guardano un oggetto attraverso i morfismi verso di esso. Nella categoria $\mathsf{B}G$ con un solo oggetto $\ast$, i morfismi sono gli elementi di $G$, e $\lambda_g$ è la composizione con $g$ a sinistra. Nella categoria dell'insieme parzialmente ordinato $P$ c'è un morfismo $y \to x$ esattamente quando $y \le x$, quindi $\mathord{\downarrow} x$ è l'insieme degli oggetti con un morfismo verso $x$.

In una categoria generale $\mathcal{C}$, i morfismi verso un oggetto $X$ sono gli insiemi $\operatorname{Hom}(Y, X)$, uno per ogni oggetto $Y$. Come nel Capitolo 2 formano il funtore Hom $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ (@def:fnt-hom-functors). Questo capitolo pone due domande.

1. $\mathcal{C}$ si immerge in una categoria di funtori $\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$, tramite $X \mapsto \operatorname{Hom}(-, X)$, senza perdita, come $G$ si immerge in $S_G$ e $P$ nei suoi insiemi discendenti?
2. Nella dimostrazione del @thm:yon-cayley, un'applicazione che commuta con le moltiplicazioni a destra è determinata dal suo valore in $1$. Qual è la forma generale di questo passo?

Il lemma di Yoneda della @sec:yon-lemma risponde alla seconda domanda, e l'immersione di Yoneda della @sec:yon-embedding risponde alla prima: sì.

::: check chk:yon-cayley
1. In $\mathbb{Z}/4$, scritto con l'addizione, scrivi la permutazione $\lambda_1$ dei quattro elementi come ciclo.
2. Trova una biiezione di $S_3$ che commuti con ogni moltiplicazione a sinistra ma non sia una moltiplicazione a sinistra.
3. Nei divisori di $12$, elenca $\mathord{\downarrow} 6$ e trova un insieme discendente che non è della forma $\mathord{\downarrow} x$.
:::
