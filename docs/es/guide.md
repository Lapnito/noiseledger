# NoiseLedger: Spectrum Analyzer - guía

Mantenido por el desarrollador (lapnito.cz s.r.o.). Verificado con las tiendas el 2026-11-27.

Esta guía explica cómo medir un nivel de sonido, grabar durante la noche y exportar un informe con NoiseLedger.

## ¿Qué necesito para usar NoiseLedger?

Necesitas un iPhone o un teléfono Android con NoiseLedger instalado. La app usa el micrófono integrado del teléfono, así que necesita acceso al micrófono. No necesitas cuenta, suscripción ni conexión a internet.

## ¿Cómo mido el ruido que hay en una habitación?

1. Instala NoiseLedger desde la tienda de tu teléfono. Consulta [Disponibilidad](availability.md).
2. Abre la app y permite el acceso al micrófono.
3. Elige la ponderación de frecuencia: A, C o Z. El README del desarrollador recomienda la ponderación A para quejas por ruido, ruido en el trabajo y dudas sobre el sueño.
4. Elige la respuesta: FAST para ruidos repentinos, SLOW para sonidos constantes como la ventilación o el tráfico lejano.
5. Lee el valor de dB en directo junto con MIN, Leq y MAX.
6. Si aparece el aviso de saturación, el micrófono ha llegado a su límite.

## ¿Cómo consigo lecturas más parecidas a las de un sonómetro de verdad?

1. Ejecuta el asistente de calibración.
2. Ajusta hasta que la lectura coincida con la de un sonómetro de referencia.

En iPhone, la descripción del App Store indica perfiles de corrección integrados para unos 30 modelos de iPhone.

## ¿Cómo grabo el ruido durante la noche?

1. Inicia una grabación nocturna. La ficha de Google Play menciona un ajuste predefinido para noches tranquilas.
2. Configura el temporizador de parada automática si quieres que la grabación termine sola.
3. Después, busca la grabación en el historial del registro de ruido.

## ¿Cómo exporto un informe como prueba?

1. Abre la medición en el historial del registro de ruido.
2. Añade etiquetas, notas o marcadores para que el registro se entienda bien más adelante.
3. Exporta el informe PDF de varias páginas con el gráfico, las estadísticas y la tabla de superaciones del umbral.
4. O exporta CSV o PNG con el menú de compartir estándar del sistema.

## ¿Cómo compruebo la exposición al ruido en el trabajo?

1. Abre el dosímetro de ruido.
2. Elige la norma: NIOSH (85 dB, tasa de intercambio de 3 dB) u OSHA (90 dB, 5 dB).
3. Lee la dosis en directo en %, el TWA y el tiempo previsto hasta el límite diario.

Es una comprobación informal, no una medición de cumplimiento normativo. Consulta [Limitaciones](limitations.md).

## ¿Cómo borro mis datos?

Puedes borrar todos los datos en cualquier momento desde Ajustes, como indica la ficha de Google Play.

## ¿Cómo mido el ruido sin la app?

Usa un sonómetro calibrado de Clase 1 o Clase 2. La ficha de Google Play lo recomienda para mediciones legales, de cumplimiento normativo en el trabajo o críticas para la seguridad.
