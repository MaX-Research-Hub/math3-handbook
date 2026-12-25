---
title: Ultrafiltri
source: content/F3-set-theory/09-filters-clubs/02-club-ultrafilters.md
source_hash: "04e89b09"
translator: agent
reviewed_by: ""
---

Un filtro dice che alcuni insiemi sono grandi, ma può non decidere su tutti. Il filtro di Fréchet su $\omega$ non contiene né i numeri pari né i numeri dispari. Un ultrafiltro decide su ogni insieme.

::: definition def:club-ultrafilter (Ultrafiltro)
Un **ultrafiltro** su $S$ è un filtro $U$ su $S$ tale che $A \in U$ oppure $S \setminus A \in U$ per ogni $A \subseteq S$.
:::

::: lean def:club-ultrafilter
:::

Mai entrambi: $A \cap (S \setminus A) = \emptyset$, e un filtro non contiene $\emptyset$. Quindi un ultrafiltro divide i sottoinsiemi di $S$ in quelli grandi e quelli piccoli, e il complementare di un insieme grande è piccolo. Per ogni punto $a \in S$, il filtro principale $\langle \{a\} \rangle$ è un ultrafiltro. Contiene $A$ se $a \in A$, e $S \setminus A$ se $a \notin A$. Lo chiamiamo *ultrafiltro principale in* $a$. La @fig:club-ultrafilter-choice mostra la scelta fatta da un ultrafiltro.

::: figure fig:club-ultrafilter-choice {fig=f3-club-ultrafilter-choice width=0.75}
Un insieme $S$ diviso in un sottoinsieme $A$ e nel suo complementare $S \setminus A$. Un ultrafiltro $U$ contiene esattamente una delle due parti, qui $A$, in colore. Se suddividi di nuovo $A$, $U$ contiene esattamente una delle due nuove parti.
:::

Il Capitolo 2 di F2 definisce filtri e ultrafiltri in un'algebra di Boole (@def:bool-filter, @def:bool-ultrafilter). I sottoinsiemi di $S$ formano un'algebra di Boole, e su di essa le due definizioni coincidono con la nostra. La prossima proposizione dà altre due forme della definizione.

::: proposition prop:club-ultrafilter-char (Tre forme di un ultrafiltro)
Sia $U$ un filtro su $S$. Questi enunciati sono equivalenti.

1. $U$ è un ultrafiltro.
2. $U$ è un filtro massimale: nessun filtro su $S$ contiene $U$ come sottoinsieme proprio.
3. Per ogni $A, B \subseteq S$, se $A \cup B \in U$, allora $A \in U$ oppure $B \in U$.
:::

::: proof
*1 implica 3.* Sia $A \cup B \in U$ e $A \notin U$. Allora $S \setminus A \in U$, quindi $(A \cup B) \cap (S \setminus A) \in U$. Questo insieme è un sottoinsieme di $B$, quindi $B \in U$.

*3 implica 1.* Per ogni $A \subseteq S$, $A \cup (S \setminus A) = S \in U$. Quindi $A \in U$ oppure $S \setminus A \in U$.

*1 implica 2.* Sia $G$ un filtro con $U \subseteq G$, e sia $A \in G$. Se $A \notin U$, allora $S \setminus A \in U \subseteq G$, e $\emptyset = A \cap (S \setminus A) \in G$, una contraddizione. Quindi $G = U$.

*2 implica 1.* Sia $U$ massimale, e supponiamo che $S \setminus A \notin U$. Ogni $B \in U$ interseca $A$: se $B \cap A = \emptyset$, allora $B \subseteq S \setminus A$, e $S \setminus A \in U$. L'intersezione di un numero finito di elementi di $U$ appartiene a $U$. Quindi $U \cup \{A\}$ ha la proprietà dell'intersezione finita, e il filtro che genera contiene $U$ e $A$. Per la massimalità questo filtro è $U$, quindi $A \in U$.
:::

::: lean prop:club-ultrafilter-char
:::

::: proposition prop:club-finite-principal (Ultrafiltri principali)
Un ultrafiltro $U$ su $S$ è principale se e solo se contiene un insieme finito. Allora $U = \langle \{a\} \rangle$ per un punto $a \in S$. In particolare, ogni ultrafiltro su un insieme finito è principale.
:::

::: proof
Sia $U = \langle A \rangle$ un ultrafiltro, e sia $a \in A$. Se $A$ avesse un secondo punto $b$, allora né $\{a\}$ né $S \setminus \{a\}$ conterrebbero $A$. Quindi $A = \{a\}$, e $A$ è finito.

Viceversa, sia $A \in U$ finito. Allora $A \ne \emptyset$, quindi $A = \{a_1\} \cup \dots \cup \{a_k\}$ con $k \ge 1$. Per il punto 3 della @prop:club-ultrafilter-char e per induzione su $k$, almeno un $\{a_i\}$ appartiene a $U$. Allora $\langle \{a_i\} \rangle \subseteq U$. Il filtro $\langle \{a_i\} \rangle$ è un ultrafiltro, quindi è massimale per il punto 2, e $U = \langle \{a_i\} \rangle$.
:::

::: lean prop:club-finite-principal
:::

Quindi un insieme con $n$ punti ha esattamente $n$ ultrafiltri. Su un insieme infinito, un ultrafiltro non principale non contiene alcun insieme finito, quindi contiene ogni insieme cofinito: contiene il filtro di Fréchet. Il teorema seguente mostra che ultrafiltri di questo tipo esistono. Richiede l'assioma della scelta, tramite il lemma di Zorn.

::: theorem thm:club-ultrafilter-exists (Lemma dell'ultrafiltro)
Supponi l'assioma della scelta. Ogni filtro $F$ su $S$ è contenuto in un ultrafiltro su $S$.
:::

::: proof
Sia $P$ l'insieme dei filtri su $S$ che contengono $F$, ordinato per inclusione. Contiene $F$. Sia $C$ una catena in $P$. Se $C$ è vuoto, $F$ è un maggiorante di $C$. Altrimenti, sia $G$ l'unione degli elementi di $C$. Allora $G$ contiene $F$, quindi $S \in G$, e $\emptyset \notin G$, poiché $\emptyset$ non appartiene a nessun elemento di $C$. Se $A \in G$ e $A \subseteq B$, allora $A$ appartiene a un elemento $H$ di $C$, quindi $B \in H \subseteq G$. Se $A, B \in G$, allora $A \in H_1$ e $B \in H_2$ per elementi di $C$. Poiché $C$ è una catena, uno contiene l'altro, e $A \cap B$ appartiene al più grande. Quindi $G$ è un filtro, ed è un maggiorante di $C$ in $P$.

Per il lemma di Zorn (@thm:cho-zorn), $P$ ha un elemento massimale $U$. Ogni filtro che contiene $U$ contiene $F$, quindi appartiene a $P$, e coincide con $U$. Quindi $U$ è un filtro massimale su $S$, e un ultrafiltro per la @prop:club-ultrafilter-char.
:::

::: lean thm:club-ultrafilter-exists
:::

Applica il teorema al filtro di Fréchet su $\omega$. Il risultato è un ultrafiltro $U$ che contiene ogni insieme cofinito. Non contiene alcun insieme finito $A$, poiché $\omega \setminus A \in U$. Per la @prop:club-finite-principal, $U$ è non principale. Lo stesso ragionamento funziona su ogni insieme infinito.

La dimostrazione non ti dice quali insiemi sono in $U$. Sia $E$ l'insieme dei numeri pari, e $\mathcal{F}$ il filtro di Fréchet. Sia $\mathcal{F} \cup \{E\}$ sia $\mathcal{F} \cup \{\omega \setminus E\}$ hanno la proprietà dell'intersezione finita. Quindi qualche ultrafiltro non principale contiene $E$, e un altro contiene i numeri dispari. La dimostrazione usa una funzione di scelta tramite il lemma di Zorn, e non dà alcuna regola che stabilisca se un dato insieme appartiene a $U$. In questo senso non possiamo scrivere esplicitamente un ultrafiltro non principale: tutti quelli di questo libro vengono dal @thm:club-ultrafilter-exists.

*Gli ultrafiltri su un insieme finito.* Il programma della Sezione 9.1 elenca anche gli ultrafiltri. Tiene i filtri che decidono su ogni insieme.

::: algorithm alg:club-ultrafilters (Gli ultrafiltri su un insieme finito)
1. dati: un numero $n \le 4$
2. per ogni filtro $F$ su $S = \{0, \dots, n - 1\}$, dall'@alg:club-filters:
3. | se $A \in F$ oppure $S \setminus A \in F$ per ogni $A \subseteq S$:
4. | | restituisci $F$
:::

In Go, il complementare dell'insieme con codice `a` ha codice `full&^a`, dove `full` è il codice di $S$:

```go file=examples/F3/filter/filter.go region=ultra
if !IsFilter(n, f) {
    return false
}
full := uint(1)<<n - 1
for a := uint(0); a <= full; a++ {
    if !f.Has(a) && !f.Has(full&^a) { // neither a nor S \ a
        return false
    }
}
return true
```

Per $n = 0, \dots, 4$ il programma trova $n$ ultrafiltri. I test verificano che l'intersezione degli elementi di ciascuno abbia esattamente un punto, come afferma la @prop:club-finite-principal.

::: check chk:club-ultrafilters
1. Elenca gli ultrafiltri su $\{a, b, c\}$, e gli elementi di ciascuno.
2. Sia $U$ un ultrafiltro non principale su $\omega$. Quali di questi insiemi devono appartenere a $U$? (a) $\omega \setminus \{5\}$. (b) $\{n : n \ge 100\}$. (c) I numeri pari. (d) I numeri primi.
3. Dimostra che il punto 3 della @prop:club-ultrafilter-char non vale per il filtro di Fréchet su $\omega$.
:::
