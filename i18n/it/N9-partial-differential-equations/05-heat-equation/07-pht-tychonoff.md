---
title: "L'esempio di Tychonoff"
source: content/N9-partial-differential-equations/05-heat-equation/07-pht-tychonoff.md
source_hash: "ee6bd818"
translator: agent
reviewed_by: ""
---

## Una barra che si scalda senza causa

Una barra ha temperatura $0$ ovunque nell'istante $0$, e nessuna sorgente. Ora scriviamo una soluzione che non è $0$ negli istanti successivi. Andrey Tychonoff la trovò nel 1935, ed è nota come **esempio di Tychonoff** [@tychonoff1935b]. Non contraddice il @thm:pht-growth, poiché cresce troppo rapidamente per $|x| \to \infty$.

L'idea è scambiare i ruoli di $x$ e $t$. Assegna la temperatura nel punto $x = 0$ per tutti gli istanti, con una funzione $\varphi(t)$, e poni $u_x(0, t) = 0$. Cerca una serie di potenze $u(x, t) = \sum_k c_k(t) x^k$. L'equazione $u_{xx} = u_t$ dà $(k + 2)(k + 1) c_{k+2} = c_k'$, e con $c_0 = \varphi$, $c_1 = 0$ si ottiene
$$ u(x, t) = \sum_{k=0}^\infty \frac{\varphi^{(k)}(t)}{(2k)!} \, x^{2k} . $$ {#eq:pht-tychonoff}
Vogliamo una funzione $\varphi$ che sia $0$ per $t \le 0$ e non $0$ negli istanti successivi. La funzione liscia
$$ \varphi(t) = e^{-1/t^2} \ \text{ per } t > 0 , \qquad \varphi(t) = 0 \ \text{ per } t \le 0 $$ {#eq:pht-flat}
va bene. Tutte le sue derivate in $0$ sono $0$ (@ex:tay-flat). Le sue derivate per $t > 0$ sono grandi, e la domanda è se la serie converga.

::: lemma lem:pht-flat-derivatives (Le derivate della funzione piatta) {lean="none: Mathlib has no Cauchy estimates for the derivatives of exp(-1/t^2) of all orders in this form"}
Per ogni $k \ge 0$ e $t > 0$,
$$ |\varphi^{(k)}(t)| \le k! \Big( \frac8t \Big)^k e^{-1/(2t^2)} \le k! \, 8^k \Big( \frac ke \Big)^{k/2} , $$ {#eq:pht-flat-bound}
dove l'ultimo fattore vale $1$ per $k = 0$.
:::

::: proof
Fissa $t > 0$. La funzione $z \mapsto e^{-1/z^2}$ è olomorfa per $z \ne 0$, e per $z > 0$ reale coincide con $\varphi$. Usiamo la stima di Cauchy sulla circonferenza $|z - t| = \frac t8$. Su questa circonferenza $z = t(1 + w)$ con $|w| = \frac18$, e
$$ \Big| \frac{1}{(1 + w)^2} - 1 \Big| = \frac{|2w + w^2|}{|1 + w|^2} \le \frac{\frac28 + \frac1{64}}{(\frac78)^2} = \frac{17}{49} < \frac12 . $$
Quindi la parte reale di $\frac{1}{(1+w)^2}$ è almeno $\frac12$, e la parte reale di $\frac{1}{z^2}$ è almeno $\frac{1}{2t^2}$. Quindi $|e^{-1/z^2}| \le e^{-1/(2t^2)}$ sulla circonferenza. Per il @thm:cif-estimates con raggio $\frac t8$ si ottiene la prima disuguaglianza.

Per la seconda poni $s = \frac1t$. La funzione $s^k e^{-s^2/2}$ per $s > 0$ raggiunge il massimo dove $ks^{k-1} = s^{k+1}$, cioè in $s = \sqrt k$. Il valore in quel punto è $k^{k/2} e^{-k/2}$.
:::

::: theorem thm:pht-tychonoff (L'esempio di Tychonoff) {lean="none: needs the bounds for the derivatives of the flat function and a series of them, which Mathlib does not have"}
Sia $\varphi$ la funzione dell'@eq:pht-flat. La serie dell'@eq:pht-tychonoff converge per ogni $(x, t) \in \mathbb{R}^2$, e la sua somma $u$ ha le seguenti proprietà.

1. $u$ ha derivate parziali continue di ogni ordine su $\mathbb{R}^2$, e $u_t = u_{xx}$.
2. $u(x, t) = 0$ per ogni $x$ e ogni $t \le 0$. Ma $u(0, t) = e^{-1/t^2} > 0$ per $t > 0$.
3. $|u(x, t)| \le \exp\big( \frac{8x^2}{t} - \frac{1}{2t^2} \big) \le e^{32x^4}$ per ogni $x$ e ogni $t > 0$.
4. Su $\mathbb{R} \times [0, T]$, per ogni $T > 0$, non esistono costanti $A, a$ tali che $|u(x, t)| \le A e^{a|x|^2}$.
:::

::: proof
Il piano. Il Passo 1 mostra che tutte le serie derivate convergono uniformemente su ogni striscia $|x| \le R$. Questo dà la parte 1. Le altre parti seguono dalla formula e dal lemma.

Passo 1. Sia $m_k = k! \, 8^k (\frac ke)^{k/2}$ la maggiorante dell'@eq:pht-flat-bound. Vale per ogni $t$ reale, poiché $\varphi^{(k)}(t) = 0$ per $t \le 0$. Deriva un termine $i$ volte rispetto a $t$ e $j$ volte rispetto a $x$. Il risultato è $0$ se $2k < j$, e altrimenti, per $|x| \le R$,
$$ \Big| \varphi^{(k+i)}(t) \, \frac{x^{2k - j}}{(2k - j)!} \Big| \le m_{k+i} \, \frac{R^{2k - j}}{(2k - j)!} . $$
Il secondo membro non dipende da $(x, t)$. Mostriamo con il criterio del rapporto che la sua somma su $k$ converge. Con $l = k + i \ge 1$,
$$ \frac{m_{l+1}}{m_l} = 8(l + 1) \, \sqrt{\frac{l + 1}{e}} \, \Big( 1 + \frac1l \Big)^{l/2} \le 8(l + 1)^{3/2} , $$
poiché $(1 + \frac1l)^l \le e$. Quindi il rapporto tra due maggioranti consecutive è al più
$$ \frac{8(k + i + 1)^{3/2} R^2}{(2k - j + 1)(2k - j + 2)} , $$
e questo tende a $0$ al crescere di $k$.

Per il criterio di Weierstrass (@thm:weierstrass-m-test) tutte queste serie convergono uniformemente su $[-R, R] \times \mathbb{R}$. I loro termini sono continui. Per il @thm:uniform-limit-derivative, applicato alle somme parziali in una variabile alla volta, la somma $u$ ha tutte le derivate parziali, che sono le somme delle serie derivate, e sono continue. Poiché $R$ è arbitrario, questo vale su $\mathbb{R}^2$. In particolare
$$ u_{xx} = \sum_{k=1}^\infty \varphi^{(k)}(t) \, \frac{x^{2k-2}}{(2k-2)!} = \sum_{k=0}^\infty \varphi^{(k+1)}(t) \, \frac{x^{2k}}{(2k)!} = u_t . $$

Parte 2. Per $t \le 0$ tutti i termini sono $0$. Per $x = 0$ resta solo il termine $k = 0$.

Parte 3. $(2k)! \ge (k!)^2$, poiché $\binom{2k}{k} \ge 1$. Quindi $\frac{k!}{(2k)!} \le \frac{1}{k!}$, e per il lemma
$$ |u(x, t)| \le e^{-1/(2t^2)} \sum_{k=0}^\infty \frac{1}{k!} \Big( \frac{8x^2}{t} \Big)^k = \exp\Big( \frac{8x^2}{t} - \frac{1}{2t^2} \Big) . $$
Come funzione di $s = \frac1t$, l'esponente $8x^2 s - \frac{s^2}{2}$ raggiunge il massimo $32x^4$ in $s = 8x^2$.

Parte 4. Se queste costanti esistessero, il @thm:pht-growth applicato a $u$ e a $-u$ darebbe $u = 0$ su $\mathbb{R} \times [0, T]$, e questo contraddice la parte 2.
:::

Quindi un problema di Cauchy su $\mathbb{R}$ che ha una soluzione ne ha infinite: se $u_1$ è una soluzione, allora $u_1 + bu$ è un'altra soluzione per ogni numero $b$.

L'esponente $4$ nella parte 3 non è il migliore. Tra le potenze di $|x|$, l'esponente $2$ è la soglia tra unicità e non unicità (@exr:pht-tychonoff-1935).

## Numeri

::: example ex:pht-tychonoff (La serie a un istante dato)
Prendi $t = 0.3$. Allora $u(0, t) = e^{-1/0.09} = 1.5 \cdot 10^{-5}$. I numeri della tabella sono somme parziali dell'@eq:pht-tychonoff, calcolate con $60$ cifre decimali, e l'ultima riga è la somma della serie.

| Termini fino a | $x = 3$ | $x = 4$ | $x = 5$ |
|---|---|---|---|
| $k = 5$ | $87.1$ | $1.31 \cdot 10^3$ | $1.12 \cdot 10^4$ |
| $k = 10$ | $290$ | $6.95 \cdot 10^4$ | $4.05 \cdot 10^6$ |
| $k = 20$ | $10.3$ | $4.76 \cdot 10^5$ | $7.09 \cdot 10^8$ |
| $k = 40$ | $3.60$ | $-71.2$ | $-7.68 \cdot 10^9$ |
| tutti | $3.60$ | $0.204$ | $0.729$ |

I termini hanno entrambi i segni e si cancellano quasi completamente. Per $x = 5$ il termine più grande è circa $2.7 \cdot 10^{11}$, e la somma è $0.729$. Quindi circa $12$ cifre si perdono nell'addizione, anche se ogni termine è esatto fino all'ultima cifra. La @fig:pht-tychonoff mostra le somme parziali.

All'istante $0.3$ la somma resta piccola. La crescita avviene in brevi scoppi a tempi piccoli. Il valore massimo di $u(x, t)$ per $0 < t \le 1$ è circa $23$ per $x = 3$, in $t = 0.16$, e circa $5 \cdot 10^3$ per $x = 4$, in $t = 0.084$.
:::

::: figure fig:pht-tychonoff {fig=n9-pht-tychonoff width=0.85}
Somme parziali dell'@eq:pht-tychonoff per $t = 0.3$ in funzione di $x$, con i termini fino a $k = 5$, $10$, $20$ e $40$ (linea sottile), e la somma della serie (linea spessa). La scala verticale è lineare da $-1$ a $1$ e logaritmica oltre, in entrambe le direzioni. Il punto in cui una curva sottile si stacca da quella spessa si sposta a destra man mano che si aggiungono termini.
:::

Da dove arriva il calore? Per $t$ piccolo la soluzione oscilla con forza lontano dall'origine, con zone calde e fredde affiancate, che per $t \to 0$ si allontanano all'infinito. Si può dire che il calore arrivi dall'infinito. Una barra reale è finita, quindi questa soluzione non ha significato per essa.

Anche un'altra condizione funziona. David Widder dimostrò nel 1944 che una soluzione $u \ge 0$ è determinata dal suo dato iniziale, senza alcuna condizione di crescita [@widder1944]. L'@exr:pht-widder guida alla dimostrazione.

::: check chk:pht-tychonoff
1. Dimostra che $u(x, t) = \sum_k \frac{\varphi^{(k)}(t)}{(2k)!} x^{2k}$ è un polinomio in $x$ e $t$ per $\varphi(t) = t^2$, e verifica l'equazione.
2. Per quale passo della dimostrazione è necessaria la maggiorazione dell'@eq:pht-flat-bound che non contiene $t$?
3. La funzione $v = u_x$ è anch'essa una soluzione con dato iniziale $0$. Quanto vale $v(0, t)$? È $v = 0$?
:::
