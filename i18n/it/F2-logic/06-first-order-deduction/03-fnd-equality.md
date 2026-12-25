---
title: Uguaglianza
source: content/F2-logic/06-first-order-deduction/03-fnd-equality.md
source_hash: "d6c7f5d0"
translator: agent
reviewed_by: ""
---

Il simbolo $=$ appartiene a ogni linguaggio del primo ordine, e ogni struttura lo legge come identità (@def:fol-satisfaction). Perciò le sue regole appartengono alla logica, come le regole dei connettivi. Due regole bastano: ogni termine è uguale a sé stesso, e gli uguali possono sostituire gli uguali.

::: definition def:fnd-equality-rules (Regole per l'uguaglianza)
Siano $t$ e $u$ termini, $x$ una variabile e $\varphi$ una formula in cui $t$ e $u$ sono sostituibili per $x$.

1. La regola ${=}\mathrm{I}$ non ha premesse e ha conclusione $t = t$.
2. La regola ${=}\mathrm{E}$ deriva $\varphi[u/x]$ da $t = u$ e $\varphi[t/x]$.

$$ \dfrac{\phantom{t}}{t = t}\ {=}\mathrm{I} \qquad \dfrac{t = u \quad \varphi[t/x]}{\varphi[u/x]}\ {=}\mathrm{E} $$
Queste due regole sono le **regole per l'uguaglianza**.
:::

::: lean def:fnd-equality-rules
:::

In ${=}\mathrm{E}$ la formula $\varphi$ segna con $x$ i punti in cui $u$ sostituisce $t$. Altre occorrenze di $t$ possono restare. La @fig:fnd-equality mostra un passo: da $y = z$ e $f(y) \cdot y = e$, con $\varphi$ la formula $f(x) \cdot y = e$, la regola dà $f(z) \cdot y = e$. Solo la foglia $y$ sotto $f$ cambia.

::: figure fig:fnd-equality {fig=f2-fnd-equality width=0.95}
La regola ${=}\mathrm{E}$ come cambiamento di una foglia di un albero del termine. La formula $\varphi$, qui $f(x) \cdot y = e$, ha $x$ nella foglia da cambiare. Le sue due istanze sono $\varphi[y/x]$, la premessa, e $\varphi[z/x]$, la conclusione. La seconda foglia $y$ non è segnata in $\varphi$, quindi resta.
:::

La condizione su $\varphi$ esclude la cattura, come in ${\forall}\mathrm{E}$. Da $x = y$ e $\forall y \, P(x)$, la formula $\varphi = \forall y \, P(z)$ con il segnaposto $z$ darebbe $\forall y \, P(y)$. Il termine $y$ non è sostituibile per $z$ in $\varphi$, quindi il passo non è permesso. Questo è corretto: nella struttura con $\{0, 1\}$ e $P = \{0\}$, con $x = y = 0$, entrambe le premesse sono vere e $\forall y \, P(y)$ è falsa.

::: proposition prop:fnd-equality-derived (Simmetria, transitività e congruenza)
Per tutti i termini $t$, $u$, $v$, $t_1, \dots, t_n$ e $u_1, \dots, u_n$, ogni simbolo di funzione $f$ e ogni simbolo di relazione $R$ di arità $n$:

1. $t = u \vdash u = t$;
2. $t = u, u = v \vdash t = v$;
3. $t_1 = u_1, \dots, t_n = u_n \vdash f(t_1, \dots, t_n) = f(u_1, \dots, u_n)$;
4. $t_1 = u_1, \dots, t_n = u_n, R(t_1, \dots, t_n) \vdash R(u_1, \dots, u_n)$.
:::

::: proof
Sia $x$ una variabile che non compare nei termini. Per il punto 1, sia $\varphi$ la formula $x = t$. Allora $\varphi[t/x]$ è $t = t$, che ${=}\mathrm{I}$ dà, e $\varphi[u/x]$ è $u = t$:
$$ \dfrac{t = u \qquad \dfrac{\phantom{t}}{t = t}\ {=}\mathrm{I}}{u = t}\ {=}\mathrm{E} $$
Per il punto 2, sia $\varphi$ la formula $t = x$. Da $u = v$ e $\varphi[u/x]$, che è $t = u$, la regola dà $\varphi[v/x]$, che è $t = v$. Per il punto 3, si parte da $f(t_1, \dots, t_n) = f(t_1, \dots, t_n)$ per ${=}\mathrm{I}$ e si sostituisce un argomento a destra a ogni passo. Il passo $i$ usa $t_i = u_i$ e la formula $f(t_1, \dots, t_n) = f(u_1, \dots, u_{i-1}, x, t_{i+1}, \dots, t_n)$. Dopo $n$ passi il secondo membro è $f(u_1, \dots, u_n)$. Il punto 4 è analogo, con $R(u_1, \dots, u_{i-1}, x, t_{i+1}, \dots, t_n)$ e la premessa $R(t_1, \dots, t_n)$. Nessuna formula qui contiene un quantificatore, quindi ogni termine è sostituibile.
:::

::: lean prop:fnd-equality-derived
:::

Perciò $=$ è una relazione di equivalenza che i simboli di funzione e di relazione rispettano, e questo è tutto ciò che le regole possono dire a suo riguardo. Il Capitolo 7 usa questo fatto: costruisce strutture in cui $=$ è prima letta come una relazione di equivalenza di questo tipo e poi trasformata in identità.

## Derivazioni del primo ordine

Ora possiamo raccogliere le regole.

::: definition def:fnd-derivable (Derivazione del primo ordine)
Sia $\mathcal{L}$ un linguaggio del primo ordine. Una **derivazione del primo ordine** è una derivazione della @def:pnd-derivation le cui formule sono formule di $\mathcal{L}$ e i cui passi sono istanze delle regole della @fig:pnd-rule-chart, della @def:fnd-forall-rules, della @def:fnd-exists-rules o della @def:fnd-equality-rules, con le loro condizioni. Le sue ipotesi aperte sono quelle della @def:pnd-open-assumption. Per un insieme $\Gamma$ di formule e una formula $\varphi$ di $\mathcal{L}$, $\Gamma \vdash \varphi$ significa che esiste una derivazione del primo ordine con conclusione $\varphi$ e tutte le sue ipotesi aperte in $\Gamma$.
:::

::: lean def:fnd-derivable
:::

La @fig:fnd-quantifier-rules mostra le sei nuove regole. L'induzione sulle derivazioni (@lem:pnd-induction-derivations) funziona per le derivazioni del primo ordine, con un caso in più per ogni nuova regola. L'indebolimento (@prop:pnd-weakening) vale con la stessa dimostrazione, poiché una derivazione da $\Gamma$ è una derivazione da ogni insieme più grande. La dimostrazione della @prop:pnd-move-assumption usa solo ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$, che non hanno condizioni, quindi $\Gamma \cup \{\varphi\} \vdash \psi$ se e solo se $\Gamma \vdash \varphi \to \psi$. Il taglio segue: da $\Gamma \vdash \varphi$ e $\Delta \cup \{\varphi\} \vdash \psi$ si ottiene $\Delta \vdash \varphi \to \psi$, e ${\to}\mathrm{E}$ dà $\Gamma \cup \Delta \vdash \psi$. Innestare la derivazione di $\varphi$ sulle foglie $\varphi$ funzionerebbe lo stesso, ma potrebbe violare una condizione sotto quelle foglie, e questa via evita il problema. Le regole derivate del Capitolo 3, come il terzo escluso (@prop:pnd-excluded-middle), valgono per tutte le formule del primo ordine.

::: figure fig:fnd-quantifier-rules {fig=f2-fnd-quantifier-rules width=0.95}
Le regole per $\forall$, $\exists$ e $=$, nella disposizione della @fig:pnd-rule-chart, con la condizione di ogni regola sotto di essa. Le due condizioni sulla variabile propria sono in colore.
:::

::: check chk:fnd-equality
1. Deriva $x = y \vdash f(f(x)) = f(f(y))$ e $t = u, u = v \vdash v = t$.
2. Quali formule $\varphi$ danno il passo da $x = y$ e $R(x, x)$ a $R(x, y)$, e quali danno $R(y, y)$?
3. Deriva $\vdash \forall x \, \exists y \, (x = y)$.
:::
