---
title: Note
source: content/A3-groups/07-products/notes.md
source_hash: "2fc20941"
translator: agent
reviewed_by: ""
---

## Storia

I prodotti semidiretti appaiono fin dalle prime ricerche sui gruppi di ordine piccolo. [Otto Hölder]{.idx} determinò nel 1893 tutti i gruppi il cui ordine ha le forme $p^3$, $pq^2$, $pqr$ e $p^4$ per primi $p$, $q$ e $r$ [@holder1893]. I gruppi di ordine $pq$ nella @sec:sdp-classify sono il caso più semplice di un simile elenco, e la maggior parte dei gruppi in tali elenchi è costruita a partire da gruppi ciclici mediante prodotti semidiretti.

Il teorema del @thm:sdp-schur-zassenhaus porta due nomi. [Issai Schur]{.idx} studiò le rappresentazioni proiettive dei gruppi finiti nel 1904 [@schur1904], e i suoi risultati forniscono un complemento nel caso in cui $N$ è contenuto nel centro di $G$. [Hans Zassenhaus]{.idx} enunciò il teorema generale nel suo manuale del 1937, attribuendolo a Schur [@zassenhaus1937]. Dimostrò inoltre che due complementi qualsiasi sono coniugati quando $N$ o $G/N$ è risolubile. Poiché $|N|$ e $|G/N|$ sono primi tra loro, uno di essi è dispari. Il teorema sull'ordine dispari di Feit e Thompson, dimostrato nel 1963, afferma che un gruppo di ordine dispari è risolubile, quindi i complementi sono sempre coniugati.

Lev Kaloujnine descrisse i $p$-sottogruppi di Sylow dei gruppi simmetrici nel 1948 [@kaloujnine1948]. La sua descrizione è il prodotto intrecciato iterato dell'@exr:sdp-sylow-iterated, scritto con polinomi su $\mathbb{Z}/p$. La descrizione del cubo di Rubik mediante prodotti intrecciati nella @sec:sdp-wreath è quella del libro di Joyner [@joyner2008], che dimostra a mano i tre invarianti e il viceversa. L'ordine del gruppo del cubo si può comunque trovare al calcolatore, come nel Capitolo 6 [@gap-rubik].

## Dove porta questo capitolo

Il Capitolo 8 scrive ogni gruppo abeliano finitamente generato come prodotto diretto di gruppi ciclici. Parte dalla scomposizione dell'@exr:sdp-coprime-split e dal teorema cinese dei resti del @thm:sdp-crt. Il Capitolo 9 scompone ogni gruppo finito in pezzi semplici mediante una serie di composizione, e il problema delle estensioni della @sec:sdp-extensions chiede come ricomporre i pezzi. Il Capitolo 10 costruisce i gruppi risolubili a partire da pezzi abeliani, e molti di essi, come i gruppi affini dell'@ex:sdp-examples, sono prodotti semidiretti. G2 usa il prodotto semidiretto $\mathbb{R}^2 \rtimes \mathrm{O}(2)$ per descrivere le isometrie del piano, e i prodotti intrecciati di questo capitolo descrivono le simmetrie dei cubi e di altri poliedri.

## Altri libri

[@dummitfoote2004, Sezioni 5.4 e 5.5] trattano i prodotti diretti e semidiretti e li usano per classificare i gruppi di ordine piccolo, come nell'@exr:sdp-order-twelve. [@rotman1995, Capitoli 6 e 7] trattano i prodotti diretti e le estensioni, con prodotti intrecciati e una dimostrazione del teorema di Schur-Zassenhaus. [@joyner2008] usa i prodotti intrecciati per studiare il cubo di Rubik e altri rompicapi.
