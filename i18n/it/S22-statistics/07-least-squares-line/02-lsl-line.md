---
title: "La retta dei minimi quadrati"
source: content/S22-statistics/07-least-squares-line/02-lsl-line.md
source_hash: "da546332"
translator: agent
reviewed_by: ""
---

Ora lasciamo che la retta si inclini. Cerchiamo i numeri $a$ e $b$ che rendono la somma dei quadrati dei residui di $y = a + bx$ più piccola possibile. Lo facciamo in due passi: prima la migliore intercetta $a$ per una pendenza $b$ fissata, poi la migliore pendenza.

## La migliore intercetta per una pendenza fissata

Fissiamo la pendenza $b$. I residui di $y = a + bx$ sono
$$ e_i = (y_i - b x_i) - a . $$
Quindi $a$ gioca il ruolo della costante $c$ della @prop:lsl-constant, per la lista $w_i = y_i - b x_i$. Per la @prop:sig-add e la @prop:sig-factor, questa lista ha media $\bar{w} = \bar{y} - b\bar{x}$. Per la @prop:lsl-constant, la migliore intercetta è $a = \bar{y} - b\bar{x}$.

Con questa intercetta, la retta è $y = \bar{y} + b(x - \bar{x})$. Passa per il punto delle medie $(\bar{x}, \bar{y})$. Quindi per ogni pendenza, la migliore retta con quella pendenza passa per il punto delle medie. I suoi residui sono
$$ e_i = (y_i - \bar{y}) - b(x_i - \bar{x}) . $$

## La migliore pendenza

::: theorem thm:lsl-line (La retta dei minimi quadrati)
Siano $(x_1, y_1), \dots, (x_n, y_n)$ coppie con $\sigma_x > 0$ e $\sigma_y > 0$, e sia $r$ il loro coefficiente di correlazione. Tra tutte le rette $y = a + bx$, esattamente una ha la somma dei quadrati dei residui minima. Ha
$$ b = r \, \frac{\sigma_y}{\sigma_x} , \qquad a = \bar{y} - b\bar{x} . $$
Passa per il punto delle medie, e la sua somma dei quadrati dei residui è $n\sigma_y^2 (1 - r^2)$.
:::

::: proof
Sia $S(a, b)$ la somma dei quadrati dei residui della retta $y = a + bx$, e siano $b^* = r \frac{\sigma_y}{\sigma_x}$ e $a^* = \bar{y} - b^* \bar{x}$.

Passo 1. Per la prima parte di questa sezione, $S(a, b) \ge S(\bar{y} - b\bar{x}, b)$ per ogni $a$ e $b$, con uguaglianza esattamente quando $a = \bar{y} - b\bar{x}$.

Passo 2. Scriviamo $Q(b) = S(\bar{y} - b\bar{x}, b)$. Eleviamo al quadrato i residui $(y_i - \bar{y}) - b(x_i - \bar{x})$ e sommiamo, per la @prop:sig-add e la @prop:sig-factor:
$$ Q(b) = \sum (y_i - \bar{y})^2 - 2b \sum (x_i - \bar{x})(y_i - \bar{y}) + b^2 \sum (x_i - \bar{x})^2 . $$
Le tre somme sono $n\sigma_y^2$, $n r \sigma_x \sigma_y$ (per la @prop:crr-formula) e $n\sigma_x^2$. Quindi
$$ Q(b) = n \left( \sigma_x^2 b^2 - 2 r \sigma_x \sigma_y \, b + \sigma_y^2 \right) . $$
Dividiamo la parentesi per $\sigma_x^2$ e completiamo il quadrato con il @thm:cs-complete:
$$ b^2 - 2 r \frac{\sigma_y}{\sigma_x} b + \frac{\sigma_y^2}{\sigma_x^2} = \left( b - r\frac{\sigma_y}{\sigma_x} \right)^2 + \frac{\sigma_y^2}{\sigma_x^2} (1 - r^2) . $$
Moltiplichiamo di nuovo per $n\sigma_x^2$:
$$ Q(b) = n\sigma_x^2 (b - b^*)^2 + n\sigma_y^2 (1 - r^2) . $$
Per la @prop:cs-least, $Q(b) \ge n\sigma_y^2(1 - r^2)$, con uguaglianza esattamente quando $b = b^*$.

Passo 3. Per ogni $a$ e $b$, i passi 1 e 2 danno $S(a, b) \ge Q(b) \ge Q(b^*) = S(a^*, b^*)$. Se $S(a, b) = S(a^*, b^*)$, entrambe le disuguaglianze sono uguaglianze. Allora $b = b^*$ per il passo 2, e $a = \bar{y} - b^* \bar{x} = a^*$ per il passo 1. Quindi la retta $y = a^* + b^* x$ è l'unica retta migliore. Per il passo 1, passa per il punto delle medie.
:::

::: definition def:lsl-line (Retta dei minimi quadrati)
La retta del @thm:lsl-line è la **retta dei minimi quadrati** delle coppie. Molti libri la chiamano retta di regressione di $y$ su $x$.
:::

La @fig:lsl-slope mostra il Passo 2 per i cinque alunni. Tutte le rette passano per il punto delle medie $(3, 60)$. La somma dei quadrati dei residui è una parabola nella pendenza $b$, minima per $b = 4.5$.

::: figure fig:lsl-slope {fig=s22-lsl-slope width=1}
(a) I cinque alunni e le tre rette per il punto delle medie, con le pendenze 2, 4.5 e 7. (b) La somma dei quadrati dei residui della retta per $(3, 60)$ con pendenza $b$ è $10(b - 4.5)^2 + 47.5$.
:::

::: example ex:lsl-study (La retta per i cinque alunni)
Per i cinque alunni dell'@ex:crr-study, $r = 0.9$, $\sigma_x = \sqrt{2}$, $\sigma_y = 5\sqrt{2}$, $\bar{x} = 3$ e $\bar{y} = 60$. Per il @thm:lsl-line,
$$ b = 0.9 \cdot \frac{5\sqrt{2}}{\sqrt{2}} = 4.5 , \qquad a = 60 - 4.5 \cdot 3 = 46.5 . $$
La retta dei minimi quadrati è $y = 46.5 + 4.5x$: ogni ora di studio in più corrisponde in media a 4.5 punti in più. La sua somma dei quadrati dei residui è $5 \cdot 50 \cdot (1 - 0.81) = 47.5$, come abbiamo trovato nell'@ex:lsl-residuals.
:::

::: example ex:lsl-drinks (La retta per le bibite)
Per i 12 giorni, $\bar{x} = 28.5$, $\sigma_x = 3.731$, $\bar{y} = 139.33$, $\sigma_y = 27.97$ e $r = 0.9662$. Quindi
$$ b = 0.9662 \cdot \frac{27.97}{3.731} = 7.25 , \qquad a = 139.33 - 7.2455 \cdot 28.5 = -67.2 . $$
La retta dei minimi quadrati è $y = -67.2 + 7.25x$. In una giornata di 30 gradi prevede $-67.2 + 7.25 \cdot 30 = 150$ bibite, al numero intero più vicino.
:::

## La retta in punteggi z

La retta dei minimi quadrati ha una forma breve in termini di punteggi z. Sottraiamo $\bar{y}$ da $\hat{y} = \bar{y} + r \frac{\sigma_y}{\sigma_x}(x - \bar{x})$ e dividiamo per $\sigma_y$:
$$ \frac{\hat{y} - \bar{y}}{\sigma_y} = r \cdot \frac{x - \bar{x}}{\sigma_x} . $$
A parole: il punteggio z previsto di $y$ è $r$ volte il punteggio z di $x$. Per un giorno più caldo della media di una deviazione standard, la retta prevede vendite sopra la media di $r = 0.97$ deviazioni standard. Questa forma spiega la pendenza: una deviazione standard di $x$ corrisponde a $r$ deviazioni standard di $y$, cioè a $r\sigma_y$ unità di $y$. Dividendo per le $\sigma_x$ unità di $x$ si ottiene la pendenza $r\frac{\sigma_y}{\sigma_x}$.

::: remark rem:lsl-formula
Per la @prop:crr-formula, $r \frac{\sigma_y}{\sigma_x} = \frac{\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}}{\sigma_x^2}$. Questa forma della pendenza non richiede $\sigma_y$. Per i cinque alunni dà $\frac{189 - 180}{2} = 4.5$.
:::

::: pitfall pit:lsl-units (La pendenza ha unità di misura)
La correlazione $r$ non ha unità di misura, ma la pendenza $b$ ha l'unità di $y$ per unità di $x$: bibite per grado, oppure punti per ora. Un cambio di unità cambia la pendenza. In gradi Fahrenheit, la retta dei bibite sale di $\frac{7.25}{1.8} = 4.03$ bibite per grado, con lo stesso $r$.
:::

::: check chk:lsl-line
Per gli adulti di una città, le altezze hanno media 170 cm e deviazione standard 8 cm (numeri inventati). Le masse hanno media 65 kg e deviazione standard 10 kg, e $r = 0.5$. Trova la retta dei minimi quadrati per prevedere la massa dall'altezza, e la massa prevista per un adulto di 180 cm.
:::
