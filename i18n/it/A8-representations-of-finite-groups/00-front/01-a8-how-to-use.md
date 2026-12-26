---
title: Come usare questo libro
source: content/A8-representations-of-finite-groups/00-front/01-a8-how-to-use.md
source_hash: "e2cb5e59"
translator: agent
reviewed_by: ""
---

Ogni gruppo di ordine 1 000 000 è risolubile? I teoremi di Sylow di A3 non lo stabiliscono subito. Burnside rispose alla domanda nel 1904, e la sua dimostrazione usò i caratteri del gruppo: le tracce delle matrici con cui il gruppo agisce sugli spazi vettoriali. Dimostrò che ogni gruppo di ordine $p^a q^b$, con $p$ e $q$ primi, è risolubile, e $1\,000\,000 = 2^6 \cdot 5^6$. Le prime dimostrazioni senza caratteri arrivarono negli anni Settanta, e richiedono molta più teoria dei gruppi. Questo libro inizia con un caso piccolo della stessa idea. Le sei simmetrie di un triangolo equilatero agiscono sul piano mediante matrici $2 \times 2$, e le tracce di queste matrici sono $2$, $-1$, $-1$, $0$, $0$ e $0$. Questi sei numeri dicono già quali simmetrie sono coniugate, e il Capitolo 3 mostra che essi determinano l'azione a meno di un cambio di base. La @fig:a8-chapter-graph mostra gli undici capitoli del libro e come dipendono l'uno dall'altro.

::: figure fig:a8-chapter-graph {fig=a8-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro in cinque parti, con titoli brevi. Le caselle di ogni parte condividono un colore. Una freccia da un capitolo a un altro dice che il secondo capitolo usa il primo. Un capitolo usa anche ogni capitolo dal quale un cammino di frecce lo raggiunge. La freccia tratteggiata dice che il Capitolo 8 usa solo le Sezioni 6.1-6.4 del Capitolo 6. Le Sezioni 7.1-7.5 usano solo i Capitoli 1-4, e il resto del Capitolo 7 usa anche il Capitolo 5.
:::

## Perché leggerlo

Un gruppo è noto attraverso i modi in cui agisce sugli spazi vettoriali. Una tale azione è una rappresentazione del gruppo, e la traccia di ogni matrice dell'azione dà una funzione sul gruppo, il suo carattere. I caratteri trasformano le domande su un gruppo in algebra lineare e in aritmetica delle radici dell'unità. Mostrano che il grado di ogni rappresentazione irriducibile divide l'ordine del gruppo. Mostrano che un gruppo di ordine $p^a q^b$ è risolubile. Trovano i sottogruppi normali di un gruppo da una sola tabella di numeri. Le rappresentazioni dei gruppi simmetrici sono una parte della combinatorica: sono costruite con i tableaux di Young, e le loro dimensioni si contano con la formula degli uncini. Le rappresentazioni sono anche il linguaggio delle simmetrie della fisica, della chimica e della teoria dei codici, e dell'analisi di Fourier dei gruppi finiti. Il libro finisce con ciò che cambia quando la caratteristica del campo divide l'ordine del gruppo.

Alla fine del libro potrai:

- scrivere una rappresentazione di un gruppo piccolo come matrici, distinguere due rappresentazioni, e passare tra le rappresentazioni e i moduli sull'algebra di gruppo;
- dimostrare il teorema di Maschke per media, rendere unitaria una rappresentazione, e decomporre una rappresentazione in parti isotipiche;
- calcolare caratteri, decidere l'irriducibilità con il prodotto scalare, e trovare le molteplicità delle parti irriducibili;
- costruire le tabelle dei caratteri dei gruppi ciclici, diedrali e dei quaternioni e di $A_4$, $S_4$, $A_5$ e $S_5$, e leggere da una tabella i sottogruppi normali e il centro;
- indurre un carattere, usare la reciprocità di Frobenius e la formula di Mackey, e costruire i caratteri di un prodotto semidiretto con un sottogruppo normale abeliano con il metodo del piccolo gruppo;
- dimostrare che i gradi dei caratteri irriducibili dividono $|G|$, e dimostrare il teorema $p^a q^b$ di Burnside;
- costruire le rappresentazioni irriducibili di $S_n$ dai tableaux di Young, come moduli di Specht, contarne le dimensioni con la formula degli uncini, e calcolare i loro caratteri con la regola di Murnaghan-Nakayama;
- decidere se una rappresentazione è reale, complessa o quaternionica con l'indicatore di Frobenius-Schur;
- dire che cosa cambia quando la caratteristica del campo divide $|G|$, e calcolare i caratteri di Brauer e le matrici di decomposizione di $S_3$ e $S_4$.

## A chi è destinato questo libro

Il libro è per studenti del terzo anno universitario che hanno finito A6 Moduli. È anche per adulti che studiano da soli. Puoi studiare con amici o in un gruppo, calcolare le tabelle a mano insieme e confrontarle con i programmi. A15 Teoria dei gruppi finiti, D6 Combinatoria algebrica, F14 Categorie monoidali e X15 Algebre di vertice e Moonshine iniziano da questo libro.

Da A6 ti servono i Capitoli 1-3, 5, 6 e 9-13. Il Capitolo 1 di A6 definì l'algebra di gruppo $k[G]$ e mostrò che un $k[G]$-modulo è uno spazio vettoriale su cui $G$ agisce con applicazioni lineari. Il Capitolo 1 di questo libro parte da lì. Il Capitolo 6 di A6 costruì il modulo indotto e il modulo duale e dimostrò la reciprocità di Frobenius per i moduli. Il Capitolo 1 di questo libro usa il modulo duale, e il Capitolo 5 usa il modulo indotto. Alcuni cammini di lettura di A6 omettono i suoi Capitoli 6 e 13. Leggi il Capitolo 6 prima del Capitolo 5 di questo libro, e il Capitolo 13 prima del Capitolo 10, se li hai saltati. I Capitoli 9-12 di A6 dimostrarono il teorema di Krull-Schmidt, il lemma di Schur, la struttura dei moduli semisemplici, il teorema di Artin-Wedderburn con $\mathbb{C}[G]$ come prodotto di anelli di matrici, e costruirono il radicale di Jacobson. I Capitoli 10 e 11 di questo libro usano le algebre semplici centrali di A6, Capitolo 13.

Da A3 ti servono le azioni di gruppo, le orbite, gli stabilizzatori, le classi di coniugio e l'equazione delle classi di A3, Capitolo 4, e i teoremi di Sylow di A3, Capitolo 5. Ti servono anche i tipi di ciclo delle permutazioni e la semplicità di $A_5$ di A3, Capitolo 6, i prodotti semidiretti di A3, Capitolo 7, e i gruppi risolubili di A3, Capitolo 10. Il Capitolo 10 di A3 enuncia il teorema $p^a q^b$ di Burnside, e il Capitolo 7 di questo libro lo dimostra. Da A2 ti servono gli spazi duali, i prodotti scalari hermitiani e gli operatori unitari, il teorema spettrale per operatori normali che commutano, le forme bilineari, i prodotti tensoriali con il prodotto di Kronecker delle matrici, e le potenze esterne e simmetriche. Questi sono A2, Capitoli 3 e 8-12. Da A4 ti servono gli anelli $k[x]/(f)$ (A4, Capitolo 2), l'applicazione di Frobenius di un anello di caratteristica $p$ (A4, Capitolo 3), il lemma di Gauss (A4, Capitolo 5) e i polinomi ciclotomici (A4, Capitolo 6). Ti servono anche i moduli finitamente generati su $\mathbb{Z}$ (A4, Capitolo 9) e le classi di coniugio di $\mathrm{GL}_2$ su un campo finito (A4, Capitolo 10).

L'insieme dei prerequisiti di questo libro comprende anche A1, F1, N1 e i volumi scolastici. A5 Teoria di Galois non ne fa parte. Molti lettori l'hanno incontrato, e le ultime sezioni dei Capitoli 3, 6 e 7 sono collegamenti ai suoi caratteri, ai campi finiti e ai campi ciclotomici. L'ultima sezione del Capitolo 9 è un collegamento alle partizioni e ai tableaux di D1 e D2. Puoi saltare queste sezioni di collegamento. Fai prima il test della @sec:a8-are-you-ready. Richiede circa 45 minuti. Ogni risposta indica la sezione di A1, A2, A3, A4 o A6 che insegna l'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come si svolge un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e una domanda iniziale su uno dei gruppi della @sec:a8-groups, come i modi in cui le sei simmetrie di un triangolo agiscono con matrici. Il capitolo risponde alla domanda a mano su quel gruppo prima di enunciare un teorema per tutti i gruppi.
2. Obiettivi: cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi svolti. Una dimostrazione lunga inizia con il suo piano in passi numerati, e la dimostrazione segue il piano.
5. Programmi. Ogni capitolo ha un pacchetto nel linguaggio Go, nella cartella `examples/A8` delle sorgenti del libro, con test che lo verificano. Ogni capitolo ha anche da 9 a 11 figure, ciascuna disegnata da un programma.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove esse conducono nella matematica successiva, e altri libri.
8. Un riassunto.
9. Diciotto esercizi su una scala di quattro passi. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli classici. Un esercizio ti chiede di calcolare con il programma del capitolo, e uno ti chiede di scrivere una dimostrazione in Lean. Ogni esercizio ha una soluzione o un suggerimento.

Alcuni teoremi sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono più di quanto questo libro può contenere. La regola di Murnaghan-Nakayama nel Capitolo 9 e il teorema che i caratteri di Brauer irriducibili formano una base nel Capitolo 11 sono tra questi. Il testo segnala ciascuno di essi, dice dove trovare la sua dimostrazione, e lo verifica sulle tabelle del libro.

Lean è un programma al computer che controlla ogni passo di una dimostrazione, e F1, Capitolo 12 insegna a leggerlo. La libreria Lean della collana ha un modulo per ogni capitolo di questo libro. La libreria Lean Mathlib ha le rappresentazioni e i loro caratteri, le relazioni di ortogonalità, il teorema di Maschke, l'induzione con la reciprocità di Frobenius, i tipi di ciclo delle permutazioni, le classi laterali doppie, i diagrammi di Young e l'integralità dei valori dei caratteri. Non ha il teorema $p^a q^b$ di Burnside, nessuna formula di Mackey, nessun teorema di Clifford, nessun modulo di Specht, nessuna formula degli uncini, nessun indicatore di Frobenius-Schur e nessun carattere di Brauer, quindi questi risultati non hanno ancora una dimostrazione in Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere la dimostrazione di un teorema su tutte le tabelle dei caratteri, calcola a mano la tabella di un gruppo piccolo, e verifica il teorema su di essa. Dopo aver letto la dimostrazione, chiudi il libro e riscrivila con parole tue.

Il libro segue quattro regole.

- Gli stessi gruppi attraversano il libro, e la @sec:a8-groups li elenca. Ogni capitolo li incontra prima di incontrare un teorema.
- Un'immagine o una tabella svolta viene prima di ogni passo astratto. Ogni definizione è prima vista su uno di questi gruppi, e ogni teorema è seguito da una verifica su una tabella.
- Ogni tabella che il testo stampa è ricalcolata da un programma Go. Il programma verifica le relazioni di ortogonalità e stampa i numeri, così puoi ricalcolarli.
- Ogni capitolo ha da 9 a 11 figure, ciascuna disegnata da un programma nella cartella `figs/A8`. Le figure mostrano gruppi che agiscono su figure geometriche, tabelle come griglie colorate, caratteri come punti del piano complesso, e diagrammi di Young con i loro uncini.

Puoi verificare alcuni numeri del libro subito. I caratteri irriducibili di $S_5$ hanno gradi 1, 1, 4, 4, 5, 5 e 6, e la somma dei loro quadrati è 120. Quelli di $A_5$ hanno gradi 1, 3, 3, 4 e 5, e i due caratteri di grado 3 prendono i valori $(1 + \sqrt{5})/2$ e $(1 - \sqrt{5})/2$ sui 5-cicli. $\mathrm{GL}_2(\mathbb{F}_3)$ ha 8 classi di coniugio e i gradi 1, 1, 2, 2, 2, 3, 3 e 4, la cui somma dei quadrati è 48. La forma $(4, 3, 2, 1)$ ha 768 tableaux di Young standard. $S_4$ ha 9 elementi di ordine 2, e questi insieme all'identità formano 10 elementi. I gradi dei caratteri irriducibili di $S_4$ sono 1, 3, 2, 3 e 1, e la loro somma è anch'essa 10. Il Capitolo 10 spiega perché.

Esegui il programma di un capitolo dopo aver svolto a mano un caso piccolo. Poi confronta la tua tabella con quella del programma. Se differiscono, le relazioni di ortogonalità del Capitolo 3 mostrano spesso quale elemento è sbagliato.

## Notazione

$G$ è un gruppo finito, $k$ è un campo, e $V$ è uno spazio vettoriale su $k$ di dimensione finita. Una rappresentazione è un omomorfismo $\rho : G \to \mathrm{GL}(V)$, e il suo grado è $\dim V$. Il carattere di $V$ è $\chi_V$, con $\chi_V(g) = \operatorname{tr} \rho(g)$. $\operatorname{Irr}(G)$ è l'insieme dei caratteri irriducibili su $\mathbb{C}$, e $\chi_1$ è il carattere banale. Il prodotto scalare di due funzioni di classe è
$$\langle \varphi, \psi \rangle = \frac{1}{|G|} \sum_{g \in G} \varphi(g) \overline{\psi(g)}.$$
$C_G(g)$ è il centralizzatore di $g$, e $g^G$ è la sua classe di coniugio. Per un sottogruppo $H$ di $G$, $\operatorname{Res}^G_H$ e $\operatorname{Ind}^G_H$ sono restrizione e induzione. Nelle tabelle si scrivono $\chi \downarrow H$ e $\psi \uparrow G$.

Una partizione $\lambda$ di $n$ si scrive $\lambda \vdash n$. Ha il diagramma di Young $[\lambda]$, la partizione coniugata $\lambda'$ e le lunghezze degli uncini $h(i, j)$. $f^\lambda$ è il numero dei tableaux di Young standard di forma $\lambda$. $M^\lambda$ è il modulo di permutazione di Young, $S^\lambda$ è il modulo di Specht, e $\chi^\lambda$ è il suo carattere. $z_\lambda$ è l'ordine del centralizzatore di una permutazione di tipo di ciclo $\lambda$. $\nu(\chi)$ è l'indicatore di Frobenius-Schur di $\chi$. Nel Capitolo 11, $p$ è un primo, $\mathbb{F}_p$ è il campo con $p$ elementi, $\varphi$ è un carattere di Brauer, $D$ è la matrice di decomposizione e $C$ è la matrice di Cartan.

La lettera $\chi$ è un carattere in questo libro, non la caratteristica di Eulero, e $\nu$ è l'indicatore, non una misura. Un riferimento come «A6, Teorema 11.10» indica un risultato di A6. Qui è il teorema di Artin-Wedderburn.

## Le cinque parti

Parte I, Capitoli 1 e 2, è il fondamento. Il Capitolo 1 definisce le rappresentazioni, dà gli esempi che attraversano il libro, e mostra che una rappresentazione di $G$ su $k$ è la stessa cosa di un modulo sull'algebra di gruppo $k[G]$. Costruisce somme dirette, duali, prodotti tensoriali e lo spazio dei vettori invarianti, e trova a mano le rappresentazioni dei gruppi più piccoli. Il Capitolo 2 dimostra il teorema di Maschke per media: quando la caratteristica di $k$ non divide $|G|$, ogni rappresentazione è una somma diretta di irriducibili. Rende ogni rappresentazione complessa unitaria, e mostra che la rappresentazione regolare contiene ogni rappresentazione irriducibile tante volte quanto il suo grado.

Parte II, Capitoli 3 e 4, riguarda i caratteri. Il Capitolo 3 dimostra che i caratteri irriducibili sono ortonormali e formano una base delle funzioni di classe, e usa il prodotto scalare per decomporre le rappresentazioni in parti irriducibili. Il Capitolo 4 costruisce le tabelle dei caratteri di $S_4$, $A_5$ e altri gruppi piccoli, dimostra le relazioni di ortogonalità tra colonne, e legge da una tabella i sottogruppi normali, il centro e le costanti dell'algebra delle classi.

Parte III, Capitoli 5-7, è induzione e aritmetica. Il Capitolo 5 induce rappresentazioni dai sottogruppi e dimostra la reciprocità di Frobenius e il teorema di induzione di Artin, ed enuncia il teorema di induzione di Brauer. Il Capitolo 6 dimostra la formula di Mackey e il teorema di Clifford, costruisce i caratteri dei prodotti semidiretti, e trova i gradi dei caratteri irriducibili di $\mathrm{GL}_2$ su un campo finito. Il Capitolo 7 dimostra che i gradi dividono l'ordine del gruppo e dimostra il teorema $p^a q^b$ di Burnside, il traguardo del libro, e il teorema di Frobenius sul nucleo di un gruppo di Frobenius.

Parte IV, Capitoli 8 e 9, riguarda i gruppi simmetrici. Il Capitolo 8 nomina i caratteri irriducibili di $S_n$ per partizioni, attraverso i caratteri di permutazione dei sottogruppi di Young e l'ordine di dominanza. Il Capitolo 9 costruisce i moduli di Specht dai tableaux di Young, dimostra la base standard, la regola di ramificazione e la formula degli uncini, ed enuncia la regola di Murnaghan-Nakayama.

Parte V, Capitoli 10 e 11, va oltre i numeri complessi. Il Capitolo 10 decide quali rappresentazioni si possono scrivere sui numeri reali, con l'indicatore di Frobenius-Schur, e conta le radici quadrate in un gruppo. Il Capitolo 11 è un primo sguardo alle rappresentazioni modulari: caratteri di Brauer, matrici di decomposizione e di Cartan, e blocchi, svolti per $S_3$ e $S_4$.

## Cammini di lettura

Puoi leggere il libro in ordine. I cammini qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi. Il programma della @fig:a8-chapter-graph verifica che ogni cammino contenga ogni capitolo che i suoi capitoli usano.

- Il nucleo, per ogni lettore: Capitoli 1-4.
- Il cammino verso il traguardo: il nucleo, poi le Sezioni 7.1-7.5. Le Sezioni 7.4 e 7.5 usano la tabella di $A_5$ della Sezione 4.5.
- Il cammino verso i gruppi simmetrici: il nucleo, poi il Capitolo 5, le Sezioni 6.1-6.4, e i Capitoli 8 e 9. Il Capitolo 8 usa la formula di Mackey della Sezione 6.2 e il teorema di Clifford della Sezione 6.4.
- Il cammino verso le rappresentazioni reali: il nucleo, poi il Capitolo 10. Solo l'ultimo esempio della Sezione 10.4 usa la Sezione 8.6 e il Capitolo 9.
- Il cammino verso le rappresentazioni modulari: il nucleo, poi il Capitolo 11. Il Capitolo 11 usa la tabella di $S_4$ del Capitolo 4, e solo il suo esercizio da calcolare al computer usa i moduli di Specht del Capitolo 9.
- Il cammino verso A15 Teoria dei gruppi finiti: il nucleo, poi i Capitoli 5, 6, 7 e 11.
- Il cammino verso D6 Combinatoria algebrica: il nucleo, poi il Capitolo 5, le Sezioni 6.1-6.4, e i Capitoli 8 e 9.
- Un corso di un semestre: Capitoli 1-5, Sezioni 6.1-6.4, e Capitolo 7.
