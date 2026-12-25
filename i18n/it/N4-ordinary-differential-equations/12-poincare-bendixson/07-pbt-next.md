---
title: Oltre il piano
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/07-pbt-next.md
source_hash: "162ad2e6"
translator: agent
reviewed_by: ""
---

Il teorema di Poincaré-Bendixson afferma che le soluzioni limitate di un sistema piano hanno un futuro semplice: tendono a equilibri, a orbite periodiche oppure a catene di equilibri e orbite. La sua dimostrazione si basa sul teorema di Jordan sulle curve, e questa sezione mostra due sistemi in cui questo teorema non c'è e con lui cade la conclusione.

## Un flusso sul toro

Il toro $\mathbb{T}^2 = \mathbb{R}^2 / \mathbb{Z}^2$ è il quadrato $[0, 1]^2$ con i lati opposti incollati. Un campo su $\mathbb{R}^2$ periodico di periodo $1$ in entrambe le variabili definisce un flusso sul toro. Prendiamo il campo costante
$$ \theta_1' = 1 , \qquad \theta_2' = a , $$
con le soluzioni $(\theta_1 + t, \theta_2 + a t)$ prese modulo $1$. Non ha equilibri. Se $a = p/q$ è razionale, ogni orbita è periodica di periodo $q$. Se $a$ è irrazionale, nessuna orbita è periodica e ogni orbita è densa nel toro. I suoi punti negli istanti $t = 0, 1, 2, \dots$ stanno sulla circonferenza $\theta_1 = \theta_1(0)$ alle altezze $\theta_2(0) + k a$ modulo $1$. Per l'@exr:pbt-torus queste altezze sono dense in $[0, 1]$. Quindi $\omega(\boldsymbol{\xi})$ è l'intero toro per ogni $\boldsymbol{\xi}$: un insieme compatto, invariante, privo di equilibri, che non è un'orbita periodica.

La dimostrazione del @thm:pbt-monotone qui non funziona. La circonferenza $\theta_1 = 0$ è una trasversale che ogni orbita attraversa una volta per unità di tempo. Ma una curva chiusa formata da un arco di orbita e un pezzo di questa circonferenza non separa il toro. Perciò l'orbita può tornare sulla circonferenza da una parte o dall'altra dei passaggi precedenti, e i punti di attraversamento possono non essere monotoni.

## Tre dimensioni

In $\mathbb{R}^3$ una curva chiusa non separa affatto lo spazio, e le soluzioni limitate possono essere molto più complicate. Il sistema di Lorenz @eq:dep-lorenz con $\sigma = 10$, $\beta = 8/3$ e $\rho = 28$ ha soluzioni limitate per la @prop:dep-lorenz-bounded. Tutti e tre gli equilibri sono instabili, e le soluzioni calcolate non tendono a un equilibrio e non si avvicinano a un'orbita periodica. Si avvolgono alcune volte attorno a uno dei due equilibri non banali, passano all'altro in un ordine che sembra casuale e restano vicine a un insieme di volume nullo, l'attrattore di Lorenz. Soluzioni vicine si separano con rapidità esponenziale, come mostra il Capitolo 4. Tucker dimostrò nel 2002, con una dimostrazione assistita dal calcolatore, che l'attrattore esiste e ha questa dipendenza sensibile.

Il teorema segna dunque il confine tra il piano, dove le soluzioni limitate dei sistemi autonomi sono docili, e le dimensioni superiori, dove il caos è possibile. Un oscillatore forzato come $x'' + b x' + \sin x = A \cos \omega t$ è un sistema nel piano, ma non è autonomo. Aggiungendo il tempo come terza variabile lo si rende autonomo in tre dimensioni, e le sue soluzioni possono essere caotiche.

## Come proseguire

Questo è l'ultimo capitolo di N4. I volumi che proseguono i suoi temi sono i seguenti.

- N10, *Sistemi dinamici* (dopo N4 e G1), studia flussi e applicazioni come oggetti. I suoi argomenti comprendono la stabilità strutturale, le biforcazioni, l'applicazione di Poincaré in dimensioni superiori, il ferro di cavallo, l'attrattore di Lorenz e i flussi sul toro.
- N9, *Equazioni alle derivate parziali* (dopo N4 e N8), separa le equazioni classiche nei problemi di Sturm-Liouville del Capitolo 8, e usa la teoria di esistenza del Capitolo 3 per le caratteristiche delle equazioni del primo ordine.
- N23, *Funzioni speciali, asintotica e approssimazione* (dopo N4 e N8), sviluppa le funzioni di Bessel, Legendre, Hermite e Airy a partire dalle soluzioni in serie del Capitolo 6, con le loro forme asintotiche.
- C8, *Meccanica classica* (dopo N4 e G4), scrive le equazioni del moto come sistemi hamiltoniani, con le leggi di conservazione del Capitolo 11 e la teoria della stabilità del Capitolo 10.
- C1, *Analisi numerica*, tratta in profondità i metodi della @sec:foe-numerics, con il controllo del passo, le equazioni rigide e il calcolo delle orbite periodiche.
- N5 prosegue il metodo delle serie del Capitolo 6 nel campo complesso.

::: check chk:pbt-next
1. Per il flusso sul toro con $a = 2/3$, qual è il periodo di ogni orbita e che cos'è $\omega(\boldsymbol{\xi})$?
2. Quale passo della dimostrazione del @thm:pbt-poincare-bendixson non funziona sul toro?
3. Perché il teorema di Poincaré-Bendixson non esclude il caos per il pendolo forzato?
:::
