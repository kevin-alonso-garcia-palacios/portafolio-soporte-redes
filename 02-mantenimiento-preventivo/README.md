# Proyecto 02: Mantenimiento preventivo

**Contexto:** mantenimiento preventivo de una laptop HP Victus 15 cuyo procesador llegaba a su límite de temperatura en pruebas de estrés. Al abrir el equipo se encontró polvo en los ventiladores y pelusa compactada en las aletas del disipador. Es el procedimiento que se aplica cuando un usuario reporta calentamiento, ruido de ventiladores o pérdida de rendimiento.

**Herramientas:** HWiNFO64 · OCCT · destornillador de precisión · brocha, hisopos y alcohol isopropílico al 99 %

**Habilidades que demuestra:**
- Desmontaje de laptop con precauciones eléctricas y de datos (batería desconectada, clave de BitLocker verificada)
- Limpieza del sistema de refrigeración sin retirar el disipador
- Lectura de límites del procesador en HWiNFO64: temperatura (Thermal Limit) frente a potencia (STAPM, PPT)
- Pruebas de estrés controladas con OCCT
- Interpretación honesta de resultados: distinguir lo que los datos demuestran de lo que no
- Protección de datos sensibles en evidencias (números de serie, códigos QR, dirección MAC)

## Resultado

| Medición | Tctl máx. | Tctl prom. | Potencia prom. | Factor limitante |
|---|---|---|---|---|
| Antes – carga | 100.1 °C | 99.7 °C | 41.1 W | Temperatura |
| Después – carga (5 min) | 88.6 °C | 76.4 °C | 24.1 W | Potencia |

Antes del mantenimiento, el procesador estaba limitado por temperatura (Thermal Limit 100.3 %). Después, el límite fue la potencia, sin llegar al límite térmico. Como la potencia fue distinta en cada prueba, la diferencia de temperatura no puede atribuirse solo a la limpieza.

## Problemas que encontré y cómo los resolví

- **Tornillos con la cabeza desgastada:** cambié de punta, presioné más de lo que giré y me detuve al primer resbalón. Los reinstalé con ajuste mínimo y quedó pendiente su reemplazo.
- **Aviso CMOS Reset (502) al encender:** este equipo no tiene pila CMOS aparte; al desconectar la batería se perdió la configuración del BIOS. Era un comportamiento esperado, no una falla.
- **Ventiladores detenidos después del armado:** en reposo se apagan para ahorrar energía. Lo confirmé con carga: los dos arrancaron al subir la temperatura.

## Qué mejoraría

- Registrar la temperatura ambiente y la potencia del CPU **antes** de cualquier mantenimiento, para que la comparación sea válida.
- Usar puntas de mejor calidad y tener un kit de tornillos M2 de repuesto.
- Tomar las fotos de antes y después desde la misma posición.

## Informe completo

[Informe IT-2026-001 (PDF)](Informe-IT-2026-001-mantenimiento.pdf)
