---
title: Condizioni sulle catene per i moduli
source: content/A6-modules/09-length-krull-schmidt/01-flen-chains.md
source_hash: "8fbfb544"
translator: agent
reviewed_by: ""
---

In questo capitolo $R$ è un anello, non necessariamente commutativo, e un modulo è un $R$-modulo sinistro. A4 ha studiato le condizioni sulle catene per gli ideali di un anello commutativo. Qui le usiamo per i sottomoduli di un modulo su un anello qualsiasi.

## Le due condizioni sulle catene

Un modulo $M$ è noetheriano quando ogni catena ascendente di sottomoduli $N_1 \subseteq N_2 \subseteq \cdots$ si arresta. Per il @thm:noeth-equivalent, questo equivale a dire che ogni insieme non vuoto di sottomoduli ha un elemento massimale, e ogni sottomodulo è finitamente generato. La dimostrazione di quel teorema non usa che $R$ sia commutativo, quindi vale per i moduli sinistri su un anello qualsiasi.

::: definition def:flen-artinian-module (Modulo artiniano)
Un modulo $M$ è un **modulo artiniano** quando ogni catena discendente di sottomoduli
$$ N_1 \supseteq N_2 \supseteq N_3 \supseteq \cdots $$
si arresta: esiste un $n$ tale che $N_m = N_n$ per ogni $m \geq n$.
:::

::: lean def:flen-artinian-module
:::

Come per le catene ascendenti, $M$ è artiniano esattamente quando ogni insieme non vuoto $S$ di sottomoduli ha un elemento minimale. Se $S$ non ha un elemento minimale, scegliamo $N_1 \in S$, poi $N_2 \in S$ con $N_2 \subsetneq N_1$, e così via. Si ottiene così una catena che non si arresta. Se ogni insieme non vuoto $S$ ha un elemento minimale, allora l'insieme degli $N_i$ di una catena ha un elemento minimale $N_n$, e la catena si arresta in $N_n$.

## Quattro esempi

1. Un modulo finito è noetheriano e artiniano, poiché una catena di sottomoduli può crescere o decrescere al più $|M|$ volte.
2. Uno spazio vettoriale $V$ di dimensione finita su un campo $k$ è noetheriano e artiniano, poiché in una catena propria di sottospazi la dimensione cambia a ogni passo.
3. Il $\mathbb{Z}$-modulo $\mathbb{Z}$ è noetheriano, poiché ogni sottogruppo $n\mathbb{Z}$ è generato da un elemento. Non è artiniano: la catena
$$ \mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset 8\mathbb{Z} \supset \cdots $$
non si arresta.
4. Il gruppo di Prüfer $\mathbb{Z}(p^\infty)$ della @def:injf-prufer-group rovescia la situazione.

::: proposition prop:flen-prufer (Il gruppo di Prüfer) {lean="none: the proof needs the chain of subgroups of the Prüfer group, which is not in Lean yet"}
Sia $p$ un numero primo. Il $\mathbb{Z}$-modulo $\mathbb{Z}(p^\infty)$ è artiniano e non noetheriano.
:::

::: proof
Per la @prop:injf-prufer, i sottomoduli diversi da $\mathbb{Z}(p^\infty)$ sono gli $H_k \cong \mathbb{Z}/p^k$, e $H_0 \subset H_1 \subset H_2 \subset \cdots$. Questa catena non si arresta, quindi $\mathbb{Z}(p^\infty)$ non è noetheriano. Sia $N_1 \supseteq N_2 \supseteq \cdots$ una catena discendente. Se tutti i $N_i$ sono $\mathbb{Z}(p^\infty)$, la catena si arresta. Altrimenti qualche $N_i$ è un $H_k$. Allora ogni $N_j$ successivo è uno dei $k + 1$ gruppi $H_0, \dots, H_k$, quindi la catena può scendere al più altri $k$ volte.
:::

La @fig:flen-chains mostra le due catene. In $\mathbb{Z}$ si può scendere all'infinito, e in $\mathbb{Z}(2^\infty)$ si può salire all'infinito. Ogni $H_k$ è ciclico, ma $\mathbb{Z}(p^\infty)$ non è finitamente generato (@exr:flen-prufer-fg).

::: figure fig:flen-chains {fig=a6-flen-chains width=0.9}
A sinistra: la catena discendente $\mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset \cdots$ in $\mathbb{Z}$, che non si arresta. A destra: la catena ascendente $H_0 \subset H_1 \subset H_2 \subset \cdots$ in $\mathbb{Z}(2^\infty)$, dove $H_k$ è formato dai multipli di $1/2^k$ modulo $1$, disegnati come $2^k$ punti sulla $k$-esima circonferenza, che rappresenta $\mathbb{Q}/\mathbb{Z}$. I punti nuovi in $H_k$ sono nel colore in evidenza.
:::

## Sottomoduli, quozienti ed estensioni

Entrambe le condizioni sulle catene passano ai sottomoduli e ai quozienti, e in un'estensione risalgono dai due estremi al termine centrale. La dimostrazione si basa su un lemma sui sottomoduli.

::: lemma lem:flen-modular (Due sottomoduli che coincidono su $N$)
Siano $N$, $A$ e $B$ sottomoduli di $M$ con $A \subseteq B$. Se $A \cap N = B \cap N$ e $A + N = B + N$, allora $A = B$.
:::

::: proof
Sia $b \in B$. Poiché $b \in B + N = A + N$, si ha $b = a + n$ con $a \in A$ e $n \in N$. Allora $n = b - a$ appartiene a $B$, poiché $A \subseteq B$, quindi $n \in B \cap N = A \cap N$. Dunque $b = a + n \in A$.
:::

::: lean lem:flen-modular
:::

::: proposition prop:flen-extension (Sottomoduli, quozienti ed estensioni)
Sia $N$ un sottomodulo di $M$. Allora $M$ è artiniano esattamente quando $N$ e $M/N$ sono artiniani. Lo stesso vale per la condizione noetheriana.
:::

::: proof
Una catena in $N$ è una catena in $M$. Una catena in $M/N$ è l'immagine di una catena di sottomoduli di $M$ che contengono $N$, per la corrispondenza del @thm:modh-isomorphism-theorems. Quindi se $M$ è artiniano, allora $N$ e $M/N$ sono artiniani.

Ora supponiamo che $N$ e $M/N$ siano artiniani, e sia $L_1 \supseteq L_2 \supseteq \cdots$ una catena in $M$. Le catene $L_i \cap N$ in $N$ e $(L_i + N)/N$ in $M/N$ si arrestano, quindi esiste un $n$ tale che $L_m \cap N = L_n \cap N$ e $L_m + N = L_n + N$ per ogni $m \geq n$. Per il @lem:flen-modular con $A = L_m$ e $B = L_n$, si ha $L_m = L_n$. Per il caso noetheriano, usiamo le catene ascendenti e $A = L_n$, $B = L_m$.
:::

::: lean prop:flen-extension
:::

Poiché $(M \oplus M')/M \cong M'$, una somma diretta di due moduli artiniani è artiniana. Per induzione, lo è anche $M^n$ per un modulo artiniano $M$.

::: corollary cor:flen-finitely-generated (Moduli finitamente generati)
Sia $R$ artiniano come modulo sinistro su se stesso. Allora ogni $R$-modulo sinistro finitamente generato è artiniano. Lo stesso vale per la condizione noetheriana.
:::

::: proof
Se $M$ è generato da $m_1, \dots, m_n$, allora l'applicazione $(r_1, \dots, r_n) \mapsto \sum r_i m_i$ manda $R^n$ su $M$. Quindi $M$ è un quoziente di $R^n$, che è artiniano per la @prop:flen-extension.
:::

::: lean cor:flen-finitely-generated
:::

La generazione finita è necessaria. Un campo $k$ è un anello artiniano, ma il $k$-modulo $k^{(\mathbb{N})}$ delle successioni finite non è artiniano. I sottospazi $W_k$ delle successioni che sono $0$ nelle prime $k$ posizioni decrescono all'infinito.

::: check chk:flen-chains
1. Il $\mathbb{Z}$-modulo $\mathbb{Z} \oplus \mathbb{Z}/4$ è noetheriano? È artiniano?
2. Trova una catena discendente in $\mathbb{Z}(3^\infty) \oplus \mathbb{Z}$ che non si arresta, e una catena ascendente.
3. Sia $V$ uno spazio vettoriale di dimensione infinita su $k$. Scrivi una catena ascendente e una catena discendente di sottospazi che non si arrestano.
:::
