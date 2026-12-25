---
title: Note
source: content/F1-proofs/07-induction/notes.md
source_hash: "6c3f9831"
translator: agent
reviewed_by: ""
---

## Storia

I ragionamenti che passano da un caso al successivo sono antichi. Intorno all'anno 1000 il matematico persiano al-Karaji usò un ragionamento di questo tipo per trovare la somma dei cubi e costruì il triangolo dei coefficienti binomiali riga per riga. Yang Hui stampò il triangolo in Cina nel 1261, ed era già noto in India e in Persia prima di allora. Nel 1575 Francesco Maurolico dimostrò che la somma dei primi $n$ numeri dispari è $n^2$ con un ragionamento che passa da ogni caso al successivo, proprio come nell'@ex:ind-odd-sum. Blaise Pascal scrisse il suo trattato sul triangolo aritmetico nel 1654, e vi dimostrò una proprietà del triangolo mediante un caso base e un passo induttivo, enunciati a parole come due lemmi. Anthony Edwards racconta tutta questa storia [@edwards2002]. Il nome «induzione matematica» arrivò dopo: Augustus De Morgan lo usò in una voce enciclopedica del 1838.

Il metodo del controesempio minimo nella @sec:well-ordering è il metodo della discesa infinita di Pierre de Fermat, della metà del XVII secolo. Da una soluzione di un problema ne produce una più piccola, così che nessuna soluzione può esistere. Richard Dedekind nel 1888 e Giuseppe Peano nel 1889 fecero dell'induzione un assioma dei numeri naturali. L'articolo di Peano, scritto in latino, è tradotto nella raccolta di testi di van Heijenoort [@vanheijenoort1967]. La scelta di questo libro di far partire $\mathbb{N}$ da 0 segue la teoria degli insiemi del XX secolo e Lean, mentre Peano partiva da 1.

Leonardo Pisano pose il problema dei conigli nel suo *Liber Abaci* del 1202; Laurence Sigler tradusse il libro in inglese [@sigler2002]. Il nome «numeri di Fibonacci» è di Édouard Lucas e risale agli anni Settanta dell'Ottocento. La storia di Gauss e della somma $1 + 2 + \dots + 100$ proviene da una biografia scritta dopo la sua morte, e i dettagli sui numeri variano da un racconto all'altro [@oconnor1996b]. Solomon Golomb diede la dimostrazione con i tromini della @prop:ind-tromino nel 1954, quando battezzò i poliomini [@golomb1994]. La falsa dimostrazione sui cavalli è un classico scherzo tra matematici, spesso attribuita a George Pólya. La dimostrazione della disuguaglianza tra le medie per induzione in avanti e all'indietro, nell'@exr:ind-am-gm, viene dal corso di analisi di Cauchy [@cauchy1821].

## Dove porta questo capitolo

L'induzione compare in ogni capitolo successivo. Il Capitolo 8 dimostra l'algoritmo della divisione dal @thm:well-ordering, e l'algoritmo di Euclide si ferma perché i suoi resti sono numeri naturali che decrescono. Il Capitolo 9 dimostra l'unicità della scomposizione in primi per induzione forte, la seconda metà della @prop:ind-prime-product. Il Capitolo 10 definisce la cardinalità di un insieme finito e dimostra per induzione che $\{1, \dots, n + 1\}$ non ammette iniezioni in $\{1, \dots, n\}$. Il Capitolo 11 dimostra il teorema di ricorsione, cioè la parte sull'esistenza delle definizioni ricorsive della @sec:recursive-definitions, e costruisce l'addizione e la moltiplicazione su $\mathbb{N}$ per ricorsione.

Fuori da questo volume, D1, *Matematica discreta*, risolve in generale le ricorrenze come $a_{n+1} = 2a_n + 1$ e $F_{n+2} = F_{n+1} + F_n$, e conta con i coefficienti binomiali. N1, *Analisi*, definisce successioni per ricorsione e ne dimostra i limiti. Ogni analisi di un algoritmo che chiama sé stesso, dall'ordinamento alla ricerca, conta i propri passi con una ricorrenza e ne dimostra la stima per induzione, come nella @prop:ind-fib-calls.

## Altri libri

*How to Prove It* di Velleman ha un capitolo sull'induzione con un trattamento accurato dell'induzione forte e della ricorsione [@velleman2019]. Il *Book of Proof* di Hammack, gratuito, tratta l'induzione nel Capitolo 10, con molti esercizi brevi [@hammack2018]. *Concrete Mathematics* di Graham, Knuth e Patashnik è il libro da leggere dopo: parte dal rompicapo dei dischi della @sec:recursive-definitions e insegna in profondità somme, coefficienti binomiali e numeri di Fibonacci [@graham1994]. Per Lean, la documentazione di Mathlib sui nomi della @sec:induction-in-lean, come `Finset.sum_range_succ` e `add_pow`, porta ai file con le somme e il teorema del binomio [@mathlib2026].
