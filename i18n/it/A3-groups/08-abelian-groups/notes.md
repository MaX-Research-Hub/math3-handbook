---
title: Note
source: content/A3-groups/08-abelian-groups/notes.md
source_hash: "84438085"
translator: agent
reviewed_by: ""
---

## Storia

Il teorema di struttura fu trovato prima che la nozione di gruppo fosse consolidata, per cui le sue prime formulazioni riguardano casi particolari. [Carl Friedrich Gauss]{.idx} dimostrò una prima forma del caso finito nel 1801, nel suo lavoro sulle forme quadratiche [@gauss1801]. [Henry John Stephen Smith]{.idx} studiò sistemi di equazioni lineari e congruenze in interi nel 1861 [@smith1861]. Ridusse una matrice a coefficienti interi alla forma diagonale del @thm:fab-smith e descrisse i suoi elementi mediante i massimi comuni divisori dei minori, come nella @prop:fab-smith-minors. Ciò risolve il caso di un gruppo dato da un numero finito di generatori e relazioni, e la forma di Smith porta il suo nome. [Ferdinand Georg Frobenius]{.idx} estese la riduzione alle matrici di polinomi nel 1879 [@frobenius1879], il che porta alla forma canonica razionale di A2.

Frobenius e [Ludwig Stickelberger]{.idx} enunciarono e dimostrarono il teorema per i gruppi abeliani finiti nel linguaggio dei gruppi. Il loro articolo fu presentato nel 1878 e apparve nel 1879 [@frobeniusstickelberger1879]. Dimostrarono che un gruppo abeliano finito è prodotto di gruppi ciclici di ordine potenza di un primo, e che tali ordini sono determinati dal gruppo, come nel @cor:fab-elementary e nel @thm:fab-uniqueness.

## Dove porta questo capitolo

Il Capitolo 9 taglia un gruppo finito in pezzi semplici, e per un gruppo abeliano i pezzi sono i gruppi $\mathbb{Z}/p$, uno per ogni fattore primo dell'ordine, contati con la loro molteplicità. Il Capitolo 10 costruisce i gruppi risolubili a partire da pezzi abeliani. A4 dimostra il teorema di struttura una volta per tutte per i moduli su un dominio a ideali principali, nel suo Capitolo 9. Il caso di $\mathbb{Z}$ è questo capitolo, e il caso di $F[x]$ dà la forma canonica razionale di A2, come spiega l'ultima sezione di questo capitolo. I gruppi $U(n)$ della @sec:fab-applications riappaiono nella teoria dei numeri, dove una radice primitiva rende gli elementi invertibili modulo $p$ le potenze di un numero.

## Altri libri

[@dummitfoote2004, Sezione 5.2] dimostra il teorema di struttura per i gruppi abeliani finitamente generati ed elenca i gruppi abeliani di ordine piccolo, e [@dummitfoote2004, Capitolo 12] lo dimostra per i moduli su un dominio a ideali principali, con la forma di Smith. [@rotman1995, Capitoli 6 e 10] trattano i gruppi abeliani finiti e poi quelli finitamente generati, con i gruppi abeliani liberi.
