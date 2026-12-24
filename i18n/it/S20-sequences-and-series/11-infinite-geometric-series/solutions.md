---
title: Soluzioni
source: content/S20-sequences-and-series/11-infinite-geometric-series/solutions.md
source_hash: "e84bbe4c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:igs-formula
1. $a = 6$ e $r = \frac13$, quindi la somma è $\frac{6}{2/3} = 9$.
2. $a = 5$ e $r = -\frac14$, quindi la somma è $\frac{5}{5/4} = 4$.
3. No. La ragione è $-1.1$ e $|r| > 1$, quindi per la @prop:igs-no-sum non esiste somma.
4. $S = \frac32$ e $S - S_n = \frac32 \cdot \frac{1}{3^n} = \frac{1}{2 \cdot 3^{n-1}}$. Questo è minore di $0.001$ quando $3^{n-1} > 500$. Poiché $3^5 = 243$ e $3^6 = 729$, il primo valore di $n$ è 7.
:::

::: answer chk:igs-decimals
1. $0.\overline{7} = \frac79$ e $0.\overline{27} = \frac{27}{99} = \frac{3}{11}$.
2. $0.8\overline{3} = \frac{8}{10} + \frac{3/100}{9/10} = \frac{8}{10} + \frac{1}{30} = \frac{25}{30} = \frac56$.
3. $1.2\overline{9} = 1.2 + \frac{9/100}{9/10} = 1.2 + 0.1 = 1.3$.
:::

::: answer chk:igs-pictures
1. Gli inseguimenti sono $120$, $12$ e $1.2$ m, e così via, quindi la distanza è $\frac{120}{0.9} = 133\frac13$ m e il tempo è $13\frac13$ s. Verifica: $10t = 120 + t$ dà $t = \frac{40}{3}$.
2. $\frac{(4 - 1)^3}{6} = \frac{27}{6} = 4.5$.
3. Dopo due passi l'area è $A_0\left(1 + 3 \cdot \frac19 + 12 \cdot \frac{1}{81}\right) = A_0\left(1 + \frac13 + \frac{4}{27}\right) = \frac{40}{27}A_0$.
:::

::: answer chk:igs-bounce
1. $3 + 2 \cdot \frac{1.8}{1 - 0.6} = 3 + 9 = 12$ m.
2. Per la @prop:igs-dose, dopo una dose le quantità tendono a $\frac{50}{0.3} \approx 166.7$ mg, e prima di una dose tendono a $0.7 \cdot 166.7 \approx 116.7$ mg.
:::

::: answer chk:igs-money
1. $\frac{250}{0.04} = 6250$.
2. $P = 5000 \cdot 0.06 = 300$ all'anno.
3. $k = \frac{1}{0.25} = 4$, e il totale è $4 \cdot 40\,000 = 160\,000$.
:::

## Esercizi

::: solution exr:igs-sums
(a) $\frac{12}{2/3} = 18$. (b) $\frac{1}{4/3} = \frac34$. (c) $\frac{0.5}{0.9} = \frac59$. (d) La ragione è $-1.5$, quindi per la @prop:igs-no-sum non esiste somma.
:::

::: solution exr:igs-find-ratio
$\frac{6}{1 - r} = 10$ dà $r = 0.4$. I termini sono $6$, $2.4$, $0.96$.
:::

::: solution exr:igs-decimals
(a) $\frac49$. (b) $\frac{36}{99} = \frac{4}{11}$. (c) $\frac{142857}{999999} = \frac17$, poiché $7 \cdot 142857 = 999999$. (d) $2 + \frac{1}{10} + \frac{5/100}{9/10} = 2 + \frac{1}{10} + \frac{1}{18} = 2 + \frac{7}{45} = \frac{97}{45}$.
:::

::: solution exr:igs-two-forms
$0.24\overline{9} = 0.24 + \frac{9/1000}{9/10} = 0.24 + 0.01 = 0.25$. Inoltre $3.7 = 3.6\overline{9}$ e $0.006 = 0.005\overline{9}$.
:::

::: solution exr:igs-ball-short
La palla cade per 1.8 m, poi sale e ricade per $1.2, 0.8, \dots$ m. La distanza è $1.8 + 2 \cdot \frac{1.2}{1/3} = 1.8 + 7.2 = 9$ m.
:::

::: solution exr:igs-perpetuity
$\frac{1200}{0.03} = 40\,000$ e $\frac{1200}{0.06} = 20\,000$. Quando il tasso raddoppia, il valore si dimezza.
:::

::: solution exr:igs-dose
Qui $D = 200$ e $f = 0.3$. Per la @prop:igs-dose, dopo una dose le quantità tendono a $\frac{200}{0.7} \approx 285.7$ mg, e prima di una dose tendono a $0.3 \cdot 285.7 \approx 85.7$ mg.
:::

::: solution exr:igs-nested
Le aree $1, \frac12, \frac14, \dots$ danno somma 2. I lati sono $1, \frac{1}{\sqrt2}, \frac12, \dots$, quindi i perimetri danno somma $\frac{4}{1 - 1/\sqrt2} = \frac{4\sqrt2}{\sqrt2 - 1} = 4\sqrt2\left(\sqrt2 + 1\right) = 8 + 4\sqrt2 \approx 13.66$.
:::

::: solution exr:igs-odd-even
Entrambe le serie hanno ragione $r^2$, e $r^2 < 1$. Quindi le somme sono $\frac{1}{1 - r^2}$ e $\frac{r}{1 - r^2}$. Insieme danno $\frac{1 + r}{(1 - r)(1 + r)} = \frac{1}{1 - r}$.
:::

::: solution exr:igs-which-x
La ragione è $2x$. Per il @thm:igs-sum e la @prop:igs-no-sum la somma esiste se e solo se $|2x| < 1$, cioè $-\frac12 < x < \frac12$, ed è $\frac{1}{1 - 2x}$. La somma 3 dà $1 - 2x = \frac13$, quindi $x = \frac13$, che rientra nell'intervallo.
:::

::: solution exr:igs-achilles
Il primo inseguimento è di 75 m e richiede $\frac{75}{8}$ s. In quel tempo il fratellino percorre $\frac{75}{16}$ m, quindi ogni inseguimento è $\frac{1}{16}$ del precedente. La distanza è $\frac{75}{15/16} = 80$ m, e il tempo è $\frac{80}{8} = 10$ s. Verifica: l'@ex:igs-race dà $\frac{75}{8 - 0.5} = 10$ s.
:::

::: solution exr:igs-ball-time
Le altezze dopo la caduta sono $0.8, 0.512, \dots$ m, quindi la distanza è $1.25 + 2 \cdot \frac{0.8}{0.36} \approx 5.69$ m. La prima caduta richiede $t_0 = \sqrt{2.5/9.8} \approx 0.505$ s, e ogni tempo è il precedente moltiplicato per $q = \sqrt{0.64} = 0.8$. Il tempo totale è $t_0\left(1 + \frac{1.6}{0.2}\right) = 9t_0 \approx 4.55$ s.
:::

::: solution exr:igs-growing
Il pagamento alla fine del periodo $k$ è $P(1 + g)^{k-1}$, con valore attuale $\frac{P}{1 + i}\left(\frac{1 + g}{1 + i}\right)^{k-1}$. La ragione $\frac{1 + g}{1 + i}$ è compresa tra 0 e 1, quindi per il @thm:igs-sum la somma è $\frac{P/(1 + i)}{1 - \frac{1 + g}{1 + i}} = \frac{P}{i - g}$. Per l'esempio, $\frac{3}{0.05} = 60$.
:::

::: solution exr:igs-later
Alla fine dell'anno 9 i pagamenti formano una rendita perpetua che vale $\frac{1000}{0.05} = 20\,000$. Nove anni prima vale $20\,000 \cdot 1.05^{-9} \approx 12\,892$.
:::

::: solution exr:igs-rounds
Il totale è $\frac{50\,000}{0.4} = 125\,000$. Dopo $n$ giri la spesa è $125\,000\left(1 - 0.6^n\right)$, quindi serve $0.6^n \le 0.01$. Poiché $0.6^9 \approx 0.0101$ e $0.6^{10} \approx 0.0060$, servono 10 giri.
:::

::: solution exr:igs-holes
Il passo 1 elimina $\frac14$. Il passo $k$ elimina un quarto da ciascuno dei $3^{k-1}$ triangoli di area $\frac{1}{4^{k-1}}$, quindi elimina $\frac{3^{k-1}}{4^k}$. Il totale è $\frac{1/4}{1 - 3/4} = 1$. Dopo $n$ passi l'area rimanente è $\left(\frac34\right)^n$, che diventa minore di ogni numero positivo, quindi non resta alcuna area.
:::

::: solution exr:igs-dice
Sara vince al suo $k$-esimo lancio se i primi $2(k - 1)$ lanci non sono un 6 e il suo lancio è un 6. Questo ha probabilità $\left(\frac56\right)^{2(k-1)}\frac16$. La somma è $\frac{1/6}{1 - 25/36} = \frac{6}{11}$.
:::

::: hint exr:igs-weighted
Per l'@exr:gsm-weighted-sum le somme parziali sono $\frac{1 - (n + 1)r^n + nr^{n+1}}{(1 - r)^2}$. Se $r = 0$, la serie è $1 + 0 + 0 + \dots = 1$. Se $r \ne 0$, scrivi $\frac{1}{|r|} = 1 + h$ con $h > 0$. Per $n \ge 2$ lo sviluppo binomiale dà $(1 + h)^n \ge \frac{n(n - 1)}{2}h^2$, quindi $n|r|^n \le \frac{2}{(n - 1)h^2}$.
:::

::: hint exr:igs-not-fraction
Il numero decimale non termina, perché ha infinite cifre 1. Supponiamo che da un certo punto in poi ogni cifra sia uguale alla cifra $k$ posizioni dopo. Prendi un 1 dopo quel punto che sia seguito da più di $k$ zeri. Poi usa la @prop:rep-repeat.
:::
