---
title: Come usare questo libro
source: content/A5-galois-theory/00-front/01-a5-how-to-use.md
source_hash: "9d9f1ffc"
translator: agent
reviewed_by: ""
---

La formula risolutiva dell'equazione di secondo grado risolve $x^2 + bx + c = 0$ estraendo una radice quadrata. Nel Cinquecento gli algebristi italiani trovarono le formule per le equazioni di grado 3 e 4 che usano radici quadrate e radici cubiche. Per il grado 5 nessuno trovò una formula, e nell'Ottocento Ruffini, Abel e Galois mostrarono il perché. Questo libro dimostra che le radici di $x^5 - 4x + 2$ non si possono scrivere con $+$, $-$, $\times$, $\div$ e radici $n$-esime, a partire dai numeri interi. Le stesse idee mostrano che nessuna costruzione con riga e compasso raddoppia un cubo o divide in tre parti uguali un angolo di $60^\circ$. Mostrano inoltre che esiste un campo con $q$ elementi esattamente quando $q$ è una potenza di un primo. Lo strumento è il gruppo di Galois di un'estensione di campi: un gruppo finito, che A3 ti ha insegnato a studiare, associato a un campo, che A4 ti ha insegnato a costruire. Il teorema di Galois mette in corrispondenza i sottogruppi di questo gruppo con i campi compresi tra i due estremi. La @fig:a5-chapter-graph mostra le cinque parti del libro e come dipendono l'una dall'altra.

::: figure fig:a5-chapter-graph {fig=a5-front-chapter-graph width=0.95}
(I dodici capitoli di questo libro in cinque parti, con titoli brevi. Tutte le parti usano la Parte I, che perciò è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della parte di arrivo usa un capitolo di quella di partenza. Una parte usa anche ogni parte da cui la si raggiunge seguendo più frecce: così la Parte IV usa la Parte II attraverso la Parte III.)
:::

## Perché leggerlo

La teoria di Galois trasforma una domanda sui campi in una domanda sui gruppi finiti, e la domanda sul gruppo si può rispondere. Stabilisce quali lunghezze si possono costruire con riga e compasso e quali poligoni regolari, e spiega la costruzione di Gauss del poligono regolare di 17 lati. Stabilisce quali equazioni sono risolubili per radicali. Descrive ogni campo finito, e i campi finiti sono il terreno su cui si costruiscono i codici, il cifrario AES e gran parte della crittografia. È anche il punto di partenza della teoria algebrica dei numeri: il gruppo di un polinomio su $\mathbb{Q}$ riappare nel modo in cui il polinomio si scompone modulo ogni primo.

Quando hai finito il libro, puoi:

- calcolare il grado di un'estensione di campi, il polinomio minimo di un elemento, e inversi, norme e tracce in un campo $K(\alpha)$;
- costruire il campo di spezzamento di un polinomio e contarne gli automorfismi;
- stabilire quali lunghezze e quali poligoni regolari si possono costruire con riga e compasso, e dimostrare che il cubo non si può raddoppiare e l'angolo di $60^\circ$ non si può trisecare;
- riconoscere se un polinomio ha radici multiple, e trovare un elemento primitivo di un'estensione separabile finita;
- costruire il campo $\mathbb{F}_{p^n}$, trovare un generatore del suo gruppo moltiplicativo, elencare i suoi sottocampi, e far funzionare un registro a scorrimento con retroazione lineare;
- dimostrare il teorema fondamentale della teoria di Galois, e disegnare affiancati il reticolo dei sottogruppi e il reticolo dei campi intermedi per $\mathbb{Q}(\sqrt2, \sqrt3)$, $\mathbb{Q}(\sqrt[3]{2}, \omega)$, il campo di spezzamento di $x^4 - 2$ e $\mathbb{Q}(\zeta_7)$;
- dimostrare che il polinomio ciclotomico $\Phi_n$ è irriducibile su $\mathbb{Q}$, calcolare il gruppo di Galois di $\mathbb{Q}(\zeta_n)$, e costruire il poligono regolare di 17 lati;
- risolvere per radicali le equazioni di terzo e quarto grado a partire dai loro gruppi di Galois, e dimostrare il criterio di Galois;
- dimostrare che $x^5 - 4x + 2$ non è risolubile per radicali, e che l'equazione generale di grado $n \ge 5$ non lo è;
- calcolare il gruppo di Galois di un polinomio di terzo o quarto grado su $\mathbb{Q}$, e indovinare il gruppo di un polinomio qualsiasi dalle sue scomposizioni modulo vari primi;
- costruire una chiusura algebrica di un campo, dimostrare che i numeri di Liouville sono trascendenti, e calcolare gradi di trascendenza;
- descrivere il gruppo di Galois della chiusura algebrica di $\mathbb{F}_p$ come gli interi profiniti $\widehat{\mathbb{Z}}$, ed enunciare il teorema fondamentale per estensioni infinite.

## A chi è destinato questo libro

Il libro è per studenti del terzo anno universitario che hanno finito A4 Anelli. È anche per adulti che studiano da autodidatti e cercano la teoria che risponde alle domande classiche sulle equazioni. È il primo libro di algebra del terzo anno, insieme ad A6 Moduli e A8 Rappresentazioni dei gruppi finiti. A7 Algebra commutativa, T4 Curve ellittiche, D5 Teoria dei codici, F8 Teoria dei modelli e F12 Storia della matematica partono da qui, e T2 Teoria algebrica dei numeri vi arriva attraverso A7.

Ti servono i Capitoli da 1 a 6 e il Capitolo 10 di A3. Trattano i gruppi e i sottogruppi, il teorema di Lagrange e il reticolo dei sottogruppi, i sottogruppi normali e i gruppi quoziente. Trattano anche le azioni di gruppi con orbite e stabilizzatori, i teoremi di Sylow, i gruppi simmetrico e alternato, e i gruppi risolubili. Ti servono i Capitoli da 1 a 6 di A4: anelli, ideali, anelli quoziente, il campo $K[x]/(f)$ per un $f$ irriducibile, l'applicazione di Frobenius, domini euclidei, anelli di polinomi, il lemma di Gauss e i criteri per i polinomi irriducibili. Ti serve il Capitolo 1 di A2, sui campi, la dimensione e la legge della torre, e il polinomio minimo e la matrice compagna di A2, Sezioni 5.3 e 7.2. Ti servono anche il massimo comune divisore, la funzione di Eulero e gli insiemi numerabili di F1, Capitoli da 8 a 10. Fai prima il test (@sec:a5-are-you-ready). Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di A2, A3 o A4 che insegna l'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con un campo su cui puoi calcolare, o un piccolo esempio con numeri, e poi dà definizioni, teoremi con dimostrazioni complete, e altri esempi. Una dimostrazione lunga inizia con il suo piano in passi numerati. Un riquadro con il nome «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/A5` del sorgente del libro, con test che li verificano. Calcolano nei campi $\mathbb{Q}(\alpha)$ e $\mathbb{F}_q$, riducono polinomi simmetrici, trovano periodi di Gauss e polinomi ciclotomici, risolvono equazioni di terzo e quarto grado con le loro formule, contano radici reali e indovinano gruppi di Galois dalle scomposizioni modulo vari primi.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva, e altri libri.
8. Un riassunto.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Questo libro non ha riquadri con codice Lean. Molti dei suoi teoremi sono dimostrati anche in Lean, un programma che verifica ogni passo di una dimostrazione, nella libreria Lean della serie, e ogni capitolo ha un esercizio in Lean. F1, Capitolo 12 insegna a leggere Lean. La libreria Lean Mathlib contiene gran parte della teoria di Galois, ma non le costruzioni con riga e compasso, il teorema di Dedekind sulle scomposizioni modulo un primo o il teorema di Chebotarev, perciò i teoremi su questi argomenti non hanno ancora una dimostrazione in Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Quattro campi tornano in ogni capitolo: $\mathbb{Q}(\sqrt2, \sqrt3)$ di grado 4, $\mathbb{Q}(\sqrt[3]{2}, \omega)$ di grado 6, i campi $\mathbb{Q}(\zeta_n)$ costruiti con le radici dell'unità, e i campi finiti $\mathbb{F}_{p^n}$. Prima di leggere un teorema generale, verificalo su uno di essi. Ogni volta che incontri una nuova estensione di Galois, disegna due reticoli affiancati: i sottogruppi del suo gruppo di Galois a sinistra e i suoi campi intermedi a destra. Scrivi l'indice su ogni tratto del primo e il grado su ogni tratto del secondo. Le figure del libro le disegnano in questo modo.

Un computer è utile per verificare calcoli in campi di grado grande, e i programmi Go del libro ne fanno la maggior parte. Fai prima a mano quelli piccoli.

## Notazione

I campi si scrivono $K$, $L$, $E$ e $F$, e $L/K$ è un'estensione di campi, con $K$ sottocampo di $L$. $[L : K]$ è il suo grado, la dimensione di $L$ come spazio vettoriale su $K$, come in A2. $K(\alpha)$ è il più piccolo campo che contiene $K$ e $\alpha$, e $K[\alpha]$ è il più piccolo anello che li contiene. $m_\alpha$, o $m_{\alpha, K}$ quando il campo conta, è il polinomio minimo di un elemento $\alpha$ su $K$. $N_{L/K}$ e $\operatorname{Tr}_{L/K}$ sono la norma e la traccia dell'estensione. $\operatorname{Aut}(L/K)$ è il gruppo degli automorfismi di $L$ che fissano $K$, e $\operatorname{Gal}(L/K)$ è lo stesso gruppo quando $L/K$ è un'estensione di Galois. $\operatorname{Gal}(f)$ è il gruppo di Galois di un polinomio $f$, un gruppo di permutazioni delle sue radici. $L^H$ è il campo fisso di un gruppo $H$ di automorfismi di $L$.

$\mathbb{F}_q$ è il campo con $q$ elementi, e $\operatorname{Frob}$ è l'applicazione di Frobenius $x \mapsto x^p$, come in A4. $\zeta_n$ è una radice primitiva $n$-esima dell'unità, $e^{2\pi i/n}$ quando lavoriamo in $\mathbb{C}$, e $\omega = \zeta_3$. $\Phi_n$ è l'$n$-esimo polinomio ciclotomico, e $\varphi$ è la funzione di Eulero. $\mathbb{Z}/n$ è l'anello degli interi modulo $n$, e $(\mathbb{Z}/n)^\times$ è il gruppo dei suoi elementi invertibili, come in A3 e A4. $S_n$, $A_n$, $D_n$ e $V_4$ sono i gruppi simmetrico, alternato, diedrale e di Klein (di ordine quattro) di A3. $\Delta(f)$ è il discriminante di un polinomio, e $\overline{K}$ è una chiusura algebrica di $K$. $\mathbb{Z}_p$ è l'anello degli interi $p$-adici e $\widehat{\mathbb{Z}}$ è l'anello degli interi profiniti. Un riferimento come «A3, Sezione 10.3» punta a una sezione di A3.

## Le cinque parti

La Parte I, Capitoli da 1 a 3, dà il linguaggio dei campi: estensioni di campi e i loro gradi, elementi algebrici e polinomi minimi, campi di spezzamento e polinomi simmetrici, e la prima applicazione, le costruzioni con riga e compasso. La Parte II, Capitoli 4 e 5, dà le due condizioni di cui un'estensione di Galois ha bisogno, separabilità e normalità, e costruisce ogni campo finito. La Parte III, Capitoli 6 e 7, dimostra il teorema fondamentale della teoria di Galois e lo applica ai campi delle radici dell'unità. La Parte IV, Capitoli da 8 a 10, riguarda le equazioni: estensioni di Kummer e il criterio di Galois per la risolubilità per radicali, l'insolubilità dell'equazione di quinto grado, e il calcolo dei gruppi di Galois. La Parte V, Capitoli 11 e 12, va oltre le estensioni finite, verso le chiusure algebriche e i numeri trascendenti, e verso i gruppi di Galois infiniti che i libri successivi di teoria dei numeri studiano.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi.

- Il nucleo, per ogni lettore: Capitoli 1, 2, 4 e 6.
- I problemi classici: il nucleo, poi i Capitoli 3, 7, 8 e 9.
- Il percorso verso i campi finiti e i codici (D5): Capitoli 1, 2, 4, 5, 6 e 7.
- Il percorso verso la teoria dei numeri (T2 e T4): il nucleo, poi i Capitoli 5, 7, 10 e 12.
- Il percorso verso l'algebra commutativa e la teoria dei modelli (A7 e F8): il nucleo, poi i Capitoli 5 e 11.
- Un corso di un semestre: Capitoli da 1 a 4 e da 6 a 9.
