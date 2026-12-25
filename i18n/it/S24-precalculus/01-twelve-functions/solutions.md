---
title: Soluzioni
source: content/S24-precalculus/01-twelve-functions/solutions.md
source_hash: "05aca5a2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:twf-powers
1. Per $x = 0.3$: $x^4 = 0.0081 < x^3 = 0.027 < x = 0.3$. Per $x = 3$: $x = 3 < x^3 = 27 < x^4 = 81$.
2. $x^3 - x = x(x - 1)(x + 1)$, quindi $x^3 = x$ esattamente per $x = -1$, $0$ e $1$. Questi sono i tre punti in cui i grafici di $x$ e $x^3$ si incontrano nella @fig:twf-powers.
3. $\frac{1}{(-x)^2} = \frac{1}{x^2}$, quindi è pari. Il dominio è $x \ne 0$. L'immagine è $y > 0$: ogni $y > 0$ è il valore in $x = \frac{1}{\sqrt{y}}$.
4. Per $x > 0$, dividi per $\sqrt{x}$: $\sqrt{x} > x$ significa $1 > \sqrt{x}$, cioè $x < 1$. Quindi $\sqrt{x} > x$ esattamente per $0 < x < 1$. In 0 e in 1 i due valori sono uguali.
:::

::: answer chk:twf-exp-log
1. $x = \ln 5 \approx 1.609$ e $x = e^{-2} \approx 0.135$.
2. $L(3) = \frac{1}{1 + e^{-3}} \approx 0.9526$ e $L(-3) = \frac{1}{1 + e^{3}} \approx 0.0474$. La somma è $1.0000$.
3. Moltiplica il numeratore e il denominatore di $\frac{1}{1 + e^{-x}}$ per $e^x$, e usa $e^x e^{-x} = 1$.
4. $N(t) = 900$ significa $1 + 999 e^{-t} = \frac{10}{9}$, quindi $999 e^{-t} = \frac{1}{9}$ e $e^t = 8991$. Quindi $t = \ln 8991 \approx 9.1$ giorni.
:::

::: answer chk:twf-waves
1. $x = -\frac{3\pi}{2}$, $-\frac{\pi}{2}$, $\frac{\pi}{2}$ e $\frac{3\pi}{2}$.
2. L'ampiezza è 2 e il periodo è $\frac{2\pi}{3}$. Gli zeri: $3x = \frac{\pi}{2} + k\pi$, quindi $x = \frac{\pi}{6} + \frac{k\pi}{3}$ per $k$ interi.
3. Sostituisci $x - \frac{\pi}{2}$ al posto di $x$ nella @prop:twf-shift: $\cos\left(x - \frac{\pi}{2}\right) = \sin x$. Il coseno è pari, quindi $\cos\left(x - \frac{\pi}{2}\right) = \cos\left(\frac{\pi}{2} - x\right)$.
:::

::: answer chk:twf-corners-steps
1. $\lfloor 3.99 \rfloor = 3$, $\lfloor -3.99 \rfloor = -4$, $\lfloor \pi \rfloor = 3$ e $\lfloor -\pi \rfloor = -4$.
2. $-2 \le x < -1$: sulla retta dei numeri, un punto pieno in $-2$, un punto vuoto in $-1$ e il segmento tra i due.
3. $x - 1 = 3$ oppure $x - 1 = -3$, quindi $x = 4$ oppure $x = -2$.
4. Per 59 g: $1.20 \times (\lfloor 2.95 \rfloor + 1) = 1.20 \times 3 = 3.60$ euro. Per 61 g: $1.20 \times (\lfloor 3.05 \rfloor + 1) = 4.80$ euro.
:::

::: answer chk:twf-features
1. $x^2$, $\sqrt{x}$, $e^x$ e $|x|$. Tutte e quattro sono maggiori o uguali a 0. La funzione parte intera non è limitata né superiormente né inferiormente.
2. $x$, $x^3$ e $\ln x$.
3. $|x|$.
4. Sì. Poiché $1 + x^2 \ge 1$, si ha $0 < \frac{1}{1 + x^2} \le 1$. Il grafico si trova nella fascia $0 \le y \le 1$.
:::

## Esercizi

::: solution exr:twf-sketch
Confronta ogni schizzo con i grafici della @sec:twf-powers alla @sec:twf-corners-steps. Buoni punti esatti: $(1, 1)$ su $x$, $x^2$, $x^3$, $\frac{1}{x}$ e $\sqrt{x}$; $(0, 1)$ su $e^x$; $(1, 0)$ su $\ln x$; $(\frac{\pi}{2}, 1)$ su $\sin x$; $(0, 1)$ su $\cos x$; $(-1, 1)$ su $|x|$; $(1.5, 1)$ su $\lfloor x \rfloor$; $(0, \frac{1}{2})$ su $L$.
:::

::: solution exr:twf-order
(a) $x^3 = 0.125 < x^2 = 0.25 < x = 0.5 < \sqrt{x} \approx 0.707 < \frac{1}{x} = 2$. (b) $\frac{1}{x} = 0.5 < \sqrt{x} \approx 1.414 < x = 2 < x^2 = 4 < x^3 = 8$.
:::

::: solution exr:twf-parity
(a) Pari: $(-x)^4 = x^4$. (b) Dispari: $(-x)^5 - (-x) = -(x^5 - x)$. (c) Nessuna delle due: il valore in 1 è 2 e il valore in $-1$ è 0. (d) Pari: $(-x)\sin(-x) = (-x)(-\sin x) = x \sin x$. (e) Pari: sostituire $x$ con $-x$ scambia i due termini. (f) Pari, poiché $|-x| = |x|$.
:::

::: solution exr:twf-domains
(a) Dominio $x \ge 3$, immagine $y \ge 0$. (b) Dominio $x > -2$, immagine tutti i numeri reali. (c) Dominio $x \ne 1$, immagine $y \ne 0$. (d) Dominio tutti i numeri reali, immagine $y > 1$.
:::

::: solution exr:twf-exp-log-values
$e^{\ln 7} = 7$ e $\ln(e^{-3}) = -3$. Da $e^{2x} = 9$: $2x = \ln 9$, quindi $x = \ln 3 \approx 1.099$. Da $\ln x = 3$: $x = e^3 \approx 20.09$.
:::

::: solution exr:twf-floor-values
$\lfloor 7.5 \rfloor = 7$, $\lfloor -7.5 \rfloor = -8$, $\lfloor \sqrt{50} \rfloor = 7$ poiché $49 < 50 < 64$, e $\lfloor -e \rfloor = -3$ poiché $e \approx 2.718$. $\lfloor 2x \rfloor = 3$ significa $3 \le 2x < 4$, cioè $1.5 \le x < 2$.
:::

::: solution exr:twf-waves-values
(a) Ampiezza 4, periodo $4\pi$, zeri $x = 2k\pi$. (b) Ampiezza 1, periodo 2, zeri $x = \frac{1}{2} + k$, per $k$ interi.
:::

::: solution exr:twf-logistic-values
$e^{-\ln 3} = \frac{1}{3}$, quindi $L(\ln 3) = \frac{1}{1 + \frac13} = \frac{3}{4}$. $e^{\ln 3} = 3$, quindi $L(-\ln 3) = \frac{1}{4}$. La somma è 1, come afferma la @prop:twf-logistic.
:::

::: solution exr:twf-news
$N(0) = \frac{500}{125} = 4$. Metà delle persone conosce la notizia quando $124 e^{-t} = 1$, cioè a $t = \ln 124 \approx 4.8$ ore. Al crescere di $t$, $e^{-t}$ si avvicina a 0, quindi $N(t)$ si avvicina a 500.
:::

::: solution exr:twf-power-four
Per $0 < x < 1$, moltiplica $x < 1$ per $x^3 > 0$: $x^4 < x^3$. In generale $x^4 - x^3 = x^3(x - 1)$. Questa espressione è positiva quando $x^3$ e $x - 1$ hanno lo stesso segno: per $x > 1$ e per $x < 0$.
:::

::: solution exr:twf-unbounded
Sia $M$ un numero qualsiasi, e sia $K = |M| + 1$, quindi $K > M$ e $-K < M$. In $x = K^2$ si ha $\sqrt{x} = K > M$, quindi nessun $M$ è un limite superiore di $\sqrt{x}$. In $x = \frac{1}{K}$ si ha $\frac{1}{x} = K > M$, e in $x = -\frac{1}{K}$ si ha $\frac{1}{x} = -K < M$. Quindi nessun $M$ è un limite superiore o inferiore di $\frac{1}{x}$.
:::

::: solution exr:twf-bounded-sum
$|\sin x + \cos x| \le |\sin x| + |\cos x| \le 2$, quindi $\sin x + \cos x$ è limitata. La funzione $x \sin x$ non è limitata: in $x = \frac{\pi}{2} + 2k\pi$ il suo valore è $\frac{\pi}{2} + 2k\pi$, che supera qualsiasi limite al crescere di $k$. In $x = \frac{3\pi}{2} + 2k\pi$ il suo valore è $-\left(\frac{3\pi}{2} + 2k\pi\right)$, quindi non è limitata nemmeno inferiormente.
:::

::: solution exr:twf-name
(a) $\sin x$. Il coseno è pari e la funzione logistica non è dispari. (b) $\ln x$. (c) $\lfloor x \rfloor$. (d) $e^x$. Anche il reciproco non è mai nullo, ma assume anche valori negativi.
:::

::: hint exr:twf-logistic-inverse
Scrivi $1 + e^{-x} = \frac{1}{y}$ e prendi il logaritmo alla fine.
:::

::: solution exr:twf-logistic-inverse
Da $y = \frac{1}{1 + e^{-x}}$ si ottiene $1 + e^{-x} = \frac{1}{y}$, quindi $e^{-x} = \frac{1 - y}{y}$. Questa quantità è positiva poiché $0 < y < 1$. Prendendo i logaritmi, $-x = \ln \frac{1 - y}{y}$, quindi $x = \ln \frac{y}{1 - y}$. L'inversa ha dominio $0 < y < 1$, che è l'immagine di $L$, e immagine tutti i numeri reali, che è il dominio di $L$.
:::

::: hint exr:twf-ceiling
Per (a), poni $n = \lfloor -x \rfloor$ e scrivi $n \le -x < n + 1$. Moltiplica per $-1$. Per (b), un peso $w$ con $20(k - 1) < w \le 20k$ inizia il $k$-esimo blocco.
:::

::: solution exr:twf-ceiling
(a) Poni $n = \lfloor -x \rfloor$. Allora $n \le -x < n + 1$, quindi $-n - 1 < x \le -n$. L'intero $-n$ è maggiore o uguale a $x$, e l'intero precedente $-n - 1$ è minore di $x$. Quindi $-n$ è il più piccolo intero maggiore o uguale a $x$, cioè $\lceil x \rceil = -n = -\lfloor -x \rfloor$. (b) Se $20(k - 1) < w \le 20k$, la lettera inizia il $k$-esimo blocco. Dividendo per 20 si ottiene $k - 1 < \frac{w}{20} \le k$, quindi $k = \lceil \frac{w}{20} \rceil$ e il prezzo è $1.20 \lceil \frac{w}{20} \rceil$. Per $w = 40$ si ottiene $2.40$ euro. Se $w$ non è un multiplo di 20, allora $\lceil \frac{w}{20} \rceil = \lfloor \frac{w}{20} \rfloor + 1$, e la formula coincide con quella dell'@ex:twf-postage.
:::

::: hint exr:twf-frac-part
Scrivi $x = n + t$ con $n = \lfloor x \rfloor$. Allora $0 \le t < 1$ per la @prop:twf-floor.
:::

::: solution exr:twf-frac-part
Il grafico è a denti di sega: su ogni intervallo $n \le x < n + 1$ è il segmento da $(n, 0)$ a $(n + 1, 1)$, con un punto pieno all'estremo sinistro e un punto vuoto all'estremo destro. Per la @prop:twf-floor, $0 \le x - \lfloor x \rfloor < 1$, e ogni $t$ con $0 \le t < 1$ è il valore in $x = t$. Quindi l'immagine è $0 \le y < 1$, e la funzione è limitata. Poiché $\lfloor x + 1 \rfloor = \lfloor x \rfloor + 1$, il valore in $x + 1$ è uguale al valore in $x$: il periodo è 1.
:::

::: hint exr:twf-sin-x
Per $|x| \ge 1$ usa $|\sin x| \le 1$. Per $0 < x < 1$ confronta l'altezza del punto $(\cos x, \sin x)$ con l'arco di lunghezza $x$ da $(1, 0)$ a tale punto.
:::

::: solution exr:twf-sin-x
Per $|x| \ge 1$: $|\sin x| \le 1 \le |x|$. Per $x = 0$ entrambi i membri valgono 0. Sia $0 < x < 1$ e sia $P = (\cos x, \sin x)$ sulla circonferenza goniometrica. Poiché $x < \frac{\pi}{2}$, $P$ appartiene al primo quadrante e $\sin x$ è la distanza da $P$ all'asse $x$. Questa distanza è al massimo la lunghezza della corda da $(1, 0)$ a $P$. La corda è al massimo l'arco da $(1, 0)$ a $P$, la cui lunghezza è $x$. Quindi $\sin x \le x$. Per $-1 < x < 0$, applica questo risultato a $-x$ e usa il fatto che il seno è dispari.
:::

::: hint exr:twf-hermite
Scrivi $x = n + t$ con $n = \lfloor x \rfloor$ e $0 \le t < 1$. Tratta separatamente i casi $t < \frac{1}{2}$ e $t \ge \frac{1}{2}$.
:::

::: solution exr:twf-hermite
Scrivi $x = n + t$ con $n = \lfloor x \rfloor$ e $0 \le t < 1$. Per un intero $n$, $\lfloor n + s \rfloor = n + \lfloor s \rfloor$. Se $0 \le t < \frac{1}{2}$, allora $0 \le 2t < 1$ e $\frac12 \le t + \frac12 < 1$. Quindi $\lfloor 2x \rfloor = 2n$, e il secondo membro è $n + n = 2n$. Se $\frac{1}{2} \le t < 1$, allora $1 \le 2t < 2$ e $1 \le t + \frac{1}{2} < \frac32$. Quindi $\lfloor 2x \rfloor = 2n + 1$, e il secondo membro è $n + (n + 1) = 2n + 1$.
:::

::: hint exr:twf-reciprocal-close
Il quadrato della distanza da $(x, \frac{1}{x})$ all'origine è $x^2 + \frac{1}{x^2}$. Scrivilo come un quadrato più un numero.
:::

::: solution exr:twf-reciprocal-close
Il quadrato della distanza è $x^2 + \frac{1}{x^2} = \left(x - \frac{1}{x}\right)^2 + 2 \ge 2$. L'uguaglianza vale esattamente quando $x = \frac{1}{x}$, cioè $x^2 = 1$. Quindi i punti più vicini sono $(1, 1)$ e $(-1, -1)$, alla distanza $\sqrt{2}$, e ogni altro punto del grafico è più lontano.
:::
