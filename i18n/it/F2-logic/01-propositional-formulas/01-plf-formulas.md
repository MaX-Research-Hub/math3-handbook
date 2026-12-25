---
title: Le formule come oggetti
source: content/F2-logic/01-propositional-formulas/01-plf-formulas.md
source_hash: "be3a7627"
translator: agent
reviewed_by: ""
---

Una formula di F1 come $(p \wedge q) \Rightarrow \neg r$ era uno schema per enunciati: al posto di $p$, $q$ e $r$ si mettono degli enunciati e si ottiene un enunciato. In questo libro una formula è una stringa finita di simboli, una cosa che possiamo contare, tagliare e confrontare, come facciamo con i numeri. Questa sezione fissa i simboli e dice quali stringhe sono formule.

## I simboli

::: definition def:plf-propositional-variable (Variabili proposizionali e simboli)
Le **variabili proposizionali** sono i simboli $p_0, p_1, p_2, \dots$, uno per ogni numero naturale. Gli altri simboli sono la costante $\bot$, i connettivi $\neg$, $\wedge$, $\vee$, $\to$ e $\leftrightarrow$, e le due parentesi $($ e $)$. Una *stringa* è una sequenza finita di simboli.
:::

::: lean def:plf-propositional-variable
:::

Scriviamo anche $p$, $q$ e $r$ per le variabili proposizionali. Ogni variabile è un solo simbolo: $p_{12}$ è un simbolo, non tre. La costante $\bot$, letta «falso», rappresenta un enunciato falso fisso. Il connettivo $\to$ è il «se ... allora» di F1, che F1 scriveva $\Rightarrow$; il motivo della nuova freccia viene più avanti. Una stringa ha una lunghezza, il numero dei suoi simboli, e due stringhe sono uguali quando hanno la stessa lunghezza e lo stesso simbolo in ogni posizione. La stringa $\sigma\tau$ è $\sigma$ seguita da $\tau$, e $\sigma$ è un *segmento iniziale* di $\sigma\tau$; è un segmento iniziale proprio quando $\tau$ non è vuota.

L'insieme delle variabili è numerabile (F1, Sezione 10.3). Alcuni capitoli successivi hanno bisogno di più variabili, e ogni risultato di questo capitolo vale per un insieme qualsiasi di variabili, con le stesse dimostrazioni.

## Le formule

Una formula è una stringa che possiamo costruire a partire dalle variabili e da $\bot$ mediante i connettivi, un passo alla volta. Un elenco dei passi è un certificato che la stringa è una formula.

::: definition def:plf-formula (Formula)
Una *sequenza di costruzione* è una sequenza finita di stringhe $\sigma_1, \dots, \sigma_n$ in cui ogni $\sigma_k$ è di una di queste forme:

1. una variabile proposizionale, oppure $\bot$;
2. $\neg \sigma_i$ per un certo $i < k$;
3. $(\sigma_i \wedge \sigma_j)$, $(\sigma_i \vee \sigma_j)$, $(\sigma_i \to \sigma_j)$ oppure $(\sigma_i \leftrightarrow \sigma_j)$ per certi $i, j < k$.

Una stringa è una **formula proposizionale**, o semplicemente formula, quando è l'ultima stringa di qualche sequenza di costruzione. Le formule di forma 1 sono *atomiche*.
:::

::: lean def:plf-formula
:::

Ogni connettivo binario porta con sé una coppia di parentesi, mentre $\neg$ non ne ha. Scriviamo $\circ$ per uno qualsiasi dei quattro connettivi binari, così la forma 3 è $(\sigma_i \circ \sigma_j)$.

::: example ex:plf-construction (Una sequenza di costruzione)
La stringa $((p \wedge q) \to \neg r)$ della @fig:plf-opening è una formula, per la sequenza di costruzione
$$ p, \quad q, \quad (p \wedge q), \quad r, \quad \neg r, \quad ((p \wedge q) \to \neg r) . $$
Ogni stringa è una variabile, oppure è costruita da stringhe precedenti dell'elenco. La sequenza non è unica: anche $r, \neg r, p, q, (p \wedge q), ((p \wedge q) \to \neg r)$ funziona, e funziona anche qualsiasi sequenza con stringhe in più.
:::

Ogni stringa di una sequenza di costruzione è una formula, perché la parte della sequenza fino a quella stringa è a sua volta una sequenza di costruzione. Questo dà il primo fatto sulla forma di una formula.

::: lemma lem:plf-forms (Le quattro forme)
Ogni formula $\varphi$ è una variabile, oppure $\bot$, oppure $\neg \psi$ con $\psi$ formula, oppure $(\psi \circ \chi)$ con $\psi$ e $\chi$ formule e $\circ$ un connettivo binario. Negli ultimi due casi $\psi$ e $\chi$ sono più corte di $\varphi$.
:::

::: proof
Prendiamo una sequenza di costruzione che termina con $\varphi$. L'ultima stringa è di forma 1, 2 o 3 della @def:plf-formula. Nel caso 2 è $\neg \sigma_i$, e $\sigma_i$ è una formula perché $\sigma_1, \dots, \sigma_i$ è una sequenza di costruzione. Il caso 3 è analogo con due stringhe. La stringa $\neg \psi$ ha un simbolo in più di $\psi$, e $(\psi \circ \chi)$ ha tre simboli in più di $\psi$ e $\chi$ messe insieme.
:::

::: lean lem:plf-forms
:::

Vale anche il viceversa: una variabile e $\bot$ sono formule, e se $\psi$ e $\chi$ sono formule, allora lo sono anche $\neg \psi$ e $(\psi \circ \chi)$. Unisci una sequenza di costruzione di $\psi$ a una di $\chi$ e aggiungi la nuova stringa alla fine. Quindi le formule sono le stringhe che le tre regole producono. In altre parole, l'insieme delle formule è il più piccolo insieme di stringhe che contiene le formule atomiche ed è chiuso rispetto alle regole (@exr:plf-smallest-set).

Il lemma mostra anche come si riconosce che una stringa non è una formula. La stringa $(p)$ inizia con una parentesi, quindi sarebbe $(\psi \circ \chi)$, ma non ha alcun connettivo binario. La stringa $p \wedge q$ ha più di un simbolo e inizia con una variabile, quindi non ha nessuna delle quattro forme.

::: example ex:plf-not-formulas (Stringhe che non sono formule)
Nessuna di queste stringhe è una formula: $\neg$, $p q$, $(p \wedge q$, $(p \wedge q \vee r)$, $(\neg p)$, $)p($. Per $(p \wedge q \vee r)$: se fosse $(\psi \circ \chi)$, il connettivo $\circ$ sarebbe $\wedge$ oppure $\vee$. Con $\circ = \wedge$ si otterrebbe $\chi = q \vee r$, e con $\circ = \vee$ si otterrebbe $\psi = p \wedge q$. Nessuna di queste due è una formula, per l'osservazione precedente.
:::

Le parentesi rendono le stringhe lunghe. Quando parliamo di formule, omettiamo la coppia di parentesi più esterna, e scriviamo $p \wedge q$ per $(p \wedge q)$ e $(p \wedge q) \to \neg r$ per $((p \wedge q) \to \neg r)$. Non omettiamo altre parentesi. Questa è una convenzione sul modo di scrivere, mentre le formule stesse conservano tutte le loro parentesi. Quando conta il numero dei simboli, scriviamo la formula per esteso.

## Linguaggio oggetto e metalinguaggio

Questo libro usa due linguaggi insieme, e conviene tenerli separati. Le formule sono stringhe del *linguaggio oggetto*, il linguaggio che studiamo. Gli enunciati che dimostriamo sulle formule sono nel *metalinguaggio*, che è l'italiano con la matematica di F1. «$(p \to q)$ è una formula» è un enunciato del metalinguaggio su una stringa del linguaggio oggetto. La @fig:plf-object-meta mostra i due livelli.

::: figure fig:plf-object-meta {fig=f2-plf-object-meta width=0.95}
I due livelli. Sotto: le formule, stringhe del linguaggio oggetto. Sopra: gli enunciati sulle formule, nel metalinguaggio. La doppia freccia $\Rightarrow$ di F1 compare solo nel livello superiore, tra enunciati; dentro una formula la freccia è $\to$.
:::

Ecco il motivo delle due frecce. Dentro una formula scriviamo $\to$, un simbolo del linguaggio oggetto. Tra enunciati del metalinguaggio scriviamo $\Rightarrow$ e $\Leftrightarrow$, come in F1, e ragioniamo con esse secondo le regole di F1. Quindi «$\varphi$ è una tautologia $\Rightarrow$ $\neg \varphi$ non è soddisfacibile» è un enunciato sulle formule, mentre $(p \to \neg \neg p)$ è una formula.

Le lettere greche $\varphi$, $\psi$ e $\chi$ sono nomi nel metalinguaggio per le formule, e $\Gamma$ e $\Delta$ sono nomi per insiemi di formule. Non sono simboli del linguaggio oggetto. Quando scriviamo $(\varphi \wedge \psi)$, intendiamo la stringa fatta di una parentesi sinistra, la stringa $\varphi$, il simbolo $\wedge$, la stringa $\psi$ e una parentesi destra. Una lettera come $p$ in una formula esposta è una variabile del linguaggio oggetto.

La distinzione non è una questione di gusto. Nel Capitolo 11 una formula di aritmetica dice qualcosa sulle formule, per mezzo di una codifica delle stringhe con i numeri. Senza un confine netto tra ciò che una formula dice e ciò che noi diciamo di essa, il ragionamento di Gödel non si può nemmeno enunciare.

In Lean, e in F4, le formule formano un tipo induttivo, quindi una formula è un albero fin dall'inizio. Lavoriamo con le stringhe perché un verificatore di dimostrazioni e un lettore umano leggono entrambi un testo, e il passo dal testo all'albero è il punto in cui sta il lavoro.

::: check chk:plf-formulas
1. Scrivi una sequenza di costruzione per $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$.
2. Quali di queste stringhe sono formule: $\neg \neg p$, $(\neg p)$, $(p \to (q \to p))$, $((p \vee q)$?
3. «$(p \to q)$ è una formula» è una formula, oppure un enunciato del metalinguaggio?
:::
