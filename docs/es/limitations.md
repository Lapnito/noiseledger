# NoiseLedger: Spectrum Analyzer - limitaciones

Mantenido por el desarrollador (lapnito.cz s.r.o.). Verificado con las tiendas el 2026-11-27.

NoiseLedger es una app para el teléfono que estima el nivel de sonido con el micrófono integrado. No es un instrumento de medida certificado.

## ¿Qué precisión tiene NoiseLedger?

Las lecturas de NoiseLedger son aproximadas y varían de un dispositivo a otro, porque la app usa el micrófono integrado del teléfono. La ficha de Google Play recomienda usar el asistente de calibración para mejorarlas. La nota sobre precisión de esa ficha dice: "This is a useful indicator, not a certified instrument." (es un indicador útil, no un instrumento certificado).

## ¿Puedo usar NoiseLedger para mediciones legales o de cumplimiento normativo en el trabajo?

No. Para mediciones legales, de cumplimiento normativo en el trabajo o críticas para la seguridad, usa un sonómetro calibrado de Clase 1 o Clase 2. Esta advertencia figura en la ficha de Google Play y también se aplica al dosímetro de ruido. El README del desarrollador añade que a veces se acepta una exportación como prueba informal, pero que los trámites legales o regulatorios formales requieren un sonómetro calibrado de Clase 1 o Clase 2.

## ¿Cuándo no son fiables las lecturas de NoiseLedger?

NoiseLedger es menos fiable en los extremos silencioso y ruidoso del rango. El README del desarrollador, escrito para iPhone, da estos límites:

- Por debajo de unos 30 dB, domina el ruido propio del micrófono. Una habitación en silencio puede marcar unos 35 dB.
- Por encima de unos 110 dB, el micrófono se satura. La detección de saturación de la app te avisa cuando ocurre.
- Entre 40 y 95 dB, el README indica lecturas con un margen de 2 a 3 dB después de calibrar.

Las fichas de las tiendas no dan cifras de precisión. Toma las cifras del README como orientación del desarrollador, no como una especificación certificada.

## ¿NoiseLedger graba audio?

No. NoiseLedger analiza el audio en directo y nunca lo graba, lo guarda ni lo sube. No puedes volver a escuchar el sonido de un suceso. Un informe muestra niveles y horas, no qué era el ruido.

## ¿NoiseLedger se sincroniza entre dispositivos?

No. NoiseLedger no tiene cuenta ni nube, así que las mediciones se quedan en un solo dispositivo. Para mover datos, se exportan en PDF, CSV o PNG.

## ¿Qué datos no indican las tiendas?

- Versión mínima de Android: no se indica en la ficha de la tienda
- Tamaño de descarga: no se indica en la ficha de la tienda

## ¿Cuándo conviene usar otra herramienta?

Elige un sonómetro calibrado de Clase 1 o Clase 2 cuando una medición tenga que valer en un contexto legal, regulatorio o de seguridad.
