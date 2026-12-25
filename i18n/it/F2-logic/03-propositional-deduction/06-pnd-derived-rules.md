---
title: Regole derivate
source: content/F2-logic/03-propositional-deduction/06-pnd-derived-rules.md
source_hash: "c8571e52"
translator: agent
reviewed_by: ""
---

Finora abbiamo costruito singole derivazioni. Questa sezione dimostra fatti su tutte le derivazioni in una volta. Possiamo aggiungere ipotesi, possiamo mettere una derivazione al posto di un'ipotesi di un'altra, e possiamo usare regole derivate come se fossero regole del sistema. Lo strumento è l'induzione sulle derivazioni.

## Induzione sulle derivazioni

::: lemma lem:pnd-induction-derivations (Induzione sulle derivazioni)
Sia $P$ una proprietà delle derivazioni. Supponiamo che $P$ valga per ogni derivazione con un solo nodo. Supponiamo inoltre che per ogni regola, se $P$ vale per le derivazioni $D_1, \dots, D_k$ delle premesse, allora $P$ valga per la derivazione che il passo 2 della @def:pnd-derivation costruisce a partire da esse. Allora $P$ vale per ogni derivazione.
:::

::: proof
Per induzione forte sul numero di nodi. Una derivazione $D$ con un solo nodo ha $P$. Una derivazione più grande è costruita dal passo 2 a partire da derivazioni $D_1, \dots, D_k$ con meno nodi, che hanno $P$ per l'ipotesi induttiva, quindi $D$ ha $P$.
:::

::: lean lem:pnd-induction-derivations
:::

Questo è lo stesso principio dell'induzione sulle formule (@thm:plf-induction-formulas), e vale per la stessa ragione: le derivazioni formano il più piccolo insieme che contiene gli alberi a un nodo ed è chiuso rispetto alle regole. Il primo utilizzo è un'osservazione sulle etichette. Sia $D$ una derivazione e $(\varphi, n)$ un'ipotesi aperta di essa. A ogni foglia con questa coppia diamo invece l'etichetta $0$. Per induzione su $D$, il risultato è una derivazione con la stessa conclusione, le cui ipotesi aperte sono quelle di $D$ con $(\varphi, n)$ sostituita da $(\varphi, 0)$. La condizione del passo 2 guarda solo le coppie la cui etichetta è l'etichetta della regola, e $0$ non è mai l'etichetta di una regola. Quindi possiamo supporre, quando conviene, che tutte le ipotesi aperte abbiano etichetta $0$.

::: proposition prop:pnd-weakening (Indebolimento)
Se $\Gamma \vdash \varphi$ e $\Gamma \subseteq \Delta$, allora $\Delta \vdash \varphi$.
:::

::: proof
Una derivazione di $\varphi$ le cui ipotesi aperte hanno le formule in $\Gamma$ le ha in $\Delta$.
:::

::: lean prop:pnd-weakening
:::

::: proposition prop:pnd-finite-assumptions (Un numero finito di ipotesi)
Se $\Gamma \vdash \varphi$, allora $\Gamma_0 \vdash \varphi$ per un sottoinsieme finito $\Gamma_0$ di $\Gamma$.
:::

::: proof
Per il @lem:pnd-induction-derivations, ogni derivazione ha un numero finito di foglie. Sia $\Gamma_0$ l'insieme delle formule delle ipotesi aperte di una derivazione di $\varphi$ da $\Gamma$.
:::

::: lean prop:pnd-finite-assumptions
:::

La @prop:pnd-finite-assumptions non ha un corrispondente altrettanto semplice per le tavole. L'enunciato «se $\Gamma \models \varphi$, allora $\Gamma_0 \models \varphi$ per un $\Gamma_0$ finito con $\Gamma_0 \subseteq \Gamma$» è il teorema di compattezza del Capitolo 4, e la sua dimostrazione passa per la completezza e per la @prop:pnd-finite-assumptions.

## Taglio

::: proposition prop:pnd-cut (Taglio)
Se $\Gamma \vdash \varphi$ e $\Delta \cup \{\varphi\} \vdash \psi$, allora $\Gamma \cup \Delta \vdash \psi$.
:::

::: proof
Sia $D$ una derivazione di $\varphi$ da $\Gamma$, con tutte le ipotesi aperte etichettate $0$, e sia $E$ una derivazione di $\psi$ da $\Delta \cup \{\varphi\}$. Al posto di ogni foglia aperta di $E$ con la formula $\varphi$ mettiamo una copia di $D$, come nella @fig:pnd-cut. Mostriamo per induzione su $E$ che il risultato $E'$ è una derivazione di $\psi$, le cui ipotesi aperte sono quelle di $E$ senza le foglie $\varphi$, insieme a quelle di $D$. Una foglia di $E$ o resta oppure diventa $D$. In un passo di $E$, le premesse sono derivazioni per l'ipotesi induttiva, e la condizione del passo 2 vale. Le coppie che le copie di $D$ aggiungono hanno etichetta $0$, quindi nessuna regola di $E$ le scarica, e la condizione non le guarda. Le altre coppie sono quelle di $E$. Quindi le ipotesi aperte di $E'$ hanno le loro formule in $\Gamma \cup \Delta$.
:::

::: lean prop:pnd-cut
:::

::: figure fig:pnd-cut {fig=f2-pnd-cut width=0.95}
Un taglio. La foglia $p$ della derivazione di $p \wedge r$ da $p$ e $r$ è sostituita dalla derivazione di $p$ da $p \wedge q$. Il risultato deriva $p \wedge r$ da $p \wedge q$ e $r$.
:::

Le etichette interne a $D$ non creano problemi: appartengono a regole interne a $D$, e vengono scaricate prima che le coppie di $D$ raggiungano $E$. Le etichette aperte di $D$ potrebbero essere scaricate da una regola di $E$ con la stessa etichetta, e per questo la dimostrazione prima le porta a $0$. La @fig:pnd-cut mostra un caso piccolo. La derivazione $E'$ può essere più grande di $D$ ed $E$ insieme: $D$ viene copiata una volta per ogni foglia $\varphi$ di $E$.

::: proposition prop:pnd-move-assumption (Spostamento di un'ipotesi)
Per ogni insieme $\Gamma$ e per tutte le formule $\varphi$ e $\psi$: $\Gamma \cup \{\varphi\} \vdash \psi$ se e solo se $\Gamma \vdash \varphi \to \psi$.
:::

::: proof
Sia $D$ una derivazione di $\psi$ da $\Gamma \cup \{\varphi\}$. Scegliamo un'etichetta $n \geq 1$ che non compare in nessun punto di $D$, e diamo a ogni foglia aperta $\varphi$ l'etichetta $n$. Come nell'osservazione sulle etichette, il risultato è una derivazione, e nessuna regola di essa ha etichetta $n$, quindi queste foglie restano aperte. Allora ${\to}\mathrm{I}^n$ le scarica tutte e dà $\varphi \to \psi$ da $\Gamma$. Viceversa, da una derivazione di $\varphi \to \psi$ da $\Gamma$ e dalla nuova foglia $\varphi$, la regola ${\to}\mathrm{E}$ dà $\psi$ da $\Gamma \cup \{\varphi\}$.
:::

::: lean prop:pnd-move-assumption
:::

La @prop:pnd-move-assumption è il corrispondente della deduzione semantica del Capitolo 1 (@prop:plf-semantic-deduction). Applicata ripetutamente, dà $\varphi_1, \dots, \varphi_m \vdash \psi$ se e solo se $\vdash \varphi_1 \to (\varphi_2 \to \dots (\varphi_m \to \psi) \dots)$.

## Regole derivate

Una regola $\dfrac{\varphi_1 \ \dots \ \varphi_k}{\varphi}$ che non scarica ipotesi è una regola derivata se $\varphi_1, \dots, \varphi_k \vdash \varphi$ per ogni istanza. Per la @prop:pnd-cut, usata $k$ volte, una regola derivata può essere usata nelle derivazioni come se fosse una regola del sistema: è una notazione abbreviata per la sua derivazione. Eccone tre, con le derivazioni della @sec:pnd-or-negation e della @sec:pnd-classical da cui vengono:
$$ \dfrac{\varphi \to \psi \quad \neg \psi}{\neg \varphi}\ \mathrm{MT} \qquad \dfrac{\varphi}{\neg \neg \varphi}\ {\neg\neg}\mathrm{I} \qquad \dfrac{\neg \neg \varphi}{\varphi}\ {\neg\neg}\mathrm{E} $$
La prima, il modus tollens, è l'albero della @fig:pnd-opening senza gli ultimi due passi. Le prime due sono intuizionistiche, e la terza richiede RAA.

::: proposition prop:pnd-de-morgan (Leggi di De Morgan)
Per tutte le formule $\varphi$ e $\psi$:

1. $\neg (\varphi \vee \psi) \vdash_{\mathrm{i}} \neg \varphi \wedge \neg \psi$ e $\neg \varphi \wedge \neg \psi \vdash_{\mathrm{i}} \neg (\varphi \vee \psi)$;
2. $\neg \varphi \vee \neg \psi \vdash_{\mathrm{i}} \neg (\varphi \wedge \psi)$;
3. $\neg (\varphi \wedge \psi) \vdash \neg \varphi \vee \neg \psi$.
:::

::: proof
La prima parte del punto 1 è l'@ex:pnd-de-morgan-or. Per la seconda, supponiamo $[\varphi \vee \psi]^1$. Nel caso $[\varphi]^2$, ${\wedge}\mathrm{E}$ dà $\neg \varphi$ dall'ipotesi $\neg \varphi \wedge \neg \psi$, e ${\to}\mathrm{E}$ dà $\bot$; il caso $[\psi]^3$ è analogo. Allora ${\vee}\mathrm{E}^{2, 3}$ dà $\bot$, e ${\to}\mathrm{I}^1$ dà $\neg (\varphi \vee \psi)$.

Per il punto 2, supponiamo $[\varphi \wedge \psi]^1$. Nel caso $[\neg \varphi]^2$, ottieni $\varphi$ per ${\wedge}\mathrm{E}$ e $\bot$ per ${\to}\mathrm{E}$; il caso $[\neg \psi]^3$ è analogo. ${\vee}\mathrm{E}^{2, 3}$ su $\neg \varphi \vee \neg \psi$ dà $\bot$, e ${\to}\mathrm{I}^1$ dà $\neg (\varphi \wedge \psi)$.

Per il punto 3, supponiamo $[\neg (\neg \varphi \vee \neg \psi)]^1$. Da $[\neg \varphi]^2$ ottieni $\neg \varphi \vee \neg \psi$ per ${\vee}\mathrm{I}$, poi $\bot$ con l'ipotesi 1, e $\varphi$ per $\mathrm{RAA}^2$. Allo stesso modo, con $[\neg \psi]^3$ e $\mathrm{RAA}^3$, ottieni $\psi$. Allora ${\wedge}\mathrm{I}$ dà $\varphi \wedge \psi$, e con $\neg (\varphi \wedge \psi)$ la regola ${\to}\mathrm{E}$ dà $\bot$. Infine $\mathrm{RAA}^1$ dà $\neg \varphi \vee \neg \psi$.
:::

::: lean prop:pnd-de-morgan
:::

La derivazione per il punto 3 usa RAA tre volte, e RAA non si può evitare: $\neg (p \wedge q) \nvdash_{\mathrm{i}} \neg p \vee \neg q$. La tavola a tre valori del Capitolo 4 non basta a mostrarlo; una dimostrazione usa i modelli di Kripke della logica intuizionistica [@vandalen2013]. Le tavole di F1 non vedono la differenza, poiché i due membri di ogni legge hanno la stessa tavola (@prop:de-morgan-logic).

::: check chk:pnd-derived-rules
1. Scrivi la derivazione della regola MT con le foglie $\varphi \to \psi$ e $\neg \psi$.
2. Usa la @prop:pnd-move-assumption per dimostrare che $\vdash \varphi \to (\psi \to \varphi \wedge \psi)$ a partire da $\varphi, \psi \vdash \varphi \wedge \psi$.
3. Se $\Gamma \vdash \varphi$ per un $\Gamma$ infinito, segue che $\Gamma_0 \vdash \varphi$ per un certo $\Gamma_0$ con al massimo dieci formule?
:::
