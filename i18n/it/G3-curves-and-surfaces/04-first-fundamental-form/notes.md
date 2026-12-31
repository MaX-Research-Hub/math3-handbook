---
title: Note
source: content/G3-curves-and-surfaces/04-first-fundamental-form/notes.md
source_hash: "0d7b8d75"
translator: agent
reviewed_by: ""
---

## Storia

Il risultato più antico del capitolo è l'area di una calotta. Nell'opera *Sulla sfera e il cilindro*, Libro I, Archimede dimostra che la superficie di una sfera è quattro volte quella del suo cerchio massimo (Proposizione 33). Dimostra anche che la superficie di una calotta è uguale a un cerchio che ha per raggio il segmento dal vertice della calotta alla circonferenza di base (Proposizioni 42 e 43) [@heath1897]. Sulla sfera unitaria questo segmento ha lunghezza $\sqrt{2h}$, quindi la calotta ha area $2\pi h$ come nell'@ex:ffm-cap.

Poi vengono le carte della Terra. Gerardus Mercator pubblicò la sua carta nautica nel 1569 ed Edward Wright ne calcolò la distanza tra i paralleli nel 1599 sommando le secanti delle latitudini (@exr:ffm-mercator-1569). Nel 1772 Lambert cercò in generale applicazioni che conservano gli angoli e applicazioni che conservano le aree [@lambert1772]. Trovò la proiezione conica conforme, con la proiezione di Mercatore e la proiezione stereografica come casi limite. Trovò anche la proiezione equiareale sul cilindro e la proiezione azimutale equiareale dell'@exr:ffm-lambert.

Gauss rispose nel 1822 al premio della società di Copenhagen con una soluzione generale [@gauss1825]. Un'applicazione è simile alla sua immagine nelle parti più piccole esattamente quando i coefficienti $E$, $F$, $G$ delle due superfici sono proporzionali. Con l'unità immaginaria riduce il problema a una funzione analitica arbitraria, che è il metodo delle coordinate isoterme (@exr:ffm-gauss1825). Nel suo articolo del 1827 Gauss scrive $a^2 + b^2 + c^2 = E$, insieme a $F$ e $G$, nell'Articolo 10, e lì osserva che $A^2 + B^2 + C^2 = EG - F^2$, che è l'@eq:ffm-gram [@gauss1827]. Nell'Articolo 12 scrive l'elemento lineare come $\sqrt{E\,dp^2 + 2F\,dp\,dq + G\,dq^2}$. Osserva che una superficie sviluppata su un'altra superficie ha $E = E'$, $F = F'$, $G = G'$, che è il nostro @thm:ffm-isometry-criterion.

L'indicatrice della @sec:ffm-maps prende il nome da Nicolas Auguste Tissot, che la usò nella seconda metà del XIX secolo per confrontare le proiezioni cartografiche.

## Dove porta

Il Capitolo 5 aggiunge una seconda forma quadratica su $T_{\mathbf{p}}S$, la seconda forma fondamentale, che misura come la superficie si piega nello spazio. Il Capitolo 6 le combina nella curvatura gaussiana e nella curvatura media. Il Capitolo 7 dimostra che la curvatura gaussiana dipende solo da $E$, $F$, $G$ e dalle loro derivate, quindi le isometrie locali la conservano. È per questo che la sfera non è localmente isometrica al piano e nessuna carta della Terra conserva tutte le lunghezze. Il Capitolo 8 trova le geodetiche, le curve della @def:ffm-length che sono localmente le più corte. Il Capitolo 11 dimostra il @thm:ffm-isothermal-existence per le superfici minime e mostra che la famiglia della @prop:ffm-helicoid-catenoid è formata da superfici minime. Il volume sulle varietà parte da una prima forma fondamentale su ogni spazio tangente, una metrica riemanniana, senza uno spazio circostante.

## Altri libri

[@docarmo2016, Sezioni 2-5 e 4-2] definisce la prima forma fondamentale e l'area, poi le isometrie e le applicazioni conformi, con il criterio in coefficienti. [@pressley2010, Capitolo 6] tratta le lunghezze delle curve, le isometrie, le applicazioni conformi e le applicazioni equiareali, e dimostra il teorema di Archimede con un'applicazione della sfera sul cilindro. Mathlib contiene le isometrie di spazi metrici e le applicazioni lineari conformi, e il teorema del cambio di variabili per gli integrali, ma non la prima forma fondamentale di una superficie in $\mathbb{R}^3$ [@mathlib2026].
