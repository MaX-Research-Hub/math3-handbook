---
title: Radici quadrate di $-1$ modulo $5^n$
source: content/A7-commutative-algebra/08-completion-artin-rees/01-acmp-opening.md
source_hash: "f6d13357"
translator: agent
reviewed_by: ""
---

Nessun intero ha quadrato $-1$, ma modulo $5$ ce l'hanno due: $2^2 = 4 \equiv -1$ e $3^2 = 9 \equiv -1$. Che cosa succede modulo $25$? Una soluzione $x$ è $2$ oppure $3$ modulo $5$. Poniamo $x = 2 + 5s$. Allora
$$ x^2 + 1 = 5 + 20s + 25s^2 \equiv 5(1 + 4s) \pmod{25} , $$
quindi $1 + 4s \equiv 0 \pmod 5$, e $s = 1$ dà $x = 7$. Allo stesso modo $7 + 25s$ risolve l'equazione modulo $125$ per $s = 2$, e $57 + 125s$ la risolve modulo $625$ per $s = 1$. Otteniamo
$$ 2^2 + 1 = 5 , \qquad 7^2 + 1 = 2 \cdot 5^2 , \qquad 57^2 + 1 = 26 \cdot 5^3 , \qquad 182^2 + 1 = 53 \cdot 5^4 . $$ {#eq:acmp-four-squares}

A ogni passo c'è una sola scelta di $s$ modulo $5$, perché l'equazione in $s$ è lineare con coefficiente $2x \not\equiv 0 \pmod 5$. Quindi dal resto $2$ modulo $5$ parte un cammino nell'albero dei resti della @fig:acmp-opening. Dal resto $3$ parte l'altro cammino $3, 18, 68, 443, \dots$, formato dagli opposti dei numeri del primo.

## Un oggetto invece di una successione

Gli interi $2, 7, 57, 182$ sono approssimazioni di una soluzione. Nessun intero è la soluzione esatta, ma l'intera successione dei resti può farne le veci. Prendiamo tutte le successioni
$$ (x_1, x_2, x_3, \dots) , \qquad x_n \in \mathbb{Z}/5^n , \qquad x_{n+1} \equiv x_n \pmod{5^n} , $$ {#eq:acmp-compatible}
e sommiamole e moltiplichiamole termine per termine. Si ottiene l'anello $\mathbb{Z}_5$ degli interi 5-adici, il limite inverso degli anelli $\mathbb{Z}/5^n$ che A5 ha usato per i gruppi di Galois (@def:igal-inverse-limit). Un intero $a$ è la successione dei suoi resti. La successione $i = (2, 7, 57, 182, \dots)$ soddisfa $i^2 = -1$ in $\mathbb{Z}_5$.

La stessa costruzione funziona per i polinomi. In $k[x]$ l'elemento $1 - x$ non ha inverso, ma
$$ (1 - x)(1 + x + x^2 + \dots + x^{n-1}) = 1 - x^n $$
è $1$ modulo $x^n$. La successione compatibile di queste somme è la serie $1 + x + x^2 + \cdots$ in $k[[x]]$. L'ideale $(x)$ prende il posto di $(5)$.

In questo capitolo facciamo lo stesso per un anello qualsiasi $A$, un ideale qualsiasi $I$ e un modulo qualsiasi $M$. La @sec:acmp-topology trasforma «vicino modulo una potenza alta di $I$» in una topologia, e la @sec:acmp-completion aggiunge i limiti mancanti. Per gli anelli noetheriani la costruzione si comporta bene. Il lemma di Artin-Rees della @sec:acmp-artin-rees mostra che il completamento conserva le successioni esatte (@sec:acmp-exact), e quali elementi si perdono per strada (@sec:acmp-krull-intersection). Il completamento è di nuovo un anello noetheriano (@sec:acmp-noetherian). La @sec:acmp-hensel solleva le radici con il metodo di Newton, come abbiamo fatto qui a mano. La @fig:acmp-map mostra come i risultati dipendono l'uno dall'altro.

::: figure fig:acmp-map {fig=a7-acmp-map width=0.85}
I passi del capitolo. Il lemma di Artin-Rees, per i moduli finitamente generati su un anello noetheriano, dà l'esattezza e il teorema dell'intersezione di Krull.
:::

::: check chk:acmp-opening
1. Continua il cammino: trova $s$ tale che $(182 + 625s)^2 + 1 \equiv 0 \pmod{5^5}$.
2. Dimostra che $x^2 \equiv -1 \pmod 4$ non ha soluzioni. Quale passo del sollevamento non funziona per $p = 2$?
3. Esiste un elemento di $\mathbb{Z}_5$ con quadrato $5$? Guarda modulo $25$.
:::
