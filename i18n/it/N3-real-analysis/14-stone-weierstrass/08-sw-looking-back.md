---
title: Uno sguardo indietro
source: content/N3-real-analysis/14-stone-weierstrass/08-sw-looking-back.md
source_hash: "ac7d229f"
translator: agent
reviewed_by: ""
---

Questo libro è iniziato con una distanza tra due punti ed è finito con un teorema sullo spazio $C(K)$ delle funzioni continue su uno spazio metrico compatto. Due dei suoi teoremi descrivono i sottoinsiemi di $C(K)$ da due punti di vista opposti.

## Insiemi compatti e insiemi densi di $C(K)$

Il teorema di Arzelà-Ascoli (@thm:asc-arzela-ascoli) dice quali sottoinsiemi di $C(K)$ sono piccoli: un insieme chiuso è compatto esattamente quando è limitato ed equicontinuo. Quando $K$ è infinito, un insieme compatto di $C(K)$ non ha punti interni, poiché allora $C(K)$ ha dimensione infinita. Il teorema di Stone-Weierstrass dice quali sottoalgebre sono grandi: una sottoalgebra è densa esattamente quando separa i punti e non si annulla in alcun punto. Entrambi i teoremi riducono una questione su infinite funzioni a una condizione da verificare in uno o due punti alla volta, oppure con un unico $\delta$ per tutte le funzioni.

I due teoremi si usano anche insieme. Il teorema di Peano (@sec:asc-peano) aveva bisogno di una famiglia compatta di approssimanti. Molte dimostrazioni nei capitoli successivi approssimano una funzione continua con un polinomio o un polinomio trigonometrico, dimostrano un enunciato per l'approssimante con un calcolo esplicito e passano al limite con una stima uniforme. La @prop:sw-moments è il primo esempio di questo schema.

## Che cosa ha usato il libro

Le dimostrazioni di questo capitolo hanno usato gran parte del libro. La compattezza ha dato i ricoprimenti finiti nel @thm:sw-lattice e l'esistenza di una migliore approssimazione. La completezza e il teorema di Dini hanno dato il limite dell'iterazione per $\sqrt t$. Sono tutte proprietà degli spazi metrici, non della retta reale.

## Dove porta

N4, *Equazioni differenziali*, risolve $y' = f(t, y)$ con il principio delle contrazioni del Capitolo 8 e con il teorema di Peano, e studia come le soluzioni dipendano dai dati con le derivate del Capitolo 11. N5, *Analisi complessa*, lavora in spazi di funzioni olomorfe con la distanza uniforme su insiemi compatti. Lì il teorema di Montel è una forma di Arzelà-Ascoli, e il teorema di Runge sostituisce il teorema di Weierstrass. I polinomi in $z$ approssimano le funzioni olomorfe su insiemi compatti a complementare connesso, ma la @sec:sw-complex mostra che non possono approssimare tutte le funzioni continue.

N6, *Misura*, costruisce la misura e l'integrale di Lebesgue che il Capitolo 13 ha introdotto. N7, *Analisi funzionale*, studia gli spazi di Banach in generale. Usa il teorema di Baire del Capitolo 9 per il teorema dell'applicazione aperta e il teorema del grafico chiuso, e mostra che i funzionali lineari limitati su $C(K)$ sono integrali rispetto a misure. G1, *Topologia*, definisce gli spazi compatti senza una distanza. Le dimostrazioni del @thm:sw-lattice e del @thm:sw-stone-weierstrass valgono parola per parola su uno spazio compatto di Hausdorff, con il lemma di Urysohn al posto della funzione $d(\cdot, x)$. N8, *Analisi di Fourier*, dimostra che le medie di Fejér di una serie di Fourier convergono uniformemente, e questo dà una forma costruttiva del @cor:sw-trigonometric.
