---
title: Ordini e radici primitive
source: content/T1-elementary-number-theory/02-primitive-roots/index.md
source_hash: "f88f9190"
translator: agent
reviewed_by: ""
---

Calcola le potenze di 2 modulo 11: $1, 2, 4, 8, 5, 10, 9, 7, 3, 6$, e poi $2^{10} \equiv 1$ fa ricominciare l'elenco. Ognuno dei dieci elementi invertibili modulo 11 compare una volta. Disegna gli elementi invertibili su un quadrante e unisci ogni potenza alla successiva, come nella @fig:ord-opening. Il percorso visita ogni elemento invertibile e si chiude. Le potenze di 3 si comportano diversamente: $1, 3, 9, 5, 4$, e poi $3^5 \equiv 1$. Visitano solo la metà degli elementi invertibili.

::: figure fig:ord-opening {fig=t1-ord-opening width=0.45}
Le potenze di 2 modulo 11. Una freccia va da ogni potenza $2^k$ a $2^{k+1}$. Il percorso $1, 2, 4, 8, 5, 10, 9, 7, 3, 6$ passa per tutti i dieci elementi invertibili e ritorna a 1, quindi ogni elemento invertibile è una potenza di 2.
:::

Il teorema di Eulero dice che $a^{\varphi(n)} \equiv 1 \pmod n$ per ogni elemento invertibile $a$. In questo capitolo cerchiamo il più piccolo esponente che dà 1, l'ordine di $a$. Un elemento invertibile il cui ordine è il più grande possibile, $\varphi(n)$, è una radice primitiva, e 2 lo è modulo 11. Allora ogni elemento invertibile è una sua potenza, e l'esponente funziona come un logaritmo. I prodotti di elementi invertibili diventano somme di esponenti, e una congruenza $x^k \equiv a$ diventa una congruenza lineare.

Il teorema principale dice quali moduli hanno una radice primitiva: 2, 4, le potenze di primi dispari e i loro doppi. La dimostrazione per un primo usa il teorema di Lagrange sulle radici del Capitolo 1. Il capitolo poi passa alle applicazioni. Gli indici risolvono le congruenze di potenza, il metodo dei passi piccoli e passi grandi li calcola in fretta, e lo scambio di chiavi di Diffie-Hellman si fonda sulla convinzione che non si possano calcolare in fretta per primi grandi. La funzione di Carmichael dà il miglior esponente per i moduli senza radice primitiva. Il periodo dello sviluppo decimale di $1/p$ è l'ordine di 10 modulo $p$, il che porta alla congettura di Artin del 1927.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare l'ordine di un elemento invertibile, e usare il fatto che divide ogni esponente che dà 1;
- contare gli elementi invertibili di ogni ordine modulo un primo, e dimostrare che ogni primo ha una radice primitiva;
- verificare se un numero è una radice primitiva, e trovare la più piccola con un programma;
- decidere quali moduli hanno una radice primitiva, e descrivere gli elementi invertibili modulo $2^k$;
- usare gli indici per risolvere le congruenze $x^k \equiv a$ e $a^x \equiv b$, e decidere quali elementi invertibili sono potenze $k$-esime;
- calcolare un logaritmo discreto con circa $2\sqrt{p}$ moltiplicazioni, e spiegare lo scambio di chiavi di Diffie-Hellman;
- calcolare la funzione di Carmichael e il periodo dello sviluppo decimale di $1/n$.

## Prerequisiti

Dal Capitolo 1 ti servono gli [[unit-mod-n|elementi invertibili modulo n]], i [[reduced-residue-system|sistemi ridotti di residui]], il [[lagrange-root-bound|teorema di Lagrange sulle congruenze polinomiali]], il teorema cinese dei resti come applicazione (@thm:zn-crt-map), le congruenze lineari (@thm:zn-linear-congruence) e l'[[modular-exponentiation|elevamento al quadrato ripetuto]]. Da F1, Capitolo 9, ti servono la [[euler-phi|funzione φ di Eulero]] e il [[euler-theorem|teorema di Eulero]]. Ti serve anche il [[least-common-multiple|minimo comune multiplo]] (F1, Capitolo 8) e la formula del binomio.
