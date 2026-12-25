---
title: Insiemi coerenti
source: content/F2-logic/04-propositional-completeness/02-psc-consistent.md
source_hash: "1bb23db3"
translator: agent
reviewed_by: ""
---

La completezza afferma: se $\Gamma \models \varphi$, allora $\Gamma \vdash \varphi$. Dimostriamo il contronominale. Se $\Gamma \nvdash \varphi$, dobbiamo trovare un'assegnazione che soddisfa $\Gamma$ e non $\varphi$, cioè un'assegnazione che soddisfa $\Gamma \cup \{\neg \varphi\}$. Questa sezione trasforma l'ipotesi $\Gamma \nvdash \varphi$ in una proprietà dell'insieme $\Gamma \cup \{\neg \varphi\}$, la proprietà di essere coerente.

## Coerenza

::: definition def:psc-consistent (Insieme coerente)
Un **insieme coerente** di formule è un insieme $\Gamma$ tale che $\Gamma \nvdash \bot$. Un insieme $\Gamma$ con $\Gamma \vdash \bot$ è incoerente.
:::

::: lean def:psc-consistent
:::

La coerenza è una proprietà delle derivazioni, e la soddisfacibilità (@def:plf-satisfiable) è una proprietà delle assegnazioni. L'insieme $\{p, p \to q, \neg q\}$ è incoerente: ${\to}\mathrm{E}$ dà $q$ dalle prime due formule, e ${\to}\mathrm{E}$ con $\neg q = q \to \bot$ dà $\bot$. L'insieme vuoto è coerente, poiché $\bot$ ha valore $0$ rispetto a ogni assegnazione e la correttezza dà $\nvdash \bot$. La proposizione seguente raccoglie i fatti che collegano la coerenza alla derivabilità.

::: proposition prop:psc-consistent-iff (Coerenza e derivabilità)
Per ogni insieme $\Gamma$ di formule e ogni formula $\varphi$:

1. $\Gamma$ è incoerente se e solo se $\Gamma \vdash \psi$ per ogni formula $\psi$;
2. $\Gamma \nvdash \varphi$ se e solo se $\Gamma \cup \{\neg \varphi\}$ è coerente;
3. $\Gamma \cup \{\varphi\}$ è incoerente se e solo se $\Gamma \vdash \neg \varphi$;
4. $\Gamma$ è coerente se e solo se ogni sottoinsieme finito di $\Gamma$ è coerente.
:::

::: proof
1. Se $\Gamma \vdash \bot$, allora ${\bot}\mathrm{E}$ dà $\Gamma \vdash \psi$ per ogni $\psi$. Il viceversa è il caso $\psi = \bot$.
2. Supponiamo che $\Gamma \cup \{\neg \varphi\} \vdash \bot$. Assegna alle foglie aperte $\neg \varphi$ una nuova etichetta $n$, come nella dimostrazione della @prop:pnd-move-assumption, e applichiamo $\mathrm{RAA}^n$: questo dà $\Gamma \vdash \varphi$. Viceversa, sia $\Gamma \vdash \varphi$. Da una derivazione di $\varphi$ e la foglia $\neg \varphi$, che è $\varphi \to \bot$, la regola ${\to}\mathrm{E}$ dà $\bot$. Quindi $\Gamma \cup \{\neg \varphi\} \vdash \bot$.
3. Per la @prop:pnd-move-assumption, $\Gamma \cup \{\varphi\} \vdash \bot$ se e solo se $\Gamma \vdash \varphi \to \bot$, e $\varphi \to \bot$ è $\neg \varphi$.
4. Se $\Gamma \vdash \bot$, allora $\Gamma_0 \vdash \bot$ per un $\Gamma_0 \subseteq \Gamma$ finito, per la @prop:pnd-finite-assumptions. Viceversa, se un sottoinsieme finito deriva $\bot$, allora lo deriva anche $\Gamma$ per indebolimento (@prop:pnd-weakening).
:::

::: lean prop:psc-consistent-iff
:::

Il punto 2 è l'unico punto della dimostrazione della completezza in cui entra la regola RAA. È la forma formale della dimostrazione per assurdo: per derivare $\varphi$, mostra che $\neg \varphi$ porta a $\bot$. Senza RAA, il punto 2 non vale, e così non vale nemmeno la completezza per i valori $0$ e $1$. Per la @prop:psc-peirce-not-intuitionistic, la tautologia $p \vee \neg p$ non ha una derivazione intuizionistica.

## Soddisfacibile e coerente

::: corollary cor:psc-satisfiable-consistent (Gli insiemi soddisfacibili sono coerenti)
Ogni insieme soddisfacibile di formule è coerente.
:::

::: proof
Sia $v$ un'assegnazione che soddisfa $\Gamma$. Se $\Gamma \vdash \bot$, allora $\Gamma \models \bot$ per il @thm:psc-soundness, quindi $\overline{v}(\bot) = 1$. Ma $\overline{v}(\bot) = 0$.
:::

::: lean cor:psc-satisfiable-consistent
:::

Quindi l'insieme $\{p_n \to p_{n + 1} : n \in \mathbb{N}\}$ è coerente: l'assegnazione che dà il valore $1$ a ogni variabile lo soddisfa. Qui l'infinità dell'insieme non crea problemi, perché un'unica assegnazione gestisce tutte le sue formule. Il viceversa del @cor:psc-satisfiable-consistent è la direzione difficile, ed è il cuore della completezza.

::: proposition prop:psc-completeness-form (Due forme della completezza)
Supponiamo che ogni insieme coerente di formule sia soddisfacibile. Allora $\Gamma \models \varphi$ implica $\Gamma \vdash \varphi$, per ogni insieme $\Gamma$ e ogni formula $\varphi$.
:::

::: proof
Supponiamo che $\Gamma \nvdash \varphi$. Per il punto 2 della @prop:psc-consistent-iff, $\Gamma \cup \{\neg \varphi\}$ è coerente, quindi per ipotesi qualche $v$ lo soddisfa. Questa $v$ soddisfa $\Gamma$ e dà a $\varphi$ il valore $0$, quindi $\Gamma \not\models \varphi$.
:::

::: lean prop:psc-completeness-form
:::

Il resto della dimostrazione della completezza costruisce, per un insieme coerente $\Gamma$, un'assegnazione che lo soddisfa. Un'assegnazione decide ogni variabile, e quindi decide ogni formula: per ogni $\varphi$, rende vera $\varphi$ o $\neg \varphi$. Un insieme coerente non è obbligato a decidere nulla. L'insieme $\{p \vee q\}$ è coerente, ma non contiene né $p$ né $\neg p$, e non deriva nessuno dei due. La sezione seguente ingrandisce un insieme coerente finché non decide ogni formula, e allora l'assegnazione si può leggere direttamente.

::: check chk:psc-consistent
1. L'insieme $\{p \to q, q \to r, p, \neg r\}$ è coerente? Dai una derivazione o un'assegnazione.
2. Dimostra che $\Gamma \cup \{\varphi\}$ e $\Gamma \cup \{\neg \varphi\}$ non possono essere entrambi incoerenti quando $\Gamma$ è coerente.
3. Sia $\Gamma = \{p_0\} \cup \{p_n \to p_{n + 1} : n \in \mathbb{N}\}$. Quale sottoinsieme finito di $\Gamma$ deriva $p_3$?
:::
