---
title: Come usare questo libro
source: content/A6-modules/00-front/01-a6-how-to-use.md
source_hash: "d15892de"
translator: agent
reviewed_by: ""
---

Un modulo è uno spazio vettoriale i cui scalari provengono da un anello. Con l'anello $\mathbb{Z}$ un modulo è un gruppo abeliano, e con l'anello $k[x]$ è uno spazio vettoriale insieme a un'applicazione lineare. In A4 abbiamo usato questi due casi per classificare i gruppi abeliani finiti e per ridurre una matrice alle sue forme razionale e di Jordan. Questo libro prende un anello qualsiasi, in particolare un anello non commutativo, come le matrici $M_n(k)$, i quaternioni $\mathbb{H}$ o l'algebra di gruppo $k[G]$ di un gruppo finito. Il suo teorema principale, il teorema di Artin-Wedderburn, afferma che un anello i cui moduli si decompongono tutti in pezzi semplici è un prodotto di anelli di matrici su anelli a divisione. Per esempio $\mathbb{Q}[S_3] \cong \mathbb{Q} \times \mathbb{Q} \times M_2(\mathbb{Q})$, e $\mathbb{C}[G]$ è un prodotto di anelli $M_{n_i}(\mathbb{C})$ per ogni gruppo finito $G$. Lungo la strada il libro costruisce gli strumenti che il resto dell'algebra usa ogni giorno: successioni esatte, moduli proiettivi, iniettivi e piatti, il prodotto tensoriale e Hom, e la lunghezza. Si conclude con le algebre centrali semplici, il gruppo di Brauer e l'equivalenza di Morita. La @fig:a6-chapter-graph mostra le cinque parti del libro e come dipendono l'una dall'altra.

::: figure fig:a6-chapter-graph {fig=a6-front-chapter-graph width=0.95}
I quattordici capitoli di questo libro in cinque parti, con titoli brevi. Ogni parte usa la Parte I, quindi la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Una parte usa anche ogni parte da cui la raggiunge un cammino di frecce, quindi la Parte V usa la Parte III attraverso la Parte IV.
:::

## Perché leggerlo

I moduli sono il linguaggio comune dell'algebra. Una rappresentazione di un gruppo è un modulo sulla sua algebra di gruppo, e un ideale di un anello è un modulo sull'anello. Un sistema di equazioni lineari a coefficienti interi è un'applicazione di moduli liberi su $\mathbb{Z}$. Le successioni esatte e il lemma del serpente sono i primi passi dell'algebra omologica e della topologia algebrica. Il prodotto tensoriale rende complesso uno spazio vettoriale reale, moltiplica due campi e costruisce l'algebra esterna di A2 su un anello qualsiasi. Il teorema di Artin-Wedderburn è alla base della teoria dei caratteri dei gruppi finiti, e le algebre di quaternioni e il gruppo di Brauer conducono alla teoria dei numeri. Ciascuna di queste idee è anche un calcolo che puoi fare a mano su un caso piccolo, e il libro mostra come.

Quando avrai finito il libro, potrai:

- lavorare con moduli sinistri, destri e bimoduli su anelli non commutativi, come $M_n(k)$, $k[G]$ e $\mathbb{H}$, e calcolare anelli di endomorfismi;
- leggere e percorrere diagrammi commutativi, e dimostrare e usare il lemma dei cinque e il lemma del serpente;
- decidere se un modulo è libero, proiettivo, iniettivo o piatto nei casi standard, e costruire risoluzioni libere;
- calcolare a mano le forme normali di Smith e di Hermite, e usarle per risolvere sistemi lineari su $\mathbb{Z}$, per trovare il gruppo critico di un grafo e le forme canoniche di una matrice;
- calcolare prodotti tensoriali e gruppi di omomorfismi, usare l'esattezza a destra e a sinistra, e dimostrare l'aggiunzione tensore-Hom;
- calcolare prodotti tensoriali di campi e di algebre di matrici, localizzare un modulo, e usare proprietà locali;
- lavorare con le algebre tensoriale, simmetrica, esterna e di Clifford, e dimostrare il teorema di Cayley-Hamilton su un anello commutativo qualsiasi;
- calcolare la lunghezza di un modulo, e dimostrare i teoremi di Jordan-Hölder e Krull-Schmidt per moduli di lunghezza finita;
- dimostrare il lemma di Schur, decidere se un modulo è semisemplice, e decomporre moduli e anelli semisemplici;
- dimostrare il teorema di Artin-Wedderburn e decomporre le algebre di gruppo di gruppi piccoli;
- calcolare il radicale di Jacobson, e dimostrare e usare il lemma di Nakayama;
- lavorare con algebre di quaternioni e algebre centrali semplici, dimostrare il teorema di Skolem-Noether, il teorema del doppio centralizzatore, il teorema di Frobenius e il piccolo teorema di Wedderburn, e calcolare $\operatorname{Br}(\mathbb{R})$;
- dimostrare che $R$ e $M_n(R)$ hanno gli stessi moduli, ed enunciare e usare il teorema di Morita.

## A chi è destinato questo libro

Il libro è per studenti del terzo anno universitario che hanno finito A2 Algebra lineare avanzata e A4 Anelli. È anche per adulti che lo studiano da soli, con una matita e un computer, spesso con un gruppo di studio. È uno dei libri di algebra del terzo anno, accanto ad A5 Teoria di Galois e A8 Rappresentazioni dei gruppi finiti. A8 parte da questo libro, così come A7 Algebra commutativa, A9 Algebre di Lie, A10 Algebra omologica e A18 Anelli non commutativi.

Ti servono i Capitoli 1, 2, 3, 4, 7, 8, 9, 10 e 11 di A4. Trattano anelli, ideali e anelli quoziente, anelli di frazioni, domini a ideali principali, il teorema cinese dei resti, e moduli su un anello commutativo. Trattano anche la forma normale di Smith e il teorema di struttura, le forme razionale e di Jordan, e le condizioni sulle catene. Questo libro richiama questi risultati per nome ed etichetta, e non li dimostra di nuovo. Ti servono i Capitoli 2, 7, 11 e 12 di A2, su spazi quoziente, la forma di Jordan, il prodotto tensoriale di spazi vettoriali e le potenze esterne. Ti servono l'equazione delle classi e il teorema di Jordan-Hölder per i gruppi da A3, Capitoli 4 e 9. Prima di cominciare fai il test @sec:a6-are-you-ready. Richiede circa 45 minuti. Ogni risposta indica la sezione di A2, A3 o A4 che insegna quell'abilità, così una risposta sbagliata ti dice cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa saprai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione comincia con un modulo che puoi calcolare a mano, come un gruppo abeliano finito, uno spazio vettoriale con una matrice, o un modulo su un anello di matrici $2 \times 2$. Poi dà definizioni, teoremi con dimostrazioni complete, e altri esempi. Una dimostrazione lunga comincia con il suo piano in passi numerati e un diagramma della dimostrazione. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/A6` del sorgente del libro, con test che li verificano. Calcolano forme normali di Smith e di Hermite, omologia di complessi di moduli liberi su $\mathbb{Z}$, gruppi critici di grafi, prodotti tensoriali e gruppi di omomorfismi di gruppi abeliani finiti. Calcolano anche prodotti in algebre di Clifford, la scomposizione di algebre di gruppo, radicali di Jacobson e algebre di quaternioni. Ognuno stampa numeri che puoi verificare a mano su un caso piccolo.
6. «Verifica» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva, e altri libri.
8. Un riepilogo.
9. Esercizi su una scala di quattro gradini. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Questo libro non ha riquadri con codice Lean. Molti dei suoi teoremi sono dimostrati anche in Lean, un programma che verifica ogni passo di una dimostrazione, nella libreria Lean della serie, e ogni capitolo ha un esercizio in Lean. F1, Capitolo 12 insegna a leggere Lean. La libreria Lean Mathlib contiene gran parte della teoria dei moduli, comprese successioni esatte, moduli proiettivi e iniettivi, prodotti tensoriali, moduli semisemplici, il teorema di Artin-Wedderburn, il radicale di Jacobson e l'equivalenza di Morita. Non contiene il teorema di Krull-Schmidt, il teorema di Skolem-Noether, il teorema del doppio centralizzatore né il teorema di Frobenius, per cui i teoremi su questi non hanno ancora una dimostrazione in Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Quattro tipi di modulo tornano in ogni capitolo. I primi due sono i $\mathbb{Z}$-moduli, che sono gruppi abeliani, e i $k[x]$-moduli, che sono spazi vettoriali con una matrice. Gli altri due sono moduli sull'anello delle matrici $M_2(k)$ e moduli sull'algebra di gruppo $k[C_n]$ di un gruppo ciclico. Prima di leggere un teorema generale, verificalo su uno di questi. Prima di leggere una dimostrazione con un diagramma, copia il diagramma e fai seguire un elemento attraverso di esso. La maggior parte dei diagrammi del libro è fatta di quadrati e righe di applicazioni, e un elemento che segui con il dito ti mostra perché la dimostrazione funziona.

Un computer è utile per matrici più grandi di $3 \times 3$ e per algebre di gruppo di dimensione superiore a 6, e i programmi in Go del libro fanno queste cose. Fai prima i casi piccoli a mano. La forma normale di Smith di una matrice intera $3 \times 3$ e la scomposizione di $\mathbb{Q}[C_6]$ richiedono pochi minuti con una matita, e insegnano più di quanto faccia il programma.

## Notazione

Gli anelli si scrivono $R$ e $S$. Hanno un $1$ e non sono necessariamente commutativi. Un campo è $k$ o $K$, e un anello a divisione è $D$. Un modulo è un modulo sinistro a meno che non si dica altro. ${}_R M$ è un $R$-modulo sinistro e $M_R$ è un $R$-modulo destro, e ${}_R M_S$ è un $(R, S)$-bimodulo. $R^{\mathrm{op}}$ è l'anello opposto di $R$. $\operatorname{Hom}_R(M, N)$ è il gruppo degli omomorfismi di $R$-moduli da $M$ a $N$, e $\operatorname{End}_R(M)$ è l'anello degli endomorfismi di $M$. $M \otimes_R N$ è il prodotto tensoriale di un modulo destro $M$ e un modulo sinistro $N$. $S^{-1}M$ è la localizzazione di un modulo rispetto a un insieme moltiplicativo $S$, e $M_{\mathfrak{p}}$ la sua localizzazione in un primo $\mathfrak{p}$. $\ell(M)$ è la lunghezza di $M$, $\operatorname{soc}(M)$ è il suo soccolo, e $J(R)$ è il radicale di Jacobson di $R$. In A2 la lettera $J$ è una matrice di Jordan; in questo libro $J(R)$ è sempre il radicale.

$M_n(R)$ è l'anello delle matrici $n \times n$ su $R$, e $T_n(k)$ è l'anello delle matrici triangolari superiori su $k$. $k[G]$ è l'algebra di gruppo di un gruppo finito $G$ su $k$, e $C_n$ è il gruppo ciclico di ordine $n$. $\mathbb{H}$ è l'anello dei quaternioni di Hamilton, $(a, b)_k$ è l'algebra dei quaternioni su $k$ con $i^2 = a$, $j^2 = b$ e $ij = -ji$, e $\operatorname{Br}(k)$ è il gruppo di Brauer di $k$. $\mathbb{Z}/n$, $\mathbb{Z}_{(p)}$ e $\mathbb{Z}(p^\infty)$ sono gli interi modulo $n$, i razionali con denominatori primi rispetto a $p$, e il gruppo di Prüfer. Un riferimento come «A4, Sezione 9.3» indica una sezione di A4.

## Le cinque parti

La Parte I, Capitoli da 1 a 4, dà il linguaggio: moduli su un anello qualsiasi, bimoduli e anelli di endomorfismi, successioni esatte con il lemma dei cinque e il lemma del serpente, e moduli liberi e proiettivi. Il suo ultimo capitolo applica il teorema di struttura di A4 a sistemi lineari interi, gruppi critici di grafi e forme normali di matrici. La Parte II, Capitoli da 5 a 8, costruisce i due funtori della materia, il prodotto tensoriale e Hom, e dimostra l'aggiunzione tra di essi. Usa l'aggiunzione per moduli iniettivi e piatti, per la localizzazione, e per le algebre tensoriale, simmetrica, esterna e di Clifford. La Parte III, Capitolo 9, misura i moduli per lunghezza e dimostra i teoremi di Jordan-Hölder e Krull-Schmidt. La Parte IV, Capitoli da 10 a 12, studia moduli e anelli semisemplici, dimostra il teorema di Artin-Wedderburn, e usa il radicale di Jacobson per studiare gli anelli che non sono semisemplici. La Parte V, Capitoli 13 e 14, studia le algebre centrali semplici, le algebre di quaternioni e il gruppo di Brauer, e finisce con l'equivalenza di Morita, che dice quando due anelli hanno gli stessi moduli.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno conduce a un gruppo di libri successivi.

- Il nucleo, per ogni lettore: Capitoli da 1 a 3, 5 e 6.
- Il percorso verso le rappresentazioni di gruppi finiti (A8): Capitoli da 1 a 3, 5, 6 e da 9 a 13.
- Il percorso verso l'algebra commutativa (A7): Capitoli da 1 a 7 e 9, e le Sezioni da 12.1 a 12.3 sul radicale e il lemma di Nakayama.
- Il percorso verso l'algebra omologica (A10): Capitoli da 1 a 3 e da 5 a 8, con i Capitoli 13 e 14 per due sue sezioni.
- Il percorso verso le algebre di Lie e gli anelli non commutativi (A9 e A18): Capitoli 1, 2, 5, 8, 9 e 10.
- Il percorso per il calcolo e le applicazioni: Capitoli da 1 a 5.
- Un corso di un semestre: Capitoli da 1 a 3, 5, 6 e da 9 a 11.
