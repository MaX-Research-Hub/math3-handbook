---
title: I teoremi del funtore aggiunto
source: content/F6-category-theory/07-adjoint-functor-theorems/index.md
source_hash: "804940be"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha dimostrato che un aggiunto destro conserva i limiti. Questo capitolo chiede il viceversa: se un funtore conserva i limiti, ha un aggiunto sinistro? La risposta in generale è no. La @fig:aft-question mostra un funtore che conserva tutti i limiti e non ha un aggiunto sinistro, dall'opposto della categoria degli ordinali alla categoria con un solo oggetto.

::: figure fig:aft-question {fig=f6-aft-question width=0.85}
Un funtore che conserva i limiti e non ha un aggiunto sinistro. Gli ordinali formano una categoria $\mathsf{Ord}$, con un morfismo da $\alpha$ a $\beta$ quando $\alpha \le \beta$. A sinistra: la categoria opposta $\mathsf{Ord}^{\mathrm{op}}$, con gli ordinali $0$, $1$, $2$, $\omega$, $\omega + 1$ e una freccia da ciascuno di essi a quello immediatamente più piccolo. Mostra anche il funtore $G$ da $\mathsf{Ord}^{\mathrm{op}}$ alla categoria $\mathbf{1}$ con un solo oggetto $\ast$, e l'aggiunto sinistro mancante, tratteggiato, che manderebbe $\ast$ in un estremo superiore di tutti gli ordinali. A destra: i troncamenti $\{0, 1, \dots, n\}$ di $\mathsf{Ord}^{\mathrm{op}}$ per $n \le 4$, ciascuno con il suo oggetto iniziale $n$ segnato. L'oggetto iniziale sale al crescere di $n$, e $\mathsf{Ord}^{\mathrm{op}}$ stessa non ne ha nessuno. Il programma prende ciascun troncamento con $n \le 8$. Verifica che ogni sottoinsieme non vuoto ha un estremo inferiore, il suo elemento massimo, e che $n$ è l'unico oggetto con un morfismo verso ogni oggetto. Verifica anche che un insieme di oggetti è debolmente iniziale esattamente quando contiene $n$.
:::

Il problema nella @fig:aft-question è la grandezza. La categoria $\mathsf{Ord}^{\mathrm{op}}$ ha tutti i limiti, ma è troppo grande per avere un oggetto iniziale. Freyd trovò la condizione aggiuntiva necessaria, un limite alla grandezza chiamato condizione dell'insieme delle soluzioni, e dimostrò che è sufficiente [@freyd1964]. Con essa, un funtore da una categoria completa ha un aggiunto sinistro esattamente quando conserva i limiti. Questo è il teorema generale del funtore aggiunto. Una seconda forma, il teorema speciale del funtore aggiunto, sostituisce la condizione dell'insieme delle soluzioni con condizioni sulla sola categoria.

I teoremi forniscono oggetti liberi senza una costruzione. Il gruppo libero esiste perché il funtore dimenticante dei gruppi conserva i limiti e un gruppo generato da un insieme $S$ ha al massimo $\max(|S|, \aleph_0)$ elementi. Non servono parole ridotte. La compattificazione di Stone-Čech esiste perché gli spazi compatti di Hausdorff hanno tutti i limiti e uno spazio di Hausdorff con un sottoinsieme denso $D$ ha al massimo $2^{2^{|D|}}$ punti. I teoremi decidono anche quando un funtore verso $\mathsf{Set}$ è rappresentabile. Alcuni funtori non soddisfano la condizione di grandezza: le algebre di Boole complete non hanno oggetti liberi, per un teorema di Gaifman e Hales [@gaifman1964; @hales1964].

Un pacchetto Go `aft` calcola i casi finiti. Trova l'aggiunto sinistro di un'applicazione tra reticoli finiti che conserva gli estremi inferiori, come oggetto iniziale di ciascuna categoria comma, e l'oggetto iniziale di un preordine finito a partire da un insieme debolmente iniziale. Elenca anche i sottogruppi di un gruppo finito generati dalle immagini di un insieme finito, un insieme delle soluzioni in forma finita.

## Obiettivi

Dopo questo capitolo sei in grado di:

- spiegare perché un funtore che conserva i limiti non necessariamente ha un aggiunto sinistro, con gli ordinali e le algebre di Boole complete come esempi;
- definire insiemi debolmente iniziali, categorie comma e la condizione dell'insieme delle soluzioni, e trovare insiemi delle soluzioni per i funtori dimenticanti dell'algebra;
- dimostrare che una categoria completa con un insieme debolmente iniziale ha un oggetto iniziale, e che una categoria completa piccola è un preordine;
- enunciare e dimostrare il teorema generale del funtore aggiunto, e usarlo per costruire gruppi liberi, abelianizzazioni e la compattificazione di Stone-Čech;
- definire sottooggetti, categorie ben potenziate e insiemi coseparatori, e trovarli in $\mathsf{Set}$, $\mathsf{Grp}$, spazi vettoriali e spazi compatti di Hausdorff;
- enunciare e dimostrare il teorema speciale del funtore aggiunto, e usare l'intervallo $[0, 1]$ per costruire ancora una volta la compattificazione di Stone-Čech;
- decidere quando un funtore verso $\mathsf{Set}$ è rappresentabile, e calcolare aggiunti sinistri di applicazioni tra reticoli finiti con un programma.

## Prerequisiti

Dal Capitolo 1 servono [[locally-small-category|categorie localmente piccole]], [[preorder|preordini]] e [[monomorphism|monomorfismi]]. Dal Capitolo 4 servono [[representable-functor|funtori rappresentabili]] e la [[category-of-elements|categoria degli elementi]]. Dal Capitolo 5 servono [[initial-object|oggetti iniziali]], [[categorical-product|prodotti]], [[equalizer|equalizzatori]], [[pullback-square|pullback]] e [[complete-category|categorie complete]]. Dal Capitolo 6 servono [[adjunction|aggiunzioni]], [[universal-arrow|frecce universali]] e il fatto che i aggiunti destri conservano i limiti. Da A3 serve il [[free-group|gruppo libero]] (A3, Capitolo 11). Da F3 servono [[cardinal-exponentiation|potenze di cardinali]] e gli [[aleph|aleph]] (F3, Capitolo 6). Da G1 serve il teorema di Tychonoff (@thm:tych-tychonoff), gli [[top-compact-space|spazi compatti]] e la [[stone-cech-compactification|compattificazione di Stone-Čech]] (G1, Capitoli 5 e 9).
