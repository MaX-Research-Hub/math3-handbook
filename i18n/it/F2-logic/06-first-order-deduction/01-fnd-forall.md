---
title: Regole per il quantificatore universale
source: content/F2-logic/06-first-order-deduction/01-fnd-forall.md
source_hash: "f4f8ddd0"
translator: agent
reviewed_by: ""
---

In F1 usiamo un enunciato «per ogni $x$, $P(x)$» applicandolo a un oggetto: se tutti i numeri hanno una proprietà, allora ce l'ha anche $7$. Dimostriamo un enunciato così prendendo un $x$ arbitrario e dimostrando $P(x)$ per esso. Questa sezione trasforma le due mosse in regole. Le formule nelle regole sono formule di un linguaggio del primo ordine $\mathcal{L}$, come nel Capitolo 5, e le regole del Capitolo 3 restano quelle che sono.

::: definition def:fnd-forall-rules (Regole per il quantificatore universale)
Sia $\varphi$ una formula, $x$ una variabile e $t$ un termine.

1. La regola ${\forall}\mathrm{E}$ deriva $\varphi[t/x]$ da $\forall x \, \varphi$, per ogni termine $t$ sostituibile per $x$ in $\varphi$.
2. La regola ${\forall}\mathrm{I}$ deriva $\forall x \, \varphi$ da $\varphi$, se $x$ non è libera in alcuna ipotesi aperta della derivazione della premessa $\varphi$.

$$ \dfrac{\forall x \, \varphi}{\varphi[t/x]}\ {\forall}\mathrm{E} \qquad \dfrac{\varphi}{\forall x \, \varphi}\ {\forall}\mathrm{I} $$
Nessuna delle due regole scarica un'ipotesi.
:::

::: lean def:fnd-forall-rules
:::

La regola ${\forall}\mathrm{E}$ è la prima parte del @cor:fol-instance letta come regola. La sua condizione è necessaria. Nel linguaggio $\{<\}$, il termine $y$ non è sostituibile per $x$ in $\exists y \, (x < y)$, e la formula $(\exists y \, (x < y))[y/x]$ di una sostituzione fatta senza attenzione sarebbe $\exists y \, (y < y)$. Dall'enunciato vero $\forall x \, \exists y \, (x < y)$ sui numeri naturali deriveremmo allora l'enunciato falso $\exists y \, (y < y)$. Per usare ${\forall}\mathrm{E}$ con un termine così, prima rinomina la variabile legata: $\forall x \, \exists z \, (x < z)$ è derivabile da $\forall x \, \exists y \, (x < y)$ (@prop:fnd-renaming), e $y$ qui è sostituibile per $x$.

La regola ${\forall}\mathrm{I}$ richiede una condizione di tipo nuovo: una condizione sull'intera derivazione al di sopra del passo.

::: definition def:fnd-eigenvariable (Condizione sulla variabile propria)
In un passo di ${\forall}\mathrm{I}$ da $\varphi$ a $\forall x \, \varphi$, la variabile $x$ è la *variabile propria* del passo. La **condizione sulla variabile propria** del passo afferma che $x$ non è libera in alcuna ipotesi aperta della derivazione di $\varphi$. La regola ${\exists}\mathrm{E}$ della @sec:fnd-exists ha una condizione dello stesso tipo, anch'essa chiamata condizione sulla variabile propria.
:::

::: lean def:fnd-eigenvariable
:::

La condizione è la forma formale di «arbitrario». Un'ipotesi aperta in cui $x$ è libera dice qualcosa su $x$, quindi $x$ non è arbitrario finché l'ipotesi è in vigore. La condizione guarda solo alle ipotesi che restano aperte nella derivazione della premessa. Un'ipotesi che una regola al di sopra del passo scarica non conta, mentre un'ipotesi che una regola al di sotto del passo scarica conta.

::: example ex:fnd-forall-and (Una congiunzione sotto un quantificatore)
La @fig:fnd-opening deriva $\vdash \forall x \, (P(x) \wedge Q(x)) \to \forall x \, P(x)$. Il passo ${\forall}\mathrm{E}$ usa il termine $x$ stesso, con $\varphi[x/x] = \varphi$. Al passo ${\forall}\mathrm{I}$ l'unica ipotesi aperta è $\forall x \, (P(x) \wedge Q(x))$, e $x$ è legata. Quindi la condizione è soddisfatta, anche se la regola ${\to}\mathrm{I}^1$ più sotto scarica poi quest'ipotesi.
:::

::: example ex:fnd-swap (Due quantificatori universali commutano)
$\forall x \, \forall y \, R(x, y) \vdash \forall y \, \forall x \, R(x, y)$:
$$ \dfrac{\dfrac{\dfrac{\dfrac{\forall x \, \forall y \, R(x, y)}{\forall y \, R(x, y)}\ {\forall}\mathrm{E}}{R(x, y)}\ {\forall}\mathrm{E}}{\forall x \, R(x, y)}\ {\forall}\mathrm{I}}{\forall y \, \forall x \, R(x, y)}\ {\forall}\mathrm{I} $$
I due passi di ${\forall}\mathrm{E}$ usano i termini $x$ e $y$. L'ipotesi aperta è un enunciato, quindi entrambi i passi di ${\forall}\mathrm{I}$ soddisfano la loro condizione.
:::

## Una derivazione difettosa

La @fig:fnd-faulty-forall mostra che cosa va storto senza la condizione. Il primo passo di ${\forall}\mathrm{I}$ conclude $\forall x \, P(x)$ da $P(x)$, mentre $P(x)$ è un'ipotesi aperta. Questo è il ragionamento «supponi che $x$ abbia la proprietà $P$; poiché $x$ era arbitrario, ogni elemento ha $P$». Il resto dell'albero è corretto, e finisce con l'enunciato $\forall x \, (P(x) \to \forall x \, P(x))$. Questo enunciato è falso nella struttura con universo $\{0, 1\}$ e $P = \{0\}$: per $x = 0$ la parte $P(0)$ è vera e $\forall x \, P(x)$ è falsa.

::: figure fig:fnd-faulty-forall {fig=f2-fnd-faulty-forall width=0.95}
A sinistra: un albero che viola la condizione sulla variabile propria. Al passo ${\forall}\mathrm{I}$ in colore, l'ipotesi $P(x)$ è aperta e $x$ è libera. Il secondo passo di ${\forall}\mathrm{I}$, in basso, è corretto, poiché là nessuna ipotesi è aperta. A destra: una struttura con due elementi in cui la conclusione è falsa; l'elemento riempito sta in $P$.
:::

Quindi un calcolo senza la condizione deriverebbe un enunciato che qualche struttura rende falso. Il teorema di correttezza della @sec:fnd-soundness mostra che il calcolo con la condizione non deriva mai un enunciato di questo tipo. Una variabile libera in una derivazione sta per un elemento fisso ma ignoto, come un nome in una dimostrazione. Solo quando nessuna ipotesi aperta parla di esso possiamo concludere che l'affermazione vale per tutti gli elementi.

Un passo di ${\forall}\mathrm{I}$ può anche quantificare una variabile che non è libera nella premessa. Da $P(c)$ la regola dà $\forall x \, P(c)$, che dice lo stesso di $P(c)$ in ogni struttura. La condizione è soddisfatta purché $x$ non sia libera nelle ipotesi aperte, e qui $x$ può non comparire in nessuna formula.

::: check chk:fnd-forall
1. Deriva $\vdash \forall x \, P(x) \to P(f(c))$ e di' quale termine usa ${\forall}\mathrm{E}$.
2. Questo albero è una derivazione, e da quali ipotesi? $\dfrac{\dfrac{\forall x \, R(x, x)}{R(y, y)}\ {\forall}\mathrm{E}}{\forall y \, R(y, y)}\ {\forall}\mathrm{I}$
3. Perché ${\forall}\mathrm{E}$ non dà $\exists y \, R(y, y)$ da $\forall x \, \exists y \, R(x, y)$?
:::
