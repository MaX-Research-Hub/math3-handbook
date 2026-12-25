---
title: Derivazioni operative
source: content/F2-logic/06-first-order-deduction/04-fnd-practice.md
source_hash: "7326ed1c"
translator: agent
reviewed_by: ""
---

La ricerca di una derivazione dal basso verso l'alto, come nella @sec:pnd-and-implies, si estende ai quantificatori. Per derivare $\forall x \, \varphi$, deriva $\varphi$ senza alcuna ipotesi aperta in cui $x$ sia libera; rinomina prima $x$ se necessario. Per derivare $\exists x \, \varphi$, trova un testimone $t$ e deriva $\varphi[t/x]$. Un'ipotesi $\exists x \, \varphi$ va usata presto, mediante ${\exists}\mathrm{E}$, in modo che il suo testimone sia disponibile nel resto della derivazione. Un'ipotesi $\forall x \, \varphi$ va usata tardi, mediante ${\forall}\mathrm{E}$ con i termini che servono per l'obiettivo.

## Le leggi della negazione

F1 ha dimostrato le leggi per una negazione davanti a un quantificatore mediante il significato dei quantificatori (@prop:negate-forall, @prop:negate-exists). Qui si tratta di formule derivabili.

::: proposition prop:fnd-quantifier-negation (Negazione dei quantificatori)
Per ogni formula $\varphi$ e ogni variabile $x$:

1. $\neg \forall x \, \varphi \vdash \exists x \, \neg \varphi$;
2. $\exists x \, \neg \varphi \vdash \neg \forall x \, \varphi$;
3. $\neg \exists x \, \varphi \vdash \forall x \, \neg \varphi$;
4. $\forall x \, \neg \varphi \vdash \neg \exists x \, \varphi$.

I punti 2, 3 e 4 hanno derivazioni senza RAA.
:::

::: proof
Per il punto 3, supponi $\varphi$ con l'etichetta 1. Allora ${\exists}\mathrm{I}$ con il termine $x$ dà $\exists x \, \varphi$, che contraddice $\neg \exists x \, \varphi$:
$$ \dfrac{\dfrac{\dfrac{\neg \exists x \, \varphi \qquad \dfrac{[\varphi]^1}{\exists x \, \varphi}\ {\exists}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1}{\forall x \, \neg \varphi}\ {\forall}\mathrm{I} $$
In ${\forall}\mathrm{I}$ l'ipotesi aperta è $\neg \exists x \, \varphi$, in cui $x$ è legata. Il punto 1 usa la stessa idea con RAA applicato due volte. Supponi $\neg \exists x \, \neg \varphi$ con l'etichetta 2, e deriva $\varphi$ per RAA dall'ipotesi $\neg \varphi$ con l'etichetta 1:
$$ \dfrac{\dfrac{\neg \forall x \, \varphi \qquad \dfrac{\dfrac{\dfrac{[\neg \exists x \, \neg \varphi]^2 \qquad \dfrac{[\neg \varphi]^1}{\exists x \, \neg \varphi}\ {\exists}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^1}{\forall x \, \varphi}\ {\forall}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\exists x \, \neg \varphi}\ \mathrm{RAA}^2 $$
In ${\forall}\mathrm{I}$ le ipotesi aperte della premessa sono $\neg \exists x \, \neg \varphi$, scaricata poi da $\mathrm{RAA}^2$, e nient'altro, poiché $\mathrm{RAA}^1$ ha scaricato $\neg \varphi$. La variabile $x$ è legata in $\neg \exists x \, \neg \varphi$. I punti 2 e 4 sono nell'@exr:fnd-negation-laws.
:::

::: lean prop:fnd-quantifier-negation
:::

## Scambio di quantificatori

::: proposition prop:fnd-exchange (Scambio di quantificatori)
Per ogni formula $\varphi$ e per tutte le variabili $x$ e $y$, $\exists x \, \forall y \, \varphi \vdash \forall y \, \exists x \, \varphi$.
:::

::: proof
Usiamo l'ipotesi presto, mediante ${\exists}\mathrm{E}$ con la variabile propria $x$:
$$ \dfrac{\dfrac{\exists x \, \forall y \, \varphi \qquad \dfrac{\dfrac{[\forall y \, \varphi]^1}{\varphi}\ {\forall}\mathrm{E}}{\exists x \, \varphi}\ {\exists}\mathrm{I}}{\exists x \, \varphi}\ {\exists}\mathrm{E}^1}{\forall y \, \exists x \, \varphi} \ {\forall}\mathrm{I} $$
I passi ${\forall}\mathrm{E}$ e ${\exists}\mathrm{I}$ usano i termini $y$ e $x$. In ${\exists}\mathrm{E}$, $x$ è legata nella conclusione $\exists x \, \varphi$, e la derivazione della seconda premessa non ha altra ipotesi aperta. In ${\forall}\mathrm{I}$, $y$ è legata nell'ipotesi aperta $\exists x \, \forall y \, \varphi$.
:::

::: lean prop:fnd-exchange
:::

Il viceversa $\forall y \, \exists x \, \varphi \vdash \exists x \, \forall y \, \varphi$ non vale per $\varphi = R(x, y)$. Prova a derivarlo. Dall'ipotesi, ${\forall}\mathrm{E}$ con $y$ dà $\exists x \, R(x, y)$, e ${\exists}\mathrm{E}$ dà l'ipotesi $R(x, y)$. Per arrivare a $\forall y \, R(x, y)$, il passo ${\forall}\mathrm{I}$ su $y$ richiederebbe che $y$ non sia libera nell'ipotesi aperta, e in $R(x, y)$ lo è. Il testimone $x$ dipende da $y$. Una ricerca fallita non dimostra nulla, ma la struttura della @fig:fnd-exchange sì: per il teorema di correttezza della @sec:fnd-soundness, nessuna derivazione esiste.

::: figure fig:fnd-exchange {fig=f2-fnd-exchange width=0.8}
Una struttura con due elementi $a$ e $b$, in cui $R$ è l'uguaglianza: ogni elemento ha un arco verso sé stesso e nessuno verso l'altro. Per ogni $y$ esiste un $x$ con $R(x, y)$, cioè $x = y$, quindi $\forall y \, \exists x \, R(x, y)$ è vera. Nessun $x$ ha $R(x, y)$ per entrambi i valori di $y$, quindi $\exists x \, \forall y \, R(x, y)$ è falsa.
:::

## La formula del bevitore

::: proposition prop:fnd-drinker (La formula del bevitore)
Per ogni simbolo di relazione unario $D$, $\vdash \exists x \, (D(x) \to \forall y \, D(y))$.
:::

Leggi $D(x)$ come «$x$ beve», con le persone in un bar come universo. La formula dice che esiste una persona tale che se questa persona beve, allora tutti bevono. Sembra falsa, ma è valida, e la derivazione mostra perché.

::: proof
Per il terzo escluso (@prop:pnd-excluded-middle), $\vdash \forall y \, D(y) \vee \neg \forall y \, D(y)$, e ${\vee}\mathrm{E}$ suddivide la dimostrazione nei due casi della @fig:fnd-drinker. Se vale $\forall y \, D(y)$, ogni persona è un testimone: ${\to}\mathrm{I}$ dà $D(x) \to \forall y \, D(y)$ senza scaricare alcuna ipotesi, e ${\exists}\mathrm{I}$ usa il termine $x$. Se vale $\neg \forall y \, D(y)$, il punto 1 della @prop:fnd-quantifier-negation dà $\exists y \, \neg D(y)$, e ${\exists}\mathrm{E}$ prende una persona $y$ che non beve. Per questo $y$, l'ipotesi $D(y)$ dà $\bot$ e poi $\forall y \, D(y)$ per ${\bot}\mathrm{E}$, quindi ${\to}\mathrm{I}$ dà $D(y) \to \forall y \, D(y)$ e ${\exists}\mathrm{I}$ usa il termine $y$. In ${\exists}\mathrm{E}$, $y$ è legata nella conclusione, e l'unica altra ipotesi aperta della derivazione della seconda premessa è scaricata da ${\to}\mathrm{I}$.
:::

::: lean prop:fnd-drinker
:::

::: figure fig:fnd-drinker {fig=f2-fnd-drinker width=0.95}
I due casi della derivazione del bevitore. A sinistra: se tutti bevono, prendi un qualsiasi $x$. A destra: se non tutti bevono, prendi un $y$ che non beve; allora $D(y)$ è falsa, e l'implicazione vale. Il passo segnato con (1) è il punto 1 della @prop:fnd-quantifier-negation. Più in basso il passo ${\vee}\mathrm{E}$, con il terzo escluso per $\forall y \, D(y)$, unisce i due alberi.
:::

La derivazione non dice chi è la persona. Il testimone è $x$ in un caso e $y$ nell'altro, e non possiamo sapere quale caso valga. Questa dimostrazione usa RAA due volte, dentro il terzo escluso e dentro il punto 1 della @prop:fnd-quantifier-negation, e l'@exr:fnd-drinker-intuitionistic mostra che nessuna derivazione può farne a meno. Poiché l'universo non è vuoto, il primo caso ha un elemento da prendere.

## Una derivazione dagli assiomi dei gruppi

Una derivazione può usare assiomi come ipotesi aperte. Prendi il linguaggio $\{\cdot, e\}$ con un simbolo di funzione binario e un simbolo di costante, e gli assiomi dei gruppi:

- (G1) $\forall x \, \forall y \, \forall z \, ((x \cdot y) \cdot z = x \cdot (y \cdot z))$;
- (G2) $\forall x \, (x \cdot e = x \wedge e \cdot x = x)$;
- (G3) $\forall x \, \exists y \, (x \cdot y = e \wedge y \cdot x = e)$.

::: proposition prop:fnd-group-identity (L'elemento neutro è unico)
$\mathrm{G2} \vdash \forall y \, (\forall x \, (y \cdot x = x) \to y = e)$.
:::

::: proof
In F1 la dimostrazione è una riga: $y = y \cdot e = e$. Come derivazione:
$$ \dfrac{\dfrac{\dfrac{\dfrac{\dfrac{\mathrm{G2}}{y \cdot e = y \wedge e \cdot y = y}\ {\forall}\mathrm{E}}{y \cdot e = y}\ {\wedge}\mathrm{E} \qquad \dfrac{[\forall x \, (y \cdot x = x)]^1}{y \cdot e = e}\ {\forall}\mathrm{E}}{y = e}\ {=}\mathrm{E}}{\forall x \, (y \cdot x = x) \to y = e}\ {\to}\mathrm{I}^1}{\forall y \, (\forall x \, (y \cdot x = x) \to y = e)}\ {\forall}\mathrm{I} $$
I due passi di ${\forall}\mathrm{E}$ usano i termini $y$ ed $e$. Il passo ${=}\mathrm{E}$ ha $t = y \cdot e$, $u = y$ e $\varphi$ la formula $x = e$, in modo che $\varphi[t/x]$ è $y \cdot e = e$ e $\varphi[u/x]$ è $y = e$. In ${\forall}\mathrm{I}$ l'ipotesi aperta è l'enunciato G2.
:::

::: lean prop:fnd-group-identity
:::

La derivazione usa solo G2, e di G2 solo la parte $x \cdot e = x$. Una derivazione mostra esattamente quali assiomi servono in una dimostrazione. L'@exr:fnd-inverse-unique deriva nello stesso modo che gli inversi sono unici.

## Rinominare le variabili

Il nome di una variabile legata non conta, e le regole lo dimostrano.

::: proposition prop:fnd-renaming (Rinomina delle variabili legate)
Sia $y$ una variabile che non compare in $\varphi$. Allora $\forall x \, \varphi \vdash \forall y \, \varphi[y/x]$ e $\forall y \, \varphi[y/x] \vdash \forall x \, \varphi$, e lo stesso vale per $\exists$.
:::

Per esempio, $\forall x \, P(x) \vdash \forall y \, P(y)$ mediante ${\forall}\mathrm{E}$ con il termine $y$ e poi ${\forall}\mathrm{I}$ su $y$. La dimostrazione del caso generale è nell'@exr:fnd-renaming. Con la @prop:fnd-renaming e la @prop:pnd-move-assumption, una variabile legata può essere rinominata all'interno di una formula, quindi le condizioni di sostituibilità di ${\forall}\mathrm{E}$, ${\exists}\mathrm{I}$ e ${=}\mathrm{E}$ non costano nulla: rinomina prima, poi sostituisci.

::: check chk:fnd-practice
1. Deriva $\forall x \, \forall y \, R(x, y) \vdash \forall x \, R(x, x)$ e $\exists x \, R(x, x) \vdash \exists x \, \exists y \, R(x, y)$.
2. Nella derivazione del punto 1 della @prop:fnd-quantifier-negation, l'ipotesi $[\neg \varphi]^1$ ha $x$ libera. Perché il passo ${\forall}\mathrm{I}$ soddisfa la sua condizione?
3. Quale assioma e quale passo della derivazione della @prop:fnd-group-identity cambierebbero se G2 fosse sostituito da $\forall x \, (x \cdot e = x)$?
:::
