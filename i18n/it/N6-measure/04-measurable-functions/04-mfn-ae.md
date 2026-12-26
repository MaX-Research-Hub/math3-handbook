---
title: Quasi ovunque
source: content/N6-measure/04-measurable-functions/04-mfn-ae.md
source_hash: "c36395f0"
translator: agent
reviewed_by: ""
---

Un integrale non vede gli insiemi di misura nulla. Se modifichi una funzione in un insieme numerabile di punti di $\mathbb{R}$, il suo integrale di Lebesgue non cambia. Vogliamo quindi trattare come la stessa funzione due funzioni che coincidono fuori da un insieme di misura nulla. Questa sezione mostra quando è lecito per la misurabilità.

## Funzioni uguali quasi ovunque

Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura. Per la @def:salg-null-set, $f = g$ $\mu$-quasi ovunque significa che l'insieme $\{f \ne g\}$ è contenuto in un insieme di misura nulla. Con la misura di Lebesgue è il «[[almost-everywhere|quasi ovunque]]» già noto (@def:leb-almost-everywhere). Per esempio la funzione di Dirichlet $\mathbf{1}_{\mathbb{Q}}$ è uguale a $0$ quasi ovunque su $\mathbb{R}$, poiché $\mathbb{Q}$ è numerabile.

L'uguaglianza q.o. è una relazione di equivalenza. Solo la transitività merita una parola: se $f = g$ fuori da un insieme nullo $Z_1$ e $g = h$ fuori da un insieme nullo $Z_2$, allora $f = h$ fuori da $Z_1 \cup Z_2$, che è nullo. Allo stesso modo, $f_n \to f$ q.o. significa che $f_n(x) \to f(x)$ per ogni $x$ fuori da un insieme di misura nulla.

L'@ex:salg-not-complete ha mostrato il problema: una funzione uguale a $0$ quasi ovunque non è necessariamente misurabile. La soluzione è una misura completa.

::: proposition prop:mfn-ae-change (Modifiche su un insieme nullo)
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura completo.

1. Se $f : X \to \overline{\mathbb{R}}$ è misurabile e $g = f$ q.o., allora $g$ è misurabile.
2. Se le $f_n$ sono misurabili e $f_n \to f$ q.o., allora $f$ è misurabile.
:::

::: proof
1. Sia $Z$ un insieme nullo che contiene $\{f \ne g\}$. Per ogni $t$,
$$ \{g > t\} = \big(\{f > t\} \setminus Z\big) \cup \big(\{g > t\} \cap Z\big) . $$
Il primo insieme è misurabile. Il secondo è un sottoinsieme dell'insieme nullo $Z$, quindi è misurabile poiché $\mu$ è completa.
2. Sia $Z$ un insieme nullo fuori dal quale $f_n \to f$. Le funzioni $f_n \mathbf{1}_{X \setminus Z}$ sono misurabili per il @thm:mfn-operations e convergono in ogni punto a $f \mathbf{1}_{X \setminus Z}$. Questo limite è misurabile per il @thm:mfn-limits e coincide con $f$ fuori da $Z$. Il punto 1 conclude la dimostrazione.
:::

## Funzioni misurabili secondo Borel e secondo Lebesgue

Su $\mathbb{R}$ sono in gioco due σ-algebre. Una funzione $f : \mathbb{R} \to \mathbb{R}$ è misurabile secondo Borel quando gli insiemi $\{f > t\}$ sono insiemi di Borel, ed è una funzione misurabile secondo Lebesgue quando lo sono gli [[lebesgue-measurable-set|insiemi misurabili secondo Lebesgue]] (@def:omeas-lebesgue-measure). Ogni funzione misurabile secondo Borel è misurabile secondo Lebesgue. La misura di Lebesgue è completa, quindi la @prop:mfn-ae-change le si applica, ed è questo il motivo principale per cui la si usa.

Il viceversa non vale. Per l'@exr:omeas-non-borel esiste un insieme misurabile secondo Lebesgue $A$ di misura $0$ che non è un insieme di Borel. Allora $\mathbf{1}_A$ è misurabile secondo Lebesgue ed è uguale a $0$ quasi ovunque, ma non è misurabile secondo Borel. Le differenze sono tutte di questo tipo, come mostra il risultato seguente.

::: proposition prop:mfn-borel-version (Una funzione di Borel in ogni classe)
Sia $f : \mathbb{R} \to \mathbb{R}$ misurabile secondo Lebesgue. Esiste allora una funzione misurabile secondo Borel $g$ tale che $f = g$ quasi ovunque.
:::

::: proof
Per ogni razionale $q$, l'insieme $\{f > q\}$ è misurabile secondo Lebesgue. Per il @cor:omeas-borel-modulo-null è della forma $B_q \cup N_q$ con $B_q$ insieme di Borel e $N_q$ contenuto in un insieme di Borel di misura nulla $Z_q$. Sia $Z = \bigcup_q Z_q$, un insieme di Borel di misura nulla. Poniamo $g = f$ fuori da $Z$ e $g = 0$ su $Z$. Poiché $N_q \subseteq Z$, si ha $\{f > q\} \setminus Z = B_q \setminus Z$. Un punto soddisfa $f(x) > t$ esattamente quando $f(x) > q$ per qualche razionale $q > t$. Quindi per ogni $t$,
$$ \{g > t\} = \bigcup_{q > t} \big(B_q \setminus Z\big) \ \cup \ \big(Z \text{ se } t < 0\big) , $$
dove $q$ varia tra i razionali. Questo è un insieme di Borel, dunque $g$ è misurabile secondo Borel, e $\{f \ne g\} \subseteq Z$.
:::

Quindi, per le questioni che riguardano gli integrali, che non vedono gli insiemi di misura nulla, le funzioni misurabili secondo Borel e quelle misurabili secondo Lebesgue coincidono. La differenza emerge nelle composizioni. Se $g$ è misurabile secondo Borel e $f$ è misurabile secondo Lebesgue, allora $g \circ f$ è misurabile secondo Lebesgue per la @prop:mfn-composition, mentre $f \circ g$ può non esserlo (@exr:mfn-composition-lebesgue). È per questo che molti testi chiedono che la funzione esterna di una composizione sia di Borel.

::: check chk:mfn-ae
1. Siano $f = \mathbf{1}_{\mathbb{Q}}$ e $g = \mathbf{1}_{\mathbb{Q} \cap [0, 1]} + 2 \cdot \mathbf{1}_{\{\sqrt 2\}}$ su $\mathbb{R}$. Le funzioni $f$ e $g$ sono uguali quasi ovunque rispetto alla misura di Lebesgue? Sono uguali $\delta_{\sqrt 2}$-quasi ovunque?
2. Sia $f_n(x) = x^n$ su $[0, 1]$. Trova una funzione continua che sia il limite delle $f_n$ quasi ovunque.
:::
