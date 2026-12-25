---
title: Note
source: content/S23-vectors-and-complex-numbers/05-space/notes.md
source_hash: "e7c12920"
translator: agent
reviewed_by: ""
---

## Storia

Le lettere $\mathbf{i}$, $\mathbf{j}$ e $\mathbf{k}$ per i tre assi, che molti libri usano al posto di $\mathbf{e}_1$, $\mathbf{e}_2$ e $\mathbf{e}_3$, vengono dai quaternioni di William Rowan Hamilton. Hamilton ne scoprì le regole il 16 ottobre 1843, mentre camminava lungo un canale a Dublino, e le incise nella pietra di un ponte [@crowe1967]. Un quaternione ha una parte numerica e una parte con tre componenti lungo $i$, $j$ e $k$. Hamilton chiamò la seconda parte un vettore [@crowe1967].

Il prodotto di due vettori, come quaternioni, ha una parte numerica e una parte vettoriale. Negli anni Ottanta dell'Ottocento Josiah Willard Gibbs e Oliver Heaviside separarono le due parti e ne fecero due prodotti distinti [@crowe1967]. Il primo è il prodotto scalare di questo capitolo, salvo il segno. Il secondo è il prodotto vettoriale di A1, *Algebra lineare*. Negli anni Novanta dell'Ottocento seguì una lunga polemica sulle riviste tra i sostenitori dei quaternioni e quelli dei vettori, e vinsero i vettori [@crowe1967].

Le coordinate nel piano arrivarono per prime, con Fermat e Cartesio negli anni Trenta del Seicento [@stillwell2010, Capitolo 7]. Nello spazio, il passo da due numeri a tre è facile da fare, ma i disegni diventano più difficili. Per questo il capitolo disegna scatole.

## Dove porta questo capitolo

A1, *Algebra lineare*, aggiunge il prodotto vettoriale, che dà in un solo passo un vettore normale a un piano per tre punti. Si chiede anche dove si incontrano tre piani. È un sistema di tre equazioni in tre incognite, e i casi del @thm:space-two-lines ritornano lì in una forma nuova.

Nulla nelle formule di questo capitolo richiede esattamente tre componenti. Un elenco di quattro numeri ha modulo $\sqrt{x_1^2 + x_2^2 + x_3^2 + x_4^2}$ e un prodotto scalare con quattro termini. In A1 questi elenchi formano lo spazio $\mathbb{R}^4$, e anche lì rette, piani e distanze funzionano, benché nessuno riesca a disegnarli. La fisica usa una quarta coordinata per il tempo, e la grafica al computer ne usa una per muovere e proiettare immagini.

## Altri libri

Gelfand, Glagoleva e Kirillov [@gelfand1990] passano dalle coordinate su una retta al piano, allo spazio e poi a quattro dimensioni, con problemi per studenti. Strang e Herman [@strang2016, Sezioni 2.2 e 2.5] trattano i vettori nello spazio, rette e piani, con molti esempi svolti. Hefferon [@hefferon2020, Capitolo Uno, Sezione II] descrive rette e piani nello spazio con i vettori, come primo passo dell'algebra lineare.
