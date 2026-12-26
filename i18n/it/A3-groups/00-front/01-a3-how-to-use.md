---
title: Come usare questo libro
source: content/A3-groups/00-front/01-a3-how-to-use.md
source_hash: "2670ed3d"
translator: agent
reviewed_by: ""
---

Un quadrato ha otto simmetrie: quattro rotazioni e quattro riflessioni. Esegui una simmetria e poi un'altra, e il risultato è di nuovo una delle otto. Il cubo di Rubik ha più di $4 \times 10^{19}$ posizioni, e ogni posizione deriva dalla posizione iniziale con una sequenza di mosse. I numeri $1, 2, \dots, 12$ di un orologio si sommano con la regola $7 + 8 = 3$. Tutti e tre sono gruppi. Questo libro ti insegna a lavorare con i gruppi, a scomporre un gruppo finito in pezzi a cui puoi dare un nome e a decidere quali gruppi di un dato ordine esistono. L'ultimo capitolo elenca tutti i gruppi con al più 15 elementi e dimostra che l'elenco è completo. La @fig:a3-chapter-graph mostra le cinque parti del libro e come dipendono l'una dall'altra.

::: figure fig:a3-chapter-graph {fig=a3-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in cinque parti, con titoli brevi. Ogni parte usa la Parte I, per cui la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. La Parte II è usata dalle Parti III, IV e V, e la Parte V usa anche la Parte III.
:::

## Perché leggerlo

Un gruppo misura la simmetria: di una figura, di un cristallo, di un'equazione, di un rompicapo. Gli stessi pochi concetti spiegano perché il gioco del 15 ha posizioni che non puoi raggiungere e perché gli interi modulo $n$ si comportano come si comportano. Spiegano anche perché un polinomio di grado 5 può avere radici che nessuna formula per radicali può dare. Ogni libro successivo di algebra parte da qui, e così pure i libri di geometria e topologia che studiano la simmetria.

Quando hai finito il libro, puoi:

- lavorare con gruppi dati come simmetrie, come permutazioni, come matrici, con tabelle e con generatori e relazioni, e decidere se due gruppi piccoli sono isomorfi;
- usare sottogruppi e classi laterali, il teorema di Lagrange, sottogruppi normali, gruppi quoziente e i tre teoremi di isomorfismo;
- contare con le azioni di gruppo: orbite e stabilizzatori, l'equazione delle classi e il lemma di Burnside;
- dimostrare e usare i tre teoremi di Sylow;
- calcolare con permutazioni, dimostrare che il gruppo alternato $A_n$ è semplice per $n \ge 5$ e calcolare l'ordine di un gruppo di permutazioni a partire dai suoi generatori, incluso il gruppo del cubo di Rubik;
- costruire gruppi come prodotti diretti e semidiretti, e classificare i gruppi abeliani finitamente generati;
- scomporre un gruppo finito in pezzi semplici, e decidere se è risolubile o nilpotente;
- leggere una presentazione di un gruppo, e trovarne l'ordine con l'enumerazione delle classi laterali;
- elencare i 28 gruppi di ordine al più 15, e dimostrare che l'elenco è completo.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno completato F1, *Dimostrazioni*, e A1, *Algebra lineare*. È anche per adulti che studiano da autodidatti e vogliono la teoria dei gruppi che il resto della matematica usa. È il primo libro di algebra del secondo anno. A4, *Anelli*, A5, *Teoria di Galois*, G2, *Geometria classica*, e D8, *Combinatoria additiva*, partono da qui.

Ti serve tutto F1: dimostrazioni, insiemi e funzioni, relazioni di equivalenza e insiemi quoziente, induzione, divisibilità e congruenze. Ti servono i Capitoli 2-7 e 10 di A1: matrici e loro prodotti, sottospazi, basi, applicazioni lineari con i loro nuclei e immagini, determinanti, segno di una permutazione e matrici ortogonali. Molti lettori hanno anche letto D1, *Matematica discreta*, e A2, *Algebra lineare avanzata*. Questo libro non li richiede, ma indica dove si incontrano. Fai prima il test della @sec:a3-are-you-ready. Richiede circa 40 minuti. Ogni risposta indica la sezione di F1 o A1 che insegna la competenza, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è strutturato un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo utilizza.
4. Le sezioni. Ogni sezione inizia con una figura o un piccolo esempio numerico, e poi dà definizioni, teoremi con dimostrazioni complete e altri esempi. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi si trovano nella cartella `examples/A3` del sorgente del libro, con test che li verificano. Calcolano con permutazioni, trovano sottogruppi, contano orbite, determinano l'ordine di un gruppo di permutazioni, calcolano la forma di Smith di una matrice a coefficienti interi ed enumerano classi laterali.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva e altri libri.
8. Un riassunto.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Questo libro non ha riquadri con codice Lean. Molti dei suoi teoremi sono dimostrati anche in Lean, un programma che verifica ogni passo di una dimostrazione, nella libreria Lean della serie. F1, Capitolo 12 insegna a leggere Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea per conto tuo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Metti alla prova ogni definizione su gruppi piccoli. Le simmetrie di un triangolo e di un quadrato, gli interi modulo 12 e le permutazioni di quattro oggetti mostrano la maggior parte delle idee del libro. Scrivi le loro tabelle, disegna le loro figure e verifica ogni nuovo teorema su questi gruppi prima di leggerne la dimostrazione.

Il computer è utile per verificare calcoli con gruppi grandi, e i programmi Go del libro li eseguono quasi tutti. Fai prima a mano quelli piccoli.

## Notazione

Il prodotto di due elementi $g$ e $h$ di un gruppo si scrive $gh$, e l'elemento neutro è $e$. Per gruppi di numeri e di matrici l'elemento neutro è $1$ o $I$, e per gruppi abeliani scritti con $+$ è $0$. Gli interi modulo $n$ con l'addizione sono il gruppo $\mathbb{Z}/n\mathbb{Z}$, abbreviato in $\mathbb{Z}/n$. F1 scrive $\mathbb{Z}_n$ per lo stesso insieme. $C_n$ è un gruppo ciclico di ordine $n$ scritto con la moltiplicazione. $D_n$ è il gruppo delle $2n$ simmetrie di un poligono regolare con $n$ lati. Alcuni libri scrivono $D_{2n}$ per questo gruppo, con l'ordine nell'indice. $S_n$ è il gruppo di tutte le permutazioni di $\{1, \dots, n\}$, e $A_n$ è il suo sottogruppo delle permutazioni pari. $Q_8$ è il gruppo dei quaternioni, e $V_4$ è il gruppo di Klein a quattro elementi.

Le permutazioni sono funzioni, quindi un prodotto di permutazioni agisce da destra a sinistra: $\sigma\tau$ significa prima $\tau$, poi $\sigma$, come per la composizione $f \circ g$ in F1. Alcuni libri e alcuni programmi usano l'altro ordine, e il Capitolo 1 mostra come tradurre. Un riferimento come «F1, Sezione 9.5» punta a una sezione di F1.

## Le cinque parti

La Parte I, Capitoli 1-3, dà il linguaggio: gruppi e loro esempi, sottogruppi e classi laterali con il teorema di Lagrange, e omomorfismi, sottogruppi normali e gruppi quoziente con i teoremi di isomorfismo. La Parte II, Capitoli 4-6, lascia che un gruppo agisca su un insieme. Conta le orbite, dimostra l'equazione delle classi e i teoremi di Sylow, e studia i gruppi simmetrici e alternati e i rompicapi che essi modellano. La Parte III, Capitoli 7 e 8, costruisce nuovi gruppi come prodotti diretti e semidiretti, e classifica i gruppi abeliani finitamente generati con la forma di Smith di una matrice a coefficienti interi. La Parte IV, Capitoli 9 e 10, scompone un gruppo in pezzi semplici e chiede quali gruppi sono risolubili e quali sono nilpotenti. La Parte V, Capitoli 11 e 12, dà i gruppi per generatori e relazioni, e finisce con la classificazione dei gruppi di ordine al più 15.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi seguenti sono più brevi, e ciascuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli 1-5, Sezioni 6.1-6.3 e 6.6, Sezioni 7.1-7.3, e Capitolo 8.
- Il percorso verso A4, *Anelli*: Capitoli 1-3, Sezione 7.1 e Capitolo 8.
- Il percorso verso A5, *Teoria di Galois*: Capitoli 1-6, 9 e 10.
- Il percorso verso G2, *Geometria classica*: Capitoli 1-4, Sezioni 6.1-6.3, e Capitolo 7.
- Il percorso sui calcoli: Capitoli 1, 2 e 4, Sezione 6.7, Sezioni 8.3 e 8.4, Sezione 11.4 e Capitolo 12, con i programmi Go.
- Il percorso sui conteggi: Capitoli 1, 2 e 4, Sezioni 6.1 e 6.2, e Sezione 8.5.
