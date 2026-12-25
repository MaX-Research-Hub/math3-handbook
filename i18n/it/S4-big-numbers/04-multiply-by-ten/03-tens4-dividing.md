---
title: Dividere per 10, 100 e 1000
source: content/S4-big-numbers/04-multiply-by-ten/03-tens4-dividing.md
source_hash: "de88e1d9"
translator: agent
reviewed_by: ""
---

La divisione annulla la moltiplicazione (S3, Capitolo 6). Moltiplicare per 10 sposta le cifre a sinistra, quindi dividere per 10 le riporta a destra. In questa sezione dividi numeri che terminano con zeri.

## Di nuovo a destra

Quanto fa $360 \div 10$? Chiediti: quale numero, per 10, fa 360? Sai che $36 \times 10 = 360$. Quindi $360 \div 10 = 36$.

Sulla tabella del valore posizionale, le cifre si spostano di una posizione a destra e lo 0 delle unità sparisce. Guarda la @fig:tens4-divide (a).

::: figure fig:tens4-divide {fig=s4-tens4-divide width=0.95}
(a) $360 \div 10$: il 3 e il 6 si spostano di una posizione a destra, e lo 0 sparisce: 36. (b) $4500 \div 100$: il 4 e il 5 si spostano di due posizioni a destra, e i due zeri spariscono: 45.
:::

 Allo stesso modo, dividere per 100 sposta le cifre di due posizioni a destra, e dividere per 1000 le sposta di tre.

::: proposition prop:tens4-divide (Dividere per 10, 100 e 1000)
Prendi un numero naturale che termina con almeno uno 0. Quando lo dividi per 10, ogni cifra si sposta di una posizione a destra e l'ultimo 0 sparisce. Un numero che termina con almeno due zeri, diviso per 100, perde due zeri. Un numero che termina con almeno tre zeri, diviso per 1000, perde tre zeri.
:::

::: proof (Perché funziona)
Prendi 4500. Togli gli ultimi due zeri e ottieni 45. Moltiplicare per 100 rimette i due zeri: $45 \times 100 = 4500$ (@prop:tens4-hundred-thousand). Quindi 45 è il numero che per 100 fa 4500, ed è proprio il significato di $4500 \div 100$. Lo stesso ragionamento vale per 10, per 1000 e per qualsiasi numero con abbastanza zeri in fondo.
:::

## Confezioni da 100

La scuola ha ora 4500 matite. Le mette in confezioni da 100. Quante confezioni servono? È $4500 \div 100 = 45$ confezioni. Guarda la @fig:tens4-packs: 4 righe di 10 confezioni sono 4000 matite, e una riga di 5 confezioni è 500 matite.

::: figure fig:tens4-packs {fig=s4-tens4-packs width=0.7}
4500 matite in confezioni da 100: quattro righe di 10 confezioni e una riga di 5 confezioni. Sono 45 confezioni.
:::

::: example ex:tens4-divide (Dividere per 10, 100 e 1000)
Calcola (a) $6300 \div 10$, (b) $6300 \div 100$ e (c) $72\,000 \div 1000$.

*Risposta.* (a) Sparisce uno 0: 630. Verifica: $630 \times 10 = 6300$. (b) Spariscono due zeri: 63. Verifica: $63 \times 100 = 6300$. (c) Spariscono tre zeri: 72. Verifica: $72 \times 1000 = 72\,000$.
:::

::: pitfall pit:tens4-zero-middle (Spariscono solo gli zeri in fondo)
Kim scrive $4050 \div 10 = 45$. Ha tolto tutti e due gli zeri. Ma sparisce solo lo 0 delle unità. Lo 0 in mezzo tiene il posto delle centinaia, e si sposta anche lui: $4050 \div 10 = 405$. Verifica: $405 \times 10 = 4050$.
:::

In questo capitolo dividiamo solo numeri che terminano con abbastanza zeri. Per esempio, $4050 \div 100$ non dà un risultato esatto: 4050 è 40 centinaia e 50 in più. Il Capitolo 6 ti mostra come dividere qualsiasi numero.

::: check chk:tens4-dividing
1. Calcola $870 \div 10$, $5600 \div 100$ e $9000 \div 1000$.
2. Una scatola contiene 10 uova. Quante scatole si riempiono con 1200 uova?
3. Ben scrive $3080 \div 10 = 38$. Qual è la risposta giusta?
:::
