---
title: Riepilogo
source: content/F6-category-theory/12-sheaves/summary.md
source_hash: "74037f80"
translator: agent
reviewed_by: ""
---

- Un prefascio su uno spazio $X$ è un funtore sull'opposto della categoria $\mathsf{Open}(X)$ degli aperti, con sezioni $F(U)$ e applicazioni di restrizione $s \mapsto s|_V$ (@def:shv-presheaf).
- Un fascio è un prefascio con località e incollamento per ogni ricoprimento (@def:shv-sheaf), cioè con un equalizzatore per ogni ricoprimento (@thm:shv-equalizer). Le applicazioni continue, le funzioni derivabili e le sezioni di un'applicazione formano fasci (@prop:shv-continuous). Le funzioni limitate e le costanti non lo formano, e il prefascio costante è un fascio esattamente quando gli aperti non vuoti sono connessi (@prop:shv-constant-connected).
- I fasci su uno spazio discreto sono famiglie di insiemi (@prop:shv-discrete), e i fasci sullo spazio di Sierpiński sono applicazioni di insiemi (@prop:shv-sierpinski). I fasci su uno spazio finito sono determinati dai loro valori sugli aperti minimi $U_x$ (@prop:shv-finite).
- la spiga $F_x$ è il colimite filtrante degli insiemi $F(U)$ sugli aperti attorno a $x$, e i suoi elementi sono germi (@def:shv-stalk). In un fascio, i germi determinano le sezioni (@prop:shv-germs-equal), e un morfismo di fasci è un isomorfismo esattamente quando lo è sulle spighe (@thm:shv-stalks-iso).
- Lo spazio étalé $\operatorname{Et}(F)$ è un omeomorfismo locale su $X$ (@def:shv-etale), e i fasci sono equivalenti agli omeomorfismi locali (@thm:shv-etale-equivalence). Il fascio costante $\underline{A}$ è formato dalle funzioni localmente costanti (@def:shv-constant), e l'elica sulla circonferenza dà un fascio localmente costante che non è costante.
- La fascificazione $F^{\#}$ è formato dalle sezioni continue di $\operatorname{Et}(F)$, conserva le spighe e rende i fasci una sottocategoria riflessiva (@thm:shv-sheafification). Trasforma $P_A$ in $\underline{A}$ (@prop:shv-constant).
- I fasci di gruppi abeliani formano una categoria abeliana, con i nuclei calcolati sezione per sezione e i conuclei ottenuti per fascificazione (@thm:shv-abelian). L'esponenziale è suriettivo sulle spighe ma non sulle sezioni globali (@prop:shv-exponential).
- Un'applicazione continua $f$ dà l'immagine diretta $f_\ast$ e la controimmagine $f^{-1}$ (@def:shv-images), con $f^{-1} \dashv f_\ast$ (@thm:shv-image-adjunction). Le sezioni globali, i fasci costanti, le spighe e i fasci grattacielo sono casi particolari.
- Il pacchetto `sheaf` verifica la condizione di fascio su tutte le ricoprimenti (@alg:shv-check) e calcola la fascificazione su spazi finiti (@alg:shv-sheafify).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathsf{Open}(X)$ | la categoria degli aperti di uno spazio $X$, con un morfismo da $U$ a $V$ quando $U$ è contenuto in $V$ | @sec:shv-presheaves |
| $s\vert_V$ | la restrizione di una sezione $s$ di un prefascio a un aperto $V$ | @sec:shv-presheaves |
| $\mathsf{PSh}(X)$ | la categoria dei prefasci di insiemi su uno spazio $X$ | @sec:shv-presheaves |
| $\mathsf{Sh}(X)$ | la categoria dei fasci di insiemi su uno spazio $X$ | @sec:shv-sheaves |
| $F_x$ | la spiga di un prefascio $F$ in un punto $x$, il colimite degli insiemi $F(U)$ sugli aperti $U$ che contengono $x$ | @sec:shv-stalks |
| $[s]_x$ | il germe in un punto $x$ di una sezione $s$ di un prefascio | @sec:shv-stalks |
| $\operatorname{Et}(F)$ | lo spazio étalé di un prefascio $F$, l'unione disgiunta dei sue spighe con la topologia indotta dalle sue sezioni | @sec:shv-etale |
| $F^{\#}$ | la fascificazione di un prefascio $F$ | @sec:shv-sheafification |
| $\underline{A}$ | il fascio costante di valore $A$, le funzioni localmente costanti a valori in $A$ | @sec:shv-etale |
| $x_\ast A$ | il fascio grattacielo in un punto $x$ di valore $A$ | @sec:shv-sheafification |
| $f_\ast F$ | l'immagine diretta di un fascio $F$ lungo un'applicazione continua $f$, con sezioni $F(f^{-1}(V))$ su $V$ | @sec:shv-images |
| $f^{-1} G$ | la controimmagine di un fascio $G$ lungo un'applicazione continua $f$ | @sec:shv-images |
