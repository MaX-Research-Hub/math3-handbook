---
title: Ragionamento classico
source: content/F2-logic/03-propositional-deduction/05-pnd-classical.md
source_hash: "1c4ec5e1"
translator: agent
reviewed_by: ""
---

Le regole della @sec:pnd-and-implies e della @sec:pnd-or-negation non derivano ogni tautologia. Danno $\neg \neg (p \vee \neg p)$, come vedremo, ma non $p \vee \neg p$. La regola mancante è il [[proof-by-contradiction|ragionamento per assurdo]] di F1: per dimostrare $A$, si suppone «non $A$» e si deriva una contraddizione.

## La regola RAA

La regola di riduzione all'assurdo (**reductio ad absurdum**), in breve RAA, deriva $\varphi$ da una derivazione di $\bot$ dall'ipotesi $\neg \varphi$, e scarica quell'ipotesi:
$$ \dfrac{\begin{matrix} [\neg \varphi]^{n} \\ \vdots \\ \bot \end{matrix}}{\varphi}\ \mathrm{RAA}^{n} $$
Confrontala con ${\to}\mathrm{I}$ applicata alla stessa premessa: quella regola dà $\neg \varphi \to \bot$, che è $\neg \neg \varphi$. RAA fa un passo ulteriore, da $\neg \neg \varphi$ a $\varphi$. La regola ${\bot}\mathrm{E}$ è il caso di RAA che non scarica nulla. La @fig:pnd-rule-chart colloca RAA nella riga di $\bot$, ma non è una regola di introduzione per nessun connettivo.

::: proposition prop:pnd-excluded-middle (Terzo escluso)
Per ogni formula $\varphi$, $\vdash \varphi \vee \neg \varphi$.
:::

::: proof
Supponiamo $[\neg (\varphi \vee \neg \varphi)]^1$. Da $[\varphi]^2$ ottieni $\varphi \vee \neg \varphi$ per ${\vee}\mathrm{I}$ e con l'ipotesi 1 ottieni $\bot$ per ${\to}\mathrm{E}$. Quindi ottieni $\neg \varphi$ per ${\to}\mathrm{I}^2$ e poi $\varphi \vee \neg \varphi$ per ${\vee}\mathrm{I}$. Di nuovo con l'ipotesi 1 ottieni $\bot$ e $\mathrm{RAA}^1$ dà $\varphi \vee \neg \varphi$. L'albero a sinistra della @fig:pnd-raa è questa derivazione per $\varphi = p$.
:::

::: lean prop:pnd-excluded-middle
:::

::: figure fig:pnd-raa {fig=f2-pnd-raa width=0.95}
Due alberi con la stessa parte superiore, che deriva $\bot$ dall'ipotesi $\neg (p \vee \neg p)$. A sinistra: RAA chiude l'albero con $p \vee \neg p$. A destra: ${\to}\mathrm{I}$ lo chiude con $\neg \neg (p \vee \neg p)$. L'albero di destra non usa RAA.
:::

::: proposition prop:pnd-double-negation (Doppia negazione)
Per ogni formula $\varphi$, $\vdash \neg \neg \varphi \to \varphi$.
:::

::: proof
$$ \dfrac{\dfrac{\dfrac{[\neg \neg \varphi]^1 \quad [\neg \varphi]^2}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^2}{\neg \neg \varphi \to \varphi}\ {\to}\mathrm{I}^1 $$
:::

::: lean prop:pnd-double-negation
:::

::: proposition prop:pnd-peirce (Legge di Peirce)
Per tutte le formule $\varphi$ e $\psi$, $\vdash ((\varphi \to \psi) \to \varphi) \to \varphi$.
:::

::: proof
Supponiamo $[(\varphi \to \psi) \to \varphi]^1$ e $[\neg \varphi]^2$. Da $[\varphi]^3$ e $[\neg \varphi]^2$ ottieni $\bot$, poi $\psi$ per ${\bot}\mathrm{E}$, poi $\varphi \to \psi$ per ${\to}\mathrm{I}^3$. Con l'ipotesi 1, ${\to}\mathrm{E}$ dà $\varphi$, e con l'ipotesi 2 dà $\bot$. Allora $\mathrm{RAA}^2$ dà $\varphi$, e ${\to}\mathrm{I}^1$ dà la formula:
$$ \dfrac{\dfrac{\dfrac{[\neg \varphi]^2 \quad \dfrac{[(\varphi \to \psi) \to \varphi]^1 \quad \dfrac{\dfrac{\dfrac{[\neg \varphi]^2 \quad [\varphi]^3}{\bot}\ {\to}\mathrm{E}}{\psi}\ {\bot}\mathrm{E}}{\varphi \to \psi}\ {\to}\mathrm{I}^3}{\varphi}\ {\to}\mathrm{E}}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^2}{((\varphi \to \psi) \to \varphi) \to \varphi}\ {\to}\mathrm{I}^1 $$
:::

::: lean prop:pnd-peirce
:::

La legge di Peirce ha solo il connettivo $\to$, eppure la derivazione richiede $\bot$ e RAA. Il Capitolo 4 mostra che ogni derivazione di essa usa RAA.

## Logica intuizionistica

::: definition def:pnd-intuitionistic (Derivazione intuizionistica)
Una derivazione che non usa la regola RAA è intuizionistica. Scriviamo $\Gamma \vdash_{\mathrm{i}} \varphi$ se esiste una derivazione intuizionistica di $\varphi$ le cui ipotesi aperte hanno le loro formule in $\Gamma$. Il sistema delle nove regole diverse da RAA è la **logica intuizionistica**, e il sistema con RAA è la logica classica.
:::

::: lean def:pnd-intuitionistic
:::

Ogni derivazione intuizionistica è una derivazione, quindi $\Gamma \vdash_{\mathrm{i}} \varphi$ implica $\Gamma \vdash \varphi$. Le derivazioni della @sec:pnd-and-implies e della @sec:pnd-or-negation sono intuizionistiche, come pure l'albero di destra della @fig:pnd-raa: $\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$. Il viceversa non vale: $\nvdash_{\mathrm{i}} p \vee \neg p$, e $\nvdash_{\mathrm{i}} \neg \neg p \to p$. Questi sono fatti su tutte le derivazioni intuizionistiche, e il Capitolo 4 li dimostra con una tavola di tre valori di verità al posto di due.

Perché qualcuno rinuncerebbe a RAA? Leggi una derivazione come una costruzione. Una derivazione intuizionistica di $\varphi \vee \psi$ senza ipotesi aperte si può trasformare in una derivazione di $\varphi$ oppure di $\psi$, e mostra quale delle due. Una derivazione di $\exists x\, P(x)$ nella logica del Capitolo 6 dà nello stesso modo un $x$ tale che $P(x)$. RAA rompe questa proprietà. La derivazione di $p \vee \neg p$ nella @fig:pnd-raa non dice quale lato vale; mostra solo che $\neg (p \vee \neg p)$ porta a $\bot$. In matematica, una dimostrazione per assurdo che qualche oggetto esiste può non dare alcun modo per trovarlo.

La differenza conta in Lean (F4). La logica di Lean, senza l'assioma `Classical.choice`, è intuizionistica. Il teorema `Classical.em : p ∨ ¬p` usa quell'assioma, e Lean contrassegna ogni teorema che ne dipende. La @sec:pnd-lean presenta le regole di questo capitolo come termini Lean. Il teorema di Lean `Classical.not_not` dice che $\neg \neg p$ e $p$ sono equivalenti, che corrisponde alla @prop:pnd-double-negation. Ma le due cose sono enunciati diversi: i teoremi di Lean riguardano le proposizioni di Lean, mentre gli enunciati di questo capitolo riguardano le derivazioni delle formule.

::: check chk:pnd-classical
1. Deriva $\vdash \neg \neg \neg \varphi \to \neg \varphi$ senza RAA.
2. Deriva $\neg \varphi \to \psi \vdash \neg \psi \to \varphi$. Quale passo richiede RAA?
3. Una derivazione usa ${\bot}\mathrm{E}$ ma non RAA. È intuizionistica?
:::
