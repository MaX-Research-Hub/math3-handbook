---
title: Campi finiti
source: content/A5-galois-theory/05-finite-fields/index.md
source_hash: "f30d3095"
translator: agent
reviewed_by: ""
---

I campi finiti sono il posto più piccolo in cui tutta la teoria di Galois si vede in una volta sola. Ogni campo finito ha $p^n$ elementi per un primo $p$. Per ogni numero di questo tipo esiste un solo campo, a meno di isomorfismi, che si scrive $\mathbb{F}_{p^n}$. I suoi sottocampi sono facili da elencare, i suoi automorfismi formano un gruppo ciclico e ogni sua estensione finita è semplice. Questo capitolo dimostra questi fatti a mano, e il Capitolo 6 li rilegge come primo caso completo del teorema fondamentale.

Un primo esempio con una tabella completa è $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$. I suoi sette elementi non nulli sono le potenze $1, \alpha, \alpha^2, \dots, \alpha^6$ della classe $\alpha$ di $x$. Quindi la moltiplicazione in $\mathbb{F}_8$ è l'addizione degli esponenti modulo 7, e la tabella moltiplicativa è uno schema traslato (@fig:ffld-opening).

::: figure fig:ffld-opening {fig=a5-ffld-opening width=0.95}
La tabella moltiplicativa di $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$. Le righe e le colonne sono $0, 1, \alpha, \dots, \alpha^6$, e ogni casella mostra il prodotto come potenza di $\alpha$. Poiché $\alpha^i\alpha^j = \alpha^{i + j \bmod 7}$, le caselle uguali si trovano sulle antidiagonali, e i colori le seguono.
:::

I fatti derivano da un solo polinomio. In un campo con $q$ elementi ogni elemento soddisfa $a^q = a$, quindi il campo è l'insieme delle radici di $x^q - x$. Questa singola osservazione dà esistenza, unicità, i sottocampi e la scomposizione di $x^q - x$ in polinomi irriducibili. L'applicazione di Frobenius $a \mapsto a^p$ di A4 genera tutto il gruppo degli automorfismi.

L'ultima sezione è dedicata al calcolo. Un registro a scorrimento con retroazione lineare è la moltiplicazione per $x$ in $\mathbb{F}_2[x]/(f)$, e il suo periodo è l'ordine di $x$. Il campo $\mathbb{F}_{256}$ è l'aritmetica dentro il cifrario AES.

## Obiettivi

Dopo questo capitolo saprai:

- costruire $\mathbb{F}_4$, $\mathbb{F}_8$, $\mathbb{F}_9$ e $\mathbb{F}_{16}$ a partire da polinomi irriducibili, e calcolare in essi;
- dimostrare che esiste un campo con $p^n$ elementi ed è unico a meno di isomorfismi;
- trovare un generatore di $\mathbb{F}_q^\times$ e usarlo per calcolare logaritmi discreti;
- elencare i sottocampi di $\mathbb{F}_{p^n}$ e disegnare il loro reticolo;
- descrivere gli automorfismi di $\mathbb{F}_{p^n}$ e i coniugati di un elemento;
- scomporre $x^{p^n} - x$ in polinomi irriducibili, e stabilire se un polinomio è irriducibile con il criterio di Rabin;
- trovare il periodo di un registro a scorrimento con retroazione lineare, e calcolare nel campo dell'AES.

## Prerequisiti

Dal Capitolo 1 servono il [[element-minimal-polynomial|polinomio minimo di un elemento]] e la legge della torre con il suo corollario (@cor:fext-degree-divides). Dal Capitolo 2 servono i [[splitting-field|campi di spezzamento]] e la loro unicità (@thm:splf-uniqueness), e il limite sugli automorfismi (@thm:splf-aut-bound). Dal Capitolo 4 servono la [[formal-derivative|derivata formale]] e il fatto che i campi finiti sono perfetti (@thm:sepn-perfect-fields). Da A4 servono l'[[frobenius-map|applicazione di Frobenius]] (@prop:idom-frobenius-hom), l'[[quotient-ring|anello quoziente]] $F[x]/(f)$ e il conteggio dei polinomi irriducibili (@thm:irrt-count). Da A3 servono l'[[order-of-element|ordine di un elemento]], il teorema di Lagrange e il fatto che un sottogruppo finito di $F^\times$ è un [[cyclic-group|gruppo ciclico]] (@prop:fab-field-cyclic).
