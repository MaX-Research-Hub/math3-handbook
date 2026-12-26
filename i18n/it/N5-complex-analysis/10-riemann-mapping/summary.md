---
title: Riepilogo
source: content/N5-complex-analysis/10-riemann-mapping/summary.md
source_hash: "db9f9786"
translator: agent
reviewed_by: ""
---

- Un'esaustione di una regione $U$ con compatti definisce su $C(U)$ una metrica la cui convergenza è la convergenza localmente uniforme (@def:rmt-exhaustion, @prop:rmt-metric). Lo spazio è completo e $H(U)$ vi è chiuso (@thm:rmt-complete).
- Una famiglia è localmente limitata se è limitata su ogni compatto, e normale se ogni successione contiene una sottosuccessione convergente localmente uniformemente (@def:rmt-locally-bounded, @def:rmt-normal-family). Per le stime di Cauchy una famiglia localmente limitata è equicontinua su insiemi compatti (@prop:rmt-equicontinuous).
- Teorema di Montel: una famiglia localmente limitata in $H(U)$ è normale (@thm:rmt-montel). Vale anche il viceversa.
- Su una regione semplicemente connessa una funzione iniettiva priva di zeri ammette una radice quadrata iniettiva la cui immagine non contiene l'opposto di alcun suo punto (@prop:rmt-square-root). I limiti localmente uniformi di applicazioni iniettive sono iniettivi o costanti (@thm:rmt-injective-limit).
- Teorema di rappresentazione conforme di Riemann: una regione semplicemente connessa $U \ne \mathbb{C}$ ammette esattamente un'applicazione conforme su $\mathbb{D}$ tale che $f(a) = 0$ e $f'(a) > 0$ (@thm:rmt-riemann-mapping, @thm:rmt-uniqueness). Esistono quindi due classi di regioni semplicemente connesse (@cor:rmt-two-classes).
- La dimostrazione prende l'applicazione iniettiva nel disco con $|f'(a)|$ più grande. Esiste per il teorema di Montel ed è suriettiva, poiché una radice quadrata e due applicazioni del disco renderebbero $|f'(a)|$ più grande (@prop:rmt-extremal, @prop:rmt-onto, @eq:rmt-koebe-derivative).
- Per una regione queste condizioni coincidono (@thm:rmt-simply-connected). La regione è semplicemente connessa; l'indice di ogni curva chiusa rispetto a ogni punto esterno è $0$; ogni funzione olomorfa ammette una primitiva; ogni funzione priva di zeri ammette un logaritmo o una radice quadrata.
- L'applicazione di una regione di Jordan si estende a un omeomorfismo delle chiusure (@thm:rmt-caratheodory). La funzione di Koebe manda $\mathbb{D}$ su $\mathbb{C} \setminus (-\infty, -\frac14]$ (@def:rmt-koebe-function). Ogni immagine univalente normalizzata contiene $D(0, \frac14)$ (@thm:rmt-koebe-quarter). Quindi il raggio conforme è compreso tra $d$ e $4d$ (@cor:rmt-conformal-radius).
- L'iterazione di Koebe ripete il passo della radice quadrata nel punto del bordo più vicino. Converge all'applicazione di Riemann e il lemma di Schwarz fornisce stime bilatere per $f'(a)$ a ogni passo (@alg:rmt-koebe, @prop:rmt-koebe-bracket, @thm:rmt-koebe-converges).
