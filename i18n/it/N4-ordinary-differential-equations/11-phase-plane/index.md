---
title: "Il piano delle fasi"
source: content/N4-ordinary-differential-equations/11-phase-plane/index.md
source_hash: "26b9c182"
translator: agent
reviewed_by: ""
---

Un pendolo senza attrito obbedisce a $x'' = -\sin x$, e nessuna formula con le funzioni elementari dà le sue soluzioni. Eppure la @fig:phpl-opening le mostra tutte in una volta. Ogni curva è un'orbita nel piano dell'angolo $x$ e della velocità $y = x'$. Le curve chiuse sono oscillazioni, le curve ondulate sono giri completi, e le curve in evidenza per i punti di sella in $(\pm\pi, 0)$ separano le due famiglie. Questo capitolo insegna a disegnare un quadro come questo per un sistema $x' = f(x, y)$, $y' = g(x, y)$ a partire dalle equazioni, e a dimostrare ciò che il quadro mostra.

::: figure fig:phpl-opening {fig=n4-phpl-opening width=1.0}
Orbite del pendolo $x' = y$, $y' = -\sin x$ su $[-3\pi, 3\pi] \times [-3, 3]$. Le orbite chiuse circondano gli equilibri $(2k\pi, 0)$ (punti). Le separatrici (in evidenza) uniscono i punti di sella $((2k + 1)\pi, 0)$ (cerchi vuoti) sul livello $\tfrac12 y^2 - \cos x = 1$. Fuori da queste curve il pendolo compie il giro completo: verso destra sopra l'asse, verso sinistra sotto.
:::

Il Capitolo 2 ha disegnato i ritratti dei sistemi lineari, e i Capitoli 9 e 10 studiano un equilibrio alla volta. Qui esaminiamo l'intero piano. Le nullcline dividono il piano in regioni in cui il campo punta in un quadrante fisso. Per una particella in un pozzo di potenziale e per i predatori e le prede di Lotka e Volterra, un primo integrale mostra che le orbite sono curve chiuse. L'indice di una curva conta le rotazioni del campo lungo di essa. Non cambia per deformazione, così dà fatti globali a partire da fatti locali: ogni orbita periodica circonda equilibri i cui indici hanno somma $1$. Infine, il criterio di Bendixson e Dulac esclude le orbite periodiche con il teorema di Green. Il Capitolo 12 dimostra poi il teorema di Poincaré e Bendixson, che trova orbite periodiche.

## Obiettivi

Dopo questo capitolo saprai:

- disegnare a mano il ritratto di fase di un sistema piano, a partire dai suoi equilibri, dal loro tipo, dalle sue nullcline e dalla direzione del campo in ogni regione, e verificarlo con un programma;
- usare l'energia di $x'' = -V'(x)$ per leggere il ritratto dal grafico di $V$, e calcolare il periodo di un'orbita chiusa come un integrale;
- dimostrare che tutte le orbite del sistema di Lotka-Volterra nel quadrante aperto sono chiuse, e calcolare le medie delle popolazioni su un periodo;
- calcolare l'indice di una curva chiusa, dimostrare che non cambia sotto un'omotopia che evita gli equilibri, e calcolarlo come somma di angoli di rotazione;
- trovare l'indice di ogni tipo di equilibrio, e usare il teorema della somma per dimostrare che un'orbita periodica deve circondare equilibri di indice totale $1$;
- escludere le orbite periodiche per i sistemi gradiente e con una funzione di Dulac.

## Prerequisiti

Dal Capitolo 2 ti servono i tipi dei sistemi lineari piani (@thm:lsys-classification), dal Capitolo 3 le orbite (@def:exu-orbit, @prop:exu-orbits-disjoint) e i primi integrali (@def:exu-first-integral, @ex:exu-pendulum-energy), e dal Capitolo 1 il metodo di Runge-Kutta (@alg:foe-rk4). La linearizzazione del Capitolo 9 stabilisce il tipo di un equilibrio, e la useremo in questa forma. Da N2 ti servono il numero di avvolgimento (@def:winding-number, @thm:winding-integer), il teorema di Jordan sulle curve (@thm:jordan-curve) e il teorema di Green nella forma di flusso (@prop:green-flux-form).
