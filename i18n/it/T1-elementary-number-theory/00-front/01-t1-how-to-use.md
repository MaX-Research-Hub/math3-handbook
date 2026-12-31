---
title: Come usare questo libro
source: content/T1-elementary-number-theory/00-front/01-t1-how-to-use.md
source_hash: "147fad2f"
translator: agent
reviewed_by: ""
---

Il numero primo 13 è $2^2 + 3^2$, e il numero primo 7 non è una somma di due quadrati. La congruenza $x^2 \equiv 2 \pmod{7}$ ha le soluzioni $x \equiv 3$ e $x \equiv 4$, e $x^2 \equiv 3 \pmod{7}$ non ne ha nessuna. L'equazione $x^2 - 61y^2 = 1$ ha una soluzione in interi positivi, e la più piccola ha $x = 1766319049$. Un computer riconosce in una frazione di secondo che un numero di 600 cifre è primo, e nessun metodo noto trova i fattori di un prodotto di due primi di questo tipo. Questo libro spiega ognuno di questi fatti. Il suo teorema centrale è la legge di reciprocità quadratica, che dimostra in due modi. La @fig:t1-chapter-graph mostra le sei parti del libro e come dipendono l'una dall'altra.

::: figure fig:t1-chapter-graph {fig=t1-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in sei parti, con titoli brevi. Ogni parte usa la Parte I, quindi la Parte I è disegnata come una striscia sotto le altre. La Parte VI usa tutte le altre parti, quindi è disegnata come una striscia sopra di esse. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. La Parte II è usata dalle Parti III e V, e la Parte III dalle Parti IV e V.
:::

## Perché leggerlo

F1 Dimostrazioni insegna divisibilità, numeri primi, congruenze, i teoremi di Fermat ed Eulero, il teorema cinese dei resti e RSA. Questo libro pone le domande successive. Quali primi sono somme di due quadrati? Quando $x^2 \equiv a \pmod{p}$ ha una soluzione, e come la si trova? Quali equazioni hanno soluzioni intere, e come si dimostra che un'equazione non ne ha nessuna? Quanti primi ci sono fino a $x$? Come fa un computer a verificare che un numero di centinaia di cifre è primo? Le risposte usano solo gli interi, ma sono alcuni dei risultati più profondi e più antichi della matematica. Al libro serve solo F1, quindi uno studente forte dell'ultimo anno di scuola superiore può leggerlo. Il suo ultimo capitolo raccoglie i metodi della teoria dei numeri che usano i problemi delle olimpiadi.

Quando avrai finito il libro, potrai:

- calcolare in $\mathbb{Z}/n\mathbb{Z}$: risolvere congruenze lineari e polinomiali, sollevare una radice modulo $p$ a una radice modulo $p^k$, e dividere un problema modulo $n$ in problemi modulo potenze di primi;
- calcolare l'ordine di un elemento invertibile modulo $n$, trovare radici primitive e dire quali moduli le ammettono;
- stabilire se $x^2 \equiv a \pmod{p}$ ha una soluzione con i simboli di Legendre e di Jacobi e con la legge di reciprocità quadratica, e trovare la soluzione;
- dimostrare la reciprocità quadratica in due modi: con il lemma di Gauss e un conteggio di punti a coordinate intere, e con le somme di Gauss;
- lavorare con funzioni moltiplicative, la convoluzione di Dirichlet e l'inversione di Möbius, e stimare somme di funzioni aritmetiche;
- dire quali numeri sono somme di due quadrati e in quanti modi, e dimostrare che ogni intero positivo è una somma di quattro quadrati;
- calcolare frazioni continue e i loro convergenti, e usarle per le approssimazioni migliori e per l'equazione di Pell;
- risolvere equazioni diofantee con le scomposizioni, le congruenze e la discesa infinita;
- dimostrare le stime di Chebyshev per il numero di primi fino a $x$, e il postulato di Bertrand;
- verificare che un intero di centinaia di cifre è primo, fattorizzare numeri piccoli, e spiegare perché RSA funziona e che cosa può romperlo;
- usare gli ordini, il sollevamento dell'esponente, il salto di Viète e il teorema di Zsigmondy nei problemi delle olimpiadi.

## A chi è rivolto questo libro

Il libro è per studenti del secondo anno universitario che hanno finito F1 Dimostrazioni. È anche per studenti forti della scuola superiore che si preparano alle olimpiadi matematiche, e per adulti che vogliono imparare la teoria dei numeri che usano la crittografia e il resto della matematica. È il primo libro dello scaffale sulla teoria dei numeri. T2 Teoria algebrica dei numeri, T3 Teoria analitica dei numeri e T4 Curve ellittiche partono da qui.

Ti serve F1, in particolare i Capitoli 8 e 9: divisibilità, algoritmo di Euclide e identità di Bézout, numeri primi e fattorizzazione unica, congruenze, i teoremi di Fermat ed Eulero, il teorema cinese dei resti e RSA. Ti serve da F1 anche la dimostrazione per assurdo del Capitolo 3, le relazioni di equivalenza del Capitolo 6, l'induzione e i coefficienti binomiali del Capitolo 7, e il principio dei cassetti del Capitolo 10. Dalla scuola ti servono le equazioni di secondo grado e le formule di Vieta (S15), e le radici dell'unità nel piano complesso (S23, Capitolo 10). Molti lettori hanno anche letto D1 Matematica discreta, N1 Analisi e A3 Gruppi. Questo libro non ne ha bisogno, ma indica i punti di contatto. Prima di tutto fai il test della @sec:t1-are-you-ready. Ci vogliono circa 40 minuti. Ogni risposta indica la sezione che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con una tabella o un piccolo calcolo che puoi fare a mano, e poi dà definizioni, teoremi con dimostrazioni complete e altri esempi. Un riquadro con il nome «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Molte sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/T1` del sorgente del libro, con dei test che li verificano. Calcolano potenze e inversi modulo $n$, radici primitive, radici quadrate modulo $p$, simboli di Legendre e di Jacobi, funzioni aritmetiche, frazioni continue, soluzioni dell'equazione di Pell, e verificano se i numeri sono primi e li fattorizzano.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove portano nella matematica successiva, e altri libri.
8. Un riepilogo.
9. Esercizi su una scala di quattro passi. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e da libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

Questo libro non ha riquadri con codice Lean. Molti dei suoi teoremi sono dimostrati anche in Lean, un programma che controlla ogni passo di una dimostrazione, nella libreria Lean della serie. F1, Capitolo 12 insegna a leggere Lean.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

La teoria dei numeri è una materia sperimentale. Prima di leggere un teorema, calcola: elenca i quadrati modulo 13, gli ordini degli elementi invertibili modulo 11, la frazione continua di $\sqrt{7}$. La maggior parte dei teoremi di questo libro è stata trovata a partire da tabelle come queste, e una tabella spesso mostra l'idea di una dimostrazione. Un computer è utile per le tabelle grandi, e i programmi Go del libro ne producono la maggior parte. Fai prima quelle piccole a mano.

## Notazione

Il libro scrive $\mathbb{Z}/n\mathbb{Z}$ per gli interi modulo $n$, e $(\mathbb{Z}/n\mathbb{Z})^\times$ per i suoi elementi invertibili, cioè le classi che hanno un inverso. F1 scrive $\mathbb{Z}_n$ per lo stesso insieme, e A3 scrive $U(n)$ per gli elementi invertibili. I libri successivi sulla teoria dei numeri usano $\mathbb{Z}_p$ per un altro oggetto, gli interi $p$-adici, quindi questo libro non usa $\mathbb{Z}_n$. L'ordine di $a$ modulo $n$ è $\operatorname{ord}_n(a)$. Il simbolo di Legendre $\left(\frac{a}{p}\right)$ vale $1$ quando $a$ è un quadrato non nullo modulo $p$, $-1$ quando non è un quadrato, e $0$ quando $p$ divide $a$. L'esponente di $p$ in $n$ è $v_p(n)$. Il Capitolo 5 usa $\tau(n)$ per il numero di divisori di $n$, $\sigma(n)$ per la loro somma e $\mu(n)$ per la funzione di Möbius; alcuni libri scrivono $d(n)$ al posto di $\tau(n)$. Il Capitolo 10 usa $\pi(x)$ per il numero di primi fino a $x$, e $\log x$ per il logaritmo naturale. Un riferimento come «F1, Sezione 9.5» indica una sezione di F1.

## Le sei parti

La Parte I, Capitoli 1 e 2, studia gli interi modulo $n$: congruenze lineari e polinomiali, gli elementi invertibili, il teorema cinese dei resti come applicazione e il sollevamento alle potenze di primi. Poi studia gli ordini degli elementi invertibili e le radici primitive. La Parte II, Capitoli 3 e 4, chiede quali numeri sono quadrati modulo un primo. Definisce il simbolo di Legendre e dimostra la legge di reciprocità quadratica, la tappa fondamentale del libro, in due modi. La Parte III, Capitoli 5 e 6, studia funzioni come il numero e la somma dei divisori di $n$, con la convoluzione di Dirichlet e l'inversione di Möbius. Poi stabilisce quali numeri sono somme di due e di quattro quadrati. La Parte IV, Capitoli da 7 a 9, approssima i numeri reali con frazioni per mezzo delle frazioni continue, risolve così l'equazione di Pell e affronta altre equazioni diofantee con le scomposizioni, le congruenze e la discesa. La Parte V, Capitoli 10 e 11, conta i primi con le stime di Chebyshev e il postulato di Bertrand, dà una prima occhiata ai primi in progressioni aritmetiche, e verifica se i numeri sono primi e li fattorizza. La Parte VI, Capitolo 12, raccoglie i metodi del libro che usano i problemi delle olimpiadi.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ognuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli da 1 a 5, Sezioni da 6.1 a 6.3, Sezioni da 7.1 a 7.4, e Capitolo 8.
- Il percorso per le olimpiadi: Capitoli da 1 a 3, Sezione 4.1, Sezioni da 6.1 a 6.3, Capitolo 9 e Capitolo 12.
- Il percorso su calcolo e crittografia: Capitoli 1 e 2, Sezioni 3.1, 3.2 e 3.4, Sezione 4.6 e Capitolo 11, con i programmi Go.
- Il percorso verso T2 Teoria algebrica dei numeri e T4 Curve ellittiche: Capitoli da 1 a 4 e Capitoli da 6 a 9.
- Il percorso verso T3 Teoria analitica dei numeri: Capitoli 1 e 2, Capitolo 5 e Capitolo 10.
