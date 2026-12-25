---
title: Come usare questo libro
source: content/F7-type-theory/00-front/01-f7-how-to-use.md
source_hash: "dd9586f6"
translator: agent
reviewed_by: ""
---

Quando Lean accetta una dimostrazione, che cosa ha verificato e perché dovremmo credergli? F4 Matematica formale ti ha insegnato a scrivere dimostrazioni che Lean accetta. Usava le regole di Lean come le incontra un utente: i termini hanno tipi, una proposizione è un tipo i cui termini sono le sue dimostrazioni, e un piccolo programma, il kernel, controlla ogni termine di prova. Questo libro presenta quelle regole come sistemi formali e dimostra teoremi su di essi. Parte dal λ-calcolo, un calcolo di funzioni senza nessun tipo. Aggiunge i tipi passo dopo passo fino a raggiungere la teoria dei tipi di Lean e, lungo la strada, dimostra che i sistemi sono coerenti. La @fig:f7-chapter-graph mostra le quattro parti del libro, i capitoli di ciascuna e il modo in cui le parti dipendono l'una dall'altra.

::: figure fig:f7-chapter-graph {fig=f7-front-chapter-graph width=0.95}
Le quattro parti di questo libro e i capitoli di ciascuna. Una freccia da una parte a un'altra dice che la seconda parte usa la prima. Una freccia che segue da una catena di altre frecce non viene disegnata, così le parti formano una catena. La Parte I, in grigio, contiene il λ-calcolo e i tipi semplici che ogni parte successiva usa. Il nucleo del libro è formato dai Capitoli 1, 2, 3, 5, 7 e 8.
:::

## Perché leggerlo

Una dimostrazione in Lean è un termine, e controllare la dimostrazione significa controllare il tipo del termine. Questa idea, che le dimostrazioni sono programmi e le proposizioni sono tipi, è la corrispondenza di Curry e Howard. Unisce due discipline che avevano preso strade separate: la logica di F2, con le sue deduzioni e le sue regole, e la teoria dei programmi, con le sue funzioni e la loro valutazione. Ciascuna delle due spiega l'altra. Un passo di valutazione elimina una deviazione da una dimostrazione, così una dimostrazione che non si può più semplificare è un programma che ha finito il suo lavoro. Una logica è coerente quando i suoi programmi terminano sempre, perché una dimostrazione chiusa di un enunciato falso dovrebbe finire in un valore del tipo vuoto, e il tipo vuoto non ha valori.

Il traguardo del libro è un teorema di questo genere. Il teorema di normalizzazione di Girard dice che ogni termine del Sistema F, il λ-calcolo con tipi che quantificano su tutti i tipi, non ha riduzioni infinite. Quindi la logica proposizionale intuizionistica del secondo ordine, la logica del Sistema F, è coerente. La dimostrazione richiede un'idea nuova, i candidati di riducibilità, perché il metodo che funziona per i tipi semplici entra in un circolo non appena un tipo può quantificare su sé stesso. Lo stesso circolo ritorna nell'universo `Prop` di Lean, che pure quantifica su sé stesso.

La seconda metà del libro costruisce la teoria dei tipi di Lean: tipi dipendenti, tipi induttivi con i loro ricursori, il calcolo delle costruzioni induttive e una gerarchia di universi. Mostra perché un tipo di tutti i tipi porta a una contraddizione, che cos'è il tipo identità e come lo legge l'univalenza, che cosa controlla il kernel di Lean e di che cosa si fida. Si chiude con la forza dell'intero sistema: Lean dimostra che ZFC è coerente, e ZFC con infiniti cardinali inaccessibili dimostra che Lean è coerente.

Quando hai finito il libro, potrai:

- scrivere λ-termini con nomi e con indici di de Bruijn, sostituire senza cattura e dimostrare il teorema di Church-Rosser;
- tipare un termine del λ-calcolo con tipi semplici, trovarne il tipo principale e dimostrare la normalizzazione forte con il metodo di Tait;
- trasformare una dimostrazione in deduzione naturale in un λ-termine e viceversa, e leggere un passo di riduzione come l'eliminazione di una deviazione da una dimostrazione;
- dimostrare l'eliminazione del taglio per un calcolo dei sequenti della logica proposizionale intuizionistica, e usarla per dimostrare la proprietà della sottoformula e la decidibilità della logica;
- programmare con tipi polimorfi nel Sistema F e leggere un teorema gratuito da un tipo;
- dimostrare il teorema di normalizzazione di Girard con i candidati di riducibilità, e dire perché la dimostrazione non si può fare nell'aritmetica del secondo ordine;
- controllare i tipi di termini con tipi Π e tipi Σ, e decidere l'uguaglianza definizionale per normalizzazione;
- scrivere il ricursore di un tipo induttivo a partire dai suoi costruttori, e dire perché un costruttore non può prendere un argomento di tipo negativo;
- enunciare le regole del calcolo delle costruzioni induttive e metterle in corrispondenza con le dichiarazioni di Lean;
- spiegare gli universi di Lean, l'impredicatività di `Prop` e l'irrilevanza delle dimostrazioni, e seguire il paradosso di Girard nella forma breve di Hurkens;
- dimostrare le leggi del gruppoide per il tipo identità per induzione sui cammini, enunciare l'assioma di univalenza e dire perché contraddice `Prop` di Lean;
- dire che cosa controlla il kernel di Lean e di che cosa si fida, dimostrare il teorema di Diaconescu ed elencare gli assiomi che un teorema usa;
- spiegare perché una teoria dei tipi normalizzante è coerente, e confrontare la forza di Lean con quella di ZFC.

## A chi è rivolto questo libro

Il libro è per studenti del terzo anno universitario che hanno finito F2 Logica e F4 Matematica formale. È anche per adulti che studiano da soli e vogliono sapere perché ci si può fidare di un assistente di dimostrazione, con dimostrazioni complete, molte figure e programmi da eseguire. I programmatori che vogliono la teoria dietro i linguaggi funzionali tipati possono seguire un percorso più breve (vedi «Percorsi di lettura» più avanti). F11 Teoria omotopica dei tipi, F13 Teoria della dimostrazione e F24 Formalizzazione su larga scala partono da questo libro.

Ti serve la deduzione naturale di F2 per la logica proposizionale e del primo ordine, con le sue ipotesi aperte e scaricate, la differenza tra logica intuizionistica e classica, la condizione sulla variabile propria e gli enunciati dei teoremi di incompletezza. Da F4 ti serve saper leggere e scrivere termini e dimostrazioni brevi in Lean 4. Ti serve anche conoscere i tipi funzione, i tipi funzione dipendenti, gli universi `Prop` e `Type`, i tipi induttivi e i loro ricursori, l'uguaglianza definizionale e i tre assiomi di Lean. Fai prima il test della @sec:f7-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione di F2 o di F4 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come si sviluppa un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi. Quando il libro enuncia un teorema senza dimostrarlo lo dice, e indica una fonte. Una casella con il titolo «Attenzione» segnala un errore facile da commettere. Una dimostrazione lunga, come una dimostrazione di normalizzazione, comincia con il suo piano in passi numerati e una tabella dei predicati che definisce.
5. Algoritmi. Ogni capitolo dà un piccolo verificatore dei tipi o normalizzatore in Go per il calcolo del capitolo. Ogni programma stampa il suo lavoro passo per passo: una riduzione come lista di termini, una tipizzazione come albero di deduzione, un controllo di uguaglianza definizionale come i passi di normalizzazione su entrambi i lati. Le tracce hanno la stessa forma delle deduzioni e delle tabelle del testo. I programmi stanno nella cartella `examples/F7` dei sorgenti del libro, con test che controllano ogni traccia che il testo stampa. Molte figure del libro sono disegnate dall'uscita di un programma di questo genere.
6. Lean. Ogni capitolo incontra di nuovo il suo calcolo in Lean 4, il sistema che hai usato in F4. Un numerale di Church è un termine Lean, un tipo Π è un `∀` di Lean, un ricursore è `Nat.rec`, e gli assiomi di un teorema sono l'uscita di `#print axioms`. Ogni blocco Lean del testo è stato controllato da Lean, e puoi digitarlo e vedere lo stesso giudizio. Le caselle con il titolo «In Lean» danno il nome di un teorema in Lean o nella libreria Mathlib, e il suo enunciato come Lean lo legge. Mathlib non ha il λ-calcolo e non ha il Sistema F, così le versioni formali dei teoremi principali del libro sono lavoro nuovo nella libreria che accompagna il libro.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
9. Un riassunto.
10. Esercizi su una scala di quattro passi. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e da libri classici. Ogni capitolo ha un esercizio da fare con i programmi del capitolo e un esercizio da fare in Lean. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

## Come leggere

Esegui il verificatore prima di leggere la dimostrazione. Una regola di tipizzazione è breve, ed è facile leggerla senza vedere che cosa fa. Digita nel verificatore del capitolo un termine del testo, eseguilo e confronta la sua deduzione con quella stampata sulla pagina. Poi cambia un tipo e guarda dove fallisce il controllo e perché.

Scrivi ogni termine in tre modi. Un termine di questo libro si può scrivere su carta con i nomi, dare al programma in Go con gli indici di de Bruijn e dare a Lean con la sua sintassi. Quando i tre non coincidono, uno di loro contiene un errore, e trovarlo insegna più che la coincidenza.

Tieni distinti i due livelli. La maggior parte dei teoremi di questo libro riguarda un calcolo: dice che ogni termine di un sistema ha una certa proprietà. La dimostrazione di un teorema di questo genere è una dimostrazione ordinaria per induzione, sui termini, sui tipi o sulle deduzioni, e non un termine del sistema. Quando il testo dimostra un teorema in Lean, costruisce un modello del calcolo dentro Lean e dimostra il teorema sul modello. La maggior parte degli errori in questa materia nasce dal confondere il calcolo che si studia con la logica che lo studia.

Leggi «per induzione sulla deduzione» tenendo la deduzione davanti a te. Una dimostrazione per induzione sulle deduzioni ha un caso per ogni regola. Il testo espande il caso che porta l'idea e lascia i casi di routine come esercizi con soluzione. Scrivi per intero un caso di routine prima di andare avanti.

## Notazione

Un λ-termine si scrive $\lambda x.M$, con l'applicazione $M\,N$ a sinistra e il corpo della $\lambda$ il più a destra possibile; $\lambda x{:}A.M$ è la forma con un tipo. $M[x := N]$ è la sostituzione di $N$ a $x$ in $M$; F2 scriveva $\varphi[t/x]$ per la stessa operazione sulle formule. $M \to_\beta N$ è un passo β-riduzione, $M \twoheadrightarrow_\beta N$ una sequenza di passi e $M =_\beta N$ è la conversione, e gli stessi simboli con η o βη aggiungono la η-riduzione. Un contesto è $\Gamma = x_1 : A_1, \ldots, x_n : A_n$, e $\Gamma \vdash M : A$ dice che $M$ ha tipo $A$ in $\Gamma$. I tipi semplici si costruiscono da tipi base $o, p, q$ con $A \to B$, con prodotti $A \times B$ e somme $A + B$. Nel Sistema F, $\forall X.A$ è un tipo polimorfo, $\Lambda X.M$ un'astrazione di tipo e $M\,A$ un'applicazione di tipo. $\Pi(x : A).B$ e $\Sigma(x : A).B$ sono i tipi dipendenti, che Lean scrive `(x : A) → B` e `(x : A) × B`. $\Gamma \vdash A \equiv B$ dice che $A$ e $B$ sono uguali per definizione. Gli universi sono `Sort u`, `Prop` e `Type u`, come in F4. $\mathrm{Id}_A(a, b)$ è il tipo identità, $\mathrm{refl}_a$ il suo costruttore e $J$ il suo eliminatore, e $A \simeq B$ è un'equivalenza tra tipi. Un sequente si scrive $\Gamma \Rightarrow A$. $\mathrm{SN}$ è l'insieme dei termini fortemente normalizzanti, e $\nu(M)$ è la lunghezza della riduzione più lunga di $M$. Un riferimento come «F2, Teorema 3.9» indica un enunciato numerato in F2.

## Le quattro parti

La Parte I, Capitoli da 1 a 4, riguarda il λ-calcolo e i tipi semplici. Il Capitolo 1 definisce il λ-calcolo non tipato, la sostituzione e gli indici di de Bruijn, e dimostra il teorema di Church-Rosser. Il Capitolo 2 aggiunge i tipi semplici, trova i tipi principali e dimostra con il metodo di Tait che ogni termine tipato è fortemente normalizzante. Il Capitolo 3 è la corrispondenza di Curry e Howard tra deduzione naturale e termini tipati, con la proprietà della sottoformula, il problema dell'abitante e i modelli di Kripke. Il Capitolo 4 dimostra l'eliminazione del taglio per un calcolo dei sequenti della logica proposizionale intuizionistica.

La Parte II, Capitoli 5 e 6, riguarda il polimorfismo. Il Capitolo 5 definisce il Sistema F, ci codifica i dati e dimostra il teorema di astrazione di Reynolds, dal quale seguono i teoremi gratuiti. Il Capitolo 6 dimostra il teorema di normalizzazione di Girard con i candidati di riducibilità, il traguardo del libro, e con esso la coerenza della logica proposizionale intuizionistica del secondo ordine.

La Parte III, Capitoli da 7 a 11, riguarda i tipi dipendenti. Il Capitolo 7 definisce i tipi Π e i tipi Σ, il λ-cubo e il calcolo delle costruzioni, e costruisce un verificatore dei tipi bidirezionale. Il Capitolo 8 studia i tipi induttivi, i loro ricursori, la positività stretta e i tipi W. Il Capitolo 9 mette tutto insieme nel calcolo delle costruzioni induttive e costruisce un piccolo kernel. Il Capitolo 10 studia gli universi, `Prop` impredicativo, l'irrilevanza delle dimostrazioni e il paradosso di Girard. Il Capitolo 11 studia il tipo identità, l'induzione sui cammini e l'assioma di univalenza.

La Parte IV, Capitoli 12 e 13, riguarda Lean e la forza della teoria dei tipi. Il Capitolo 12 legge il kernel di Lean: le sue espressioni, il suo controllo di uguaglianza definizionale, i quozienti e i tre assiomi. Il Capitolo 13 dimostra la coerenza per normalizzazione e per modelli, e colloca Lean tra le teorie degli insiemi.

## Percorsi di lettura

Puoi leggere il libro in ordine. I Capitoli 1, 2, 3, 5, 7 e 8 sono il nucleo, e la maggior parte dei percorsi comincia da essi. I percorsi che seguono aggiungono capitoli in base all'obiettivo che hai.

- Verso il traguardo: Capitoli 1, 2, 3, 5 e 6.
- Verso il kernel di Lean: il nucleo, poi i Capitoli 9, 10 e 12.
- Verso l'univalenza: il nucleo, poi i Capitoli 9, 10 e 11.
- Verso F13 Teoria della dimostrazione: Capitoli da 1 a 6, poi 9, 10 e 13.
- Per programmatori: il nucleo, poi il Capitolo 9.
- Un corso di un semestre: Capitoli da 1 a 3, 5, da 7 a 10 e 12.

Alcune sezioni chiudono un capitolo con la parola «Collegamento» nel titolo. Collegano il capitolo a un libro che non è un prerequisito di questo. I libri sono F5 Calcolabilità, per il λ-calcolo non tipato come modello di calcolo, e F6 Teoria delle categorie, per le categorie cartesiane chiuse, le trasformazioni naturali e le equivalenze tra categorie. Il terzo è F3 Teoria degli insiemi, per gli universi e i cardinali inaccessibili. Puoi saltarli, e nessun capitolo successivo ne ha bisogno.
