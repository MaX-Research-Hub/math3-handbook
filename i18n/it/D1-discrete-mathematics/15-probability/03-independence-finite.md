---
title: Indipendenza
source: content/D1-discrete-mathematics/15-probability/03-independence-finite.md
source_hash: "8c10eaae"
translator: agent
reviewed_by: ""
---

Due eventi sono indipendenti quando sapere che uno si è verificato non cambia la probabilità dell'altro. L'indipendenza è la proprietà che rende calcolabili gli esperimenti lunghi: per eventi indipendenti la probabilità di «tutti insieme» è un prodotto.

## Eventi indipendenti

Se $\mathbb{P}(B) > 0$, la condizione $\mathbb{P}(A \mid B) = \mathbb{P}(A)$ dice che $B$ non ci dice nulla su $A$. Moltiplica per $\mathbb{P}(B)$ e ottieni una forma simmetrica in $A$ e $B$ che non richiede alcuna condizione su $\mathbb{P}(B)$.

::: definition def:independent-events (Eventi indipendenti)
Due eventi $A$ e $B$ sono **indipendenti** quando $\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$. Gli eventi $A_1, \dots, A_k$ sono indipendenti quando
$$ \mathbb{P}(A_{i_1} \cap \dots \cap A_{i_m}) = \mathbb{P}(A_{i_1}) \cdots \mathbb{P}(A_{i_m}) $$
per ogni scelta di indici $i_1 < \dots < i_m$ con $m \ge 2$. Sono a due a due indipendenti quando questo vale per $m = 2$.
:::

::: lean def:independent-events
:::

L'indipendenza è una proprietà dei numeri e può valere anche per eventi che sembrano collegati. Per due dadi, sia $A$ l'evento «il dado rosso mostra 6» e $S$ l'evento «la somma è 7». Allora $A \cap S = \{(6, 1)\}$, quindi $\mathbb{P}(A \cap S) = 1/36 = \frac{1}{6} \cdot \frac{1}{6}$, e $A$ e $S$ sono indipendenti. Per la somma 12 al posto di 7 non lo sono: $\mathbb{P}(A \cap \{\text{somma } 12\}) = 1/36$, ma il prodotto è $\frac{1}{6} \cdot \frac{1}{36}$.

::: proposition prop:dp-independent-complement (I complementari conservano l'indipendenza)
Se $A$ e $B$ sono indipendenti, allora lo sono anche $A$ e $B^c$, $A^c$ e $B$, e $A^c$ e $B^c$.
:::

::: proof
$A$ è l'unione disgiunta di $A \cap B$ e $A \cap B^c$, quindi $\mathbb{P}(A \cap B^c) = \mathbb{P}(A) - \mathbb{P}(A) \, \mathbb{P}(B) = \mathbb{P}(A) \, \mathbb{P}(B^c)$ per la @prop:dp-rules. Questa è la prima affermazione. La seconda affermazione è la prima con $A$ e $B$ scambiati. Applica la prima affermazione ad $A^c$ e $B$ per la terza.
:::

::: lean prop:dp-independent-complement
:::

::: example ex:dp-pairwise (Eventi a due a due indipendenti ma non indipendenti)
Lancia due monete equilibrate. Sia $A$ «la prima moneta mostra testa», $B$ «la seconda moneta mostra testa» e $C$ «le due monete sono uguali». Ogni evento ha probabilità $1/2$, e ogni intersezione di due di essi è il singolo esito $HH$, con probabilità $1/4$. Quindi i tre eventi sono a due a due indipendenti. Ma $A \cap B \cap C = \{HH\}$ ha probabilità $1/4$ e non $1/8$. Due qualsiasi degli eventi determinano il terzo, quindi i tre eventi nel loro insieme non sono indipendenti.
:::

## Prove indipendenti

Un esperimento ripetuto nelle stesse condizioni, senza che una prova influenzi l'altra, dà uno spazio prodotto. I suoi esiti sono le successioni degli esiti delle singole prove, e il peso di una successione è il prodotto dei pesi dei suoi elementi.

::: definition def:dp-product-space (Prodotto di spazi finiti)
Siano $(\Omega_1, p_1), \dots, (\Omega_n, p_n)$ spazi di probabilità finiti. Il loro prodotto è lo spazio $\Omega = \Omega_1 \times \dots \times \Omega_n$ con i pesi
$$ p(\omega_1, \dots, \omega_n) = p_1(\omega_1) \, p_2(\omega_2) \cdots p_n(\omega_n) . $$
:::

::: lean def:dp-product-space
:::

I pesi del prodotto hanno somma 1, poiché la somma dei prodotti è il prodotto delle somme $\sum_{\omega_i} p_i(\omega_i) = 1$. Il prodotto di $n$ copie dello spazio $\{0, 1\}$ con i pesi $p(1) = q$ e $p(0) = 1 - q$ è il modello di $n$ prove indipendenti, ciascuna con probabilità di successo $q$. La Sezione 6 conta i suoi successi.

::: proposition prop:dp-product-independent (Coordinate diverse sono indipendenti)
Nello spazio prodotto, sia $A_i$ un evento che dipende solo dalla coordinata $i$: $A_i = \{\omega : \omega_i \in E_i\}$ per un sottoinsieme $E_i \subseteq \Omega_i$. Allora gli eventi $A_1, \dots, A_n$ sono indipendenti, e $\mathbb{P}(A_i) = \mathbb{P}_i(E_i)$.
:::

::: proof
Prendi indici $i_1 < \dots < i_m$, e poni $E_i = \Omega_i$ per ogni altro indice $i$. L'intersezione $A_{i_1} \cap \dots \cap A_{i_m}$ è il prodotto $E_1 \times \dots \times E_n$. La somma dei pesi su un insieme di questo tipo è il prodotto delle somme:
$$ \sum_{\omega_1 \in E_1} \cdots \sum_{\omega_n \in E_n} p_1(\omega_1) \cdots p_n(\omega_n) = \prod_{i=1}^{n} \mathbb{P}_i(E_i) . $$
I fattori con $E_i = \Omega_i$ valgono 1. Per $m = 1$ questo dà $\mathbb{P}(A_i) = \mathbb{P}_i(E_i)$, e in generale dà la formula del prodotto della @def:independent-events.
:::

::: lean prop:dp-product-independent
:::

I due dadi della @fig:sample-space-dice sono il prodotto di due spazi uniformi su $\{1, \dots, 6\}$. Quindi ogni evento relativo al dado rosso è indipendente da ogni evento relativo al dado blu.

::: example ex:dp-series (Una catena di pezzi)
Una macchina funziona quando funzionano tutti i suoi 4 pezzi. Ciascun pezzo funziona con probabilità $0.95$, indipendentemente dagli altri. Allora la macchina funziona con probabilità $0.95^4 \approx 0.815$. Una copia di riserva di ciascun pezzo, usata in parallelo, si guasta solo quando si guastano entrambe le copie, con probabilità $0.05^2 = 0.0025$. La macchina con le riserve funziona con probabilità $0.9975^4 \approx 0.990$.
:::

::: check chk:dp-independence
1. Si pesca una carta da un mazzo di 52. Gli eventi «è di cuori» e «è un asso» sono indipendenti?
2. Dimostra che un evento $A$ con $\mathbb{P}(A) = 0$ è indipendente da ogni evento.
3. Due eventi disgiunti $A$ e $B$ hanno probabilità positive. Possono essere indipendenti?
:::
