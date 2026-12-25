---
title: Disgiunzione, falso e negazione
source: content/F2-logic/03-propositional-deduction/04-pnd-or-negation.md
source_hash: "2692bbf8"
translator: agent
reviewed_by: ""
---

## Disgiunzione

Per dimostrare «$A$ oppure $B$», basta dimostrare una delle due. Per usare «$A$ oppure $B$» per un obiettivo $C$, dimostriamo $C$ due volte: una volta sotto l'ipotesi $A$ e una volta sotto l'ipotesi $B$. Questa è la [[proof-by-cases|dimostrazione per casi]] di F1. La regola ${\vee}\mathrm{E}$ ha tre premesse: la disgiunzione, una derivazione di $\chi$ dal primo caso e una derivazione di $\chi$ dal secondo. La regola scarica i due casi con due etichette.
$$ \dfrac{\varphi}{\varphi \vee \psi}\ {\vee}\mathrm{I} \qquad \dfrac{\psi}{\varphi \vee \psi}\ {\vee}\mathrm{I} \qquad \dfrac{\varphi \vee \psi \quad \begin{matrix} [\varphi]^{m} \\ \vdots \\ \chi \end{matrix} \quad \begin{matrix} [\psi]^{n} \\ \vdots \\ \chi \end{matrix}}{\chi}\ {\vee}\mathrm{E}^{m, n} $$
L'etichetta $m$ scarica $\varphi$ solo nella seconda premessa, e $n$ scarica $\psi$ solo nella terza premessa. Un'ipotesi $\varphi$ nella prima premessa non viene scaricata da questo passo.

::: example ex:pnd-or-cases (Una dimostrazione per casi)
La @fig:pnd-or-elim deriva $p$ da $(p \wedge q) \vee (p \wedge r)$. In ogni caso, ${\wedge}\mathrm{E}$ dà $p$, e ${\vee}\mathrm{E}^{1, 2}$ unisce i due casi. Le ipotesi aperte sono $\{((p \wedge q) \vee (p \wedge r), 0)\}$.
:::

::: figure fig:pnd-or-elim {fig=f2-pnd-or-elim width=0.7}
Una dimostrazione per casi. La disgiunzione sta a sinistra. Ogni caso ha il proprio ramo, con la propria ipotesi etichettata, e termina con la stessa formula $p$. La regola ${\vee}\mathrm{E}^{1, 2}$ scarica $[p \wedge q]^1$ nel primo ramo e $[p \wedge r]^2$ nel secondo.
:::

::: example ex:pnd-or-commute (La disgiunzione è commutativa)
$$ \dfrac{p \vee q \quad \dfrac{[p]^1}{q \vee p}\ {\vee}\mathrm{I} \quad \dfrac{[q]^2}{q \vee p}\ {\vee}\mathrm{I}}{q \vee p}\ {\vee}\mathrm{E}^{1, 2} $$
Quindi $p \vee q \vdash q \vee p$. Il secondo ${\vee}\mathrm{I}$ usa la forma sinistra della regola e il primo usa la forma destra.
:::

## Il falso

La formula $\bot$ è falsa per ogni assegnazione, e nessuna regola la introduce. Raggiungiamo $\bot$ tramite regole di eliminazione, più spesso tramite ${\to}\mathrm{E}$ da $\varphi$ e $\varphi \to \bot$. Per usare $\bot$, possiamo concludere qualsiasi formula:
$$ \dfrac{\bot}{\varphi}\ {\bot}\mathrm{E} $$
Questa regola si chiama *ex falso*: da una contraddizione segue qualsiasi cosa. È corretta, poiché nessuna assegnazione rende vera la premessa.

## Negazione e bicondizionale

Leggiamo $\neg \varphi$ come $\varphi \to \bot$. Allora la negazione non ha bisogno di nuove regole. Per dimostrare $\neg \varphi$, supponi $\varphi$ e deriva $\bot$: questo è ${\to}\mathrm{I}$, e alcuni libri lo chiamano ${\neg}\mathrm{I}$. Da $\neg \varphi$ e $\varphi$ otteniamo $\bot$ tramite ${\to}\mathrm{E}$, chiamata anche ${\neg}\mathrm{E}$. La lettura è coerente con le tavole di verità, poiché $\varphi \to \bot$ e $\neg \varphi$ hanno lo stesso valore per ogni assegnazione. Allo stesso modo, $\varphi \leftrightarrow \psi$ sta per $(\varphi \to \psi) \wedge (\psi \to \varphi)$, quindi le sue regole sono quelle di $\wedge$ e $\to$.

::: example ex:pnd-negation (Tre derivazioni con la negazione)
1. $\vdash \varphi \to \neg \neg \varphi$. Supponi $[\varphi]^1$ e $[\neg \varphi]^2$; ${\to}\mathrm{E}$ dà $\bot$; ${\to}\mathrm{I}^2$ dà $\neg \neg \varphi$, e ${\to}\mathrm{I}^1$ dà la formula.
2. $\neg \varphi \vdash \varphi \to \psi$. Da $[\varphi]^1$ e $\neg \varphi$ ottieni $\bot$ tramite ${\to}\mathrm{E}$, poi $\psi$ tramite ${\bot}\mathrm{E}$, poi $\varphi \to \psi$ tramite ${\to}\mathrm{I}^1$.
3. $\vdash \neg (\varphi \wedge \neg \varphi)$. Da $[\varphi \wedge \neg \varphi]^1$ ottieni $\varphi$ e $\neg \varphi$ tramite ${\wedge}\mathrm{E}$, poi $\bot$ tramite ${\to}\mathrm{E}$, poi la formula tramite ${\to}\mathrm{I}^1$.
:::

La derivazione della @fig:pnd-opening è una derivazione con la negazione di questo tipo: da $p \to q$ e $\neg q$ deriva $\neg p$, tramite l'ipotesi $p$ e due passi di ${\to}\mathrm{E}$. Questo è il contronominale di F1 (@prop:contrapositive) in un verso.

::: example ex:pnd-de-morgan-or (Una legge di De Morgan)
$\neg (\varphi \vee \psi) \vdash \neg \varphi \wedge \neg \psi$. Per $\neg \varphi$: da $[\varphi]^1$ ottieni $\varphi \vee \psi$ per ${\vee}\mathrm{I}$, poi $\bot$ con $\neg (\varphi \vee \psi)$ per ${\to}\mathrm{E}$, poi $\neg \varphi$ per ${\to}\mathrm{I}^1$. Allo stesso modo otteniamo $\neg \psi$, e ${\wedge}\mathrm{I}$ le unisce:
$$ \dfrac{\dfrac{\dfrac{\neg (\varphi \vee \psi) \quad \dfrac{[\varphi]^1}{\varphi \vee \psi}\ {\vee}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1 \qquad \dfrac{\dfrac{\neg (\varphi \vee \psi) \quad \dfrac{[\psi]^2}{\varphi \vee \psi}\ {\vee}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \psi}\ {\to}\mathrm{I}^2}{\neg \varphi \wedge \neg \psi}\ {\wedge}\mathrm{I} $$
Le altre tre leggi di De Morgan sono nella @prop:pnd-de-morgan. Una di esse richiede la regola della @sec:pnd-classical.
:::

::: check chk:pnd-or-negation
1. Deriva $p \vdash \neg \neg (p \vee q)$.
2. Deriva $\varphi \vee \psi, \neg \varphi \vdash \psi$. Quale regola gestisce il caso $\varphi$?
3. In ${\vee}\mathrm{E}^{1, 1}$, entrambi i casi usano l'etichetta 1. È consentito dalla @def:pnd-derivation?
:::
