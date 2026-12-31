---
title: Funzioni a molti valori
source: content/G6-riemann-surfaces/01-riemann-surfaces/01-rsurf-many-valued.md
source_hash: "c5e6ccc9"
translator: agent
reviewed_by: ""
---

In N5 abbiamo prolungato le funzioni olomorfe lungo cammini e abbiamo trovato che il risultato può dipendere dal cammino. Questa sezione trasforma quel difetto in una superficie. Lo facciamo per $\sqrt{z}$ e $\log z$, e poi diamo un nome alle superfici che ricorrono nel volume.

## I due fogli della radice quadrata

Scrivi $z = r e^{i \theta}$ con $r > 0$. Vicino a $z = 1$ il ramo principale $f_0(z) = \sqrt{r} \, e^{i \theta / 2}$, con $|\theta| < \pi/2$, è olomorfo sul disco $D_0 = D(1, 1)$. Quindi $(f_0, D_0)$ è un [[function-element|elemento di funzione]] (@def:gz-function-element).

::: example ex:rsurf-sqrt-loop (La radice quadrata attorno alla circonferenza)
Sia $\gamma(t) = e^{2 \pi i t}$ per $0 \le t \le 1$. Copri la circonferenza con i dischi $D_j = D(e^{2 \pi i j/8}, 1)$ per $j = 0, \dots, 8$, e poni $f_j(z) = \sqrt{r} \, e^{i \theta / 2}$ su $D_j$ con $\theta$ scelto entro $\pi/2$ da $2 \pi j / 8$. Ogni $f_{j+1}$ coincide con $f_j$ su $D_j \cap D_{j+1}$, quindi questo è un [[continuation-along-path|prolungamento lungo il cammino]] $\gamma$ (@def:gz-continuation-path). Su $D_8 = D_0$ l'angolo varia vicino a $2\pi$, quindi $f_8 = e^{i \pi} f_0 = -f_0$.
:::

Quindi un giro attorno a $0$ cambia il segno di $\sqrt{z}$, e nessun ramo continuo di $\sqrt{z}$ esiste su $\mathbb{C} \setminus \{ 0 \}$. Sul piano tagliato $\mathbb{C} \setminus [0, \infty)$ ci sono due rami,
$$ f_{\pm}(r e^{i \theta}) = \pm \sqrt{r} \, e^{i \theta / 2} , \qquad 0 < \theta < 2 \pi . $$ {#eq:rsurf-two-branches}
Per $\theta \to 0$ il ramo $f_+$ tende a $\sqrt{r}$, e per $\theta \to 2 \pi$ tende a $-\sqrt{r}$, il limite di $f_-$ dall'alto del taglio. Prendi due copie del piano tagliato, i fogli, una per ogni ramo. Incolla il bordo inferiore del taglio sul foglio di $f_+$ al bordo superiore sul foglio di $f_-$, e gli altri due bordi tra loro. Aggiungi un punto sopra $0$. Un punto che attraversa il taglio passa all'altro foglio, e il valore del ramo cambia in modo continuo. Questa è la superficie della @fig:rsurf-opening.

I fogli incollati hanno una descrizione più breve. Sia
$$ X = \{ (z, w) \in \mathbb{C}^2 : w^2 = z \} , \qquad p(z, w) = z , \qquad q(z, w) = w . $$
L'applicazione $q \colon X \to \mathbb{C}$ è un omeomorfismo, con inversa $w \mapsto (w^2, w)$. Su $X$ la funzione $q$ è a valore singolo, e $q^2 = p$, quindi $q$ è la radice quadrata distesa su $X$. Sopra ogni $z \neq 0$ l'applicazione $p$ ha due punti, $(z, \pm w)$. Lontano dal punto sopra $0$, $p$ è l'applicazione $w \mapsto w^2$ da $\mathbb{C} \setminus \{ 0 \}$ in sé, un [[covering-map|rivestimento]] a due fogli (@def:covr-covering). I semipiani $\operatorname{Im} w > 0$ e $\operatorname{Im} w < 0$ sono i due fogli sopra il piano tagliato. Quindi la superficie di $\sqrt{z}$ è una copia del piano $w$, disegnata sopra il piano $z$ con $z = w^2$.

## L'elicoide del logaritmo

La stessa costruzione funziona per $\log z$. Il prolungamento lungo $\gamma$ aggiunge $2 \pi i$ a ogni ramo, quindi i rami sul piano tagliato sono $\operatorname{Log}_0 z + 2 \pi i k$ per $k \in \mathbb{Z}$, con $\operatorname{Log}_0(r e^{i\theta}) = \ln r + i \theta$ e $0 < \theta < 2\pi$. Prendi infiniti fogli, e incolla il bordo inferiore del foglio $k$ al bordo superiore del foglio $k + 1$. Il risultato è la superficie
$$ Y = \{ (z, w) \in \mathbb{C}^2 : e^w = z \} , $$
che l'applicazione $(z, w) \mapsto w$ porta omeomorficamente su $\mathbb{C}$. La proiezione $(z, w) \mapsto z$ diventa $\exp \colon \mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$, un rivestimento la cui fibra sopra $z$ è una classe laterale $w + 2 \pi i \mathbb{Z}$. La @fig:rsurf-log-helix disegna $Y$ nello spazio con l'altezza $\operatorname{Im} w$, l'angolo di $z$ contato senza riduzione. I fogli si impilano come i piani di un parcheggio.

::: figure fig:rsurf-log-helix {fig=g6-rsurf-log-helix width=0.6}
La superficie di $\log z$ sopra la corona circolare $\frac{1}{4} \le |z| \le 1$, disegnata come i punti $(\operatorname{Re} z, \operatorname{Im} z, \operatorname{Im} w)$ con $e^w = z$ e $-2\pi \le \operatorname{Im} w \le 4\pi$. È un elicoide. Un giro attorno a $0$ sale di $2 \pi$, e nessun giro riporta al foglio di partenza. La curva colorata è un cammino che compie un giro attorno a $0$ e sale di un piano.
:::

## Che cosa il prolungamento vede e che cosa non vede

Per $\sqrt{z}$ e $\log z$, contano solo i giri di un laccio attorno a $0$. Il [[monodromy-theorem|teorema di monodromia]] (@thm:gz-monodromy) dice che i prolungamenti lungo cammini omotopi con estremi fissi danno lo stesso elemento alla fine. La regione $\mathbb{C} \setminus \{ 0 \}$ non è semplicemente connessa, e un laccio con base in $1$ è omotopo a $\gamma^n$, dove $n$ è il suo numero di avvolgimento attorno a $0$. Quindi il prolungamento lungo un laccio moltiplica $\sqrt{z}$ per $(-1)^n$ e aggiunge $2 \pi i n$ a $\log z$. Ogni funzione a molti valori di questo capitolo ha un insieme finito di punti, i punti di diramazione, attorno ai quali i suoi valori si permutano. La Sezione 1.6 incontra le funzioni $y(x)$ definite da un'equazione polinomiale $F(x, y) = 0$, e il Capitolo 2 conta i punti di diramazione di queste funzioni.

Riemann costruì queste superfici nella sua tesi del 1851 [@riemann1851]. Distese una funzione a molti valori su fogli sopra il piano, uniti lungo tagli che terminano nei punti di diramazione, e studiò la funzione sulla superficie. Nel 1857 usò le superfici delle funzioni algebriche per studiarne gli integrali [@riemann1857]. Weyl diede la definizione per carte nel suo libro del 1913 [@weyl1913]. Lì la superficie viene prima, senza nessuna funzione, e i fogli sopra il piano sono un modo di descriverla. La Sezione 1.2 dà la definizione di Weyl.

## Le superfici guida e il piano del volume

Cinque superfici di Riemann ricorrono in questo volume. La prima è la sfera di Riemann $\mathbb{P}^1$ della Sezione 1.3, di genere $0$. La seconda è un toro $\mathbb{C}/\Lambda$, di genere $1$. La terza è la superficie di $y^2 = x^5 - 1$, la superficie della funzione $\sqrt{x^5 - 1}$ chiusa all'infinito, che ha genere $2$. La quarta è la quartica di Klein $x^3 y + y^3 z + z^3 x = 0$ nel piano proiettivo, di genere $3$. La quinta è la famiglia delle curve di Fermat $x^d + y^d = z^d$, di genere $(d - 1)(d - 2)/2$. La Sezione 1.8 definisce il genere e lo calcola per le prime due. Il Capitolo 2 lo calcola per le altre, mediante la formula di Riemann-Hurwitz.

La Parte I del volume, i Capitoli 1 e 2, costruisce le superfici e le applicazioni tra loro. La Parte II, i Capitoli 3-6, studia le forme differenziali su una superficie, dimostra che una superficie compatta ha molte funzioni meromorfe, e dimostra il teorema di Riemann-Roch. La Parte III, i Capitoli 7 e 8, costruisce la jacobiana di una superficie compatta e mostra che la superficie è una curva algebrica. La Parte IV, i Capitoli 9 e 10, dimostra il teorema di uniformizzazione e studia le superfici che sono quozienti del disco.

::: check chk:rsurf-many-valued
1. Dimostra che il prolungamento di $z^{1/3}$ una volta attorno a $0$ lo moltiplica per $e^{2 \pi i/3}$, e che dopo tre giri ritorna uguale.
2. Descrivi la superficie $\{ (z, w) : w^3 = z \}$, e dimostra che $(z, w) \mapsto w$ è un omeomorfismo su $\mathbb{C}$.
3. Un laccio con base in $1$ gira due volte attorno a $0$. Che cosa fa il prolungamento lungo di esso su $\sqrt{z}$ e su $\log z$?
:::
