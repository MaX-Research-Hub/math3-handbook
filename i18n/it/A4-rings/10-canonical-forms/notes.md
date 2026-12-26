---
title: Note
source: content/A4-rings/10-canonical-forms/notes.md
source_hash: "7422048f"
translator: agent
reviewed_by: ""
---

## Storia

Camille Jordan trovò la sua forma canonica nel 1870, nel suo libro sulle sostituzioni [@jordan1870]. Lavorò sui campi $\mathbb{Z}/p$, poiché studiava i gruppi di sostituzioni lineari su di essi, e ridusse una sostituzione a blocchi con un autovalore ciascuno. Karl Weierstrass aveva già classificato i fasci di forme bilineari sui numeri complessi nel 1868 mediante i loro divisori elementari [@weierstrass1868]. Jordan e Kronecker discussero nel 1874 su quale dei due approcci fosse quello giusto [@brechenmacher2007]. L'@exr:canf-weierstrass tratta il teorema di Weierstrass per i fasci con una matrice invertibile.

Ferdinand Georg Frobenius unì i due approcci nel 1879 [@frobenius1879]. Ridusse matrici di interi e di polinomi a una forma diagonale mediante operazioni elementari. Dimostrò che $A$ e $B$ sono simili esattamente quando $xI - A$ e $xI - B$ hanno gli stessi fattori invarianti, e scrisse la forma razionale a blocchi, con le matrici compagne. La sua dimostrazione usava l'algebra delle matrici, senza moduli. L'@exr:canf-frobenius riprende il suo massimo comune divisore dei minori.

Emmy Noether e la sua scuola capirono che i gruppi abeliani e le matrici sono due casi di un'unica teoria, i moduli su un dominio a ideali principali [@noether1927]. Con questo punto di vista, il teorema di struttura del Capitolo 9 dà immediatamente la forma razionale, la forma di Jordan e il teorema di A3. Questo capitolo segue tale punto di vista. I libri moderni di algebra presentano le forme canoniche in questo modo [@lang2002].

## Dove porta questo capitolo

Il metodo della @sec:canf-finite-fields conta le classi di coniugio di $\mathrm{GL}_n$ su un campo finito per ogni $n$. Le classi sono il punto di partenza per i caratteri di questi gruppi, un argomento di A8. Il modulo $V_T$ è anche il primo esempio di un modulo su un anello che non è $\mathbb{Z}$. A6 studia i moduli su anelli non commutativi, come gli anelli di gruppo di A8, dove il teorema di struttura del Capitolo 9 non vale più in questa forma.

L'algebra lineare numerica evita la forma di Jordan. Una piccola variazione degli elementi può cambiare i blocchi, quindi la forma non può essere calcolata in virgola mobile. Gli algoritmi lavorano con la forma di Schur di A2, che è stabile.

## Altri libri

[@dummitfoote2004, Capitolo 12] dimostra il teorema di struttura nella Sezione 12.1 e deriva la forma canonica razionale nella Sezione 12.2 e la forma di Jordan nella Sezione 12.3, come fa questo capitolo. [@hoffmankunze1971, Capitolo 7] dimostra il teorema di scomposizione ciclica con vettori e sottospazi, e calcola i fattori invarianti da $xI - A$ alla fine. [@lang2002, Capitolo XIV] tratta un endomorfismo di uno spazio vettoriale attraverso il modulo $V_T$, con il medesimo dizionario.
