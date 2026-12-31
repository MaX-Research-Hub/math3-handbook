---
title: Dove andare avanti
source: content/G13-schemes/99-back/02-g13-where-next.md
source_hash: "3eb3e6a1"
translator: agent
reviewed_by: ""
---

Ora puoi trattare un anello come uno spazio e un'equazione su $\mathbb{Z}$ come una famiglia di curve. Puoi incollare schemi, prendere prodotti fibrati e verificare con anelli di valutazione se un morfismo è proprio. Puoi trasformare un modulo graduato in un fascio, un fibrato in rette in un'applicazione allo spazio proiettivo e un funtore in uno schema. Hai dimostrato che i morfismi proiettivi sono propri. Queste competenze aprono diverse strade, e ciascuno dei libri seguenti ha bisogno di altri libri.

## G14 Cohomology of Schemes

Questo libro si è fermato più volte alla stessa domanda. Una sezione di un fascio quoziente non deve provenire da una sezione del fascio stesso. La Sezione 8.9 ha mostrato che un fascio coerente sullo spazio proiettivo ha abbastanza sezioni dopo un twist per un $n$ grande. G14 dimostra che un twist del genere elimina anche l'ostacolo. Misura l'ostacolo con i gruppi $H^i(X, \mathcal{F})$ e li calcola per lo spazio proiettivo. I gruppi spiegano i termini del teorema di Riemann-Roch di G7. Il traguardo è la dualità di Serre su uno schema di Cohen-Macaulay proiettivo, con il teorema di Riemann-Roch per le curve e per le superfici. G14 ha bisogno anche di A10 Algebra omologica.

## A11 Algebraic Groups

La Sezione 12.6 ha descritto $\operatorname{GL}_n$ come un funtore i cui valori sono gruppi. A11 studia gli schemi in gruppi affini di tipo finito su un campo. Il suo traguardo è la classificazione dei gruppi riduttivi spezzati con i loro dati radicali. Ha bisogno anche di A9 Algebre di Lie e di A10.

## X6 Condensed Mathematics

La Sezione 11.8 ha incollato moduli lungo un'applicazione fedelmente piatta, che prende il posto di un ricoprimento aperto. X6 prende questi ricoprimenti di spazi compatti e definisce un insieme condensato come un fascio per essi. Trova così un'ottima algebra per i gruppi topologici, e il funtore dei punti della Sezione 12.2 ne è il primo modello. Ha bisogno anche di A10 e di N7 Analisi funzionale.

## G19 Étale Cohomology

Hai contato i punti degli schemi su campi finiti in molti capitoli. I morfismi étale della Sezione 10.8 svolgono il ruolo di intorni aperti piccoli, che la topologia di Zariski non possiede. G19 costruisce una teoria coomologica da essi. Il suo traguardo è la formula delle tracce di Grothendieck e Lefschetz, che conta i punti con le tracce, e ne segue che la funzione zeta di una varietà è razionale. G19 ha bisogno di G14.

## G22 Birational Geometry

La Sezione 7.7 ha fatto lo scoppiamento di un sottoschema chiuso, quindi una varietà ha molti modelli proiettivi. G22 cerca quello migliore e usa il fascio canonico della Sezione 10.10 per confrontarli. Il suo traguardo è l'esistenza di modelli minimi per coppie klt di tipo log generale. Ha bisogno di G14 e di G15 Geometria complessa.

## G23 Stacks and Moduli

Lo spazio di Grassmann del Capitolo 12 è uno schema i cui punti sono i sottospazi di uno spazio. Per le curve di genere $g$ uno tale schema non esiste, poiché una curve può avere automorfismi. Uno stack conserva gli automorfismi, e la discesa della Sezione 11.8 è lo strumento per definirlo. Il traguardo di G23 è il teorema di Deligne e Mumford: le curve stabili di genere $g \geq 2$ formano uno stack liscio proprio su $\mathbb{Z}$. Ha bisogno di G14 e di A11.

## Altri libri

Cinque libri ricoprono gran parte del materiale di questo, ciascuno con il proprio ordine e il proprio taglio.

- R. Hartshorne, *Geometria algebrica*, tratta gli schemi nel secondo capitolo. È breve e gran parte della teoria sta negli esercizi. Dopo questo libro puoi cominciare da quegli esercizi.
- R. Vakil, *The Rising Sea: Fondamenti di geometria algebrica*, costruisce la teoria attraverso molti esercizi, con molti suggerimenti su come ragionarci.
- U. Görtz e T. Wedhorn, *Geometria algebrica I: Schemi*, dà dimostrazioni complete in grande generalità. Elenca quali proprietà dei morfismi sono stabili per cambio di base e composizione.
- D. Eisenbud e J. Harris, *Geometria degli schemi*, è un libro di esempi: punti doppi, famiglie, limiti piatti e schemi su $\mathbb{Z}$, con molte figure.
- D. Mumford, *Il libro rosso delle varietà e degli schemi*, passa dalle varietà agli schemi in tre capitoli, e mostra le figure dietro le definizioni.

Rileggi i tuoi appunti con una domanda in mente. Per ogni teorema, sopravvive a un cambio di base? Le fibre ridotte possono diventare punti doppi quando estendi il campo, e uno schema connesso può spezzarsi in pezzi. La proprietà e la liscezza sopravvivono. Quindi un enunciato su una curve su $\mathbb{Q}$ spesso ha una forma migliore come enunciato su una famiglia su $\mathbb{Z}$.
