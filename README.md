# 🚀 Advanced Load Testing Tool - 130 Métodos Nivel DIOS

## 📋 Descripción

Herramienta profesional de testing de carga y rendimiento con **130 métodos de prueba avanzados**, diseñada para evaluar sitios web bajo diferentes condiciones de estrés, tráfico y escenarios de caos.

### ✨ Características Principales

- **130 métodos de testing** organizados en 13 categorías
- **Chaos Engineering**: Simulación de fallos de red, DNS, pérdida de paquetes
- **Métricas Avanzadas**: Percentiles (P50, P95, P99), TTFB, Apdex Score, SLA
- **Patrones de Tráfico Realistas**: Diurnal, estacional, bots vs humanos
- **Análisis de Rendimiento**: Throughput, cache hit ratio, utilización de recursos
- **Tests de Concurrencia**: Desde 5 hasta 200+ hilos simultáneos
- **Soporte Multi-Protocolo**: HTTP/1.0, HTTP/1.1, HTTP/2
- **Informes Detallados**: Estadísticas en tiempo real con visualización en terminal

---

## ⚠️ ADVERTENCIA LEGAL Y EXENCIÓN DE RESPONSABILIDAD

### 🔒 DECLARACIÓN DE RESPONSABILIDAD

**IMPORTANTE: LEA ESTO ANTES DE USAR EL SOFTWARE**

Este software es una **herramienta educativa y de testing profesional** diseñada EXCLUSIVAMENTE para uso autorizado. El autor de este software:

- ❌ **NO autoriza** ningún uso ilegal, malicioso o no autorizado
- ❌ **NO se hace responsable** de las acciones de los usuarios
- ❌ **NO asume NINGUNA responsabilidad legal, civil o penal** por el uso indebido
- ❌ **NO proporciona soporte** para actividades ilegales o no autorizadas
- ✅ **Proporciona este software "TAL CUAL"** sin garantías de ningún tipo

**AL USAR ESTE SOFTWARE, USTED ACEPTA QUE:**

1. ✅ Es el ÚNICO responsable de sus acciones
2. ✅ Tiene autorización EXPLÍCITA Y POR ESCRITO para testear el objetivo
3. ✅ Comprende las leyes aplicables en su jurisdicción
4. ✅ Acepta todas las consecuencias legales, civiles y penales de sus acciones
5. ✅ Exime al autor de TODA responsabilidad por su uso del software

### Uso Autorizado

**ESTE SOFTWARE SOLO DEBE SER UTILIZADO EN:**

1. ✅ Sitios web y sistemas de tu **PROPIEDAD ABSOLUTA**
2. ✅ Sistemas con **AUTORIZACIÓN EXPLÍCITA Y POR ESCRITO** del propietario legal
3. ✅ Entornos de **desarrollo/staging bajo tu control administrativo**
4. ✅ Infraestructura donde eres el **administrador autorizado**
5. ✅ Después de **notificar al equipo técnico** correspondiente

### Uso Prohibido

**ESTÁ ESTRICTAMENTE PROHIBIDO EL USO PARA:**

- ❌ Atacar, testear o escanear sitios web de terceros **SIN AUTORIZACIÓN**
- ❌ Realizar ataques de denegación de servicio (DoS/DDoS)
- ❌ Testear infraestructura que **NO te pertenece**
- ❌ Bypass de medidas de seguridad o rate limiting
- ❌ Cualquier actividad que viole **leyes locales o internacionales**
- ❌ Actividades que puedan causar **daño, interrupción o pérdida de servicio**
- ❌ Testing en **producción sin coordinación** con el equipo técnico

### Responsabilidad Legal

El **uso no autorizado** de esta herramienta constituye **DELITO INFORMÁTICO** bajo:

#### Legislación Internacional:

- **🇺🇸 USA - CFAA (Computer Fraud and Abuse Act)**
  - Penas: Hasta **10 años de prisión** y multas de hasta $250,000
  - Casos: Aaron Swartz, Anonymous, LulzSec

- **🇬🇧 UK - Computer Misuse Act 1990**
  - Penas: Hasta **10 años de prisión** y multas ilimitadas
  - Delitos: Acceso no autorizado, DoS

- **🇪🇺 EU - GDPR y Directiva NIS**
  - Multas: Hasta **€20 millones** o 4% del volumen de negocio anual
  - Aplicable a infracciones de seguridad

- **🇪🇸 España - Código Penal Art. 197, 264, 264 bis**
  - Penas: **1 a 5 años de prisión** por daños informáticos
  - Agravantes por afectación a servicios críticos

- **🇲🇽 México - Código Penal Federal Art. 211 bis**
  - Penas: **6 meses a 4 años de prisión** y multas
  - Delitos: Acceso ilícito a sistemas

- **🌎 Otros países**
  - La mayoría tienen leyes similares contra delitos informáticos

#### Consecuencias Potenciales:

1. **Penales:**
   - Prisión (hasta 10+ años dependiendo de jurisdicción)
   - Antecedentes penales permanentes
   - Multas económicas significativas

2. **Civiles:**
   - Demandas por daños y perjuicios
   - Compensación económica a las víctimas
   - Embargo de bienes

3. **Profesionales:**
   - Pérdida de licencias profesionales
   - Inhabilitación para trabajar en IT/Seguridad
   - Daño irreparable a la reputación

### 🚨 EXENCIÓN TOTAL DE RESPONSABILIDAD

**EL AUTOR DE ESTE SOFTWARE:**

- Proporciona esta herramienta únicamente con **fines educativos y de testing autorizado**
- **NO tiene control** sobre cómo los usuarios utilizan el software
- **NO puede y NO podrá ser considerado responsable** de:
  - Acciones ilegales realizadas por usuarios
  - Daños causados a terceros
  - Pérdidas económicas o de datos
  - Violaciones de términos de servicio
  - Consecuencias legales derivadas del mal uso
  - Cualquier otro daño directo o indirecto

**USTED, COMO USUARIO:**

- Es el **ÚNICO RESPONSABLE** de sus acciones
- Debe **verificar las leyes** aplicables en su jurisdicción
- Debe **obtener autorización** antes de testear cualquier sistema
- Acepta **indemnizar y eximir de responsabilidad** al autor ante cualquier reclamación
- Reconoce que **actuó de forma independiente** y voluntaria

**Al ejecutar este software, confirma que ha leído, comprendido y aceptado estos términos.**

---

## 📦 Instalación

### Requisitos

- Python 3.8 o superior
- pip (gestor de paquetes de Python)

### Dependencias

```bash
pip install requests psutil
```

### Instalación Rápida

```bash
# Clonar o descargar el repositorio
git clone https://github.com/tu-usuario/testing-web.git
cd testing-web

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar
python advanced_load_tester.py
```

---

## 🎯 Guía de Uso

### Inicio Rápido

1. **Ejecutar el programa:**

```bash
python advanced_load_tester.py
```

2. **Ingresar la URL a probar:**

```
📎 Ingresa la URL a probar (con http:// o https://): https://tu-sitio.com
```

3. **Seleccionar modo de testing:**

```
⚙️  Opciones de selección:
  1. Ejecutar TODOS los métodos (1-130)
  2. Ejecutar por categoría
  3. Seleccionar métodos específicos
  4. Ejecutar solo métodos de estrés extremo (básicos)
  5. Ejecutar SOLO métodos nivel DIOS (101-130) 🔥
  6. Ejecutar suite completa avanzada (91-130)
```

4. **Configurar número de requests:**

```
Requests por método [50]: 100
```

5. **Confirmar y ejecutar:**

```
¿Continuar? (s/n): s
```

---

## 📚 Manual de Uso Detallado

### Categorías de Testing (130 Métodos)

#### 1. **HTTP Methods (1-10)**
Prueba diferentes métodos HTTP: GET, POST, PUT, DELETE, HEAD, OPTIONS, PATCH, TRACE, CONNECT

**Casos de uso:**
- Validar que tu API acepta todos los métodos esperados
- Probar CORS y OPTIONS preflight
- Verificar restricciones de métodos

**Ejemplo:**
```
Selecciona opción: 3
Ingresa IDs: 1,2,3,4
```

---

#### 2. **Payload Size (11-20)**
Prueba con diferentes tamaños de payload: 1KB, 10KB, 100KB, 1MB, 10MB

**Casos de uso:**
- Probar límites de tamaño de request
- Validar compresión gzip
- Testear upload de archivos grandes

**Ejemplo:**
```
Selecciona opción: 2
Selecciona categoría: Payload Size
```

---

#### 3. **Concurrency (21-30)**
Prueba con 5, 25, 50, 100, 200 hilos concurrentes y patrones de tráfico

**Casos de uso:**
- Encontrar límite de conexiones concurrentes
- Probar escalabilidad horizontal
- Validar rate limiting

**Recomendación:**
- Empieza con baja concurrencia (5-25)
- Aumenta gradualmente hasta encontrar el límite
- Monitorea CPU/memoria del servidor

---

#### 4. **Timeout (31-40)**
Prueba diferentes timeouts: 1s, 5s, 30s, 60s, variable

**Casos de uso:**
- Validar que tu servidor responde dentro del SLA
- Probar reconexión automática
- Testear long-polling

---

#### 5. **Headers (41-50)**
Prueba diferentes headers: User-Agent, Cookies, Gzip, Cache, Auth

**Casos de uso:**
- Validar headers de seguridad (CORS, CSP)
- Probar autenticación Bearer/Basic
- Testear cache (Cache-Control, ETag)

---

#### 6. **Query Strings (51-60)**
Prueba diferentes tipos de parámetros URL

**Casos de uso:**
- Validar parsing de parámetros complejos
- Probar límite de longitud de URL
- Testear caracteres especiales

---

#### 7. **Connection (61-70)**
Prueba HTTP/1.0, HTTP/1.1, HTTP/2, Keep-Alive, SSL/TLS

**Casos de uso:**
- Validar soporte HTTP/2
- Probar eficiencia de connection pooling
- Testear certificados SSL

---

#### 8. **Resources (71-80)**
Prueba diferentes tipos de recursos: imágenes, CSS, JS, API

**Casos de uso:**
- Probar CDN
- Validar compresión de assets
- Testear API endpoints

---

#### 9. **Sessions (81-90)**
Prueba persistencia de sesión, cookies, rotación

**Casos de uso:**
- Validar manejo de sesiones
- Probar expiración de tokens
- Testear session hijacking protection

---

#### 10. **Advanced (91-100)**
Rate limiting, circuit breaker, retry logic, chaos testing

**Casos de uso:**
- Probar límites de API (rate limiting)
- Validar circuit breaker patterns
- Testear recuperación ante errores

---

#### 🔥 11. **Resiliencia y Caos (101-110)** - NIVEL DIOS

Simulación de fallos de red, pérdida de paquetes, DNS failures

**Casos de uso:**
- Probar comportamiento ante fallos de red
- Validar reconexión automática
- Testear degradación graceful

**Tests incluidos:**
- **Packet Loss**: Simula 30% de pérdida de paquetes
- **Jitter**: Variación aleatoria de latencia (0.01-2s)
- **Connection Degradation**: Degradación progresiva
- **DNS Failure**: Simula fallos DNS temporales

**Ejemplo:**
```bash
Selecciona opción: 5  # Solo métodos nivel DIOS
```

---

#### 🔥 12. **Métricas Avanzadas (111-120)** - NIVEL DIOS

Percentiles, TTFB, Throughput, Apdex Score, SLA compliance

**Métricas recolectadas:**
- **P50/P95/P99**: Percentiles de tiempo de respuesta
- **TTFB**: Time To First Byte
- **Throughput**: Mbps y MB/s
- **Cache Hit Ratio**: % de cache hits
- **Resource Utilization**: CPU y memoria
- **Apdex Score**: Índice de satisfacción (0-1)

**Interpretación de Apdex:**
- `0.94 - 1.00`: Excelente
- `0.85 - 0.93`: Bueno
- `0.70 - 0.84`: Aceptable
- `< 0.70`: Inaceptable

---

#### 🔥 13. **Tráfico Realista (121-130)** - NIVEL DIOS

Patrones de tráfico que simulan comportamiento real

**Tests incluidos:**
- **Diurnal Pattern**: Más tráfico en horas laborales (9-17h)
- **Seasonal Burst**: Picos cada 10 requests
- **Bot vs Human**: 50% bots (rápidos) vs humanos (lentos)
- **Mobile vs Desktop**: 60% mobile (más lento)

**Casos de uso:**
- Probar comportamiento ante tráfico real
- Validar auto-scaling
- Testear peak hours

---

## 📊 Interpretación de Resultados

### Ejemplo de Output

```
🔹 Percentile Analysis:
  200: 50
  ⏱️  Tiempo promedio: 0.234s
  ⚡ Tiempo mínimo: 0.102s
  🐌 Tiempo máximo: 1.456s
  📊 P50: 0.210s | P95: 0.678s | P99: 1.234s
  🎯 Apdex Score: 0.920
  ⚡ TTFB promedio: 0.087s
  📡 Throughput: 12.34 Mbps (2345.6 KB)
  💾 Cache Hit Ratio: 67.89%
  💻 CPU promedio: 23.4% | Mem: +12.34 MB
```

### Cómo Analizar

1. **Tiempo de Respuesta:**
   - `< 100ms`: Excelente
   - `100-500ms`: Bueno
   - `500ms-1s`: Aceptable
   - `> 1s`: Mejorar

2. **Percentiles:**
   - **P50 (mediana)**: 50% de requests son más rápidos
   - **P95**: Solo 5% de usuarios experimentan peor rendimiento
   - **P99**: Worst case para 1% de usuarios

3. **TTFB:**
   - `< 200ms`: Excelente
   - `200-500ms`: Bueno
   - `> 500ms`: Revisar backend/CDN

4. **Throughput:**
   - Comparar con ancho de banda disponible
   - Útil para calcular costos de CDN

5. **Cache Hit Ratio:**
   - `> 80%`: Excelente
   - `50-80%`: Bueno
   - `< 50%`: Revisar estrategia de cache

---

## 🎓 Ejemplos de Uso

### Ejemplo 1: Test Rápido de Producción

```bash
# Solo GET requests con baja concurrencia
python advanced_load_tester.py
# URL: https://mi-sitio.com
# Opción: 3
# IDs: 1
# Requests: 100
```

### Ejemplo 2: Stress Test Completo

```bash
# Métodos de estrés extremo
python advanced_load_tester.py
# URL: https://staging.mi-sitio.com
# Opción: 4
# Requests: 500
```

### Ejemplo 3: Test de Caos (Nivel DIOS)

```bash
# Solo métodos 101-130
python advanced_load_tester.py
# URL: https://test.mi-sitio.com
# Opción: 5
# Requests: 200
```

### Ejemplo 4: Test de API Específica

```bash
# Test de payload y headers
python advanced_load_tester.py
# URL: https://api.mi-sitio.com/v1/endpoint
# Opción: 3
# IDs: 11,12,13,41,42,43
# Requests: 1000
```

---

## 🛠️ Troubleshooting

### Error: "ModuleNotFoundError: No module named 'psutil'"

**Solución:**
```bash
pip install psutil
```

### Error: "Connection refused"

**Causa:** El sitio bloqueó tu IP o el servidor está caído.

**Solución:**
- Verifica que el sitio esté accesible desde navegador
- Reduce la concurrencia
- Añade delays entre requests

### Demasiados timeouts

**Solución:**
- Aumenta el `base_timeout` en el código (línea 199)
- Reduce concurrencia
- Verifica tu conexión a internet

### Consumo alto de memoria

**Causa:** Métricas acumuladas con muchos requests.

**Solución:**
- Reduce `requests_per_method`
- No uses opción 1 (todos los métodos) con > 100 requests

---

## 📝 Licencia y Derechos

### Licencia MIT

```
Copyright (c) 2025 [Tu Nombre]

Se concede permiso, de forma gratuita, a cualquier persona que obtenga una copia
de este software y archivos de documentación asociados (el "Software"), para
utilizar el Software sin restricción, incluyendo sin limitación los derechos de
usar, copiar, modificar, fusionar, publicar, distribuir, sublicenciar, y/o vender
copias del Software, y permitir a las personas a las que se les proporcione el
Software hacer lo mismo, sujeto a las siguientes condiciones:

El aviso de copyright anterior y este aviso de permiso se incluirán en todas las
copias o porciones sustanciales del Software.

EL SOFTWARE SE PROPORCIONA "TAL CUAL", SIN GARANTÍA DE NINGÚN TIPO, EXPRESA O
IMPLÍCITA, INCLUYENDO PERO NO LIMITADO A GARANTÍAS DE COMERCIALIZACIÓN, IDONEIDAD
PARA UN PROPÓSITO PARTICULAR Y NO INFRACCIÓN. EN NINGÚN CASO LOS AUTORES O
TITULARES DEL COPYRIGHT SERÁN RESPONSABLES DE NINGUNA RECLAMACIÓN, DAÑOS U OTRAS
RESPONSABILIDADES, YA SEA EN UNA ACCIÓN DE CONTRATO, AGRAVIO O CUALQUIER OTRO
MOTIVO, QUE SURJA DE, FUERA DE O EN CONEXIÓN CON EL SOFTWARE O EL USO U OTRO TIPO
DE ACCIONES EN EL SOFTWARE.
```

### Disclaimer

**ESTE SOFTWARE ES SOLO PARA FINES EDUCATIVOS Y DE TESTING AUTORIZADO.**

El autor:
- ❌ NO autoriza el uso malicioso
- ❌ NO se responsabiliza por daños causados
- ❌ NO proporciona garantías de ningún tipo
- ✅ Recomienda obtener autorización escrita antes de usar

---

## 🤝 Contribuciones

¿Quieres agregar más métodos de testing? ¡Las contribuciones son bienvenidas!

1. Fork el proyecto
2. Crea una rama (`git checkout -b feature/nuevo-metodo`)
3. Commit tus cambios (`git commit -m 'Agregar nuevo método de testing'`)
4. Push a la rama (`git push origin feature/nuevo-metodo`)
5. Abre un Pull Request

---

## 📧 Contacto y Soporte

- **GitHub Issues**: Para reportar bugs o sugerir mejoras
- **Email**: [nv0900nico@gmail.com]
- **Documentación**: Este README.md

---

## 🔄 Changelog

### v2.0 - 130 Métodos Nivel DIOS (2025-01-XX)
- ✨ Agregados 30 nuevos métodos (101-130)
- ✨ Chaos engineering: packet loss, jitter, DNS failures
- ✨ Métricas avanzadas: P95/P99, TTFB, Apdex, SLA
- ✨ Patrones de tráfico realistas
- 🐛 Mejorado manejo de errores
- 📊 Informes más detallados

### v1.0 - 100 Métodos (2024-XX-XX)
- 🎉 Release inicial
- ✨ 100 métodos de testing básicos-intermedios
- ✨ Soporte para concurrencia, payloads, headers
- ✨ Métricas básicas

---

## ⭐ Agradecimientos

Gracias por usar Advanced Load Testing Tool. Si te resulta útil, considera darle una ⭐ en GitHub.

**Happy Testing! 🚀**
