---
title: Una passeggiata casuale di rotazioni
source: content/G12-lie-groups/07-peter-weyl-theorem/01-pewe-opening.md
source_hash: "29b40529"
translator: agent
reviewed_by: ""
---

Prendi una palla e segna il suo polo nord. Scegli un punto della sfera a caso come asse, e ruota la palla di $90^\circ$ attorno a questo asse. Poi scegli un nuovo asse e ripeti. Ogni rotazione è un elemento casuale di $SO(3)$, e dopo $n$ rotazioni la posizione della palla è il prodotto $g_n \cdots g_2g_1$.

Dopo una rotazione sappiamo molto sulla posizione. È una rotazione di $90^\circ$ attorno a un qualche asse, e il punto segnato non può trovarsi nell'emisfero inferiore della sfera. Infatti se $\mathbf{n}$ è l'asse, allora il polo ruotato $R(\mathbf{n}, 90^\circ)\mathbf{e}_3$ ha altezza
$$ \langle \mathbf{e}_3, R(\mathbf{n}, 90^\circ)\mathbf{e}_3 \rangle = n_3^2 \ge 0 . $$ {#eq:pewe-first-height}
Questa è la formula $R(\mathbf{n}, \theta)v = (\cos\theta)v + (1 - \cos\theta)\langle \mathbf{n}, v \rangle\mathbf{n} + (\sin\theta)\,\mathbf{n} \times v$ per $\theta = 90^\circ$ e $v = \mathbf{e}_3$.

Dopo due rotazioni l'emisfero inferiore non è più vuoto, e dopo quattro rotazioni la nuvola ha lo stesso aspetto dappertutto (@fig:pewe-opening). Quindi la passeggiata dimentica da dove è cominciata. Quanto velocemente?

::: example ex:pewe-two-turns (Due rotazioni)
Sia $q_i = \cos 45^\circ + \sin 45^\circ \, \mathbf{n}_i$ il quaternione unitario delle due rotazioni (@thm:lgp-su2-so3). La parte reale di $q_2q_1$ è $\frac12(1 - \langle \mathbf{n}_1, \mathbf{n}_2 \rangle)$. Gli assi sono indipendenti, quindi $s = \langle \mathbf{n}_1, \mathbf{n}_2 \rangle$ è uniforme su $[-1, 1]$, per il teorema di Archimede sull'area di una zona sferica. Quindi $\cos\frac\theta2 = \frac12(1 - s)$ è uniforme su $[0, 1]$ per l'angolo $\theta \in [0, \pi]$ del prodotto. Quindi
$$ \text{la densità di } \theta \text{ dopo due rotazioni è }  \tfrac12\sin\tfrac\theta2 , \qquad 0 \le \theta \le \pi . $$ {#eq:pewe-two-turns}
La sua media è $\int_0^\pi \frac\theta2\sin\frac\theta2 \, d\theta = 2$ radianti, cioè circa $114.59^\circ$. Per la misura di Haar la densità è $(1 - \cos\theta)/\pi$, con media $126.48^\circ$ (@eq:lhaa-angle). Due rotazioni quindi non bastano.
:::

Per un numero maggiore di rotazioni il calcolo diretto è difficile. La legge dopo $n$ rotazioni è una convoluzione $n$-pla sul gruppo $SO(3)$. Sulla circonferenza sappiamo che cosa fare. Sia $\mu$ la legge di un angolo casuale $\varphi$, e sia $c_m$ la media di $e^{im\varphi}$. Per una somma di $n$ angoli indipendenti con questa legge, la media di $e^{im\varphi}$ è $c_m^n$. Quindi una serie di Fourier trasforma la convoluzione in un prodotto, e i numeri $c_m^n$ con $m \ne 0$ indicano quanto la legge si discosta da quella uniforme.

Per la circonferenza le funzioni $e^{im\varphi}$ fanno due cose. Ognuna è un omomorfismo, $e^{im(\varphi + \psi)} = e^{im\varphi}e^{im\psi}$, e insieme formano una base ortonormale di $L^2$. Ma $SO(3)$ ammette solo l'omomorfismo costante nella circonferenza, perché ogni rotazione è un commutatore: è il prodotto di due mezzi giri $A$ e $PAP^{-1}$. La via d'uscita è mettere delle matrici al posto dei numeri $e^{im\varphi}$. Gli omomorfismi $SO(3) \to U(d)$ per ogni $d$ fanno le stesse due cose. Questo è il teorema di Peter e Weyl per $SO(3)$.

Nella Sezione 7.9 torniamo alla palla. Lì mostriamo che nessun test sulla posizione finale dopo quattro rotazioni può distinguere la passeggiata dalla misura di Haar con un vantaggio di più di $0.0191$ in probabilità.

::: check chk:pewe-opening
1. Dove può trovarsi il punto segnato dopo una rotazione di $90^\circ$ se l'asse è orizzontale?
2. Calcola l'altezza media del punto segnato dopo una rotazione di $90^\circ$ attorno a un asse casuale.
3. Dopo due rotazioni, qual è la probabilità che l'angolo totale sia al massimo $90^\circ$? Confronta con la misura di Haar.
:::
