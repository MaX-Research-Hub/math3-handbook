---
title: Esercizi
source: content/S21-counting-and-probability/10-bayes-rule/exercises.md
source_hash: "8ac2c332"
translator: agent
reviewed_by: ""
---

::: exercise exr:bay-table {level=1}
Una malattia ha una prevalenza del 2%. Un test per questa malattia ha sensibilità 95% e specificità 90%. Costruisci la tabella di 10 000 persone, e trova $P(I \mid T)$ e $P(I \mid T^{c})$.
:::

::: exercise exr:bay-formula {level=1}
$P(A) = 0.3$, $P(B \mid A) = 0.6$ e $P(B \mid A^{c}) = 0.2$. Trova $P(B)$, $P(A \mid B)$ e $P(A \mid B^{c})$.
:::

::: exercise exr:bay-words {level=1}
Un rapporto dice: «Il test di screening individua l'85% dei tumori. Tra le persone senza tumore, il 92% ottiene un risultato negativo. Tra le persone sottoposte a screening, circa 3 su 1000 hanno un tumore.» Trova la sensibilità, la specificità e la prevalenza. Poi trova la probabilità di avere un tumore dopo un risultato positivo.
:::

::: exercise exr:bay-odds-convert {level=1}
Trasforma le probabilità $\frac{1}{2}$, $\frac{3}{4}$ e $0.01$ in quote. Trasforma le quote 1 a 4 e 5 a 2 in probabilità.
:::

::: exercise exr:bay-bags {level=1}
Il sacchetto A contiene 3 gettoni rossi e 2 blu, e il sacchetto B contiene 1 gettone rosso e 4 blu. Una moneta equilibrata sceglie il sacchetto, e si estrae a caso un suo gettone. Il gettone è rosso. Trova la probabilità che sia venuto dal sacchetto A.
:::

::: exercise exr:bay-forecast {level=1}
In una città, piove il 20% dei giorni. La previsione dice «pioggia» nel 90% dei giorni con pioggia e nel 10% dei giorni senza pioggia. Oggi la previsione dice «pioggia». Trova la probabilità di pioggia.
:::

::: exercise exr:bay-machines {level=2}
Tre macchine producono il 25%, il 35% e il 40% delle viti in una fabbrica. Delle loro viti, il 5%, il 4% e il 2% sono difettose. Una vite è difettosa. Trova la probabilità che sia stata prodotta da ciascuna macchina.
:::

::: exercise exr:bay-clinic {level=2}
Usa il test con sensibilità 90% e specificità 95%. (a) In un gruppo con prevalenza dell'1%, quante persone su 10 000 hanno un risultato negativo ma sono malate? (b) In una clinica, la prevalenza è del 30%. Trova $P(I \mid T)$ e $P(I \mid T^{c})$ lì.
:::

::: exercise exr:bay-rare {level=2}
Una malattia colpisce 1 persona su 10 000. Un test ha sensibilità 99% e specificità 99%. Dimostra che la probabilità della malattia dopo un risultato positivo è esattamente $\frac{1}{102}$.
:::

::: exercise exr:bay-taxi {level=2}
In una città, l'85% dei taxi è verde e il 15% è blu. Di notte un taxi ha urtato un'auto. Un testimone dice che il taxi era blu. In alcune prove fatte di notte, il testimone indica il colore giusto l'80% delle volte. Trova la probabilità che il taxi fosse blu.
:::

::: exercise exr:bay-what-specificity {level=2}
La prevalenza è dell'1%. (a) Dimostra che con specificità 95%, nessuna sensibilità dà $P(I \mid T) \ge \frac{1}{2}$. (b) Con sensibilità 90%, quale specificità dà $P(I \mid T) \ge \frac{1}{2}$?
:::

::: exercise exr:bay-plus-minus {level=2}
Un test ha sensibilità 80% e specificità 90%, e la prevalenza è del 5%. Una persona ha un primo risultato positivo e un secondo risultato negativo, e i due risultati sono indipendenti per ogni persona malata e per ogni persona sana. Usa la quota per trovare la probabilità della malattia.
:::

::: exercise exr:bay-four-doors {level=2}
Un gioco ha quattro porte, con un'auto dietro una e capre dietro le altre. Scegli la porta 1. Il conduttore sa dove si trova l'auto, e apre due delle altre porte, sempre con capre dietro. Poi ti offre di passare all'ultima porta chiusa. Trova la probabilità di vincere l'auto se cambi.
:::

::: exercise exr:bay-raise {level=3}
Sia $A_1, \dots, A_k$ una partizione con $P(A_i) > 0$ per ogni $i$, e sia $P(B) > 0$. (a) Dimostra che le $k$ risposte del @thm:bay-general hanno somma 1. (b) Dimostra che $P(A_j \mid B) > P(A_j)$ esattamente quando $P(B \mid A_j) > P(B)$.
:::

::: exercise exr:bay-order {level=3}
Due test hanno i rapporti di verosimiglianza $L_1$ e $L_2$ per un risultato positivo, e i loro risultati sono indipendenti per ogni persona malata e per ogni persona sana. Dimostra che due risultati positivi danno la stessa probabilità della malattia in qualunque ordine. Poi dimostra che la coppia di risultati ha rapporto di verosimiglianza $L_1 L_2$.
:::

::: exercise exr:bay-random-host {level=3}
Nel gioco delle tre porte, il conduttore non sa dove si trova l'auto. Scegli la porta 1, e lui apre la porta 2 o la porta 3 a caso. Sia $G$ l'evento «apre la porta 3 e c'è una capra dietro». Trova $P(G \mid C_i)$ per $i = 1, 2, 3$, e dimostra che $P(C_1 \mid G) = P(C_2 \mid G) = \frac{1}{2}$.
:::

::: exercise exr:bay-blood {level=3}
Nel @pit:cnd-prosecutor, una città ha 200 000 abitanti, ed esattamente uno di loro ha lasciato il sangue. Ognuno degli altri ha il gruppo sanguigno con probabilità $\frac{1}{1000}$, in modo indipendente. La polizia sceglie un uomo solo perché ha quel gruppo. Spiega perché la probabilità che lui abbia lasciato il sangue è circa $\frac{1}{201}$.
:::

::: exercise exr:bay-many-tests {level=4}
Usa il test con sensibilità 90% e specificità 95%, e la prevalenza dell'1%. I risultati sono indipendenti per ogni persona malata e per ogni persona sana. (a) Trova il numero minimo di risultati positivi che rende la probabilità della malattia almeno 0.999. (b) Sia un test con rapporto di verosimiglianza $L > 1$ per un risultato positivo. Dimostra che dopo $n$ risultati positivi la probabilità della malattia tende a 1 al crescere di $n$. (c) Una persona ha $k$ risultati positivi e $m$ risultati negativi. Scrivi la quota della malattia con i due rapporti di verosimiglianza.
:::

## Parliamone

1. Una città prevede di testare ogni adulto per una malattia rara. Un medico dice che è meglio testare solo le persone con sintomi della malattia. Usa la prevalenza per spiegare il punto di vista del medico. Che cosa può comunque dare uno screening di tutti?
2. Una pubblicità dice: «Il nostro test è affidabile al 99%». Che cosa devi chiedere prima di credere che un risultato positivo significhi 99%?
3. In un tribunale, un perito dice che la probabilità di una corrispondenza del sangue per caso è 1 su un milione. Che cos'altro deve sapere il tribunale prima di poter dire quanto è probabile che l'imputato sia colpevole?
4. Progetto. Gioca al gioco delle tre porte 30 volte con un amico come conduttore, usando tre carte per le porte. In 15 partite mantieni la tua prima scelta, e in 15 partite cambia. Conta le vittorie. Metti insieme i tuoi risultati con quelli della classe, e confronta le frequenze delle vittorie con $\frac{1}{3}$ e $\frac{2}{3}$.
