---
title: "Scegliere un buon modello"
source: content/S21-counting-and-probability/07-equally-likely/04-eql-model.md
source_hash: "8b857d4b"
translator: agent
reviewed_by: ""
---

Si lanciano due dadi e si osserva la somma. La somma è uno degli 11 numeri da 2 a 12. È vero che $P(\text{somma } 7) = \frac{1}{11}$? No: un elenco delle 11 somme è uno spazio campionario, ma i suoi esiti non sono equiprobabili. Una somma di 2 richiede $(1, 1)$, mentre una somma di 7 ha sei coppie. La formula $\frac{|A|}{|\Omega|}$ è valida solo se gli esiti sono effettivamente equiprobabili. Questa sezione mostra come verificarlo e che cosa fare quando non è vero.

## Gli esiti equiprobabili derivano dalla simmetria

In ogni esperimento di questo capitolo, gli esiti sono equiprobabili grazie a una simmetria. Le sei facce di un dado hanno la stessa forma, quindi nessuna faccia è favorita. Le carte di un mazzo ben mescolato sono in ordine casuale, quindi nessuna mano è favorita. Le 36 coppie di due dadi sono equiprobabili, perché le facce del dado rosso sono equiprobabili e il dado blu non «sa» che cosa ha fatto il dado rosso. Il Capitolo 9 rende precisa quest'ultima idea.

Le somme non sono equiprobabili. La @fig:eql-sums conta le coppie per ogni somma. La somma $s$ ha $6 - |s - 7|$ coppie, quindi le probabilità crescono da $\frac{1}{36}$ per 2 fino a $\frac{6}{36}$ per 7 e poi decrescono fino a $\frac{1}{36}$ per 12.

::: figure fig:eql-sums {fig=s21-eql-sums width=0.85}
Il numero di coppie di due dadi per ogni somma da 2 a 12, come istogramma. Le barre salgono da 1 a 6 e poi scendono di nuovo a 1. Le 11 somme non sono equiprobabili.
:::

::: example ex:eql-three-dice (Nove o dieci con tre dadi)
Si lanciano tre dadi. La somma 9 si può ottenere in sei modi come somma di tre numeri da 1 a 6, con gli addendi in ordine decrescente: $6 + 2 + 1$, $5 + 3 + 1$, $5 + 2 + 2$, $4 + 4 + 1$, $4 + 3 + 2$ e $3 + 3 + 3$. La somma 10 si può anch'essa ottenere in sei modi: $6 + 3 + 1$, $6 + 2 + 2$, $5 + 4 + 1$, $5 + 3 + 2$, $4 + 4 + 2$ e $4 + 3 + 3$. Sono 9 e 10 equiprobabili?

No. Gli esiti equiprobabili sono le $6^3 = 216$ terne ordinate. Il modo $6 + 2 + 1$ corrisponde a $3! = 6$ terne, il modo $5 + 2 + 2$ da 3 terne e $3 + 3 + 3$ da 1 terna. Per la somma 9 le terne sono $6 + 6 + 3 + 3 + 6 + 1 = 25$. Per 10 sono $6 + 3 + 6 + 6 + 3 + 3 = 27$. Quindi $P(9) = \frac{25}{216}$ e $P(10) = \frac{27}{216}$. Chi lancia tre dadi molte volte può notare che 10 esce un po' più spesso di 9.
:::

::: pitfall pit:eql-unordered (I risultati non ordinati sono equiprobabili di rado)
Si lanciano due monete. Maia dice: «Ci sono tre risultati: due teste, due croci, oppure una di ciascuna. Quindi la probabilità di averne una di ciascuna è $\frac{1}{3}$.» I tre risultati non sono equiprobabili. Se chiamiamo le monete prima e seconda, gli esiti TT, TC, CT e CC sono equiprobabili, e «una di ciascuna» è $\{\mathrm{TC}, \mathrm{CT}\}$, con probabilità $\frac{1}{2}$. Quando gli oggetti sembrano uguali, dai comunque a ciascuno un nome o un colore. Le monete non sanno che noi non riusciamo a distinguerle.
:::

## Modelli di probabilità

Alcuni esperimenti non hanno nessuna simmetria. Una puntina da disegno può cadere con la punta verso l'alto o verso il basso, e niente rende equiprobabili questi due esiti. Un dado truccato favorisce una faccia. In casi del genere assegniamo a ciascun esito la sua probabilità, a partire dai dati di molte [[trial|prove]] come in S13, Capitolo 8, oppure da un motivo fisica.

::: definition def:eql-model (Modello di probabilità) {lean="none: the school name for a probability mass function on a finite sample space, a nonnegative weight on each outcome with sum 1"}
Un modello di probabilità è uno spazio campionario finito $\Omega$ insieme a un numero $p(\omega) \ge 0$ per ogni esito $\omega$, tale che i numeri $p(\omega)$ sommino a 1. La probabilità di un evento $A$ è la somma di $p(\omega)$ sugli esiti $\omega$ in $A$:
$$ P(A) = \sum_{\omega \in A} p(\omega). $$
:::

Quando ciascuno degli $N$ esiti ha $p(\omega) = \frac{1}{N}$, la somma ha $|A|$ termini uguali a $\frac{1}{N}$, quindi $P(A) = \frac{|A|}{N}$. La definizione della @sec:eql-space è il caso particolare degli esiti equiprobabili.

::: theorem thm:eql-model-rules (Le regole in ogni modello)
In ogni modello di probabilità, $0 \le P(A) \le 1$, $P(\varnothing) = 0$ e $P(\Omega) = 1$. La regola della somma, la regola del complementare e la regola $P(A \cup B) = P(A) + P(B) - P(A \cap B)$ valgono per tutti gli eventi $A$ e $B$.
:::

::: proof
La somma su $\varnothing$ non ha termini, quindi è 0, e la somma su $\Omega$ è 1 per definizione. Ciascun $p(\omega)$ è almeno 0, quindi $P(A) \ge 0$, e $P(A) \le P(\Omega) = 1$, perché la somma su $\Omega$ contiene tutti i termini della somma su $A$ più altri termini che sono almeno 0. Se $A$ e $B$ sono incompatibili, ogni esito di $A \cup B$ appartiene a uno solo dei due. Quindi la somma su $A \cup B$ si divide nella somma su $A$ e nella somma su $B$: è la regola della somma. La regola del complementare segue dalla regola della somma come nel @thm:eql-complement. Per qualsiasi $A$ e $B$, l'unione $A \cup B$ è l'unione degli eventi incompatibili $A$ e $B \cap A^c$, e $B$ è l'unione degli eventi incompatibili $A \cap B$ e $B \cap A^c$. Quindi $P(A \cup B) = P(A) + P(B \cap A^c) = P(A) + P(B) - P(A \cap B)$.
:::

Quindi le regole della @sec:eql-rules non dipendono dagli esiti equiprobabili. D'ora in poi le usiamo in ogni modello.

::: example ex:eql-loaded (Un dado truccato)
Un dado è truccato in modo che esca un sei con probabilità 0.25, mentre le altre cinque facce sono equiprobabili. Allora ciascuna delle altre facce ha probabilità $\frac{1 - 0.25}{5} = 0.15$. La probabilità di un numero pari è $p(2) + p(4) + p(6) = 0.15 + 0.15 + 0.25 = 0.55$ e la probabilità di un numero al massimo 4 è $4 \cdot 0.15 = 0.6$.
:::

## La simmetria fa risparmiare un conto

::: example ex:eql-second-card (La seconda carta)
Si pescano due carte da un mazzo mescolato. Qual è la probabilità che la seconda carta sia un asso?

Un modo lungo: gli esiti sono le $52 \cdot 51$ coppie ordinate di carte diverse. Se la seconda carta è un asso, può essere uno qualsiasi dei 4 assi, e allora la prima carta è una qualsiasi delle altre 51 carte. Quindi la probabilità è $\frac{4 \cdot 51}{52 \cdot 51} = \frac{4}{52} = \frac{1}{13}$.

Un modo breve: un mazzo mescolato mette ogni carta al secondo posto con la stessa probabilità con cui la mette al primo. Quindi la seconda carta è un asso con probabilità $\frac{4}{52}$, la stessa della prima carta.
:::

Il modo breve spesso sorprende. La prima carta non viene vista, quindi non cambia niente. Il Capitolo 8 chiede che cosa succede quando la prima carta la vediamo davvero.

::: check chk:eql-model
1. Si lanciano due monete. Trova la probabilità di ottenere esattamente una testa con uno spazio campionario di 4 esiti.
2. Trova la probabilità che la somma di due dadi sia 4, e la probabilità che sia almeno 10.
3. Una ruota della fortuna indica 1 con probabilità 0.5, 2 con probabilità 0.3 e 3 con probabilità 0.2. Trova la probabilità di ottenere un numero dispari.
4. Si pescano dieci carte da un mazzo mescolato. Trova la probabilità che la decima carta sia un cuore.
:::
