---
title: Quozienti
source: content/G1-topology/03-subspaces-products-quotients/03-spq-quotients.md
source_hash: "98316c8f"
translator: agent
reviewed_by: ""
---

Una relazione di equivalenza $\sim$ su un insieme $X$ dà l'insieme quoziente $X/{\sim}$ delle sue classi e l'applicazione $q \colon X \to X/{\sim}$ che manda ogni punto nella sua classe (@def:quotient-set). Se $X$ è uno spazio, diamo a $X/{\sim}$ la topologia più fine per cui $q$ è continua.

::: definition def:spq-quotient (Topologia quoziente)
Sia $X$ uno spazio topologico con una relazione di equivalenza $\sim$, e sia $q \colon X \to X/{\sim}$ l'applicazione quoziente. La **topologia quoziente** su $X/{\sim}$ è la topologia finale di $q$: un insieme $V$ di classi è aperto esattamente quando $q^{-1}(V)$ è aperto in $X$.
:::

::: lean def:spq-quotient
:::

L'insieme $q^{-1}(V)$ è l'unione delle classi in $V$. Quindi un insieme aperto di $X/{\sim}$ è una famiglia di classi la cui unione è aperta in $X$. Spesso uno spazio $Y$ è già dato, con un'applicazione suriettiva su di esso, e vogliamo sapere se $Y$ è un quoziente di questo tipo.

::: definition def:spq-quotient-map (Applicazione quoziente)
Una suriezione $f \colon X \to Y$ tra spazi topologici è un'**applicazione quoziente** quando, per ogni $V \subseteq Y$, l'insieme $V$ è aperto in $Y$ esattamente quando $f^{-1}(V)$ è aperto in $X$.
:::

::: lean def:spq-quotient-map
:::

Un'applicazione quoziente è continua, e $Y$ ha la topologia finale di $f$. Se $f$ è un'applicazione quoziente e $x \sim x'$ significa $f(x) = f(x')$, la biiezione $X/{\sim} \to Y$ che manda la classe di $x$ in $f(x)$ è un omeomorfismo. Quindi $Y$ è il quoziente di $X$ rispetto alla relazione «stessa immagine». La topologia finale dà anche la proprietà universale, ora per le applicazioni che sono costanti sulle classi.

::: theorem thm:spq-quotient-universal (Applicazioni da un quoziente)
Sia $f \colon X \to Y$ un'applicazione quoziente, e sia $g \colon X \to Z$ continua e costante su ogni insieme $f^{-1}(y)$. Allora esiste un'unica applicazione $h \colon Y \to Z$ con $h \circ f = g$, e $h$ è continua. Se anche $g$ è un'applicazione quoziente, e $g(x) = g(x')$ esattamente quando $f(x) = f(x')$, allora $h$ è un omeomorfismo.
:::

::: lean thm:spq-quotient-universal
:::

L'@exr:spq-quotient-universal dimostra il teorema. Per usarlo servono criteri per riconoscere le applicazioni quoziente, e il prossimo basta in molti casi.

::: proposition prop:spq-closed-surjection (Suriezioni aperte o chiuse)
Una suriezione continua $f \colon X \to Y$ che è un'applicazione aperta o un'applicazione chiusa è un'applicazione quoziente.
:::

::: proof
Sia $f^{-1}(V)$ aperto. Poiché $f$ è suriettiva, $f(f^{-1}(V)) = V$. Se $f$ è aperta, $V$ è aperto. Se $f$ è chiusa, $f(X \setminus f^{-1}(V)) = Y \setminus V$ è chiuso, quindi di nuovo $V$ è aperto. Il viceversa vale perché $f$ è continua.
:::

::: lean prop:spq-closed-surjection
:::

In N3 un'applicazione continua da uno spazio metrico compatto $K$ in uno spazio metrico è chiusa. Un sottoinsieme chiuso di $K$ è compatto (@prop:cpt-closed-subset), la sua immagine è compatta (@thm:mcont-compact-image) e gli insiemi compatti sono chiusi (@prop:cpt-closed-bounded). Il Capitolo 5 dimostra lo stesso per gli spazi compatti in generale.

::: proposition prop:spq-circle (La circonferenza come quoziente)
Sia $\sim$ la relazione su $[0, 1]$ che incolla $0$ a $1$ e nient'altro. Allora $[0, 1]/{\sim}$ è omeomorfo alla circonferenza $S^1$.
:::

::: proof
L'applicazione $w(t) = (\cos 2\pi t, \sin 2\pi t)$ da $[0, 1]$ su $S^1$ è continua, e $w(t) = w(t')$ esattamente quando $t = t'$ oppure $\{ t, t' \} = \{ 0, 1 \}$. L'intervallo $[0, 1]$ è compatto (@thm:cpt-heine-borel), quindi $w$ è chiusa, cioè è un'applicazione quoziente per la @prop:spq-closed-surjection. Ora usa il @thm:spq-quotient-universal con $q$ e $w$.
:::

La stessa dimostrazione vale per il quadrato. Sia $\sim$ la relazione che incolla $(s, 0)$ a $(s, 1)$ e $(0, t)$ a $(1, t)$; allora i quattro angoli formano una sola classe. L'applicazione $(s, t) \mapsto (w(s), w(t))$ da $[0, 1]^2$ su $S^1 \times S^1 \subseteq \mathbb{R}^4$ è continua e chiusa, e incolla esattamente questi punti. Quindi $[0, 1]^2/{\sim}$ è omeomorfo a $S^1 \times S^1$. Questo è il toro $T^2$. Il toro nello spazio della @fig:spq-torus ne è un'altra copia, con la stessa dimostrazione e l'applicazione della figura.

::: figure fig:spq-torus {fig=g1-spq-torus width=0.95}
Il toro in due passi. (a) Incollando i lati $a$ del quadrato lo si arrotola in un tubo, con la cucitura $a$ in alto e le due circonferenze $b$ alle estremità. (b) Per incollare queste due circonferenze si piega il tubo, e viene il toro.
:::

Altri incollamenti dei lati di un quadrato danno altre superfici, come nella @fig:spq-gluing-words. Leggi i lati una volta intorno al quadrato: una parola sui lati, come $a b a^{-1} b^{-1}$, descrive l'incollamento. Una lettera indica una coppia di lati incollati in modo che le frecce coincidano, e l'esponente $-1$ indica una freccia che punta in senso contrario alla lettura. La parola $a b a^{-1} b$ dà la bottiglia di Klein e la parola $a b a b$ dà il piano proiettivo. Se si incollano solo due lati opposti, con un ribaltamento, si ottiene il nastro di Möbius della @fig:spq-mobius. Ha un solo lato e un solo bordo.

::: figure fig:spq-gluing-words {fig=g1-spq-gluing-words width=1}
Quattro quadrati con le loro parole sui lati, lette dall'angolo in basso a sinistra intorno al quadrato. I lati con la stessa lettera sono incollati in modo che le frecce coincidano; i lati grigi restano liberi. (a) Il toro, $a b a^{-1} b^{-1}$. (b) La bottiglia di Klein, $a b a^{-1} b$. (c) Il piano proiettivo, $a b a b$. (d) Il nastro di Möbius.
:::

::: figure fig:spq-mobius {fig=g1-spq-mobius width=0.6}
Il nastro di Möbius nello spazio. Il suo bordo, disegnato spesso, è un'unica circonferenza che fa due giri prima di chiudersi. La circonferenza sottile corre lungo il centro del nastro.
:::

Il nastro di Möbius e il toro stanno in $\mathbb{R}^3$. La bottiglia di Klein e il piano proiettivo non si immergono in $\mathbb{R}^3$, ma per dimostrarlo servono strumenti che vanno oltre questo volume. Tutti e due si immergono in $\mathbb{R}^4$.

Un secondo tipo di incollamento riduce un insieme intero a un punto. Per $A \subseteq X$, la relazione che mette tutti i punti di $A$ in una sola classe, e ogni altro punto in una classe a sé, dà lo spazio $X/A$. L'intervallo $[0, 1]/\{ 0, 1 \}$ è la circonferenza della @prop:spq-circle. Allo stesso modo il disco chiuso $D^2$ con la circonferenza del bordo ridotta a un punto è la sfera: l'applicazione
$$ g(r \cos\theta, r \sin\theta) = (\sin \pi r \cos\theta, \sin \pi r \sin\theta, -\cos \pi r) $$
manda $D^2$ su $S^2$, manda la circonferenza del bordo nel polo nord, ed è iniettiva sul disco aperto. È continua e chiusa, quindi $D^2/S^1 \cong S^2$ (@fig:spq-collapse).

::: figure fig:spq-collapse {fig=g1-spq-collapse width=0.85}
(a) Il disco chiuso $D^2$, con la circonferenza del bordo $S^1$ più spessa. (b) L'applicazione $g$ manda le circonferenze concentriche nei paralleli, e tutta la circonferenza del bordo nel polo nord $N$. Quindi $D^2/S^1$ è la sfera.
:::

I quozienti possono comportarsi male. Un quoziente di $\mathbb{R}$ può avere la topologia indiscreta (@exr:spq-r-mod-q), e il prodotto di due applicazioni quoziente può non essere un'applicazione quoziente. Anche un sottospazio di un quoziente può non avere la topologia quoziente. La proprietà universale vale in ogni caso, e il lavoro sta nel dimostrare che un'applicazione data è un'applicazione quoziente.

::: check chk:spq-quotients
1. Sia $f \colon \mathbb{R} \to \{ 0, 1 \}$ l'applicazione che manda $x$ in $0$ se $x < 0$ e in $1$ se $x \ge 0$. Trova la topologia su $\{ 0, 1 \}$ che rende $f$ un'applicazione quoziente.
2. Dimostra che la proiezione $p_1 \colon X \times Y \to X$ è un'applicazione quoziente quando $Y$ non è vuoto.
3. Quale spazio è $[0, 1]/[0, \tfrac12]$?
:::
