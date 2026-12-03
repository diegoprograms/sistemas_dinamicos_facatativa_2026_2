# Marco teórico del subsistema de Producción

## Alcance

El subsistema estima cuántas toneladas de fríjol seco en grano se cosechan en
el territorio de estudio durante cada periodo. Facatativá, Cundinamarca, es el
punto de partida territorial del proyecto. Cada registro identifica el producto,
el territorio, el periodo y, cuando la fuente lo permite, el lote, el ciclo y la
especie. Una serie agregada de fríjol no se puede atribuir a una especie o
variedad específica sin respaldo de la fuente.

## Área cosechada, rendimiento y producción

Para un lote y ciclo $i$ con cosecha asignada al periodo $t$, el modelo
contable es:

$$
Q_{i,t}=A^{\mathrm{cosechada}}_{i,t}\,Y_{i,t},
\qquad
Q_t=\sum_i Q_{i,t}
$$

| Símbolo | Variable | Unidad |
| --- | --- | --- |
| $A^{\mathrm{cosechada}}_{i,t}$ | Área efectivamente cosechada | ha |
| $Y_{i,t}$ | Rendimiento de grano seco por hectárea cosechada | t/ha |
| $Q_{i,t}$ | Masa de grano seco cosechada en el lote y ciclo durante el periodo | t |
| $Q_t$ | Producción territorial de grano seco durante el periodo | t |

La estimación utiliza el área cosechada. La diferencia con el área sembrada
permite identificar superficie que no llegó a cosecha cuando ambas coberturas
corresponden a la misma cohorte. Si se dispone de masa pesada directamente, se
conserva como dato observado y el producto de área y rendimiento sirve como
control de consistencia. Si el rendimiento se obtuvo de esa misma masa, la
comparación verifica el cálculo y las unidades, pero no constituye validación
independiente.

Para agregar rendimientos se divide la masa total por el área total cosechada
cuando esta es positiva. Se excluyen duplicados y se registran los faltantes
como tales. En lotes con cosechas parciales, se asigna la masa de cada entrega
a su periodo y se evita contar la misma superficie varias veces en el
rendimiento del ciclo. Deben documentarse la presentación del producto y la
base de humedad antes de comparar o combinar masas de distintas fuentes.

## Fenología y calendario de cosecha

La fenología describe la secuencia temporal de etapas del cultivo. Para el
fríjol voluble de la especie *Phaseolus vulgaris*, AGROSAVIA distingue fases
vegetativa y reproductiva, con eventos como emergencia, floración, formación y
llenado de vainas y madurez fisiológica. Este esquema orienta la lectura de los
registros de campo. Su uso con otra especie de *Phaseolus* requiere revisar que
los criterios de identificación correspondan al material observado.

El registro fenológico permite estudiar el desfase entre siembra y cosecha.
Si se conocen ambas fechas, la duración del ciclo se estima por su diferencia.
Si una etapa se detecta entre dos visitas, su inicio se reporta como un
intervalo cuando la observación anterior permite acotarlo. La madurez
fisiológica, la cosecha y el secado pueden ocurrir en fechas distintas. Para
asignar producción observada al periodo se emplea la fecha de cosecha y se
documenta la condición del grano al pesarlo. En una etapa posterior, las
observaciones fenológicas y climáticas podrán servir para estimar una ventana
de cosecha. Estimar toneladas también requerirá información de área y rendimiento.

## Producción e inventario

$Q_t$ es una cantidad acumulada dentro del periodo. Si el motor requiere una
tasa media de producción, se utiliza $Q_t/\Delta t$, con la unidad temporal
correspondiente. La producción se incorpora al balance como entrada cuando
ingresa al inventario definido para el estudio. Si una parte se destina a
semilla, venta fuera del territorio u otro uso antes de ese ingreso, su
tratamiento depende del límite del inventario y deberá registrarse una sola vez
en el balance. La existencia al cierre también depende del inventario inicial
y de los flujos de intercambio, consumo y pérdidas.

## Fuentes y alcance de la validación

- **Registros propios de campo.** Fuente para fechar etapas y, cuando se
  disponga de registros de cosecha, estimar masa y rendimiento por lote. La
  [documentación de variables](../../docs/variables.md) registra fenología como
  el conjunto de datos disponible reportado por el equipo.
- **UPRA, Evaluaciones Agropecuarias Municipales (EVA).** Referencia para
  contrastar área, rendimiento y producción a escala municipal una vez
  homologados cultivo, presentación, periodo y unidades. Un agregado semestral
  no permite reconstruir cosechas mensuales por sí solo. [EVA 2025](https://upra.gov.co/es-co/eva/eva-2025)
- **AGROSAVIA, Modelo productivo de fríjol voluble.** Referencia para describir
  las etapas observables de *Phaseolus vulgaris*. [Taxonomía y fenología](https://www.agrosavia.co/media/oocfvtlj/generalidades-del-cultivo_-taxonomi-a-y-fenologi-a.pdf#page=1)

Este marco documenta la formulación inicial y los datos requeridos. La
implementación y la evaluación del modelo de producción quedan pendientes.
