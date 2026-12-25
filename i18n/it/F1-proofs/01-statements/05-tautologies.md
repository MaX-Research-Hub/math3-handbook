---
title: Tautologie e ragionamenti validi
source: content/F1-proofs/01-statements/05-tautologies.md
source_hash: "7a7b16bc"
translator: agent
reviewed_by: ""
---

Alcune formule sono vere in ogni riga della loro tavola di verità, qualunque cosa dicano le loro lettere. La più semplice è $p \vee \neg p$: «piove o non piove». Non ci dice nulla sul meteo, ma non può mai essere falsa.

| $p$ | $\neg p$ | $p \vee \neg p$ | $p \wedge \neg p$ |
| --- | --- | --- | --- |
| V | F | V | F |
| F | V | V | F |

L'ultima colonna mostra il caso opposto: $p \wedge \neg p$, «piove e non piove», è falsa in ogni riga.

::: definition def:tautology (Tautologia)
Una formula è una **tautologia** quando è vera in ogni riga della sua tavola di verità. Una formula è una **contraddizione** quando è falsa in ogni riga della sua tavola di verità.
:::

Quindi $p \vee \neg p$ è una tautologia, e $p \wedge \neg p$ è una contraddizione. La maggior parte delle formule non è né l'una né l'altra: $p \Rightarrow q$ è vera in tre righe e falsa in una. Una formula è una tautologia esattamente quando la sua negazione è una contraddizione, perché $\neg$ trasforma ogni V dell'ultima colonna in F.

Tautologie ed equivalenze sono due facce di un'unica idea. Per la definizione di $\Leftrightarrow$, la formula $A \Leftrightarrow B$ è vera in una riga esattamente quando $A$ e $B$ hanno lo stesso valore in quella riga. Quindi $A \equiv B$ vale esattamente quando $A \Leftrightarrow B$ è una tautologia. Il programma Go della @sec:not-and-or verifica un'equivalenza in questo modo.

::: example ex:stmt-tautologies (Tre tautologie)
1. Il principio del terzo escluso $p \vee \neg p$: ogni enunciato è vero o falso.
2. $(p \wedge q) \Rightarrow p$. L'ipotesi è vera solo nella prima riga, dove è vera anche $p$. Nelle altre righe l'ipotesi è falsa, quindi l'implicazione è vera.
3. $p \Rightarrow (p \vee q)$. Nelle righe dove $p$ è vera, anche $p \vee q$ è vera. Nelle altre righe l'ipotesi è falsa.
:::

## Ragionamenti validi

Un ragionamento parte da alcuni enunciati, le sue premesse, e arriva a un enunciato, la sua conclusione. Ne vediamo uno sui numeri interi:

> Se $n$ è divisibile per 6, allora $n$ è pari. Il numero $n$ è divisibile per 6. Quindi $n$ è pari.

Ci fidiamo di questo ragionamento senza sapere che cosa sia $n$. La sua forma è «$p \Rightarrow q$, e $p$, quindi $q$», e la forma è l'unica cosa che conta. Per due enunciati qualsiasi $p$ e $q$, se entrambe le premesse sono vere, è vera anche la conclusione. La definizione seguente rende questo preciso.

::: definition def:stmt-valid-argument (Ragionamento valido)
Un ragionamento con premesse $A_1, \dots, A_n$ e conclusione $B$ è un **ragionamento valido** quando $B$ è vera in ogni riga della tavola di verità in cui tutte le premesse $A_1, \dots, A_n$ sono vere. In altre parole, la formula $(A_1 \wedge \dots \wedge A_n) \Rightarrow B$ è una tautologia.
:::

Un ragionamento valido non promette una conclusione vera. Promette una conclusione vera solo quando le premesse sono vere. «Se 7 è pari, allora 49 è pari; 7 è pari; quindi 49 è pari» è valido, e la sua conclusione è falsa, perché la sua seconda premessa è falsa. Questa distinzione è la struttura di ogni dimostrazione: la logica deve essere valida, e i fatti da cui si parte devono essere veri.

Per verificare un ragionamento, si scrive una tavola con una colonna per ogni premessa e per la conclusione. Si segnano le righe in cui tutte le premesse sono vere. Il ragionamento è valido quando la conclusione è vera in ogni riga segnata. Ecco la tavola per «$p \Rightarrow q$, e $p$, quindi $q$»:

| $p$ | $q$ | premessa $p \Rightarrow q$ | premessa $p$ | conclusione $q$ |
| --- | --- | --- | --- | --- |
| V | V | V | V | V |
| V | F | F | V | F |
| F | V | V | F | V |
| F | F | V | F | F |

Entrambe le premesse sono vere solo nella prima riga, e lì la conclusione è vera. Quindi il ragionamento è valido.

::: proposition prop:stmt-argument-forms (Tre forme valide)
Siano $p$, $q$ e $r$ degli enunciati. Le tre forme di ragionamento seguenti sono valide.

1. **Modus ponens**: da $p \Rightarrow q$ e $p$, concludi $q$.
2. **Modus tollens**: da $p \Rightarrow q$ e $\neg q$, concludi $\neg p$.
3. Regola della catena: da $p \Rightarrow q$ e $q \Rightarrow r$, concludi $p \Rightarrow r$.
:::

::: proof
1. La tavola qui sopra lo dimostra.
2. La premessa $\neg q$ è vera solo nelle righe dove $q$ è F, la seconda e la quarta della tavola qui sopra. Nella seconda riga $p \Rightarrow q$ è F. Quindi entrambe le premesse sono vere solo nella quarta riga, dove $p$ è F e la conclusione $\neg p$ è vera.
3. Supponiamo che una riga renda falsa la conclusione $p \Rightarrow r$. Allora in quella riga $p$ è V e $r$ è F. Se $q$ è V in quella riga, la premessa $q \Rightarrow r$ è F. Se $q$ è F, la premessa $p \Rightarrow q$ è F. Quindi nessuna riga rende vere entrambe le premesse e falsa la conclusione, e il ragionamento è valido.
:::

::: lean prop:stmt-argument-forms
:::

La dimostrazione del punto 3 non esamina tutte e otto le righe. Cerca una riga che mostrerebbe che il ragionamento non è valido, e dimostra che una simile riga non esiste. Il Capitolo 3 usa questa idea per le dimostrazioni sui numeri. La @fig:stmt-argument-forms disegna le prime due forme.

::: figure fig:stmt-argument-forms {fig=f1-argument-forms width=1}
Modus ponens (a) e modus tollens (b). In entrambi, la freccia è la premessa $p \Rightarrow q$. In (a) conosciamo l'inizio della freccia e otteniamo la sua fine. In (b) sappiamo che la fine non vale, e quindi non vale nemmeno l'inizio.
:::

I nomi sono latini. Modus ponens è «il modo che pone»: poniamo $p$, e otteniamo $q$. Modus tollens è «il modo che toglie»: togliamo $q$, e se ne va anche $p$. Il modus tollens è il modus ponens applicato al contronominale $\neg q \Rightarrow \neg p$ della @prop:contrapositive.

::: example ex:stmt-valid-numbers (Ragionamenti sui numeri)
1. «Se $x > 3$, allora $x^2 > 9$. Sappiamo che $x^2 \le 9$. Quindi $x \le 3$.» Questo è un modus tollens, con $p$ «$x > 3$» e $q$ «$x^2 > 9$». È valido.
2. «Se $n$ è divisibile per 4, allora $n$ è divisibile per 2. Se $n$ è divisibile per 2, allora $n^2$ è divisibile per 4. Quindi se $n$ è divisibile per 4, allora $n^2$ è divisibile per 4.» Questa è la regola della catena. È valido.
:::

Due ragionamenti sembrano queste forme ma non sono validi. Una riga della tavola in cui tutte le premesse sono vere e la conclusione è falsa mostra che un ragionamento non è valido.

::: pitfall pit:stmt-affirm-consequent (Affermare la tesi)
«Se $n$ è divisibile per 6, allora $n$ è pari. Il numero $n$ è pari. Quindi $n$ è divisibile per 6.» La forma è «$p \Rightarrow q$, e $q$, quindi $p$», e non è valida. Nella riga dove $p$ è F e $q$ è V, entrambe le premesse sono vere e la conclusione è falsa. Il numero $n = 4$ è un caso di questo tipo. L'errore confonde l'implicazione con il suo viceversa.
:::

::: pitfall pit:stmt-deny-antecedent (Negare l'ipotesi)
«Se $n$ è divisibile per 6, allora $n$ è pari. Il numero $n$ non è divisibile per 6. Quindi $n$ non è pari.» La forma è «$p \Rightarrow q$, e $\neg p$, quindi $\neg q$», e la stessa riga, $p$ F e $q$ V, mostra che non è valida. Anche qui $n = 4$ è un caso. L'errore confonde l'implicazione con la sua contraria.
:::

## La soluzione dell'enigma delle carte

Ora possiamo risolvere l'enigma che ha aperto il capitolo. Per ogni carta, sia $p$ «la carta ha una vocale su un lato» e $q$ «la carta ha un numero pari sull'altro». La regola afferma $p \Rightarrow q$ per ogni carta, e fallisce per una carta esattamente quando quella carta ha $p$ vera e $q$ falsa: una vocale con un numero dispari.

1. La carta E mostra una vocale, quindi $p$ è vera. Se il numero nascosto è dispari, la regola fallisce. Devi girarla.
2. La carta K mostra una consonante, quindi $p$ è falsa, e $p \Rightarrow q$ è vera qualunque sia il numero nascosto. Puoi lasciarla stare.
3. La carta 4 mostra un numero pari, quindi $q$ è vera, e $p \Rightarrow q$ è vera qualunque sia la lettera nascosta. Puoi lasciarla stare. Girarla è l'errore del @pit:stmt-affirm-consequent.
4. La carta 7 mostra un numero dispari, quindi $q$ è falsa. Se la lettera nascosta è una vocale, la regola fallisce. Devi girarla. Questo è un modus tollens: se la regola vale, la carta 7 non ha una vocale.

Quindi la risposta è: le carte E e 7. Wason scoprì che poche persone giravano la carta 7 [@wason1968]. Controllavano che la regola funzionasse dove dice qualcosa, ma non cercavano l'unico caso che potrebbe smentirla. In matematica questa seconda abitudine è la più importante: per verificare un'affermazione «se $p$, allora $q$», cerca un caso con $p$ vera e $q$ falsa.

::: check chk:stmt-tautologies
1. $(p \Rightarrow q) \vee (q \Rightarrow p)$ è una tautologia, una contraddizione o nessuna delle due?
2. Il ragionamento «$p \vee q$, e $\neg p$, quindi $q$» è valido?
3. «Se la funzione è un polinomio, allora è continua. La funzione non è continua. Quindi non è un polinomio.» Indica la forma di questo ragionamento.
4. Una regola dice «se una persona beve birra, la persona ha almeno 18 anni». A un tavolo vedi quattro persone: una beve birra, una beve succo, una ha 25 anni e una ha 16 anni. Di quale persona devi controllare la bevanda o l'età?
:::
