---
title: Riepilogo
source: content/S17-functions-and-graphs/05-composite-functions/summary.md
source_hash: "717ba193"
translator: agent
reviewed_by: ""
---

1. La composizione $g \circ f$ ha regola $(g \circ f)(x) = g(f(x))$. La funzione interna $f$ agisce per prima. Il dominio contiene gli $x$ nel dominio di $f$ tali che $f(x)$ sia nel dominio di $g$.
2. Per comporre da tabelle, frecce o grafici, segui prima $f$ e poi $g$, un ingresso alla volta.
3. Le modifiche alle uscite mettono una macchina dopo $f$: $f(x) + k = (s_k \circ f)(x)$. Le modifiche agli ingressi mettono una macchina prima di $f$: $f(x - h) = (f \circ s_{-h})(x)$.
4. In generale $g \circ f \ne f \circ g$. Le funzioni lineari $ax + b$ e $cx + d$ commutano esattamente quando $b(c - 1) = d(a - 1)$.
5. Vale la legge associativa: $h \circ (g \circ f) = (h \circ g) \circ f$. L'identità $\mathrm{id}(x) = x$ soddisfa $f \circ \mathrm{id} = \mathrm{id} \circ f = f$.
6. Trova il dominio di $g \circ f$ prima di semplificare la formula. Per esempio, $(\sqrt x)^2 = x$ solo per $x \ge 0$, mentre $\sqrt{x^2} = |x|$ per ogni $x$.
7. L'immagine di $g \circ f$ è formata dai valori di $g$ sulle uscite di $f$. Il vertice della funzione esterna conta solo quando la funzione interna lo raggiunge.
8. Per scomporre una funzione, chiediti quale operazione viene per ultima. Ogni trasformazione combinata $a f(b(x - h)) + k$ è $A \circ f \circ B$ con $A$ e $B$ lineari.
9. Per risolvere $g(f(x)) = c$, risolvi prima $g(u) = c$, e poi $f(x) = u$ per ogni $u$ che appartiene all'immagine di $f$.
10. Le iterate sono $f^1 = f$ e $f^{n + 1} = f \circ f^n$. L'iterata $f^2(x) = f(f(x))$ non è il quadrato $\big(f(x)\big)^2$.
11. Un punto fisso soddisfa $f(p) = p$. I punti fissi si trovano dove il grafico di $f$ incontra la retta $y = x$.
12. Per $f(x) = ax + b$ con $a \ne 1$, il punto fisso è $p = \frac{b}{1 - a}$ e $f^n(x) - p = a^n (x - p)$. Per $|a| < 1$ le iterate si avvicinano sempre di più a $p$; per $|a| > 1$ si allontanano.
13. Un diagramma a ragnatela mostra le iterate: spostati in verticale fino al grafico di $f$, poi in orizzontale fino alla retta $y = x$, e ripeti.
