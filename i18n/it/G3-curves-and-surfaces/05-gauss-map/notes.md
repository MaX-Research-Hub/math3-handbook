---
title: Note
source: content/G3-curves-and-surfaces/05-gauss-map/notes.md
source_hash: "c0690d30"
translator: agent
reviewed_by: ""
---

## Storia

Eulero iniziò la teoria della curvatura delle superfici nella sua memoria tra i *Mémoires de Berlin* del 1760, pubblicata nel 1767 [@euler1767b]. Tagliò una superficie con i piani per la sua normale in un punto e trovò che le curvature delle sezioni hanno la forma $L + M\cos 2\phi + N\sin 2\phi$. Quindi tre sezioni determinano tutte le altre, e le sezioni di curvatura massima e minima sono perpendicolari. Scrisse il raggio di una sezione a partire dal raggio massimo e dal raggio minimo: è l'@eq:gmap-euler (@exr:gmap-euler1767).

Meusnier lesse la sua memoria sulla curvatura delle superfici all'Accademia di Parigi nel febbraio 1776, e la memoria fu pubblicata nel 1785 [@meusnier1785]. Attribuisce a Eulero le sezioni normali e aggiunge quelle obblique. Una sezione per un piano che forma l'angolo $\omega$ con il piano tangente ha raggio $R'\sin\omega$, dove $R'$ è il raggio della sezione normale con la stessa tangente. Tutte queste circonferenze stanno su una sfera, e questo è il @thm:gmap-meusnier (@exr:gmap-meusnier1785). Dimostrò anche che la sfera è l'unica superficie con i due raggi principali uguali in tutti i punti. Trovò il catenoide e l'elicoide come superfici con raggi opposti uguali, un tema che il Capitolo 11 riprende.

Charles Dupin fu allievo di Monge all'École polytechnique. Nei suoi *Développements de géométrie* del 1813 introdusse l'indicatrice, la conica nel piano tangente in cui i quadrati dei raggi sono i raggi di curvatura delle sezioni normali [@dupin1813]. Studiò le tangenti coniugate e scoprì che la somma dei loro raggi di curvatura è la stessa per tutte le coppie (@exr:gmap-dupin1813). Il libro contiene la relazione dell'Istituto di Francia su questo lavoro. La relazione osserva che le generatrici dell'iperboloide e del paraboloide iperbolico sono gli asintoti dell'indicatrice. Dice che Monge chiamava ombelichi i punti con raggi uguali. Olinde Rodrigues pubblicò il teorema del @thm:gmap-rodrigues nel 1815.

Gauss definì l'applicazione nella sfera e scrisse la seconda forma con le lettere $D$, $D'$, $D''$. Trovò la misura di curvatura come rapporto tra aree sulla sfera e sulla superficie [@gauss1827]. Il Capitolo 6 parte da questo rapporto.

## Dove porta

Il Capitolo 6 prende il determinante e la semitraccia dell'operatore di forma, la curvatura gaussiana $K = k_1k_2$ e la curvatura media $H = (k_1 + k_2)/2$, e le calcola per molte superfici. Il Capitolo 7 dimostra che la prima e la seconda forma fondamentale soddisfano le equazioni di Gauss e di Codazzi-Mainardi, e che determinano la superficie a meno di un moto rigido. Lì il teorema di Gauss dice che $K$ dipende solo dalla prima forma, anche se le curvature principali non dipendono solo da questa. Il Capitolo 8 usa la curvatura normale per definire le geodetiche, le curve con l'accelerazione normale alla superficie. Le superfici minime, con $k_1 + k_2 = 0$ in tutti i punti, sono l'oggetto del Capitolo 11. In dimensioni superiori l'operatore di forma di un'ipersuperficie è un'applicazione autoaggiunta di ogni spazio tangente, e il teorema spettrale dà le sue curvature principali nello stesso modo.

## Altri libri

[@docarmo2016, Sezioni 3-2 e 3-3] definisce l'applicazione di Gauss, la seconda forma fondamentale, la curvatura normale e le curvature principali, e le calcola in coordinate locali. Include le linee di curvatura, le direzioni asintotiche, l'indicatrice di Dupin e il teorema sui punti ombelicali. [@pressley2010, Capitoli 7 e 8] definisce la seconda forma fondamentale con lo stesso segno di qui, e tratta la curvatura normale, il teorema di Eulero, il teorema di Rodrigues e i punti ombelicali. Mathlib ha le applicazioni lineari autoaggiunte come `LinearMap.IsSymmetric`, con autovalori reali e una base ortonormale di autovettori, e gli autovalori delle matrici hermitiane come `Matrix.IsHermitian.eigenvalues` [@mathlib2026]. Non ha l'applicazione di Gauss né la seconda forma fondamentale di una superficie in $\mathbb{R}^3$.
