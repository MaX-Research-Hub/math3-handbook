---
title: Come usare questo libro
source: content/A4-rings/00-front/01-a4-how-to-use.md
source_hash: "90320297"
translator: agent
reviewed_by: ""
---

Gli interi e i polinomi in una variabile si comportano nello stesso modo. In entrambi puoi dividere con resto, trovare un massimo comune divisore con l'algoritmo di Euclide e scrivere ogni elemento come prodotto di primi in un solo modo. Nei numeri $a + b\sqrt{-5}$ con $a$ e $b$ interi, quest'ultima regola non vale: $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$, e in nessuno dei due prodotti un fattore si spezza ulteriormente. Questo libro individua ciò che hanno in comune gli interi e i polinomi, e spiega perché la regola non vale in altri anelli. La sua terza parte dimostra un teorema sui moduli su un anello. Due risultati di libri precedenti ne seguono: la classificazione dei gruppi abeliani finiti in A3 e le forme canoniche delle matrici in A2. La @fig:a4-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:a4-chapter-graph {fig=a4-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro in quattro parti, con titoli brevi. Tutte le parti usano la Parte I, che perciò è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della parte di arrivo usa un capitolo di quella di partenza. La Parte II è usata dalle Parti III e IV, e la Parte III è usata dalla Parte IV.
:::

## Perché leggerlo

Un anello è un insieme in cui puoi sommare, sottrarre e moltiplicare. Gli interi, gli interi modulo $n$, i polinomi e le matrici quadrate sono anelli. Le idee di questo libro si applicano a tutti loro insieme. Con esse puoi costruire i campi finiti che usano i codici e la crittografia, e puoi controllare se un polinomio si scompone. Puoi anche risolvere insieme molte congruenze, e puoi vedere perché una matrice è simile a esattamente una matrice in forma canonica razionale. La teoria di Galois, la teoria algebrica dei numeri, la geometria algebrica e la topologia algebrica partono tutte da anelli e moduli.

Quando hai finito il libro, puoi:

- lavorare con anelli, sottoanelli, ideali e omomorfismi di anelli, e con gli anelli $\mathbb{Z}/n$, $\mathbb{Z}[i]$, $\mathbb{Z}[\sqrt{d}]$, $F[x]$, gli anelli di matrici e gli anelli di funzioni;
- formare anelli quoziente, usare i teoremi di isomorfismo e decidere quando un anello quoziente è un dominio d'integrità o un campo;
- costruire il campo delle frazioni di un dominio d'integrità e trovare la caratteristica di un campo;
- dimostrare che un dominio euclideo è un dominio a ideali principali e che un dominio a ideali principali ha fattorizzazione unica, e trovare anelli in cui la scomposizione non è unica;
- dimostrare il lemma di Gauss e che $R[x]$ ha fattorizzazione unica quando $R$ ce l'ha, e controllare se un polinomio è irriducibile;
- usare il teorema cinese dei resti per gli ideali, con l'interpolazione dei polinomi come uno dei suoi casi;
- lavorare con moduli, sottomoduli, moduli quoziente, somme dirette, moduli liberi e successioni esatte;
- dimostrare il teorema di struttura per i moduli finitamente generati su un dominio a ideali principali con la forma normale di Smith;
- ricavarne la classificazione dei gruppi abeliani finitamente generati e le forme canoniche razionale e di Jordan;
- dimostrare il teorema della base di Hilbert e usare la condizione di catena ascendente.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito A3 Gruppi e A2 Algebra lineare avanzata. È anche per adulti che studiano da autodidatti e vogliono la teoria degli anelli che il resto della matematica usa. È il secondo libro di algebra del secondo anno. A5, A6 Moduli, F6 Teoria delle categorie e G5 Topologia algebrica partono da qui.

Ti servono i Capitoli da 1 a 3 e il Capitolo 8 di A3: gruppi, omomorfismi, gruppi quoziente, i teoremi di isomorfismo e i gruppi abeliani finitamente generati. Ti servono i Capitoli 1, 2 e da 5 a 7 di A2: campi, spazi quoziente, polinomi di un operatore, il polinomio minimo e le forme canoniche di Jordan e razionale. Ti servono anche i Capitoli da 6 a 9 di F1: relazioni di equivalenza, divisibilità, numeri primi e congruenze. Molti lettori hanno anche letto T1 Teoria elementare dei numeri. Questo libro non ne ha bisogno, ma indica dove si incontrano. Fai prima il test (@sec:a4-are-you-ready). Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di A3, A2 o F1 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: cosa sai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con una figura o un piccolo esempio con numeri, e poi dà definizioni, teoremi con dimostrazioni complete e altri esempi. Un riquadro con il nome «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/A4` del sorgente del libro, con test che li verificano. Calcolano in $\mathbb{Z}/n$ e in campi finiti, scompongono interi gaussiani, controllano se un polinomio è irriducibile e risolvono sistemi di congruenze. Calcolano anche la forma normale di Smith e le forme canoniche di una matrice, e trovano i generatori di un ideale monomiale.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva e altri libri.
8. Un riassunto.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo.

Questo libro non ha riquadri con codice Lean. Molti dei suoi teoremi sono dimostrati anche in Lean, un programma che verifica ogni passo di una dimostrazione, nella libreria Lean della serie. F1, Capitolo 12 insegna a leggere Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovare l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Prova ogni definizione su anelli piccoli. Gli interi modulo 12, gli interi gaussiani disegnati come punti del piano, i polinomi con coefficienti modulo 2 e le matrici $2 \times 2$ mostrano la maggior parte delle idee del libro. Scrivi le loro tabelle, disegna le loro figure e verifica ogni nuovo teorema su di essi prima di leggerne la dimostrazione.

Un computer è utile per verificare calcoli in anelli grandi, e i programmi Go del libro ne fanno la maggior parte. Fai prima quelli piccoli a mano.

## Notazione

Ogni anello in questo libro ha un elemento $1$, e un omomorfismo di anelli manda $1$ in $1$. Alcuni libri non richiedono un $1$, e il Capitolo 1 dà un esempio. Dal Capitolo 3 in poi, gli anelli sono commutativi, e il testo lo dice dove conta. $R^\times$ è il gruppo degli elementi invertibili di un anello $R$, come $U(n) = (\mathbb{Z}/n)^\times$ in A3. $(a)$ è l'ideale generato da $a$, e $(a_1, \dots, a_n)$ è l'ideale generato da $a_1, \dots, a_n$. $I + J$, $IJ$ e $I \cap J$ sono la somma, il prodotto e l'intersezione di due ideali. $R/I$ è l'anello quoziente, e $a + I$ è la classe di $a$.

$\mathbb{Z}/n$ è l'anello degli interi modulo $n$, come in A3, e $\mathbb{F}_p$ è il campo $\mathbb{Z}/p$ per un primo $p$. $R[x]$ è l'anello dei polinomi con coefficienti in $R$, $F(x)$ è il campo delle funzioni razionali su un campo $F$, e $\operatorname{Frac} R$ è il campo delle frazioni di un dominio d'integrità $R$. $\mathbb{Z}[\sqrt{d}]$ è l'anello dei numeri $a + b\sqrt{d}$ con $a$ e $b$ interi, e $N(a + b\sqrt{d}) = a^2 - db^2$ è la loro norma. I moduli si scrivono $M$ e $N$, $R^n$ è il modulo libero di rango $n$, e $\operatorname{Hom}_R(M, N)$ è l'insieme degli omomorfismi da $M$ a $N$. Per un operatore lineare $T$ su uno spazio vettoriale $V$ su $F$, $V_T$ è $V$ come modulo su $F[x]$, come in A2, Capitolo 7. Un riferimento come «A3, Sezione 8.4» punta a una sezione di A3.

## Le quattro parti

La Parte I, Capitoli da 1 a 3, dà il linguaggio: anelli e loro esempi, ideali e omomorfismi, anelli quoziente con i teoremi di isomorfismo, ideali primi e massimali, domini d'integrità e campi delle frazioni. La Parte II, Capitoli da 4 a 7, riguarda la scomposizione in fattori. Confronta domini euclidei, domini a ideali principali e domini a fattorizzazione unica, dimostra il lemma di Gauss, dà criteri per riconoscere i polinomi irriducibili e dimostra il teorema cinese dei resti per gli anelli. La Parte III, Capitoli da 8 a 10, dà i moduli e i loro omomorfismi, dimostra il teorema di struttura su un dominio a ideali principali con la forma normale di Smith, e ricava da esso le forme canoniche di A2. La Parte IV, Capitolo 11, dà le condizioni di catena e il teorema della base di Hilbert, l'inizio dell'algebra commutativa.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli da 1 a 5, Sezioni da 6.1 a 6.3, Capitolo 7, e Capitoli 8 e 9.
- Il percorso verso A5: Capitoli da 1 a 6.
- Il percorso verso A6 Moduli: Capitoli 1, 2, 4, 8, 9 e 11.
- Il percorso di algebra lineare: Capitoli 1, 2, 4, 8, 9 e 10.
- Il percorso di teoria dei numeri: Capitoli da 1 a 4, Capitolo 7 e Sezione 11.6.
- Il percorso di calcolo: Sezioni 2.6, 4.3, da 6.4 a 6.6, 7.5, 9.3 e 11.4, con i programmi Go.
