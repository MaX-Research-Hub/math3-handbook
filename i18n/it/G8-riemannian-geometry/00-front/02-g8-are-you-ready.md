---
title: Sei pronto?
source: content/G8-riemannian-geometry/00-front/02-g8-are-you-ready.md
source_hash: "f9af9b90"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro usa da G3 Curve e superfici, G4 Varietà e G5 Topologia algebrica. Ha 15 domande. Svolgile con una matita e senza computer. La maggior parte delle persone ha bisogno di circa 60 minuti. Le risposte sono alla fine del libro, nella @sec:g8-answers, e ogni risposta indica la sezione che insegna la competenza.

Se ne hai giuste 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata dalla relativa risposta prima di arrivare al capitolo che la richiede. Le domande 6, 8, 10 e 14 servono per il Capitolo 1, e le domande 3 e 7 per il Capitolo 2. Le domande 2, 5 e 9 servono per il Capitolo 3, le domande 1, 4 e 15 per il Capitolo 4, e le domande 12 e 13 per il Capitolo 6. La domanda 11 serve per il Capitolo 12.

## Curve e superfici

1. Una superficie ha metrica $dr^2 + \sinh^2 r \, d\theta^2$ in coordinate polari attorno a un punto. Trova la sua curvatura gaussiana. Trova la lunghezza della circonferenza $r = 1$ e l'area del disco $r < 1$, e confronta i due valori con quelli del piano.
2. Trova tutte le geodetiche da $(1, 0, 0)$ a $(1, 0, 1)$ sul cilindro $x^2 + y^2 = 1$, e le loro lunghezze. Qual è la curva più breve tra i due punti? Ognuna delle altre è una curva più breve tra punti vicini su di essa?
3. Un vettore tangente alla sfera unitaria viene trasportato parallelamente una volta attorno alla circonferenza di latitudine 30° nord. Di quale angolo ha ruotato quando è tornato al punto di partenza?
4. Un triangolo geodetico su una superficie con $K = -1$ delimita un disco e ha tre angoli di $\pi/4$. Qual è la sua area? Una superficie compatta di genere 2 può avere $K \ge 0$ in ogni suo punto?
5. Su una superficie di rotazione, una geodetica taglia il parallelo di raggio 2 con un angolo di 60°. Dimostra che non raggiunge mai un punto la cui distanza dall'asse è minore di 1.

## Varietà

6. Sia $F(x, y, z) = x^2 + y^2 - z^2$ su $\mathbb{R}^3$. Per quali valori $s$ l'insieme $F^{-1}(s)$ è una superficie liscia vicino a ogni suo punto? Trova il piano tangente a $F^{-1}(-1)$ in un punto $p = (a, b, c)$ di essa.
7. Su $\mathbb{R}^2$ siano $X = \partial_x$ e $Y = x \, \partial_y$. Calcola $[X, Y]$. I flussi di $X$ e $Y$ commutano? Verifica la formula $d\alpha(X, Y) = X(\alpha(Y)) - Y(\alpha(X)) - \alpha([X, Y])$ per $\alpha = dy$.
8. In coordinate polari la metrica del piano è $dr^2 + r^2 \, d\theta^2$. Trova il gradiente della funzione angolo $\theta$ e la sua lunghezza. Perché il gradiente non è $\partial_\theta$?
9. Sia $g = (1 + x^2 + y^2)(dx^2 + dy^2)$ su $\mathbb{R}^2$. Il campo $\partial_x$ è un campo di Killing per $g$? E il campo $-y \, \partial_x + x \, \partial_y$? Dai una motivazione per ogni risposta.
10. Sia $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$. Calcola $e^{tA}$. Il gruppo $SO(3)$ agisce sulla sfera $S^2$. Quale sottogruppo fissa il punto $e_3$, e che cosa dice il teorema sugli spazi omogenei riguardo a $S^2$?
11. Sia $M$ una varietà riemanniana compatta, connessa, orientata e senza bordo, e sia $f$ una funzione liscia, non identicamente nulla, con $\Delta f = -\lambda f$ per un numero $\lambda$. Dimostra che $\lambda \ge 0$. Che cosa è $f$ se $\lambda = 0$?

## Il gruppo fondamentale e i sollevamenti

12. Trova i gruppi fondamentali di $S^1 \times S^2$ e di $\mathbb{R}P^3$, e il rivestimento universale di ognuno. Per quale dei due il rivestimento universale è compatto?
13. Dimostra che ogni applicazione continua da $S^2$ al toro $S^1 \times S^1$ è omotopa a un'applicazione costante.
14. Sia $\zeta = e^{2\pi i/4}$, e sia $T(z, w) = (\zeta z, \zeta^q w)$ su $S^3 \subset \mathbb{C}^2$. Dimostra che per $q = 1$ nessuna potenza di $T$ eccetto l'identità ha un punto fisso. Qual è il gruppo fondamentale del quoziente di $S^3$ per il gruppo generato da $T$? Che cosa succede per $q = 2$?
15. Quali superfici compatte e connesse hanno caratteristica di Eulero positiva, e quali hanno caratteristica di Eulero 0? Quali di esse sono orientabili?
