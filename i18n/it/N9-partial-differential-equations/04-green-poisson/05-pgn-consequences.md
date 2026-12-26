---
title: Che cosa dà la formula
source: content/N9-partial-differential-equations/04-green-poisson/05-pgn-consequences.md
source_hash: "9f3d2d1d"
translator: agent
reviewed_by: ""
---

## La disuguaglianza di Harnack con le costanti migliori

Il @thm:plp-harnack confronta i valori di una funzione armonica positiva. La formula di Poisson dà le costanti migliori per una palla.

::: proposition prop:pgn-harnack (Disuguaglianza di Harnack in una palla) {lean="none: needs the Poisson formula for a ball in R^n, which Mathlib does not have"}
Sia $u \ge 0$ armonica su $B(a, R)$ in $\mathbb{R}^n$ e sia $|x - a| = \rho < R$. Allora
$$ \frac{R^{n-2} (R - \rho)}{(R + \rho)^{n-1}} \, u(a) \le u(x) \le \frac{R^{n-2} (R + \rho)}{(R - \rho)^{n-1}} \, u(a) . $$ {#eq:pgn-harnack}
Per ogni $\rho$ esistono funzioni armoniche positive per cui vale l'uguaglianza a sinistra, e altre per cui vale a destra.
:::

::: proof
Sia $a = 0$ e $\rho < r < R$. La funzione $u$ è armonica su un intorno aperto di $\bar B(0, r)$, quindi è l'integrale di Poisson dei suoi valori su $\partial B(0, r)$. Per $|y| = r$ vale $r - \rho \le |x - y| \le r + \rho$, e quindi
$$ \frac{(r - \rho)(r + \rho)}{n\omega_n r (r + \rho)^n} \le K(x, y) \le \frac{(r - \rho)(r + \rho)}{n\omega_n r (r - \rho)^n} . $$
Moltiplica per $u(y) \ge 0$ e integra. L'integrale di $u$ sulla sfera è $n\omega_n r^{n-1} u(0)$, per la proprietà del valor medio. Si ottiene l'@eq:pgn-harnack con $r$ al posto di $R$. Sia $r \to R$.

Per l'uguaglianza prendi $u(x) = K(x, y)$ con $|y| = R$ fissato. Per la parte 1 della dimostrazione del @thm:pgn-poisson-ball è armonica e positiva su $B(0, R)$. Per $x = \frac{\rho}{R} y$ la distanza è $|x - y| = R - \rho$, e così si ottiene il secondo membro. Per $x = -\frac{\rho}{R} y$ si ottiene il primo membro.
:::

Per $n = 2$ le costanti sono $\frac{R - \rho}{R + \rho}$ e $\frac{R + \rho}{R - \rho}$, come in N5 (@thm:harm-harnack). In $\mathbb{R}^3$, a metà strada verso il bordo, con $\rho = \frac{R}{2}$, sono $\frac29$ e $6$. In dimensioni elevate le maggiorazioni sono più deboli. Per $n = 10$ e $\rho = \frac{R}{2}$ la costante superiore è $\frac32 \cdot 2^9 = 768$.

## Riflessione

::: proposition prop:pgn-reflection (Principio di riflessione in $\mathbb{R}^n$) {lean="none: needs the converse of the mean value property in R^n, which Mathlib does not have"}
Sia $W$ un aperto di $\mathbb{R}^n$ simmetrico rispetto a $x \mapsto x^*$, la riflessione rispetto al piano $x_n = 0$. Sia $W^+$ la sua parte con $x_n > 0$ e $I$ la sua parte con $x_n = 0$. Sia $v$ continua su $W^+ \cup I$, armonica su $W^+$ e $0$ su $I$. Allora la funzione
$$ V(x) = v(x) \ \text{ su } W^+ \cup I , \qquad V(x) = -v(x^*) \ \text{ per } x \in W , \ x_n < 0 , $$ {#eq:pgn-reflection}
È armonica su $W$.
:::

::: proof
La funzione $V$ è continua, poiché $v = 0$ su $I$. Per $x_n < 0$ è armonica per la @prop:plp-rotation. Sia $a \in I$ e $\bar B(a, r) \subset W$. Per il @thm:pgn-dirichlet-ball esiste una funzione $h$, continua su $\bar B(a, r)$ e armonica all'interno, con $h = V$ sulla sfera. La funzione $-h(x^*)$ è anch'essa armonica e sulla sfera coincide con $-V(x^*) = V(x)$. Per l'unicità $-h(x^*) = h(x)$. In particolare $h = 0$ dove $x_n = 0$.

Quindi sul bordo della metà superiore della palla $h$ e $V$ coincidono: sulla parte sferica per la scelta di $h$, e sulla parte piatta perché entrambe valgono $0$. Entrambe sono armoniche all'interno, e l'unicità sulla semipalla dà $h = V$ lì. Per la metà inferiore vale lo stesso. Quindi $V = h$ è armonica in un intorno di $a$.
:::

In particolare $v$ è liscia fino alla parte piatta $I$ del bordo.

## La trasformata di Kelvin

L'applicazione $x \mapsto \frac{x}{|x|^2}$ è l'inversione rispetto alla sfera unitaria. Scambia l'interno della sfera privato di $0$ con l'esterno. Nel piano è conforme a meno di una riflessione, quindi $u\big( \frac{x}{|x|^2} \big)$ è armonica se lo è $u$. Per $n \ge 3$ serve un fattore.

::: definition def:pgn-kelvin (Trasformata di Kelvin)
Sia $u$ una funzione su un aperto $U \subseteq \mathbb{R}^n \setminus \{0\}$ e sia $U^\circ$ l'insieme degli $x \ne 0$ tali che $\frac{x}{|x|^2} \in U$. La **trasformata di Kelvin** di $u$ è la funzione
$$ \mathcal{K}u(x) = |x|^{2 - n} \, u\Big( \frac{x}{|x|^2} \Big) , \qquad x \in U^\circ . $$ {#eq:pgn-kelvin}
:::

::: lean def:pgn-kelvin
:::

::: proposition prop:pgn-kelvin (Il laplaciano di una trasformata di Kelvin)
Se $u$ è di classe $C^2$ su $U$, allora su $U^\circ$
$$ \Delta(\mathcal{K}u)(x) = |x|^{-n-2} \, (\Delta u)\Big( \frac{x}{|x|^2} \Big) . $$ {#eq:pgn-kelvin-laplacian}
Quindi $\mathcal{K}u$ è armonica se e solo se $u$ è armonica. Inoltre $\mathcal{K}(\mathcal{K}u) = u$.
:::

::: lean prop:pgn-kelvin
:::

La dimostrazione è l'oggetto dell'@exr:pgn-kelvin. Per esempio, la trasformata di Kelvin della costante $1$ è $|x|^{2-n}$. La trasformata di $x_1$ è $\frac{x_1}{|x|^n}$, che a meno di un fattore è una derivata di $\Phi$. Ogni polinomio armonico omogeneo di grado $k$ dà così una funzione armonica che decade come $|x|^{2-n-k}$.

## L'esterno di una sfera

Sia $n \ge 3$ e sia $g$ continua sulla sfera $|y| = r$. Cerchiamo una funzione armonica su $|x| > r$ con valori al bordo $g$. Senza una condizione all'infinito la soluzione non è unica, perché $1 - \big( \frac{r}{|x|} \big)^{n-2}$ è armonica e vale $0$ sulla sfera. La condizione è
$$ u(x) \to 0 \qquad \text{per } |x| \to \infty . $$ {#eq:pgn-decay}
La trasformata di Kelvin porta l'esterno nella palla privata di $0$, e un calcolo mostra che la soluzione è
$$ u(x) = \frac{|x|^2 - r^2}{n\omega_n r} \int_{|y| = r} \frac{g(y)}{|x - y|^n} \, dS(y) , \qquad |x| > r . $$ {#eq:pgn-exterior}
È cambiato solo il segno di $r^2 - |x|^2$. L'@exr:pgn-exterior-ball lo dimostra per $n = 3$. Per $|x|$ grande la soluzione è circa $\frac{r}{|x|}$ volte il valor medio di $g$, per $n = 3$.

Nel piano la condizione di decadimento è sbagliata. Per $g = 1$ nessuna soluzione tende a $0$: una funzione armonica limitata su $|x| > r$ ha un limite all'infinito, e la media su ogni circonferenza resta la stessa. Per $n = 2$ si chiede che $u$ sia limitata. Allora esiste una e una sola soluzione (@exr:plp-exterior), data dalla stessa formula, e il suo limite all'infinito è la media di $g$. La differenza dipende da $\Phi$: per $n \ge 3$ è limitata all'infinito, mentre per $n = 2$ non lo è.

::: example ex:pgn-conducting-sphere (Una carica puntiforme e una sfera conduttrice)
Una sfera conduttrice di raggio $r$ in $\mathbb{R}^3$ ha potenziale $0$. Una carica $q$ si trova in un punto $a$ esterno, con $|a| = d > r$. Lo stesso calcolo fatto per la palla dà l'immagine: la carica $-\frac{qr}{d}$ in $\tilde a = \frac{r^2}{d^2} a$, dentro la sfera. All'esterno della sfera il potenziale è
$$ u(x) = \frac{q}{4\pi} \Big( \frac{1}{|x - a|} - \frac{r}{d} \, \frac{1}{|x - \tilde a|} \Big) . $$ {#eq:pgn-conducting-sphere}
Vale $0$ sulla sfera per l'@eq:pgn-ratio e tende a $0$ all'infinito. Il flusso di $-\nabla u$ attraverso la sfera mostra che la sfera porta carica totale $-\frac{qr}{d}$.

Ora supponi che la sfera sia isolata, con una carica totale $Q$ assegnata. Il suo potenziale è allora una costante incognita. Aggiungi al centro la carica $Q + \frac{qr}{d}$: il potenziale resta costante sulla sfera, e la carica totale diventa $Q$. La forza su $q$ è $q$ volte il campo delle due cariche nella sfera. Per $r = 1$, $d = 2$ e $q = 1$ sono $Q + \frac12$ alla distanza $2$ e $-\frac12$ alla distanza $\frac32$. Quindi la forza che allontana dalla sfera è
$$ \frac{1}{4\pi} \Big( \frac{Q + \frac12}{4} - \frac{\frac12}{(3/2)^2} \Big) = \frac{1}{4\pi} \Big( \frac{Q}{4} - \frac{7}{72} \Big) . $$
È negativa per $Q < \frac{7}{18}$. Quindi una sfera con una piccola carica positiva attira una carica puntiforme positiva che le è abbastanza vicina.
:::

::: check chk:pgn-consequences
1. Una funzione armonica positiva su $B(0, 2) \subset \mathbb{R}^3$ vale $1$ in $0$. Tra quali numeri sta sulla sfera $|x| = 1$?
2. Sia $v$ armonica per $x_n > 0$ e continua per $x_n \ge 0$, con $v = 0$ sul piano e $|v(x)| \le 1 + |x|$. Quanto vale $v$?
3. Trova la funzione armonica su $|x| > 1$ in $\mathbb{R}^3$ che vale $y_3$ sulla sfera unitaria e tende a $0$ all'infinito.
:::
