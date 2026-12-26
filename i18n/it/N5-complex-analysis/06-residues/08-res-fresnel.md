---
title: Gli integrali di Fresnel
source: content/N5-complex-analysis/06-residues/08-res-fresnel.md
source_hash: "5bdfb706"
translator: agent
reviewed_by: ""
---

Gli integrali di Fresnel $\int_0^\infty \cos(x^2) \, dx$ e $\int_0^\infty \sin(x^2) \, dx$ provengono dall'ottica della diffrazione. Le funzioni integrande non tendono a $0$ per $x \to \infty$, ma oscillano sempre più rapidamente, e gli integrali convergono. Un settore di angolo $\frac{\pi}{4}$ li trasforma nell'integrale gaussiano. L'@exr:cint-fresnel abbozzava questo calcolo, e qui lo diamo per intero.

## Il settore

Sia $R > 0$. La curva a settore percorre $[0, R]$, poi l'arco $A_R(\theta) = R e^{i\theta}$ per $0 \le \theta \le \frac{\pi}{4}$, e ritorna a $0$ lungo il segmento da $R e^{i\pi/4}$ a $0$, come nella @fig:res-sector. Su questo segmento $z = t e^{i\pi/4}$ si ha $z^2 = i t^2$, quindi $e^{-z^2} = e^{-it^2} = \cos(t^2) - i \sin(t^2)$.

::: figure fig:res-sector {fig=n5-res-sector width=0.5}
La curva a settore con $R = 2$: il segmento $[0, R]$, l'arco da $R$ a $R e^{i\pi/4}$ e il segmento che ritorna a $0$. Sull'arco $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$, che vale $e^{-4} \approx 0.018$ in $\theta = 0$ e cresce fino a $1$ in $\theta = \frac{\pi}{4}$. Sulla semiretta $e^{-z^2}$ ha modulo $1$.
:::

::: proposition prop:res-fresnel (Gli integrali di Fresnel) {lean="none: the Fresnel integrals are not in Mathlib; the proof is long"}
$$ \int_0^\infty \cos(x^2) \, dx = \int_0^\infty \sin(x^2) \, dx = \frac12 \sqrt{\frac{\pi}{2}} = \sqrt{\frac{\pi}{8}} \approx 0.6267 . $$
:::

::: proof
La funzione $e^{-z^2}$ è intera, quindi il suo integrale lungo il settore è $0$ per il teorema di Cauchy (@thm:cint-cauchy-disc):
$$ \int_0^R e^{-x^2} \, dx + \int_{A_R} e^{-z^2} \, dz - e^{i\pi/4} \int_0^R e^{-it^2} \, dt = 0 . $$
Sull'arco, $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$. La funzione $\cos 2\theta$ è concava su $[0, \frac{\pi}{4}]$, quindi sta sopra la sua corda: $\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$. Dunque
$$ \Big| \int_{A_R} e^{-z^2} \, dz \Big| \le \int_0^{\pi/4} e^{-R^2 (1 - 4\theta/\pi)} R \, d\theta = \frac{\pi}{4R} \big( 1 - e^{-R^2} \big) < \frac{\pi}{4R} . $$
Quando $R \to \infty$, il primo integrale tende a $\frac{\sqrt\pi}{2}$ (@thm:gaussian-integral) e il secondo tende a $0$. Quindi il terzo termine ha un limite, e
$$ \int_0^\infty e^{-it^2} \, dt = \frac{\sqrt\pi}{2} e^{-i\pi/4} = \frac{\sqrt\pi}{2\sqrt2} (1 - i) . $$
La parte reale dà $\int_0^\infty \cos(t^2) \, dt$, e la parte immaginaria dà $-\int_0^\infty \sin(t^2) \, dt$.
:::

La dimostrazione mostra anche che gli integrali impropri convergono. Abbiamo scelto il settore in modo che un lato porti l'integrale noto e l'altro porti quello incognito. La stima con la lunghezza da sola non elimina l'arco, dato che dà $\frac{\pi R}{4}$, che cresce. La funzione integranda è piccola sulla maggior parte dell'arco, come nel lemma di Jordan.

## Quando il metodo non funziona

Ogni metodo di questo capitolo ha tre parti. Sono una funzione di $z$ che coincide con la funzione integranda sulla retta, una curva chiusa che contiene la retta, e stime che eliminano il resto della curva. Ognuna può fallire.

- La funzione integranda potrebbe non avere un'estensione olomorfa utile. La funzione $\frac{1}{1 + |x|^3}$ non è la restrizione a una retta di una funzione olomorfa, poiché $|x|$ non lo è. Il suo integrale su $\mathbb{R}$ è due volte $\int_0^\infty \frac{dx}{1 + x^3}$, che un settore di angolo $\frac{2\pi}{3}$ calcola (@exr:res-sector-cubic).
- L'estensione potrebbe crescere fuori dalla retta. La funzione $\frac{\sin z}{z}$ è intera, ma $|\sin z|$ cresce come $\frac12 e^{|y|}$, e gli integrali sull'arco non tendono a $0$. La funzione $\frac{e^{iz}}{z}$ della @prop:res-dirichlet-integral risolve il problema.
- La curva potrebbe non dare nessuna nuova equazione. La funzione $e^{-z^2}$ è intera, quindi ogni curva chiusa dà $0$. Su una semicirconferenza l'integrale sull'arco non tende a $0$, poiché $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$ è grande vicino a $\theta = \frac{\pi}{2}$. Su un rettangolo il lato superiore porta di nuovo l'integrale incognito, come nella @prop:res-gaussian-fourier. Quindi l'integrale gaussiano stesso si ricava dalle coordinate polari di N1, e i metodi di questo capitolo lo usano come dato di partenza.

Il libro di Mitrinović e Kečkić [@mitrinovic1984] raccoglie molti integrali e somme che il metodo risolve davvero, con la curva che funziona per ciascuno.

::: check chk:res-fresnel
1. Perché il settore nella @prop:res-fresnel ha angolo $\frac{\pi}{4}$?
2. Dimostra che $\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$ su $[0, \frac{\pi}{4}]$.
3. Che cosa non va con un settore di angolo $\frac{\pi}{2}$?
:::
