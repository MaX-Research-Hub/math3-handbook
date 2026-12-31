---
title: Quattro spazi per iniziare
source: content/G4-manifolds/01-smooth-manifolds/01-smf-four-examples.md
source_hash: "d8da339e"
translator: agent
reviewed_by: ""
---

Prima delle definizioni, esaminiamo uno alla volta i quattro spazi di prova della @fig:smf-opening. Per ognuno ci chiediamo dove vive e come diamo coordinate ai suoi punti.

## La sfera

La sfera unitaria è
$$ S^2 = \{ (x, y, z) \in \mathbb{R}^3 : x^2 + y^2 + z^2 = 1 \} . $$
Vive in $\mathbb{R}^3$ e riceve la sua topologia come sottospazio di $\mathbb{R}^3$. Vicino al polo nord $(0, 0, 1)$ la sfera è il grafico di $z = \sqrt{1 - x^2 - y^2}$ sul disco unitario aperto, quindi l'applicazione $(x, y, z) \mapsto (x, y)$ dà le coordinate lì. Questa applicazione non funziona sull'equatore, dove due punti della sfera stanno sopra un punto del disco. Sei applicazioni di questo tipo, una per ogni semispazio $x > 0$, $x < 0$, $y > 0$, $y < 0$, $z > 0$ e $z < 0$, coprono la sfera. Un altro modo usa due applicazioni: le proiezioni stereografiche dal polo nord e dal polo sud (@sec:smf-atlases).

Nessuna applicazione può dare da sola le coordinate su tutta la sfera. Una questa applicazione sarebbe un omeomorfismo da $S^2$ su un insieme aperto di $\mathbb{R}^2$. Ma $S^2$ è compatta, e un insieme aperto non vuoto di $\mathbb{R}^2$ non è compatto. O è tutto $\mathbb{R}^2$, che non è limitato, oppure non è chiuso, poiché $\mathbb{R}^2$ è connesso. Quindi servono sempre almeno due applicazioni di coordinate sulla sfera, e dobbiamo chiederci come si accordano dove si sovrappongono.

## Il toro

Il toro di rotazione con raggi $a > b > 0$ è l'immagine di
$$ \mathbf{x}(u, v) = \big( (a + b\cos v)\cos u, \ (a + b\cos v)\sin u, \ b\sin v \big) . $$ {#eq:smf-torus}
L'angolo $u$ gira attorno all'asse di rotazione, e $v$ gira attorno al tubo. Un punto del toro ha molte coppie di angoli: $(u, v)$, $(u + 2\pi, v)$, $(u, v + 2\pi)$ e così via. Per ottenere una coppia, scegli un intervallo di lunghezza $2\pi$ per ogni angolo. Se prendiamo $u \in (0, 2\pi)$ e $v \in (0, 2\pi)$, perdiamo la circonferenza $u = 0$ e la circonferenza $v = 0$. Quattro scelte degli intervalli aperti, $(0, 2\pi)$ oppure $(-\pi, \pi)$ per ogni angolo, danno quattro applicazioni di coordinate che insieme coprono il toro (@fig:smf-torus-charts).

Il toro ha una seconda descrizione: come prodotto $S^1 \times S^1$ di due circonferenze. Un punto di $S^1 \times S^1$ è una coppia $(e^{iu}, e^{iv})$ di numeri complessi di modulo $1$, e l'applicazione $(e^{iu}, e^{iv}) \mapsto \mathbf{x}(u, v)$ è un omeomorfismo sul toro di rotazione.

## Il piano proiettivo

Il piano proiettivo reale $\mathbb{R}P^2$ è l'insieme delle rette per $0$ in $\mathbb{R}^3$. G1 lo ha reso uno spazio topologico come [[orbit-space|spazio orbita]]: ogni retta incontra la sfera unitaria in due punti opposti $\pm p$, e $\mathbb{R}P^2 = S^2/\{\pm 1\}$ (@def:spq-orbit-space). Un punto di $\mathbb{R}P^2$ non è un punto di $\mathbb{R}^3$. È una retta, o una coppia di punti.

Le coordinate vengono da un piano che le rette attraversano. Una retta per $0$ che non sta nel piano $z = 0$ incontra il piano $z = 1$ in un solo punto $(s, t, 1)$, e $(s, t)$ sono le coordinate della retta. La retta per $(x, y, z)$ con $z \ne 0$ ha coordinate $(x/z, y/z)$. Le rette nel piano $z = 0$ non hanno coordinate in questa applicazione. Le ricevono dal piano $x = 1$ o dal piano $y = 1$ (@fig:smf-projective). Ogni retta incontra almeno uno dei tre piani, quindi tre applicazioni coprono $\mathbb{R}P^2$.

Il disco della @fig:smf-opening (c) è l'emisfero inferiore $z \le 0$ visto da sotto. Ogni retta per $0$ incontra l'emisfero inferiore chiuso: in un punto se la retta non è orizzontale, e in due punti opposti dell'equatore se lo è. Quindi $\mathbb{R}P^2$ è il disco chiuso con i punti opposti del bordo incollati.

## Il gruppo delle rotazioni

Una rotazione di $\mathbb{R}^3$ è una matrice $3 \times 3$ $A$ con $A^{\mathsf T} A = I$ e $\det A = 1$. Queste matrici formano il gruppo $SO(3)$, e sono contenute nello spazio $\mathbb{R}^9$ di tutte le matrici $3 \times 3$. Le nove elementi di una rotazione non sono libere: l'equazione $A^{\mathsf T} A = I$ dà sei condizioni su di esse, poiché la matrice $A^{\mathsf T} A$ è simmetrica. Ci si aspetta quindi $9 - 6 = 3$ numeri liberi, e $SO(3)$ dovrebbe sembrare un pezzo di $\mathbb{R}^3$ vicino a ogni punto.

Tre numeri buoni vengono dalla geometria. Ogni rotazione diversa da $I$ ruota lo spazio attorno a un asse, un versore $\mathbf{n}$, di un angolo $t \in (0, \pi]$. Il vettore $t\mathbf{n}$ sta quindi nella palla chiusa di raggio $\pi$, e la rotazione $I$ va in $\mathbf{0}$. La rotazione di $\pi$ attorno a $\mathbf{n}$ coincide con la rotazione di $\pi$ attorno a $-\mathbf{n}$. Quindi $SO(3)$ è la palla chiusa di raggio $\pi$ con i punti opposti del bordo incollati, come nella @fig:smf-opening (d). La @sec:smf-rotations lo dimostra.

## Cosa hanno in comune i quattro

In ogni caso abbiamo trovato applicazioni di coordinate che coprono lo spazio, e ogni applicazione è iniettiva da un pezzo dello spazio su un insieme aperto di $\mathbb{R}^2$ o $\mathbb{R}^3$. Dove due applicazioni si sovrappongono, un punto ha due sistemi di coordinate, e il passaggio da un sistema all'altro è un'applicazione tra insiemi aperti di $\mathbb{R}^n$. Sulla sfera e sul toro, questi passaggi sono lisci, come si verifica con gli strumenti di N2. Su $\mathbb{R}P^2$ il passaggio da $(x/z, y/z)$ a $(y/x, z/x)$ è $(s, t) \mapsto (t/s, 1/s)$ per $s \ne 0$, anch'esso liscio.

L'idea di questo capitolo è fare di questi passaggi lisci di coordinate la definizione stessa. Una varietà liscia è uno spazio con una famiglia di applicazioni di coordinate i cui passaggi sono lisci. Non è necessario che stia in un $\mathbb{R}^N$. Questo è importante per $\mathbb{R}P^2$ e $SO(3)$.

::: check chk:smf-four-examples
1. Trova le coordinate $(x/z, y/z)$ della retta per $(2, -4, 2)$, e le sue coordinate $(y/x, z/x)$.
2. Quali punti del toro @eq:smf-torus sono esclusi dall'applicazione con $u \in (-\pi, \pi)$ e $v \in (0, 2\pi)$?
3. Perché nessuna applicazione dal toro su un insieme aperto di $\mathbb{R}^2$ può essere un omeomorfismo?
:::
