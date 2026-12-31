---
title: Indipendenza
source: content/P1-probability/02-conditional-probability/03-cp-independence.md
source_hash: "6e8f47ef"
translator: agent
reviewed_by: ""
---

Lancia un dado rosso e un dado blu. Sia $A$ l'evento «il dado rosso è pari» e $S_7$ l'evento «la somma è 7». Sapere $A$ cambia la probabilità di $S_7$? L'evento $S_7$ ha sei esiti, $(1, 6), (2, 5), \dots, (6, 1)$, quindi $\mathbb{P}(S_7) = 1/6$. Tre di questi hanno il dado rosso pari: $(2, 5)$, $(4, 3)$ e $(6, 1)$. Quindi $\mathbb{P}(S_7 \mid A) = (3/36)/(18/36) = 1/6$. Sapere $A$ non cambia la probabilità di $S_7$.

La somma 8 si comporta diversamente. L'evento $S_8$ ha cinque esiti, $(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)$, quindi $\mathbb{P}(S_8) = 5/36$. Tre di questi hanno il dado rosso pari, quindi $\mathbb{P}(S_8 \mid A) = (3/36)/(18/36) = 1/6$, che è più di $5/36$. Un dado rosso pari rende più probabile una somma di 8.

L'equazione $\mathbb{P}(S_7 \mid A) = \mathbb{P}(S_7)$ equivale a $\mathbb{P}(S_7 \cap A) = \mathbb{P}(S_7) \, \mathbb{P}(A)$. La seconda forma è simmetrica nei due eventi e ha senso anche quando uno dei due ha probabilità $0$. La prendiamo come definizione.

::: definition def:independent-events-general (Eventi indipendenti)
Due eventi $A$ e $B$ di uno spazio di probabilità sono **indipendenti** quando
$$\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B).$$
:::

::: lean def:independent-events-general
:::

Quando $\mathbb{P}(B) > 0$, dividi per $\mathbb{P}(B)$: gli eventi $A$ e $B$ sono indipendenti esattamente quando $\mathbb{P}(A \mid B) = \mathbb{P}(A)$. Quindi nell'esempio dei dadi $A$ e $S_7$ sono indipendenti, mentre $A$ e $S_8$ non lo sono.

::: example ex:cp-independence-examples (Eventi indipendenti ed eventi che non lo sono)
1. Estrai una carta da un mazzo. «La carta è un re» e «la carta è un cuore» sono indipendenti: $\mathbb{P}(\text{re di cuori}) = 1/52 = \frac{4}{52} \cdot \frac{13}{52}$.
2. Un evento $A$ con $\mathbb{P}(A) = 0$ oppure $\mathbb{P}(A) = 1$ è indipendente da ogni evento $B$. Se $\mathbb{P}(A) = 0$, allora $\mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0$. Se $\mathbb{P}(A) = 1$, allora $\mathbb{P}(A^c \cap B) = 0$, quindi $\mathbb{P}(A \cap B) = \mathbb{P}(B) = \mathbb{P}(A) \, \mathbb{P}(B)$.
3. Due eventi disgiunti $A$ e $B$ con probabilità positive non sono mai indipendenti. Infatti $\mathbb{P}(A \cap B) = 0$, ma $\mathbb{P}(A) \, \mathbb{P}(B) > 0$. Se sai che si è verificato $A$, sai che $B$ non si è verificato.
:::

Il terzo esempio merita più attenzione, perché le parole ingannano. Gli eventi disgiunti non possono verificarsi insieme, quindi l'uno ci dice molto sull'altro. Gli eventi indipendenti possono verificarsi insieme, e l'uno non ci dice niente sull'altro.

Se $A$ non ci dice niente su $B$, allora anche «$A$ non si è verificato» non dovrebbe dirci niente su $B$. La proposizione seguente lo dimostra, per tutta una famiglia di eventi in una volta sola. Prima ci serve la definizione per le famiglie.

## Famiglie di eventi {#sec:cp-families}

Per tre eventi $A$, $B$, $C$ potremmo chiedere che ogni coppia sia indipendente. Questo non basta per la maggior parte degli usi, come vedremo tra poco. Chiediamo la regola del prodotto per ogni sottofamiglia finita.

::: definition def:mutually-independent (Eventi mutuamente indipendenti)
Una famiglia $(A_i)_{i \in I}$ di eventi è **mutuamente indipendente** quando per ogni insieme finito non vuoto $J \subseteq I$ di indici
$$\mathbb{P}\Big(\bigcap_{j \in J} A_j\Big) = \prod_{j \in J} \mathbb{P}(A_j).$$
La famiglia è **indipendente a due a due** quando $A_i$ e $A_j$ sono indipendenti per tutti $i \ne j$ in $I$.
:::

::: lean def:mutually-independent
:::

Per tre eventi, l'indipendenza mutua richiede quattro equazioni: una per ognuna delle tre coppie, e $\mathbb{P}(A \cap B \cap C) = \mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C)$. La famiglia può essere infinita, come i lanci di una moneta nella sezione seguente; la definizione verifica comunque solo le sottofamiglie finite. Quando diciamo che degli eventi sono indipendenti senza aggiungere altro, intendiamo mutuamente indipendenti.

::: proposition prop:pairwise-not-mutual (A due a due non basta)
Esistono tre eventi che sono a due a due indipendenti ma non mutuamente indipendenti.
:::

::: proof
Lancia due monete equilibrate, in modo che i quattro esiti $\mathrm{HH}, \mathrm{HT}, \mathrm{TH}, \mathrm{TT}$ abbiano ognuno probabilità $1/4$. Sia $A$ l'evento «la prima moneta mostra testa», $B$ l'evento «la seconda moneta mostra testa» e $C$ l'evento «le due monete sono uguali». Allora $A = \{\mathrm{HH}, \mathrm{HT}\}$, $B = \{\mathrm{HH}, \mathrm{TH}\}$ e $C = \{\mathrm{HH}, \mathrm{TT}\}$, ognuno con probabilità $1/2$. Ogni coppia si incontra nel solo esito $\mathrm{HH}$, quindi
$$\mathbb{P}(A \cap B) = \mathbb{P}(A \cap C) = \mathbb{P}(B \cap C) = \frac{1}{4} = \frac{1}{2} \cdot \frac{1}{2},$$
e le tre coppie sono indipendenti. Ma anche $A \cap B \cap C = \{\mathrm{HH}\}$, quindi $\mathbb{P}(A \cap B \cap C) = 1/4$, mentre $\mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C) = 1/8$.
:::

::: lean prop:pairwise-not-mutual
:::

La @fig:cp-pairwise-independent mostra i quattro esiti e i tre eventi. Un evento da solo non dice niente su un altro, ma due insieme decidono il terzo: se tutte e due le monete mostrano testa, sono uguali. Quindi due degli eventi dicono tutto sul terzo, e la famiglia non è mutuamente indipendente.

::: figure fig:cp-pairwise-independent {fig=p1-pairwise-independent width=1}
I tre eventi della @prop:pairwise-not-mutual sui quattro esiti di due monete. (a) $A$: la prima moneta mostra testa. (b) $B$: la seconda moneta mostra testa. (c) $C$: le monete sono uguali. Ogni coppia di eventi ha in comune esattamente un esito, $\mathrm{HH}$, quindi ogni coppia è indipendente. Tutti e tre insieme hanno in comune solo $\mathrm{HH}$, e $1/4 \ne 1/8$.
:::

L'indipendenza mutua resta vera quando sostituiamo alcuni degli eventi con i loro complementari. Lo useremo nella @sec:cp-borel-cantelli.

::: proposition prop:cp-independent-complements (Complementari di eventi indipendenti)
Sia $(A_i)_{i \in I}$ una famiglia mutuamente indipendente. Per ogni $i$, sia $E_i$ uguale ad $A_i$ o ad $A_i^c$. Allora $(E_i)_{i \in I}$ è mutuamente indipendente.
:::

::: proof
Basta sostituire un evento alla volta. Se la famiglia resta indipendente quando sostituiamo un evento con il suo complementare, allora resta indipendente dopo un numero finito di passi di questo tipo. La definizione guarda solo le sottofamiglie finite.

Sia quindi $k \in I$, e sia $J \subseteq I$ finito. Se $k \notin J$, non cambia niente nell'equazione per $J$. Se $k \in J$, poni $C = \bigcap_{j \in J, j \ne k} A_j$, l'intersezione degli altri eventi di $J$ (con $C = \Omega$ quando $J = \{k\}$). L'insieme $C$ è unione disgiunta di $C \cap A_k$ e $C \cap A_k^c$, quindi
$$\mathbb{P}(C \cap A_k^c) = \mathbb{P}(C) - \mathbb{P}(C \cap A_k) = \prod_{j \ne k} \mathbb{P}(A_j) - \mathbb{P}(A_k) \prod_{j \ne k} \mathbb{P}(A_j) = \mathbb{P}(A_k^c) \prod_{j \ne k} \mathbb{P}(A_j),$$
dove i prodotti riguardano i $j \in J$, e abbiamo usato due volte l'indipendenza della famiglia originale. È la regola del prodotto per $J$ con $A_k^c$ al posto di $A_k$.
:::

::: lean prop:cp-independent-complements
:::

::: example ex:cp-reliability (In serie e in parallelo)
Una macchina ha tre componenti, e ogni componente funziona con probabilità $0.9$, indipendentemente dagli altri. Se la macchina ha bisogno di tutti e tre i componenti (i componenti sono in serie), funziona con probabilità $0.9^3 = 0.729$. Se le basta un componente (i componenti sono in parallelo), si ferma solo quando si guastano tutti e tre. Per la @prop:cp-independent-complements i guasti sono indipendenti, quindi la macchina si ferma con probabilità $0.1^3 = 0.001$ e funziona con probabilità $0.999$.
:::

::: pitfall
L'indipendenza è una proprietà della misura di probabilità, non solo degli insiemi, e non si vede in un disegno degli insiemi. Gli eventi disgiunti sono il contrario degli eventi indipendenti, non un loro esempio. Controlla la regola del prodotto con i numeri. Per tre o più eventi, controllala per ogni sottofamiglia: tre equazioni vere per le coppie non danno la quarta.
:::

::: check chk:cp-independence
1. Gli eventi $A$ e $B$ hanno $\mathbb{P}(A) = 0.4$, $\mathbb{P}(B) = 0.5$ e $\mathbb{P}(A \cup B) = 0.7$. Sono indipendenti?
2. Dimostra che un evento $A$ è indipendente da se stesso esattamente quando $\mathbb{P}(A)$ vale $0$ o $1$.
3. Nella @prop:pairwise-not-mutual, la coppia $A$, $B \cap C$ è indipendente?
:::
