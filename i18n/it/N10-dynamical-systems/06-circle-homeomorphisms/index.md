---
title: Omeomorfismi della circonferenza e numero di rotazione
source: content/N10-dynamical-systems/06-circle-homeomorphisms/index.md
source_hash: "2e3cb8e4"
translator: agent
reviewed_by: ""
---

Dai un colpo a un pendolo, o a qualsiasi oscillatore con un suo ritmo, a intervalli regolari. Se l'oscillatore completa la frazione $\omega$ del suo ciclo tra due colpi, e ogni colpo anticipa o ritarda un po' la sua fase, quanti cicli completa in media per colpo a lungo andare? Senza colpi la risposta è $\omega$. Con i colpi, la @fig:rotn-opening mostra che la risposta resta al valore razionale $\frac12$ mentre $\omega$ percorre un intero intervallo, e a $\frac13$, $\frac25$ e ogni altra frazione su intervalli più piccoli. Il grafico della risposta in funzione di $\omega$ è una scala con infiniti gradini.

::: figure fig:rotn-opening {fig=n10-rotn-opening panels=1 width=0.8}
Il numero di rotazione $\rho$ dell'applicazione della circonferenza $x \mapsto x + \omega + \frac{1}{2\pi} \sin 2\pi x$ in funzione di $\omega \in [0, 1]$, calcolato per $1201$ valori di $\omega$ con orbite di $2000$ passi. La funzione è costante su un intervallo per ogni valore razionale: su $[0.4630, 0.5370]$ vale $\frac12$, e i gradini in $\frac13$ e $\frac25$ hanno ampiezze $0.0306$ e $0.0102$. I gradini in $0$ e $1$ hanno ampiezza $\frac{1}{2\pi} = 0.159$ dentro $[0, 1]$.
:::

La fase dell'oscillatore vive su una circonferenza, e il colpo definisce un omeomorfismo della circonferenza. Questo capitolo studia applicazioni di questo tipo. Poincaré associò a ciascuna un numero, il numero di rotazione, che misura la rotazione media lungo un'orbita. È lo stesso per tutte le orbite, non cambia se cambi le coordinate e determina gran parte della dinamica. Quando è razionale, l'applicazione ha orbite periodiche, e ogni orbita tende a una. Quando è irrazionale, l'applicazione si comporta come una rotazione di quel numero, a meno di un cambio monotono di coordinate. Denjoy dimostrò che un'applicazione abbastanza liscia è allora coniugata alla rotazione. Per una famiglia di applicazioni, il numero di rotazione come funzione del parametro è una scala del diavolo, come la funzione di Cantor di N3. Un'ultima sezione lega il numero di rotazione alle frazioni continue di T1.

## Obiettivi

Dopo questo capitolo potrai:

- sollevare un omeomorfismo della circonferenza a un'applicazione crescente della retta, e riconoscere gli omeomorfismi della circonferenza nella famiglia di Arnold e nell'angolo di Prüfer di N4;
- dimostrare che il numero di rotazione esiste, calcolarlo con un errore al più $1/n$, e usare la sua invarianza per coniugazione e la sua continuità;
- dimostrare che un numero di rotazione razionale $p/q$ significa orbite periodiche di periodo minimo $q$, ordinate come per la rotazione, che attraggono tutte le altre orbite;
- costruire la semiconiugazione di Poincaré alla rotazione quando il numero di rotazione è irrazionale, e descrivere l'esempio di Denjoy con un intervallo errante;
- dimostrare il teorema di Denjoy, secondo cui un diffeomorfismo di classe $C^2$ con numero di rotazione irrazionale è coniugato alla rotazione;
- spiegare l'aggancio di fase e la scala del diavolo della famiglia di Arnold, e calcolare le lingue di Arnold per bisezione;
- mettere in relazione i ritorni più vicini di una rotazione con la frazione continua del suo angolo.

## Prerequisiti

Dal Capitolo 1 ti servono il sollevamento e il grado di un'applicazione della circonferenza (@def:orb-lift, @prop:orb-lift-exists, @def:orb-degree), le rotazioni e le loro orbite dense (@thm:orb-irrational-rotation), la coniugazione (@def:orb-conjugacy) e gli insiemi $\omega$-limite (@def:orb-omega-limit). Da N4 ti servono l'angolo di Prüfer (@def:strm-pruefer) e il confronto tra soluzioni (@lem:strm-angle-comparison). Da N3 ti servono l'insieme di Cantor (@thm:cpt-cantor-set), la variazione totale (@def:bv-variation) e la funzione di Cantor (@prop:bv-cantor-function). L'ultima sezione usa le frazioni continue di T1.
