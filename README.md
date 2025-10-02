# Streamlit – Procesos Transversales (Producción → Inventarios → Almacenes → Transporte)
## Paso 2. Definición del escenario de simulación

En la barra lateral se configuran los parámetros clave que gobiernan la dinámica de la cadena de suministro:

- **Horizonte (días):** número de jornadas a simular.  
- **Demanda diaria media y variabilidad (% CV):** refleja la presión del mercado y el nivel de incertidumbre.  
- **Capacidad de producción y eficiencia (%):** determina cuántas unidades puede fabricar la planta y con qué nivel de aprovechamiento real.  
- **Stock de seguridad (SS) y punto de pedido (ROP en días de cobertura):** políticas de inventario para amortiguar la volatilidad de la demanda.  
- **Capacidad de almacén y de picking/día:** limitaciones físicas y operativas en la preparación de pedidos.  
- **Capacidad de transporte (flota/día) y lead time (días):** restricción logística y tiempo de entrega hasta el cliente.

👉 **Ejemplo de escenarios simulados:**

1. **Alta demanda con logística al límite**  
   - Demanda media: 1.200 uds/día (+30 % CV).  
   - Producción: 1.000 uds/día (eficiencia 95 %).  
   - Almacén: capacidad reducida a 5.000 uds.  
   - Transporte: 800 uds/día, lead time 2 días.  

   🔎 Resultado esperado: se tensiona el almacén, aparecen cuellos de botella en transporte y el nivel de servicio cae por debajo del 85 %.

2. **Producción robusta con inventario amplio**  
   - Demanda media: 800 uds/día (CV 10 %).  
   - Producción: 1.200 uds/día (eficiencia 98 %).  
   - Stock de seguridad: alto (ROP = 7 días).  
   - Transporte: holgado (1.200 uds/día).  

   🔎 Resultado esperado: servicio casi perfecto (>98 %), a costa de un coste logístico y de inventario más elevado.

3. **Transporte insuficiente a pesar de buen balance operativo**  
   - Producción: alineada con demanda (1.000 uds/día).  
   - Inventario: SS de 3 días.  
   - Transporte: solo 600 uds/día, lead time 4 días.  

   🔎 Resultado esperado: los pedidos se acumulan en almacén y el cuello de botella se traslada a transporte, reduciendo la satisfacción del cliente.

---

✨ **Interpretación:**  
Definir el escenario es como “programar un experimento virtual”: cambiando demanda, capacidad y políticas, se observa cómo aparecen **cuellos de botella** distintos (producción, inventario, transporte). Esto permite comparar alternativas y decidir dónde invertir recursos (más turnos en planta, ampliar flota, o rediseñar políticas de stock).

Simulador interactivo para visualizar cómo pequeños cambios en **demanda**, **capacidad de producción**, **políticas de inventario**, **capacidad de almacén** y **transporte** generan **cuellos de botella** y afectan al **nivel de servicio**.
## Paso 3. Ejecutar la simulación (qué recalcula y qué veo)

Al mover cualquier parámetro, la app actualiza:

- **Producción diaria posible** (limitada por capacidad×eficiencia y por espacio en almacén).
- **Inventario disponible** (stock inicial + producción – salidas).
- **Picking** (preparación diaria de pedidos, limitado por `picking` y el stock).
- **Envíos y entregas** (limitados por capacidad de transporte y lead time).
- **Backlog** (pedidos pendientes si demanda > servido).

**Resultado con mis parámetros:**  
- La **producción** trabaja **al 100%** (cuello operativo: la planta va al límite).  
- **Transporte 87.5%** y **picking 78.8%** no están saturados, aún tienen margen.  
- **Nivel de servicio 92.8%**: correcto, pero **por debajo del 95% objetivo** → hay días con demanda que no se cubre (aparece backlog).
## Paso 4. Interpretar los KPIs (mi lectura ejecutiva)

- **Nivel de servicio 92.8%**: se atiende la mayoría de pedidos, pero no todos.  
- **Producción 100%**: la planta es el **cuello de botella actual** (no hay más capacidad efectiva).  
- **Picking 78.8%** y **Transporte 87.5%**: no limitan ahora; su margen absorbe variaciones sin colapsar.  

> **Conclusión rápida:** el sistema queda **producción-constrained**. Con la demanda media (800) y 20% de variabilidad, la producción efectiva (~765/día) es insuficiente para sostener ≥95% de servicio.
## Paso 5. Analizar gráficos comparativos (qué muestran)

**Producción vs Demanda (línea):** la demanda supera a la producción efectiva en bastantes días; ahí nace el **backlog**.  
**Enviado vs Entregado (línea):** la diferencia de 2 días refleja el **lead time**; la curva “entregado” sigue a “enviado” con retraso.  
**Inventario y Backlog:** el stock baja cuando la demanda aprieta; si cae demasiado, el backlog sube (no todo se puede preparar/servir).  
**Picking y Cola de envío:** el picking no está al límite (queda por debajo de 1.000/día); la cola de envío crece cuando transporte no saca todo, pero con **87.5%** de uso, transporte aún tiene margen.

> **Lectura operativa:** la estabilidad del almacén y del transporte confirma que el foco de mejora debe estar en **aumentar la producción efectiva** o **reducir la variabilidad percibida** (mejor planificación/demanda).
## Paso 6. (Opcional) Ajustes y experimentos rápidos

**Objetivo:** elevar el nivel de servicio ≥ **95%** sin reventar el resto de procesos.

1) **Más output de planta** (subir eficiencia a 90–95% o capacidad a 1.000/día)  
   - Esperado: producción efectiva 900–950/día → servicio sube 2–4 p.p.  
   - Riesgo: más coste operativo.  
   - Comprobación: vigilar que transporte no pase de ~95% y que picking no supere 90%.

2) **Reducir variabilidad** (CV 15%) con mejor forecast/programación  
   - Esperado: menos picos → menos backlog; servicio +1–2 p.p. sin tocar capacidad.  
   - Coste: inversión en S&OP/forecast.  
   - Métrica: std de demanda y backlog acumulado ↓.

3) **Ajustar políticas de inventario** (SS 2.000; ROP 8–9 días)  
   - Esperado: más colchón ante picos, sin crecer demasiado el capital inmovilizado.  
   - Vigilar: no chocar con capacidad de almacén (10.000 máximo).

4) **Plan B**: si se sube producción y el servicio no mejora, elevar transporte a 1.000–1.100/día  
   - Evita cuellos posteriores; mantener utilización de transporte ≤95%.

## Ejecutar
```bash
pip install -r requirements.txt
streamlit run app.py
```
