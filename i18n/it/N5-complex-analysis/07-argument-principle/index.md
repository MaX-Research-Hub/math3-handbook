---
title: Il principio dell'argomento e il teorema di Rouché
source: content/N5-complex-analysis/07-argument-principle/index.md
source_hash: "1d63b249"
translator: agent
reviewed_by: ""
---

Sia $p(z) = z^3 - z + 1/2$ e fai percorrere a $z$ una volta la circonferenza $|z| = 3/2$. Il valore $p(z)$ gira tre volte attorno all'origine, come mostra la @fig:argp-opening. I tre giri non sono un caso: $p$ ha tre zeri dentro la circonferenza. Il principio dell'argomento di questo capitolo afferma che il numero di giri della curva immagine attorno a $0$ è sempre il numero degli zeri dentro la curva meno il numero dei poli.

::: figure fig:argp-opening {fig=n5-argp-opening width=1}
(a) La circonferenza $|z| = 3/2$ e i tre zeri di $p(z) = z^3 - z + 1/2$ al suo interno. (b) L'immagine della circonferenza tramite $p$, che gira tre volte attorno a $0$ e resta all'esterno del disco di raggio $1.375$ centrato in $0$.
:::

Con il teorema dei residui la dimostrazione è breve, e le conseguenze sono molte. Il teorema di Rouché conta gli zeri di una funzione confrontandola con una più semplice. La forma locale mostra che una funzione olomorfa vicino a uno zero di ordine $m$ è una $m$-esima potenza in una nuova coordinata, e da ciò segue il teorema dell'applicazione aperta. Il teorema di Hurwitz controlla gli zeri dei limiti, uno strumento per il teorema di rappresentazione conforme di Riemann del Capitolo 10. Il capitolo si conclude con metodi che contano e calcolano gli zeri a partire dai valori su una curva, e con la stabilità dei polinomi.

## Obiettivi

Dopo questo capitolo potrai:

- contare gli zeri meno i poli di una funzione dentro una curva mediante l'integrale di $f'/f$ o mediante la variazione dell'argomento;
- contare gli zeri di un polinomio o di un'altra funzione olomorfa in un disco o in una corona circolare con il teorema di Rouché;
- dimostrare la forma locale di una funzione olomorfa, il teorema dell'applicazione aperta e che è olomorfa l'inversa di una funzione iniettiva;
- usare il teorema di Hurwitz sugli zeri dei limiti e sui limiti di funzioni iniettive;
- calcolare gli zeri di una funzione olomorfa in un disco mediante le somme di potenze e le identità di Newton, e contare gli zeri in un poligono mediante la variazione dell'argomento;
- decidere la stabilità di un polinomio reale dalla variazione dell'argomento lungo l'asse immaginario o dal criterio di Routh e Hurwitz.

## Prerequisiti

Dal Capitolo 6 servono i residui e il teorema dei residui (@def:res-residue, @thm:res-residue-theorem). Dal Capitolo 5 servono i poli, il loro ordine e le funzioni meromorfe (@def:laur-pole, @thm:laur-pole-order, @def:laur-meromorphic). Dal Capitolo 4 servono l'ordine di uno zero, l'isolamento degli zeri, il teorema d'identità e il teorema di Weierstrass sui limiti localmente uniformi (@prop:cif-factor, @prop:cif-zeros-isolated, @thm:cif-identity, @thm:cif-weierstrass). Dal Capitolo 3 servono l'indice di una curva e il logaritmo di una funzione senza zeri (@def:cint-index, @thm:cint-index-integer, @cor:cint-log-simply-connected). Da N3 servono la compattezza e il teorema della funzione inversa (@thm:cpt-heine-borel, @thm:bder-inverse-function).
