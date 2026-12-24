---
title: Soluzioni
source: content/S21-counting-and-probability/11-numbers-from-chance/solutions.md
source_hash: "8e158f0d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rvr-numbers
1. $D(2, 5) = 3$, $D(4, 4) = 0$ e $D(6, 1) = 5$. L'evento $D = 4$ è $\{(1, 5), (5, 1), (2, 6), (6, 2)\}$.
2. Con $h$ teste ci sono $3 - h$ croci, quindi $X = 2h - 3$ assume i valori $-3$, $-1$, 1 e 3. L'evento $X = 1$ è l'evento di 2 teste, con 3 degli 8 esiti, quindi $P(X = 1) = \frac{3}{8}$.
3. Chiamiamo le palline $R_1$, $R_2$, $R_3$, $B_1$ e $B_2$. Ci sono $5 \cdot 4 = 20$ coppie ordinate di palline diverse. Una pallina rossa e una blu si presentano in $3 \cdot 2 = 6$ coppie con la rossa per prima e 6 coppie con la blu per prima. Quindi $P(X = 1) = \frac{12}{20} = \frac{3}{5}$.
4. $G = 1 \cdot W - 3$, quindi $a = 1$ e $b = -3$. $G > 0$ esattamente quando $W = 10$, quindi $P(G > 0) = \frac{6}{36} = \frac{1}{6}$.
:::

::: answer chk:rvr-distribution
1. Nessun sei si verifica in $5 \cdot 5 = 25$ dei 36 esiti, due sei in 1 esito e un sei nei restanti $36 - 25 - 1 = 10$. Quindi $P(N = 0) = \frac{25}{36}$, $P(N = 1) = \frac{10}{36}$ e $P(N = 2) = \frac{1}{36}$, e $25 + 10 + 1 = 36$.
2. $p = 1 - 0.1 - 0.3 - 0.4 = 0.2$, e $P(X \ge 2) = 0.3 + 0.4 + 0.2 = 0.9$.
3. I primi da 2 a 12 sono 2, 3, 5, 7 e 11. Quindi la probabilità è $\frac{1 + 2 + 4 + 6 + 2}{36} = \frac{15}{36} = \frac{5}{12}$.
4. $L \ge m$ significa che i due numeri sono almeno $m$, quindi $P(L \ge m) = \frac{(7 - m)^2}{36}$. Allora $P(L = m) = \frac{(7 - m)^2 - (6 - m)^2}{36} = \frac{13 - 2m}{36}$: le probabilità sono $\frac{11}{36}, \frac{9}{36}, \frac{7}{36}, \frac{5}{36}, \frac{3}{36}$ e $\frac{1}{36}$.
:::

::: answer chk:rvr-expected
1. $E(N) = 0 \cdot \frac{25}{36} + 1 \cdot \frac{10}{36} + 2 \cdot \frac{1}{36} = \frac{12}{36} = \frac{1}{3}$.
2. $E(X) = -2 \cdot 0.5 + 0 \cdot 0.3 + 5 \cdot 0.2 = 0$, e $E(4X - 1) = 4 \cdot 0 - 1 = -1$.
3. La vincita attesa è $100 \cdot 0.01 + 10 \cdot 0.05 = 1.5$, quindi il guadagno atteso è $1.5 - 2 = -0.5$.
4. $E(A) = \frac{0 \cdot 1128 + 1 \cdot 192 + 2 \cdot 6}{1326} = \frac{204}{1326} = \frac{2}{13}$.
:::

::: answer chk:rvr-linearity
1. $4 \cdot 3.5 = 14$.
2. Ogni risposta è corretta con probabilità $\frac{1}{4}$, quindi il numero atteso è $20 \cdot \frac{1}{4} = 5$.
3. Ci sono 9 posizioni, dal secondo al decimo lancio. In ogni posizione, il lancio è diverso dal lancio precedente con probabilità $\frac{1}{2}$. Quindi il numero atteso di cambi è $9 \cdot \frac{1}{2} = 4.5$.
4. $\frac{265}{720} \approx 0.368$. Il numero atteso è 1, come nell'@ex:rvr-own-cards.
:::

::: answer chk:rvr-spread
1. La media è 3, e la distanza da 3 è sempre 2. Quindi la varianza è 4 e la deviazione standard è 2.
2. $E(N) = \frac{1}{3}$ e $E(N^2) = \frac{10 + 4}{36} = \frac{7}{18}$, quindi $\operatorname{Var}(N) = \frac{7}{18} - \frac{1}{9} = \frac{5}{18}$. Inoltre $N$ è la somma delle variabili indicatrici di un sei nel primo e nel secondo lancio. Sono indipendenti e ciascuna ha varianza $\frac{1}{6} \cdot \frac{5}{6} = \frac{5}{36}$. Quindi $\operatorname{Var}(N) = \frac{10}{36} = \frac{5}{18}$.
3. $E(Y) = 2 \cdot 10 - 5 = 15$, e $Y$ ha deviazione standard $2 \cdot 3 = 6$. $E(Z) = 100 - 10 = 90$, e $Z$ ha deviazione standard $|-1| \cdot 3 = 3$.
4. Non esiste una risposta unica corretta. I tre giochi hanno la stessa vincita attesa, quindi il valore atteso non aiuta a scegliere. Un giocatore che non vuole rischi sceglie il gioco A. Un giocatore che spera in una vincita grande sceglie il gioco C, accettando di non vincere niente 9 volte su 10.
:::

## Esercizi

::: solution exr:rvr-diff
Il numero di esiti è 6 per $D = 0$, 10 per $D = 1$, 8 per $D = 2$, 6 per $D = 3$, 4 per $D = 4$ e 2 per $D = 5$, su 36. Per esempio, $D = 5$ si verifica solo con $(1, 6)$ e $(6, 1)$. Quindi
$$ E(D) = \frac{0 \cdot 6 + 1 \cdot 10 + 2 \cdot 8 + 3 \cdot 6 + 4 \cdot 4 + 5 \cdot 2}{36} = \frac{70}{36} = \frac{35}{18} \approx 1.94. $$
:::

::: solution exr:rvr-missing
$p = 1 - 0.1 - 0.3 - 0.2 = 0.4$, e $P(X \ge 2) = 0.4 + 0.2 = 0.6$. Quindi $E(X) = 0.3 + 0.8 + 0.6 = 1.7$ e $E(X^2) = 0.3 + 1.6 + 1.8 = 3.7$. Quindi $\operatorname{Var}(X) = 3.7 - 1.7^2 = 3.7 - 2.89 = 0.81$, e la deviazione standard è $0.9$.
:::

::: solution exr:rvr-spinner
La vincita attesa è $1 \cdot \frac{1}{2} + 3 \cdot \frac{1}{3} + 12 \cdot \frac{1}{6} = 0.5 + 1 + 2 = 3.5$. Il guadagno è la vincita meno 4, quindi la sua media è $3.5 - 4 = -0.5$ per la @prop:rvr-linear. Un giocatore perde in media 0.5 per partita.
:::

::: solution exr:rvr-scale
$E(3X - 2) = 3 \cdot 4 - 2 = 10$ e $\operatorname{Var}(3X - 2) = 9 \cdot 9 = 81$, quindi la deviazione standard è 9. Per il @thm:rvr-shortcut, $E(X^2) = \operatorname{Var}(X) + E(X)^2 = 9 + 16 = 25$.
:::

::: solution exr:rvr-four-faces
La media è $\frac{1 + 2 + 3 + 4}{4} = 2.5$. $E(X^2) = \frac{1 + 4 + 9 + 16}{4} = 7.5$, quindi la varianza è $7.5 - 6.25 = 1.25$ e la deviazione standard è $\sqrt{1.25} \approx 1.12$.
:::

::: solution exr:rvr-red
Ci sono $5 \cdot 4 = 20$ coppie ordinate di palline. Due palline blu si presentano in $2 \cdot 1 = 2$ coppie, due palline rosse in $3 \cdot 2 = 6$ coppie, e una di ogni colore nelle restanti 12 coppie. Quindi $P(X = 0) = \frac{1}{10}$, $P(X = 1) = \frac{3}{5}$ e $P(X = 2) = \frac{3}{10}$, e $E(X) = \frac{3}{5} + 2 \cdot \frac{3}{10} = \frac{6}{5}$.

Con le variabili indicatrici: siano $A_1$ e $A_2$ gli eventi «la prima pallina è rossa» e «la seconda pallina è rossa». Allora $P(A_1) = \frac{3}{5}$ e anche $P(A_2) = \frac{3}{5}$, perché ogni pallina è seconda in tante coppie quante sono quelle in cui è prima. Quindi $E(X) = \frac{3}{5} + \frac{3}{5} = \frac{6}{5}$.
:::

::: solution exr:rvr-max-var
$E(M^2) = \frac{1 \cdot 1 + 4 \cdot 3 + 9 \cdot 5 + 16 \cdot 7 + 25 \cdot 9 + 36 \cdot 11}{36} = \frac{791}{36}$. Quindi
$$ \operatorname{Var}(M) = \frac{791}{36} - \left(\frac{161}{36}\right)^2 = \frac{28\,476 - 25\,921}{1296} = \frac{2555}{1296} \approx 1.97, $$
e la deviazione standard è circa 1.40.
:::

::: solution exr:rvr-insurance
Sia $I$ la variabile indicatrice di un pagamento. Il profitto è $50 - 2000 I$. La sua media è $50 - 2000 \cdot 0.02 = 10$. Per la @prop:rvr-var-linear la sua varianza è $2000^2 \cdot 0.02 \cdot 0.98 = 78\,400$, quindi la deviazione standard è 280. Per 1000 polizze indipendenti, la media del profitto totale è $1000 \cdot 10 = 10\,000$. La sua varianza è $1000 \cdot 78\,400$, quindi la deviazione standard è $280 \sqrt{1000} \approx 8854$. La media cresce di 1000 volte, ma la deviazione standard cresce solo di circa 32 volte.
:::

::: solution exr:rvr-same-mean
Per il gioco A, $E(A) = 10 \cdot \frac{1}{2} = 5$ e $E(A^2) = 100 \cdot \frac{1}{2} = 50$, quindi $\operatorname{Var}(A) = 25$ e la deviazione standard è 5. Per il gioco B, $E(B) = 100 \cdot \frac{1}{20} = 5$ e $E(B^2) = 10\,000 \cdot \frac{1}{20} = 500$, quindi $\operatorname{Var}(B) = 475$ e la deviazione standard è circa 21.8. Il gioco B è più di quattro volte più disperso.
:::

::: solution exr:rvr-heads-pairs
Per $k = 2, \dots, 10$, sia $A_k$ l'evento «nei lanci $k - 1$ e $k$ esce testa». Allora $P(A_k) = \frac{1}{4}$. Il numero di posizioni è $I_{A_2} + \dots + I_{A_{10}}$, quindi la sua media è $9 \cdot \frac{1}{4} = 2.25$. Gli eventi si sovrappongono, per esempio in TTT, ma alla linearità questo non importa.
:::

::: solution exr:rvr-birthday
Ci sono $\binom{23}{2} = 253$ coppie di alunni. Ogni coppia ha lo stesso compleanno con probabilità $\frac{1}{365}$. Quindi il numero atteso di coppie è $\frac{253}{365} \approx 0.69$. Per il @thm:eql-birthday la probabilità di almeno una coppia è circa 0.51. La media è più grande della probabilità, perché alcune classi hanno due o più coppie.
:::

::: solution exr:rvr-bridge
Ciascuna delle 13 carte della mano è un asso con probabilità $\frac{4}{52}$, un cuore con probabilità $\frac{13}{52}$ e una figura con probabilità $\frac{12}{52}$. Quindi i numeri attesi sono $13 \cdot \frac{4}{52} = 1$ asso, $13 \cdot \frac{13}{52} = 3.25$ cuori e $13 \cdot \frac{12}{52} = 3$ figure.
:::

::: solution exr:rvr-boxes
Una data scatola è vuota quando nessuna delle 5 palline ci finisce dentro, con probabilità $\left(\frac{4}{5}\right)^5 = \frac{1024}{3125}$. Quindi il numero atteso di scatole vuote è $5 \cdot \frac{1024}{3125} = \frac{1024}{625} \approx 1.64$.
:::

::: hint exr:rvr-own-var
Scrivi $X = I_1 + \dots + I_n$ e sviluppa $X^2$. Un prodotto $I_i I_j$ con $i \ne j$ è la variabile indicatrice dell'evento «l'alunno $i$ e l'alunno $j$ ricevono la propria carta».
:::

::: solution exr:rvr-own-var
Sia $I_i$ la variabile indicatrice dell'evento «l'alunno $i$ riceve la propria carta». Allora
$$ X^2 = \sum_i I_i^2 + 2 \sum_{i < j} I_i I_j = X + 2 \sum_{i < j} I_i I_j, $$
poiché $I_i^2 = I_i$. Gli alunni $i$ e $j$ ricevono tutti e due la propria carta in $(n - 2)!$ delle $n!$ distribuzioni, quindi $E(I_i I_j) = \frac{1}{n(n - 1)}$. Ci sono $\binom{n}{2} = \frac{n(n - 1)}{2}$ coppie, quindi $E(X^2) = 1 + 2 \cdot \frac{n(n - 1)}{2} \cdot \frac{1}{n(n - 1)} = 2$. Per il @thm:rvr-shortcut, $\operatorname{Var}(X) = 2 - 1^2 = 1$. Per $n = 5$: $E(X^2) = \frac{45 \cdot 1 + 20 \cdot 4 + 10 \cdot 9 + 0 \cdot 16 + 1 \cdot 25}{120} = \frac{240}{120} = 2$.
:::

::: hint exr:rvr-best-guess
Scrivi $X - c = (X - m) + (m - c)$ con $m = E(X)$, e sviluppa il quadrato.
:::

::: solution exr:rvr-best-guess
Sia $m = E(X)$. Allora $(X - c)^2 = (X - m)^2 + 2(m - c)(X - m) + (m - c)^2$. La media di $X - m$ è 0, quindi la media del termine centrale è 0. Quindi $E\big((X - c)^2\big) = \operatorname{Var}(X) + (m - c)^2$. Il primo termine non dipende da $c$, e il secondo è minimo, 0, per $c = m$. Quindi la media $E(X)$ è il numero con la minima distanza quadratica media da $X$.
:::

::: hint exr:rvr-two-indicators
Usa l'ultima riga della dimostrazione del @thm:rvr-independent: fino a lì l'indipendenza non è ancora usata. Inoltre $I_A I_B = I_{A \cap B}$.
:::

::: solution exr:rvr-two-indicators
La dimostrazione del @thm:rvr-independent mostra, per tutte le variabili aleatorie $X$ e $Y$, che $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\big(E(XY) - E(X)E(Y)\big)$. Prendi $X = I_A$ e $Y = I_B$. Allora $\operatorname{Var}(I_A) = p(1 - p)$ e $\operatorname{Var}(I_B) = q(1 - q)$. Il prodotto $I_A I_B$ vale 1 esattamente quando si verificano tutti e due gli eventi, quindi $I_A I_B = I_{A \cap B}$ e $E(I_A I_B) = P(A \cap B)$. Questo dà la regola. Per una moneta, $p = q = \frac{1}{2}$ e $P(A \cap B) = 0$, quindi la regola dà $\frac{1}{4} + \frac{1}{4} + 2\left(0 - \frac{1}{4}\right) = 0$. Questo è corretto, perché $I_A + I_B = 1$ per ogni esito.
:::

::: hint exr:rvr-records
Il numero in posizione $k$ è un record esattamente quando è il massimo dei primi $k$ numeri. Dimostra che questo ha probabilità $\frac{1}{k}$.
:::

::: solution exr:rvr-records
Sia $A_k$ l'evento «il numero in posizione $k$ è un record», cioè è il massimo dei primi $k$ numeri. Dividiamo le permutazioni in gruppi. Due permutazioni stanno nello stesso gruppo quando hanno lo stesso insieme di numeri nelle prime $k$ posizioni e gli stessi numeri nello stesso ordine dopo la posizione $k$. Ogni gruppo ha $k!$ permutazioni, una per ogni ordine dei primi $k$ numeri, e in $(k - 1)!$ di queste il massimo dei $k$ numeri è in posizione $k$. Quindi $P(A_k) = \frac{(k - 1)!}{k!} = \frac{1}{k}$. Il numero di record è $I_{A_1} + \dots + I_{A_n}$, e la sua media è $1 + \frac{1}{2} + \dots + \frac{1}{n}$.

Per $n = 3$, le permutazioni 123, 132, 213, 231, 312 e 321 hanno 3, 2, 2, 2, 1 e 1 record. La media è $\frac{11}{6}$, e $1 + \frac{1}{2} + \frac{1}{3} = \frac{11}{6}$.
:::

::: hint exr:rvr-chebyshev
Per (a), confronta $X$ con $a I_A$, dove $A$ è l'evento $X \ge a$, per ogni esito.
:::

::: solution exr:rvr-chebyshev
(a) Sia $A$ l'evento $X \ge a$. Per un esito in $A$, $X \ge a = a I_A$. Per un esito non in $A$, $X \ge 0 = a I_A$. Quindi $X \ge a I_A$ per ogni esito, e per il @thm:rvr-outcomes $E(X) \ge a E(I_A) = a P(X \ge a)$. Dividiamo per $a$.

(b) Sia $Y = \big(X - E(X)\big)^2$. Non assume valori negativi, e $E(Y) = \operatorname{Var}(X) = \sigma^2$. L'evento $|X - E(X)| \ge k\sigma$ è l'evento $Y \ge k^2 \sigma^2$. Per (a), la sua probabilità è al massimo $\frac{\sigma^2}{k^2 \sigma^2} = \frac{1}{k^2}$.

(c) $E(S) = 7$ e $\sigma = \sqrt{35/6} \approx 2.42$, quindi $2\sigma \approx 4.83$. L'evento $|S - 7| \ge 4.83$ è l'evento $S = 2$ oppure $S = 12$, con probabilità $\frac{2}{36} \approx 0.056$. La stima di (b) dà $\frac{1}{4}$. È giusta, ma qui è molto larga.
:::
