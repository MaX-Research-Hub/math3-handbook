---
title: Note
source: content/S18-exponentials-and-logarithms/07-logarithms/notes.md
source_hash: "ed95d65a"
translator: agent
reviewed_by: ""
---

## Storia

I logaritmi furono inventati per risparmiare lavoro. Gli astronomi e i marinai del XVI secolo moltiplicavano numeri lunghi a mano ogni giorno. Il proprietario terriero scozzese John Napier (Nepero) dedicò circa vent'anni a un metodo [@hobson1914] che trasforma un prodotto in una somma. Nel 1614 lo pubblicò in latino, come *Mirifici logarithmorum canonis descriptio*, «una descrizione della meravigliosa regola dei logaritmi», con una tavola dei suoi numeri [@napier1614]. Formò la parola dal greco *logos*, rapporto, e *arithmos*, numero [@miller2026l]. I logaritmi di Nepero non erano i nostri: non avevano una base nel nostro senso, ed erano costruiti per i seni dell'astronomia.

Henry Briggs, professore di geometria al Gresham College di Londra, lesse il libro e viaggiò a Edimburgo nel 1615 per incontrare Nepero. Briggs propose i logaritmi in base 10, e Nepero propose che il logaritmo di 1 fosse 0. Questo diede il logaritmo decimale della @sec:logd-common-natural. Nel 1624 Briggs pubblicò i logaritmi decimali dei numeri interi da 1 a 20 000 e da 90 000 a 100 000, con 14 decimali [@oconnor1999bg]. Per più di trecento anni, le tavole dei logaritmi decimali e il regolo calcolatore, due righelli con la scala della @fig:logd-common (@fig:logd-slide-rule), furono gli strumenti degli ingegneri [@smithsonian2026b].

::: figure fig:logd-slide-rule {fig=s18-logd-slide-rule width=1}
Un regolo calcolatore moltiplica sommando lunghezze. Ogni scala colloca il numero $y$ alla distanza $\log y$ dal suo inizio. Si sposta la scala superiore in modo che il suo 1 stia sopra il 2 della scala inferiore. Allora il suo 3 sta sopra 6, il prodotto $2 \cdot 3$. Il motivo è la proprietà $\log 2 + \log 3 = \log 6$ del Capitolo 8.
:::

Nepero e Briggs non concepivano il logaritmo come un esponente, perché gli esponenti frazionari e reali non erano ancora in uso. Eulero diede la definizione moderna nella sua *Introductio* del 1748 [@euler1748, Capitolo 6; @euler1748bruce, Sezione 102]: se $a^z = y$, allora $z$ è il logaritmo di $y$ in base $a$. Dimostrò che ogni numero positivo ne ha uno, come nel @thm:logd-exists, e usò la base $e$ per il logaritmo naturale. I nomi brevi $\log$ e $\ln$ arrivarono più tardi, e ancora oggi i libri non sono d'accordo [@cajori1928].

## Dove porta questo capitolo

Il Capitolo 8 dimostra le proprietà dei logaritmi, come $\log_b (xy) = \log_b x + \log_b y$. Questa proprietà è il motivo per cui Nepero inventò i logaritmi: trasforma un prodotto in una somma. Il Capitolo 8 dimostra anche la regola $\log_b y = \frac{\log y}{\log b}$, che trova qualsiasi logaritmo con il tasto $\log$. Il Capitolo 9 risolve equazioni esponenziali con i logaritmi, il Capitolo 10 calcola tempi di dimezzamento e tempi di raddoppio, e il Capitolo 11 studia le scale dei logaritmi decimali per il suono, i terremoti e l'acidità.

N1, *Analisi*, definisce il logaritmo naturale in modo diverso, come l'area sotto la curva $y = \frac{1}{t}$ da 1 a $x$, e dimostra che la pendenza di $\ln x$ in $x$ è $\frac{1}{x}$. Ne segue che la pendenza di $b^x$ in $(0, 1)$ è $\ln b$ per ogni corda, non solo per quelle della @prop:logd-slope. Le frazioni che catturano $\log_2 3$ nella @sec:logd-estimate derivano dalla frazione continua di $\log_2 3$, un argomento della teoria dei numeri.

## Altri libri

Axler [@axler2012] definisce i logaritmi come funzioni inverse e disegna i loro grafici. Simmons [@simmons1981] presenta il logaritmo decimale e quello naturale per un corso di precalcolo. Maor [@maor1994] racconta la storia di Nepero, Briggs e del regolo calcolatore, e la collega al numero $e$.
