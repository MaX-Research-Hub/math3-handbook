---
title: Costruzioni con riga e compasso
source: content/A5-galois-theory/03-ruler-compass/index.md
source_hash: "d976e1ad"
translator: agent
reviewed_by: ""
---

I geometri greci lasciarono tre problemi che nessuno riusciva a risolvere con riga e compasso: raddoppiare il cubo, trisecare un angolo e quadrare il cerchio (@fig:rcc-opening). Per duemila anni si tentò invano. Nel 1837 Pierre Wantzel dimostrò che i primi due non si possono risolvere, e la sua dimostrazione consiste nel contare i gradi di estensioni di campi.

::: figure fig:rcc-opening {fig=a5-rcc-opening width=0.95}
I tre problemi. A sinistra: un cubo di spigolo 1 e un cubo di volume 2, di spigolo $\sqrt[3]{2}$. Al centro: un angolo di $60^\circ$ e il suo terzo, $20^\circ$. A destra: un cerchio di raggio 1 e un quadrato di area uguale, di lato $\sqrt\pi$.
:::

L'idea si riassume in una riga. Ogni passo con riga e compasso risolve un'equazione di grado 1 o 2. Quindi ogni lunghezza che possiamo costruire si trova in cima a una torre di campi in cui ogni passo ha grado 2, e il suo grado su $\mathbb{Q}$ è una potenza di 2. Il numero $\sqrt[3]{2}$ ha grado 3, e 3 non è una potenza di 2.

S16, Capitolo 11, dava le risposte e rimandava le dimostrazioni a questo capitolo. Dimostriamo che i numeri costruibili formano un campo chiuso rispetto alle radici quadrate, e che sono esattamente i numeri in cima a torri di estensioni quadratiche. Ne segue che il cubo non si può raddoppiare e che l'angolo di $60^\circ$ non si può trisecare. Il teorema di Lindemann, secondo cui $\pi$ è trascendente, chiude il problema del cerchio, e noi lo enunciamo senza dimostrazione. Lo stesso conteggio dei gradi ci dice quali poligoni regolari si possono costruire: l'ettagono regolare non si può, e il poligono regolare di $n$ lati richiede che $n$ sia una potenza di 2 moltiplicata per primi di Fermat distinti. L'ultima sezione mostra dove il conteggio dei gradi non basta più. Alcuni numeri di grado 4 non sono costruibili, e solo il gruppo di Galois del Capitolo 6 può dirlo.

## Obiettivi

Dopo questo capitolo saprai:

- descrivere i numeri costruibili come i numeri che stanno in cima a torri di estensioni quadratiche di $\mathbb{Q}$;
- dimostrare che il grado di un numero costruibile è una potenza di 2, e usarlo per dimostrare che una lunghezza o un angolo non può essere costruito;
- dimostrare che non si può raddoppiare il cubo e che non si può trisecare l'angolo di $60^\circ$;
- costruire il pentagono regolare da $\cos 72^\circ = (\sqrt 5 - 1)/4$, e dimostrare che non si possono costruire l'ettagono regolare e il poligono regolare di 9 lati;
- enunciare la condizione su $n$ perché il poligono regolare di $n$ lati sia costruibile, e dire quale parte ne dimostra questo capitolo.

## Prerequisiti

Da S16, Capitolo 11, servono le regole della riga e del compasso (@sec:cns-rules) e le [[constructible-length|lunghezze costruibili]] (@thm:cns-field). Dal Capitolo 1 servono il [[extension-degree|grado di un'estensione]], il [[algebraic-degree|grado di un elemento algebrico]] e la legge della torre con il suo corollario sulla divisibilità dei gradi (@cor:fext-degree-divides). Da A4, Capitolo 6, servono il criterio di irriducibilità per i polinomi di terzo grado (@thm:irrt-degree-three) e il criterio di Eisenstein (@thm:irrt-eisenstein). Da F1 serve la [[euler-phi|funzione di Eulero]].
