---
title: Ridursi alle equazioni fondamentali
source: content/S19-trigonometry/12-trig-equations/03-teq-reduce.md
source_hash: "127ec75f"
translator: agent
reviewed_by: ""
---

Molte equazioni goniometriche diventano equazioni fondamentali dopo qualche passaggio algebrico. L'obiettivo è sempre lo stesso: arrivare a una o più equazioni della forma $\sin u = a$, $\cos u = a$ o $\tan u = a$. In questa sezione usiamo tre strumenti: una sostituzione, un'identità e una scomposizione in fattori.

## Equazioni di secondo grado

::: example ex:teq-quadratic (Un'equazione di secondo grado nel seno)
Risolvi $2\sin^2 x - \sin x - 1 = 0$.

Poni $s = \sin x$. Allora $2s^2 - s - 1 = 0$, quindi $(2s + 1)(s - 1) = 0$, e $s = 1$ oppure $s = -\frac12$. Risolviamo ora due equazioni fondamentali. Da $\sin x = 1$ si ottiene $x = \frac{\pi}{2} + 2k\pi$. Da $\sin x = -\frac12$ si ottiene $x = -\frac{\pi}{6} + 2k\pi$ oppure $x = \frac{7\pi}{6} + 2k\pi$. In $[0, 2\pi)$ le soluzioni sono $\frac{\pi}{2}$, $\frac{7\pi}{6}$ e $\frac{11\pi}{6}$.
:::

Una radice $s$ dell'equazione di secondo grado dà soluzioni $x$ solo se $-1 \le s \le 1$. Per esempio, $\sin^2 x + \sin x - 2 = 0$ dà $(s + 2)(s - 1) = 0$. La radice $s = -2$ non dà nulla, e le soluzioni sono $x = \frac{\pi}{2} + 2k\pi$.

Se un'equazione contiene due funzioni, un'identità può eliminarne una. Il Capitolo 8 ha risolto un'equazione di questo tipo nell'@ex:idn-equation. La regola $\cos^2 x = 1 - \sin^2 x$ e le tre forme di $\cos 2x$ nell'@eq:dha-double sono gli strumenti abituali.

::: example ex:teq-cos2x (L'equazione $\cos 2x = \sin x$)
Scrivi $\cos 2x = 1 - 2\sin^2 x$. Con $s = \sin x$ l'equazione diventa $1 - 2s^2 = s$, cioè $2s^2 + s - 1 = 0$. Quindi $(2s - 1)(s + 1) = 0$, e $s = \frac12$ oppure $s = -1$. La soluzione generale è
$$ x = \frac{\pi}{6} + 2k\pi , \qquad x = \frac{5\pi}{6} + 2k\pi \qquad \text{oppure} \qquad x = -\frac{\pi}{2} + 2k\pi . $$
:::

## Scomporre in fattori, e il pericolo di dividere

::: example ex:teq-factor (L'equazione $\sin 2x = \sin x$)
Per la formula di duplicazione, $2\sin x\cos x = \sin x$. Porta tutti i termini da una stessa parte e raccogli il fattore comune:
$$ \sin x\,(2\cos x - 1) = 0 . $$
Un prodotto è 0 esattamente quando uno dei suoi fattori è 0. Quindi $\sin x = 0$ oppure $\cos x = \frac12$. La soluzione generale è $x = k\pi$ oppure $x = \pm\frac{\pi}{3} + 2k\pi$. In $[0, 2\pi)$ ci sono quattro soluzioni: $0$, $\frac{\pi}{3}$, $\pi$ e $\frac{5\pi}{3}$.
:::

::: pitfall pit:teq-divide (La divisione può far perdere soluzioni)
Nell'@ex:teq-factor è tentante dividere $2\sin x\cos x = \sin x$ per $\sin x$. Questo dà $\cos x = \frac12$, e le soluzioni $x = k\pi$, dove $\sin x = 0$, si perdono. Dividi per un'espressione solo quando sai che non è 0, oppure tratta a parte il caso in cui è 0.
:::

A volte la divisione è ammessa dopo una verifica.

::: example ex:teq-homogeneous (Divisione per $\cos^2 x$)
Risolvi $\sin^2 x - 3\sin x\cos x + 2\cos^2 x = 0$.

Se $\cos x = 0$, allora $\sin^2 x = 1$, e il membro di sinistra è 1, non 0. Quindi nessuna soluzione ha $\cos x = 0$, e possiamo dividere per $\cos^2 x$. Questo dà $\tan^2 x - 3\tan x + 2 = 0$, quindi $(\tan x - 1)(\tan x - 2) = 0$. La soluzione generale è $x = \frac{\pi}{4} + k\pi$ oppure $x = \arctan 2 + k\pi$.
:::

## Elevare al quadrato può aggiungere soluzioni

Elevare al quadrato entrambi i membri di un'equazione è lecito, ma la nuova equazione può avere più soluzioni della precedente. Ogni soluzione deve poi essere verificata nell'equazione originale.

::: example ex:teq-square (Elevare al quadrato e verificare)
Risolvi $\sin x + \cos x = 1$.

Eleva al quadrato entrambi i membri: $\sin^2 x + 2\sin x\cos x + \cos^2 x = 1$, quindi $1 + \sin 2x = 1$ e $\sin 2x = 0$. Questo dà $2x = k\pi$, cioè $x = \frac{k\pi}{2}$. In $[0, 2\pi)$ questi valori sono $0$, $\frac{\pi}{2}$, $\pi$ e $\frac{3\pi}{2}$. Verifichiamoli nell'equazione originale. Per $0$ e $\frac{\pi}{2}$ il membro di sinistra è 1, ma per $\pi$ e $\frac{3\pi}{2}$ è $-1$. Quindi le soluzioni sono $x = 2k\pi$ e $x = \frac{\pi}{2} + 2k\pi$.
:::

::: pitfall pit:teq-square (Un'equazione elevata al quadrato ha più soluzioni)
Le equazioni $u = 1$ e $u = -1$ hanno lo stesso quadrato. Dopo aver elevato al quadrato, verifica ogni soluzione nell'equazione di partenza.
:::

::: check chk:teq-reduce
1. Risolvi $2\cos^2 x + \cos x - 1 = 0$.
2. Risolvi $\sin 2x = \cos x$. Non dividere per $\cos x$.
3. Risolvi $2\sin^2 x = 3\cos x$. Usa $\sin^2 x = 1 - \cos^2 x$.
:::
