---
title: "Collegamento: curve di genere uno"
source: content/G6-riemann-surfaces/06-riemann-roch/07-rroc-link-t4.md
source_hash: "7467d2d8"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi legge T4. I capitoli successivi non dipendono da essa.

## Le cubiche non singolari non sono razionali {#sec:rroc-link-t4-cubics link=T4}

Sia $\mathbb{K}$ un sottocampo di $\mathbb{C}$. In T4 una curva di genere uno su $\mathbb{K}$ è una cubica piana non singolare $C$ definita su $\mathbb{K}$ (@def:ctor-genus-one). I suoi punti complessi formano una curva proiettiva piana liscia $C(\mathbb{C})$ di grado $3$. Per la @prop:rroc-cubic-genus questa è una superficie di Riemann compatta di genere $1$, quindi il nome è coerente con la topologia. Nella direzione opposta, la @prop:rroc-genus-one-cubic mostra che ogni superficie di Riemann compatta di genere $1$ è una curva di questo tipo su $\mathbb{C}$.

T4 dimostra che $y^2 = x^3 - x$ non ha parametrizzazione con funzioni razionali a coefficienti in $\mathbb{Q}$ (@thm:cubc-not-rational), con un argomento sui suoi punti razionali. La Sezione 1.6 di quel volume dice che per il caso generale serve il genere. Ecco l'argomento per i sottocampi di $\mathbb{C}$.

*Una parametrizzazione sarebbe un'applicazione dalla sfera.* Sia $f(x, y) = 0$ l'equazione affine di $C$. Supponi che $\varphi, \psi \in \mathbb{K}(t)$ non siano tutti e due costanti e che $f(\varphi, \psi) = 0$. Sono funzioni meromorfe su $\mathbb{P}^1$. Come nella parte 1 del @thm:divl-linear-system-map, l'applicazione $t \mapsto (\varphi(t) : \psi(t) : 1)$ si estende a un'applicazione olomorfa $\mathbb{P}^1 \to C(\mathbb{C})$, non costante. Questo contraddice la @prop:rroc-cubic-genus.

*Il campo di funzioni.* Il campo di funzioni $\mathbb{K}(x, y)$ di $C$ non è quindi $\mathbb{K}(t)$ per nessuna $t$, come nel @cor:cubc-function-field. Altrimenti $x = \varphi(t)$ e $y = \psi(t)$ sarebbero una parametrizzazione di questo tipo. Anche su $\mathbb{C}$ la curva non ha parametrizzazione razionale, quindi la ragione non è la mancanza di punti. Su un campo di caratteristica $p > 0$ l'enunciato è valido ugualmente, ma in tal caso il genere deve essere definito senza topologia e la nostra dimostrazione non si applica.
