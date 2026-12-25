---
title: Estremi locali e teorema di Fermat
source: content/N1-calculus/08-mean-value/01-mvt-fermat.md
source_hash: "9e1b2282"
translator: agent
reviewed_by: ""
---

Ritaglia un quadrato di lato $x$ centimetri da ciascun angolo di un foglio quadrato di lato 12 centimetri e piega verso l'alto i quattro lembi. La scatola aperta ha volume $V(x) = x(12 - 2x)^2$ per $0 \le x \le 6$. Per il teorema di Weierstrass (@thm:extreme-value) la funzione continua $V$ ha un valore massimo su $[0, 6]$. Questa sezione mostra come trovarlo con la derivata: in cima a una collina liscia la retta tangente è orizzontale.

::: definition def:local-maximum (Massimo locale)
Sia $f : D \to \mathbb{R}$ e $c \in D$. La funzione $f$ ha un **massimo locale** in $c$ quando esiste un $\delta > 0$ tale che $f(x) \le f(c)$ per ogni $x \in D$ con $|x - c| < \delta$.
:::

::: definition def:local-minimum (Minimo locale)
Sia $f : D \to \mathbb{R}$ e $c \in D$. La funzione $f$ ha un **minimo locale** in $c$ quando esiste un $\delta > 0$ tale che $f(x) \ge f(c)$ per ogni $x \in D$ con $|x - c| < \delta$.
:::

Un estremo locale è un massimo locale o un minimo locale. Un massimo nel senso della @def:int-extremum è un massimo locale con un $\delta$ qualsiasi; lo chiamiamo anche massimo globale. Un massimo locale può non essere globale, come mostra la @fig:mvt-fermat-rule.

::: figure fig:mvt-fermat-rule {fig=n1-fermat-rule width=0.8}
Il grafico di $f(x) = x^3 - \tfrac92 x^2 + 6x$ su $[0, 3]$. Ha un massimo locale in 1 e un minimo locale in 2, dove le rette tangenti, disegnate a colori, sono orizzontali. Il minimo globale è nell'estremo 0 dell'intervallo e il massimo globale nell'estremo 3, dove le rette tangenti non sono orizzontali.
:::

::: theorem thm:fermat-extremum (Teorema di Fermat)
Sia $f$ definita su un intervallo aperto che contiene $c$. Se $f$ ha un estremo locale in $c$ e $f$ è derivabile in $c$, allora $f'(c) = 0$.
:::

::: proof
Supponiamo che $f$ abbia un massimo locale in $c$, con il numero $\delta$ della @def:local-maximum. Possiamo prendere $\delta$ così piccolo che $(c - \delta, c + \delta)$ sia contenuto nell'intervallo aperto. Per $0 < h < \delta$ si ha $f(c + h) - f(c) \le 0$ e $h > 0$, quindi
$$ \frac{f(c + h) - f(c)}{h} \le 0 . $$
Per $h \to 0^+$ il rapporto tende a $f'(c)$, e i limiti conservano le disuguaglianze deboli, quindi $f'(c) \le 0$. Per $-\delta < h < 0$ il numeratore è di nuovo $\le 0$ ma $h < 0$, quindi il rapporto è $\ge 0$. Per $h \to 0^-$ si ottiene $f'(c) \ge 0$. Le due disuguaglianze danno $f'(c) = 0$. Dove $f$ ha un minimo locale la funzione $-f$ ha un massimo locale, quindi $-f'(c) = 0$.
:::

::: lean thm:fermat-extremum
:::

La dimostrazione usa punti da entrambi i lati di $c$, ed è per questo che $c$ deve essere un punto interno. Nella @fig:mvt-fermat-rule il massimo è nell'estremo 3, dove $f'(3) = 6$. Un punto $c$ con $f'(c) = 0$ è un **punto critico**, o punto stazionario, di $f$. Il teorema di Fermat dice che gli estremi locali di una funzione derivabile su un intervallo aperto si trovano tra i suoi punti critici. Se ne ricava un metodo per una funzione continua $f$ su $[a, b]$ derivabile su $(a, b)$. Il massimo e il minimo esistono per il @thm:extreme-value. Ciascuno di essi è assunto in $a$, in $b$ o in un punto interno; se il punto è interno, è un estremo locale, quindi lì $f' = 0$. Si calcola dunque $f$ in $a$, in $b$ e nei punti critici di $(a, b)$, e si confrontano i valori.

::: example ex:mvt-box (La scatola più grande)
Per la scatola qui sopra, $V(x) = 4x^3 - 48x^2 + 144x$ e
$$ V'(x) = 12x^2 - 96x + 144 = 12(x - 2)(x - 6) . $$
L'unico punto critico in $(0, 6)$ è 2. I valori sono $V(0) = 0$, $V(6) = 0$ e $V(2) = 2 \cdot 8^2 = 128$. Quindi la scatola più grande ha volume 128 centimetri cubi, per $x = 2$.
:::

::: example ex:mvt-closed-interval (Valori estremi su un intervallo chiuso)
Sia $f(x) = x^3 - \tfrac92 x^2 + 6x$ su $[0, 3]$, la funzione della @fig:mvt-fermat-rule. Allora $f'(x) = 3x^2 - 9x + 6 = 3(x - 1)(x - 2)$, con i punti critici 1 e 2. I valori sono $f(0) = 0$, $f(1) = 2.5$, $f(2) = 2$ e $f(3) = 4.5$. Il valore massimo è 4.5 e il valore minimo è 0, entrambi agli estremi dell'intervallo. I punti critici danno un massimo locale e un minimo locale, poiché $f$ cresce su $[0, 1]$, decresce su $[1, 2]$ e cresce su $[2, 3]$; la @sec:mvt-consequences lo dimostra dal segno di $f'$.
:::

::: pitfall pit:mvt-critical-point
Un punto critico può non essere un estremo locale, e un estremo locale può non essere un punto critico. La funzione $x^3$ ha $f'(0) = 0$, ma $x^3 < 0$ per $x < 0$ e $x^3 > 0$ per $x > 0$, quindi 0 non è né un massimo locale né un minimo locale. La funzione $|x|$ ha un minimo in 0, ma lì non è derivabile. Inoltre, se un massimo o un minimo è in un estremo dell'intervallo, la pendenza può essere qualsiasi. Controlla sempre gli estremi dell'intervallo e i punti in cui $f'$ non esiste.
:::

::: check chk:mvt-fermat
1. Trova il valore massimo e il valore minimo di $x^3 - 3x$ su $[0, 2]$.
2. Trova gli estremi locali di $x^4 - 2x^2$ su $\mathbb{R}$. Suggerimento: $x^4 - 2x^2 + 1 = (x^2 - 1)^2$.
3. La funzione $f(x) = x$ su $[0, 1]$ ha un massimo in 1, ma $f'(1) = 1$. Perché questo non contraddice il teorema di Fermat?
:::
