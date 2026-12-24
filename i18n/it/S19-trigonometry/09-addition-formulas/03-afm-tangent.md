---
title: La tangente di una somma e l'angolo tra due rette
source: content/S19-trigonometry/09-addition-formulas/03-afm-tangent.md
source_hash: "388df3a7"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 una costruzione ha dato $\tan 15^\circ = 2 - \sqrt3$. Possiamo ottenere questo numero con un calcolo? Ci serve una regola per la tangente di una differenza. Si ricava dalle formule del seno e del coseno, poiché $\tan x = \frac{\sin x}{\cos x}$.

## La formula

::: theorem thm:afm-tangent (La tangente di una somma e di una differenza)
Siano $a$ e $b$ angoli per cui $\tan a$, $\tan b$ e $\tan(a + b)$ esistono. Allora $1 - \tan a \tan b \ne 0$ e
$$ \tan(a + b) = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$ {#eq:afm-tan-sum}
Se $\tan a$, $\tan b$ e $\tan(a - b)$ esistono, allora $1 + \tan a \tan b \ne 0$ e
$$ \tan(a - b) = \frac{\tan a - \tan b}{1 + \tan a \tan b} . $$ {#eq:afm-tan-difference}
:::

::: proof
Le tangenti esistono, quindi $\cos a \ne 0$, $\cos b \ne 0$ e $\cos(a + b) \ne 0$. Per il @thm:afm-addition,
$$ \tan(a + b) = \frac{\sin a \cos b + \cos a \sin b}{\cos a \cos b - \sin a \sin b} . $$
Dividiamo il numeratore e il denominatore per $\cos a \cos b$, che non è 0:
$$ \tan(a + b) = \frac{\frac{\sin a}{\cos a} + \frac{\sin b}{\cos b}}{1 - \frac{\sin a}{\cos a} \cdot \frac{\sin b}{\cos b}} = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$
Il nuovo denominatore è $\frac{\cos(a + b)}{\cos a \cos b}$, che non è 0. La seconda formula è la prima con $-b$ al posto di $b$, poiché $\tan(-b) = \frac{\sin(-b)}{\cos(-b)} = -\tan b$.
:::

::: example ex:afm-tan-15 (Di nuovo la tangente di $15^\circ$)
Con $\tan 45^\circ = 1$ e $\tan 30^\circ = \frac{1}{\sqrt3}$, l'@eq:afm-tan-difference dà
$$ \tan 15^\circ = \frac{1 - \frac{1}{\sqrt3}}{1 + \frac{1}{\sqrt3}} = \frac{\sqrt3 - 1}{\sqrt3 + 1} = \frac{(\sqrt3 - 1)^2}{3 - 1} = \frac{4 - 2\sqrt3}{2} = 2 - \sqrt3 . $$
Questo è il valore del Capitolo 2.
:::

Quando $\tan a \tan b = 1$, il denominatore della formula è 0. Allora $\cos(a + b) = 0$, quindi $\tan(a + b)$ non esiste. Per esempio, $\tan 30^\circ \tan 60^\circ = \frac{1}{\sqrt3} \cdot \sqrt3 = 1$, e $30^\circ + 60^\circ = 90^\circ$.

## L'angolo tra due rette

Dal Capitolo 5, una retta che forma l'angolo $\theta$ con il semiasse positivo delle $x$ ha pendenza $m = \tan\theta$. Prendiamo $\theta$ compreso tra $-90^\circ$ e $90^\circ$; una retta verticale non ha pendenza. Due rette non parallele si intersecano e formano due coppie di angoli. Due angoli adiacenti hanno somma $180^\circ$, quindi uno dei due è al massimo $90^\circ$. Lo chiamiamo l'**angolo tra le due rette**. La @fig:afm-lines mostra un esempio.

::: figure fig:afm-lines {fig=s19-afm-lines width=0.75}
La retta $y = 3x$ forma l'angolo $\theta_1$ con l'asse $x$, e la retta $y = \frac12 x$ forma l'angolo $\theta_2$. L'angolo tra le rette è $\theta_1 - \theta_2 = 45^\circ$.
:::

::: proposition prop:afm-angle-lines (L'angolo tra due rette)
Siano date due rette con pendenze $m_1$ e $m_2$, con $m_1 m_2 \ne -1$ e $m_1 \ne m_2$. Allora l'angolo $\varphi$ tra le rette soddisfa
$$ \tan\varphi = \left| \frac{m_1 - m_2}{1 + m_1 m_2} \right| . $$ {#eq:afm-angle-lines}
:::

::: proof
Le rette formino con l'asse $x$ gli angoli $\theta_1$ e $\theta_2$, quindi $m_1 = \tan\theta_1$ e $m_2 = \tan\theta_2$. Una traslazione non cambia gli angoli, quindi possiamo portare entrambe le rette per l'origine, come nella @fig:afm-lines. L'angolo dalla seconda alla prima retta è $\theta_1 - \theta_2$, e per l'@eq:afm-tan-difference
$$ \tan(\theta_1 - \theta_2) = \frac{m_1 - m_2}{1 + m_1 m_2} . $$
L'angolo $\theta_1 - \theta_2$ è compreso tra $-180^\circ$ e $180^\circ$. Gli angoli tra le rette sono $|\theta_1 - \theta_2|$ e $180^\circ - |\theta_1 - \theta_2|$. Le loro tangenti sono $\pm\tan(\theta_1 - \theta_2)$, poiché $\tan(-x) = -\tan x$ e $\tan(180^\circ - x) = -\tan x$. L'angolo $\varphi$ che è al massimo $90^\circ$ ha tangente almeno 0. Quindi $\tan\varphi$ è il valore assoluto.
:::

::: example ex:afm-two-lines (Due rette a $45^\circ$)
Le rette $y = 3x$ e $y = \frac12 x$ della @fig:afm-lines hanno $\tan\varphi = \left| \frac{3 - \frac12}{1 + \frac32} \right| = 1$. Quindi l'angolo tra le due rette è $45^\circ$.
:::

Che cosa succede quando $m_1 m_2 = -1$? Allora il denominatore della formula è 0 e $\tan\varphi$ non esiste. Quindi $\varphi = 90^\circ$: le rette sono perpendicolari. Questa è la regola di S14 (@thm:ppl-perp), ora con una nuova dimostrazione.

::: pitfall pit:afm-tan-sum (La tangente di una somma)
La regola $\tan(a + b) = \tan a + \tan b$ è falsa. Per $a = b = 30^\circ$ il membro di sinistra è $\tan 60^\circ = \sqrt3 \approx 1.73$, mentre il membro di destra è $\frac{2}{\sqrt3} \approx 1.15$. Il denominatore $1 - \tan a \tan b$ è la parte che si dimentica.
:::

::: check chk:afm-tangent
1. Trova il valore esatto di $\tan 75^\circ$ da $75^\circ = 45^\circ + 30^\circ$.
2. Sia $\tan a = 2$ e $\tan b = 3$. Trova $\tan(a + b)$. Se $a$ e $b$ sono acuti, quanto vale $a + b$?
3. Trova l'angolo tra le rette $y = 2x + 1$ e $y = -3x + 4$.
:::
