---
title: Come usare questo libro
source: content/G13-schemes/00-front/01-g13-how-to-use.md
source_hash: "1b5b7122"
translator: agent
reviewed_by: ""
---

L'equazione $x^2 + y^2 = 1$ ha coefficienti interi, quindi puoi cercarne le soluzioni in ogni anello commutativo. Su $\mathbb{R}$ formano una circonferenza. Sul campo $\mathbb{F}_5$ ci sono 4 soluzioni, su $\mathbb{F}_7$ ce ne sono 8, e modulo 8 ce ne sono 16. Su $\mathbb{F}_2$ accade qualcosa di diverso: il polinomio $x^2 + y^2 - 1$ è il quadrato $(x + y + 1)^2$. Quindi le soluzioni formano una retta, e l'equazione conta ogni suo punto due volte.

G7 Varietà algebriche lavora su un campo algebricamente chiuso alla volta e conserva solo l'insieme degli zeri. Quindi tratta queste soluzioni come oggetti separati e non riesce a vedere che la retta conta due volte. Uno schema le contiene tutte in un unico oggetto. Lo schema dell'equazione $x^2 + y^2 = 1$ si trova sopra lo spettro di $\mathbb{Z}$, lo spazio i cui punti sono i numeri primi e un punto in più per il campo $\mathbb{Q}$. La parte dello schema sopra il primo 5 è la curva su $\mathbb{F}_5$, e la parte sopra il primo 2 è la retta doppia.

Il punto $(3/5, 4/5)$ sta sulla circonferenza e ha un valore modulo ogni primo tranne 5. In 5 esce dal piano. Ora aggiungi i punti all'infinito e prendi l'equazione $x^2 + y^2 = z^2$. Il punto diventa $(3 : 4 : 5)$, e modulo 5 è $(3 : 4 : 0)$, un punto all'infinito. In questo modo ogni punto razionale ha un valore modulo ogni primo, così nessun punto va perso. Questo è un caso della tappa fondamentale del libro: i morfismi proiettivi sono propri. La @fig:g13-chapter-graph mostra i dodici capitoli del libro e quattro modi di leggerli.

::: figure fig:g13-chapter-graph {fig=g13-front-chapter-graph width=0.95}
I dodici capitoli di questo libro, con titoli brevi, divisi in quattro fasce, una per parte. In ogni colonna una riga ha un quadrato per ogni sezione del capitolo, in ordine da sinistra a destra. Un quadrato pieno è una sezione del percorso di lettura che la colonna indica, e un quadrato vuoto è una sezione che il percorso lascia fuori. Ogni capitolo usa il capitolo che lo precede, quindi leggi ogni percorso dall'alto in basso.
:::

## Perché leggerlo

Una curva del piano ha punti e funzioni su di essa che puoi sommare e moltiplicare. Anche gli interi si possono sommare e moltiplicare, e i numeri primi assomigliano un po' a punti. La classe di 90 modulo il primo $p$ è come il valore di una funzione in $p$. Questa funzione è nulla in 2, 3 e 5, e in 3 è nulla due volte. Nell'Ottocento Dedekind e Weber usarono questa analogia tra campi dei numeri e curve. Il linguaggio degli schemi, che Grothendieck costruì a partire dal 1958 circa, la trasforma in un teorema: entrambi i lati sono dello stesso tipo di spazio.

Uno schema differisce da una varietà in tre modi. Ha un punto per ogni ideale primo, quindi una curva irriducibile è la chiusura di un suo punto. Le sue funzioni possono essere nilpotenti, quindi uno schema ricorda che una retta tangente incontra una curva due volte. Può stare sopra un anello qualsiasi, quindi una sola equazione su $\mathbb{Z}$ è una famiglia con una curva per ogni numero primo. Ciascuno di questi tre fatti rende più breve qualche enunciato di G7 e geometrico qualche enunciato di teoria dei numeri.

La tappa fondamentale del libro è il teorema che i morfismi proiettivi sono propri. Un morfismo di tipo finito è proprio quando i limiti esistono, sono unici e lo restano dopo ogni cambio di base. La dimostrazione usa il criterio valutativo per i morfismi propri, che chiede limiti di questo tipo solo sopra anelli di valutazione. Su $\mathbb{Z}$ dice che una soluzione razionale di equazioni omogenee si può ridurre modulo ogni numero primo.

Alla fine del libro potrai:

- descrivere i punti, la topologia e le funzioni dello spettro di un anello che viene dall'aritmetica o dalla geometria;
- incollare schemi e morfismi e stabilire se uno schema è affine;
- calcolare prodotti fibrati e fibre e trovare i primi cattivi di un'equazione su $\mathbb{Z}$;
- stabilire se un morfismo è affine, finito, quasifinito, di tipo finito, separato o proprio;
- usare i criteri valutativi ed estendere un punto su un campo a un punto su un anello di valutazione;
- costruire Proj di un anello graduato e dimostrare che un morfismo proiettivo è proprio;
- passare tra moduli e fasci quasicoerenti, e tra moduli graduati e fasci sullo spazio proiettivo;
- calcolare gruppi delle classi e gruppi di Picard e trasformare un fibrato in rette con sezioni in un morfismo verso $\mathbb{P}^n$;
- calcolare differenziali e stabilire se un morfismo è liscio o étale;
- riconoscere famiglie piatte e calcolare il limite piatto di una famiglia con una base di Gröbner;
- rappresentare un funtore con uno schema e calcolare uno spazio tangente con i numeri duali;
- leggere le definizioni del libro di Hartshorne, dello Stacks Project e di Mathlib.

## A chi è rivolto questo libro

Il libro è per studenti del primo anno di un corso avanzato che hanno finito G7 Varietà algebriche e F6 Teoria delle categorie. È anche per adulti che studiano da soli, con amici o in un gruppo di studio. Due libri successivi partono direttamente da questo: G14 Coomologia degli schemi e X6 Matematica condensata. Molti altri lo richiedono attraverso G14.

Non ti servono varietà differenziabili, funtori derivati, coomologia dei fasci o teoria algebrica dei numeri. Ti servono queste parti dei libri precedenti.

- Da G7: il suo percorso verso questo libro. Sono i capitoli da 1 a 8, le sezioni da 9.1 a 9.4 e il capitolo 12. Leggi anche le sezioni 10.1 e 10.2 sulla grassmanniana, per il capitolo 12.
- Da F6: i capitoli da 1 a 6 sui funtori, le equivalenze e le dualità, il lemma di Yoneda, i limiti e i funtori aggiunti. Leggi anche il capitolo 9 sulle successioni esatte in categorie abeliane, e il capitolo 12 sui fasci, le spighe e la fascificazione.
- Da A7: i capitoli da 1 a 9, le sezioni da 10.1 a 10.6 e il capitolo 11, che aggiungono ai requisiti di G7 solo gli ideali frazionari e il gruppo delle classi di ideali. Leggi anche il capitolo 12 sulla piattezza, per i capitoli 8, 9 e 11, e il capitolo 13 sulle basi di Gröbner, per le sezioni 5.9, 7.9 e 11.10.
- Da A6: il capitolo 2 sulle successioni esatte, il capitolo 3 sui moduli proiettivi, il capitolo 5 sui prodotti tensoriali di moduli e di algebre, e la sezione 12.3 sul lemma di Nakayama.

Il percorso completo di questo libro comprende anche A1-A5, F1, F3, G1, N1 e N3, e i volumi scolastici tranne S22. Prima fai il test @sec:g13-are-you-ready. Ci vogliono circa 45 minuti. Ogni risposta indica la sezione che insegna quell'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare. La @sec:g13-recall elenca ciò che i primi quattro capitoli riprendono dai volumi precedenti.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda a cui G7 non può rispondere. Spesso riguarda un punto doppio, una famiglia o un'equazione su $\mathbb{Z}$.
2. Obiettivi: cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Una nuova idea compare prima in un esempio con numeri. Poi vengono le definizioni, i teoremi con dimostrazioni complete e altri esempi. La definizione di una proprietà dei morfismi è accompagnata da un test sui pezzi affini, un esempio e un morfismo che non ha quella proprietà. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Ogni capitolo fornisce algoritmi con programmi nel linguaggio Go. Esempi: le fibre di un'equazione modulo i primi, le riduzioni di un punto razionale, l'ideale di un limite piatto e i punti di una grassmanniana su un campo finito. I programmi sono nella cartella `examples/G13` del codice sorgente del libro, con test che ne controllano i numeri.
6. Lean. Lean è un programma al computer che controlla ogni passo di una dimostrazione. La sua libreria Mathlib contiene schemi, prodotti fibrati, criteri valutativi, fasci quasicoerenti e morfismi piatti. Ogni capitolo collega i suoi teoremi a Mathlib dove esistono, e indica quali non ci sono. Ogni capitolo ha un esercizio in Lean. Il capitolo 12 di F1 insegna a leggere Lean.
7. «Mettiti alla prova» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Note: la storia delle idee, dove portano nella matematica successiva e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro passi. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono la coomologia o un intero libro di algebra. Che gli anelli locali regolari siano domini a fattorizzazione unica è uno di questi, e il teorema principale di Zariski è un altro. Il testo li contrassegna tutti e dice dove trovare la dimostrazione. Dove la domanda naturale successiva richiede la coomologia, una frase indica G14. La sezione 10.11 è l'unica sezione «Collegamento». Mostra dove i morfismi lisci incontrano le submersioni di G4 Varietà, e nessun'altra sezione la usa.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Un enunciato sugli schemi spesso diventa un enunciato sugli anelli in due passi. Prima mostri che la domanda è locale, poi la rispondi per una parte affine con A7. Scrivi i due passi su righe separate. Il primo passo è quello in cui avviene la maggior parte degli errori, perché richiede un ricoprimento che le ipotesi permettano. Il testo scrive «noetheriano» o «quasicompatto» in un teorema quando la dimostrazione lo usa, e dice quando il teorema vale comunque senza quell'ipotesi.

Disegna figure, ma chiediti ogni volta cosa la figura lascia fuori. Una figura di $\operatorname{Spec}\mathbb{Z}[x]$ mostra alcuni primi e alcuni punti sopra ciascuno di essi. Non può mostrare un punto generico come un puntino nel suo posto esatto, perché quel punto è denso in un'intera curva. Il testo dice quali punti una figura lascia fuori.

Alcuni schemi tornano in molti capitoli. Prova ogni nuova definizione e ogni teorema su di essi.

- La retta $\operatorname{Spec}\mathbb{Z}$, e la curva $\operatorname{Spec}\mathbb{Z}[i]$ sopra di essa. Sopra 2 c'è un punto doppio, sopra 3 un punto con un campo residuo più grande, e sopra 5 ci sono due punti.
- La retta affine su $\mathbb{Z}$, i cui punti sono gli ideali primi di $\mathbb{Z}[x]$.
- Il punto con una direzione, $\operatorname{Spec} k[\varepsilon]$ con $\varepsilon^2 = 0$. Un'applicazione da esso a uno schema è un punto con un vettore tangente.
- La retta con due origini, dove un limite non è unico, e il piano privato dell'origine, che non è affine.
- La famiglia $xy = t$, un'iperbole per $t \neq 0$ e due rette per $t = 0$.
- La conica $x^2 + y^2 = z^2$ su $\mathbb{Z}$, che è una retta doppia sopra 2.
- Lo scoppiamento del piano in un punto, le cui fibre passano da un punto a una retta.
- Il cono $uv = w^2$, dove una retta sul cono non è data da una sola equazione.

Calcola in due modi. Molti enunciati di questo libro sono conti, e un programma può controllarli su un anello finito. La retta proiettiva su $\mathbb{Z}/4$ ha 6 punti, e il gruppo $\operatorname{GL}_2(\mathbb{Z}/4)$ ha 96 elementi. Fai un caso piccolo a mano prima di eseguire il programma del capitolo.

## Notazione

Gli anelli sono commutativi e hanno un elemento neutro 1, salvo dove il testo dice diversamente. $A$ e $B$ sono anelli, $M$ e $N$ sono moduli, $\mathfrak{p}$ e $\mathfrak{q}$ sono ideali primi e $\mathfrak{m}$ è un ideale massimale. $k$ è un campo di qualsiasi caratteristica. In G7 era algebricamente chiuso, e qui lo è solo dove il testo lo dice.

$X$, $Y$ e $Z$ sono schemi, e $S$ è uno schema di base. A7 usa $S$ per un insieme moltiplicativo, e G7 lo usa per un anello di polinomi. Qui un anello graduato è $S_\bullet$. $x$, $y$ e $\eta$ sono punti di schemi, e $\eta$ è un punto generico. $\mathcal{F}$ e $\mathcal{G}$ sono fasci, $\mathcal{L}$ è un fibrato in rette e $\mathcal{I}$ è un fascio di ideali. Le sezioni di $\mathcal{F}$ su un aperto $U$ formano $\mathcal{F}(U)$, che si scrive anche $\Gamma(U, \mathcal{F})$. $\mathcal{O}_X$ è il fascio strutturale di $X$. $\mathcal{O}_{X, x}$ è l'anello locale nel punto $x$, $\mathfrak{m}_x$ è il suo ideale massimale e $\kappa(x)$ è il suo campo residuo.

Un morfismo $f : X \to Y$ ha un morfismo di fasci $f^\flat : \mathcal{O}_Y \to f_\ast\mathcal{O}_X$, che la maggior parte dei libri scrive $f^\sharp$. F6 usa $\mathcal{F}^{\#}$ per il fascio associato a un prefascio. Come in F6, $f_\ast$ è l'immagine diretta e $f^{-1}$ è la controimmagine di un fascio. $f^\ast$ è il pullback di un fascio di moduli. In G7 lo stesso simbolo $f^\ast$ era il pullback delle funzioni.

$D(f)$ e $V(I)$ sono gli aperti principali e i chiusi di $\operatorname{Spec} A$. $D_+(f)$ e $V_+(I)$ sono quelli di $\operatorname{Proj} S_\bullet$. L'anello $S_{(f)}$ è la parte di grado 0 di $S_\bullet$ con $f$ invertito. $\widetilde{M}$ è il fascio di un modulo $M$. $\mathbb{A}^n_S$ e $\mathbb{P}^n_S$ sono lo spazio affine e quello proiettivo $n$-dimensionale su $S$, e $(x_0 : \dots : x_n)$ è un punto dello spazio proiettivo, che G7 scrive con le parentesi quadre. $X(T)$ è l'insieme delle applicazioni $T \to X$, e $X(A)$ è l'insieme delle applicazioni $\operatorname{Spec} A \to X$. $X_s$ è la fibra sopra un punto $s$, e $X_T$ è il cambio di base a $T$.

Nei capitoli 1, 6, 7 e 12, $R$ è un anello di valutazione e $K$ è il suo campo delle frazioni. $K(X)$ è il campo delle funzioni di uno schema integro, che G7 scrive $k(X)$. $D$ senza argomento è un divisore, $\operatorname{Cl}(X)$ è il gruppo delle classi e $\operatorname{Pic}(X)$ è il gruppo di Picard. $\Omega_{X/S}$ è il fascio dei differenziali, $\omega_X$ è il fascio canonico e $K_X$ è un divisore canonico. $\mathcal{O}_X(D)$ è il fascio di un divisore $D$, $\mathcal{L}^\vee$ è il duale di un fibrato in rette e $\mathcal{H}om_{\mathcal{O}_X}$ è il fascio degli omomorfismi. $\mathbb{P}(\mathcal{E})$ è il fibrato proiettivo i cui punti sono i fibrati in rette quoziente di $\mathcal{E}$. Un riferimento come «A7, Sezione 1.5» indica una sezione di A7.

## Le quattro parti

La Parte I, capitoli da 1 a 3, riguarda fasci, anelli e schemi. Il capitolo 1 prende i fasci di F6 e aggiunge gli anelli delle funzioni e i loro valori nei punti. Il capitolo 2 mette un fascio di anelli sullo spettro di un anello, così che un anello diventi l'anello delle funzioni su uno spazio. Il capitolo 3 incolla questi spazi in schemi, costruisce lo spazio proiettivo su un anello qualsiasi e mostra che le varietà di G7 sono schemi.

La Parte II, capitoli da 4 a 7, riguarda i morfismi e contiene la tappa fondamentale. Il capitolo 4 costruisce i prodotti fibrati e con essi la riduzione modulo un primo, l'estensione del campo di base e le fibre di un morfismo. Il capitolo 5 classifica i morfismi secondo le loro fibre e le loro immagini e studia la dimensione e la normalizzazione. Il capitolo 6 definisce i morfismi separati e propri e dimostra che entrambi si possono testare sugli anelli di valutazione. Il capitolo 7 costruisce uno schema da un anello graduato, dimostra la tappa fondamentale e fa lo scoppiamento di un sottoschema chiuso.

La Parte III, capitoli 8 e 9, riguarda i fasci di moduli. Il capitolo 8 mostra che i fasci quasicoerenti sono per gli schemi ciò che i moduli sono per gli anelli, e dimostra che un fascio coerente sullo spazio proiettivo ha abbastanza sezioni dopo un twist. Il capitolo 9 studia i fasci di rango 1. Uniscono le classi di ideali della teoria dei numeri ai divisori della geometria, e descrivono tutte le applicazioni verso lo spazio proiettivo.

La Parte IV, capitoli da 10 a 12, riguarda le famiglie e i funtori. Il capitolo 10 definisce le derivate senza limiti e scopre quali morfismi sono lisci. Il capitolo 11 dice quali famiglie di schemi sono buone e ricostruisce oggetti sopra un campo piccolo a partire da oggetti sopra un campo più grande. Il capitolo 12 descrive uno schema dai suoi punti in tutti gli anelli e lo usa per costruire grassmanniane, schemi in gruppi e spazi tangenti.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi. Ciascun percorso contiene ogni sezione che le sue sezioni usano, e il programma della @fig:g13-chapter-graph lo controlla sezione per sezione.

- La tappa fondamentale: capitoli da 1 a 4, e sezioni da 5.1 a 5.4, da 6.1 a 6.7 e da 7.1 a 7.6.
- Il percorso verso G14 Coomologia degli schemi: capitoli da 1 a 11.
- Il percorso verso X6 Matematica condensata: capitoli da 1 a 4, e sezioni da 8.2 a 8.4, 11.2, 11.8 e da 12.1 a 12.3. Nella sezione 11.2, una curva regolare è una curva i cui anelli locali nei punti chiusi sono anelli di valutazione discreta, come in A7.
- Un corso di un semestre: capitoli da 1 a 7, e sezioni da 8.1 a 8.7 e da 9.1 a 9.5.
