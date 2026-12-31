---
title: Curve affi piane lisce
source: content/G6-riemann-surfaces/01-riemann-surfaces/06-rsurf-affine-curves.md
source_hash: "87d518c5"
translator: agent
reviewed_by: ""
---

La superficie di $\sqrt{z}$ era l'insieme $w^2 = z$ in $\mathbb{C}^2$. Molte altre superfici nascono allo stesso modo, come insiemi degli zeri di polinomi in due variabili. Questa sezione mostra che ogni componente connessa di un insieme degli zeri di questo tipo è una superficie di Riemann quando non ci sono punti singolari, e studia le curve $y^2 = h(x)$.

## Curve senza punti singolari

::: definition def:rsurf-affine-curve (Curva affine piana liscia)
Sia $F \in \mathbb{C}[x, y]$ un polinomio non costante e sia $C = \{ (x, y) \in \mathbb{C}^2 : F(x, y) = 0 \}$. Un punto di $C$ è singolare se $F_x$ e $F_y$ si annullano tutti e due in quel punto. L'insieme $C$ è una **curva affine piana liscia** se non ha punti singolari, cioè se $F$, $F_x$ e $F_y$ non hanno uno zero comune in $\mathbb{C}^2$.
:::

::: lean def:rsurf-affine-curve
:::

La parabola $y = x^2$ e la circonferenza $x^2 + y^2 = 1$ sono lisce. La curva $y^2 = x^3$ ha un punto singolare in $(0, 0)$, una cuspide, e $y^2 = x^2 (x + 1)$ ne ha uno in $(0, 0)$, un nodo. Una curva non è vuota: se $F$ ha grado $m \ge 1$ in $y$, allora per la maggior parte dei valori di $x$ il polinomio $F(x, y)$ ha una radice $y$. Se $m = 0$, scambia $x$ e $y$.

::: theorem thm:rsurf-affine-curve (Le componenti delle curve affini piane lisce sono superfici di Riemann) {lean="none: Mathlib has no complex manifold structure on a smooth affine plane curve, and its charts by the implicit function theorem are a long construction"}
Sia $C$ una curva affine piana liscia, data da $F$, e sia $(a, b) \in C$.

1. Se $F_y(a, b) \neq 0$, esistono un disco $D$ attorno ad $a$, un intorno $W$ di $(a, b)$ in $\mathbb{C}^2$ e una funzione olomorfa $g \colon D \to \mathbb{C}$ tali che $C \cap W$ è il grafico di $g$, e $g' = -F_x / F_y$ sul grafico. L'applicazione $(x, y) \mapsto x$ è una carta complessa su $C \cap W$.
2. Se $F_x(a, b) \neq 0$, vale lo stesso con $x$ e $y$ scambiati.
3. Le carte della parte 1 e della parte 2 formano un atlante olomorfo su $C$. Con esso ogni componente connessa di $C$ è una superficie di Riemann, sulla quale $x$ e $y$ sono funzioni olomorfe.
:::

::: proof
Parte 1. Scrivi $x = x_1 + i x_2$, $y = y_1 + i y_2$ e $F = u + i v$, così $F$ diventa un'applicazione liscia $\mathbb{R}^4 \to \mathbb{R}^2$. Per le equazioni di Cauchy-Riemann in ogni variabile, la derivata di $F$ nelle variabili $(y_1, y_2)$ è la moltiplicazione per il numero complesso $F_y = \alpha + i \beta$,
$$ B = \begin{pmatrix} \alpha & -\beta \\ \beta & \alpha \end{pmatrix} , \qquad \det B = \alpha^2 + \beta^2 = |F_y|^2 . $$
Allo stesso modo la derivata $A$ in $(x_1, x_2)$ è la moltiplicazione per $F_x$. In $(a, b)$ la matrice $B$ è invertibile. Per il @thm:implicit-function, esistono insiemi aperti $D \ni a$ e $W \ni (a, b)$ e una funzione liscia $g$ su $D$ con $C \cap W$ grafico di $g$, e $Dg = -B^{-1} A$. Questa è la moltiplicazione per $-F_x/F_y$, un'applicazione lineare complessa. Un'applicazione liscia la cui derivata è lineare complessa in ogni punto soddisfa le equazioni di Cauchy-Riemann, quindi $g$ è olomorfa con $g' = -F_x/F_y$. Riduci $D$ a un disco, e $W$ alla sua parte sopra questo disco. La proiezione su $x$ manda $C \cap W$ omeomorficamente su $D$, con inversa $x \mapsto (x, g(x))$.

La parte 2 è la parte 1 con le variabili scambiate. Parte 3. Poiché $C$ non ha punti singolari, le carte coprono $C$. Due carte per $x$ coincidono sulla loro intersezione, quindi la loro applicazione di transizione è l'identità. Sull'intersezione di una carta per $x$ e una carta per $y$, l'applicazione di transizione è $x \mapsto g(x)$, che è olomorfa. L'insieme $C$ è un sottospazio di $\mathbb{C}^2$, quindi è di Hausdorff con base numerabile. È localmente omeomorfo a dischi, quindi le sue componenti connesse sono aperte in $C$, e ognuna di esse è una superficie di Riemann. In una carta per $x$ la funzione $x$ è l'identità e $y$ è $g$, quindi tutte e due sono olomorfe.
:::

Una curva affine piana liscia può non essere connessa. Per esempio, $x (x - 1) = 0$ è fatta di due rette disgiunte.

Nessuna curva affine piana liscia è compatta. Infatti una componente compatta $K$ avrebbe le funzioni olomorfe $x$ e $y$, tutte e due costanti per il @thm:rsurf-compact-constant. Allora $K$ sarebbe un punto, ma $K$ è aperta in $C$ e omeomorfa a dischi vicino a ogni punto. La Sezione 1.7 aggiunge punti all'infinito per rendere la curva compatta.

## Le curve y² = h(x)

Sia $h$ un polinomio di grado $n \ge 1$ con radici distinte $a_1, \dots, a_n$, e sia $C$ la curva $y^2 = h(x)$. Sopra un punto $x$ che non è una radice, $C$ ha i due punti $(x, \pm y)$, i due valori di $\sqrt{h(x)}$. Sopra una radice $a_j$ ha l'unico punto $(a_j, 0)$.

::: proposition prop:rsurf-hyperelliptic-chart (Le carte di y² = h(x)) {lean="none: the charts are those of a smooth affine plane curve, and Mathlib has no complex manifold structure on such a curve"}
La curva $C$ è una curva affine piana liscia e una superficie di Riemann. Vicino a un punto con $y \neq 0$, la funzione $x$ è una carta. Vicino a $(a_j, 0)$, la funzione $y$ è una carta, in cui
$$ x = a_j + \frac{y^2}{h'(a_j)} + O(y^4) . $$ {#eq:rsurf-branch-chart}
Quindi l'applicazione $(x, y) \mapsto x$ ha molteplicità $2$ in $(a_j, 0)$ e molteplicità $1$ altrove.
:::

::: proof
Per $F = y^2 - h(x)$ si ha $F_y = 2y$ e $F_x = -h'(x)$. Uno zero comune di $F$, $F_x$ e $F_y$ ha $y = 0$, quindi $h(x) = 0$ e $h'(x) = 0$, cosa impossibile per un polinomio con radici distinte. Quindi $C$ è liscia. In un punto con $y \neq 0$, $F_y \neq 0$, e il @thm:rsurf-affine-curve dice che $x$ è una carta. In $(a_j, 0)$, $F_x = -h'(a_j) \neq 0$, quindi $y$ è una carta e $x = g(y)$ è olomorfa vicino a $0$. L'equazione $h(g(y)) = y^2$ è pari in $y$, e $h$ è iniettiva vicino ad $a_j$, quindi $g$ è pari. Confrontando i termini di grado $2$ ottieni l'@eq:rsurf-branch-chart. La molteplicità di $x$ è l'ordine di $g - a_j$ in $0$, che è $2$.

Resta da mostrare che $C$ è connessa. Sia $B = \{ a_1, \dots, a_n \}$ e $C' = C \setminus \{ y = 0 \}$. Per la parte 1 del @thm:rsurf-affine-curve, ogni $x_0 \notin B$ ha un disco sopra il quale $C'$ è formato da due grafici $\pm g$, quindi $x \colon C' \to \mathbb{C} \setminus B$ è un rivestimento a due fogli. Ogni componente di $C'$ è aperta e chiusa in $C'$, quindi è un rivestimento di $\mathbb{C} \setminus B$ con uno o due fogli. Nella carta $y$ in $(a_1, 0)$, il disco privato del centro $0 < |y| < r$ è connesso e sta in $C'$. Contiene i due punti $y$ e $-y$, con lo stesso $x$, quindi una componente di $C'$ incontra tutti e due i punti di una fibra. Quella componente ha due fogli, quindi è tutto $C'$. Ogni punto $(a_j, 0)$ è un limite di punti di $C'$, quindi $C$ è la chiusura dell'insieme connesso $C'$, ed è connessa.
:::

L'esempio che seguiamo è $y^2 = x^5 - 1$, le cui radici sono le cinque radici quinte dell'unità. La @fig:rsurf-real-hyperelliptic mostra i suoi punti reali e i lacci nel piano $x$ che la Sezione 1.1 ci ha insegnato a seguire. Un laccio attorno a una radice cambia il segno di $y$, per l'@eq:rsurf-branch-chart, poiché lì $y$ è una carta e $x - a_j$ è circa $y^2/h'(a_j)$. Una circonferenza grande $|x| = R$ gira attorno a tutte e cinque le radici. Su di essa $y$ è circa $\pm x^{5/2}$, che cambia segno dopo un giro. Quindi i due fogli si scambiano anche all'infinito, e la Sezione 1.7 aggiunge un punto lì.

::: figure fig:rsurf-real-hyperelliptic {fig=g6-rsurf-real-hyperelliptic width=0.95}
(a) I punti reali di $y^2 = x^5 - 1$, per $x \ge 1$, simmetrici rispetto a $y \mapsto -y$. La curva incontra l'asse $x$ in $(1, 0)$, dove la sua tangente è verticale e $y$ è una carta. (b) Il piano $x$ con le cinque radici di $x^5 = 1$, un piccolo laccio attorno a $x = 1$ e un grande laccio attorno a tutte e cinque le radici. Lungo ogni laccio i due valori di $y$ si scambiano.
:::

## Seguire le radici al calcolatore

I valori di $y$ sopra un cammino nel piano $x$ possono essere seguiti numericamente. L'idea è di far avanzare $x$ in passi piccoli e di correggere $y$ a ogni passo con il metodo di Newton in $y$, partendo da una previsione fatta con la derivata $g' = -F_x/F_y$. Il passo deve essere piccolo rispetto alla distanza da $y$ alle altre radici di $F(x, \cdot)$. Quindi il cammino deve restare lontano dai punti dove due radici si incontrano, gli zeri di $F_y$ su $C$.

::: algorithm alg:rsurf-continue (Prolungamento di una radice lungo un cammino) {lean="none: the proof that the method is correct needs error bounds for Newton steps along a path, which Mathlib does not have"}
1. In ingresso: un polinomio $F(x, y)$, un cammino $x(t)$ per $0 \le t \le 1$, una radice $y_0$ di $F(x(0), y)$ con $F_y(x(0), y_0) \ne 0$, un primo passo $h$ e una tolleranza $\tau$.
2. Poni $t = 0$ e $y = y_0$.
3. Finché $t < 1$, poni $s = \min(t + h, 1)$. Un passo da $(t, y)$ a $s$ prevede $Y = y - (F_x/F_y)(x(t), y) \, (x(s) - x(t))$, e poi sostituisce $Y$ con $Y - F(x(s), Y)/F_y(x(s), Y)$ al più $20$ volte, finché $|F(x(s), Y)| < \tau$.
4. Calcola $Y_1$ con un passo da $t$ a $s$, e $Y_2$ con due passi attraverso $(t + s)/2$.
5. Se un passo ha incontrato $F_y = 0$ o non ha raggiunto $|F| < \tau$, oppure se $|Y_1 - Y_2| > \sqrt{\tau}$, dimezza $h$. Poi fermati con un errore se $h < 10^{-9}$, poiché il cammino è troppo vicino a un punto dove $F_y = 0$, e altrimenti torna al passo 3. Altrimenti poni $t = s$ e $y = Y_2$, e raddoppia $h$ se è inferiore al primo passo.
6. Restituisci $y$, l'estremo del prolungamento di $y_0$ lungo $x(t)$.
:::

Il pacchetto Go `continuation` esegue l'@alg:rsurf-continue. Per $F = y^2 - x$ e la circonferenza unitaria da $x = 1$ restituisce $-1$ da $y_0 = 1$, come nell'@ex:rsurf-sqrt-loop. Per $y^3 = x$ restituisce $e^{2 \pi i/3}$ dopo un giro e $1$ dopo tre giri. Per $y^2 = x^5 - 1$ scambia le due radici lungo tutti e due i lacci della @fig:rsurf-real-hyperelliptic.

::: check chk:rsurf-affine-curves
1. Dimostra che la curva $xy = 1$ è liscia, e che $x$ è una carta su tutta la curva. Quale superficie di Riemann è?
2. Trova i punti singolari di $y^2 = x^3 - 3x + 2$.
3. Su $y^2 = x^5 - 1$, calcola $dy/dx$ in $(2, \sqrt{31})$, e scrivi i primi termini di $x$ nella carta $y$ in $(1, 0)$.
:::
