---
title: Lunghezza, angolo e prodotto scalare
source: content/A1-linear-algebra/01-vectors/04-dot-length-angle.md
source_hash: "d6c21dcc"
translator: agent
reviewed_by: ""
---

Quanto è lungo il vettore $(3, 4)$? È l'ipotenusa di un triangolo rettangolo con cateti 3 e 4, quindi per il teorema di Pitagora la sua lunghezza è $\sqrt{3^2 + 4^2} = 5$. Nello spazio usiamo il teorema due volte. Il vettore $\mathbf{a} = (1, 2, 2)$ nella @fig:arrow-in-space è la diagonale di una scatola con spigoli 1, 2 e 2. La diagonale della base della scatola ha quadrato $1^2 + 2^2 = 5$ e forma un angolo retto con lo spigolo verticale. Quindi la lunghezza di $\mathbf{a}$ è $\sqrt{5 + 2^2} = 3$.

::: figure fig:arrow-in-space {fig=a1-arrow-in-space width=0.6}
Il vettore $\mathbf{a} = (1, 2, 2)$ è la diagonale di una scatola con spigoli 1, 2 e 2. Le linee tratteggiate mostrano la base della scatola, un rettangolo con lati 1 e 2, la diagonale della base e lo spigolo verticale 2 fino alla punta di $\mathbf{a}$. Due applicazioni del teorema di Pitagora danno la sua lunghezza 3.
:::

In ogni caso il quadrato della lunghezza è la somma dei quadrati delle componenti. Quella somma è il caso $\mathbf{u} = \mathbf{v}$ di un prodotto tra due vettori, l'argomento di questa sezione.

::: definition def:dot-product (Prodotto scalare)
Siano $\mathbf{u} = (u_1, \dots, u_n)$ e $\mathbf{v} = (v_1, \dots, v_n)$ vettori in $\mathbb{R}^n$. Il loro **prodotto scalare** è il numero
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2 + \dots + u_n v_n . $$
:::

Per $\mathbf{u} = (2, 1)$ e $\mathbf{v} = (1, 3)$ si ottiene $\mathbf{u} \cdot \mathbf{v} = 2 + 3 = 5$. Per $(1, 2, 2)$ e $(2, 1, 2)$ si ottiene $2 + 2 + 4 = 8$. Il prodotto scalare di due vettori è un numero, non un vettore.

::: proposition prop:dot-product-rules (Proprietà del prodotto scalare)
Siano $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ vettori in $\mathbb{R}^n$ e sia $c$ un numero reale. Allora:

1. $\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w} = \mathbf{u} \cdot \mathbf{w} + \mathbf{v} \cdot \mathbf{w}$ e $(c\mathbf{u}) \cdot \mathbf{v} = c(\mathbf{u} \cdot \mathbf{v})$;
3. $\mathbf{v} \cdot \mathbf{v} \geq 0$, e $\mathbf{v} \cdot \mathbf{v} = 0$ esattamente quando $\mathbf{v} = \mathbf{0}$.
:::

::: proof
La proprietà 1 vale perché $u_i v_i = v_i u_i$ per ogni $i$. Per la proprietà 2, $(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w} = \sum_i (u_i + v_i) w_i = \sum_i u_i w_i + \sum_i v_i w_i$, e $(c\mathbf{u}) \cdot \mathbf{v} = \sum_i c u_i v_i = c \sum_i u_i v_i$. Per la proprietà 3, $\mathbf{v} \cdot \mathbf{v} = v_1^2 + \dots + v_n^2$ è una somma di quadrati, quindi è almeno 0. Una somma di numeri tutti almeno 0 è 0 solo quando ciascuno di essi è 0, e $v_i^2 = 0$ solo quando $v_i = 0$. Quindi $\mathbf{v} \cdot \mathbf{v} = 0$ esattamente quando ogni componente di $\mathbf{v}$ è 0.
:::

Per le proprietà 1 e 2 il prodotto scalare è lineare in ciascuna delle sue due posizioni. In particolare, per ogni coppia di vettori $\mathbf{u}$ e $\mathbf{v}$,
$$ (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} + \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} + 2\, \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{v} , $$ {#eq:expand-square}
lo stesso schema di $(a + b)^2 = a^2 + 2ab + b^2$ per i numeri.

## Lunghezza

::: definition def:length (Lunghezza)
La **lunghezza** di un vettore $\mathbf{v}$ in $\mathbb{R}^n$ è il numero $\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}} = \sqrt{v_1^2 + \dots + v_n^2}$. Un vettore di lunghezza 1 è un **versore**.
:::

La radice quadrata esiste perché $\mathbf{v} \cdot \mathbf{v} \geq 0$. In $\mathbb{R}^2$ e $\mathbb{R}^3$ la lunghezza è quella della freccia, per il calcolo all'inizio di questa sezione. In $\mathbb{R}^n$ non c'è una freccia da misurare, e la definizione dà il significato della parola.

::: proposition prop:length-rules (Proprietà della lunghezza)
Sia $\mathbf{v}$ un vettore in $\mathbb{R}^n$ e sia $c$ un numero reale. Allora $\lVert c\mathbf{v} \rVert = |c| \, \lVert \mathbf{v} \rVert$, e $\lVert \mathbf{v} \rVert = 0$ esattamente quando $\mathbf{v} = \mathbf{0}$.
:::

::: proof
Per la @prop:dot-product-rules, $(c\mathbf{v}) \cdot (c\mathbf{v}) = c^2 (\mathbf{v} \cdot \mathbf{v})$. Estraiamo le radici quadrate: $\sqrt{c^2} = |c|$, quindi $\lVert c\mathbf{v} \rVert = |c| \, \lVert \mathbf{v} \rVert$. La seconda affermazione è la proprietà 3 della @prop:dot-product-rules, poiché $\sqrt{x} = 0$ esattamente quando $x = 0$.
:::

Se $\mathbf{v} \neq \mathbf{0}$, allora $\mathbf{v} / \lVert \mathbf{v} \rVert$ è un versore nella direzione di $\mathbf{v}$, per la prima proprietà con $c = 1 / \lVert \mathbf{v} \rVert$. Per $\mathbf{v} = (3, 4)$ si ottiene $(\tfrac35, \tfrac45)$. I vettori della base canonica $\mathbf{e}_i$ della @sec:linear-combinations sono versori.

## Vettori ortogonali e l'ombra

::: definition def:orthogonal (Vettori ortogonali)
Due vettori $\mathbf{u}$ e $\mathbf{v}$ in $\mathbb{R}^n$ sono **ortogonali** quando $\mathbf{u} \cdot \mathbf{v} = 0$.
:::

La parola significa «ad angolo retto», e l'enunciato seguente mostra perché la definizione corrisponde a questa immagine: per i vettori ortogonali vale il teorema di Pitagora.

::: proposition prop:pythagoras (Pitagora per i vettori)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori ortogonali in $\mathbb{R}^n$. Allora $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$.
:::

::: proof
Per l'@eq:expand-square, $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2$, e il termine centrale è 0.
:::

Il vettore nullo è ortogonale a ogni vettore. I vettori $(2, 1)$ e $(-1, 2)$ sono ortogonali, poiché $-2 + 2 = 0$; lo stesso vale per $(1, 1, 0)$ e $(1, -1, 5)$.

Ora prendi due vettori non ortogonali, $\mathbf{u} = (4, 2)$ e $\mathbf{v} = (1, 3)$, come nella @fig:dot-shadow. Illumina la retta di $\mathbf{u}$ con una luce perpendicolare a essa. L'ombra di $\mathbf{v}$ è un vettore $\mathbf{p} = t\mathbf{u}$ su quella retta, e la parte $\mathbf{v} - \mathbf{p}$ tolta dalla luce deve essere ortogonale a $\mathbf{u}$. Questa condizione determina $t$:
$$ \mathbf{u} \cdot (\mathbf{v} - t\mathbf{u}) = 0 \quad\Longleftrightarrow\quad t = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{u} \cdot \mathbf{u}} . $$
Qui $\mathbf{u} \cdot \mathbf{v} = 4 + 6 = 10$ e $\mathbf{u} \cdot \mathbf{u} = 20$, quindi $t = \tfrac12$ e $\mathbf{p} = (2, 1)$. La parte tolta è $\mathbf{v} - \mathbf{p} = (-1, 2)$, e $\mathbf{u} \cdot (-1, 2) = -4 + 4 = 0$. Il vettore $\mathbf{p}$ è la [proiezione]{.idx} di $\mathbf{v}$ sulla retta di $\mathbf{u}$.

::: figure fig:dot-shadow {fig=a1-dot-projection width=0.7}
Il prodotto scalare come ombra. La proiezione $\mathbf{p} = (2, 1)$ di $\mathbf{v} = (1, 3)$ sulla retta di $\mathbf{u} = (4, 2)$ ha lunghezza $\sqrt5$, e $\mathbf{u} \cdot \mathbf{v} = 10 = \lVert \mathbf{u} \rVert \cdot \sqrt5$: la lunghezza di $\mathbf{u}$ moltiplicata per la lunghezza dell'ombra.
:::

La figura mostra che cosa misura il prodotto scalare. La lunghezza di $\mathbf{u}$ è $\sqrt{20}$, la lunghezza dell'ombra è $\lVert \mathbf{p} \rVert = \sqrt5$, e il loro prodotto è $\sqrt{100} = 10 = \mathbf{u} \cdot \mathbf{v}$. In generale $\mathbf{u} \cdot \mathbf{v}$ è la lunghezza di $\mathbf{u}$ moltiplicata per la lunghezza dell'ombra di $\mathbf{v}$ su $\mathbf{u}$. Il prodotto prende il segno meno quando l'ombra ha verso opposto a $\mathbf{u}$.

## La disuguaglianza di Cauchy-Schwarz

Un'ombra non è mai più lunga dell'oggetto che la proietta. Nel linguaggio dei vettori questo diventa una disuguaglianza tra il prodotto scalare e le due lunghezze, e vale in $\mathbb{R}^n$ per ogni $n$.

::: theorem thm:cauchy-schwarz (Disuguaglianza di Cauchy-Schwarz)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori in $\mathbb{R}^n$. Allora
$$ |\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert , $$
e l'uguaglianza vale esattamente quando uno dei due vettori è un multiplo scalare dell'altro.
:::

::: proof
Se $\mathbf{u} = \mathbf{0}$, entrambi i membri sono 0, e $\mathbf{u} = 0\mathbf{v}$ è un multiplo di $\mathbf{v}$; quindi l'affermazione vale. Sia $\mathbf{u} \neq \mathbf{0}$. Poniamo $t = (\mathbf{u} \cdot \mathbf{v}) / (\mathbf{u} \cdot \mathbf{u})$, $\mathbf{p} = t\mathbf{u}$ e $\mathbf{r} = \mathbf{v} - \mathbf{p}$. Allora $\mathbf{u} \cdot \mathbf{r} = \mathbf{u} \cdot \mathbf{v} - t\, \mathbf{u} \cdot \mathbf{u} = 0$, quindi $\mathbf{p} \cdot \mathbf{r} = t\, (\mathbf{u} \cdot \mathbf{r}) = 0$. Per la @prop:pythagoras applicata a $\mathbf{v} = \mathbf{p} + \mathbf{r}$,
$$ \lVert \mathbf{v} \rVert^2 = \lVert \mathbf{p} \rVert^2 + \lVert \mathbf{r} \rVert^2 \geq \lVert \mathbf{p} \rVert^2 = t^2 \lVert \mathbf{u} \rVert^2 = \frac{(\mathbf{u} \cdot \mathbf{v})^2}{\lVert \mathbf{u} \rVert^2} . $$
Moltiplichiamo per $\lVert \mathbf{u} \rVert^2$ ed estraiamo le radici quadrate: otteniamo $|\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$.

L'uguaglianza vale esattamente quando $\lVert \mathbf{r} \rVert = 0$, cioè quando $\mathbf{v} = t\mathbf{u}$. Quindi se vale l'uguaglianza, $\mathbf{v}$ è un multiplo di $\mathbf{u}$. Viceversa, supponiamo che un vettore sia un multiplo dell'altro. Se $\mathbf{v} = c\mathbf{u}$, allora $|\mathbf{u} \cdot \mathbf{v}| = |c| \, \lVert \mathbf{u} \rVert^2 = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ per la @prop:length-rules. Se $\mathbf{u} = c\mathbf{v}$ con $\mathbf{u} \neq \mathbf{0}$, allora $c \neq 0$ e $\mathbf{v} = c^{-1}\mathbf{u}$, che è il caso precedente.
:::

La @fig:cauchy-schwarz mostra i due casi della dimostrazione. Quando $\mathbf{v}$ non sta sulla retta di $\mathbf{u}$, la parte tolta $\mathbf{r}$ non è nulla e l'ombra è più corta di $\mathbf{v}$. Quando $\mathbf{v}$ sta sulla retta, l'ombra è $\mathbf{v}$ stesso.

::: figure fig:cauchy-schwarz {fig=a1-cauchy-schwarz width=0.9}
I due casi della disuguaglianza di Cauchy-Schwarz per $\mathbf{u} = (3, 1)$. In (a) $\mathbf{v}$ non sta sulla retta di $\mathbf{u}$, e la proiezione $\mathbf{p}$ (il segmento colorato) è più corta di $\mathbf{v}$: la disuguaglianza è stretta. In (b) $\mathbf{v}$ sta sulla retta di $\mathbf{u}$, quindi $\mathbf{p} = \mathbf{v}$ e vale l'uguaglianza.
:::

Lean verifica questo teorema nella libreria math3-lean, e il riquadro qui sotto mostra l'enunciato verificato. È il primo riquadro di questo tipo del volume. L'appendice «Come leggere Lean» spiega come leggerlo; puoi saltare tutti questi riquadri senza perdere nulla del resto del testo.

::: lean thm:cauchy-schwarz
:::

## L'angolo tra due vettori

In un triangolo con lati $a$ e $b$ e angolo $\theta$ compreso tra loro, il terzo lato $c$ soddisfa il teorema del coseno $c^2 = a^2 + b^2 - 2ab\cos\theta$. Applicalo al triangolo della @fig:angle-cosine, con lati $\mathbf{u}$, $\mathbf{v}$ e $\mathbf{u} - \mathbf{v}$. Per l'@eq:expand-square con $-\mathbf{v}$ al posto di $\mathbf{v}$,
$$ \lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 . $$
Confronta le due formule: $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$. Nel piano e nello spazio questo è un fatto che riguarda i triangoli. In $\mathbb{R}^n$ rovesciamo il discorso e lo usiamo per definire l'angolo.

::: figure fig:angle-cosine {fig=a1-angle-cosine width=0.65}
Il triangolo con lati $\mathbf{u} = (4, 1)$, $\mathbf{v} = (1, 3)$ e $\mathbf{u} - \mathbf{v}$, di lunghezze $a$, $b$ e $c$. Il teorema del coseno $c^2 = a^2 + b^2 - 2ab\cos\theta$ su questo triangolo dà $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$.
:::

::: definition def:angle (Angolo)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori in $\mathbb{R}^n$, entrambi diversi da $\mathbf{0}$. L'**angolo** tra i due vettori è il numero $\theta$ con $0 \leq \theta \leq \pi$ tale che
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert} . $$
:::

La definizione richiede il @thm:cauchy-schwarz: il quoziente sta tra $-1$ e $1$, quindi esiste uno e un solo $\theta$ di questo tipo. L'angolo è $\pi/2$ esattamente quando $\mathbf{u} \cdot \mathbf{v} = 0$, quindi per vettori diversi da $\mathbf{0}$, «ortogonali» significa «con angolo $\pi/2$». L'angolo è 0 quando $\mathbf{v}$ è un multiplo positivo di $\mathbf{u}$, e $\pi$ quando è un multiplo negativo.

::: example ex:angles (Due angoli)
Per $\mathbf{u} = (2, 1)$ e $\mathbf{v} = (1, 3)$: $\mathbf{u} \cdot \mathbf{v} = 5$, $\lVert \mathbf{u} \rVert = \sqrt5$ e $\lVert \mathbf{v} \rVert = \sqrt{10}$, quindi $\cos\theta = 5 / \sqrt{50} = 1/\sqrt2$ e $\theta = \pi/4$, cioè 45 gradi. Per il triangolo della @fig:angle-cosine, $\cos\theta = 7 / \sqrt{170} \approx 0.537$ e $\theta \approx 57.5$ gradi.
:::

## La disuguaglianza triangolare

Un lato di un triangolo non è mai più lungo del percorso lungo gli altri due. Nella @fig:triangle-inequality, il percorso è prima $\mathbf{u}$, poi $\mathbf{v}$, e il terzo lato è $\mathbf{u} + \mathbf{v}$.

::: figure fig:triangle-inequality {fig=a1-triangle-inequality width=0.6}
La disuguaglianza triangolare: il vettore $\mathbf{u} + \mathbf{v}$ non è mai più lungo del percorso $\mathbf{u}$ seguito da $\mathbf{v}$. Le due lunghezze sono uguali solo quando $\mathbf{u}$ e $\mathbf{v}$ hanno la stessa direzione e lo stesso verso.
:::

::: theorem thm:triangle-inequality (Disuguaglianza triangolare)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori in $\mathbb{R}^n$. Allora $\lVert \mathbf{u} + \mathbf{v} \rVert \leq \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$.
:::

::: proof
Per l'@eq:expand-square e il @thm:cauchy-schwarz,
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 \leq \lVert \mathbf{u} \rVert^2 + 2 \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = \left( \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert \right)^2 . $$
Sia $\lVert \mathbf{u} + \mathbf{v} \rVert$ sia $\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ sono maggiori o uguali a 0, quindi possiamo estrarre le radici quadrate e la disuguaglianza si conserva.
:::

Lo stesso sviluppo dà un'altra identità, che confronta le due diagonali di un parallelogramma con i suoi lati, come nella @fig:parallelogram-law.

::: proposition prop:parallelogram-law (Legge del parallelogramma)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori in $\mathbb{R}^n$. Allora
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2 . $$
:::

::: proof
Sommiamo lo sviluppo di $\lVert \mathbf{u} + \mathbf{v} \rVert^2$ dato dall'@eq:expand-square con lo sviluppo di $\lVert \mathbf{u} - \mathbf{v} \rVert^2$ qui sopra. I termini $2\, \mathbf{u} \cdot \mathbf{v}$ e $-2\, \mathbf{u} \cdot \mathbf{v}$ si annullano.
:::

::: figure fig:parallelogram-law {fig=a1-parallelogram-law width=0.65}
La legge del parallelogramma. La somma dei quadrati delle due diagonali $\mathbf{u} + \mathbf{v}$ e $\mathbf{u} - \mathbf{v}$ è uguale alla somma dei quadrati dei quattro lati.
:::

::: pitfall
La lunghezza di una somma non è la somma delle lunghezze. Per $\mathbf{u} = (3, 0)$ e $\mathbf{v} = (0, 4)$, $\lVert \mathbf{u} + \mathbf{v} \rVert = 5$, ma $\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert = 7$. L'@exr:triangle-equality-case chiede quando i due numeri sono uguali.
:::

::: pitfall
La formula dell'angolo richiede che tutti e due i vettori siano diversi da $\mathbf{0}$. Il vettore nullo non ha direzione e non forma un angolo con nessun vettore, anche se è ortogonale a tutti.
:::

::: check chk:dot-product
1. Calcola $(1, -2, 2) \cdot (3, 0, 4)$ e le lunghezze di entrambi i vettori.
2. Trova il versore nella direzione di $(1, -2, 2)$.
3. Trova l'angolo tra $(1, 0)$ e $(-1, 1)$.
4. Per quali $h$ i vettori $(h, 2)$ e $(3, -6)$ sono ortogonali?
:::
