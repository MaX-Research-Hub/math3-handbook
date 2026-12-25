---
title: Limiti di funzioni e continuità
source: content/N1-calculus/05-continuity/index.md
source_hash: "a67a35e3"
translator: agent
reviewed_by: ""
---

A scuola un limite si trova sostituendo il numero nella formula, oppure semplificando prima quando la formula dà $0/0$. Una funzione è continua se il suo grafico si traccia senza staccare la penna. Le due regole funzionano per le funzioni che si vedono a scuola, e falliscono per altre. La @fig:cont-failures mostra tre funzioni che le regole non sanno trattare: una con un salto, una con un buco e una che oscilla sempre più rapidamente.

::: figure fig:cont-failures {fig=n1-continuity-failures width=1}
Tre modi di essere discontinui in un punto. (a) Un salto: i due limiti laterali esistono e sono diversi; la graffa indica il salto. (b) Una discontinuità eliminabile: il limite esiste, ma il valore è altrove. (c) Un'oscillazione: $\sin(1/x)$ (il Capitolo 16 definisce $\sin$) oscilla sempre più fittamente tra $-1$ e 1 vicino a 0, e in 0 non ha limiti laterali.
:::

Questo capitolo definisce il limite di una funzione con $\varepsilon$ e $\delta$, nello stile del limite di una successione nel Capitolo 2. Prima viene un'immagine: un rettangolo attorno a un punto del grafico, con l'altezza data dalla tolleranza sui valori e la larghezza data dalla tolleranza su $x$. Il criterio sequenziale collega poi i nuovi limiti a quelli già noti, così le regole per somme, prodotti e quozienti di successioni valgono senza lavoro nuovo. Con i limiti a disposizione la definizione di continuità è breve, e tra le funzioni continue ci sono tutti i polinomi, i quozienti di polinomi, le radici e le loro composizioni. Il capitolo si chiude con i modi in cui una funzione può non essere continua e con una galleria di funzioni che mettono alla prova la definizione. Il Capitolo 6 dimostra poi le conseguenze della continuità su un intervallo: il teorema dei valori intermedi e il teorema di Weierstrass.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare con la definizione che un polinomio o una funzione razionale ha un dato limite, trasformando ogni $\varepsilon$ in un $\delta$;
- calcolare limiti laterali e limiti all'infinito, e dimostrare che un limite non esiste con due successioni;
- usare il criterio sequenziale per trasferire alle funzioni i risultati sulle successioni;
- dimostrare che somme, prodotti, quozienti e composizioni di funzioni continue sono continue;
- classificare una discontinuità come salto, eliminabile o essenziale, e dimostrare che una funzione monotona ha solo salti;
- spiegare in quali punti sono continue la funzione di Dirichlet, la funzione di Thomae e $x \sin(1/x)$.

## Prerequisiti

Ti servono il limite di una successione con $\varepsilon$ e $N$ (la @def:sequence-limit), la sua unicità (il @thm:limit-unique), le regole per i limiti di somme, prodotti e quozienti (il @thm:limit-algebra) e il teorema del confronto (il @thm:squeeze) del Capitolo 2. Dal Capitolo 1 ti servono l'estremo superiore (la @def:reals-supremum), la densità dei razionali (il @thm:reals-rationals-dense) e la disuguaglianza triangolare $|x + y| \le |x| + |y|$ (il @thm:reals-triangle). Una dimostrazione usa che $\mathbb{Q}$ è numerabile, da F1, Capitolo 10. Le funzioni $\sin$ e $\sqrt{\phantom{x}}$ compaiono negli esempi; il Capitolo 16 definisce $\sin$, e il Capitolo 1 dimostra che esistono le radici quadrate (il @thm:reals-nth-root).
