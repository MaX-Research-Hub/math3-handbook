---
title: Pullback e pushout
source: content/F6-category-theory/05-limits/03-lim-pullbacks.md
source_hash: "04fc8da9"
translator: agent
reviewed_by: ""
---

Un prodotto di $X$ e $Y$ prende tutte le coppie. Spesso si vogliono solo le coppie che concordano in qualche punto: i punti $x$ e $y$ con $f(x) = g(y)$ per due applicazioni $f \colon X \to Z$ e $g \colon Y \to Z$. Questo è un pullback. Il suo duale incolla due oggetti lungo un terzo e dà le somme wedge e gli spazi di attaccamento di G1.

## Pullback

::: definition def:lim-pullback (Pullback e pushout)
Siano $f \colon X \to Z$ e $g \colon Y \to Z$ morfismi di una categoria. Un **quadrato di pullback** di $f$ e $g$ è un oggetto $P$ con morfismi $p_1 \colon P \to X$ e $p_2 \colon P \to Y$ tali che $f \circ p_1 = g \circ p_2$, per i quali vale quanto segue. Per ogni $T$ con morfismi $a \colon T \to X$ e $b \colon T \to Y$ con $f \circ a = g \circ b$, esiste esattamente un $u \colon T \to P$ con $p_1 \circ u = a$ e $p_2 \circ u = b$.

Dualmente, siano $f \colon A \to B$ e $g \colon A \to C$. Un **quadrato di pushout** di $f$ e $g$ è un oggetto $S$ con morfismi $j_1 \colon B \to S$ e $j_2 \colon C \to S$ tali che $j_1 \circ f = j_2 \circ g$. Inoltre, ogni coppia $b \colon B \to T$, $c \colon C \to T$ con $b \circ f = c \circ g$ deve fattorizzarsi come $b = v \circ j_1$ e $c = v \circ j_2$ per un unico $v \colon S \to T$.
:::

::: lean def:lim-pullback
:::

Scriviamo $X \times_Z Y$ per l'oggetto $P$, e lo chiamiamo prodotto fibrato di $f$ e $g$. Scriviamo $B \sqcup_A C$ per l'oggetto $S$. In un disegno, un piccolo segno d'angolo in $P$ indica che il quadrato è un pullback. La @fig:lim-pullback disegna il quadrato e un prodotto fibrato di insiemi finiti.

::: figure fig:lim-pullback {fig=f6-lim-pullback width=0.9}
A sinistra: il quadrato di pullback di $f \colon X \to Z$ e $g \colon Y \to Z$, con il segno d'angolo in $X \times_Z Y$. Una coppia $a \colon T \to X$, $b \colon T \to Y$ con $f a = g b$ si fattorizza attraverso esattamente un'applicazione, tratteggiata. A destra: $X = \{0, 1, 2, 3\}$, $Y = \{0, 1, 2\}$ e $Z = \{0, 1\}$, con $f$ e $g$ i resti modulo $2$. Il prodotto fibrato è l'insieme delle coppie $(x, y)$ con $f(x) = g(y)$, i sei punti nel colore d'accento della griglia $X \times Y$. Il programma lo calcola e verifica la sua proprietà rispetto a tutte le coppie di applicazioni da insiemi $T$ con al massimo due elementi.
:::

::: example ex:lim-pullbacks (Pullback di insiemi)
1. *Prodotti fibrati.* In $\mathsf{Set}$, l'insieme $X \times_Z Y = \{(x, y) \in X \times Y : f(x) = g(y)\}$ con le due proiezioni è un pullback. La dimostrazione è quella dell'@ex:lim-equalizers: è l'equalizzatore di $f \circ p_1$ e $g \circ p_2$ su $X \times Y$. In $\mathsf{Grp}$ è un sottogruppo del prodotto diretto, e in $\mathsf{Top}$ è un sottospazio del prodotto.
2. *Fibre.* Sia $Y = \{z\}$ un punto di $Z$, con $g$ la sua inclusione. Allora $X \times_Z Y$ è l'insieme delle coppie $(x, z)$ con $f(x) = z$, una copia della fibra $f^{-1}(z)$. Ecco il motivo del nome.
3. *Immagini inverse e intersezioni.* Sia $g$ l'inclusione di un sottoinsieme $Y \subseteq Z$. Allora $X \times_Z Y$ è una copia della controimmagine $f^{-1}(Y)$, con $p_1$ la sua inclusione. Se $f$ è anche un'inclusione $X \subseteq Z$, il prodotto fibrato è $X \cap Y$.
4. *Prodotti.* Se $Z$ è terminale, allora $f \circ a = g \circ b$ vale per tutti gli $a$ e $b$, e un pullback è un prodotto $X \times Y$.
:::

Per le applicazioni di parità della @fig:lim-pullback, le coppie $(x, y)$ con $x \equiv y \pmod 2$ sono $(0, 0)$, $(0, 2)$, $(2, 0)$, $(2, 2)$, $(1, 1)$ e $(3, 1)$. In generale, $|X \times_Z Y| = \sum_{z \in Z} |f^{-1}(z)| \, |g^{-1}(z)|$, qui $2 \cdot 2 + 2 \cdot 1 = 6$.

## Il lemma di incollamento

I quadrati di pullback si combinano bene. Considera due quadrati affiancati, come nella @fig:lim-pasting:
$$ \begin{array}{ccccc} A & \xrightarrow{\ a\ } & B & \xrightarrow{\ b\ } & C \\ \downarrow x & & \downarrow y & & \downarrow z \\ D & \xrightarrow{\ d\ } & E & \xrightarrow{\ e\ } & F \end{array} $$
Supponiamo che entrambi i quadrati commutino, $y \circ a = d \circ x$ e $z \circ b = e \circ y$. Allora anche il rettangolo esterno commuta, con in alto $b \circ a$ e in basso $e \circ d$.

::: proposition prop:lim-pasting (Il lemma di incollamento)
Nel diagramma qui sopra, supponi che il quadrato di destra sia un pullback. Allora il quadrato di sinistra è un pullback esattamente quando il rettangolo esterno è un pullback.
:::

::: proof
Supponiamo prima che il quadrato di sinistra sia un pullback. Siano $s \colon T \to D$ e $t \colon T \to C$ tali che $e \circ d \circ s = z \circ t$. La coppia $d \circ s$, $t$ commuta sopra $F$, e il quadrato di destra è un pullback. Esiste quindi esattamente un $m \colon T \to B$ con $y \circ m = d \circ s$ e $b \circ m = t$. La coppia $s$, $m$ commuta sopra $E$, quindi esiste esattamente un $n \colon T \to A$ con $x \circ n = s$ e $a \circ n = m$. Allora $x \circ n = s$ e $b \circ a \circ n = t$, dunque $n$ è una fattorizzazione. Se $n'$ è un'altra, allora $a \circ n'$ soddisfa le due equazioni di $m$, quindi $a \circ n' = m$, e allora $n' = n$ per il quadrato di sinistra.

Ora supponiamo che il rettangolo esterno sia un pullback. Siano $s \colon T \to D$ e $m \colon T \to B$ tali che $d \circ s = y \circ m$. Allora $e \circ d \circ s = e \circ y \circ m = z \circ b \circ m$. Esiste quindi esattamente un $n \colon T \to A$ con $x \circ n = s$ e $b \circ a \circ n = b \circ m$. Bisogna mostrare che $a \circ n = m$. Sia $a \circ n$ sia $m$ sono morfismi $T \to B$, con lo stesso composto con $b$, e con lo stesso composto con $y$, poiché $y \circ a \circ n = d \circ x \circ n = d \circ s = y \circ m$. Il quadrato di destra è un pullback, quindi la fattorizzazione della coppia $(d \circ s, b \circ m)$ attraverso $B$ è unica, e $a \circ n = m$. Un secondo $n'$ con $x \circ n' = s$ e $a \circ n' = m$ soddisfa anche le equazioni del rettangolo, quindi $n' = n$.
:::

::: lean prop:lim-pasting
:::

::: figure fig:lim-pasting {fig=f6-lim-pasting width=0.85}
Il lemma di incollamento. A sinistra: due quadrati affiancati, entrambi pullback, con i segni d'angolo in $A$ e $B$. A destra: il rettangolo esterno, che allora è anche un pullback. Il programma prende $300$ applicazioni casuali $d \colon D \to E$, $e \colon E \to F$ e $z \colon C \to F$ di insiemi con al massimo quattro elementi. Forma $B = E \times_F C$ e $A = D \times_E B$ come insiemi di coppie, e verifica che $(p, (q, r)) \mapsto (p, r)$ sia una biiezione da $A$ a $D \times_F C$. Sugli stessi dati verifica anche l'altra metà: quando il rettangolo e il quadrato di destra sono pullback, il quadrato di sinistra lo è.
:::

Il lemma richiede che il quadrato di destra sia un pullback. Sia $C = E = F$ un punto, e sia $B$ formato da due punti, con $b$ e $y$ le uniche applicazioni. Sia $A = D$ un punto, con $x$ l'identità e $a$ un'applicazione qualsiasi verso $B$. Il rettangolo esterno è un pullback, poiché $D \times_F C$ è un punto. Il quadrato di sinistra non lo è, poiché $D \times_E B$ ha due punti.

Un primo uso dei pullback: il pullback di un monomorfismo è un monomorfismo.

::: proposition prop:lim-mono-pullback (I pullback conservano i monomorfismi)
Sia $g \colon Y \to Z$ un monomorfismo, sia $f \colon X \to Z$ un morfismo qualsiasi, e sia $(P, p_1, p_2)$ un pullback di $f$ e $g$. Allora $p_1 \colon P \to X$ è un monomorfismo.
:::

::: proof
Siano $u, u' \colon T \to P$ tali che $p_1 \circ u = p_1 \circ u'$. Allora
$$ g \circ p_2 \circ u = f \circ p_1 \circ u = f \circ p_1 \circ u' = g \circ p_2 \circ u' . $$
Poiché $g$ è un monomorfismo, $p_2 \circ u = p_2 \circ u'$. Quindi $u$ e $u'$ sono due fattorizzazioni della coppia $(p_1 \circ u, p_2 \circ u)$ attraverso $P$, e sono uguali.
:::

::: lean prop:lim-mono-pullback
:::

In $\mathsf{Set}$ questo dice che la controimmagine di un sottoinsieme è un sottoinsieme, come nell'@ex:lim-pullbacks. L'enunciato duale dice che il pushout di un epimorfismo è un epimorfismo.

## Pushout

Un pushout incolla $B$ e $C$ lungo le immagini di $A$. Le costruzioni della @sec:lim-equalizers lo calcolano: è il coequalizzatore di $\iota_1 \circ f$ e $\iota_2 \circ g$, due morfismi da $A$ al coprodotto $B \sqcup C$.

::: example ex:lim-pushouts (Pushout di insiemi, spazi e gruppi)
1. *Insiemi.* In $\mathsf{Set}$, $B \sqcup_A C$ è il quoziente di $B \sqcup C$ rispetto alla relazione di equivalenza generata da $f(a) \sim g(a)$ per $a \in A$. Se $f$ e $g$ sono inclusioni di un sottoinsieme comune $A$, è l'unione di $B$ e $C$ con $A$ contato una volta.
2. *Somme wedge.* Siano $X$ e $Y$ spazi con punti $x_0$ e $y_0$, e sia $A = \{\ast\}$, mandato in $x_0$ e in $y_0$. Il pushout in $\mathsf{Top}$ è il quoziente di $X \sqcup Y$ che incolla $x_0$ a $y_0$. Questa è la [[wedge-sum|somma wedge]] $X \vee Y$ (@def:spq-wedge). Per due circonferenze è la figura a otto della @fig:lim-pushout.
3. *Spazi di attaccamento.* Sia $A \subseteq X$ chiuso, e sia $f \colon A \to Y$ continua. Il pushout dell'inclusione $A \to X$ e di $f$ è il quoziente di $X \sqcup Y$ rispetto a $a \sim f(a)$. Questo è lo [[adjunction-space|spazio di aggiunzione]] $X \cup_f Y$ (@def:spq-adjunction). Attaccare un disco a uno spazio lungo la sua circonferenza di bordo è un pushout di questo tipo.
4. *Gruppi.* Siano $f \colon H \to G$ e $g \colon H \to K$ omomorfismi. Il pushout in $\mathsf{Grp}$ è il quoziente del prodotto libero $G \ast K$ rispetto alla chiusura normale degli elementi $f(h) g(h)^{-1}$. È il prodotto libero di $G$ e $K$ amalgamato su $H$, scritto $G \ast_H K$. Se $H$ è banale, è $G \ast K$.
:::

Il pushout di gruppi è l'algebra dell'incollamento. Il teorema di Van Kampen in G5 dice che il gruppo fondamentale dell'unione di due aperti connessi per cammini è un pushout di questo tipo, quando la loro intersezione è connessa per cammini e contiene il punto base. Per la figura a otto dà il gruppo libero su due generatori, $\mathbb{Z} \ast \mathbb{Z}$.

La funzione `Pushout` del pacchetto `finlim` numera gli elementi di $B$ come $0, \dots, |B| - 1$ e quelli di $C$ dopo di essi. Poi unisce le classi di $f(a)$ e $|B| + g(a)$ per ogni $a \in A$. Il test `TestPushout` incolla due insiemi di due punti in un punto, e trova tre punti, la somma wedge di due insiemi finiti. Incolla anche i punti $0$ e $2$ di $\{0, 1, 2\}$ in un insieme di un punto, trova due classi, e verifica che il colimite generale della @sec:lim-general dà lo stesso numero su questo span.

::: check chk:lim-pullbacks
1. Siano $f, g \colon \mathbb{Z} \to \mathbb{Z}/3$ entrambi la riduzione modulo $3$. Descrivi $\mathbb{Z} \times_{\mathbb{Z}/3} \mathbb{Z}$ come sottoinsieme di $\mathbb{Z}^2$.
2. Calcola $|X \times_Z Y|$ per $X = \{0, \dots, 5\}$, $Y = \{0, \dots, 3\}$, $Z = \{0, 1, 2\}$ e $f$, $g$ i resti modulo $3$.
3. Trova il pushout in $\mathsf{Set}$ delle due inclusioni di $\{1\}$ in $\{1, 2\}$ e in $\{1, 3\}$.
:::
