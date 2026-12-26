---
title: Separabilità e normalità
source: content/A5-galois-theory/04-separability-normality/index.md
source_hash: "68882f33"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha contato gli automorfismi di un campo di spezzamento, e il @thm:splf-aut-bound ha dato $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ quando le radici di $f$ sono distinte. Due cose possono far saltare l'uguaglianza. Il polinomio può avere una radice multipla, e allora ci sono meno radici da permutare. Oppure il campo può contenere alcune radici di un polinomio irriducibile e non altre, come $\mathbb{Q}(\sqrt[3]{2})$ che contiene una radice cubica di 2 ma non le altre due. Questo capitolo introduce le due condizioni che escludono questi casi: separabilità e normalità.

Le radici multiple sono l'oggetto delle prime tre sezioni. Su $\mathbb{R}$, una radice doppia è un punto in cui il grafico tocca l'asse, e lì anche la derivata è 0 (@fig:sepn-opening). Su un campo qualsiasi si copia la regola per derivare un polinomio e si lasciano perdere i limiti. Allora una radice è multipla esattamente quando è anche radice di $f'$, e il massimo comune divisore di $f$ e $f'$ individua le radici multiple senza bisogno di calcolare le radici.

::: figure fig:sepn-opening {fig=a5-sepn-opening width=0.95}
A sinistra: il grafico di $f = x^3 - 3x + 2 = (x - 1)^2(x + 2)$, disegnato a metà altezza. Attraversa l'asse in $-2$ e lo tocca nella radice doppia 1. A destra: il grafico di $f' = 3x^2 - 3$, a un terzo della sua altezza, che è 0 in $-1$ e in 1. La linea tratteggiata segna la radice comune 1 di $f$ e $f'$.
:::

In caratteristica 0 un polinomio irriducibile non ha mai radici multiple. In caratteristica $p$ può accadere: sul campo $\mathbb{F}_p(t)$ delle funzioni razionali, $x^p - t$ è irriducibile e ha una sola radice, di molteplicità $p$. I campi in cui ciò non può accadere si dicono perfetti, e i campi finiti sono tra questi.

Le ultime tre sezioni sono dedicate alle estensioni normali, quelle in cui un polinomio irriducibile che ha una radice le ha tutte. Sono esattamente i campi di spezzamento. Un conteggio delle immersioni mostra allora che $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ vale esattamente quando $L/K$ è normale e separabile. Sono le estensioni che il Capitolo 6 chiama di Galois. Il capitolo si conclude con il teorema dell'elemento primitivo: un'estensione finita separabile è generata da un solo elemento, come $\sqrt 2 + \sqrt 3$ per $\mathbb{Q}(\sqrt 2, \sqrt 3)$.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la derivata formale di un polinomio su un campo qualsiasi e individuare le sue radici multiple tramite $\gcd(f, f')$;
- stabilire se un polinomio irriducibile è separabile e dare un esempio inseparabile su $\mathbb{F}_p(t)$;
- dimostrare che i campi di caratteristica 0 e i campi finiti sono perfetti;
- stabilire se un'estensione è normale e determinare la chiusura normale di un'estensione finita;
- contare le immersioni di un'estensione finita in un campo grande e usare il conteggio per verificare separabilità e normalità;
- trovare un elemento primitivo di un'estensione finita separabile e spiegare perché $\mathbb{F}_p(s, t)/\mathbb{F}_p(s^p, t^p)$ non ne ha nessuno.

## Prerequisiti

Dal Capitolo 1 servono il [[element-minimal-polynomial|polinomio minimo di un elemento]], il grado di $K(\alpha)$ (@thm:fext-degree-minpoly) e la legge della torre con il suo corollario (@cor:fext-degree-divides). Dal Capitolo 2 servono i [[splitting-field|campi di spezzamento]], l'estensione degli isomorfismi (@thm:splf-extension, @thm:splf-uniqueness) e il limite sugli automorfismi (@thm:splf-aut-bound). Da A4 servono la [[characteristic|caratteristica]] di un campo, l'[[frobenius-map|applicazione di Frobenius]] (@prop:idom-frobenius-hom) e il campo delle frazioni $\mathbb{F}_p(t)$. Da S17 serve il [[polynomial-gcd|massimo comune divisore di due polinomi]] e l'algoritmo di Euclide (@thm:pdiv-euclid). La derivata dell'analisi è il modello di quella formale di questo capitolo.
