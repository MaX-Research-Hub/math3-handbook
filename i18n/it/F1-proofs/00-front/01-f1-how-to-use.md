---
title: Come usare questo libro
source: content/F1-proofs/00-front/01-f1-how-to-use.md
source_hash: "6a846534"
translator: agent
reviewed_by: ""
---

Quattro carte sono su un tavolo e mostrano E, K, 4 e 7. Ogni carta ha una lettera su un lato e un numero intero sull'altro. Quali carte devi girare per verificare la regola «se una carta ha una vocale su un lato, allora ha un numero pari sull'altro lato»? Nel 1968 lo psicologo Peter Wason scoprì che poche persone girano la carta 7, e la carta 7 è una delle due che devi girare. Il numero $n^2 + n + 41$ è primo per ogni $n$ da 0 a 39, e per $n = 40$ vale $1681 = 41 \cdot 41$. Quindi quaranta verifiche non provano un'affermazione su tutti gli $n$. Ci sono 25 primi fino a 100 e 1229 fino a 10000. Euclide dimostrò circa 2300 anni fa che la lista non finisce mai, con una dimostrazione di poche righe. Bob pubblica i numeri 3233 e 17. Alice trasforma il suo messaggio 65 in $65^{17} \bmod 3233 = 2790$ e lo invia in chiaro. Bob, che sa che $3233 = 61 \cdot 53$, può riportare 2790 a 65, e per numeri grandi solo lui può farlo. Un hotel con una stanza per ogni numero naturale è pieno, eppure accetta un nuovo ospite. I numeri razionali si possono mettere in una lista, ma nessuna lista contiene tutti i numeri reali. Questo libro spiega ciascuno di questi fatti. Insegna il linguaggio della matematica, fatto di enunciati, quantificatori, insiemi, funzioni e relazioni, e le forme comuni di dimostrazione. Poi li usa sugli interi, sui primi e sugli insiemi infiniti. Il suo traguardo è una coppia di teoremi sulla grandezza degli insiemi. Il teorema di Cantor (@thm:cantor-power-set) dice che nessuna funzione da un insieme $A$ al suo insieme delle parti $P(A)$ è suriettiva, quindi non esiste un infinito più grande di tutti. Il teorema di Schröder-Bernstein (@thm:schroeder-bernstein) dice che due insiemi hanno la stessa grandezza quando ciascuno ammette una funzione iniettiva nell'altro. Il Capitolo 10 dimostra a parole entrambi i teoremi, e la Sezione 10.9 li legge in Lean, un programma che controlla le dimostrazioni. Nel Capitolo 12 scrivi brevi dimostrazioni tue in Lean. La @fig:f1-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:f1-chapter-graph {fig=f1-front-chapter-graph width=0.95}
(I dodici capitoli di questo libro in quattro parti, con titoli brevi. Ogni parte usa la Parte I, che perciò è disegnata come una striscia sotto le altre. La Parte IV usa tutte le parti precedenti, e perciò è disegnata come una striscia sopra le Parti II e III. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima.)
:::

## Perché leggerlo

A scuola hai incontrato dimostrazioni di alcuni fatti, come il teorema di Pitagora e la dimostrazione che $\sqrt2$ è irrazionale. Quasi tutte le regole, però, ti sono state date già pronte, e tu le hai usate nei calcoli. Nei libri più avanzati di matematica ogni pagina enuncia un teorema e lo dimostra. Questo libro è il passo tra le due cose. Ti insegna a leggere una dimostrazione, a controllare ogni passo e a scrivere una dimostrazione che un'altra persona possa controllare.

La prima parte del libro rende esatte le parole di una dimostrazione. «Se», «e», «o», «non», «per ogni» e «esiste» hanno ciascuno un significato fisso, e impari a negare un enunciato e a trovare il suo contronominale. Poi vengono le forme comuni di dimostrazione: la dimostrazione diretta, la dimostrazione per contronominale, la dimostrazione per assurdo, la dimostrazione per casi e il controesempio, che mostra che un'affermazione è falsa. La seconda parte dà gli oggetti che ogni libro successivo usa: insiemi, funzioni, relazioni, classi di equivalenza e ordini. La terza parte dimostra fatti sugli interi che hai usato dalla scuola. Ogni intero maggiore di 1 ha una sola scomposizione in primi, l'algoritmo di Euclide trova il massimo comun divisore e le congruenze fanno funzionare il cifrario RSA. L'ultima parte confronta le grandezze degli insiemi infiniti e costruisce gli interi e i razionali a partire dai naturali. Poi torna alle dimostrazioni stesse: come leggerle, come scriverle e come controllarle in Lean.

Alla fine del libro potrai:

- scrivere la tavola di verità di un enunciato, stabilire se due enunciati sono equivalenti e verificare se un ragionamento è valido;
- negare un enunciato con quantificatori annidati e spiegare perché l'ordine dei quantificatori conta;
- scegliere una dimostrazione diretta, per contronominale, per assurdo o per casi, e scriverla per intero;
- dimostrare che due insiemi sono uguali e lavorare con unioni, intersezioni, complementari, insiemi delle parti e prodotti;
- dimostrare che una funzione è iniettiva, suriettiva o biiettiva e trovarne l'inversa, le immagini e le controimmagini;
- dimostrare che una relazione è una relazione di equivalenza o un ordine parziale e lavorare con classi di equivalenza e insiemi quoziente;
- dimostrare un enunciato per induzione, per induzione forte o per il principio di buon ordinamento e definire una successione per ricorsione;
- eseguire l'algoritmo di Euclide e la sua versione estesa, risolvere congruenze lineari e usare il teorema cinese del resto e i teoremi di Fermat ed Eulero;
- dimostrare che un insieme è numerabile o più che numerabile e dimostrare i teoremi di Cantor e di Schröder e Bernstein;
- costruire gli interi e i razionali come insiemi quoziente di coppie, e dire perché i razionali hanno buchi;
- riconoscere gli errori comuni in una dimostrazione e trasformare una breve dimostrazione su carta in una dimostrazione in Lean.

## A chi è destinato questo libro

Il libro è per studenti del primo anno universitario che hanno finito la matematica scolastica e per studenti forti degli ultimi anni di scuola. È anche per programmatori, ingegneri e scienziati che usano la matematica e vogliono leggere le dimostrazioni nei libri e negli articoli. Sette libri successivi partono da questo. F2, *Logica*, F3, *Teoria degli insiemi*, T1, *Teoria elementare dei numeri*, N1, *Analisi*, e D1, *Matematica discreta*, hanno bisogno solo di questo libro. F4, *Matematica formale*, e A3, *Gruppi*, hanno bisogno di questo libro e di A1, *Algebra lineare*. Tutti e sette sono già scritti. Molti studenti leggono A1, *Algebra lineare*, nello stesso anno di questo libro. A1 scrive dimostrazioni complete fin dal primo capitolo e usa i Capitoli 4, 5 e 7 di questo libro, insieme alla Sezione 2.5 sull'esistenza e unicità e alla Sezione 3.4 sulla dimostrazione per assurdo.

Ti serve S24, *Precalcolo*, e con esso i libri scolastici precedenti. Il libro ne usa parecchi. Da S3, S4 e S10 usa la divisione con resto, i primi e la scomposizione in primi, il massimo comun divisore e le regole delle frazioni. Da S11 e S15 usa le regole dell'algebra, i numeri pari e dispari scritti con le lettere e le equazioni lineari e di secondo grado. Da S12 usa il teorema di Pitagora e le radici quadrate. Da S17 usa le funzioni, i loro grafici, la loro composizione e le loro inverse, e gli intervalli e i valori assoluti. Da S20 usa le somme con $\sum$, e da S6 e S20 i decimali periodici. Fai prima il test della @sec:f1-are-you-ready. Richiede circa 40 minuti. Ogni risposta indica la sezione che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

Il libro non richiede analisi né algebra lineare. Pochi esempi usano i numeri reali e gli intervalli della retta dei numeri, come si usa a scuola. N1, *Analisi*, parte dai buchi che la Sezione 11.5 trova nei razionali e aggiunge gli estremi superiori che li riempiono.

## Com'è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve, come le quattro carte del Capitolo 1 e l'hotel del Capitolo 10.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri scolastici che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con un esempio con numeri piccoli che puoi controllare a mano. Poi dà definizioni, teoremi con dimostrazioni complete ed esempi svolti. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Nove metodi sono scritti come passi numerati, come la tavola di verità di una formula, l'algoritmo di Euclide, l'elevamento a potenza per quadrati e l'accoppiamento di Cantor. I Capitoli 1 e 7-11 hanno anche programmi nel linguaggio Go, per la maggior parte di questi metodi e per qualche altro. I programmi sono nella cartella `examples/F1` del sorgente del libro, nel modulo `github.com/tamnd/math3-handbook/examples`. I pacchetti sono `truthtable`, `recursion`, `euclid`, `base`, `sieve`, `modpow`, `crt`, `rsa`, `pairing`, `calkinwilf` e `decimals`, nell'ordine in cui i capitoli li usano per la prima volta. Ogni pacchetto ha test che confrontano i programmi con risposte che puoi trovare a mano. I programmi usano solo la libreria standard di Go, quindi non ti serve nient'altro per eseguirli.
6. Riquadri con il titolo «In Lean», nei Capitoli da 1 a 11. Il riquadro dà il nome di un teorema in Lean e il suo enunciato così come Lean lo legge. Le Sezioni 1.6, 2.6, 3.7, 5.7, 7.7, 10.9 e 11.7 ti insegnano a leggere questi enunciati e brevi dimostrazioni. Il Capitolo 12 mette insieme i pezzi, così che tu possa scrivere dimostrazioni di questo tipo.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove conducono nella matematica successiva e nel software, e altri libri.
9. Un riepilogo, con una tabella dei simboli del capitolo.
10. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e molte hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da libri classici. Gli esercizi contrassegnati (Calcola) ti chiedono di eseguire un programma del capitolo, modificarlo e spiegare ciò che vedi. Gli esercizi contrassegnati (Lean) danno un enunciato in Lean con la parola `sorry` al posto della dimostrazione e ti chiedono di completare la dimostrazione. Il libro ha 212 esercizi, e ognuno ha una soluzione o un suggerimento alla fine del capitolo.
11. «Parliamone»: domande da discutere con un amico o in gruppo, un'idea da spiegare a chi non ha letto il capitolo e un piccolo progetto da mostrare agli altri.

## Come leggere

Prova il problema prima di andare avanti. Le quattro carte del Capitolo 1 e l'hotel del Capitolo 10 sono lì per essere provati, e il capitolo acquista più senso quando hai un'idea tua. Scrivi l'idea e controllala quando il capitolo dà la risposta.

Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, coprila e prova a trovare l'idea per qualche minuto. Chiediti che cosa dice l'enunciato, quale forma di dimostrazione gli si adatta e che cosa puoi supporre. Mentre leggi la dimostrazione, controlla ogni passo e provalo su un esempio con numeri piccoli. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue. La Sezione 12.1 rende preciso questo metodo, ma puoi usarlo fin dalla prima pagina. Se non riesci a riscrivere la dimostrazione, hai trovato il passo che non hai capito. Quasi tutte le dimostrazioni di questo libro sono brevi, una volta vista l'idea. Alcune sono più lunghe, come la dimostrazione del teorema fondamentale dell'aritmetica nella Sezione 9.3 e la dimostrazione del teorema di Schröder-Bernstein nella Sezione 10.7. Alla prima lettura, segui il piano di una dimostrazione del genere e torna ai dettagli più tardi.

Scrivi le tue dimostrazioni per intero, in frasi complete. Una dimostrazione è un testo per un lettore, e un elenco di simboli non è ancora una dimostrazione. Di' che cosa supponi, di' che cosa vuoi dimostrare e dai il motivo di ogni passo. Poi leggi la tua dimostrazione come la leggerebbe uno sconosciuto. La Sezione 12.3 elenca cinque errori comuni: il viceversa al posto dell'enunciato, un caso mancante, quantificatori nell'ordine sbagliato, una divisione per zero e il ragionamento circolare. Impara a cercarli nelle tue dimostrazioni a partire dal Capitolo 3.

Esegui i programmi Go dei Capitoli 1 e 7-11 sugli esempi del libro, poi su esempi tuoi. Un programma può verificare un'affermazione su un milione di casi, e la Sezione 3.6 mostra perché questa non è comunque una dimostrazione. Ma un programma trova in fretta un controesempio quando ce n'è uno, e ti dà numeri su cui provare una dimostrazione.

Usa Lean come secondo lettore. Lean accetta una dimostrazione solo quando ogni passo è corretto, e ti mostra quale obiettivo resta in ogni punto. Non devi installare nulla: la Sezione 1.6 usa l'editor web all'indirizzo live.lean-lang.org. Quando Lean rifiuta un passo, scopri perché, e spesso il motivo rivela un buco anche nella dimostrazione su carta. Lean non controlla che un enunciato dica ciò che intendevi, perciò la Sezione 12.6 ti insegna a leggere un enunciato con attenzione.

Le dimostrazioni si studiano meglio insieme. Spiega una dimostrazione a un amico e scopri il passo che hai saltato. Chiedi a un amico di leggere la tua dimostrazione e scopri dove non è chiara. Le domande di «Parliamone» alla fine di ogni capitolo sono scritte per questo.

## Notazione

Il libro scrive $\mathbb{N}$ per i numeri naturali $0, 1, 2, \dots$, con 0 incluso, come fa Lean. $\mathbb{Z}$, $\mathbb{Q}$ e $\mathbb{R}$ sono gli interi, i razionali e i reali, e $\mathbb{Z}^*$ è $\mathbb{Z}$ senza 0. Le frecce $\Rightarrow$ e $\Leftrightarrow$ stanno per «se, allora» e «se e solo se». F2, *Logica*, scrive $\to$ per «se, allora» nelle sue formule, e lo dice.

Alcuni simboli hanno due usi. Il segno $\equiv$ significa equivalenza logica nel Capitolo 1 e congruenza modulo $n$ dal Capitolo 6 in poi. Il segno $\preceq$ è un ordine parziale nel Capitolo 6 e «grande al più come» per gli insiemi nel Capitolo 10. $f^{-1}(T)$ è la controimmagine di un insieme $T$, che esiste per ogni funzione. $f^{-1}$ da solo è la funzione inversa, che esiste solo per una biiezione.

La composta $g \circ f$ applica prima $f$ e poi $g$. $P(A)$ è l'insieme delle parti di $A$, $A^c$ è il complementare di $A$ e $A \subsetneq B$ dice che $A$ è un sottoinsieme di $B$ ed è diverso da $B$. Il riepilogo di ogni capitolo elenca i suoi simboli, con la sezione in cui ciascuno compare per la prima volta.

Un riferimento come «Sezione 9.3» indica una sezione di questo libro, e «S10, Sezione 8.4» una sezione di S10.

## Le quattro parti

La Parte I, Capitoli da 1 a 3, è logica e dimostrazione: enunciati e connettivi, quantificatori e forme di dimostrazione. La Parte II, Capitoli da 4 a 6, dà insiemi, funzioni e relazioni, con relazioni di equivalenza, insiemi quoziente e ordini. La Parte III, Capitoli da 7 a 9, riguarda i numeri: induzione e ricorsione, gli interi con la divisione e il massimo comun divisore, e i primi con le congruenze e RSA. La Parte IV, Capitoli da 10 a 12, dà la cardinalità con il traguardo, costruisce gli interi e i razionali a partire dai naturali e finisce con la lettura e la scrittura delle dimostrazioni, anche in Lean.

La Parte IV usa tutte le parti precedenti. Il Capitolo 10 usa le funzioni del Capitolo 5 e l'induzione del Capitolo 7, e la Sezione 10.4 usa i primi delle Sezioni 9.2 e 9.3. Il Capitolo 11 usa gli insiemi quoziente del Capitolo 6, l'induzione del Capitolo 7, il massimo comun divisore del Capitolo 8 e il principio dei cassetti della Sezione 10.2. Il Capitolo 12 usa i Capitoli da 1 a 3 e 7, e i suoi esempi vengono dai Capitoli 4, 5, 8 e 11.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi e ciascuno porta a un gruppo di libri successivi. Tutti i libri nominati qui sono scritti.

- Il nucleo, per ogni lettore: Capitoli da 1 a 7 e 10. La Sezione 10.4 usa i primi delle Sezioni 9.2 e 9.3 in una dimostrazione, che puoi prendere per buona.
- Un corso di un semestre: Capitoli da 1 a 10, con il Capitolo 12, su come leggere e scrivere dimostrazioni, se c'è tempo.
- Il percorso verso N1, *Analisi*: Capitoli da 1 a 8, 10 e 11. Il Capitolo 1 di N1 usa gli estremi superiori della Sezione 6.7, gli insiemi numerabili del Capitolo 10 e i buchi nei razionali della Sezione 11.5.
- Il percorso verso D1, *Matematica discreta*: Capitoli da 1 a 10. D1 conta con le funzioni del Capitolo 5, l'induzione e il teorema binomiale del Capitolo 7, e il principio dei cassetti della Sezione 10.2. Usa i primi e la funzione di Eulero del Capitolo 9 per inclusione-esclusione.
- Il percorso verso T1, *Teoria elementare dei numeri*, e A3, *Gruppi*: Capitoli da 1 a 9, con le Sezioni 10.1 e 10.2 sul principio dei cassetti per T1. A3 richiede tutto questo libro e usa soprattutto i Capitoli da 5 a 9. Ha bisogno anche di A1, *Algebra lineare*.
- Il percorso verso F2, *Logica*, e F3, *Teoria degli insiemi*: tutti e dodici i capitoli. F2 usa soprattutto i Capitoli 1, 2, 7, 10 e 11. F3 usa soprattutto i Capitoli da 4 a 7, 10 e 11, e le sue sezioni su Lean usano il Capitolo 12.
- Il percorso verso F4, *Matematica formale*: tutti e dodici i capitoli, e soprattutto il Capitolo 12. F4 ha bisogno anche di A1, *Algebra lineare*.
