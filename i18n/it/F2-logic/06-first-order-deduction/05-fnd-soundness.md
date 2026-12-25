---
title: Correttezza
source: content/F2-logic/06-first-order-deduction/05-fnd-soundness.md
source_hash: "334cfc2d"
translator: agent
reviewed_by: ""
---

Le regole di questo capitolo sono state scelte in modo che preservino la verità. Questa sezione lo dimostra. La dimostrazione è quella del @thm:psc-soundness con strutture e assegnazioni al posto delle assegnazioni di verità, più un caso per ogni nuova regola. I casi per ${\forall}\mathrm{I}$ e ${\exists}\mathrm{E}$ mostrano a cosa serve la condizione sulla variabile propria.

::: theorem thm:fnd-soundness (Correttezza per la logica del primo ordine)
Per ogni insieme $\Gamma$ di formule e ogni formula $\varphi$ di un linguaggio del primo ordine: se $\Gamma \vdash \varphi$, allora $\Gamma \models \varphi$.
:::

Questo è il **teorema di correttezza per la logica del primo ordine**. La relazione $\models$ è quella della @def:fol-consequence: ogni struttura e ogni assegnazione che soddisfano tutte le formule di $\Gamma$ soddisfano $\varphi$. Per un insieme $T$ di enunciati e un enunciato $\sigma$, il teorema dice che $T \vdash \sigma$ implica che ogni modello di $T$ è un modello di $\sigma$.

::: proof
Per una derivazione $D$, sia $\mathrm{Open}(D)$ l'insieme delle sue ipotesi aperte. Dimostriamo l'affermazione più forte che $\mathrm{Open}(D) \models \varphi$ per ogni derivazione del primo ordine $D$ con conclusione $\varphi$, per induzione sulle derivazioni (@lem:pnd-induction-derivations). Allora $\Gamma \vdash \varphi$ fornisce una derivazione con $\mathrm{Open}(D) \subseteq \Gamma$, e da ciò segue $\Gamma \models \varphi$.

Fissiamo una struttura $\mathfrak{A}$ e un'assegnazione $s$ che soddisfano ogni formula di $\mathrm{Open}(D)$. Se $D$ è una sola ipotesi $\varphi$, questa è soddisfatta, poiché è aperta in $D$. Per le regole del Capitolo 3 i casi sono quelli della dimostrazione del @thm:psc-soundness, con «$\mathfrak{A}$ e $s$ soddisfano» al posto di «il valore rispetto a $v$ è $1$». I nuovi casi seguono.

${\forall}\mathrm{E}$ e ${\exists}\mathrm{I}$. Queste regole sono le due parti del @cor:fol-instance lette come regole. Per ${\forall}\mathrm{E}$, l'ipotesi induttiva dà $\mathfrak{A} \models \forall x \, \varphi [s]$, e la prima parte dà $\mathfrak{A} \models \varphi[t/x] [s]$. Il caso di ${\exists}\mathrm{I}$ usa la seconda parte nello stesso modo.

${\forall}\mathrm{I}$. Sia $D$ una derivazione che termina con ${\forall}\mathrm{I}$ a partire da una derivazione $D'$ di $\varphi$, tale che $\mathrm{Open}(D) = \mathrm{Open}(D')$. Sia $a \in A$. Per la condizione sulla variabile propria, $x$ non è libera in alcun $\gamma \in \mathrm{Open}(D')$, quindi $s$ e $s(x \mid a)$ coincidono su $\operatorname{FV}(\gamma)$, e il @thm:fol-coincidence dà $\mathfrak{A} \models \gamma [s(x \mid a)]$. L'ipotesi induttiva per $D'$ con l'assegnazione $s(x \mid a)$ dà $\mathfrak{A} \models \varphi [s(x \mid a)]$. Ciò vale per ogni $a$, quindi $\mathfrak{A} \models \forall x \, \varphi [s]$. La @fig:fnd-soundness-step mostra il passo.

${\exists}\mathrm{E}$. Sia $D$ una derivazione che termina con ${\exists}\mathrm{E}$ a partire da una derivazione $D_1$ di $\exists x \, \varphi$ e una derivazione $D_2$ di $\psi$ in cui il passo scarica $\varphi$. Per l'ipotesi induttiva su $D_1$, $\mathfrak{A} \models \exists x \, \varphi [s]$, quindi $\mathfrak{A} \models \varphi [s(x \mid a)]$ per un certo $a \in A$. Ogni altra ipotesi aperta $\gamma$ di $D_2$ è aperta in $D$ e $x$ non è libera, quindi il @thm:fol-coincidence dà $\mathfrak{A} \models \gamma [s(x \mid a)]$. L'ipotesi induttiva su $D_2$ con l'assegnazione $s(x \mid a)$ dà $\mathfrak{A} \models \psi [s(x \mid a)]$. Poiché $x$ non è libera in $\psi$, il @thm:fol-coincidence dà $\mathfrak{A} \models \psi [s]$.

${=}\mathrm{I}$. $t^{\mathfrak{A}}[s] = t^{\mathfrak{A}}[s]$, quindi $\mathfrak{A} \models t = t \, [s]$.

${=}\mathrm{E}$. L'ipotesi induttiva dà $\mathfrak{A} \models t = u \, [s]$ e $\mathfrak{A} \models \varphi[t/x] [s]$. Sia $b = t^{\mathfrak{A}}[s]$, che è anche $u^{\mathfrak{A}}[s]$. Per il @thm:fol-substitution, usato due volte,
$$ \mathfrak{A} \models \varphi[t/x] [s] \iff \mathfrak{A} \models \varphi [s(x \mid b)] \iff \mathfrak{A} \models \varphi[u/x] [s] . $$
Quindi $\mathfrak{A} \models \varphi[u/x] [s]$.
:::

::: lean thm:fnd-soundness
:::

::: figure fig:fnd-soundness-step {fig=f2-fnd-soundness-step width=0.9}
Il caso di ${\forall}\mathrm{I}$ nella dimostrazione del @thm:fnd-soundness. A sinistra: il passo da $\varphi$ a $\forall x \, \varphi$ con le ipotesi aperte $\Gamma$, e la condizione sulla variabile propria sotto di esso. A destra: l'assegnazione $s$ soddisfa $\Gamma$; poiché $x$ non è libera in $\Gamma$, lo fa anche $s(x \mid a)$ (coincidenza). L'ipotesi induttiva dà $\varphi$ rispetto a $s(x \mid a)$ per ogni $a$, e la clausola per $\forall$ dà $\forall x \, \varphi$ rispetto a $s$.
:::

Senza la condizione i due casi con una variabile propria non funzionerebbero, ed è giusto così, poiché la @fig:fnd-faulty-forall e l'@ex:fnd-exists-faulty danno conclusioni false. Nel caso di ${\forall}\mathrm{I}$, un'ipotesi aperta $\gamma$ con $x$ libera può valere rispetto a $s$ e non valere rispetto a $s(x \mid a)$, e allora l'ipotesi induttiva non dice nulla su $s(x \mid a)$. Nel caso di ${\exists}\mathrm{E}$, la conclusione $\psi$ vale rispetto a $s(x \mid a)$ per un testimone $a$, e con $x$ libera in $\psi$ ciò non dice nulla su $s$.

## Dimostrare che una derivazione non esiste

La correttezza trasforma una questione su tutte le derivazioni in una questione su una struttura.

::: corollary cor:fnd-countermodel (Contromodelli)
Se una struttura $\mathfrak{A}$ e un'assegnazione $s$ soddisfano ogni formula di $\Gamma$ e non soddisfano $\varphi$, allora $\Gamma \nvdash \varphi$. In particolare, $\nvdash \bot$.
:::

::: proof
Se $\Gamma \vdash \varphi$, allora $\Gamma \models \varphi$ per il @thm:fnd-soundness, e $\mathfrak{A}$ e $s$ soddisferebbero $\varphi$. Per $\nvdash \bot$, prendiamo qualsiasi struttura e qualsiasi assegnazione.
:::

::: lean cor:fnd-countermodel
:::

Gli esempi di questo capitolo danno tre applicazioni. Primo, $P(x) \nvdash \forall x \, P(x)$: nella struttura della @fig:fnd-faulty-forall con $s(x) = 0$, l'ipotesi vale e la conclusione no. Secondo, $\exists x \, P(x) \wedge \exists x \, Q(x) \nvdash \exists x \, (P(x) \wedge Q(x))$, per la struttura con $P = \{0\}$ e $Q = \{1\}$ della @sec:fnd-exists. Terzo, $\forall y \, \exists x \, R(x, y) \nvdash \exists x \, \forall y \, R(x, y)$, per la @fig:fnd-exchange. In ogni caso un tentativo fallito di trovare una derivazione è solo un indizio, e il contromodello è la dimostrazione.

Il viceversa del @thm:fnd-soundness è il teorema di completezza di Gödel, oggetto del Capitolo 7: se $\Gamma \models \varphi$, allora $\Gamma \vdash \varphi$. Con esso, una formula ha o una derivazione o un contromodello. A differenza del caso proposizionale, nessun algoritmo decide quale dei due, e solo le derivazioni possono essere enumerate da un programma.

::: check chk:fnd-soundness
1. Quale passo del caso di ${\exists}\mathrm{E}$ non vale per la derivazione dell'@ex:fnd-exists-faulty?
2. Dai una struttura e un'assegnazione che mostrino $\exists x \, P(x) \nvdash P(x)$.
3. Nel caso di ${=}\mathrm{E}$, perché $t$ e $u$ devono essere sostituibili per $x$ in $\varphi$?
:::
