---
title: Note
source: content/F3-set-theory/04-transfinite-recursion/notes.md
source_hash: "d495b245"
translator: agent
reviewed_by: ""
---

## Storia

L'iterazione transfinita iniziò prima dei numeri transfiniti. Nel suo articolo del 1872 sulle serie trigonometriche [@cantor1872], Cantor definì l'insieme derivato $P'$ di un insieme $P$ di punti, cioè l'insieme dei suoi punti di accumulazione, e le sue iterate $P^{(n)}$. Nella quinta parte della sua serie sugli insiemi di punti, del 1883 [@cantor1883], introdusse i numeri transfiniti mediante due principi di generazione, il successore e il limite. Lo stesso articolo dà il nome agli insiemi perfetti ed enuncia una prima forma del teorema secondo cui un insieme chiuso è l'unione di un insieme perfetto e di un insieme numerabile. L'@exr:tfr-cantor-derived segue questa linea.

Il libro di Hausdorff del 1914 [@hausdorff1914] presentò l'induzione transfinita e la ricorsione transfinita come principi di lavoro, da usare nelle dimostrazioni e nelle definizioni. Nel 1915 Friedrich Hartogs [@hartogs1915] lavorò nel sistema di assiomi di Zermelo senza l'assioma della scelta. Per ogni insieme diede un insieme ben ordinato che non vi può essere applicato iniettivamente, e concluse che la confrontabilità di due insiemi qualsiasi implica il teorema del buon ordinamento. Kanamori riferisce che Hessenberg gli mostrò come descrivere i buoni ordinamenti mediante sistemi di segmenti finali [@kanamori2012]. L'@exr:tfr-hartogs dà la dimostrazione con gli strumenti di questo capitolo.

John von Neumann diede al teorema di ricorsione la sua forma moderna nel 1928 [@vonneumann1928]. Dimostrò, con l'assioma di rimpiazzamento, che una funzione sugli ordinali è determinata da una regola che ricava ogni valore dai precedenti. La sua dimostrazione mette insieme funzioni definite sui segmenti iniziali, come fanno le approssimazioni del @thm:tfr-recursion. La storia del rimpiazzamento di Kanamori [@kanamori2012] osserva che la dimostrazione richiede il rimpiazzamento negli stadi limite, dove i pezzi devono essere raccolti in un insieme.

Andrzej Mostowski dimostrò il teorema di collasso come Teorema 3 di un articolo del 1949 su un enunciato indecidibile dell'aritmetica [@mostowski1949]. Divenne il strumento standard per sostituire un modello estensionale ben fondato della teoria degli insiemi con uno transitivo.

## Dove porta questo capitolo

Il Capitolo 5 definisce la somma, il prodotto e la potenza di ordinali per ricorsione con tre casi, come nell'@ex:tfr-ordinal-sum. I numeri $\varepsilon$ del Capitolo 5 sono i punti fissi della funzione normale $\alpha \mapsto \omega^\alpha$. Il Capitolo 6 usa l'ordinale $h(X)$ dell'@exr:tfr-hartogs per costruire gli ordinali iniziali $\omega_\alpha$, mediante una ricorsione su $\alpha$. Il Capitolo 7 enuncia l'assioma della scelta dipendente dell'@exr:tfr-descending e dimostra il lemma di Zorn mediante una ricorsione transfinita che effettua una scelta a ogni passo. Il Capitolo 9 usa i punti fissi delle funzioni normali per costruire gli club. Il Capitolo 10 definisce gli stadi $V_\alpha$ dell'@ex:tfr-stages e il rango di un insieme per ricorsione su $\in$, con la chiusura transitiva della @prop:tfr-epsilon-well-founded.

In Lean, `WellFounded.fix` è il modo per definire una funzione per ricorsione non strutturale, e Lean stesso dimostra che tali definizioni terminano per una relazione ben fondata.

## Altri libri

*Elements of Set Theory* di H. Enderton [@enderton1977] dimostra il teorema di ricorsione transfinita per i buoni ordinamenti, mediante approssimazioni, e aggiunge molti esercizi. *Set Theory* di K. Kunen [@kunen2011] tratta la ricorsione su relazioni ben fondate i cui predecessori formano insiemi, e dimostra il collasso di Mostowski in quella forma. *Set Theory* di T. Jech [@jech2003] dà tutti i risultati di questo capitolo in poche pagine, ed è il riferimento standard.
