---
title: Funzioni goniometriche inverse
source: content/S19-trigonometry/11-inverse-trig/index.md
source_hash: "394cdf8d"
translator: agent
reviewed_by: ""
---

Una scala di lunghezza 5 m è appoggiata a un muro e la sua cima si trova a 4 m sopra il suolo. Che angolo forma con il suolo? Il seno dell'angolo è $\frac45 = 0.8$, quindi dobbiamo trovare l'angolo il cui seno è $0.8$. Una calcolatrice ha un tasto apposito, spesso indicato con $\sin^{-1}$. Dà $53.13^\circ$.

Ma anche $\sin 126.87^\circ$ vale $0.8$, e così il seno di ogni angolo $53.13^\circ + 360^\circ k$ e $126.87^\circ + 360^\circ k$. La @fig:atr-opening mostra lo stesso fenomeno per il valore $\frac12$. La retta $y = \frac12$ interseca l'onda sinusoidale infinite volte. Quindi la domanda «quale angolo ha seno $0.8$?» ha infinite risposte, e la calcolatrice ne sceglie una.

::: figure fig:atr-opening {fig=s19-atr-opening width=1}
Il grafico di $y = \sin x$ e la retta $y = \frac12$. La retta interseca l'onda in infiniti punti. Solo uno di questi punti appartiene alla parte colorata, sull'intervallo da $-\frac{\pi}{2}$ a $\frac{\pi}{2}$: il punto con $x = \frac{\pi}{6}$.
:::

In questo capitolo vediamo quale risposta sceglie la calcolatrice e perché. Come in S17, rendiamo una funzione iniettiva riducendone il dominio e poi la invertiamo. Questo ci dà tre nuove funzioni: l'arcoseno, l'arcocoseno e l'arcotangente. Da un valore del seno, del coseno o della tangente riportano a un angolo.

::: note {for=teachers}
La Sezione 1 definisce l'arcoseno con la restrizione di S17 e introduce il valore principale. La Sezione 2 fa lo stesso per il coseno e la tangente. La Sezione 3 dimostra che $\arcsin x + \arccos x = \frac{\pi}{2}$ e trova composizioni come $\cos(\arcsin x)$ con un triangolo rettangolo. La Sezione 4 aggiunge le arcotangenti con la formula del Capitolo 9 e termina con la formula di Machin per $\pi$. Il libro scrive $\arcsin x$ e menziona $\sin^{-1}$ solo come etichetta dei tasti della calcolatrice; vedi la nota su questo errore nelle pagine iniziali. La regola $\arcsin(\sin x) = x$ non vale fuori da $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, e gli studenti dovrebbero verificarla con $x = \frac{5\pi}{6}$.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. definire $\arcsin$, $\arccos$ e $\arctan$, e determinare i loro domini, immagini e grafici;
2. trovare valori esatti come $\arcsin\left(-\frac12\right)$ e $\arccos\left(-\frac{\sqrt3}{2}\right)$, e usare la calcolatrice per gli altri;
3. usare con attenzione le regole di cancellazione, e trovare valori come $\cos\left(\arcsin\frac35\right)$ con un triangolo rettangolo;
4. sommare due arcotangenti con la formula di $\tan(a + b)$, e dimostrare che $\arctan\frac12 + \arctan\frac13 = \frac{\pi}{4}$.

## Che cosa ti serve

Da S17 servono le funzioni inverse (@def:finv-inverse), le regole di cancellazione (@prop:finv-cancel), la restrizione di una funzione a un dominio più piccolo (@def:finv-restriction) e la simmetria rispetto alla retta $y = x$ (@thm:finv-mirror). Dal Capitolo 2 servono i valori esatti per $30^\circ$, $45^\circ$ e $60^\circ$. Dai Capitoli 5 e 6 servono il punto $(\cos\theta, \sin\theta)$ e i radianti. Dal Capitolo 7 servono i grafici del seno, del coseno e della tangente. Il seno cresce su $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ (@prop:wav-increasing) e assume tutti i valori da $-1$ a 1 (@prop:wav-range). Il coseno decresce su $[0, \pi]$ (@exr:wav-cos-decreasing). La tangente cresce su $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ e assume lì tutti i valori reali (@thm:wav-tangent). Dal Capitolo 8 serve la regola $\sin^2\theta + \cos^2\theta = 1$. Dal Capitolo 9 serve la formula per $\tan(a + b)$ (@thm:afm-tangent) e dal Capitolo 10 le formule di duplicazione (@thm:dha-double). Un esempio usa il teorema del coseno del Capitolo 4.
