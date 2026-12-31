---
title: Funzioni di una variabile aleatoria
source: content/P1-probability/03-random-variables/06-rv-transformations.md
source_hash: "a7317723"
translator: agent
reviewed_by: ""
---

Un negozio misura la lunghezza $X$ di un pezzo in centimetri, e il rapporto la scrive in millimetri, come $10X$. Un fisico conosce la velocità $V$ di una particella e vuole la sua energia $\frac12 m V^2$. In tutti e due i casi una nuova variabile aleatoria $Y = g(X)$ nasce da una vecchia, e vogliamo la distribuzione di $Y$ a partire da quella di $X$.

## La nuova variabile è una variabile aleatoria

La prima domanda è se $g(X)$ sia una variabile aleatoria. Ponendo $Y = g(X)$, l'evento $\{Y \le y\}$ è $\{X \in B\}$ con $B = g^{-1}((-\infty, y])$, l'[[preimage|controimmagine]] di una semiretta. Basta quindi che ogni $B$ di questo tipo sia un insieme su cui $\mathbb{P}(X \in B)$ abbia senso.

::: proposition prop:rv-function-of-rv (Funzioni di una variabile aleatoria)
Sia $X$ una variabile aleatoria e $g : \mathbb{R} \to \mathbb{R}$. Se $g$ è continua, o monotona, allora $g(X)$ è una variabile aleatoria.
:::

::: proof
La [[composition|composizione]] $g \circ X$ è una funzione su $\Omega$. Per la @prop:rv-halflines basta mostrare che $\{g(X) \le y\}$ è un evento per ogni $y$. Sia $B = g^{-1}((-\infty, y])$, così che $\{g(X) \le y\} = X^{-1}(B)$. Poiché $X$ è una variabile aleatoria, $X^{-1}(B)$ è un evento ogni volta che $B$ è un boreliano.

Se $g$ è non decrescente e $x \in B$, allora ogni $x' < x$ soddisfa $g(x') \le g(x) \le y$, quindi $x' \in B$. Quindi $B$ è un intervallo illimitato a sinistra, oppure $\emptyset$, oppure $\mathbb{R}$. Per una $g$ non crescente lo stesso ragionamento dà un intervallo illimitato a destra. Gli intervalli sono boreliani.

Se $g$ è continua, il complementare $U = g^{-1}((y, \infty))$ di $B$ è un aperto, e ogni sottoinsieme aperto di $\mathbb{R}$ è un'unione numerabile di intervalli aperti con estremi razionali. Quindi $U$ è un boreliano, e quindi lo è anche $B$.
:::

::: lean prop:rv-function-of-rv
:::

Una funzione continua tranne in un numero finito di punti, come la parte intera $\lfloor x \rfloor$, dà comunque una variabile aleatoria: si spezza $\mathbb{R}$ in un numero finito di intervalli e si usa il ragionamento su ognuno.

## Prima le funzioni di ripartizione

Il metodo sicuro trova $F_Y$ dalla definizione: si scrive $\{Y \le y\}$ come un evento in $X$ e se ne calcola la probabilità. Il caso più semplice è una funzione lineare.

::: example ex:rv-linear (Un cambio lineare di scala)
Sia $Y = aX + b$ con $a > 0$. Allora $\{Y \le y\} = \{X \le \frac{y - b}{a}\}$, quindi
$$ F_Y(y) = F_X\left(\frac{y - b}{a}\right) . $$
Se $X$ ha una densità continua $f_X$, allora per la regola della catena per la [[derivative|derivata]], $f_Y(y) = \frac{1}{a} f_X\left(\frac{y - b}{a}\right)$. Per il pezzo misurato in centimetri, $Y = 10X$ ha densità $\frac{1}{10} f_X(\frac{y}{10})$: il grafico è dieci volte più largo e dieci volte più basso, quindi l'area resta 1.
:::

Per $a < 0$ la disuguaglianza si inverte: $\{Y \le y\} = \{X \ge \frac{y - b}{a}\}$, e l'@exr:rv-linear-density chiede $F_Y$ e $f_Y$ in quel caso.

::: example ex:rv-square (Il quadrato di un punto uniforme)
Sia $X$ uniforme su $[-1, 1]$, con densità $\frac12$ su questo intervallo, e sia $Y = X^2$. Per $0 < y \le 1$,
$$ F_Y(y) = \mathbb{P}(-\sqrt{y} \le X \le \sqrt{y}) = \frac{2\sqrt{y}}{2} = \sqrt{y} . $$
Quindi $F_Y = 0$ su $(-\infty, 0]$, $F_Y(y) = \sqrt{y}$ su $[0, 1]$ e $F_Y = 1$ su $[1, \infty)$. Questa funzione è continua con derivata continua tranne in 0 e 1, quindi per la @prop:rv-density-facts
$$ f_Y(y) = \frac{1}{2\sqrt{y}} \qquad \text{per } 0 < y < 1 , $$
e $f_Y = 0$ altrove. La @fig:rv-density-transform mostra il perché: due pezzi dell'asse $x$ vanno nello stesso pezzo dell'asse $y$, e vicino a $y = 0$ la funzione schiaccia un pezzo lungo in uno corto.
:::

::: figure fig:rv-density-transform {fig=p1-density-transform width=1.0}
Il quadrato $Y = X^2$ di un punto $X$ uniforme su $[-1, 1]$. (a) La densità $f_X = \frac12$ su $[-1, 1]$, con l'insieme $\{X^2 \le \frac14\} = \{-\frac12 \le X \le \frac12\}$ in grigio. (b) La funzione $x \mapsto x^2$ manda tutte e due le metà in grigio su $[0, \frac14]$. (c) La densità $f_Y(y) = \frac{1}{2\sqrt y}$, con la stessa probabilità $\frac12$ in grigio su $[0, \frac14]$.
:::

## La formula del cambio di variabile

Quando $g$ è strettamente monotona e regolare, il metodo della funzione di ripartizione dà una formula valida per tutti i casi.

::: theorem thm:density-transform (Densità di una funzione monotona)
Supponi che $X$ abbia una densità $f_X$ nulla fuori da un intervallo aperto $I$ e continua su $I$. Supponi che $g : I \to \mathbb{R}$ abbia derivata continua con $g'(x) \neq 0$ per ogni $x \in I$. Sia $J = g(I)$ e sia $h : J \to I$ la [[inverse-function|funzione inversa]] di $g$. Allora $Y = g(X)$ ha densità
$$ f_Y(y) = f_X(h(y)) \, \lvert h'(y) \rvert \qquad \text{per } y \in J , $$
e $f_Y(y) = 0$ per $y \notin J$.
:::

::: proof
Poiché $g'$ è continua e non è mai nulla sull'intervallo $I$, ha sempre lo stesso segno, per il teorema dei valori intermedi (N1, Capitolo 5). Quindi $g$ è strettamente monotona e [[injective|iniettiva]], $J$ è un intervallo aperto e $h$ ha derivata continua $h'(y) = 1 / g'(h(y))$ (N1, Capitolo 7).

Sia $g$ crescente, e fissa $y \in J$ e un punto $c \in I$. Allora $\{Y \le y\} = \{X \le h(y)\}$, quindi
$$ F_Y(y) = \mathbb{P}(X \le c) + \int_c^{h(y)} f_X(x) \, dx = \mathbb{P}(X \le c) + \int_{g(c)}^{y} f_X(h(s)) \, h'(s) \, ds , $$
per la sostituzione $x = h(s)$ (N1, Capitolo 12). La funzione integranda è continua su $J$, quindi $F_Y$ ha derivata $f_X(h(y)) h'(y)$ su $J$, per il teorema fondamentale. Sotto $J$, $F_Y = 0$, e sopra $J$, $F_Y = 1$.

Se $g$ è decrescente, $\{Y \le y\} = \{X \ge h(y)\}$, e gli stessi passaggi danno la derivata $-f_X(h(y)) h'(y)$, con $h' < 0$. In tutti e due i casi la derivata è $f_X(h(y)) \lvert h'(y) \rvert$.

La funzione $F_Y$ è continua su $\mathbb{R}$: dentro $J$ è derivabile, e in un estremo di $J$ tende a 0 o a 1 per la continuità della probabilità. Ha derivata continua tranne al più in due estremi di $J$, quindi per il viceversa della @prop:rv-density-facts questa derivata è una densità di $Y$.
:::

::: lean thm:density-transform
:::

Il fattore $\lvert h'(y) \rvert$ è il fattore di allungamento della funzione. Dove $g$ schiaccia un intervallo lungo in uno corto, la stessa probabilità si concentra su una lunghezza minore, quindi la densità cresce. Una buona verifica di un risultato è che il suo integrale dia 1.

::: example ex:rv-exponential-from-uniform (Un esempio svolto: esponenziale da uniforme)
Sia $U$ uniforme su $(0, 1)$, sia $\lambda > 0$ e sia $Y = -\frac{1}{\lambda} \ln U$. Trova la distribuzione di $Y$.

Qui $I = (0, 1)$ e $g(u) = -\frac{1}{\lambda} \ln u$ ha $g'(u) = -\frac{1}{\lambda u} < 0$. Manda $I$ su $J = (0, \infty)$, con inversa $h(y) = e^{-\lambda y}$ e $h'(y) = -\lambda e^{-\lambda y}$. Per il @thm:density-transform, per $y > 0$,
$$ f_Y(y) = 1 \cdot \lvert -\lambda e^{-\lambda y} \rvert = \lambda e^{-\lambda y} , $$
e $f_Y = 0$ per $y \le 0$. Quindi $Y$ ha la distribuzione esponenziale di parametro $\lambda$. Un calcolatore che genera numeri uniformi può quindi generare numeri esponenziali, e la @sec:rv-quantiles trasforma questa idea in un metodo generale.
:::

## Variabili aleatorie discrete

Per una $X$ discreta non c'è derivata da calcolare, e il metodo è più breve. Se $X$ assume i valori $x_1, x_2, \ldots$, allora $Y = g(X)$ assume i valori $g(x_k)$, e
$$ p_Y(y) = \sum_{k \,:\, g(x_k) = y} p_X(x_k) . $$
Per esempio, se $X$ è uniforme su $\{-2, -1, 0, 1, 2\}$, allora $X^2$ ha $p(0) = \frac15$, $p(1) = \frac25$ e $p(4) = \frac25$. Quando più valori di $X$ hanno la stessa immagine, le loro probabilità si sommano.

::: pitfall pit:rv-transform-branches (Dimenticare l'allungamento, o il secondo ramo)
Una risposta sbagliata comune per $Y = X^2$ qui sopra è $f_Y(y) = f_X(\sqrt y) = \frac12$. Dimentica due cose. Il fattore $\lvert h'(y) \rvert = \frac{1}{2\sqrt{y}}$ manca, e manca anche il ramo $x = -\sqrt{y}$. Il @thm:density-transform vale solo per una $g$ iniettiva. Per qualsiasi altra $g$, torna a $F_Y$, oppure spezza il dominio in pezzi su cui $g$ è monotona e somma i risultati.
:::

::: check chk:rv-transformations
1. Sia $X$ uniforme su $[0, 1]$. Trova la densità di $Y = 3X + 2$.
2. Sia $X$ esponenziale di parametro 1. Trova la funzione di ripartizione di $\sqrt{X}$.
3. Supponi che $X$ assuma i valori $-1, 0, 1, 2$ con probabilità $0.1, 0.2, 0.3, 0.4$. Trova la funzione di massa di $\lvert X \rvert$.
:::
