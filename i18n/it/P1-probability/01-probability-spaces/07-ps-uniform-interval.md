---
title: La probabilità uniforme su un intervallo
source: content/P1-probability/01-probability-spaces/07-ps-uniform-interval.md
source_hash: "233d3690"
translator: agent
reviewed_by: ""
---

La lancetta di una ruota della fortuna si ferma in un punto $x$ di una circonferenza di lunghezza 1, che tagliamo e distendiamo sull'intervallo $[0, 1)$. Nessun punto è preferito. Qual è la probabilità che la lancetta si fermi in $[0.2, 0.5]$? La risposta naturale è la lunghezza $0.3$ dell'intervallo. Allo stesso modo, la probabilità di un'unione di intervalli separati dovrebbe essere la somma delle loro lunghezze, come nella @fig:ps-interval-lengths. Questa sezione costruisce uno spazio di probabilità con queste risposte.

::: figure fig:ps-interval-lengths (Lunghezza degli intervalli) {fig=p1-interval-lengths width=1.0}
Per un punto uniforme in $[0, 1]$, l'evento $[0.1, 0.3] \cup [0.55, 0.6] \cup [0.8, 0.95]$ ha probabilità $0.2 + 0.05 + 0.15 = 0.4$, la lunghezza totale dei tre intervalli.
:::

## La definizione e il teorema di esistenza

Prendi $\Omega = [0, 1]$ e la σ-algebra $\mathcal{B}([0, 1])$ dei boreliani, la σ-algebra generata dagli sottointervalli di $[0, 1]$, come nella @sec:ps-axioms.

::: definition def:uniform-interval (Probabilità uniforme su un intervallo)
La **probabilità uniforme** su $[0, 1]$ è una misura di probabilità $\mathbb{P}$ su $([0, 1], \mathcal{B}([0, 1]))$ tale che
$$ \mathbb{P}([c, d]) = d - c \quad \text{per ogni } 0 \le c \le d \le 1 . $$
Un punto $\omega$ scelto con questa probabilità è un punto uniforme in $[0, 1]$.
:::

::: lean def:uniform-interval
:::

La definizione chiede qualcosa che non abbiamo ancora costruito. Fissa i valori solo sugli intervalli, e un boreliano può essere molto più complicato di un'unione di intervalli. Una misura esiste ed è unica? Tutte e due le risposte sono sì.

::: theorem thm:uniform-interval-exists (Esistenza della probabilità uniforme)
Esiste una e una sola misura di probabilità $\mathbb{P}$ su $([0, 1], \mathcal{B}([0, 1]))$ con $\mathbb{P}([c, d]) = d - c$ per ogni $0 \le c \le d \le 1$.
:::

::: lean thm:uniform-interval-exists
:::

Qui non dimostriamo questo teorema. La dimostrazione richiede gli strumenti della teoria della misura, e il corso N6 la dà per intero. Costruisce la lunghezza di un insieme con ricoprimenti di una quantità numerabile di intervalli, e mostra che questa lunghezza è numerabilmente additiva sui boreliani. L'idea risale a Henri Lebesgue, nel 1902 [@lebesgue1902]. In questo volume usiamo il teorema come un fatto noto, come fanno molti libri di probabilità nei primi capitoli [@billingsley1995; @grimmett2020].

Lo stesso vale per qualsiasi intervallo $[a, b]$ con $a < b$: la probabilità uniforme su $[a, b]$ assegna all'intervallo $[c, d] \subseteq [a, b]$ la probabilità $(d - c)/(b - a)$. Nel piano, la probabilità uniforme sul quadrato unitario assegna a ogni rettangolo la sua area, ed è questo il modello del dardo della @sec:ps-beyond-finite.

## Conseguenze

Tutte le regole della @sec:ps-rules e della @sec:ps-continuity valgono per la probabilità uniforme, perché è una misura di probabilità. Danno i valori su molti insiemi che non sono intervalli.

::: proposition prop:ps-uniform-consequences (Punti e insiemi numerabili)
Sia $\mathbb{P}$ la probabilità uniforme su $[0, 1]$.

1. $\mathbb{P}(\{x\}) = 0$ per ogni $x \in [0, 1]$.
2. Per $0 \le c \le d \le 1$, gli intervalli $(c, d)$, $[c, d)$, $(c, d]$ e $[c, d]$ hanno tutti probabilità $d - c$.
3. Ogni insieme numerabile $C \subseteq [0, 1]$ ha $\mathbb{P}(C) = 0$. In particolare, $\mathbb{P}(\mathbb{Q} \cap [0, 1]) = 0$.
4. La probabilità di un'unione di un numero finito o numerabile di intervalli a due a due disgiunti è la somma delle loro lunghezze.
:::

::: proof
1. $\{x\} = [x, x]$, quindi $\mathbb{P}(\{x\}) = x - x = 0$.
2. Per esempio, $[c, d] = (c, d) \cup \{c\} \cup \{d\}$ per $c < d$, un'unione disgiunta. Per la parte 1 e l'additività finita, $\mathbb{P}((c, d)) = \mathbb{P}([c, d]) = d - c$. Gli intervalli semiaperti si trattano allo stesso modo.
3. Elenchiamo $C = \{x_1, x_2, \ldots\}$ senza ripetizioni. Allora $C$ è l'unione disgiunta degli insiemi $\{x_k\}$, e l'additività numerabile dà $\mathbb{P}(C) = \sum_k 0 = 0$. I razionali di $[0, 1]$ formano un insieme numerabile.
4. Questa è l'additività numerabile, con i valori della parte 2.
:::

::: lean prop:ps-uniform-consequences
:::

La parte 3 a prima vista sorprende. I razionali sono ovunque in $[0, 1]$: ogni intervallo, per breve che sia, ne contiene uno. Eppure un punto uniforme è razionale con probabilità 0. Gli irrazionali hanno probabilità 1.

::: example ex:ps-decimal-digits (Cifre decimali)
Scrivi un punto $\omega$ uniforme in $[0, 1)$ in forma decimale, $\omega = 0.d_1 d_2 d_3 \ldots$. L'evento «$d_1 = 7$» è l'intervallo $[0.7, 0.8)$, con probabilità $0.1$. L'evento «$d_1 = 7$ e $d_2 = 3$» è $[0.73, 0.74)$, con probabilità $0.01$. In generale ogni blocco di $n$ cifre date ha probabilità $10^{-n}$, quindi le cifre si comportano come lanci di un dado equilibrato con dieci facce.

Ora sia $F_n$ l'evento «nessun 7 tra le prime $n$ cifre». È un'unione di $9^n$ intervalli disgiunti di lunghezza $10^{-n}$, quindi $\mathbb{P}(F_n) = (9/10)^n$. Gli eventi $F_n$ decrescono verso «nessun 7 tra tutte le cifre». Per la continuità dall'alto, questo evento ha probabilità $\lim (9/10)^n = 0$. Quindi un punto uniforme ha un 7 nelle sue cifre decimali con probabilità 1.
:::

Un controesempio: non esiste una probabilità uniforme su tutto $\mathbb{R}$. Supponi che $\mathbb{P}$ sia una probabilità sui boreliani di $\mathbb{R}$ che assegna a tutti gli intervalli $[n, n + 1)$, $n \in \mathbb{Z}$, la stessa probabilità $c$. Questi intervalli sono una quantità numerabile, disgiunti e con unione $\mathbb{R}$, quindi $1 = \sum_{n \in \mathbb{Z}} c$, che è $0$ o $\infty$. È di nuovo l'argomento usato per $\mathbb{N}$ della @sec:ps-discrete.

## L'ago di Buffon

Nel 1777 Georges-Louis Leclerc, conte di Buffon, pose una domanda su un ago [@buffon1777]. Un pavimento ha linee parallele a distanza $d$ l'una dall'altra. Un ago di lunghezza $\ell \le d$ cade sul pavimento a caso. Qual è la probabilità che attraversi una linea? La @fig:ps-buffon (a) mostra alcuni aghi; quelli in colore attraversano una linea.

::: figure fig:ps-buffon (L'ago di Buffon) {fig=p1-geometric-probability width=1.0}
L'ago di Buffon con $d = 2$ e $\ell = 1$. (a) Aghi gettati su linee alla distanza $d$; gli aghi in colore attraversano una linea. (b) Un ago come punto $(\theta, x)$ del rettangolo $[0, \frac{\pi}{2}] \times [0, \frac{d}{2}]$; l'ago attraversa una linea esattamente quando il punto sta nella regione in grigio sotto la curva $x = \frac{\ell}{2} \sin\theta$.
:::

Costruiamo il modello in tre passi, come in un esempio svolto.

Passo 1: lo spazio campionario. Due numeri fissano la posizione dell'ago rispetto alle linee. Il primo è la distanza $x$ dal centro dell'ago alla linea più vicina, con $0 \le x \le \frac{d}{2}$. Il secondo è l'angolo acuto $\theta$ tra l'ago e le linee, con $0 \le \theta \le \frac{\pi}{2}$. Quindi $\Omega = [0, \frac{\pi}{2}] \times [0, \frac{d}{2}]$.

Passo 2: la probabilità. «A caso» significa che nessuna posizione e nessuna direzione è preferita. Quindi prendiamo la probabilità uniforme sul rettangolo $\Omega$: la probabilità di una regione è la sua area divisa per l'area $\frac{\pi d}{4}$ di $\Omega$.

Passo 3: l'evento. La metà dell'ago dalla parte della linea più vicina raggiunge la distanza $\frac{\ell}{2} \sin\theta$ dal suo centro, misurata in direzione perpendicolare alle linee. Quindi l'ago attraversa la linea esattamente quando $x \le \frac{\ell}{2} \sin\theta$. È la regione in grigio della @fig:ps-buffon (b).

L'area della regione è $\int_0^{\pi/2} \frac{\ell}{2} \sin\theta \, d\theta = \frac{\ell}{2}$, per l'integrale del corso di analisi. Quindi la probabilità di un attraversamento è
$$ \frac{\ell / 2}{\pi d / 4} = \frac{2 \ell}{\pi d} . $$
L'@exr:ps-buffon ti chiede di verificare ogni passaggio. Per $\ell = 1$ e $d = 2$ la probabilità è $\frac{1}{\pi} \approx 0.318$. La formula contiene $\pi$, quindi un conteggio degli attraversamenti dà una stima di $\pi$: se $h$ su $n$ aghi attraversano, allora $\frac{h}{n} \approx \frac{2\ell}{\pi d}$, e $\pi \approx \frac{2 \ell n}{d h}$.

::: algorithm alg:buffon (L'ago di Buffon per simulazione)
1. dato un conteggio $n$, una lunghezza $\ell$ e una distanza $d \ge \ell$
2. poni $h = 0$
3. ripeti $n$ volte
4. | estrai $x$ uniforme in $[0, d/2]$ e un angolo $\theta$ uniforme in $[0, \pi/2]$
5. | se $x \le \frac{\ell}{2} \sin\theta$, poni $h = h + 1$
6. restituisci la stima $2 \ell n / (d h)$ di $\pi$
:::

::: lean alg:buffon
:::

La funzione Go qui sotto esegue il ciclo dell'@alg:buffon. Non usa $\pi$ per estrarre l'angolo: estrae un punto del quadrato unitario finché il punto non cade nel quarto di disco, e l'angolo di quel punto è uniforme. Quindi il programma dà una stima onesta di $\pi$ che usa solo gli aghi.

```go file=examples/P1/buffon/buffon.go region=drop
for i := 0; i < n; i++ {
    x := d / 2 * rng.Float64() // distance of the centre to the nearest line
    s := Direction(rng)        // sine of the angle with the lines
    if Crosses(x, s, l) {
        hits++
    }
}
```

Con $\ell = 1$, $d = 2$ e un seme fisso, il programma dà questi conteggi.

| aghi $n$ | attraversamenti $h$ | stima di $\pi$ |
| --- | --- | --- |
| 100 | 38 | 2.6316 |
| 1000 | 335 | 2.9851 |
| 10000 | 3200 | 3.1250 |
| 100000 | 31909 | 3.1339 |
| 1000000 | 318748 | 3.1373 |

Le stime si avvicinano a $\pi = 3.14159\ldots$, ma lentamente. Un milione di aghi dà solo due cifre decimali corrette. Il Capitolo 11 spiega perché: l'errore di una stima di questo tipo decresce come $1/\sqrt{n}$.

::: pitfall pit:ps-uniform-which (Uniforme in quali coordinate?)
«A caso» deve dire quale grandezza è uniforme. Nel modello di Buffon, l'angolo $\theta$ è uniforme. Se prendessimo invece $\sin\theta$ uniforme in $[0, 1]$, otterremmo un modello diverso, e una risposta diversa: la probabilità di un attraversamento sarebbe $\frac{\ell}{2d}$, non $\frac{2\ell}{\pi d}$. Solo un esperimento può dire quale modello descrive bene un ago reale, e per un ago reale è quello con l'angolo uniforme.
:::

::: check chk:ps-uniform-interval
1. Per un punto uniforme in $[0, 1]$, trova la probabilità di $[0, \frac13] \cup (\frac12, \frac34)$ e dell'insieme dei punti la cui prima cifra decimale è dispari.
2. Un punto è uniforme in $[2, 6]$. Trova la probabilità che stia in $[3, 3.5] \cup \{5\}$.
3. Nel modello di Buffon con $\ell = d$, qual è la probabilità di un attraversamento? È più o meno di $\frac12$?
:::
