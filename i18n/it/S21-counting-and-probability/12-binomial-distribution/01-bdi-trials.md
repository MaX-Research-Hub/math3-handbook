---
title: "Prove con due risultati"
source: content/S21-counting-and-probability/12-binomial-distribution/01-bdi-trials.md
source_hash: "447f18db"
translator: agent
reviewed_by: ""
---

Lancia una moneta e chiedi se esce testa. Lancia un dado e chiedi se esce sei. Prova una lampadina di una fabbrica e chiedi se funziona. Ognuno di questi esperimenti ha molti dettagli, ma noi osserviamo solo una domanda con risposta sì o no. In questa sezione diamo un nome a un esperimento di questo tipo, lo ripetiamo e troviamo la probabilità di ogni sequenza di risposte.

## Prove di Bernoulli

::: definition def:bdi-trial (Prova di Bernoulli) {lean="none: the school name for one draw from PMF.bernoulli; Mathlib has the distribution, not a separate notion of a trial"}
Una **prova di Bernoulli** è un esperimento con due risultati, chiamati successo e insuccesso. La probabilità di successo è un numero $p$ con $0 \le p \le 1$, e la probabilità di insuccesso è $q = 1 - p$.
:::

Le parole successo e insuccesso sono solo nomi. In un controllo di lampadine, una lampadina difettosa può essere il successo, perché è il risultato che contiamo. Per una moneta e il risultato testa, $p = \frac{1}{2}$. Per un dado e il risultato sei, $p = \frac{1}{6}$ e $q = \frac{5}{6}$. Per la giocatrice della domanda iniziale, $p = 0.7$ e $q = 0.3$.

Ripetiamo una prova di Bernoulli $n$ volte e chiediamo tre cose sulle ripetizioni:

1. il numero $n$ di prove è fissato prima dell'inizio;
2. ogni prova ha la stessa probabilità $p$ di successo;
3. le prove sono indipendenti: il risultato di una prova non cambia le probabilità dei risultati delle altre.

Nel Capitolo 9, le [[independent-trials|prove indipendenti]] sono prove in cui la probabilità di ogni sequenza di risultati è il prodotto delle probabilità dei singoli risultati. Le prove con queste tre proprietà si chiamano prove di Bernoulli, dal nome di Jakob Bernoulli, il cui libro del 1713 le studiò [@bernoulli1713]. Un risultato di $n$ prove è una sequenza come $SFFS$, con una $S$ per ogni successo e una $F$ per ogni insuccesso (o fallimento). Per il principio di moltiplicazione ci sono $2^n$ sequenze di questo tipo.

::: example ex:bdi-which (Prove di Bernoulli o no)
(a) Si lanciano dieci monete e il successo è testa. Queste sono 10 prove di Bernoulli con $p = \frac{1}{2}$.

(b) Si estraggono tre carte da un mazzo; prima di ogni nuova estrazione la carta viene rimessa nel mazzo e il mazzo viene mescolato. Un cuore è il successo. Queste sono 3 prove di Bernoulli con $p = \frac{1}{4}$.

(c) Si estraggono tre carte senza reinserirle. Ora le prove non sono indipendenti. Se la prima carta è un cuore, la seconda carta è un cuore con probabilità $\frac{12}{51}$, non $\frac{13}{51}$.

(d) Si lancia un dado finché non esce un sei. Qui il numero di prove non è fissato, quindi non si tratta di $n$ prove di Bernoulli per un $n$ fissato.
:::

## La probabilità di una sequenza

::: theorem thm:bdi-sequence (Una sequenza di risultati)
In $n$ prove di Bernoulli con probabilità $p$ di successo, ogni sequenza di risultati con $k$ successi e $n - k$ insuccessi ha probabilità
$$ p^k q^{n-k}, \qquad q = 1 - p. $$
:::

::: proof
Le prove sono indipendenti, quindi la probabilità della sequenza è il prodotto delle probabilità dei suoi $n$ risultati. Il prodotto ha un fattore $p$ per ogni $S$ e un fattore $q$ per ogni $F$. Quindi è $p^k q^{n-k}$, in qualsiasi ordine dei fattori.
:::

La probabilità dipende solo dal numero di successi, non dalla loro posizione. Ogni sequenza con $k$ successi ha la stessa probabilità.

::: example ex:bdi-sequence (Due sei in quattro lanci)
Si lancia un dado 4 volte, con un sei come successo. La sequenza $SFFS$ è il risultato «sei, non sei, non sei, sei». La sua probabilità è
$$ \frac{1}{6} \cdot \frac{5}{6} \cdot \frac{5}{6} \cdot \frac{1}{6} = \left(\frac{1}{6}\right)^2 \left(\frac{5}{6}\right)^2 = \frac{25}{1296}. $$
Le sequenze $SSFF$ e $FSFS$ hanno la stessa probabilità $\frac{25}{1296}$.
:::

::: example ex:bdi-all (Tutti o nessuno)
La giocatrice della domanda iniziale realizza tutti i 10 tiri liberi con probabilità $0.7^{10} \approx 0.028$. Ne sbaglia tutti 10 con probabilità $0.3^{10} \approx 0.000006$. Per la regola del complementare, realizza almeno un tiro con probabilità $1 - 0.3^{10} \approx 0.999994$.
:::

::: pitfall pit:bdi-not-back (Estrazioni che cambiano il sacchetto)
Le estrazioni da un sacchetto sono prove di Bernoulli solo se ogni pallina viene reinserita prima dell'estrazione successiva. Senza reinserire la pallina, la probabilità di successo cambia da estrazione a estrazione, come nella parte (c) dell'@ex:bdi-which. Per una popolazione grande e un campione piccolo, la variazione è piccola. I sondaggi su 1000 persone di un Paese sfruttano questo fatto. Ma per un sacchetto piccolo la variazione conta.
:::

::: check chk:bdi-trials
1. Quali sono prove di Bernoulli? (a) Si chiede a 20 persone, scelte a caso in una città grande, se sono mancine. (b) Si lanciano due dadi 5 volte e un doppio è il successo. (c) Si prendono i 4 assi da un mazzo uno alla volta e l'asso di cuori è il successo.
2. Si lancia una moneta 6 volte. Trova la probabilità della sequenza $TTCTCC$ e della sequenza $TTTTTT$.
3. Si lancia un dado 3 volte. Trova la probabilità che nei primi due lanci esca un sei e nel terzo no.
4. In 5 prove di Bernoulli con $p = 0.2$, trova la probabilità della sequenza $SFSFF$. Quante sequenze hanno la stessa probabilità?
:::
