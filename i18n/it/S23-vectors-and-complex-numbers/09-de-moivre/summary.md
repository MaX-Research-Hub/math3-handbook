---
title: Riepilogo
source: content/S23-vectors-and-complex-numbers/09-de-moivre/summary.md
source_hash: "2cc73ebd"
translator: agent
reviewed_by: ""
---

1. Formula di De Moivre: se $z = r(\cos\theta + i\sin\theta)$ con $r > 0$, allora $z^n = r^n(\cos n\theta + i\sin n\theta)$ per ogni intero $n$.
2. Per calcolare $z^n$, eleva $|z|$ alla potenza $n$ e moltiplica un argomento per $n$. Il risultato $n\theta$ è un argomento di $z^n$, spesso non quello principale.
3. La formula vale solo per $n$ intero. Angoli che danno lo stesso numero danno numeri diversi dopo una divisione per $2$.
4. Sviluppando $(\cos\theta + i\sin\theta)^n$ e confrontando le parti si ottengono $\cos n\theta$ e $\sin n\theta$, per esempio $\cos 3\theta = 4\cos^3\theta - 3\cos\theta$.
5. Se $|z| = 1$, allora $z^n + z^{-n} = 2\cos n\theta$ e $z^n - z^{-n} = 2i\sin n\theta$. Sviluppando $(z + z^{-1})^n$ si scrive $\cos^n\theta$ come combinazione di coseni di multipli di $\theta$.
6. La somma $\sum_{k = 0}^{n - 1} \cos k\theta$ è la parte reale di una serie geometrica, ed è uguale a $\frac{\sin(n\theta/2)}{\sin(\theta/2)} \cos\frac{(n - 1)\theta}{2}$ quando $\theta$ non è un multiplo di $2\pi$.
7. Per $\theta = 2\pi/n$ le somme di $\cos k\theta$ e $\sin k\theta$ valgono $0$: le frecce si chiudono formando un poligono regolare.
8. Per definizione $e^{i\theta} = \cos\theta + i\sin\theta$, e $z = re^{i\theta}$ è la forma esponenziale di $z$. Allora $e^{i\alpha}e^{i\beta} = e^{i(\alpha + \beta)}$ e $(e^{i\theta})^n = e^{in\theta}$.
9. $e^{i\alpha} = e^{i\beta}$ se e solo se $\alpha - \beta$ è un multiplo di $2\pi$.
10. $\cos\theta = \frac{1}{2}(e^{i\theta} + e^{-i\theta})$ e $\sin\theta = \frac{1}{2i}(e^{i\theta} - e^{-i\theta})$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $e^{i\theta}$ | il numero $\cos\theta + i\sin\theta$ sulla circonferenza goniometrica | @sec:exponential-form |
