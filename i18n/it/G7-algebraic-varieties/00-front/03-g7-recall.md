---
title: Che cosa G7 riprende da A7 e dai volumi precedenti
source: content/G7-algebraic-varieties/00-front/03-g7-recall.md
source_hash: "cc23c2c8"
translator: agent
reviewed_by: ""
---

Questo libro non dimostra di nuovo ciò che A7, G1 e il resto della sua chiusura hanno già dimostrato. Questa pagina elenca ciò che riprende, un breve capoverso per ogni gruppo di idee, nell'ordine in cui i capitoli le usano per la prima volta. Ogni capoverso indica i rimandi ai volumi precedenti, così puoi aprire la definizione o il teorema stesso. Le varietà che tornano in molti capitoli sono indicate nella @sec:g7-how-to-use.

## Usato dal Capitolo 1 in poi

**Zeri e ideali.** A4 ha definito l'insieme degli zeri $V(S)$ di un insieme $S$ di polinomi, le varietà affini e l'ideale $I(X)$ di un insieme di punti (@def:noeth-variety). Unioni e intersezioni finite di varietà affini sono varietà affini (@prop:noeth-variety-operations). Un anello di polinomi su un campo è noetheriano (@cor:noeth-polynomials). Quindi un numero finito di equazioni è sempre sufficiente, e una catena discendente di varietà affini si arresta (@prop:noeth-varieties-stop).

**Il Nullstellensatz.** Sia $k$ algebricamente chiuso. Se un polinomio $f$ si annulla in ogni zero comune di un ideale $J$, allora una potenza di $f$ appartiene a $J$ (@thm:nlst-strong). Quindi le varietà affini corrispondono agli ideali radicali, quelle irriducibili agli ideali primi, e i punti agli ideali massimali (@prop:nlst-varieties). L'anello delle coordinate di $X$ è $k[x_1, \dots, x_n]/I(X)$ (@def:nlst-coordinate-ring). Ogni capitolo usa questo dizionario.

**Spazi irriducibili.** Uno spazio è irriducibile quando non è vuoto e non è l'unione di due sottoinsiemi chiusi più piccoli (@def:prsp-irreducible). Uno spazio noetheriano è l'unione di un numero finito di componenti irriducibili (@thm:prsp-components). A7 ha applicato questo allo spettro primo di un anello noetheriano (@def:prsp-spectrum), e il Capitolo 1 lo usa per insiemi di punti in $k^n$.

**Fattorizzazione unica e ideali.** Un anello di polinomi su un campo in un numero qualsiasi di variabili è un dominio a fattorizzazione unica (@cor:pring-z-ufd), e il lemma di Gauss mette in relazione i fattori su un anello e sul suo campo delle frazioni (@thm:pring-gauss-lemma, @lem:pring-divides-primitive). Per ideali a due a due coprimi, il teorema cinese dei resti scrive un anello quoziente come prodotto (@thm:rcrt-crt). I capitoli 1 e 7 usano i fattori per le curve piane, e i capitoli 8 e 12 usano il prodotto di anelli.

**Localizzazione.** L'anello $A_f$ contiene le frazioni $a/f^n$ (@def:lclz-away), e $A_{\mathfrak{p}}$ contiene le frazioni $a/s$ con $s \notin \mathfrak{p}$ (@def:lclz-at-prime). Un'applicazione da $A$ che manda i denominatori in unità si estende in un unico modo alle frazioni (@thm:lclz-universal). Il Capitolo 1 legge $A_f$ come le funzioni sull'insieme aperto dove $f \neq 0$, e il Capitolo 3 legge $A_{\mathfrak{p}}$ come le funzioni vicino a un punto. Per verificare che un modulo è $0$ o che una successione è esatta, basta guardare gli ideali massimali (@prop:lclz-exact-local).

**Prodotto tensoriale di algebre.** I tensori $e_i \otimes f_j$ di due basi formano una base del prodotto tensoriale (@thm:tnsm-free), e il prodotto tensoriale di due algebre è un'algebra (@thm:tnsm-algebra). Il Capitolo 1 usa questo anello per il prodotto di due varietà.

**Il risultante.** Il risultante di due polinomi in una variabile è $0$ esattamente quando hanno una radice comune in un campo più grande (@def:splf-resultant). I capitoli 1, 3 e 7 lo usano per eliminare un'incognita da due equazioni.

## Usato dal Capitolo 2 in poi

**Forme quadratiche.** Quando $2 \neq 0$ nel campo, una forma quadratica è la stessa cosa di una forma bilineare simmetrica (@thm:form-polarization), ed è una somma di multipli di quadrati in una base opportuna (@thm:form-orthogonal-basis). Il Capitolo 2 classifica con questo le quadriche dello spazio proiettivo.

## Usato dal Capitolo 3 in poi

**Teorema di Lüroth.** Ogni campo compreso tra $K$ e $K(t)$ che è più grande di $K$ è $K(u)$ per un elemento $u$ (@thm:aclo-luroth). Il Capitolo 3 lo legge come un enunciato sulle curve date parametricamente.

## Usato dal Capitolo 4 in poi

**Estensioni intere.** Gli elementi interi formano un anello, e un'estensione intera di un'estensione intera è intera (@prop:intx-tower). «Stare sopra» significa che ogni primo $\mathfrak{p}$ di $A$ è $\mathfrak{q} \cap A$ per un primo $\mathfrak{q}$ di un'estensione intera $B$ (@thm:intx-lying-over), e $A$ e $B$ hanno la stessa dimensione (@cor:intx-dimension). Il Capitolo 4 legge questo come la geometria dei morfismi finiti.

**Dimensione.** Su un campo infinito, la normalizzazione di Noether rende un'algebra affine non nulla finita su un anello di polinomi (@thm:nlst-noether-normalization). La dimensione di Krull di un dominio affine è il grado di trascendenza del suo campo delle frazioni (@thm:nlst-dimension), e questo grado non dipende dalla base di trascendenza (@thm:aclo-degree-invariant). In un dominio affine, l'altezza di un primo e la dimensione del suo anello quoziente si sommano alla dimensione dell'anello (@prop:nlst-catenary). Per il teorema di Krull, in un anello noetheriano un primo minimale sopra $n$ elementi ha altezza al più $n$ (@thm:kpit-height).

**Estensioni separabili.** Ogni campo di caratteristica 0 e ogni campo finito sono perfetti (@thm:sepn-perfect-fields), e un campo algebricamente chiuso è anch'esso perfetto. Un'estensione separabile finita ammette un elemento primitivo (@thm:sepn-primitive-element). Il Capitolo 4 lo usa per trovare un'ipersuperficie birazionale a una data varietà, e il Capitolo 8 lo usa per le curve. Un elemento separabile su un'estensione separabile finita di $K$ è separabile su $K$ (@cor:sepn-separable-tower), e i Capitoli 4 e 12 lo usano.

**Lemma di Nakayama.** Sia $M$ un modulo finitamente generato su un anello locale con ideale massimale $\mathfrak{m}$. Se $\mathfrak{m}M = M$, allora $M = 0$ (@thm:jrad-nakayama). Lo usano i Capitoli da 4 a 8 e il 12.

## Usato dal Capitolo 5 in poi

**Anelli locali regolari.** La dimensione di immersione di un anello locale noetheriano è $\dim_k \mathfrak{m}/\mathfrak{m}^2$ (@def:rlr-edim), ed è almeno la dimensione dell'anello (@prop:rlr-dim-edim). L'anello è regolare quando le due sono uguali (@def:rlr-regular-local). Allora è un dominio (@thm:rlr-domain), e $\mathfrak{m}$ ha un sistema regolare di parametri (@def:rlr-regular-parameters). Il quoziente per un elemento $f \neq 0$ di $\mathfrak{m}$ è di nuovo regolare esattamente quando $f \notin \mathfrak{m}^2$ (@cor:rlr-hypersurface). Il Capitolo 5 mostra che questi sono gli anelli locali nei punti lisci. Usa anche che l'intersezione di tutte le potenze di $\mathfrak{m}$ è $0$ (@thm:acmp-krull-intersection).

## Usato dal Capitolo 6 in poi

**Anelli di valutazione discreta.** Un anello locale noetheriano di dimensione 1 è regolare esattamente quando è un anello di valutazione discreta (@prop:rlr-dimension-one). Il suo ideale massimale ha un generatore $\pi$, un uniformizzante (@def:dede-uniformizer), e ogni elemento non nullo è $u\pi^n$ con $u$ unità (@lem:dede-powers). Il Capitolo 6 ordina zeri e poli su una curva con esso, e il Capitolo 8 costruisce divisori da questi ordini.

**Serie formali.** Il completamento di un anello di polinomi nell'origine è l'anello delle serie formali di potenze (@prop:acmp-power-series). Il lemma di Hensel solleva una radice semplice dal campo residuo a un anello locale completo (@prop:acmp-hensel). Il Capitolo 6 usa tutti e due per portare un punto doppio di una curva a una forma semplice.

## Usato dal Capitolo 7 in poi

**Lunghezza e anelli artiniani.** La lunghezza di un modulo è la lunghezza di una serie di composizione (@def:flen-length), ed è additiva sulle successioni esatte brevi (@thm:flen-length-additive). Un'algebra di dimensione finita su un campo è artiniana (@prop:nart-finite-algebra), e un anello artiniano è un prodotto di anelli locali artiniani (@thm:nart-structure). Il Capitolo 7 misura l'intersezione di due curve in un punto con una dimensione di questo tipo.

**Polinomi di Hilbert.** Per un modulo graduato finitamente generato su un anello di polinomi, le dimensioni delle parti di grado grande sono i valori di un polinomio (@thm:hsam-hilbert). Il Capitolo 7 legge da esso il grado di una varietà proiettiva.

## Usato dal Capitolo 8 in poi

**Domini di Dedekind.** Un dominio noetheriano è un dominio di Dedekind esattamente quando la sua localizzazione in ogni primo non nullo è un anello di valutazione discreta (@prop:dede-local). Ogni ideale non nullo è un prodotto di primi in un unico modo (@thm:dede-factorization). In un'estensione finita separabile del campo delle frazioni, la chiusura integrale è di nuovo un dominio di Dedekind (@prop:dede-closure). Un modulo a torsione libera finitamente generato su un dominio a ideali principali è libero (@cor:snf-torsion-free). Il Capitolo 8 usa questi fatti per le funzioni su una curva liscia.

**Chiusura integrale.** La chiusura integrale di un dominio nel suo campo delle frazioni commuta con la localizzazione (@prop:intx-normal-local). La chiusura integrale di un dominio noetheriano integralmente chiuso in un'estensione finita separabile del suo campo delle frazioni è un modulo finito (@thm:intx-finite-closure). Un dominio a fattorizzazione unica è integralmente chiuso (@prop:intx-ufd-normal). Un dominio locale noetheriano di dimensione 1 è integralmente chiuso esattamente quando è un anello di valutazione discreta (@thm:dede-dvr). Il Capitolo 8 costruisce il modello liscio di una curva con la chiusura integrale, il Capitolo 9 lo confronta con lo scoppiamento dei punti singolari, e il Capitolo 12 ne fa una varietà.

## Usato dal Capitolo 10 in poi

**Potenze esteriori e coordinate di Plücker.** Un sottospazio di dimensione $r$ dà un $r$-vettore decomponibile, a meno di un fattore non nullo (@prop:wedge-subspace). Le sue coordinate sono le coordinate di Plücker (@def:wedge-decomposable), e per $r = 2$ le relazioni di Plücker stabiliscono quali 2-vettori sono decomponibili (@thm:wedge-decomposable). Il Capitolo 10 le usa per costruire la grassmanniana e per trovare rette sulle superfici, e il Capitolo 11 parte da queste rette.
