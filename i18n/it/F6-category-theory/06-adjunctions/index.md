---
title: Aggiunzioni
source: content/F6-category-theory/06-adjunctions/index.md
source_hash: "9b93baca"
translator: agent
reviewed_by: ""
---

Ogni volume precedente aveva un oggetto libero. Il gruppo libero su un insieme, il gruppo abeliano libero, il modulo libero con una base data e l'anello dei polinomi hanno ciascuno una proprietà universale. Un omomorfismo che parte dall'oggetto libero è la stessa cosa di un'applicazione che parte dall'insieme dei generatori. La @fig:adj-free illustra questo per un'applicazione da un insieme di due lettere al gruppo simmetrico $S_3$.

::: figure fig:adj-free {fig=f6-adj-free width=0.85}
Un'applicazione da un insieme a due elementi a $S_3$ e l'omomorfismo dal gruppo libero che essa definisce. A sinistra: l'insieme $S = \{a, b\}$, l'inclusione dei generatori $\eta_S \colon S \to U F(S)$, un'applicazione $\varphi \colon S \to U(S_3)$ e l'omomorfismo $\bar\varphi \colon F(S) \to S_3$, con l'applicazione sottostante $U(\bar\varphi)$ tratteggiata e $U(\bar\varphi) \circ \eta_S = \varphi$. A destra: le parole $e$, $a$, $b$, $ab$, $ba$ e $b^2$ di $F(S)$ e le loro immagini in $S_3$, per $\varphi(a) = (1\,2)$ e $\varphi(b) = (1\,2\,3)$. Il programma valuta ogni parola ridotta di lunghezza al massimo $4$. Verifica che $\bar\varphi(uv) = \bar\varphi(u) \bar\varphi(v)$ per tutte le $u$ e $v$ tali che $uv$ abbia lunghezza al massimo $4$, che $\bar\varphi$ coincide con $\varphi$ su $a$ e $b$ e che $\bar\varphi$ è suriettiva su $S_3$.
:::

In questo capitolo si legge la proprietà universale come una biiezione tra due insiemi Hom, uno in ciascuna di due categorie:
$$ \mathsf{Grp}(F(S), G) \cong \mathsf{Set}(S, U(G)) . $$
Qui $F$ è il funtore libero e $U$ è il funtore dimenticante. La biiezione è naturale in $S$ e in $G$, e una tale biiezione naturale è un'aggiunzione. Il funtore libero è aggiunto sinistro del funtore dimenticante.

Le aggiunzioni sono ovunque. L'abelianizzazione di un gruppo, le topologie discreta e indiscreta, il prodotto e il coprodotto, la legge esponenziale per applicazioni tra spazi e la chiusura di un sottoinsieme sono tutti aggiunti. Un'aggiunzione ha un'unità e una counità, due trasformazioni naturali che soddisfano due identità triangolari, e queste forniscono una seconda definizione. Un aggiunto destro conserva i limiti, quindi il funtore dimenticante dei gruppi conserva i limiti perché ha un aggiunto sinistro. Tra insiemi parzialmente ordinati, un'aggiunzione è una connessione di Galois. Sugli oggetti nei quali l'unità e la counità sono isomorfismi, ogni aggiunzione è un'equivalenza.

Un pacchetto Go `galois` calcola gli aggiunti di applicazioni monotone tra insiemi parzialmente ordinati finiti e i loro operatori di chiusura. Verifica anche le identità triangolari di un'aggiunzione tra categorie finite date per tabelle.

## Obiettivi

Dopo questo capitolo sei in grado di:

- scrivere le proprietà universali di gruppi liberi, moduli liberi, anelli di polinomi e abelianizzazioni come biiezioni naturali di insiemi Hom;
- definire un'aggiunzione tramite insiemi Hom, tramite un'unità e una counità con le identità triangolari e tramite frecce universali, e passare da una definizione all'altra;
- riconoscere le aggiunzioni standard tra insiemi, gruppi, anelli, spazi e insiemi parzialmente ordinati, e decidere in casi semplici se un funtore ha un aggiunto sinistro o destro;
- descrivere una sottocategoria riflessiva e calcolare il riflesso nei gruppi abeliani, negli spazi di Hausdorff e negli spazi compatti di Hausdorff;
- dimostrare che gli aggiunti sono unici, che le aggiunzioni si compongono e che gli aggiunti destri conservano i limiti, e usarlo per dimostrare che un funtore non ha un aggiunto;
- calcolare connessioni di Galois tra insiemi parzialmente ordinati finiti, i loro operatori di chiusura e i loro elementi chiusi, con un programma;
- trasformare un'equivalenza di categorie in un'equivalenza aggiunta e restringere un'aggiunzione a un'equivalenza.

## Prerequisiti

Dal Capitolo 2 servono [[functor|funtori]], [[forgetful-functor|funtori dimenticanti]], [[natural-transformation|trasformazioni naturali]] e [[natural-isomorphism|isomorfismi naturali]]. Dal Capitolo 3 servono [[equivalence-of-categories|equivalenze di categorie]] e [[fully-faithful-functor|funtori pienamente fedeli]]. Dal Capitolo 4 servono [[representable-functor|funtori rappresentabili]], [[universal-element|elementi universali]] e il [[yoneda-lemma|lemma di Yoneda]]. Dal Capitolo 5 servono [[categorical-limit|limiti]], [[categorical-colimit|colimiti]] e la [[preserves-limits|conservazione dei limiti]]. Da A3 servono il [[free-group|gruppo libero]] (A3, Capitolo 11) e l'[[abelianization|abelianizzazione]] (A3, Capitolo 3). Da A4 servono gli [[polynomial-ring|anelli di polinomi]] (A4, Capitolo 5) e i [[free-module|moduli liberi]] (A4, Capitolo 8). Da G1 servono le topologie [[discrete-topology|discreta]] e [[indiscrete-topology|indiscreta]], la [[kuratowski-closure-operator|chiusura di Kuratowski]] (G1, Capitolo 1), la [[stone-cech-compactification|compattificazione di Stone-Čech]] (G1, Capitolo 9) e la [[compact-open-topology|topologia compatto-aperta]] (G1, Capitolo 12).
