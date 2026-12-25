---
title: "Angoli complementari e come crescono i rapporti"
source: content/S19-trigonometry/01-right-triangles/03-rtt-complement.md
source_hash: "186d6826"
translator: agent
reviewed_by: ""
---

Riguarda la tabella della Sezione 2. La riga del coseno è la riga del seno letta da destra a sinistra: $\cos 20^\circ = \sin 70^\circ$ e $\cos 40^\circ = \sin 50^\circ$. Inoltre il seno cresce da sinistra a destra e il coseno decresce. In questa sezione dimostriamo entrambi i fatti. Il secondo ci dice che un angolo acuto è determinato dal suo seno, ed è ciò che ci serve per trovare gli angoli nella Sezione 4.

## Angoli complementari

La somma dei due angoli acuti di un triangolo rettangolo è $90^\circ$, poiché la somma dei tre angoli è $180^\circ$ (@thm:pll-angle-sum). Quindi sono [[complementary-angles|angoli complementari]].

::: proposition prop:rtt-complement (I rapporti degli angoli complementari)
Per ogni angolo acuto $A$,
$$ \sin(90^\circ - A) = \cos A, \qquad \cos(90^\circ - A) = \sin A, \qquad \tan(90^\circ - A) = \frac{1}{\tan A} . $$
:::

::: proof
Prendi un triangolo $ABC$ con l'angolo retto in $C$ e l'angolo $A$ nel vertice $A$. Il suo angolo in $B$ è $90^\circ - A$. Per l'@eq:rtt-abc,
$$ \sin B = \frac{b}{c} = \cos A, \qquad \cos B = \frac{a}{c} = \sin A, \qquad \tan B = \frac{b}{a} = \frac{1}{a/b} = \frac{1}{\tan A} . $$
Il cateto opposto a $B$ è il cateto adiacente ad $A$, e questa è l'intera dimostrazione.
:::

Il nome «coseno» deriva da questo fatto: il coseno di $A$ è il seno del complementare di $A$. Le note in fondo al capitolo raccontano la storia.

::: example ex:rtt-forty-five (Il seno di $45^\circ$)
Il complementare di $45^\circ$ è $45^\circ$, quindi la @prop:rtt-complement dà $\sin 45^\circ = \cos 45^\circ$. Poniamo $s = \sin 45^\circ$. Per la @prop:rtt-basic, $s^2 + s^2 = 1$, quindi $s^2 = \frac12$. Poiché $s > 0$,
$$ \sin 45^\circ = \cos 45^\circ = \frac{1}{\sqrt 2} = \frac{\sqrt 2}{2} \approx 0.7071, \qquad \tan 45^\circ = 1 . $$
Abbiamo trovato un valore esatto senza calcolatrice e senza disegno. Il Capitolo 2 trova altri valori di questo tipo.
:::

## I rapporti crescono o decrescono con l'angolo

::: proposition prop:rtt-increasing (Angolo maggiore, seno maggiore)
Siano $A$ e $B$ angoli acuti con $A < B$. Allora
$$ \tan A < \tan B, \qquad \sin A < \sin B, \qquad \cos A > \cos B . $$
:::

::: proof
Disegna un segmento $OX$ di lunghezza 1 e la retta $\ell$ per $X$ perpendicolare a $OX$. Da un lato di $OX$, traccia le semirette da $O$ che formano gli angoli $A$ e $B$ con $OX$. Queste incontrano $\ell$ nei punti $P$ e $Q$, come nella @fig:rtt-growth (a). I triangoli $OXP$ e $OXQ$ hanno l'angolo retto in $X$ e il cateto adiacente 1, quindi $XP = \tan A$ e $XQ = \tan B$.

Supponi che $XQ \le XP$. Allora $Q$ appartiene al segmento $XP$, quindi la semiretta $OQ$ è interna all'angolo $XOP$ oppure giace sul suo lato $OP$. Allora $\angle XOQ \le \angle XOP$, cioè $B \le A$. Questo è falso, quindi $XQ > XP$ e $\tan A < \tan B$.

Per il coseno, dividi l'equazione $\sin^2 A + \cos^2 A = 1$ della @prop:rtt-basic per $\cos^2 A$. Per il punto (b) della stessa proposizione si ottiene
$$ \tan^2 A + 1 = \frac{1}{\cos^2 A} , $$
e lo stesso vale per $B$. Ora $0 < \tan A < \tan B$ dà $\tan^2 A + 1 < \tan^2 B + 1$, quindi $\frac{1}{\cos^2 A} < \frac{1}{\cos^2 B}$ e $\cos^2 A > \cos^2 B$. Entrambi i coseni sono positivi, quindi $\cos A > \cos B$. Infine, $\sin^2 A = 1 - \cos^2 A < 1 - \cos^2 B = \sin^2 B$, ed entrambi i seni sono positivi, quindi $\sin A < \sin B$.
:::

::: figure fig:rtt-growth {fig=s19-rtt-growth width=1}
(a) Le semirette negli angoli $A < B$ incontrano la retta $\ell$ in $P$ e $Q$, con $XP = \tan A < XQ = \tan B$. (b) Il seno (tratto pieno) cresce e il coseno (tratto tratteggiato) decresce al variare dell'angolo da $0^\circ$ a $90^\circ$. Le due curve si intersecano a $45^\circ$, all'altezza $\frac{\sqrt2}{2} \approx 0.71$.
:::

::: corollary cor:rtt-one-angle (Un rapporto determina l'angolo)
Due angoli acuti con lo stesso seno sono uguali. Lo stesso vale per due angoli acuti con lo stesso coseno, o con la stessa tangente.
:::

::: proof
Sia $\sin A = \sin B$. Se $A < B$, allora $\sin A < \sin B$ per la @prop:rtt-increasing, e se $B < A$, allora $\sin B < \sin A$. Entrambi sono falsi, quindi $A = B$. La dimostrazione per il coseno e per la tangente è identica.
:::

Quindi per un numero $s$ con $0 < s < 1$ esiste al più un angolo acuto il cui seno sia $s$. Esiste anche almeno uno: disegna un triangolo rettangolo con ipotenusa 1 e un cateto $s$, e considera l'angolo opposto al cateto. La calcolatrice trova quest'angolo per noi, come mostra la Sezione 4.

::: pitfall pit:rtt-not-proportional (Il seno non è proporzionale all'angolo)
Il seno cresce con l'angolo, ma non a un tasso fisso. Raddoppiare l'angolo non raddoppia il seno: $\sin 30^\circ = 0.5$, ma $\sin 60^\circ \approx 0.866$, non 1. Nella @fig:rtt-growth (b) il grafico del seno è curvo e non è una retta per l'origine.
:::

::: example ex:rtt-compare (Confronto senza calcolatrice)
Quale è maggiore, $\sin 35^\circ$ o $\cos 35^\circ$? Per la @prop:rtt-complement, $\cos 35^\circ = \sin 55^\circ$. Poiché $35^\circ < 55^\circ$, la @prop:rtt-increasing dà $\sin 35^\circ < \sin 55^\circ = \cos 35^\circ$. Allo stesso modo $\sin A < \cos A$ per ogni angolo acuto $A < 45^\circ$, e $\sin A > \cos A$ per ogni angolo acuto $A > 45^\circ$.
:::

::: check chk:rtt-complement
1. Scrivi $\cos 72^\circ$ come seno di un angolo, e $\tan 25^\circ$ con la tangente di un altro angolo.
2. Senza calcolatrice, metti in ordine: $\sin 20^\circ$, $\cos 20^\circ$, $\sin 50^\circ$.
3. Calcola $\tan A \cdot \tan(90^\circ - A)$ per ogni angolo acuto $A$.
:::
