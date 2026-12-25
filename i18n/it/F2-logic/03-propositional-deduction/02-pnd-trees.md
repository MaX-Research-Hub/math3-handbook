---
title: Le derivazioni come alberi
source: content/F2-logic/03-propositional-deduction/02-pnd-trees.md
source_hash: "63503cbb"
translator: agent
reviewed_by: ""
---

Questa sezione fissa la forma di una dimostrazione. Una dimostrazione è un albero di formule. Le sue foglie sono ipotesi, la radice in basso è la conclusione, e ogni nodo interno segue per una regola dai nodi che stanno subito sopra di esso. Alcune regole eliminano un'ipotesi dall'elenco delle cose da cui la dimostrazione dipende, e le etichette registrano quale ipotesi ciascuna di queste regole elimina.

## Regole

::: definition def:pnd-rule (Regola di inferenza)
Una **regola di inferenza** è uno schema
$$ \dfrac{\varphi_1 \quad \dots \quad \varphi_k}{\varphi} $$
in cui le formule $\varphi_1, \dots, \varphi_k$ sono le premesse e $\varphi$ è la conclusione. Le lettere in una regola stanno per formule qualsiasi, e ogni scelta delle formule dà un'istanza della regola. Una regola può scaricare un'ipotesi in una premessa: in tal caso si indica una formula $\psi$ per quella premessa, scritta come $[\psi]$ sopra la premessa con dei punti verticali in mezzo.
:::

Il sistema di questo capitolo è la **deduzione naturale**. Le sue regole sono le dieci regole della @fig:pnd-rule-chart, e la @sec:pnd-and-implies, la @sec:pnd-or-negation e la @sec:pnd-classical le spiegano un connettivo alla volta. Per ogni connettivo ci sono regole che lo introducono, nella colonna di sinistra, e regole che lo usano, nella colonna di destra. La regola ${\to}\mathrm{I}$, per esempio, si legge così: se hai derivato $\psi$ dall'ipotesi $\varphi$, puoi concludere $\varphi \to \psi$, e l'ipotesi $\varphi$ non è più necessaria.

::: figure fig:pnd-rule-chart {fig=f2-pnd-rule-chart width=0.95}
Le regole della deduzione naturale. Le regole ${\to}\mathrm{I}$, ${\vee}\mathrm{E}$ e RAA scaricano ipotesi, indicate tra parentesi quadre con un'etichetta. Ogni assegnazione che rende vere le premesse rende vera la conclusione, dove una premessa sotto un'ipotesi scaricata $[\alpha]$ conta come «$\alpha \to$ premessa». Il programma della figura verifica questo per tutte le otto assegnazioni a $\varphi$, $\psi$ e $\chi$.
:::

Le formule sono quelle della @def:plf-formula, con una convenzione. In questo capitolo $\neg \varphi$ sta per $\varphi \to \bot$, così la negazione non ha bisogno di regole proprie (@sec:pnd-or-negation).

## Derivazioni

Una derivazione deve registrare, per ogni ipotesi, se una regola al di sotto di essa l'ha scaricata. Scriviamo un'etichetta, un numero naturale, accanto a ogni ipotesi e accanto a ogni regola che scarica. Una regola con etichetta $n$ scarica le ipotesi con etichetta $n$ sopra di essa nella premessa che la regola indica. L'etichetta $0$ è per le ipotesi che restano aperte.

::: definition def:pnd-derivation (Derivazione)
Le **derivazioni** della deduzione naturale, con la conclusione e l'insieme delle ipotesi aperte di ciascuna, sono definite per induzione.

1. Per ogni formula $\varphi$ e ogni numero naturale $n$, l'albero con l'unico nodo $\varphi$ e l'etichetta $n$ è una derivazione. La sua conclusione è $\varphi$, e il suo insieme di ipotesi aperte è $\{(\varphi, n)\}$.
2. Sia $\dfrac{\varphi_1 \ \dots \ \varphi_k}{\varphi}$ un'istanza di una regola, e sia $D_i$ una derivazione con conclusione $\varphi_i$ e ipotesi aperte $A_i$, per $i = 1, \dots, k$. Se la regola scarica, scegli per essa un'etichetta $n \geq 1$, due etichette per ${\vee}\mathrm{E}$. Supponiamo che per ogni premessa $i$ in cui la regola scarica $\psi$ con etichetta $n$, ogni coppia $(\chi, n)$ in $A_i$ abbia $\chi = \psi$. Allora l'albero con radice $\varphi$, la regola e la sua etichetta sotto una barra, e i sottoalberi $D_1, \dots, D_k$ sopra la barra, è una derivazione. La sua conclusione è $\varphi$. Le sue ipotesi aperte sono le coppie di $A_1 \cup \dots \cup A_k$, escluse le coppie $(\psi, n)$ di ogni premessa $i$ in cui la regola scarica $\psi$ con etichetta $n$.
:::

::: definition def:pnd-open-assumption (Ipotesi aperte e scaricate)
Le foglie di una derivazione sono le sue ipotesi. Un'ipotesi è **scaricata** se una regola al di sotto di essa elimina la sua coppia nel passo 2 della @def:pnd-derivation, e aperta altrimenti. Scriviamo un'ipotesi scaricata $\varphi$ con etichetta $n$ come $[\varphi]^n$, e un'ipotesi aperta come $\varphi$.
:::

La condizione nel passo 2 esclude un difetto: una regola con etichetta $n$ non può incontrare un'ipotesi aperta con etichetta $n$ e una formula diversa. La condizione consente due cose che possono sembrare strane. Una regola può scaricare più ipotesi insieme, se portano la stessa formula e la stessa etichetta. E una regola può non scaricare nulla, se nessuna ipotesi con la sua etichetta è aperta in quella premessa. Entrambi i casi si verificano nella @fig:pnd-discharge.

::: figure fig:pnd-discharge {fig=f2-pnd-discharge width=0.95}
A sinistra: l'ipotesi $p$ ha etichetta 1, e la regola ${\to}\mathrm{I}^1$ la scarica. L'ipotesi $q$ non ha nessuna regola con la sua etichetta sotto di essa, quindi resta aperta, e l'albero deriva $p \to (p \wedge q)$ da $q$. A destra: la regola ${\to}\mathrm{I}^2$ non scarica nulla, poiché nessuna ipotesi porta l'etichetta 2, e ${\to}\mathrm{I}^1$ scarica $p$. L'albero non ha ipotesi aperte.
:::

## Derivabilità

::: definition def:pnd-derivable (Derivabile)
Sia $\Gamma$ un insieme di formule e $\varphi$ una formula. Allora $\varphi$ è **derivabile** da $\Gamma$, si scrive $\Gamma \vdash \varphi$, se esiste una derivazione con conclusione $\varphi$ le cui ipotesi aperte hanno tutte le loro formule in $\Gamma$. Scriviamo $\vdash \varphi$ quando $\Gamma$ è vuoto, e $\varphi_1, \dots, \varphi_m \vdash \varphi$ per $\{\varphi_1, \dots, \varphi_m\} \vdash \varphi$.
:::

::: lean def:pnd-derivable
:::

L'insieme $\Gamma$ può essere infinito e la derivazione non deve per forza usarlo tutto. Il simbolo $\vdash$ si legge «deriva» o «dimostra». È l'equivalente di $\models$ della @def:plf-consequence: $\Gamma \models \varphi$ riguarda le assegnazioni di verità, mentre $\Gamma \vdash \varphi$ riguarda gli alberi. Il Capitolo 4 dimostra che le due relazioni coincidono.

::: example ex:pnd-discharge (Lettura dei due alberi)
Nell'albero di sinistra della @fig:pnd-discharge, le ipotesi aperte sono $\{(q, 0)\}$, quindi $q \vdash p \to (p \wedge q)$. La derivazione nel passo 2 per ${\wedge}\mathrm{I}$ ha ipotesi aperte $\{(p, 1), (q, 0)\}$, e la regola ${\to}\mathrm{I}$ con etichetta 1 scarica $p$ nella sua premessa. La coppia $(p, 1)$ ha formula $p$, come richiede la condizione. Nell'albero di destra, $\vdash p \to (q \to p)$. La regola ${\to}\mathrm{I}^2$ non scarica nulla, e la coppia $(p, 1)$ raggiunge la regola inferiore ${\to}\mathrm{I}^1$, che scarica $p$. Se la foglia avesse avuto etichetta 2, la regola ${\to}\mathrm{I}^2$, che scarica $q$, avrebbe incontrato la coppia $(p, 2)$ con $p \ne q$, e l'albero non sarebbe stato una derivazione.
:::

L'albero della @fig:pnd-opening ha ipotesi aperte $\emptyset$, quindi $\vdash (p \to q) \to (\neg q \to \neg p)$. Se eliminiamo il suo ultimo passo, l'albero che resta ha l'ipotesi aperta $(p \to q, 3)$, quindi $p \to q \vdash \neg q \to \neg p$. Lo stesso albero mostra un enunciato valido per ogni formula: puoi sostituire $p$ e $q$ con formule qualsiasi $\varphi$ e $\psi$, poiché ogni passo resta un'istanza della sua regola. Quindi $\vdash (\varphi \to \psi) \to (\neg \psi \to \neg \varphi)$ per tutte le formule $\varphi$ e $\psi$.

::: check chk:pnd-trees
1. L'albero con un solo nodo $p$ con etichetta 0 è una derivazione? Che cosa mostra?
2. L'albero $\dfrac{p \quad q}{p \wedge q}\ {\wedge}\mathrm{I}$ ha etichetta 0 su entrambe le foglie. Quali enunciati $\Gamma \vdash p \wedge q$ mostra?
3. Nell'albero di sinistra della @fig:pnd-discharge, dai alla foglia $q$ l'etichetta 1. Il risultato è una derivazione?
:::
