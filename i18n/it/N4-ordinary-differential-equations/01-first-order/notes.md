---
title: Note
source: content/N4-ordinary-differential-equations/01-first-order/notes.md
source_hash: "411a67ca"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1701 Isaac Newton pubblicò, senza il suo nome, una scala delle temperature. Vi usava la regola secondo cui un corpo caldo perde calore con un tasso proporzionale alla differenza tra il suo calore e quello dell'aria circostante [@newton1701]. Questa è la legge di raffreddamento della @sec:foe-models, anche se Newton la espresse a parole e in una tabella, non come equazione differenziale.

Nel dicembre 1695 Jakob Bernoulli chiese ai lettori degli Acta Eruditorum di risolvere l'equazione $a \, dy = yp \, dx + by^n q \, dx$, alla fine di un lungo articolo sulla curva elastica e altri problemi [@bernoulli1695]. Gottfried Wilhelm Leibniz rispose nel 1696 che poteva ridurla a un'equazione lineare, ma non mostrò la sostituzione. Jakob stesso diede la riduzione con la potenza $y^{1 - n}$, e suo fratello Johann pubblicò un'altra soluzione nel 1697. Adam Parker illustra le tre soluzioni e i loro metodi [@parker2013]. La sostituzione della @prop:foe-bernoulli è di Jakob.

Jacopo Riccati studiò nel 1724 come abbassare l'ordine di un'equazione differenziale del secondo ordine, e giunse a un'equazione del primo ordine con il quadrato dell'incognita [@riccati1724]. L'equazione generale @eq:foe-riccati porta ora il suo nome, e il @thm:foe-riccati-linear la mette in relazione con le equazioni lineari del secondo ordine.

Eulero raccolse i metodi del suo tempo per le equazioni del primo ordine nel primo volume delle sue Institutiones calculi integralis, del 1768. Un capitolo integra le equazioni con dei moltiplicatori [@euler1768], i fattori integranti della @sec:foe-exact.

Carl Runge estese nel 1895 le regole di quadratura del punto medio e dei trapezi alle equazioni differenziali [@runge1895]. Wilhelm Kutta trovò le condizioni per i metodi con quattro pendenze in un passo, tra cui il metodo classico dell'@alg:foe-rk4 [@kutta1901]. Ernst Hairer, Syvert Nørsett e Gerhard Wanner raccontano questa storia e la teoria successiva di questi metodi [@hairer1993, Capitolo II].

Le barriere, gli imbuti e gli antimbuti della @sec:foe-isoclines provengono dal libro di John Hubbard e Beverly West, che tratta le equazioni del primo ordine sin dall'inizio con disegni e programmi [@hubbard1991]. La retta di fase e le biforcazioni della @sec:foe-phase-line e della @sec:foe-bifurcations seguono l'esposizione di Steven Strogatz, con modelli di fisica e biologia [@strogatz2018, Capitoli 2 e 3].

## Dove porta questo capitolo

Il Capitolo 2 scrive le equazioni di ordine superiore come sistemi del primo ordine e risolve i sistemi lineari a coefficienti costanti. Il Capitolo 3 dimostra esistenza, unicità e soluzione massimale per i sistemi, e introduce il flusso, che generalizza la retta di fase a $\mathbb{R}^n$. Il Capitolo 4 dimostra che le soluzioni dipendono in modo regolare dai loro dati e usa questo risultato per limitare gli errori dei metodi della @sec:foe-numerics. I Capitoli 5 e 6 studiano le equazioni lineari del secondo ordine, tra cui l'equazione di Airy dell'@ex:foe-airy. I Capitoli da 9 a 12 tornano agli equilibri e alla loro stabilità, nel piano, dove la retta di fase diventa il ritratto di fase. Le biforcazioni sella-nodo e a forcone ricompaiono lì, insieme alla biforcazione di Hopf che richiede due dimensioni. N10 approfondisce la teoria delle biforcazioni e la dinamica. C1 tratta in profondità i metodi numerici, con il controllo del passo e i problemi rigidi.

## Altri libri

[@hubbard1991, Capitolo 1] disegna prima il campo di direzioni e usa barriere e imbuti per dimostrare i fatti qualitativi, con molti disegni calcolati. [@strogatz2018, Capitoli 2 e 3] presenta i flussi sulla retta e le loro biforcazioni, con applicazioni. [@teschl2012, Capitolo 1] elenca i metodi classici di soluzione, tra cui le equazioni a variabili separabili, di Bernoulli e di Riccati. [@hirsch2013, Capitolo 1] tratta l'equazione logistica con prelievo e la sua biforcazione. [@hairer1993, Capitolo II] dimostra le condizioni d'ordine dei metodi di Runge-Kutta. Mathlib esprime con `HasDerivAt` che una funzione ha una certa derivata in un punto, e le regole usate nel capitolo sono `HasDerivAt.mul`, `HasDerivAt.const_mul`, `HasDerivAt.exp` e `Real.hasDerivAt_exp`. Una soluzione di un'equazione autonoma su una varietà è `IsIntegralCurve`, e l'unicità delle soluzioni sotto una condizione di Lipschitz è `ODE_solution_unique` [@mathlib2026].
