---
title: Varietà e ideali
source: content/A4-rings/11-noetherian-rings/05-noeth-varieties.md
source_hash: "2eda18b8"
translator: agent
reviewed_by: ""
---

## Insiemi degli zeri

Le equazioni polinomiali definiscono insiemi di punti. Il teorema della base dice che qualsiasi sistema di equazioni di questo tipo, anche infinito, non dice più di uno finito. Sia $F$ un campo e indichiamo con $F^n$ l'insieme dei punti $a = (a_1, \dots, a_n)$ con $a_i \in F$.

::: definition def:noeth-variety (Varietà affine)
Per un insieme $S$ di polinomi in $F[x_1, \dots, x_n]$, l'*insieme degli zeri* di $S$ è
$$ V(S) = \{ a \in F^n : f(a) = 0 \text{ per ogni } f \in S \} . $$
Una **varietà affine** in $F^n$ è un insieme della forma $V(S)$. Per un insieme $X \subseteq F^n$ poniamo
$$ I(X) = \{ f \in F[x_1, \dots, x_n] : f(a) = 0 \text{ per ogni } a \in X \} . $$
:::

::: lean def:noeth-variety
:::

Scriviamo $V(f_1, \dots, f_m)$ per $V(\{f_1, \dots, f_m\})$. In $\mathbb{R}^2$ la circonferenza $V(x^2 + y^2 - 1)$, la parabola $V(y - x^2)$, i due assi $V(xy)$ e un punto $V(x - 1, y - 2)$ sono varietà affini. Lo sono anche $F^n = V(0)$ e $\emptyset = V(1)$. In $\mathbb{R}^1$ l'insieme $V(x^2 + 1)$ è vuoto, mentre in $\mathbb{C}^1$ è $\{ i, -i \}$: la varietà dipende dal campo.

L'insieme $I(X)$ è un ideale. Se $f$ e $g$ si annullano su $X$, allora anche $f - g$ e $hf$ si annullano per ogni polinomio $h$. Allo stesso modo, un punto in cui tutti i polinomi di $S$ si annullano è un punto in cui si annulla ogni combinazione $h_1 f_1 + \dots + h_k f_k$ con $f_j \in S$. Quindi $V(S) = V((S))$: una varietà è l'insieme degli zeri di un ideale.

::: proposition prop:noeth-variety-operations (Unioni e intersezioni)
Siano $I$ e $J$ ideali di $F[x_1, \dots, x_n]$. Allora
$$ V(I) \cup V(J) = V(IJ) , \qquad V(I) \cap V(J) = V(I + J) . $$
L'unione e l'intersezione di due varietà affini sono varietà affini.
:::

::: proof
L'ideale $IJ$ è generato dai prodotti $fg$ con $f \in I$ e $g \in J$. Se $a \in V(I)$, allora $f(a) g(a) = 0$ per tutti questi prodotti, quindi $a \in V(IJ)$; lo stesso vale per $a \in V(J)$. Se $a$ non appartiene a nessuno dei due, scegliamo $f \in I$ e $g \in J$ con $f(a) \neq 0$ e $g(a) \neq 0$. Allora $(fg)(a) \neq 0$, poiché $F$ è un campo, e $a \notin V(IJ)$. Un punto appartiene a $V(I + J)$ esattamente quando ogni $f + g$ con $f \in I$ e $g \in J$ vi si annulla, cioè quando appartiene sia a $V(I)$ sia a $V(J)$.
:::

::: lean prop:noeth-variety-operations
:::

L'intersezione della circonferenza con la parabola è $V(x^2 + y^2 - 1, y - x^2)$, e la @fig:noeth-varieties la mostra. Sostituendo $x^2 = y$ nella prima equazione si ottiene $y^2 + y - 1 = 0$, quindi $y = (-1 \pm \sqrt5)/2$. Solo la radice $y = (\sqrt5 - 1)/2 \approx 0{,}618$ è il quadrato di un numero reale, e $x = \pm \sqrt{y} \approx \pm 0{,}786$. L'intersezione ha due punti.

::: figure fig:noeth-varieties {fig=a4-noeth-varieties width=0.9}
Tre varietà affini in $\mathbb{R}^2$. A sinistra, la circonferenza $V(x^2 + y^2 - 1)$. Al centro, la parabola $V(y - x^2)$. A destra, entrambe le curve e la loro intersezione $V(x^2 + y^2 - 1, \, y - x^2)$, i due punti con $y = (\sqrt5 - 1)/2$ e $x = \pm \sqrt{y}$.
:::

## Un numero finito di equazioni

::: proposition prop:noeth-varieties-stop (Varietà e condizione della catena)
1. Ogni varietà affine in $F^n$ è $V(f_1, \dots, f_m)$ per un numero finito di polinomi $f_1, \dots, f_m$.
2. Ogni catena discendente $V_1 \supseteq V_2 \supseteq V_3 \supseteq \cdots$ di varietà affini in $F^n$ si ferma: $V_k = V_{k+1} = \cdots$ per un certo $k$.
:::

::: proof
1. Sia $V = V(S)$. L'ideale $(S)$ è finitamente generato per il @cor:noeth-polynomials, diciamo da $f_1, \dots, f_m$. Quindi $V = V((S)) = V(f_1, \dots, f_m)$.
2. Prima di tutto, $V(I(V)) = V$ per ogni varietà affine $V$. Ogni punto di $V$ è uno zero di ogni polinomio di $I(V)$, quindi $V \subseteq V(I(V))$. Se $V = V(S)$, allora $S \subseteq I(V)$, e un insieme più piccolo di polinomi ha un insieme degli zeri più grande, quindi $V(I(V)) \subseteq V(S) = V$. Ora la catena di varietà dà la catena di ideali $I(V_1) \subseteq I(V_2) \subseteq \cdots$, poiché un polinomio che si annulla su $V_k$ si annulla sull'insieme più piccolo $V_{k+1}$. Per il @cor:noeth-polynomials questa catena si ferma: $I(V_k) = I(V_{k+1}) = \cdots$. Applicando $V$ si ottiene $V_k = V_{k+1} = \cdots$.
:::

::: lean prop:noeth-varieties-stop
:::

Il punto 1 ha una forma concreta. Prendiamo infinite equazioni, come $x^k y = 0$ per ogni $k \geq 1$ e $y^k = 0$ per ogni $k \geq 5$. L'ideale che generano è $(xy, y^5)$, quindi due equazioni hanno le stesse soluzioni: l'asse $x$. La dimostrazione non fornisce l'insieme finito. La sua esistenza deriva dalla condizione della catena.

L'ideale $I(V)$ può essere più grande di un ideale $J$ con $V = V(J)$. Per $J = (x^2)$ in $F[x]$ la varietà è $\{0\}$, e $I(\{0\}) = (x)$. La relazione esatta tra $J$ e $I(V(J))$ su $\mathbb{C}$ è il Nullstellensatz di Hilbert, trattato in A7 e nello scaffale sulla geometria algebrica.

## Componenti irriducibili

I due assi $V(xy)$ sono l'unione delle varietà $V(x)$ e $V(y)$. Una varietà affine non vuota $V$ è *irriducibile* se $V = W_1 \cup W_2$ con $W_1$ e $W_2$ varietà affini implica $V = W_1$ oppure $V = W_2$. Una retta, una circonferenza e un punto in $\mathbb{R}^2$ sono irriducibili, mentre $V(xy)$ non lo è.

::: proposition prop:noeth-components (Un numero finito di componenti)
Ogni varietà affine in $F^n$ è unione di un numero finito di varietà affini irriducibili.
:::

::: proof
Ogni insieme non vuoto $\mathcal{S}$ di varietà affini ha un elemento minimale, cioè uno che non contiene nessun altro elemento di $\mathcal{S}$. Se non lo avesse, potremmo scegliere $V_1 \supsetneq V_2 \supsetneq \cdots$ in $\mathcal{S}$, in contraddizione con la @prop:noeth-varieties-stop. Questo è l'argomento del @thm:noeth-equivalent con le inclusioni invertite. Sia $\mathcal{S}$ l'insieme delle varietà che non sono unione finita di varietà irriducibili, e supponiamo che non sia vuoto. Sia $V$ un elemento minimale. Allora $V$ non è vuoto, perché l'insieme vuoto è l'unione di nessuna varietà, e $V$ non è irriducibile. Quindi $V = W_1 \cup W_2$ con $W_1, W_2$ varietà affini più piccole di $V$. Non appartengono a $\mathcal{S}$, quindi ciascuna è un'unione finita di varietà irriducibili, e lo è anche $V$. Questa è una contraddizione.
:::

Questa forma di dimostrazione è l'*induzione noetheriana*: per dimostrare un enunciato per tutti gli elementi di una famiglia con la condizione della catena, si considera un controesempio minimale o massimale. Le varietà irriducibili nella più corta di queste unioni sono le *componenti irriducibili* di $V$. La @sec:noeth-primary trova la stessa struttura negli ideali, con ideali primari al posto delle varietà irriducibili.

La @fig:noeth-descending mostra una catena strettamente discendente di varietà. Ogni passo aggiunge un'equazione, e dopo qualche passo nessuna nuova equazione può rendere l'insieme più piccolo, se non rendendolo vuoto.

::: figure fig:noeth-descending {fig=a4-noeth-descending width=0.95}
Una catena discendente di varietà in $\mathbb{R}^2$. Da sinistra a destra: l'unione $V(y(x^2 + y^2 - 1))$ dell'asse $x$ e della circonferenza; la circonferenza $V(x^2 + y^2 - 1)$; i due punti $V(x^2 + y^2 - 1, y)$; l'unico punto $V(x^2 + y^2 - 1, y, x - 1)$. Il passo successivo può solo raggiungere l'insieme vuoto, e allora la catena si ferma.
:::

::: check chk:noeth-varieties
1. Disegna $V(xy, x + y - 2)$ e $V(x^2 - y^2)$ in $\mathbb{R}^2$.
2. Scrivi $V(x^2 - y^2)$ come unione di varietà irriducibili.
3. Trova un solo polinomio $f$ tale che $V(f) = V(x, y)$ in $\mathbb{R}^2$. Ne esiste uno in $\mathbb{C}^2$?
:::
