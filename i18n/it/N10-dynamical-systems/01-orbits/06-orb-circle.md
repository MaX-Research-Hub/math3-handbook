---
title: Applicazioni della circonferenza
source: content/N10-dynamical-systems/01-orbits/06-orb-circle.md
source_hash: "9b44f765"
translator: agent
reviewed_by: ""
---

Un'applicazione della circonferenza è un'applicazione di un intervallo con gli estremi incollati. È più comodo lavorare con un'applicazione della retta che la ricopre, il suo sollevamento. Il sollevamento associa a ogni applicazione della circonferenza un intero, il suo grado, e rende facile lo studio delle rotazioni della circonferenza.

## La circonferenza e i suoi sollevamenti

Scrivi la circonferenza come $\mathbb{S} = \mathbb{R}/\mathbb{Z}$, l'insieme dei numeri reali modulo $1$, con la proiezione $\pi \colon \mathbb{R} \to \mathbb{S}$ e la distanza
$$ d(\pi(x), \pi(y)) = \min_{k \in \mathbb{Z}} |x - y - k| . $$
Quindi la circonferenza ha lunghezza $1$, e $d$ è la lunghezza dell'arco minore. L'applicazione $\pi(x) \mapsto (\cos 2\pi x, \sin 2\pi x)$ è un omeomorfismo con la circonferenza unitaria $S^1$ del piano. Una funzione continua su $\mathbb{S}$ è una funzione continua su $\mathbb{R}$ di periodo $1$.

::: definition def:orb-lift (Sollevamento)
Sia $f \colon \mathbb{S} \to \mathbb{S}$ continua. Un **sollevamento di un'applicazione della circonferenza** $f$ è un'applicazione continua $F \colon \mathbb{R} \to \mathbb{R}$ con $\pi \circ F = f \circ \pi$.
:::

Quindi $F$ segue i valori di $f$ come numeri reali, senza ridurli modulo $1$. La rotazione $R_\alpha$ ha il sollevamento $F(x) = x + \alpha$, e l'applicazione di raddoppio ha il sollevamento $F(x) = 2x$. Il sollevamento di $R_\alpha$ non è unico: $x + \alpha + 3$ è un altro.

::: proposition prop:orb-lift-exists (Esistenza dei sollevamenti)
Ogni applicazione continua $f \colon \mathbb{S} \to \mathbb{S}$ ha un sollevamento. Due sollevamenti differiscono per una costante intera. Per ogni sollevamento $F$ esiste un intero $d$ tale che
$$ F(x + 1) = F(x) + d \qquad (x \in \mathbb{R}) , $$ {#eq:orb-degree}
e $d$ è lo stesso per tutti i sollevamenti di $f$.
:::

::: proof
Sia $e(x) = (\cos 2\pi x, \sin 2\pi x)$ e $u(s) = e(\tilde f(s))$ per $s \in [0, 1]$, dove $\tilde f(s)$ è un numero reale nella classe $f(\pi(s))$. Allora $u \colon [0, 1] \to S^1$ è continua. Per il @lem:phpl-lift esiste una funzione continua $\theta \colon [0, 1] \to \mathbb{R}$ con $u(s) = (\cos \theta(s), \sin \theta(s))$. Poni $F_0(s) = \theta(s)/2\pi$. Allora $\pi(F_0(s)) = f(\pi(s))$ per $s \in [0, 1]$. Poiché $\pi(0) = \pi(1)$, il numero $d = F_0(1) - F_0(0)$ è intero. Definisci $F(x) = F_0(x - j) + jd$ per $j \le x \le j + 1$; le due formule coincidono negli interi, quindi $F$ è continua, e $\pi \circ F = f \circ \pi$.

Se $F$ e $G$ sono sollevamenti, allora $\pi(F(x)) = \pi(G(x))$, quindi $F(x) - G(x)$ è intero per ogni $x$. Una funzione continua a valori interi su $\mathbb{R}$ è costante. Allo stesso modo, $F(x + 1) - F(x)$ è una funzione continua a valori interi, poiché $\pi(F(x + 1)) = f(\pi(x + 1)) = f(\pi(x)) = \pi(F(x))$. Quindi è una costante $d$, e aggiungere una costante a $F$ non la cambia.
:::

::: definition def:orb-degree (Grado)
L'intero $d$ dell'@eq:orb-degree è il **grado di un'applicazione della circonferenza** $f$, scritto $\deg f$.
:::

Il grado conta quante volte $f(x)$ percorre la circonferenza mentre $x$ la percorre una volta. Le rotazioni hanno grado $1$, l'applicazione di raddoppio ha grado $2$ e un'applicazione costante ha grado $0$. Un sollevamento di $f \circ g$ è $F \circ G$, e $F(G(x + 1)) = F(G(x) + \deg g) = F(G(x)) + \deg f \deg g$, quindi
$$ \deg(f \circ g) = \deg f \, \deg g , \qquad \deg f^n = (\deg f)^n . $$
Un omeomorfismo $f$ ha un inverso $g$ con $\deg f \deg g = \deg \mathrm{id} = 1$, quindi il suo grado è $1$ oppure $-1$. La riflessione $x \mapsto -x$ ha grado $-1$.

La @fig:orb-lift mostra un'applicazione della circonferenza di grado $2$ il cui sollevamento non è lineare. Il suo grafico su $[0, 1)$ ha due rami, ciascuno dei quali percorre una volta la circonferenza. Poiché $F'(x) \ge 2 - 0.24\pi > 1$, l'applicazione dilata ogni arco piccolo, come fa l'applicazione di raddoppio. Il Capitolo 4 mostra che un'applicazione espandente di grado $2$ come questa è coniugata all'applicazione di raddoppio.

::: figure fig:orb-lift {fig=n10-orb-lift panels=2 width=1.0}
Un'applicazione della circonferenza di grado $2$. (a) Il suo sollevamento $F(x) = 2x + 0.12 \sin 2\pi x$ su $[0, 2]$, con $F(x + 1) = F(x) + 2$ e $F' > 0$. (b) L'applicazione $f(x) = F(x) \bmod 1$ su $[0, 1)$: il suo grafico ha due rami crescenti, che si interrompono in $x = \frac12$, dove $F$ attraversa $1$.
:::

Un'applicazione della circonferenza di grado $d \ne 1$ ha almeno $|d - 1|$ punti fissi. Un punto fisso di $f$ è un punto $x$ con $F(x) - x \in \mathbb{Z}$, e la funzione $F(x) - x$ cresce di $d - 1$ su $[0, 1]$, quindi ha almeno $|d - 1|$ valori interi su $[0, 1)$, ciascuno in un punto diverso. Per l'applicazione di raddoppio questo dà l'unico punto fisso $0$, e per $D^n$, che ha grado $2^n$, dà il numero $2^n - 1$ della @prop:orb-doubling-periodic.

## Rotazioni

Una rotazione $R_\alpha$ con $\alpha$ razionale torna al punto di partenza, mentre una con $\alpha$ irrazionale non lo fa mai.

::: theorem thm:orb-irrational-rotation (Rotazioni della circonferenza)
Sia $R_\alpha$ la rotazione della circonferenza di angolo $\alpha$.

1. Se $\alpha = p/q$ con $q \ge 1$ e $p, q$ coprimi, ogni punto è periodico con periodo minimo $q$.
2. Se $\alpha$ è irrazionale, nessun punto è periodico e ogni orbita è densa nella circonferenza.
:::

::: proof
Vale $R_\alpha^n(x) = x$ se e solo se $n\alpha$ è intero. Per $\alpha = p/q$ ridotta ai minimi termini questo succede se e solo se $q$ divide $n$, e questo dimostra la parte 1 e la prima affermazione della parte 2.

Sia $\alpha$ irrazionale, sia $x \in \mathbb{S}$ e sia $N \ge 1$. Dividi la circonferenza negli $N$ archi $[j/N, (j + 1)/N)$. Fra gli $N + 1$ punti $R_\alpha^n(x)$, $0 \le n \le N$, due cadono nello stesso arco, per il principio dei casellari. Se questi sono $R_\alpha^m(x)$ e $R_\alpha^n(x)$ con $m < n$, allora $k = n - m \ge 1$ soddisfa $d(R_\alpha^k(x), x) < 1/N$. Poiché $R_\alpha^k = R_{k\alpha}$ è una rotazione, sposta ogni punto della stessa distanza $\beta = d(R_\alpha^k(x), x)$, sempre nella stessa direzione. Vale $\beta > 0$, poiché $k\alpha$ non è intero. I punti $x, R_\alpha^k(x), R_\alpha^{2k}(x), \ldots$ percorrono la circonferenza a passi di lunghezza $\beta < 1/N$, quindi incontrano ogni arco di lunghezza $1/N$. Appartengono all'orbita di $x$. Poiché $N$ è arbitrario, l'orbita incontra ogni arco aperto, ed è densa.
:::

La @fig:orb-rotation mostra l'orbita di $0$ rispetto alla rotazione di angolo aureo $\alpha = (\sqrt5 - 1)/2$. I punti riempiono la circonferenza uniformemente. A ogni stadio dividono la circonferenza in archi di al più tre lunghezze diverse, ed è questo che dice il teorema delle tre distanze. Per $300$ punti le lunghezze sono $0.0019$, $0.0031$ e $0.0050$, e la più lunga è la somma delle altre due. L'intervallo più grande tra i primi $N$ punti è minore di $2/N$ per $N = 30$, $100$ e $300$. Il Capitolo 11 mostra che l'orbita trascorre in ogni arco una frazione di tempo uguale alla sua lunghezza.

::: figure fig:orb-rotation {fig=n10-orb-rotation panels=3 width=1.0}
I primi $30$, $100$ e $300$ punti dell'orbita di $0$ rispetto alla rotazione della circonferenza di angolo aureo $\alpha = (\sqrt5 - 1)/2$, disegnati come tacche agli angoli $2\pi n\alpha$. A ogni stadio gli intervalli tra punti vicini hanno al più tre lunghezze diverse, e l'intervallo più grande è inferiore a $\frac1{10}$ per $30$ punti e inferiore a $\frac1{100}$ per $300$ punti.
:::

Anche le orbite dell'applicazione di raddoppio possono essere dense. Scrivi i blocchi binari di lunghezza $1$, poi quelli di lunghezza $2$, e così via, uno dopo l'altro, e sia $x$ il numero con queste cifre: $x = 0.0\,1\,00\,01\,10\,11\,000\ldots$. Ogni blocco di cifre appare in $x$, quindi per l'@eq:orb-doubling-binary qualche iterata $D^n(x)$ inizia con un blocco qualsiasi scelto prima. Queste iterate arrivano a distanza $2^{-m}$ da un punto qualsiasi, per ogni $m$. Quindi l'applicazione di raddoppio ha un'orbita densa e un insieme denso di punti periodici. Il Capitolo 10 mostra che queste due proprietà, insieme alla separazione delle orbite vicine, sono la definizione di caos.

::: check chk:orb-circle
1. Trova un sollevamento di $f(x) = 3x \bmod 1$ e il grado di $f$. Quanti punti fissi ha $f$?
2. Quali punti della circonferenza sono periodici per la rotazione di angolo $\frac{3}{8}$, e con quale periodo minimo?
3. Per $\alpha = \sqrt2$, trova un $n$ tale che $d(R_\alpha^n(0), 0) < \frac1{10}$.
:::
