---
title: Le dimostrazioni come costruzioni
source: content/F7-type-theory/03-curry-howard/01-cuho-bhk.md
source_hash: "bd76a65f"
translator: agent
reviewed_by: ""
---

Questa sezione presenta la lettura su cui si fonda il capitolo: una dimostrazione è una costruzione. Con questa lettura il terzo escluso non ha dimostrazione, e la logica che resta è la logica intuizionistica di F2.

## L'interpretazione di Brouwer, Heyting e Kolmogorov

Nella logica classica una formula è vera o falsa, e una dimostrazione mostra quale dei due casi vale. Brouwer non accettò questo per gli enunciati sugli insiemi infiniti: per affermare che esiste un numero con una data proprietà, chiedeva un modo per trovarlo. Heyting e Kolmogorov scrissero che cosa sia una dimostrazione da questo punto di vista, connettivo per connettivo [@kolmogorov1932].

::: definition def:cuho-bhk (interpretazione BHK)
L'**interpretazione BHK** dice che cosa sia una dimostrazione di una formula, per induzione sulla formula.

1. Una dimostrazione di $A \wedge B$ è una coppia formata da una dimostrazione di $A$ e una dimostrazione di $B$.
2. Una dimostrazione di $A \vee B$ è una dimostrazione di $A$ oppure una dimostrazione di $B$, insieme all'informazione su quale delle due sia.
3. Una dimostrazione di $A \to B$ è un metodo che trasforma ogni dimostrazione di $A$ in una dimostrazione di $B$.
4. Non esiste una dimostrazione di $\bot$.

Che cosa sia una dimostrazione di una formula atomica resta aperto: dipende da ciò che afferma l'atomo. Poiché $\neg A$ è $A \to \bot$, una dimostrazione di $\neg A$ è un metodo che trasforma ogni dimostrazione di $A$ in una dimostrazione di $\bot$, e così mostra che $A$ non ha dimostrazione.
:::

::: lean def:cuho-bhk
:::

La parola «metodo» nel punto 3 non è precisata, quindi questa è una guida, non una definizione matematica come quella che F2 dà per la verità. Il resto del capitolo la precisa in un modo. Un metodo è un λ-termine tipato, e una dimostrazione di $A \wedge B$ è una coppia $\langle M, N \rangle$. Una dimostrazione di $A \vee B$ è un termine $\operatorname{inl}_B M$ oppure $\operatorname{inr}_A N$ che porta con sé l'informazione su quale lato vale. Questi termini sono definiti nella @sec:cuho-correspondence.

## Alcune formule secondo questa interpretazione

Prendi $A \to (B \to A)$. Una dimostrazione è un metodo che prende una dimostrazione $a$ di $A$ e restituisce una dimostrazione di $B \to A$, cioè un metodo che prende una dimostrazione di $B$ e restituisce una dimostrazione di $A$. Va bene un metodo che ignora il proprio ingresso e restituisce $a$. Nella notazione del Capitolo 2 è $\lambda a{:}A.\lambda b{:}B.a$, il combinatore $K$ con i tipi.

Prendi $A \to \neg \neg A$, cioè $A \to ((A \to \bot) \to \bot)$. Data una dimostrazione $a$ di $A$, serve un metodo che trasformi una dimostrazione $k$ di $A \to \bot$ in una dimostrazione di $\bot$: applica $k$ a $a$. Quindi il metodo è $\lambda a{:}A.\lambda k{:}\neg A.k\,a$.

Ora prendi $A \vee \neg A$. Una dimostrazione è una dimostrazione di $A$ oppure una dimostrazione di $\neg A$, con l'informazione su quale delle due sia. Per un $A$ generico non sappiamo nessuna delle due. Supponiamo che $A$ dica che qualche numero ha una proprietà verificabile per ogni numero. Allora una dimostrazione di $A$ è un numero con quella proprietà, e una dimostrazione di $\neg A$ è un metodo che confuta ogni candidato. Una dimostrazione di $A \vee \neg A$ per tutti questi $A$ deciderebbe ciascuna di queste domande, e non si conosce alcun metodo che lo faccia. Quindi l'interpretazione BHK non dà alcuna dimostrazione del terzo escluso. Non dà una dimostrazione neppure di $\neg \neg A \to A$. Un metodo che trasforma una confutazione di $\neg A$ in una dimostrazione di $A$ dovrebbe produrre un testimone sapendo soltanto che la sua assenza porta a una contraddizione.

La formula $\neg \neg (A \vee \neg A)$ è diversa. Data una dimostrazione $k$ di $\neg (A \vee \neg A)$, serve una dimostrazione di $\bot$. Un metodo che trasforma una dimostrazione $a$ di $A$ in $k(\operatorname{inl} a)$, cioè una dimostrazione di $\bot$, è una dimostrazione di $\neg A$. Allora $\operatorname{inr}$ applicato a questo metodo è una dimostrazione di $A \vee \neg A$, e $k$ applicata a essa è una dimostrazione di $\bot$. Quindi la doppia negazione del terzo escluso ha una dimostrazione, mentre il terzo escluso non ne ha alcuna. Il termine è $\lambda k{:}\neg(A \vee \neg A).k(\operatorname{inr}_A(\lambda a{:}A.k(\operatorname{inl}_{\neg A} a)))$.

## La logica intuizionistica

F2 definisce la logica intuizionistica con le regole: una derivazione è intuizionistica se non usa la regola RAA, e $\Gamma \vdash_{\mathrm{i}} A$ dice che una derivazione intuizionistica di $A$ ha le sue ipotesi aperte in $\Gamma$ (@def:pnd-intuitionistic). Le nove regole che restano sono quelle della @fig:pnd-rule-chart senza RAA. La RAA non va d'accordo con l'interpretazione BHK, per il motivo dato sopra per $\neg \neg A \to A$.

F2 ha dimostrato con tre valori di verità che $\nvdash_{\mathrm{i}} p \vee \neg p$, $\nvdash_{\mathrm{i}} \neg\neg p \to p$ e $\nvdash_{\mathrm{i}} ((p \to q) \to p) \to p$ (@prop:psc-peirce-not-intuitionistic). Una sola tavola di questo tipo non basta per tutte le formule prive di derivazione. Questo capitolo dà due metodi che funzionano: una ricerca di termini di prova nella @sec:cuho-inhabitation, per le formule senza $\vee$, e modelli di Kripke nella @sec:cuho-kripke, per tutte le formule.

In questo capitolo le formule sono quelle di F2 costruite a partire dalle variabili $p$, $q$, $r$, ... e $\bot$ con $\wedge$, $\vee$ e $\to$, e $\neg A$ è $A \to \bot$. Scriviamo le formule con le lettere $A$, $B$, $C$, come il Capitolo 2 scrive i tipi, perché esse saranno tipi. La freccia $\to$ associa a destra, $\wedge$ lega più strettamente di $\vee$ ed entrambi legano più strettamente di $\to$, così $p \wedge q \to q \wedge p$ è $(p \wedge q) \to (q \wedge p)$.
