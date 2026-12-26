---
title: Dove andare adesso
source: content/N9-partial-differential-equations/99-back/02-n9-where-next.md
source_hash: "6c21b49c"
translator: agent
reviewed_by: ""
---

Ora sai risolvere le equazioni di Laplace, del calore e delle onde su tutto lo spazio e su domini con bordo. Sai dimostrare l'unicità con il principio del massimo e con l'energia, e conosci esempi in cui l'esistenza o l'unicità non valgono. Sai seguire le caratteristiche finché una soluzione si rompe e proseguirla con punti angolosi o urti. Hai incontrato gli autovalori di un tamburo e una soluzione fondamentale per ogni equazione lineare a coefficienti costanti. Da qui partono diverse strade.

## N11, *Equazioni ellittiche*

La Sezione 7.5 ha usato lo spazio dell'energia di un aperto limitato, e la Sezione 8.3 ha trovato lì il minimo di un'energia. N11 chiama questo spazio uno spazio di Sobolev e costruisce la teoria di questi spazi. Poi risolve equazioni i cui coefficienti variano da punto a punto: prima una soluzione debole, e poi una dimostrazione che la soluzione debole è regolare. Il lemma di Weyl della Sezione 3.7 è il primo esempio di questo secondo passo. Il traguardo di N11 è il teorema di De Giorgi, Nash e Moser: una soluzione di questo tipo è hölderiana anche quando i coefficienti sono solo limitati e misurabili.

## N22, *Equazioni di evoluzione*

La Sezione 7.6 ha scritto la soluzione dell'equazione del calore come $e^{t\Delta}g$. N22 dà un significato a $e^{tA}$ per molti operatori $A$, con il teorema di Hille e Yosida, e tratta le equazioni non lineari come una perturbazione di quelle lineari. Tratta anche i sistemi, dove gli urti del Capitolo 10 sono molto più difficili. Il suo traguardo è il teorema di Leray secondo cui le equazioni di Navier-Stokes in $\mathbb{R}^3$ hanno una soluzione debole globale per ogni velocità iniziale di energia finita. Servono N11 e N13, *Analisi armonica*.

## N17, *Calcolo delle variazioni*

Il principio di Dirichlet nella Sezione 8.2 ha trovato una funzione armonica come minimo di un integrale. Anche la formula di Hopf-Lax della Sezione 9.7 è un minimo. N17 studia questi minimi in generale e dimostra che le funzioni che rendono minimo un integrale convesso regolare sono regolari. Torna anche all'equazione di Hamilton-Jacobi. Lì definisce le soluzioni di viscosità, che scelgono la soluzione giusta anche quando l'hamiltoniana non è convessa. Servono N11 e C8, *Meccanica classica*.

## N13, *Analisi armonica*

La Sezione 4.1 ha risolto $-\Delta u = f$ con il potenziale newtoniano. Se $f$ sta in $L^p$, anche le derivate seconde di $u$ stanno in $L^p$? Per $1 < p < \infty$ sì, e il traguardo di N13, il teorema di Calderón e Zygmund, lo dimostra. Per N13 basta N8, quindi puoi leggerlo subito.

## C15, *Relatività generale*

Le equazioni di Einstein sono un sistema di equazioni delle onde non lineari. Il cono della Sezione 8.5, fuori dal quale un segnale non si sente, diventa il cono di luce di uno spazio-tempo curvo. Il traguardo di C15 è il teorema di Choquet-Bruhat secondo cui il problema di Cauchy per queste equazioni è ben posto. Serve anche G8, *Geometria riemanniana*.

## C23, *Biologia matematica*

La Sezione 2.6 ha seguito una popolazione per età, e il Capitolo 5 la diffusione del calore. In C23 una popolazione cresce e si diffonde nello stesso tempo. Il suo traguardo è la velocità minima $2\sqrt{rD}$ di un fronte viaggiante, dove $r$ è il tasso di crescita e $D$ il tasso di diffusione. Servono anche N10, *Sistemi dinamici*, e P4, *Processi stocastici*.

## C18, *Meccanica dei continui e campi*

Il Capitolo 1 ha ricavato le equazioni modello dalle leggi di bilancio. C18 lo fa per solidi, fluidi e campi elettromagnetici, e dimostra i primi teoremi per ciascuno. Ritrova gli urti del Capitolo 10 nei gas e nei corpi elastici. Tratta anche bordi liberi, come il bordo del ghiaccio che fonde. Servono N11 e C8.

## In parallelo con questo libro

Quattro libri, che non sono fra i prerequisiti, si incontrano con questo nelle sezioni di Collegamento. C8, *Meccanica classica*, usa l'equazione di continuità della Sezione 2.5 per il volume nello spazio delle fasi, e l'equazione di Hamilton-Jacobi per il moto delle particelle. P4, *Processi stocastici*, risolve il problema di Dirichlet con una passeggiata aleatoria: la soluzione in $x$ è la media dei valori al bordo nel punto in cui un moto browniano da $x$ esce dal dominio. Il nucleo del calore è la densità dello stesso moto. C1, *Analisi numerica*, risolve i grandi sistemi lineari della Sezione 3.9. L'ultimo è N11.

## Altri libri

Quattro libri coprono gran parte degli argomenti di questo, ciascuno con il suo ordine e il suo gusto.

- L. C. Evans, *Partial Differential Equations*, è il testo standard per la laurea magistrale. I primi quattro capitoli trattano gli argomenti di questo libro, e il resto prosegue con gli spazi di Sobolev e le equazioni non lineari.
- F. John, *Partial Differential Equations*, è più breve e vicino alle formule classiche, con capitoli accurati sull'equazione delle onde.
- W. A. Strauss, *Partial Differential Equations: An Introduction*, chiede meno prerequisiti e ha molti problemi di fisica.
- G. B. Folland, *Introduction to Partial Differential Equations*, usa la trasformata di Fourier fin dall'inizio, ed è adatto a chi ha letto N8.

Rileggi i tuoi appunti con una domanda in mente. Per ogni teorema, di quale tipo di equazione parla, e vale per gli altri tipi? Il principio del massimo non vale per l'equazione delle onde, e la velocità finita di propagazione non vale per l'equazione del calore. Chi sa spiegare perché, in tutti e due i casi, ha capito il libro.
