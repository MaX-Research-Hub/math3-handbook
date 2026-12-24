---
title: "Quando la notizia non cambia niente"
source: content/S21-counting-and-probability/09-independent-events/01-idp-definition.md
source_hash: "f819e834"
translator: agent
reviewed_by: ""
---

Lancia un dado rosso e un dado blu. La notizia «il dado rosso mostra 6» non cambia le probabilità del dado blu: la probabilità che il dado blu mostri 6 resta $\frac{1}{6}$. Nel linguaggio del Capitolo 8, $P(\text{blu } 6 \mid \text{rosso } 6) = P(\text{blu } 6)$. Eventi di questo tipo si dicono indipendenti. Questa sezione dà la definizione e mostra come verificarla.

## La definizione

Se $P(A \mid B) = P(A)$, la regola del prodotto dà $P(A \cap B) = P(B) \cdot P(A \mid B) = P(A) \cdot P(B)$. Prendiamo questa forma del prodotto come definizione. È simmetrica in $A$ e $B$ e non richiede la condizione $P(B) > 0$.

::: definition def:idp-independent (Eventi indipendenti) {lean="none: the school form of ProbabilityTheory.IndepSet for two events of a finite probability space"}
Due eventi $A$ e $B$ sono **indipendenti** quando
$$ P(A \cap B) = P(A) \cdot P(B). $$
Gli eventi che non sono indipendenti si dicono dipendenti.
:::

::: theorem thm:idp-news (Indipendenza e notizia)
Sia $P(B) > 0$. Allora $A$ e $B$ sono indipendenti esattamente quando $P(A \mid B) = P(A)$.
:::

::: proof
Per la definizione del Capitolo 8, $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$. Questa è uguale a $P(A)$ esattamente quando $P(A \cap B) = P(A) \cdot P(B)$.
:::

Quindi l'indipendenza significa: la notizia che $B$ si è verificato non cambia la probabilità di $A$. Per simmetria, se inoltre $P(A) > 0$, la notizia di $A$ non cambia la probabilità di $B$.

## Verificare l'indipendenza

Per verificare due eventi, calcola i tre numeri $P(A)$, $P(B)$ e $P(A \cap B)$ e confronta $P(A \cap B)$ con il prodotto. L'impressione che ci fa la descrizione non è una verifica. Alcuni eventi che sembrano legati sono indipendenti, e alcuni che sembrano separati non lo sono.

::: example ex:idp-red-blue (Due dadi)
Sia $A$ «il dado rosso segna 6» e $B$ «il dado blu segna 6». Allora $P(A) = P(B) = \frac{6}{36} = \frac{1}{6}$, e $A \cap B = \{(6, 6)\}$, quindi $P(A \cap B) = \frac{1}{36} = \frac{1}{6} \cdot \frac{1}{6}$. Gli eventi sono indipendenti.
:::

::: example ex:idp-sum-seven (La somma 7 e un sei rosso)
Sia $A$ l'evento «il dado rosso mostra 6» e $S_7$ l'evento «la somma è 7». Alla somma partecipano tutti e due i dadi, quindi ci si può aspettare un legame. Però $P(S_7) = \frac{6}{36} = \frac{1}{6}$ e $A \cap S_7 = \{(6, 1)\}$, quindi
$$ P(A \cap S_7) = \frac{1}{36} = \frac{1}{6} \cdot \frac{1}{6} = P(A) \cdot P(S_7). $$
Gli eventi sono indipendenti (@fig:idp-grid). Qualunque sia il valore del dado rosso, esattamente un numero del dado blu rende la somma uguale a 7. Ora considera $S_8$, «la somma è 8», con $P(S_8) = \frac{5}{36}$. Allora $A \cap S_8 = \{(6, 2)\}$ e $\frac{1}{36}$ non è $\frac{1}{6} \cdot \frac{5}{36} = \frac{5}{216}$. Questi eventi sono dipendenti: un rosso 1 rende impossibile la somma 8, mentre un rosso 6 non lo fa.
:::

::: figure fig:idp-grid {fig=s21-idp-grid width=0.55}
Il sei rosso è la colonna di 6 celle a destra. La somma 7 è la diagonale di 6 celle e la somma 8 è la diagonale di 5 celle. La colonna incontra ciascuna diagonale in una cella. Una cella è $\frac{1}{6}$ della diagonale della somma 7, la stessa quota che la colonna ha nella tabella, ma è $\frac{1}{5}$ della diagonale della somma 8.
:::

Nella tabella degli esiti la colonna occupa di $S_7$ la stessa quota che occupa dell'intera tabella. Di $S_8$ occupa una quota maggiore.

::: example ex:idp-one-die (Due eventi di un solo dado)
Si lancia un dado. Sia $E$ «pari» $= \{2, 4, 6\}$ e $L$ «al massimo 4» $= \{1, 2, 3, 4\}$. Allora $E \cap L = \{2, 4\}$ e
$$ P(E \cap L) = \frac{2}{6} = \frac{1}{3} = \frac{1}{2} \cdot \frac{2}{3} = P(E) \cdot P(L). $$
Quindi $E$ e $L$ sono indipendenti, benché provengano da un solo lancio. Per «al massimo 3» $= \{1, 2, 3\}$ la verifica fallisce: $P(E \cap \{1, 2, 3\}) = \frac{1}{6}$, ma $\frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}$.
:::

::: example ex:idp-cards (Assi e cuori)
Si pesca una carta da un mazzo di 52. Gli eventi «asso» e «cuore» sono indipendenti: $P(\text{asso di cuori}) = \frac{1}{52} = \frac{1}{13} \cdot \frac{1}{4}$. A parole, la quota di assi tra i cuori, $\frac{1}{13}$, è uguale alla quota di assi nel mazzo.
:::

## L'indipendenza in una tabella

Per una tabella di frequenze, la verifica confronta la quota di una cella con il prodotto delle quote della sua riga e della sua colonna.

::: example ex:idp-table (Occhiali e mancini)
In una scuola di 200 studenti, 60 portano gli occhiali, 20 sono mancini e 6 sono tutte e due le cose. Si sceglie uno studente a caso. Allora
$$ P(\text{occhiali}) \cdot P(\text{mancino}) = \frac{60}{200} \cdot \frac{20}{200} = 0.3 \cdot 0.1 = 0.03 = \frac{6}{200} = P(\text{occhiali} \cap \text{mancino}). $$
I due eventi sono indipendenti. In parole: il 30% dei mancini porta gli occhiali, la stessa percentuale della scuola nel suo complesso.
:::

I dati reali non danno quasi mai un prodotto esatto. Se un sondaggio trovasse 7 mancini con gli occhiali, e non 6, non dedurremmo un legame da un solo studente. Stabilire quando una differenza è troppo grande per essere dovuta al caso è una questione di statistica.

## Complementari

Se $A$ e $B$ sono indipendenti, allora la notizia «$B$ non si è verificato» non dovrebbe cambiare la probabilità di $A$. Il teorema seguente dice proprio questo.

::: theorem thm:idp-complement (Indipendenza e complementari)
Se $A$ e $B$ sono indipendenti, allora $A$ e $B^{c}$ sono indipendenti, $A^{c}$ e $B$ sono indipendenti, e $A^{c}$ e $B^{c}$ sono indipendenti.
:::

::: proof
Gli eventi $A \cap B$ e $A \cap B^{c}$ sono incompatibili, e la loro unione è $A$. Quindi
$$ P(A \cap B^{c}) = P(A) - P(A \cap B) = P(A) - P(A) \cdot P(B) = P(A) \cdot (1 - P(B)) = P(A) \cdot P(B^{c}). $$
Quindi $A$ e $B^{c}$ sono indipendenti. Lo stesso ragionamento, con i ruoli di $A$ e $B$ scambiati, mostra che $A^{c}$ e $B$ sono indipendenti. Applichiamo il primo passo alla coppia indipendente $A^{c}$ e $B$ per ottenere $A^{c}$ e $B^{c}$.
:::

::: pitfall pit:idp-story (L'indipendenza è un fatto sui numeri)
«Gli eventi provengono da dadi diversi, quindi sono indipendenti» è un buon motivo per scegliere un modello. Ma in un dato modello, l'indipendenza è un fatto su tre numeri, e solo la verifica lo decide. L'@ex:idp-sum-seven e l'@ex:idp-one-die mostrano eventi indipendenti che sembrano collegati. Quando un problema ti dà delle probabilità, verificale. Quando un problema ti dice che gli eventi sono indipendenti, puoi moltiplicare.
:::

::: check chk:idp-definition
1. Si lancia un dado. «Pari» e «almeno 5» sono indipendenti?
2. Si pesca una carta. «Re» e «nero» sono indipendenti? «Re» e «figura» sono indipendenti?
3. $A$ e $B$ sono indipendenti, con $P(A) = 0.3$ e $P(B) = 0.6$. Calcola $P(A \cap B)$, $P(A \cup B)$ e $P(A \cap B^{c})$.
4. In una classe di 25 alunni, 10 suonano uno strumento, 10 fanno sport e 2 fanno tutte e due le cose. I due eventi sono indipendenti per un alunno scelto a caso?
:::
