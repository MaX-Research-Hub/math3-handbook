---
title: Quasi invariante, ma non invariante
source: content/G17-geometric-group-theory/08-property-t/01-kazh-opening.md
source_hash: "cfb84de4"
translator: agent
reviewed_by: ""
---

Il gruppo $\mathbb{Z}$ agisce sullo spazio di Hilbert $\ell^2(\mathbb{Z})$ con le traslazioni: $k$ manda $f$ nella funzione $\pi(k)f$ con $(\pi(k)f)(x) = f(x - k)$. Una funzione fissata da ogni traslazione è costante. Una funzione costante con $\sum |f(x)|^2 < \infty$ è $0$. Quindi nessuna funzione tranne $0$ è invariante.

Ma esistono funzioni quasi invarianti. Per $n \geq 1$ sia $f_n$ la funzione che vale $\frac{1}{\sqrt n}$ in $0, 1, \dots, n - 1$ e vale $0$ altrove. Allora $\|f_n\| = 1$. Per $0 \leq k \leq n$ le funzioni $f_n$ e $\pi(k)f_n$ differiscono in $2k$ punti (@fig:kazh-opening), quindi
$$ \| \pi(k)f_n - f_n \|^2 = \frac{2k}{n} . $$ {#eq:kazh-shift}
Per ogni insieme finito di traslazioni e ogni $\varepsilon > 0$ troviamo un $n$ tale che tutte queste traslazioni spostino $f_n$ di meno di $\varepsilon$.

Un gruppo finito si comporta diversamente. Sia $G$ un gruppo con $m$ elementi e supponi che ogni $g \in G$ sposti un vettore $v$ di lunghezza $1$ di meno di $1$. La media $\bar v = \frac1m \sum_g \pi(g)v$ è fissata dal gruppo. La sua distanza da $v$ è minore di $1$, quindi non è $0$. Qui vicino a un vettore quasi invariante c'è un vettore invariante.

Per quali gruppi infiniti un vettore quasi invariante ha sempre questa proprietà? La domanda riguarda insieme tutte le azioni del gruppo sugli spazi di Hilbert. Quindi non è evidente che un gruppo infinito possa avere questa proprietà. Kazhdan la definì nel 1967 [@kazhdan1967].

Prima ricaviamo le conseguenze della proprietà: un gruppo così è finitamente generato e fissa un punto ogni volta che agisce su uno spazio di Hilbert o su un albero. Poi dimostriamo la proprietà in tre modi. Il primo usa gli autovalori di un grafo finito, il secondo il moto di misure su un toro. Il terzo usa un'equazione nell'anello di gruppo che un calcolatore può trovare.

::: check chk:kazh-opening
1. Per quali $n$ ognuna delle traslazioni di $1$, $2$ e $3$ sposta $f_n$ di meno di $\frac{1}{10}$?
2. $\mathbb{Z}$ agisce su $\mathbb{C}$ in modo che $1$ agisca come moltiplicazione per $i$. Di quanto $1$ sposta un numero $v$? Quali elementi di $\mathbb{Z}$ lo fissano?
3. Nel ragionamento per un gruppo finito, dove usiamo che il gruppo è finito?
:::
