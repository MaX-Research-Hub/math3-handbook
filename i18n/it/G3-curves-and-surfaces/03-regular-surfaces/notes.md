---
title: Note
source: content/G3-curves-and-surfaces/03-regular-surfaces/notes.md
source_hash: "b298bcb4"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Gauss del 1827 sulle superfici curve è l'origine di questo capitolo [@gauss1827]. Nell'Articolo 3 limita lo studio ai punti in cui una superficie ha un piano tangente, e chiama vertice di un cono un punto in cui questo non avviene. Nell'Articolo 4 descrive una superficie in tre modi: con un'equazione $W = 0$, con le coordinate come funzioni di due variabili $p$ e $q$, e con $z$ come funzione di $x$ e $y$. Questi sono gli insiemi di livello, le carte e i grafici di questo capitolo. Per ognuno trova la normale, come $\pm\nabla W/\lVert \nabla W \rVert$, da $\mathbf{x}_p \times \mathbf{x}_q$, e come $\pm(-z_x, -z_y, 1)/\sqrt{1 + z_x^2 + z_y^2}$. Nell'Articolo 5 sceglie la normale esterna con il segno di un determinante (@exr:rsf-gauss-tangent, @exr:rsf-gauss-orientation). Gauss lavora con una descrizione alla volta e non si chiede come si passi da una all'altra.

La definizione di superficie regolare con un atlante di carte, con le condizioni della @def:rsf-regular-surface, è la forma della definizione di varietà per le superfici nello spazio. Seguiamo do Carmo [@docarmo2016, Sezione 2-2]. Hans Samelson dimostrò nel 1969 che un'ipersuperficie compatta di $\mathbb{R}^n$ è orientabile [@samelson1969], quindi una superficie regolare compatta in $\mathbb{R}^3$ non può essere come la banda di Möbius.

## Dove porta

Il Capitolo 4 misura lunghezze, angoli e aree su una superficie regolare con la prima forma fondamentale, il prodotto scalare ristretto a $T_{\mathbf{p}}S$. Il Capitolo 5 trasforma il campo di normali unitarie della @sec:rsf-orientation nell'applicazione di Gauss $\mathbf{N} \colon S \to S^2$, e il suo differenziale nell'operatore di forma. Il Capitolo 6 definisce la curvatura gaussiana come il determinante dell'operatore di forma, che non dipende dalla scelta della normale. I teoremi globali del Capitolo 10 richiedono superfici compatte e orientabili, e il Capitolo 11 torna al catenoide, all'elicoide e alla superficie di Enneper come superfici minime. Il volume sulle varietà sostituisce l'insieme $S \subseteq \mathbb{R}^3$ con uno spazio dotato di un atlante e senza spazio circostante.

## Altri libri

[@docarmo2016, Sezioni da 2-2 a 2-6] definisce le superfici regolari, dimostra il teorema sul cambio di parametri, definisce il piano tangente e il differenziale, e tratta l'orientazione. Anche la sua dimostrazione prolunga l'inversa di una carta a un'applicazione liscia su un insieme aperto di $\mathbb{R}^3$, come nel @lem:rsf-smooth-inverse. [@pressley2010, Capitoli 4 e 5] definisce le superfici lisce con atlanti di carte ammissibili e tratta le superfici rigate, le superfici di rotazione e l'orientabilità con molti esempi. Mathlib contiene il teorema della funzione inversa e il teorema delle funzioni implicite, e la sfera come `Metric.sphere`. Non contiene superfici regolari in $\mathbb{R}^3$, ma contiene varietà con atlanti di carte [@mathlib2026].
