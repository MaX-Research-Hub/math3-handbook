---
title: Le proprietà dei logaritmi
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/index.md
source_hash: "7fb578f9"
translator: agent
reviewed_by: ""
---

Moltiplica 512 per 4096. Con carta e matita servono alcuni minuti. Ora guarda la tabella delle potenze di 2 nella @fig:logl-opening. Il numero 512 è $2^9$ e 4096 è $2^{12}$. Somma gli esponenti: $9 + 12 = 21$. Nella tabella, $2^{21} = 2\,097\,152$. Quindi $512 \cdot 4096 = 2\,097\,152$, e non abbiamo fatto nessuna moltiplicazione. Abbiamo sommato due numeri piccoli e letto due volte una tabella.

::: figure fig:logl-opening {fig=s18-logl-opening width=1}
Moltiplicare sommando. La riga superiore dà gli esponenti $n$, e la riga inferiore dà le potenze $2^n$. Per moltiplicare 512 per 4096, trova i loro esponenti 9 e 12, sommali e leggi la potenza sotto $9 + 12 = 21$.
:::

Il trucco riesce con le potenze di 2. Riesce anche con qualsiasi coppia di numeri, come $3.7 \cdot 52.9$? Sì, se conosciamo l'esponente di ogni numero positivo, e quell'esponente è il suo logaritmo. In questo capitolo dimostriamo le tre proprietà che trasformano i prodotti in somme, i quozienti in differenze e le potenze in prodotti. Sono le proprietà delle potenze lette al contrario. Cambiamo un logaritmo da una base a un'altra ed elenchiamo gli errori che gli studenti fanno spesso. Infine, vediamo come le tavole logaritmiche e il regolo calcolatore hanno fatto l'aritmetica della scienza per 350 anni.

::: note {for=teachers}
La @sec:logl-product dimostra la proprietà del prodotto da $b^x b^y = b^{x + y}$. La @sec:logl-quotient-power dimostra le proprietà del quoziente e della potenza nello stesso modo, e raccoglie le tre proprietà. La @sec:logl-change-base dimostra il cambiamento di base e mostra che tutti i grafici di logaritmi sono dilatazioni verticali di un unico grafico. La @sec:logl-pitfalls riguarda gli errori: $\log(a + b)$, $(\log a)^2$ e $\frac{\log a}{\log b}$. Chiedi agli studenti di verificare ogni affermazione con due numeri prima di fidarsi. La @sec:logl-tables è storia e può essere letta dagli studenti in autonomia, ma il regolo calcolatore merita una lezione: gli studenti possono costruirne uno con due strisce di carta quadrettata.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. enunciare e dimostrare le proprietà del prodotto, del quoziente e della potenza per i logaritmi;
2. sviluppare un logaritmo come $\log_2 \frac{8x^3}{\sqrt{y}}$ in una somma, e combinare una somma di logaritmi in un solo logaritmo;
3. cambiare un logaritmo da una base a un'altra, e calcolare $\log_b x$ con una calcolatrice per ogni base $b$;
4. trovare l'errore in una regola falsa come $\log(a + b) = \log a + \log b$, con un controesempio;
5. spiegare come una tavola logaritmica e un regolo calcolatore moltiplicano due numeri sommando.

## Che cosa ti serve

Dal Capitolo 3 servono le proprietà delle potenze con esponenti reali (@thm:rexp-laws). Dal Capitolo 7 serve il [[logarithm|logaritmo]]: per $b > 0$ con $b \ne 1$ e $x > 0$, il numero $\log_b x$ è l'esponente $y$ tale che $b^y = x$. Quindi
$$ b^{\log_b x} = x \quad \text{per } x > 0, \qquad \log_b b^y = y \quad \text{per ogni numero reale } y. $$
Servono anche il [[common-logarithm|logaritmo decimale]] $\log x = \log_{10} x$ e il [[natural-log|logaritmo naturale]] $\ln x = \log_e x$, e il fatto che logaritmi uguali hanno argomenti uguali: se $\log_b x = \log_b y$, allora $x = y$.
