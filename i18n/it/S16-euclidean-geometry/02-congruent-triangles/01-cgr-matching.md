---
title: La congruenza è una corrispondenza
source: content/S16-euclidean-geometry/02-congruent-triangles/01-cgr-matching.md
source_hash: "c228bc70"
translator: agent
reviewed_by: ""
---

In S12 due figure erano congruenti quando un movimento del piano, una traslazione, una simmetria assiale o una rotazione, portava una sull'altra. I nostri assiomi non dicono nulla sui movimenti. Parlano solo di punti, rette, lunghezze e angoli. Abbiamo quindi bisogno di una definizione di triangoli congruenti che usi solo lunghezze e angoli.

Quando un movimento porta un triangolo $ABC$ su un triangolo $DEF$, porta ogni vertice in un vertice. Se porta $A$ in $D$, $B$ in $E$ e $C$ in $F$, allora porta il lato $AB$ sul lato $DE$, e l'angolo in $A$ sull'angolo in $D$. Il movimento mette in corrispondenza le sei parti di un triangolo con le sei parti dell'altro, e ogni parte ha la stessa misura della parte abbinata. Prendiamo questo come definizione.

In questo capitolo $AB = DE$ significa che i segmenti $AB$ e $DE$ hanno la stessa lunghezza, e $\angle ABC = \angle DEF$ significa che i due angoli hanno la stessa misura. Quando nessun altro angolo ha lo stesso vertice, scriviamo $\angle A$ per l'angolo di un triangolo in $A$.

::: definition def:cgr-congruent (Triangoli congruenti)
Siano $ABC$ e $DEF$ due triangoli. Scriviamo $\triangle ABC \cong \triangle DEF$ quando la corrispondenza $A \to D$, $B \to E$, $C \to F$ rende uguali tutte e sei le coppie di parti corrispondenti:
$$ AB = DE, \quad BC = EF, \quad CA = FD, \qquad \angle A = \angle D, \quad \angle B = \angle E, \quad \angle C = \angle F. $$
Allora i triangoli sono congruenti, e due parti abbinate si dicono parti corrispondenti.
:::

Il simbolo $\cong$ si legge «è congruente a». L'enunciato $\triangle ABC \cong \triangle DEF$ è più di «i due triangoli sono congruenti». L'ordine delle lettere dà la corrispondenza: la prima lettera va con la prima, la seconda con la seconda e la terza con la terza.

::: example ex:cgr-read-parts
Supponi che $\triangle PQR \cong \triangle KLM$. La corrispondenza è $P \to K$, $Q \to L$, $R \to M$. Leggi i lati dalle coppie di lettere nelle stesse posizioni: $PQ = KL$, $QR = LM$ e $PR = KM$. Leggi gli angoli dalle singole lettere: $\angle P = \angle K$, $\angle Q = \angle L$ e $\angle R = \angle M$. Non hai bisogno di una figura. I nomi contengono tutti e sei i fatti.
:::

In una figura, i lati uguali portano lo stesso numero di tacche, e gli angoli uguali lo stesso numero di archi. La @fig:cgr-matching mostra due triangoli segnati in questo modo. Il secondo triangolo è capovolto, quindi la corrispondenza non è facile da vedere.

::: figure fig:cgr-matching {fig=s16-cgr-matching width=0.83}
Due triangoli congruenti. I lati con lo stesso numero di tacche sono uguali, e gli angoli con lo stesso numero di archi sono uguali. Gli angoli in $C$ e $P$ non hanno segni, ma sono uguali anche loro.
:::

::: example ex:cgr-find-order
Trova la corrispondenza nella @fig:cgr-matching. L'angolo in $A$ ha un arco, e lo ha anche l'angolo in $Q$, quindi $A \to Q$. L'angolo in $B$ ha due archi, come l'angolo in $R$, quindi $B \to R$. Restano gli ultimi due vertici: $C \to P$. Scriviamo quindi $\triangle ABC \cong \triangle QRP$. Controlla un lato: $AB$ ha una tacca, e $QR$ ha una tacca. L'enunciato $\triangle ABC \cong \triangle PQR$ affermerebbe $AB = PQ$, il che è falso nella figura.
:::

::: pitfall pit:cgr-letter-order (Lettere in ordine sbagliato)
Gli enunciati $\triangle ABC \cong \triangle QRP$ e $\triangle ABC \cong \triangle PQR$ dicono cose diverse. Solo uno dei due è vero per la @fig:cgr-matching. Una congruenza scritta con le lettere in ordine sbagliato dà parti corrispondenti sbagliate in ogni passo successivo. Trova prima la corrispondenza, dai segni o dai motivi, e poi scrivi le lettere in quell'ordine.
:::

Puoi elencare i vertici di entrambi i triangoli in un altro ordine, purché le coppie restino insieme. La corrispondenza $A \to Q$, $B \to R$, $C \to P$ si può scrivere anche come $\triangle BCA \cong \triangle RPQ$ oppure come $\triangle QRP \cong \triangle ABC$. L'osservazione seguente raccoglie questi fatti.

::: remark rem:cgr-rules
Dalla definizione seguono tre regole, perché valgono per i numeri uguali.

1. Ogni triangolo è congruente a sé stesso: $\triangle ABC \cong \triangle ABC$.
2. Se $\triangle ABC \cong \triangle DEF$, allora $\triangle DEF \cong \triangle ABC$.
3. Se $\triangle ABC \cong \triangle DEF$ e $\triangle DEF \cong \triangle GHI$, allora $\triangle ABC \cong \triangle GHI$.

Per la regola 3, $AB = DE$ e $DE = GH$ danno $AB = GH$, e lo stesso vale per le altre cinque parti.
:::

Per dimostrare che due triangoli sono congruenti dalla definizione, dobbiamo controllare sei uguaglianze. È molto lavoro. Il resto del capitolo mostra che tre uguaglianze bastano, se sono quelle giuste. Questi sono i criteri LAL, ALA e LLL.

::: check chk:cgr-matching
1. Supponi che $\triangle XYZ \cong \triangle UVW$. Quale lato è uguale a $YZ$? Quale angolo è uguale a $\angle W$?
2. $\triangle ABC \cong \triangle QRP$ dice la stessa cosa di $\triangle BAC \cong \triangle RQP$?
3. $\triangle ABC \cong \triangle QRP$ dice la stessa cosa di $\triangle CAB \cong \triangle QRP$?
:::
