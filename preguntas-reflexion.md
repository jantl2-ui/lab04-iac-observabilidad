# Preguntas del laboratorio IaC de observabilidad 

## 1. ¿Por qué necesitamos Loki además de Prometheus si ya tenemos /metrics?

Prometheus y Loki cumplen funciones diferentes dentro de una arquitectura de observabilidad. Prometheus está diseñado para almacenar y consultar **métricas numéricas en series temporales**, obtenidas generalmente desde un endpoint `/metrics`. Estas métricas permiten conocer el comportamiento general de un sistema, como el consumo de CPU, memoria, número de solicitudes o tiempos de respuesta.

Sin embargo, las métricas no contienen información detallada sobre eventos individuales. Por ejemplo, una métrica puede indicar que una aplicación tiene una tasa elevada de errores, pero no explica cuál fue el error específico, qué usuario estuvo involucrado o cuál fue el identificador de una operación concreta.

Para estos casos se utiliza Loki, cuyo objetivo es almacenar y consultar **logs**. Los logs contienen información detallada de los eventos que ocurren dentro de una aplicación, como mensajes de error, registros de órdenes creadas, solicitudes realizadas o eventos de seguridad.

Por ello, Prometheus y Loki son herramientas complementarias: Prometheus responde preguntas como *“¿cuántos errores ocurren por minuto?”*, mientras que Loki permite responder *“¿qué ocurrió exactamente en un error determinado?”*.

---

## 2. ¿Qué ventaja aporta que las fuentes de datos de Grafana estén aprovisionadas como código y no creadas a mano?

Configurar las fuentes de datos de Grafana como código mediante archivos de aprovisionamiento ofrece ventajas relacionadas con la automatización, la reproducibilidad y la gestión de la infraestructura.

Al definir la configuración en archivos dentro del repositorio, cualquier persona puede levantar el entorno completo y obtener exactamente las mismas fuentes de datos sin necesidad de configurarlas manualmente desde la interfaz gráfica de Grafana.

Este enfoque sigue los principios de **Infraestructura como Código (IaC)**, donde la configuración del sistema se almacena en archivos versionados. Esto permite mantener un historial de cambios, facilitar la colaboración entre equipos y reducir errores causados por configuraciones manuales diferentes entre entornos.

Además, en caso de eliminar un contenedor o desplegar el sistema en otra máquina, Grafana puede recrear automáticamente sus conexiones hacia servicios como Prometheus o Loki.

---

## 3. El panel "CPU contenedor" y el panel "CPU host" pueden mostrar valores muy distintos. ¿Por qué? ¿Cuál usarías para alertar sobre una aplicación concreta?

El panel de CPU del host representa el consumo total del sistema operativo donde se ejecutan los contenedores, incluyendo el uso de CPU de todos los procesos, servicios del sistema y otros contenedores presentes en el entorno.

En cambio, el panel de CPU del contenedor mide únicamente el consumo de CPU asociado a un contenedor específico, por ejemplo el backend de una aplicación.

Por esta razón ambos valores pueden ser muy diferentes. Un servidor puede tener un consumo elevado de CPU debido a otros procesos del sistema mientras una aplicación concreta utiliza pocos recursos, o puede ocurrir lo contrario: una aplicación puede tener un consumo excesivo mientras el uso total del servidor sigue siendo relativamente bajo.

Si el objetivo es generar una alerta sobre una aplicación específica, se debe utilizar el panel de **CPU del contenedor**, ya que permite identificar directamente el consumo de recursos de esa aplicación y evita falsas alarmas provocadas por otros procesos del host.

---

## 4. ¿Qué diferencia hay entre el evaluation interval y el pending period de una alarma?

El **evaluation interval** define la frecuencia con la que Grafana evalúa una regla de alerta. Por ejemplo, un intervalo de 10 segundos significa que cada 10 segundos Grafana ejecutará la consulta de la métrica y verificará si la condición de alerta se cumple.

Por otro lado, el **pending period** representa el tiempo que la condición de alerta debe mantenerse activa de forma continua antes de cambiar su estado a *Firing*. Su propósito es evitar alertas causadas por picos temporales o fluctuaciones momentáneas en las métricas.

Por ejemplo, si una alerta de CPU está configurada con un evaluation interval de 10 segundos y un pending period de 30 segundos, Grafana revisará la CPU cada 10 segundos, pero solamente enviará la alerta si el consumo permanece por encima del umbral durante al menos 30 segundos consecutivos.

En resumen, el evaluation interval determina **cada cuánto se revisa la condición**, mientras que el pending period determina **cuánto tiempo debe persistir el problema antes de considerarse una alerta real**.