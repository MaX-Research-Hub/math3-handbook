---
title: Note
source: content/S24-precalculus/09-secant-slopes/notes.md
source_hash: "63cc1302"
translator: agent
reviewed_by: ""
---

## Storia

Pierre de Fermat trovò le tangenti e i valori massimi intorno al 1636, decenni prima che l'analisi avesse un nome. Per trovare il prodotto massimo $x(b - x)$, confrontò i valori in $x$ e in $x + e$, li trattò come quasi uguali, divise per $e$ e poi cancellò i termini che contenevano ancora $e$ [@fermat1679]. Questo è il metodo dell'@exr:sec-fermat. Usò la stessa idea per le tangenti alle curve, e le sue lettere circolarono a lungo prima di essere stampate, nel 1679 [@stillwell2010].

Isaac Newton e Gottfried Wilhelm Leibniz fecero di questi metodi l'analisi, tra gli anni Sessanta e Ottanta del Seicento. Newton parlò della velocità di una quantità variabile, la sua flussione, e Leibniz del rapporto tra due differenze infinitamente piccole. Entrambi ottennero la pendenza $n x^{n-1}$ di $x^n$ dal teorema del binomio, come nel @thm:sec-power. Eulero scrisse nel 1755 il primo manuale completo della materia. Calcolò le pendenze come rapporti di incrementi che si annullano e trovò le pendenze di $e^x$ e $\sin x$ nella forma di questo capitolo [@euler1755; @hairer2008].

Le quantità infinitamente piccole turbavano molti lettori. Nel 1734 il filosofo George Berkeley chiese come una quantità potesse essere diversa da zero quando si divide per essa, e zero quando la si cancella: l'obiezione del @pit:sec-zero. La risposta arrivò con il limite. Augustin-Louis Cauchy definì la pendenza nel 1823 come il limite delle pendenze delle rette secanti e dimostrò i suoi risultati con disuguaglianze del tipo usato nel @lem:sec-exp-bounds [@grabiner1983].

## Dove porta questo capitolo

N1 chiama derivata la pendenza di una curva e funzione derivata la funzione delle pendenze, scritta $f'$. N1 definisce il limite di una funzione direttamente e mostra che coincide con le successioni dei passi della @def:sec-slope. Dimostra le regole per i prodotti, come nell'@exr:sec-product, per i quozienti e per le composizioni. Dimostra il teorema del valor medio, di cui l'@exr:sec-chord-midpoint è un esempio: ogni retta secante è parallela a una qualche retta tangente. Il teorema sui massimi e minimi diventa il primo passo dell'ottimizzazione, e la retta tangente diventa l'approssimazione lineare del Capitolo 12 e il metodo di Newton per le equazioni. Il Capitolo 10 pone la seconda domanda dell'analisi, l'area sotto una curva, e il teorema fondamentale di N1 mostra che le due domande sono una l'inversa dell'altra. L'equazione «la derivata di $f$ è $f$» del @thm:sec-exp è la prima equazione differenziale, e da lì vengono la crescita e il decadimento in fisica e in biologia.

## Altri libri

Axler [@axler2012] e Simmons [@simmons1981] concludono i loro libri di precalcolo con i tassi medi di variazione e una prima occhiata alle pendenze delle curve. Wu [@wu2020c] tratta con cura la pendenza di una curva, con i limiti delle successioni. Rusczyk [@rusczyk2009] ha problemi sui tassi di variazione e sulle tangenti, e Gelfand, Glagoleva e Shnol [@gelfand1990b] insegnano a leggere da un grafico i tratti crescenti e decrescenti e i massimi e i minimi. Spivak [@spivak2008] è il passo successivo: un primo libro di analisi che definisce la derivata fin dall'inizio e dimostra ogni regola. Hairer e Wanner [@hairer2008] raccontano la storia dell'analisi con i problemi originali, e Stillwell [@stillwell2010] colloca Fermat, Newton e Leibniz nella storia della matematica.
