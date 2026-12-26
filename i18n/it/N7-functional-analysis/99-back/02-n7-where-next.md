---
title: Dove andare dopo
source: content/N7-functional-analysis/99-back/02-n7-where-next.md
source_hash: "4b0705c2"
translator: agent
reviewed_by: ""
---

Ora sai calcolare le norme di funzioni e di operatori, e decidere se uno spazio normato è completo o riflessivo. Sai usare il teorema di Hahn-Banach, il principio di limitatezza uniforme e il teorema dell'applicazione aperta, e conosci le topologie debole e debole\*. Sai calcolare lo spettro di un operatore e dimostrare l'alternativa di Fredholm e il teorema spettrale per gli operatori compatti autoaggiunti. Hai incontrato le algebre di Banach con la trasformata di Gelfand, e le distribuzioni. Queste competenze aprono diverse strade.

## N8, *Analisi di Fourier*

Il Capitolo 2 ha sviluppato una funzione in una base ortonormale, e il Capitolo 12 ha costruito le distribuzioni. N8 porta avanti entrambe le idee. Dimostra il teorema di Plancherel, che dice che la trasformata di Fourier è un'applicazione unitaria di $L^2(\mathbb{R}^n)$. Estende la trasformata alle distribuzioni temperate, una classe più piccola delle distribuzioni del Capitolo 12. Costruisce anche la dualità di Pontryagin dei gruppi abeliani localmente compatti, che comincia con la trasformata di Gelfand di $\ell^1(\mathbb{Z})$ nel Capitolo 11. Oltre a questo libro richiede N5, *Analisi complessa*.

## N12, *Teoria spettrale*

Il Capitolo 10 ha dimostrato il teorema spettrale per gli operatori compatti autoaggiunti. La maggior parte degli operatori della fisica non è compatta, e molti non sono nemmeno limitati, come $-d^2/dx^2$ su $L^2(\mathbb{R})$. N12 dimostra il teorema spettrale per gli operatori autoaggiunti limitati e poi per quelli non limitati, con il teorema di Stone sui gruppi unitari. Estende il principio min-max della Sezione 10.3 e la legge di Weyl della Sezione 10.7. Parte da N8.

## N9, *Equazioni alle derivate parziali*, e N11, *Equazioni ellittiche*

Il Capitolo 12 ha trovato la soluzione fondamentale del laplaciano nel piano. N9 risolve le tre equazioni modello di Laplace, del calore e delle onde, e N11 studia le soluzioni deboli delle equazioni ellittiche negli spazi di Sobolev. N11 usa il teorema di Lax-Milgram della Sezione 2.7 e gli operatori compatti del Capitolo 9. N9 parte da N8 e da N4, *Equazioni differenziali*, e N11 parte da N9.

## N15, *Analisi complessa in più variabili*

La Sezione 12.8 ha mostrato che le funzioni olomorfe su un insieme aperto di $\mathbb{C}$ formano uno spazio di Fréchet. N15 studia le funzioni olomorfe di più variabili. Il suo traguardo principale è il teorema di Hörmander, che risolve l'equazione $\bar\partial$ con gli spazi di Hilbert e gli aggiunti dei Capitoli 2 e 8. Richiede anche N5 e G4, *Varietà*.

## N16, *Teoria ergodica*

La Sezione 7.5 ha trovato una misura di probabilità invariante per ogni applicazione continua di uno spazio metrico compatto, e la Sezione 4.7 ha costruito i limiti di Banach. N16 studia i sistemi che conservano una misura. Dimostra il teorema ergodico medio in uno spazio di Hilbert e il teorema ergodico puntuale, e il suo traguardo è il teorema di Szemerédi sulle progressioni aritmetiche. Richiede anche N10, *Sistemi dinamici*, e P3, *Teoria della probabilità*.

## N20, *Teoria geometrica della misura*

Il Capitolo 7 ha dimostrato che la palla unitaria di uno spazio duale è compatta nella topologia debole\*, e il duale di $C(K)$ è uno spazio di misure. N20 applica questa compattezza alle misure e alle correnti, che sono duali delle forme differenziali. Dimostra il teorema di compattezza di Federer e Fleming e la regolarità delle superfici di area minima. Richiede anche N11, *Equazioni ellittiche*, e G4.

## Probabilità: P6 e P8

Le variabili casuali a varianza finita formano lo spazio di Hilbert $L^2$ di uno spazio di probabilità. P6, *Calcolo stocastico*, costruisce l'integrale di Itô come isometria in questo spazio. Il nucleo $\min(x, y) - xy$ dell'operatore $K$ è la covarianza del ponte browniano. Le autofunzioni $\sqrt{2}\sin(n\pi x)$ di $K$ sviluppano il ponte browniano, con coefficienti gaussiani indipendenti di varianza $1/(n^2\pi^2)$. Questo è lo sviluppo di Karhunen-Loève, e il teorema di Mercer della Sezione 10.6 è il suo passo principale. P8, *Probabilità in dimensione alta*, maggiora le norme operatore delle matrici casuali, con reti di punti sulla sfera unitaria. P6 richiede anche P4, *Processi stocastici*, e P8 richiede P3.

## C17, *Analisi convessa*

Il Capitolo 4 ha separato insiemi convessi con iperpiani chiusi, e la Sezione 7.7 ha dimostrato il teorema di Krein-Milman. C17 parte dalla separazione in dimensione infinita e costruisce i coniugi convessi, i sottodifferenziali e la dualità di Fenchel e Rockafellar. Si conclude con i metodi a punti interni per l'ottimizzazione. Richiede anche C4, *Ottimizzazione*.

## F22, *Estrazione di dimostrazioni*, e X6, *Matematica condensata*

Molte dimostrazioni di questo libro dicono che un limite esiste senza dare una stima. F22, *Estrazione di dimostrazioni*, ricava stime da dimostrazioni di questo tipo con la logica, negli spazi metrici, normati e di Hilbert, con il teorema ergodico medio come caso di studio. Richiede anche F13, *Teoria della dimostrazione*. Gli spazi vettoriali topologici del Capitolo 12 non formano una categoria abeliana, quindi alcuni strumenti dell'algebra non funzionano con loro. X6, *Matematica condensata*, li sostituisce con gli spazi vettoriali condensati, che formano una categoria abeliana, e dimostra il teorema principale degli spazi vettoriali liquidi. Richiede anche A10, *Algebra omologica*, e G13, *Schemi*.

## Accanto a questo libro

Tre libri che non sono prerequisiti incontrano questo libro nelle sue sezioni di collegamento. N4, *Equazioni differenziali*, risolve i problemi di Sturm-Liouville che la Sezione 10.8 colloca sotto il teorema spettrale. N5, *Analisi complessa*, dà lo spazio di Hardy della Sezione 8.7, il teorema dei numeri primi della Sezione 11.7 e le funzioni olomorfe della Sezione 12.8. C4, *Ottimizzazione*, usa la separazione di insiemi convessi alla quale rimanda la Sezione 4.8.

## Libri

Brezis, *Functional Analysis, Sobolev Spaces and Partial Differential Equations*, copre gran parte dei Capitoli da 1 a 10 allo stesso livello e prosegue con gli spazi di Sobolev e le equazioni ellittiche. Rudin, *Functional Analysis*, parte dagli spazi vettoriali topologici e tratta le distribuzioni, la trasformata di Fourier, le algebre di Banach e la teoria spettrale degli operatori su uno spazio di Hilbert. Lax, *Functional Analysis*, copre lo stesso materiale di questo libro e molto altro, con molte applicazioni nell'analisi e nelle equazioni differenziali.
