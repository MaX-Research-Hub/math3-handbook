---
title: Soddisfacibilità e conseguenza
source: content/F2-logic/01-propositional-formulas/05-plf-consequence.md
source_hash: "6604dd9f"
translator: agent
reviewed_by: ""
---

F1 ha posto due domande sulle formule. Una formula è vera in ogni riga della sua tavola? Una conclusione vale in ogni riga in cui valgono le premesse? Questa sezione le pone per insiemi di formule, che possono essere infiniti. Le due domande si rivelano una sola domanda, quella della soddisfacibilità.

## Insiemi soddisfacibili

::: definition def:plf-satisfiable (Soddisfacibile)
Sia $\Gamma$ un insieme di formule. Una assegnazione di verità $v$ *soddisfa* $\Gamma$ quando $\overline{v}(\varphi) = 1$ per ogni $\varphi \in \Gamma$. L'insieme $\Gamma$ è **soddisfacibile** quando qualche assegnazione di verità lo soddisfa, e insoddisfacibile altrimenti. Una formula $\varphi$ è soddisfacibile quando lo è l'insieme $\{\varphi\}$.
:::

::: lean def:plf-satisfiable
:::

L'insieme $\{p \to q, \ q \to r, \ p\}$ è soddisfacibile, per $p = q = r = 1$. L'insieme $\{p, \neg p\}$ non lo è. Una formula è insoddisfacibile esattamente quando è una contraddizione nel senso di F1, falsa in ogni riga della sua tavola. Un insieme infinito può essere insoddisfacibile mentre tutti i suoi sottoinsiemi finiti sono soddisfacibili? Il Capitolo 4 dimostra che non può: un insieme di formule è soddisfacibile quando lo sono tutti i suoi sottoinsiemi finiti. Questo è il teorema di compattezza della logica proposizionale.

## Conseguenza

::: definition def:plf-consequence (Conseguenza semantica)
Sia $\Gamma$ un insieme di formule e $\varphi$ una formula. Allora $\varphi$ è una **conseguenza semantica** di $\Gamma$, che si scrive $\Gamma \models \varphi$, quando ogni assegnazione di verità che soddisfa $\Gamma$ soddisfa anche $\varphi$. Scriviamo $\psi_1, \dots, \psi_n \models \varphi$ per $\{\psi_1, \dots, \psi_n\} \models \varphi$, e $\models \varphi$ per $\varnothing \models \varphi$.
:::

::: lean def:plf-consequence
:::

Poiché ogni assegnazione soddisfa $\varnothing$, l'enunciato $\models \varphi$ dice che ogni assegnazione soddisfa $\varphi$: dunque $\models \varphi$ dice che $\varphi$ è una tautologia (@def:tautology). Allo stesso modo $\varphi \equiv \psi$ vale esattamente quando $\varphi \models \psi$ e $\psi \models \varphi$, cioè esattamente quando $\models (\varphi \leftrightarrow \psi)$. Il simbolo $\models$ è un simbolo del metalinguaggio: $\Gamma \models \varphi$ è un enunciato su $\Gamma$ e $\varphi$, vero o falso, e non è una formula.

::: example ex:plf-consequence (Una catena di implicazioni)
Sia $\Gamma = \{p \to q, \ q \to r\}$ e $\varphi = p \to r$. Ci sono 8 assegnazioni di $p$, $q$, $r$. Scriviamo ciascuna come stringa dei valori di $p$, $q$ e $r$, così che 101 dia a $p$ e $r$ il valore 1. Le assegnazioni che soddisfano $\Gamma$ sono 000, 001, 011 e 111. Le assegnazioni che soddisfano $\varphi$ sono quelle con $p = 0$ oppure $r = 1$: 000, 001, 010, 011, 101 e 111. Il primo insieme è contenuto nel secondo, quindi $\Gamma \models \varphi$. La @fig:plf-consequence-sets disegna i due insiemi.
:::

::: figure fig:plf-consequence-sets {fig=f2-plf-consequence-sets width=0.95}
Le 8 assegnazioni di $p$, $q$, $r$, ciascuna scritta come i valori di $p$, $q$ e $r$. La regione interna contiene le assegnazioni che soddisfano $\Gamma = \{p \to q, q \to r\}$, e quella intermedia le assegnazioni che soddisfano $\varphi = p \to r$. La regione interna è contenuta in quella intermedia, che è ciò che significa $\Gamma \models \varphi$.
:::

Un $\Gamma$ più grande ha un insieme di assegnazioni più piccolo, quindi ha più conseguenze. Se $\Gamma$ è insoddisfacibile, il suo insieme è vuoto, e ogni $\varphi$ è conseguenza di $\Gamma$.

## Conseguenza e insoddisfacibilità

::: proposition prop:plf-consequence-unsat (Conseguenza per assurdo)
$\Gamma \models \varphi$ se e solo se $\Gamma \cup \{\neg \varphi\}$ è insoddisfacibile.
:::

::: proof
Supponiamo $\Gamma \models \varphi$ e sia $v$ un'assegnazione che soddisfa $\Gamma$. Allora $\overline{v}(\varphi) = 1$, quindi $\overline{v}(\neg \varphi) = 0$ e $v$ non soddisfa $\Gamma \cup \{\neg \varphi\}$. Quindi nessuna assegnazione soddisfa questo insieme.

Viceversa, supponiamo che $\Gamma \cup \{\neg \varphi\}$ sia insoddisfacibile e sia $v$ un'assegnazione che soddisfa $\Gamma$. Allora $v$ non soddisfa $\neg \varphi$, quindi $\overline{v}(\neg \varphi) = 0$ e $\overline{v}(\varphi) = 1$. Quindi $\Gamma \models \varphi$.
:::

::: lean prop:plf-consequence-unsat
:::

Questa è la dimostrazione per assurdo di F1, Sezione 3.4, come fatto sulle formule: per dimostrare che $\varphi$ segue da $\Gamma$, aggiungi $\neg \varphi$ e dimostra che nessuna assegnazione le soddisfa tutte. In particolare $\varphi$ è una tautologia esattamente quando $\neg \varphi$ è insoddisfacibile. Quindi un programma che decide la soddisfacibilità decide anche la conseguenza e le tautologie. Il Capitolo 2 costruisce un programma di questo tipo.

::: proposition prop:plf-semantic-deduction (Deduzione semantica)
$\Gamma \cup \{\varphi\} \models \psi$ se e solo se $\Gamma \models (\varphi \to \psi)$.
:::

::: proof
Supponiamo $\Gamma \cup \{\varphi\} \models \psi$ e sia $v$ un'assegnazione che soddisfa $\Gamma$. Se $\overline{v}(\varphi) = 0$, allora $\overline{v}(\varphi \to \psi) = 1$. Se $\overline{v}(\varphi) = 1$, allora $v$ soddisfa $\Gamma \cup \{\varphi\}$, quindi $\overline{v}(\psi) = 1$ e di nuovo $\overline{v}(\varphi \to \psi) = 1$.

Viceversa, supponiamo $\Gamma \models (\varphi \to \psi)$ e sia $v$ un'assegnazione che soddisfa $\Gamma \cup \{\varphi\}$. Allora $\overline{v}(\varphi \to \psi) = 1$ e $\overline{v}(\varphi) = 1$, quindi $\overline{v}(\psi) = 1$ per l'@eq:plf-truth-functions.
:::

::: lean prop:plf-semantic-deduction
:::

La proposizione sposta un'ipotesi dentro e fuori dalla conclusione. Una dimostrazione in F1 di «se $\varphi$, allora $\psi$» supponeva $\varphi$ e dimostrava $\psi$; la proposizione dice che questo metodo è corretto per le formule. Il Capitolo 3 dimostra lo stesso fatto per le deduzioni, dove è il teorema di deduzione.

## Ragionamenti validi

F1 chiamava valido un ragionamento con premesse $A_1, \dots, A_n$ e conclusione $B$ quando $B$ è vera in ogni riga in cui sono vere tutte le premesse (@def:stmt-valid-argument). Nel linguaggio di questo capitolo, il ragionamento è valido esattamente quando
$$ A_1, \dots, A_n \models B . $$
Per la @prop:plf-semantic-deduction, applicata $n$ volte, ciò vale esattamente quando $\models A_1 \to (A_2 \to \dots (A_n \to B) \dots)$. Quindi il modus ponens è il fatto $p, \ p \to q \models q$, e la catena dell'@ex:plf-consequence è il fatto che «se $p$ allora $q$; se $q$ allora $r$; quindi se $p$ allora $r$» è un ragionamento valido. La conseguenza è più generale di un ragionamento valido in un senso: $\Gamma$ può essere infinito. Torneremo agli insiemi infiniti nel Capitolo 4.

::: check chk:plf-consequence
1. L'insieme $\{p \vee q, \ \neg p, \ \neg q\}$ è soddisfacibile? E $\{p \vee q, \ p \to r, \ q \to r, \ \neg r\}$?
2. Decidi se vale $p \vee q, \ \neg p \models q$, e se vale $p \to q \models q \to p$. Per quello che non vale, dai un'assegnazione che lo dimostri.
3. Usa la @prop:plf-consequence-unsat per dimostrare che $\models p \vee \neg p$.
:::
