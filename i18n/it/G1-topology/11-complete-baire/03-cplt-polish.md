---
title: Spazi polacchi
source: content/G1-topology/11-complete-baire/03-cplt-polish.md
source_hash: "d4e900f5"
translator: agent
reviewed_by: ""
---

L'analisi e la probabilità lavorano in spazi come $\mathbb{R}^n$, l'insieme di Cantor e gli spazi di funzioni continue. Sono completi e hanno un sottoinsieme denso numerabile. La topologia di uno spazio di questo tipo è l'oggetto della teoria descrittiva degli insiemi.

::: definition def:cplt-polish (Spazio polacco)
Uno **spazio polacco** è uno spazio [[separable-space|separabile]] e completamente metrizzabile.
:::

::: lean def:cplt-polish
:::

Gli spazi $\mathbb{R}^n$, $[0, 1]$, l'insieme di Cantor e il cubo di Hilbert sono polacchi. Lo è anche $\mathbb{P}$, poiché un sottospazio di uno spazio metrico separabile è separabile. Un sottospazio chiuso o aperto di uno spazio polacco è polacco, e così ogni sottospazio $G_\delta$, per il @thm:cplt-alexandrov. Un prodotto numerabile di spazi polacchi è polacco (@exr:cplt-product-polish). Uno spazio polacco è secondo numerabile, per la @prop:metz-necessary. Lo spazio $\mathbb{Q}$ è separabile e non è polacco.

## Lo spazio delle successioni di numeri naturali

::: definition def:cplt-baire-sequence-space (Spazio di Baire delle successioni)
Lo **spazio di Baire delle successioni** è il prodotto $\mathcal{N} = \mathbb{N}^{\mathbb{N}}$ di una quantità numerabile di copie dello spazio discreto $\mathbb{N} = \{ 0, 1, 2, \dots \}$. I suoi punti sono le successioni $x = (x_0, x_1, x_2, \dots)$ di numeri naturali.
:::

::: lean def:cplt-baire-sequence-space
:::

La teoria descrittiva degli insiemi chiama $\mathcal{N}$ lo spazio di Baire. Noi aggiungiamo «delle successioni» per distinguerlo dagli spazi di Baire della @def:baire-space. Per una successione finita $s = (s_0, \dots, s_{k - 1})$, il *cilindro* $N_s$ è l'insieme degli $x \in \mathcal{N}$ che cominciano con $s$. I cilindri sono gli aperti della base della topologia prodotto, e sono anche chiusi: il complementare di $N_s$ è l'unione dei cilindri $N_t$ con $t$ di lunghezza $k$ e $t \ne s$. Le successioni finite formano un albero, e un punto di $\mathcal{N}$ è un ramo infinito dell'albero (@fig:cplt-opening).

Per $x \ne y$, sia $n$ il più piccolo indice con $x_n \ne y_n$ e poni $d(x, y) = 2^{-n}$; poni $d(x, x) = 0$. La palla di raggio $2^{-k}$ e centro $x$ è il cilindro $N_{(x_0, \dots, x_k)}$. Quindi $d$ è una metrica compatibile. È completa. Se $(x^{(m)})$ è una successione di Cauchy, allora per ogni $n$ le coordinate $x^{(m)}_n$ sono costanti per $m$ abbastanza grande, e la successione converge al punto formato da questi valori costanti. Le successioni che sono $0$ da un certo indice in poi formano un sottoinsieme denso numerabile. Quindi $\mathcal{N}$ è polacco.

I numeri irrazionali sembrano diversi, ma formano una copia di $\mathcal{N}$. Trattiamo gli irrazionali in $(0, 1)$, e l'@exr:cplt-irrationals-nn estende il risultato a $\mathbb{P}$. Ogni irrazionale $x \in (0, 1)$ ha un solo sviluppo in frazione continua
$$ x = \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{a_3 + \dotsb}}} $$
con interi $a_i \ge 1$, e ogni successione $(a_i)$ così dà un irrazionale $x$. Gli $a_i$ sono i *quozienti parziali* di $x$. L'algoritmo prende $a_1 = \lfloor 1/x \rfloor$ e continua con $1/x - a_1$.

::: theorem thm:cplt-nn-irrationals (Gli irrazionali e $\mathcal{N}$)
L'applicazione $\Phi \colon \mathcal{N} \to \mathbb{P} \cap (0, 1)$ che manda $x$ nel numero irrazionale con quozienti parziali $x_0 + 1, x_1 + 1, x_2 + 1, \dots$ è un omeomorfismo.
:::

::: proof
L'applicazione è una biiezione, perché lo sviluppo esiste ed è unico. I numeri con i primi quozienti parziali $a_1, \dots, a_k$ formano gli irrazionali di un intervallo aperto $I(a_1, \dots, a_k)$. Per $k = 1$ questo intervallo è $(1/(a_1 + 1), 1/a_1)$, e a ogni passo l'intervallo del quoziente successivo è un sottointervallo, nello stesso modo (@fig:cplt-continued-fraction). Quindi $\Phi$ manda ogni cilindro sugli irrazionali di un intervallo aperto, e $\Phi^{-1}$ è continua. Gli intervalli del $k$-esimo passo hanno lunghezza al massimo $2^{-(k - 1)}$, poiché i denominatori degli estremi crescono almeno come i numeri di Fibonacci. Quindi per $x$ e $\varepsilon > 0$ esiste un $k$ tale che $\Phi(N_{(x_0, \dots, x_k)})$ è contenuto nell'intervallo di centro $\Phi(x)$ e raggio $\varepsilon$, e $\Phi$ è continua.
:::

::: figure fig:cplt-continued-fraction {fig=g1-cplt-continued-fraction width=1.0}
Gli intervalli degli irrazionali in $(0, 1)$ con un dato primo quoziente parziale $a_1 = 1, 2, 3, \dots$: si accumulano in $0$. Sotto, il secondo quoziente parziale $a_2$ suddivide di nuovo l'intervallo con $a_1 = 2$. Questi intervalli sono le immagini dei cilindri di $\mathcal{N}$.
:::

Quindi gli irrazionali sono omeomorfi a $\mathcal{N}$. Ma lo spazio $\mathcal{N}$ è più di un esempio: c'è una sua applicazione continua su ogni spazio polacco.

::: theorem thm:cplt-polish-image (Gli spazi polacchi sono immagini di $\mathcal{N}$)
Ogni spazio polacco non vuoto $X$ è l'immagine di un'applicazione continua $f \colon \mathcal{N} \to X$.
:::

::: proof
Sia $d$ una metrica compatibile completa su $X$. Ogni insieme chiuso non vuoto $F$ di $X$ è, per ogni $\varepsilon > 0$, l'unione di una quantità numerabile di insiemi chiusi non vuoti di diametro al massimo $\varepsilon$. Prendi un sottoinsieme denso numerabile $\{ p_0, p_1, \dots \}$ di $F$, che esiste poiché $X$ è secondo numerabile, e gli insiemi $F \cap \overline{B}(p_i, \varepsilon/2)$.

Con questa osservazione scegli, per ogni successione finita $s$, un insieme chiuso non vuoto $F_s$. Sia $F_{()} = X$. Dato $F_s$ con $s$ di lunghezza $k$, poni $F_s = \bigcup_n F_{s n}$ con ogni $F_{s n}$ non vuoto, chiuso e di diametro al massimo $2^{-k}$; ripeti gli insiemi se l'unione ha un numero finito di termini. Per $x \in \mathcal{N}$ gli insiemi $F_{(x_0, \dots, x_k)}$ sono chiusi, non vuoti e uno dentro l'altro, e i loro diametri tendono a $0$. Per il @thm:cmpl-cantor-intersection hanno esattamente un punto comune $f(x)$ (@fig:cplt-polish-image).

Se $x$ e $y$ coincidono fino all'indice $k$, allora $f(x)$ e $f(y)$ appartengono a $F_{(x_0, \dots, x_k)}$, quindi $d(f(x), f(y)) \le 2^{-k}$. Quindi $f$ è continua. Sia $p \in X$. Scegli $n_0$ con $p \in F_{(n_0)}$, poi $n_1$ con $p \in F_{(n_0, n_1)}$, e così via. Allora $p = f(n_0, n_1, \dots)$, quindi $f$ è suriettiva.
:::

::: lean thm:cplt-polish-image
:::

::: figure fig:cplt-polish-image {fig=g1-cplt-polish-image width=0.95}
L'applicazione del @thm:cplt-polish-image. A sinistra, i cilindri $N_{(0)}, N_{(1)}, N_{(2)}$ di $\mathcal{N}$ e i cilindri $N_{(1, 0)}, N_{(1, 1)}, N_{(1, 2)}$ dentro $N_{(1)}$. A destra, uno spazio polacco ricoperto dagli insiemi chiusi $F_{(0)}, F_{(1)}, F_{(2)}$, che si incontrano, e da insiemi chiusi più piccoli dentro $F_{(1)}$. Ogni cilindro viene mandato nell'insieme chiuso con lo stesso indice.
:::

::: check chk:cplt-polish
1. In $\mathcal{N}$, quanto vale $d(x, y)$ per $x = (1, 2, 3, 0, 0, \dots)$ e $y = (1, 2, 4, 0, 0, \dots)$?
2. Il cilindro $N_{(2, 5)}$ è compatto? (Guarda i punti $(2, 5, m, 0, 0, \dots)$.)
3. Quali sono i primi due quozienti parziali di $x = 3/(7 + \sqrt{2})$? Suggerimento: calcola $1/x$.
:::
