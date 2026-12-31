---
title: "L'anello $\\mathbb{Z}/n\\mathbb{Z}$ e il gruppo dei suoi elementi invertibili"
source: content/T1-elementary-number-theory/01-integers-mod-n/index.md
source_hash: "fd68b018"
translator: agent
reviewed_by: ""
---

Scrivi in una tabella i prodotti dei numeri $0, 1, \dots, 11$ modulo 12, come nella @fig:zn-opening. Quattro righe, quelle di 1, 5, 7 e 11, contengono ogni resto una volta, quindi ognuno di questi numeri ha un inverso modulo 12. Le altre righe ripetono valori e raggiungono 0 in posizioni diverse dalla prima colonna: $3 \cdot 4 = 12 \equiv 0$, benché nessuno dei due fattori sia 0. I resti modulo 12 si dividono quindi in due categorie. Alcuni si possono semplificare in tutti e due i membri di una congruenza, altri no.

::: figure fig:zn-opening {fig=t1-zn-opening width=0.85}
I prodotti modulo 12. La cella nella riga $a$ e nella colonna $b$ contiene $ab \bmod 12$. Le righe degli elementi invertibili 1, 5, 7 e 11 (blu) contengono ogni resto una volta. Nelle altre righe non nulle, una cella arancione contiene un prodotto 0 di due fattori non nulli.
:::

F1 ha trattato le congruenze, gli inversi modulo $n$, i teoremi di Fermat ed Eulero e il teorema cinese dei resti. Questo capitolo riunisce questi fatti in un unico oggetto, l'insieme $\mathbb{Z}/n\mathbb{Z}$ delle classi di resto con la loro somma e il loro prodotto, e pone le domande successive. Quali congruenze lineari possiamo risolvere, e quante soluzioni hanno? Quante radici può avere un polinomio modulo $n$? Come si ottengono le radici modulo $p^2$, $p^3$ e così via dalle radici modulo un primo $p$? E con quanta rapidità un computer può fare tutto questo, quando $n$ ha centinaia di cifre?

Le risposte sono gli strumenti di tutto il libro. Il teorema cinese dei resti, letto come applicazione, scompone ogni problema modulo $n$ in problemi modulo potenze di primi. Il teorema di Lagrange limita il numero di radici modulo un primo e porta al teorema di Wilson. Il sollevamento di Hensel sale da un primo alle sue potenze. Il pacchetto Go del capitolo, `modarith`, esegue i calcoli, e i Capitoli 2, 3, 4, 11 e 12 lo usano.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare in $\mathbb{Z}/n\mathbb{Z}$ e distinguere gli elementi invertibili dai divisori dello zero con un massimo comune divisore;
- stabilire se una congruenza lineare $ax \equiv b \pmod{n}$ ha soluzioni e trovarle tutte;
- risolvere un sistema di congruenze, anche quando i moduli non sono coprimi;
- usare il teorema cinese dei resti per contare le soluzioni di una congruenza modulo $n$ a partire dai conteggi modulo potenze di primi;
- limitare il numero di radici di un polinomio modulo un primo e dimostrare il teorema di Wilson e il suo viceversa;
- sollevare una radice modulo $p$ a una radice modulo $p^k$;
- calcolare potenze, inversi e soluzioni di sistemi con poche operazioni e contarle.

## Prerequisiti

Dal Capitolo 8 di F1 ti servono [[divides|divisibilità]] e il [[remainder|resto]], il [[greatest-common-divisor|massimo comune divisore]], l'[[bezout-identity|identità di Bézout]] e l'[[extended-euclidean-algorithm|algoritmo di Euclide esteso]]. Dal Capitolo 9 ti servono i [[prime|primi]] e il [[euclid-lemma|lemma di Euclide]], le [[congruence|congruenze]] e le [[residue-class|classi di resto]], e gli [[modular-inverse|inversi modulo n]]. Ti servono anche il [[fermat-little-theorem|piccolo teorema di Fermat]], la [[euler-phi|funzione φ di Eulero]], il [[euler-theorem|teorema di Eulero]] e il [[chinese-remainder-theorem|teorema cinese dei resti]] di quel capitolo. La @sec:zn-residues usa gli [[quotient-set|insiemi quoziente]] (F1, Capitolo 6). La @sec:zn-lagrange e la @sec:zn-hensel usano polinomi a coefficienti interi e la loro divisione per $x - a$, come si insegna a scuola.
