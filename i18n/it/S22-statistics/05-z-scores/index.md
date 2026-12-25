---
title: "Punteggi z e percentili"
source: content/S22-statistics/05-z-scores/index.md
source_hash: "e42f4842"
translator: agent
reviewed_by: ""
---

Lan ottiene 70 punti in matematica e 80 punti in inglese. Quale risultato è migliore? I numeri da soli non lo dicono. I due test hanno scale diverse e la classe è andata meglio in uno dei due. La @fig:zsc-opening mostra i punteggi dell'intera classe, una lista che abbiamo inventato per questo capitolo.

::: figure fig:zsc-opening {fig=s22-zsc-opening width=0.95}
I punteggi inventati di una classe di 20 alunni in due test. (a) Matematica: la media è 60 e la deviazione standard è 10. (b) Inglese: la media è 72 e la deviazione standard è 4. Il punteggio di Lan è il punto colorato in ciascun test.
:::

In matematica Lan è 10 punti sopra la media, cioè una deviazione standard. In inglese Lan è 8 punti sopra la media, cioè due deviazioni standard. Misurato in deviazioni standard, il risultato in inglese è migliore. Solo due alunni della classe hanno 80 o più in inglese, ma quattro hanno 70 o più in matematica. In questo capitolo trasformiamo ogni valore in un numero di deviazioni standard, il punteggio z. Con la curva normale del Capitolo 4, un punteggio z ci dice anche quale percentuale di una lista si trova sotto un valore.

::: note {for=teachers}
La Sezione 1 definisce il punteggio z e dimostra che i punteggi z di una lista hanno media 0 e deviazione standard 1. La Sezione 2 dimostra che cosa fa un cambio di unità a un punteggio z e confronta valori provenienti da due liste. La Sezione 3 trova le percentuali di una lista normale con $\Phi$. La Sezione 4 definisce ranghi percentile e percentili per dati e per una curva normale, e legge al contrario la tabella del Capitolo 4. Collega i quartili della curva normale ai diagrammi a scatola di S13. La Sezione 5 usa i quartili e il grafico dei percentili normali per stabilire se una lista è vicina alla normale. Gli studenti confondono spesso il rango percentile 80 con un punteggio dell'80%. Chiedi ogni volta: «L'80 per cento di che cosa?»
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare il punteggio z di un valore e tornare dal punteggio z al valore;
2. dimostrare che i punteggi z di una lista hanno media 0 e deviazione standard 1, e dire che cosa un cambio di unità fa loro;
3. confrontare valori provenienti da due liste con i loro punteggi z, e dire quando questo confronto è equo;
4. trovare la percentuale di una lista normale sotto, sopra o tra valori dati;
5. trovare ranghi percentile e percentili di dati e di una curva normale, e usare i quartili $\mu \pm 0.674\sigma$;
6. stabilire se una lista è vicina alla normale con i suoi quartili e con un grafico dei percentili normali.

## Che cosa ti serve

Dal Capitolo 3 ti servono la media $\bar{x}$ e la deviazione standard $\sigma$ di una lista, con il divisore $n$. Dal Capitolo 4 ti servono la funzione $\Phi$, la sua tabella e le sue regole (@def:nor-cdf, @prop:nor-rules), e le aree sotto una qualsiasi curva normale (@thm:nor-any). Da S13 ti servono i [[quartile|quartili]], lo [[interquartile-range|scarto interquartile]] e il [[box-plot|diagramma a scatola]]. Da S20 ti servono le regole per le somme (@prop:sig-constant, @prop:sig-factor, @prop:sig-add).
