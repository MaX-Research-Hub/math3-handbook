---
title: Dove andare dopo
source: content/N8-fourier-analysis/99-back/02-n8-where-next.md
source_hash: "da822613"
translator: agent
reviewed_by: ""
---

Ora sai calcolare i coefficienti di Fourier e le trasformate di Fourier, e sai decidere quando una serie di Fourier converge e in che senso. Sai sommare una serie con i nuclei di Fejér e di Poisson, e usare l'identità di Parseval e il teorema di Plancherel. Sai dimostrare la formula di somma di Poisson e calcolare la trasformata di una distribuzione temperata. Hai incontrato la trasformata sui gruppi abeliani finiti con la trasformata rapida di Fourier, la dualità di Pontryagin, i principi di indeterminazione e i primi usi della trasformata nelle equazioni differenziali. Da qui si aprono diverse strade.

## N9, *Equazioni alle derivate parziali*, e N11, *Equazioni ellittiche*

Il Capitolo 12 ha risolto le equazioni del calore, delle onde e di Laplace su $\mathbb{R}^n$ e in un semipiano, dove la trasformata cambia ogni derivata in una moltiplicazione. N9 risolve le tre equazioni modello anche su domini con un bordo. I suoi risultati principali sono la soluzione del problema di Dirichlet in una palla con la formula di Poisson, quella dell'equazione del calore con il nucleo del calore e quella dell'equazione delle onde in $\mathbb{R}^3$ con la formula di Kirchhoff. Oltre a questo libro serve N4, *Equazioni differenziali*. N11 parte da N9 e studia le soluzioni deboli delle equazioni ellittiche negli spazi di Sobolev, come gli spazi $H^s$ della Sezione 8.7. Il suo risultato principale è il teorema di De Giorgi, Nash e Moser: una soluzione di questo tipo è hölderiana anche quando i coefficienti sono soltanto limitati e misurabili.

## N12, *Teoria spettrale*

I moltiplicatori del Capitolo 12 sono funzioni di $-\Delta$, lette con la trasformata. L'equazione del calore applica $e^{t\Delta}$, e l'equazione di Schrödinger applica $e^{it\Delta}$. N12 dà un senso preciso alle funzioni di questo tipo per ogni operatore autoaggiunto, limitato o no. Il suo risultato principale è il teorema spettrale per gli operatori autoaggiunti non limitati, insieme al teorema di Stone sui gruppi unitari. Torna anche all'oscillatore armonico della Sezione 11.3, le cui autofunzioni sono le funzioni di Hermite della Sezione 6.4.

## N13, *Analisi armonica*

La Sezione 6.6 ha presentato la trasformata di Hilbert, e la Sezione 6.7 la trasformata su $L^p$. Il Capitolo 2 ha usato la funzione massimale di N6 per le medie di una serie di Fourier. N13 dimostra le disuguaglianze che stanno alla base di questi strumenti: la disuguaglianza massimale, i teoremi di interpolazione di Riesz-Thorin e di Marcinkiewicz, e la disuguaglianza di Hausdorff-Young. Il suo risultato principale è il teorema di Calderón e Zygmund: la trasformata di Hilbert e gli operatori simili sono limitati su $L^p(\mathbb{R}^n)$ per $1 < p < \infty$. Tratta anche il teorema di Carleson, che questo libro enuncia senza dimostrazione.

## N23, *Funzioni speciali, asintotica e approssimazione*

Il Capitolo 7 ha sommato la funzione theta, e la Sezione 6.4 ha presentato le funzioni di Hermite. N23 studia la funzione gamma, le funzioni di Bessel e i polinomi ortogonali, con i metodi che danno l'ordine di grandezza di una somma o di un integrale quando un parametro cresce. Il suo risultato principale è il teorema tauberiano di Wiener, che si basa sulla trasformata di Fourier di $L^1(\mathbb{R})$ e porta al teorema dei numeri primi. Oltre a questo libro serve N4.

## N24, *Equazioni integrali*

Il Capitolo 12 ha risolto un'equazione di convoluzione sulla retta dividendo le trasformate. Su una semiretta la stessa equazione è un'equazione di Wiener-Hopf, e la sua matrice sulla circonferenza è una matrice di Toeplitz. N24 risolve queste equazioni. Il suo risultato principale è il teorema dell'indice di Gohberg e Krein: un operatore di Toeplitz con un simbolo continuo che non si annulla sulla circonferenza è di Fredholm, e il suo indice è l'opposto dell'indice della curva descritta dal simbolo rispetto a $0$.

## C6, *Elaborazione dei segnali*

La Sezione 7.6 ha dimostrato il teorema del campionamento, il Capitolo 9 ha costruito la trasformata rapida di Fourier, e la Sezione 11.7 ha misurato un segnale nel tempo e in frequenza insieme. C6 usa questi strumenti su suoni e immagini. Progetta filtri, studia la trasformata discreta in pratica e prosegue con le wavelet e la compressione dei dati. Oltre a questo libro servono C3, *Algebra lineare numerica*, P1, *Probabilità*, e C4, *Ottimizzazione*.

## D8, *Combinatoria additiva*

Il Capitolo 9 ha costruito la trasformata di Fourier di un gruppo abeliano finito, e la Sezione 11.6 ha mostrato che una funzione e la sua trasformata non possono avere entrambe un supporto piccolo. D8 usa la trasformata su gruppi grandi, come $\mathbb{Z}/N\mathbb{Z}$ e $\mathbb{F}_2^n$, per trovare progressioni aritmetiche in insiemi densi di interi. Dimostra il teorema di Roth, e il suo risultato principale è il teorema polinomiale di Freiman-Ruzsa del 2023. Oltre a questo libro servono D7, *Combinatoria estremale*, N16, *Teoria ergodica*, A3, *Gruppi*, e P5, *Teoria dell'informazione*.

## Accanto a questo libro

Cinque libri che non sono prerequisiti incontrano questo libro nelle sue sezioni di collegamento. N4, *Equazioni differenziali*, sviluppa in seni le soluzioni dei problemi al contorno, e la Sezione 2.9 lo riprende; separa anche le variabili nelle equazioni della Sezione 12.7. N10, *Sistemi dinamici*, dimostra di nuovo il teorema di Weyl della Sezione 4.4 con la teoria ergodica, e la Sezione 4.8 lo riprende. P3, *Teoria della probabilità*, usa la trasformata di una densità come funzione caratteristica (Sezione 5.8) ed enuncia il teorema di Bochner (Sezione 10.8). C1, *Analisi numerica*, calcola il polinomio trigonometrico interpolante della Sezione 7.7 e studia il suo aliasing. A8, *Rappresentazioni dei gruppi finiti*, porta la trasformata del Capitolo 9 ai gruppi non abeliani, e la Sezione 9.8 lo riprende.

## Libri

Stein e Shakarchi, *Fourier Analysis: An Introduction*, tratta le serie di Fourier, la trasformata su $\mathbb{R}$ e $\mathbb{R}^n$ e i gruppi abeliani finiti allo stesso livello di questo libro. Si chiude con il teorema di Dirichlet sui numeri primi nelle progressioni aritmetiche. Katznelson, *An Introduction to Harmonic Analysis*, tratta le serie sulla circonferenza più a fondo. Prosegue con la trasformata sulla retta, le algebre di Banach e i gruppi abeliani localmente compatti. Körner, *Fourier Analysis*, è fatto di molti capitoli brevi, con la storia e le applicazioni alla probabilità, alle equazioni differenziali e alla teoria dei numeri.
