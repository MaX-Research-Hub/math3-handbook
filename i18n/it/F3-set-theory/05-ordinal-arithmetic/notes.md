---
title: Note
source: content/F3-set-theory/05-ordinal-arithmetic/notes.md
source_hash: "a57c2605"
translator: agent
reviewed_by: ""
---

## Storia

Georg Cantor definì la somma e il prodotto dei suoi numeri transfiniti nel 1883, nello stesso articolo che li introdusse [@cantor1883]. In quell'articolo scriveva il moltiplicatore a sinistra. Nei suoi lavori successivi invertì questa convenzione. La prima parte dei suoi *Beiträge* del 1895 definisce la somma e il prodotto dei tipi d'ordine, con il moltiplicando a sinistra e il moltiplicatore a destra, come in questo capitolo [@cantor1895]. La seconda parte, del 1897, li applica ai numeri ordinali degli insiemi ben ordinati [@cantor1897]. Le sue sezioni sulla seconda classe di numeri, gli ordinali numerabili, trattano le potenze $\gamma^\alpha$, la forma normale in base $\omega$ del @thm:oar-cantor-normal-form e i numeri epsilon. Lì Cantor evidenzia $\varepsilon_0$ come il più piccolo dei numeri epsilon.

Gerhard Gentzen dimostrò nel 1936 che l'aritmetica dei numeri naturali è coerente [@gentzen1936]. La sua dimostrazione usa l'induzione transfinita fino a $\varepsilon_0$. Ciò diede agli ordinali minori di $\varepsilon_0$ un posto nella logica. L'articolo di Reuben Goodstein del 1944 nacque dal lavoro di Gentzen, e il suo titolo originale era «A note on Gentzen's theorem» [@rathjen2015]. Paul Bernays fu il revisore, e l'articolo apparve come «On the restricted ordinal theorem» [@goodstein1944]. Il teorema ristretto sugli ordinali afferma che ogni successione strettamente decrescente di ordinali minori di $\varepsilon_0$ è finita. Goodstein dimostrò che equivale a un enunciato sui numeri naturali, che oggi si legge come il @thm:oar-goodstein.

Laurie Kirby e Jeff Paris dimostrarono nel 1982 che l'aritmetica di Peano non può dimostrare il teorema di Goodstein [@kirby1982]. La loro dimostrazione usa modelli non standard dell'aritmetica, e lo stesso articolo introduce il gioco dell'idra, un secondo enunciato di questo genere. Rathjen dà la storia e una dimostrazione più recente [@rathjen2015]. Per la successione di 4, il primo termine uguale a $0$ è quello di indice $3 \cdot 2^{402653211} - 3$ [@oeisa056193].

## Dove porta questo capitolo

Il Capitolo 6 definisce la somma, il prodotto e la potenza dei cardinali. Sono diverse dalle operazioni di questo capitolo: come cardinali $1 + \aleph_0 = \aleph_0 + 1$, mentre come ordinali $1 + \omega \ne \omega + 1$. Il Capitolo 8 calcola la cofinalità degli ordinali minori di $\varepsilon_0$ a partire dalle loro forme normali, con il pacchetto `examples/F3/cnf`. Il Capitolo 10 assegna a ogni insieme un rango, un ordinale, e usa l'aritmetica di questo capitolo per collocare gli insiemi nei loro stadi.

F2 tratta l'aritmetica di Peano come una teoria del primo ordine, e i suoi modelli. Il teorema di Goodstein è un enunciato sui numeri naturali che è vero, per la dimostrazione di questo capitolo, e che l'aritmetica di Peano non può dimostrare.

## Altri libri

*Set Theory* di T. Jech [@jech2003, Capitolo 2] tratta l'aritmetica degli ordinali e la forma normale in poche pagine. *Set Theory* di K. Kunen [@kunen2011] e *Elements of Set Theory* di H. Enderton [@enderton1977] trattano anch'essi l'aritmetica degli ordinali.
