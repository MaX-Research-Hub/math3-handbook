---
title: Insiemi ricorsivamente enumerabili
source: content/F5-computability/08-computably-enumerable/01-cenum-sets.md
source_hash: "9028f954"
translator: agent
reviewed_by: ""
---

Un programma che si ferma sui membri di un insieme e gira per sempre sugli altri numeri conferma ogni membro in tempo finito. L'esecuzione intrecciata trasforma un simile programma in una lista (@prop:halt-dovetail). Questa sezione prende come definizione i domini dei programmi e mostra che altre definizioni naturali danno gli stessi insiemi.

::: definition def:cenum-ce (Insieme ricorsivamente enumerabile)
Un insieme $A \subseteq \mathbb{N}$ è un **insieme ricorsivamente enumerabile**, o insieme r.e., se $A = W_e$ per un certo $e$, cioè se $A$ è il dominio di una funzione calcolabile parziale di un argomento. Un insieme $A \subseteq \mathbb{N}^k$ è r.e. se è il dominio di una funzione calcolabile parziale di $k$ argomenti.
:::

::: lean def:cenum-ce
:::

I libri recenti in inglese dicono *computably enumerable*, o c.e.; in italiano resta in uso ricorsivamente enumerabile, o r.e. F2 usava il termine *insieme elencabile* per un insieme che un programma può elencare, e il @thm:cenum-equivalent-forms mostra che si tratta della stessa nozione. Per definizione, $W_0, W_1, W_2, \dots$ è una lista di tutti gli insiemi r.e., ciascuno ripetuto molte volte. Un programma $P_e$ con $W_e = A$ risponde «sì» sui membri di $A$ e non dà risposta sugli altri.

Ogni insieme decidibile è r.e. Se un programma calcola la funzione indicatrice $\chi_A$, modificalo in modo che entri in ciclo quando la risposta è $0$. Il nuovo programma si ferma esattamente su $A$. Mathlib chiama un predicato r.e. `REPred`.

::: theorem thm:cenum-equivalent-forms (Quattro forme della definizione)
Per un insieme $A \subseteq \mathbb{N}$ le seguenti condizioni sono equivalenti.

1. $A$ è il dominio di una funzione calcolabile parziale.
2. $A$ è l'immagine di una funzione calcolabile parziale.
3. $A = \emptyset$, oppure $A$ è l'immagine di una funzione calcolabile totale.
4. $A = \{ x : \exists y \, R(x, y) \}$ per una relazione decidibile $R \subseteq \mathbb{N}^2$.
:::

::: lean thm:cenum-equivalent-forms
:::

La forma 3 è una macchina di stampa: un programma che stampa $f(0), f(1), f(2), \dots$ uno dopo l'altro stampa esattamente i membri di $A$. Può stamparli in qualsiasi ordine e più volte. La forma 4 dice che ogni membro ha un testimone $y$ che un programma può verificare.

::: proof
Dimostriamo $1 \Rightarrow 4 \Rightarrow 3 \Rightarrow 2 \Rightarrow 1$, seguendo il quadrato della @fig:cenum-forms.

($1 \Rightarrow 4$) Sia $A = W_e$. Per l'@exr:murec-graph, $x \in W_e$ esattamente quando $\exists s \, T(e, x, s)$, e il predicato $T$ di Kleene è ricorsivo primitivo (@thm:murec-normal-form). Prendiamo $R(x, s) = T(e, x, s)$.

($4 \Rightarrow 3$) Sia $A \ne \emptyset$ e fissiamo $a \in A$. Definiamo
$$ f(z) = \begin{cases} \pi_1(z) & \text{se } R(\pi_1(z), \pi_2(z)), \\ a & \text{altrimenti.} \end{cases} $$
Allora $f$ è totale e calcolabile, e ogni suo valore appartiene ad $A$. Se $x \in A$ con testimone $y$, allora $f(\pi(x, y)) = x$. Quindi $A$ è l'immagine di $f$.

($3 \Rightarrow 2$) Una funzione calcolabile totale è anche una funzione calcolabile parziale, e $\emptyset$ è l'immagine della funzione che non è definita in nessun punto.

($2 \Rightarrow 1$) Sia $A$ l'immagine di $\varphi_e$. Sull'ingresso $x$, un programma esamina $z = 0, 1, 2, \dots$, scrive $z = \pi(u, t)$, esegue $P_e$ su $u$ per $t$ passi e si ferma se l'esecuzione si ferma con uscita $x$. Si ferma esattamente quando $\varphi_e(u) = x$ per un certo $u$, quindi il suo dominio è $A$.
:::

::: figure fig:cenum-forms {fig=f5-cenum-forms width=0.9}
Le quattro forme di un insieme r.e. e le dimostrazioni del @thm:cenum-equivalent-forms tra loro. Ogni freccia indica la costruzione che trasforma una descrizione di una forma in una descrizione della forma successiva.
:::

La dimostrazione di $2 \Rightarrow 1$ intreccia le esecuzioni sulle coppie $(u, t)$, come nel Capitolo 6. L'ordine della lista si perde nel passo. Nella @fig:cenum-opening il programma $P_{10}$ si ferma subito su $10$, quindi $10$ viene prima di $9$. Un programma che stampasse un insieme infinito in ordine crescente lo deciderebbe (@exr:cenum-squares), quindi $K$ non ammette una simile lista.

Gli insiemi r.e. sono chiusi per intersezione, unione, $\exists$ e $\forall$ limitato, ma non per la negazione né per il $\forall$ non limitato.

::: proposition prop:cenum-union (Chiusura per unione, intersezione e controimmagini)
Se $A$ e $B$ sono r.e., allora anche $A \cup B$ e $A \cap B$ lo sono. Se $f$ è totale e calcolabile e $B$ è r.e., allora $f^{-1}(B)$ è r.e. In particolare, se $A \le_m B$ e $B$ è r.e., allora $A$ è r.e.
:::

::: proof
Siano $A = W_a$ e $B = W_b$. Per $A \cap B$, esegui $P_a$ su $x$ e poi $P_b$ su $x$. Per $A \cup B$, esegui $P_a$ e $P_b$ su $x$ a turno, un passo ciascuno, e fermati appena una delle esecuzioni si ferma. Per $f^{-1}(B)$, calcola $f(x)$ ed esegui $P_b$ su di esso. Una riduzione è una tale funzione $f$ (@def:rice-many-one).
:::

::: lean prop:cenum-union
:::

::: proposition prop:cenum-projection (Proiezione)
Se $R \subseteq \mathbb{N}^2$ è r.e., allora $\{ x : \exists y \, R(x, y) \}$ è r.e.
:::

::: proof
La dimostrazione di $1 \Rightarrow 4$ funziona per insiemi di coppie, quindi $R(x, y) \iff \exists s \, Q(x, y, s)$ per una $Q$ decidibile. Allora $\exists y \, R(x, y) \iff \exists z \, Q(x, \pi_1(z), \pi_2(z))$, e la relazione $Q(x, \pi_1(z), \pi_2(z))$ di $x$ e $z$ è decidibile. Si applica la forma 4.
:::

::: lean prop:cenum-projection
:::

Una ricerca di un testimone porta da un insieme r.e. a un insieme r.e., mentre un controllo su tutti gli $y$ non lo fa, come mostra la @sec:cenum-rice-shapiro. Per l'@exr:murec-graph, il dominio e il grafo di una funzione calcolabile parziale sono r.e. Viceversa, una funzione con grafo r.e. è calcolabile (@exr:cenum-graph).

::: check chk:cenum-sets
1. L'insieme degli $e$ tali che $P_e$ ha un'istruzione $\mathrm{halt}$ è r.e.?
2. Trova una funzione calcolabile totale la cui immagine è $K$.
3. Perché la dimostrazione di $4 \Rightarrow 3$ richiede un elemento $a \in A$?
:::
