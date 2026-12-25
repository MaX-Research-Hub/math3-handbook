---
title: Spazi vettoriali e sottospazi
source: content/A1-linear-algebra/04-spaces/index.md
source_hash: "511e2506"
translator: agent
reviewed_by: ""
---

Le frecce nel piano si sommano testa alla coda. Due funzioni si sommano punto per punto: il valore di $f + g$ in $x$ è $f(x) + g(x)$. Due successioni infinite si sommano termine per termine. Si tratta di tre tipi diversi di oggetti, ma la @fig:spaces-opening mostra che l'addizione ha lo stesso aspetto in ciascuna figura, e lo stesso vale per il prodotto per un numero. Nel Capitolo 1 abbiamo dimostrato otto regole per i vettori di $\mathbb{R}^n$. Le funzioni e le successioni soddisfano le stesse otto regole, con le stesse dimostrazioni.

::: figure fig:spaces-opening {fig=a1-spaces-opening width=0.95}
Tre tipi di vettori. (a) Due frecce $\mathbf{u}$ e $\mathbf{v}$ e la loro somma. (b) Le funzioni $f(x) = x$ e $g(x) = 1 - x^2$ e la loro somma $f + g$, sommate in ogni punto $x$. (c) Le successioni $a_k = k/2$ e $b_k = (-1)^k$ per $k = 0, \dots, 5$ e la loro somma, termine per termine.
:::

In questo capitolo prendiamo le otto regole come definizione. Uno spazio vettoriale è qualunque insieme dotato di un'addizione e di un prodotto per numeri che le soddisfino. Tutto ciò che dimostriamo a partire dalle regole vale allora immediatamente per le frecce, per le liste di numeri, per le matrici, per i polinomi, per le funzioni e per le successioni. Un sottospazio è una parte di uno spazio vettoriale che è essa stessa uno spazio vettoriale. I due sottospazi di una matrice, lo spazio delle colonne e lo spazio nullo, danno un nome alle domande del Capitolo 2. Il sistema $A\mathbf{x} = \mathbf{b}$ ammette una soluzione quando $\mathbf{b}$ appartiene allo spazio delle colonne, e lo spazio nullo descrive quante soluzioni ci sono. L'ultima sezione permette ai numeri di provenire da altri sistemi numerici e costruisce un codice che corregge gli errori con i due numeri 0 e 1.

## Obiettivi

Dopo questo capitolo saprai:

- esporre le otto regole di uno spazio vettoriale e dimostrare a partire da esse che $0\mathbf{v} = \mathbf{0}$ e $(-1)\mathbf{v} = -\mathbf{v}$;
- fare esempi di spazi vettoriali di liste, matrici, polinomi, funzioni e successioni;
- stabilire se un sottoinsieme è un sottospazio mediante il criterio per i sottospazi, oppure mostrare con un esempio che non lo è;
- descrivere il sottospazio generato da una lista di vettori come il più piccolo sottospazio che li contiene;
- trovare lo spazio nullo e lo spazio delle colonne di una matrice, e verificare se un vettore appartiene allo spazio delle colonne;
- trovare la somma e l'intersezione di due sottospazi, e stabilire se una somma è diretta;
- calcolare nel campo con due elementi, e codificare, verificare e correggere parole con il codice di Hamming.

## Prerequisiti

Ti servono i [[vector|vettori]], le [[linear-combination|combinazioni lineari]] e i [[span|sottospazi generati]] del Capitolo 1 e le sue otto regole dell'aritmetica vettoriale (@prop:vector-arithmetic). Dal Capitolo 2 ti servono i [[homogeneous-system|sistemi omogenei]], la [[reduced-echelon-form|forma a scala ridotta]] e le [[special-solution|soluzioni speciali]], e dal Capitolo 3 le [[matrix|matrici]] e le loro [[transpose|trasposte]]. Dal volume compagno sulle dimostrazioni, questo capitolo usa gli [[set>|insiemi]], le [[function>|funzioni]] e le dimostrazioni di unicità di un oggetto.
