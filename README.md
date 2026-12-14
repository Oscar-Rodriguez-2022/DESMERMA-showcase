# DESMERMA

**App Android de inventario y control de mermas para bodegas peruanas.**
Proyecto universitario · Universidad Privada del Norte (UPN) · Desarrollo de Aplicaciones Móviles · 2026 · versión 1.2.0

**En resumen:** kardex trazable sin edición manual de stock, lotes con regla FEFO, indicador de merma frente a una meta y un asistente con Gemini con validación de cifras · Kotlin · Jetpack Compose · Room · Firebase

> Este repositorio es una vitrina del proyecto: el código fuente es privado. Las capturas usan una bodega de demostración con datos ficticios.

## Capturas

| Kardex e inventario | Indicador de merma | Asistente con Gemini |
|---|---|---|
| <img src="DESMERMA_1_kardex.png" alt="Kardex de movimientos con entradas, salidas y merma" width="260"> | <img src="DESMERMA_2_indicador_merma.png" alt="Reportes con la merma del mes frente a la meta" width="260"> | <img src="DESMERMA_3_asistente_gemini.png" alt="Consejo del mes generado con IA" width="260"> |

## El problema

En la bodega que visitamos en Lima, el inventario se llevaba a mano en un cuaderno. Sin un registro no se sabe cuánto se perdió en el mes, por qué ni qué está por vencer. El proyecto se alinea con el ODS 12 (producción y consumo responsables).

## Qué hace

- **Kardex trazable:** el stock no se edita a mano; se calcula desde el historial de movimientos, y cada uno guarda quién, cuándo y por qué. Solo una toma de inventario lo corrige, y queda registrada.
- **Lotes y vencimientos:** salida por regla FEFO (sale primero lo que vence antes), bloqueo de la venta de lotes vencidos y alertas de vencimiento próximo.
- **Indicador de merma:** valor en soles, tasa frente a una meta que fija la bodega y motivo de cada pérdida.
- **Seis módulos configurables (64 combinaciones):** venta de alcohol, envases retornables, control de vencimientos, precio por mayor, gastos operativos y varios usuarios, según el giro de cada bodega.
- **Roles:** propietaria y empleado. El empleado no ve las tarjetas de dinero del Panel, los reportes, los totales en soles del kardex ni el margen.
- **Funciona sin conexión:** el inventario vive en el teléfono. A la nube suben el perfil de la bodega, sus miembros y un respaldo mensual de indicadores.

## Asistente con IA

Un asistente para la propietaria con tres funciones: consejero contra la merma, analista de los datos de la bodega y ayuda de uso. Es de solo lectura: no registra ni modifica nada.

- **La app calcula, la IA redacta:** la app calcula los indicadores y Gemini solo redacta a partir de ellos.
- **Validador:** descarta cualquier cifra, sigla o función que la app no haya calculado; si no queda nada válido, responde un consejero local sin IA.
- **Privacidad:** pide consentimiento y oculta correos, números de celular, DNI y RUC antes de enviar datos.
- **Seguridad:** las llamadas a Gemini pasan por Firebase AI Logic, protegidas con App Check.
- **Latencia:** bajar el nivel de razonamiento del modelo redujo la latencia media de 20.1 s a 5.9 s en pruebas controladas.

En la versión de entrega (APK) la IA en línea está desactivada, porque requiere Play Integrity y una cuenta de Google Play Console; ahí el asistente responde con su consejero local.

## Tecnología

- **App:** Kotlin, Jetpack Compose, Material 3, arquitectura MVVM
- **Datos locales:** Room, DataStore
- **Nube:** Firebase (Authentication, Cloud Firestore, Hosting, AI Logic, App Check)
- **IA:** Gemini
- **Otros:** Retrofit (pedidos por API REST), Google Maps
- **Desarrollo:** asistido con IA (Claude Code), con especificaciones por etapas y criterios de aceptación verificables

## Calidad

- 877 pruebas unitarias y 598 pruebas instrumentadas (597 aprobadas y 1 omitida por depender del entorno).
- Pruebas que recorren las 64 combinaciones de módulos con ambos roles.
- Publicación interna en Google Play simulada con el paquete firmado (AAB), instalado con bundletool.

## Autoría

Proyecto del curso Desarrollo de Aplicaciones Móviles (UPN, 2026), en equipo de 4 integrantes.
Oscar Rodriguez Chacara: líder técnico (arquitectura, desarrollo y pruebas).

**Contacto:** odrcha2004@gmail.com · [LinkedIn](https://linkedin.com/in/oscar-chacara)
