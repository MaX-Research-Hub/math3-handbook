---
title: Il teorema dei residui e gli integrali reali
source: content/N5-complex-analysis/06-residues/index.md
source_hash: "2e4c721c"
translator: agent
reviewed_by: ""
---

Vicino a una singolarità isolata una funzione olomorfa ha una serie di Laurent, e l'integrale della funzione lungo una piccola circonferenza centrata nel punto conserva solo un coefficiente della serie, il coefficiente di $1/(z - a)$. Questo numero è il residuo. Il teorema dei residui afferma che l'integrale lungo una curva chiusa è $2\pi i$ volte la somma dei residui all'interno, ciascuno contato con l'indice della curva. Così un integrale diventa una somma di pochi numeri che si trovano per via algebrica.

Il teorema è uno strumento per gli integrali reali e le somme che i metodi di N1 non possono raggiungere. La @fig:res-opening mostra il primo esempio. L'integrale di $1/(1 + x^4)$ sulla retta reale si chiude con una grande semicirconferenza, che contiene due dei quattro poli. L'integrale sulla semicirconferenza tende a $0$, e i due residui danno $\pi/\sqrt2$.

::: figure fig:res-opening {fig=n5-res-opening width=0.55}
La curva chiusa $[-R, R]$ seguita dalla semicirconferenza superiore di $C(0, R)$, qui con $R = 2$, e i quattro poli $e^{i\pi(2k+1)/4}$ di $\frac{1}{1 + z^4}$. I poli $e^{i\pi/4}$ e $e^{3i\pi/4}$ sono interni, e i loro residui sono $-\frac14 e^{i\pi/4}$ e $-\frac14 e^{3i\pi/4}$. La somma, moltiplicata per $2\pi i$, è $\frac{\pi}{\sqrt2} \approx 2.2214$, l'integrale di $\frac{1}{1 + x^4}$ su $\mathbb{R}$.
:::

Il capitolo definisce dapprima i residui e dà le regole per calcolarli nei poli. Poi dimostra il teorema dei residui a partire dalla forma generale del teorema di Cauchy del Capitolo 3. Ognuna delle sezioni successive tratta un tipo di integrale reale con un tipo di curva chiusa. Per un periodo completo di una funzione trigonometrica si usa la circonferenza unitaria, per le funzioni razionali le semicirconferenze. Gli integrali di Fourier usano il lemma di Jordan e le curve con rientranza, e le potenze e i logaritmi usano la curva a buco di serratura. Poi una funzione con poli in tutti gli interi trasforma somme di serie in residui, e dà $\sum 1/n^2 = \pi^2/6$. L'ultima sezione calcola gli integrali di Fresnel con un settore e spiega quando questo metodo non funziona.

Il programma del capitolo calcola i residui con il metodo dei trapezi su una piccola circonferenza e verifica ogni valore con una quadratura diretta.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare i residui nei poli semplici, nei poli di ordine superiore e all'infinito;
- enunciare e dimostrare il teorema dei residui, e calcolare integrali lungo curve chiuse a partire dai residui;
- valutare integrali trigonometrici, integrali di funzioni razionali e integrali di Fourier sulla retta, con le stime che fanno tendere a $0$ gli integrali sugli archi;
- usare curve con rientranza e a buco di serratura per poli sulla retta, potenze e logaritmi;
- sommare serie come $\sum 1/(n^2 + b^2)$ e $\sum 1/n^2$ con $\pi \cot \pi z$, e verificare i valori con il calcolo numerico.

## Prerequisiti

Da N1 servono gli integrali impropri (@def:improper-integral, @prop:improper-comparison), l'integrale gaussiano (@thm:gaussian-integral) e la decomposizione in fratti semplici (@thm:partial-fractions). Dal Capitolo 3 servono l'[[contour-integral|integrale lungo una curva]], la [[length-estimate|stima con la lunghezza]] (@thm:cint-estimate), l'[[index-of-curve|indice di una curva chiusa]] (@def:cint-index) e la forma generale del [[cauchy-theorem|teorema di Cauchy]] (@thm:cint-general). Dal Capitolo 2 servono i rami del logaritmo e delle potenze (@def:cps-branch-log, @def:cps-power). Dal Capitolo 4 serve la formula integrale (@thm:cif-general-formula), e dal Capitolo 5 le serie di Laurent e i poli (@thm:laur-laurent, @def:laur-pole, @def:laur-principal-part).
