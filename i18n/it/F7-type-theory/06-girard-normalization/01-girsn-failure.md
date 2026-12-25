---
title: "Perché il metodo di Tait non funziona"
source: content/F7-type-theory/06-girard-normalization/01-girsn-failure.md
source_hash: "d776fd90"
translator: agent
reviewed_by: ""
---

Il metodo di Tait definisce un insieme $\mathrm{Red}_A$ per ogni tipo $A$ per ricorsione su $A$, e l'insieme di $A \to B$ usa gli insiemi dei tipi più piccoli $A$ e $B$. Questa sezione cerca di estendere la definizione a $\forall X.A$, incontra un circolo vizioso e descrive la soluzione di Girard.

## I termini della dimostrazione

Come nella @sec:stlc-tait, la dimostrazione lavora con λ-termini puri e con il Sistema F nello stile di Curry (@sec:sysf-rules). Il termine di un giudizio di tipizzazione è un termine puro, e le due regole per $\forall$ non lo modificano. SN è l'insieme dei termini puri fortemente normalizzanti, e $\nu(M)$ per $M \in \mathrm{SN}$ è la lunghezza della riduzione più lunga di $M$. Un risultato nello stile di Curry dà un risultato nello stile di Church attraverso la cancellazione $|M|$, come mostra il lemma seguente.

::: lemma lem:girsn-erasure (Cancellazione e normalizzazione forte)
Sia $M$ un termine del Sistema F nello stile di Church. Se $|M|$ è fortemente normalizzante, allora anche $M$ lo è.
:::

::: proof
Sia $\Lambda(M)$ il numero di simboli $\Lambda$ in $M$. Un passo $\beta\forall$ $(\Lambda X.P)\,[B] \to_\beta P[X := B]$ elimina una $\Lambda$ e non ne aggiunge nessuna, perché sostituire un tipo a $X$ non inserisce termini da nessuna parte. Quindi abbassa $\Lambda(M)$ di $1$ e non cambia la cancellazione. Un passo $\beta$ di $M$ dà un passo $\beta$ di $|M|$ (@sec:sysf-rules). Supponiamo che $M$ abbia una riduzione infinita. Tra due passi $\beta$ ci sono solo un numero finito di passi $\beta\forall$, poiché ciascuno abbassa $\Lambda$, quindi la riduzione ha infiniti passi $\beta$. Le loro cancellazioni formano una riduzione infinita di $|M|$, che non esiste.
:::

::: lean lem:girsn-erasure
:::

Basta quindi dimostrare che ogni termine tipabile nello stile di Curry appartiene a SN. Nel resto del capitolo, «termine» significa un λ-termine puro.

## Il circolo vizioso

La prima condizione da provare per $\forall$ chiede che un termine polimorfo sia riducibile in ogni istanza:
$$ M \in \mathrm{Red}_{\forall X.A} \quad\text{se}\quad M \in \mathrm{Red}_{A[X := B]} \text{ per ogni tipo } B. $$ {#eq:girsn-tait-forall}
Nello stile di Curry la regola ${\forall}\mathrm{E}$ non modifica il termine, quindi la condizione richiede che $M$ sia riducibile in tutti i tipi $A[X := B]$. Questa non è una definizione per ricorsione sul tipo. L'istanza $A[X := B]$ può essere più grande di $\forall X.A$, e per $B = \forall X.A$ contiene $\forall X.A$ stesso. Per $A = X \to X$, l'insieme $\mathrm{Red}_{\forall X.X \to X}$ sarebbe definito da una condizione su $\mathrm{Red}_{(\forall X.X \to X) \to (\forall X.X \to X)}$, che è definito a partire da $\mathrm{Red}_{\forall X.X \to X}$ (@fig:girsn-circle). L'impredicatività della @sec:sysf-impredicative è la causa: il quantificatore percorre una classe di tipi che contiene quello che si sta definendo.

::: figure fig:girsn-circle {fig=f7-girsn-circle width=1.0}
Il circolo vizioso nella condizione di Tait per $\forall$. A sinistra, la definizione di $\mathrm{Red}_{A \to B}$ usa gli insiemi dei due tipi più piccoli, e le frecce scendono. A destra, l'insieme di $\forall X.X \to X$ userebbe l'insieme di ogni istanza $B \to B$, e l'istanza con $B = \forall X.X \to X$ usa l'insieme che si sta definendo, quindi la freccia torna indietro.
:::

## La soluzione di Girard

La dimostrazione del @thm:stlc-tait usa solo tre proprietà degli insiemi $\mathrm{Red}_A$: CR1, CR2 e CR3 della @prop:stlc-reducible-sn. Girard chiamò candidato di riducibilità un qualsiasi insieme di termini con queste proprietà, e fece variare $\forall X$ sui candidati invece che sui tipi [@girard1971]. L'insieme di $\forall X.A$ è quindi l'intersezione, su tutti i candidati $R$, dell'insieme di $A$ con $X$ letto come $R$. Questa definizione è per ricorsione su $A$: il membro di destra usa $A$ e non $A[X := B]$. I candidati sono insiemi, non tipi, quindi la definizione non dipende dall'insieme che si sta definendo. Il circolo vizioso si è spostato nei candidati: l'insieme di $\forall X.A$ è esso stesso un candidato, e quindi è uno degli insiemi di cui è l'intersezione. Per la definizione questo è innocuo, che quantifica su tutti gli insiemi di termini con una proprietà, come può fare una definizione in teoria degli insiemi. Non lo è per la forza della dimostrazione, e la @sec:girsn-consistency tornerà su questo punto.

La dimostrazione ha quindi il piano della @fig:girsn-opening. I candidati sono chiusi rispetto alla freccia e rispetto alle intersezioni (@sec:girsn-candidates). Un tipo, con un candidato per ogni variabile di tipo libera, è letto come un candidato, e la sostituzione nei tipi è compatibile con la lettura (@sec:girsn-interpretation). Ogni termine tipato appartiene alla lettura del suo tipo, e quindi appartiene a SN (@sec:girsn-girard).
