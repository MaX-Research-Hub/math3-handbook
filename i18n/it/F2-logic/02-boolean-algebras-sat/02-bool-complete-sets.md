---
title: Insiemi completi di connettivi
source: content/F2-logic/02-boolean-algebras-sat/02-bool-complete-sets.md
source_hash: "82213b8f"
translator: agent
reviewed_by: ""
---

Il teorema della forma normale ha una seconda lettura. Parte da una tavola, non da una formula, e costruisce una formula con solo $\neg$, $\wedge$ e $\vee$. Quindi questi tre connettivi possono esprimere ogni tavola. Questa sezione rende precisa questa affermazione e si chiede quali altri insiemi di connettivi possano fare lo stesso.

## Funzioni booleane

::: definition def:bool-function (Funzione booleana)
Una **funzione booleana** di $n$ argomenti è una funzione $f \colon \{0, 1\}^n \to \{0, 1\}$.
:::

::: lean def:bool-function
:::

Il Capitolo 1 le chiamava funzioni di verità e le ha contate: ce ne sono $2^{2^n}$ (@prop:plf-truth-function-count). Una formula $\varphi$ con $\operatorname{var}(\varphi) \subseteq \{p_1, \dots, p_n\}$ ha la funzione booleana $f_\varphi$, dove $f_\varphi(a_1, \dots, a_n) = \overline{v}(\varphi)$ per l'assegnazione con $v(p_i) = a_i$. Due formule di questo tipo sono equivalenti esattamente quando hanno la stessa funzione.

Un connettivo a $k$ posti è dato da una funzione booleana di $k$ argomenti, la sua tavola. I cinque connettivi del Capitolo 1 sono di questo tipo, e $\bot$ è un connettivo a 0 posti. Un nuovo esempio è NAND, scritto $p \uparrow q$, con valore 0 solo quando entrambe le parti hanno valore 1. In F1 era $\neg(p \wedge q)$; qui è un connettivo a sé stante.

::: definition def:bool-complete-set (Insieme funzionalmente completo)
Un insieme $S$ di connettivi è **funzionalmente completo** se per ogni $n \geq 1$, ogni funzione booleana di $n$ argomenti è la funzione di una formula che usa solo i connettivi di $S$ e le variabili $p_1, \dots, p_n$.
:::

::: lean def:bool-complete-set
:::

::: theorem thm:bool-functional-completeness (Completezza funzionale)
L'insieme $\{\neg, \wedge, \vee\}$ è funzionalmente completo.
:::

::: proof
Sia $f$ una funzione booleana di $n \geq 1$ argomenti. Se $f$ assume il valore 1 da qualche parte, la formula $\delta$ della dimostrazione del @thm:bool-normal-form, costruita dalle righe $a$ con $f(a) = 1$, ha la funzione $f$, e usiamo solo $\neg$, $\wedge$ e $\vee$. Se $f$ è costante 0, la formula $p_1 \wedge \neg p_1$ ha la funzione $f$.
:::

::: lean thm:bool-functional-completeness
:::

## Altri insiemi completi

Un insieme $S$ è completo non appena $\neg$, $\wedge$ e $\vee$ si possono esprimere con $S$, poiché si possono poi sostituire nella formula del @thm:bool-functional-completeness. In F1 l'hai fatto per diversi insiemi (@exr:stmt-complete-sets, @exr:stmt-nand). Con le leggi della logica:

- $\{\neg, \wedge\}$ è completo, poiché $\psi \vee \chi \equiv \neg(\neg \psi \wedge \neg \chi)$, e nello stesso modo $\{\neg, \vee\}$ è completo;
- $\{\to, \bot\}$ è completo, poiché $\neg \psi \equiv \psi \to \bot$ e $\psi \vee \chi \equiv \neg \psi \to \chi$, e allora si dispone di $\{\neg, \vee\}$;
- $\{\uparrow\}$ è completo, poiché $\neg \psi \equiv \psi \uparrow \psi$ e $\psi \wedge \chi \equiv (\psi \uparrow \chi) \uparrow (\psi \uparrow \chi)$.

L'ultimo fatto è importante per l'hardware. Un chip costruito con un solo tipo di porta, la porta NAND, può calcolare ogni funzione booleana, come mostra la @fig:bool-nand-gates per $\neg$, $\wedge$ e $\vee$.

::: figure fig:bool-nand-gates {fig=f2-bool-nand-gates width=0.95}
Tre circuiti fatti di porte NAND. A sinistra: una porta con entrambi gli ingressi uguali a $p$ calcola $\neg p$. Al centro: un NAND di $p$ e $q$ seguito da una porta che lo nega calcola $p \wedge q$. A destra: due porte negano $p$ e $q$, e una terza porta calcola $\neg p \uparrow \neg q$, che è $p \vee q$.
:::

## Insiemi che non sono completi

Per dimostrare che un insieme non è completo, trova una proprietà che ogni formula costruita con l'insieme ha e che qualche funzione booleana non ha. Poi dimostra per induzione sulle formule che ogni formula ha la proprietà.

::: proposition prop:bool-monotone-incomplete (Un insieme che non è completo)
Sia $\varphi$ una formula costruita con variabili usando solo $\wedge$, $\vee$ e $\to$. Allora $\overline{v}(\varphi) = 1$ per l'assegnazione $v$ che assegna 1 a ogni variabile. Quindi $\{\wedge, \vee, \to\}$ non è funzionalmente completo.
:::

::: proof
Per induzione su $\varphi$. Una variabile $p$ ha valore $v(p) = 1$. Se $\varphi = \psi \circ \chi$ con $\circ \in \{\wedge, \vee, \to\}$, l'ipotesi induttiva dà valore 1 a $\psi$ e $\chi$, e $1 \wedge 1$, $1 \vee 1$ e $1 \to 1$ valgono tutti 1. Quindi nessuna formula costruita con l'insieme ha la funzione $f(a) = 1 - a$ di $\neg p$.
:::

::: lean prop:bool-monotone-incomplete
:::

Per l'insieme $\{\wedge, \vee\}$ vale una seconda proprietà. Si ordina $\{0, 1\}^n$ coordinata per coordinata, quindi $a \leq b$ quando $a_i \leq b_i$ per ogni $i$. Una funzione booleana $f$ è *monotona* quando $a \leq b$ implica $f(a) \leq f(b)$. Le funzioni di $\wedge$ e $\vee$ sono monotone, e per induzione ogni formula in $\wedge$ e $\vee$ ha una funzione monotona. Infatti ogni funzione monotona diversa dalle due costanti è la funzione di una formula di questo tipo: nella dimostrazione del @thm:bool-functional-completeness, cancella i letterali negativi dalle congiunzioni (@exr:bool-complete-sets).

Ogni insieme che non è completo non lo è per un motivo di questo tipo. Il criterio di Post afferma che un insieme $S$ è completo esattamente quando non è contenuto in nessuna di cinque classi. Sono le funzioni con $f(0, \dots, 0) = 0$, le funzioni con $f(1, \dots, 1) = 1$, le funzioni monotone, le funzioni con $f(1 - a_1, \dots, 1 - a_n) = 1 - f(a_1, \dots, a_n)$, e le funzioni della forma $c_0 + c_1 a_1 + \dots + c_n a_n$ modulo 2. Non ne diamo la dimostrazione. La @prop:bool-monotone-incomplete riguarda la seconda classe, e l'@exr:bool-iff-incomplete usa l'ultima classe.

::: check chk:bool-complete-sets
1. Esprimi $p \to q$ usando solo $\uparrow$.
2. L'insieme $\{\vee, \bot\}$ è funzionalmente completo? Usa l'assegnazione che assegna 0 a ogni variabile.
3. La funzione di $p \to q$ è monotona?
:::
