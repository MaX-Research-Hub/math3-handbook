---
title: Note
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/notes.md
source_hash: "ec1f5e63"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1753 Daniel Bernoulli sostenne che ogni movimento di una corda è una somma di onde sinusoidali, una per ogni tono [@bernoulli1753]. (Il volume è del 1753 ed fu stampato nel 1755.) I suoi indizi venivano dalla musica, poiché di una corda si sentono più toni insieme. Fourier trasformò il metodo in uno strumento per l'equazione del calore, con integrali per i coefficienti [@fourier1822]. Ernst Chladni sparse sabbia su lastre, ne sfregò il bordo con un archetto da violino e pubblicò nel 1787 immagini delle linee nodali [@chladni1787].

I polinomi armonici sulla sfera vengono dall'astronomia. Legendre e Laplace ne ebbero bisogno negli anni Ottanta del Settecento per l'attrazione di corpi quasi sferici. La memoria di Laplace sviluppa il potenziale in una serie di potenze sferiche nella @sec:psv-sphere [@laplace1785].

Weyl dimostrò la legge della @sec:psv-weyl nel 1912, con disuguaglianze tra gli autovalori di operatori integrali [@weyl1912]. Il titolo del suo articolo indica un motivo della domanda, la teoria della radiazione in una cavità. Lì bisogna contare le onde con frequenza minore di un valore dato. Nel 1920 Courant la dimostrò di nuovo con la formula min-max e con una stima dell'errore [@courant1920]. La dimostrazione con i cubi in questo capitolo segue la sua idea. L'articolo di Kac del 1966 chiedeva se si possa sentire la forma di un tamburo [@kac1966]. Gordon, Webb e Wolpert trovarono due tamburi con gli stessi toni [@gordonwebbwolpert1992].

## Dove porta

Il Capitolo 8 usa lo spazio dell'energia per il minimo che risolve $-\Delta u = f$, e il tasso $\lambda_1$ per il decadimento di un'energia. Il Capitolo 11 tratta le equazioni su tutto lo spazio, dove un integrale di Fourier prende il posto della serie. N11 sviluppa lo spazio dell'energia nella teoria degli spazi di Sobolev e dice quando le $\varphi_k$ sono continue fino al bordo. In N12 l'operatore $-\Delta$ su $V(U)$ diventa un esempio di operatore autoaggiunto non limitato.

## Altri libri

[@strauss2008, Capitoli 4-6, 10 e 11] contiene la separazione delle variabili, il disco e la sfera con molti problemi, e la formula min-max con la legge di Weyl per regioni piane. [@evans2010, Sezione 6.5] dimostra l'esistenza delle autofunzioni negli spazi di Sobolev e la proprietà della prima.

Mathlib contiene il teorema spettrale per operatori compatti autoaggiunti e `IsSelfAdjoint.hasEigenvector_of_isMinOn`, che trova un autovettore in un minimo del quoziente di Rayleigh [@mathlib2026]. Le autofunzioni del laplaciano su un aperto, la formula di Courant e la legge di Weyl non sono in Mathlib.
