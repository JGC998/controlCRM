# 🏭 PROMPT DE REPRODUCCIÓN: Sistema de Gestión de Taller y Control de Almacén

> **Objetivo**: Este documento describe exhaustivamente todas las funcionalidades, conceptos, lógica de negocio y estructura de datos de la aplicación actual. Está diseñado para servir como guía completa para reproducir el sistema en cualquier framework (ej: Django).

---

## 📋 RESUMEN EJECUTIVO

### Descripción General
Sistema web de gestión empresarial para un **taller especializado en fabricación de piezas** (principalmente cortes de materiales como GOMA, PVC, FIELTRO, etc.) y el **control de su almacén de materias primas** (bobinas de material).

### Contexto de Negocio
- **Industria**: Fabricación industrial de piezas a medida a partir de bobinas de material
- **Flujo principal**: Compra de materia prima (bobinas) → Almacenamiento → Cálculo de costos/precios → Presupuestos → Pedidos → Facturación
- **Usuarios objetivo**: Empleados de taller, comerciales, administración

### Stack Tecnológico Actual
| Categoría | Tecnología |
|-----------|------------|
| Framework | Next.js 16 (App Router), React 19 |
| Base de datos | MySQL + Prisma ORM |
| Estilo | Tailwind CSS 4, DaisyUI 5 |
| Estado | SWR para fetching, React hooks |
| PDF | jsPDF, jspdf-autotable |
| Gráficas | Recharts |

---

## 🗄️ MODELO DE DATOS

### Diagrama de Relaciones Principal

```
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│   Proveedor    │────▶│ PedidoProveedor│────▶│  BobinaPedido  │
└────────────────┘     └────────────────┘     └────────────────┘
                              │                      │
                              ▼                      ▼
                       ┌────────────────┐     ┌────────────────┐
                       │     Stock      │     │ReferenciaBobina│
                       └────────────────┘     └────────────────┘
                              │
                              ▼
                       ┌────────────────┐
                       │MovimientoStock │
                       └────────────────┘

┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│    Cliente     │────▶│   Presupuesto  │────▶│PresupuestoItem │
│                │     └────────────────┘     └────────────────┘
│                │            │                      │
│                │            ▼                      ▼
│                │     ┌────────────────┐     ┌────────────────┐
│                │────▶│     Pedido     │────▶│   PedidoItem   │
└────────────────┘     └────────────────┘     └────────────────┘
       │                                             │
       │                                             ▼
       │                                      ┌────────────────┐
       └─────────────────────────────────────▶│    Producto    │
                                              └────────────────┘
                                                     │
                                                     ▼
                                    ┌────────────────┬────────────────┐
                                    │   Fabricante   │    Material    │
                                    └────────────────┴────────────────┘

┌────────────────┐     ┌────────────────┐
│ TarifaMaterial │     │  ReglaMargen   │
└────────────────┘     └────────────────┘
```

---

### 📊 ENTIDADES Y CAMPOS

#### 1. **Cliente**
Representa a los clientes del taller.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único (PK) |
| nombre | String | Nombre del cliente (UNIQUE) |
| email | String? | Email de contacto |
| direccion | String? | Dirección postal |
| telefono | String? | Teléfono de contacto |
| tier | String? | Categoría del cliente: 'FABRICANTE', 'INTERMEDIARIO', 'CLIENTE FINAL' |

**Relaciones**: Tiene muchos Pedido, Presupuesto, PrecioEspecial, Producto

**Lógica de negocio**:
- El `tier` determina el multiplicador de precio que se aplica (ver ReglaMargen)
- Los clientes pueden tener productos exclusivos asociados

---

#### 2. **Producto**
Representa un producto/pieza fabricable con características fijas.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único (PK) |
| nombre | String | Nombre autocompuesto: "{modelo} - {material} - {fabricante}" |
| referencia_fab | String? | Código de referencia del fabricante |
| espesor | Float? | Espesor del material en mm |
| largo | Float? | Largo de la pieza en mm |
| ancho | Float? | Ancho de la pieza en mm |
| precioUnitario | Float | Precio de COSTO calculado (sin margen) |
| pesoUnitario | Float | Peso calculado en kg |
| costo | Float? | Costo de producción |
| tieneTroquel | Boolean | Si requiere troquel especial |
| clienteId | String? | FK - Cliente asociado (opcional) |
| fabricanteId | String? | FK - Fabricante |
| materialId | String? | FK - Material |
| precioVentaFab | Float? | Precio pre-calculado para tier FABRICANTE |
| precioVentaInt | Float? | Precio pre-calculado para tier INTERMEDIARIO |
| precioVentaFin | Float? | Precio pre-calculado para tier CLIENTE FINAL |

**Fórmulas de Cálculo**:
```
largo_m = largo / 1000
ancho_m = ancho / 1000
areaM2 = largo_m * ancho_m

costo = areaM2 * tarifa.precio  (precio por m² según material y espesor)
peso = areaM2 * tarifa.peso     (peso por m² según material y espesor)
precioUnitario = costo          (base sin margen)

precioVentaFab = costo * multiplicador_fabricante
precioVentaInt = costo * multiplicador_intermediario
precioVentaFin = costo * multiplicador_cliente_final
```

---

#### 3. **TarifaMaterial**
Tabla de precios base por metro cuadrado según material y espesor.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| material | String | Nombre del material (ej: 'GOMA', 'PVC') |
| espesor | Float | Espesor en mm |
| precio | Float | Precio por m² en euros |
| peso | Float | Peso por m² en kg |

**Constraint**: UNIQUE(material, espesor)

**Ejemplo de datos**:
| Material | Espesor | Precio €/m² | Peso kg/m² |
|----------|---------|-------------|------------|
| GOMA | 6 | 13.40 | 6.40 |
| GOMA | 8 | 18.54 | 8.90 |
| GOMA | 10 | 24.67 | 11.80 |
| FIELTRO | 10 | 9.33 | 2.22 |
| PVC | 3 | 1.00 | 1.00 |

---

#### 4. **ReglaMargen**
Define los márgenes de beneficio aplicables según tipo de cliente.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| base | String | Identificador único de la regla (UNIQUE) |
| multiplicador | Float | Factor multiplicador sobre el costo base |
| gastoFijo | Float? | Gasto fijo a añadir al total |
| descripcion | String | Descripción legible |
| tipo | String? | Tipo de regla: 'General' u otros |
| tipo_categoria | String? | Categoría de aplicación |
| tierCliente | String? | Tier de cliente al que aplica |

**Ejemplo de datos**:
| Tier | Multiplicador | Gasto Fijo |
|------|---------------|------------|
| FABRICANTE | 1.50 | 0 |
| INTERMEDIARIO | 1.75 | 0 |
| CLIENTE FINAL | 2.00 | 0 |

**Lógica de cálculo de precio de venta**:
```
subtotalVenta = (subtotalCosto * multiplicador) + gastoFijo
```

---

#### 5. **Presupuesto**
Documento comercial previo al pedido.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| numero | String | Número secuencial formato: "{YYYY}-{NNN}" (UNIQUE) |
| fechaCreacion | DateTime | Fecha de creación |
| estado | String | 'Borrador', 'Aceptado', 'Rechazado' |
| notas | String? | Notas internas |
| subtotal | Float | Subtotal con margen aplicado |
| tax | Float | IVA calculado |
| total | Float | Total final |
| clienteId | String? | FK - Cliente |
| marginId | String? | FK - ReglaMargen aplicada |

**Generación de número**:
```python
# Usar tabla Sequence para control concurrente
sequence = get_or_create('presupuesto')
newNumber = sequence.value + 1
sequence.value = newNumber
# Formato: "2025-001", "2025-002", etc.
return f"{year}-{str(newNumber).zfill(3)}"
```

---

#### 6. **PresupuestoItem**
Línea de detalle de un presupuesto.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| descripcion | String | Descripción del item |
| quantity | Int | Cantidad |
| unitPrice | Float | Precio unitario de COSTO (sin margen) |
| pesoUnitario | Float | Peso por unidad en kg |
| presupuestoId | String | FK - Presupuesto padre |
| productoId | String? | FK - Producto (opcional si es línea manual) |

**Nota importante**: `unitPrice` almacena el precio de COSTO, no el de venta. El precio de venta se calcula al momento de mostrar aplicando la ReglaMargen del presupuesto.

---

#### 7. **Pedido**
Pedido confirmado de un cliente.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| numero | String | Número secuencial formato: "PED-{YYYY}-{NNN}" |
| fechaCreacion | DateTime | Fecha de creación |
| estado | String | 'Pendiente', 'En Producción', 'Completado', 'Entregado' |
| notas | String? | Notas internas |
| subtotal | Float | Subtotal con margen |
| tax | Float | IVA |
| total | Float | Total |
| clienteId | String? | FK - Cliente |
| presupuestoId | String? | FK - Presupuesto origen (si aplica, UNIQUE) |
| marginId | String? | FK - ReglaMargen aplicada |

**Flujo**: Un presupuesto aceptado puede convertirse en pedido manteniendo la referencia.

---

#### 8. **PedidoItem**
Línea de detalle de un pedido.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| descripcion | String | Descripción del item |
| quantity | Int | Cantidad |
| unitPrice | Float | Precio unitario de COSTO |
| pesoUnitario | Float | Peso por unidad |
| pedidoId | String | FK - Pedido padre |
| productoId | String? | FK - Producto |

---

#### 9. **Proveedor**
Proveedores de materia prima.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| nombre | String | Nombre del proveedor (UNIQUE) |
| email | String? | Email |
| telefono | String? | Teléfono |
| direccion | String? | Dirección |

---

#### 10. **PedidoProveedor**
Pedido de compra a un proveedor (nacional o importación).

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| material | String | Material principal del pedido |
| fecha | DateTime | Fecha del pedido |
| estado | String | 'Pendiente', 'Recibido' |
| tipo | String | 'NACIONAL' o 'IMPORTACION' |
| notas | String? | Notas |
| numeroContenedor | String? | Para importación: número contenedor |
| numeroFactura | String? | Número de factura del proveedor |
| naviera | String? | Empresa naviera (MSC, Maersk, etc.) |
| fechaLlegadaEstimada | DateTime? | ETA del contenedor |
| tasaCambio | Float? | Tasa de cambio $/€ (default 1 para nacional) |
| gastosTotales | Float? | Gastos adicionales (transporte, aduanas, etc.) |
| proveedorId | String | FK - Proveedor |

**Lógica de importación**:
- Para tipo IMPORTACION, los precios están en dólares
- Se aplica tasaCambio para convertir a euros
- gastosTotales se prorratean entre todas las bobinas

---

#### 11. **BobinaPedido**
Cada bobina dentro de un pedido a proveedor.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| cantidad | Int | Número de bobinas de esta especificación (default 1) |
| ancho | Float? | Ancho de la bobina en mm |
| largo | Float? | Metros lineales de la bobina |
| espesor | Float? | Espesor del material en mm |
| precioMetro | Float | Precio por metro lineal (en divisa del pedido) |
| color | String? | Color (para PVC principalmente) |
| costoFinalMetro | Float | Costo final por metro tras prorrateo de gastos |
| referenciaId | String? | FK - ReferenciaBobina |
| pedidoId | String | FK - PedidoProveedor |

**Cálculo del costo prorrateado**:
```python
# Para pedidos pendientes, calcular on-the-fly:
costeTotalBobinas = sum(b.precioMetro * b.largo for b in bobinas)
costeTotalDivisa = costeTotalBobinas + gastosTotales
costeTotalEuros = costeTotalDivisa * tasaCambio
totalMetros = sum(b.largo for b in bobinas)
costePorMetroProrrateado = costeTotalEuros / totalMetros if totalMetros > 0 else 0
```

---

#### 12. **ReferenciaBobina**
Catálogo de referencias de bobinas (tipos de producto de proveedor).

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| nombre | String | Nombre/código de referencia |
| ancho | Float? | Ancho estándar en mm |
| lonas | Int? | Número de lonas (capas) |
| pesoPorMetroLineal | Float? | Peso por metro lineal en kg |

**Constraint**: UNIQUE(nombre, ancho, lonas)

---

#### 13. **Stock**
Inventario actual de materia prima.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| material | String | Tipo de material |
| espesor | Float? | Espesor en mm |
| metrosDisponibles | Float | Metros lineales disponibles |
| proveedor | String? | ID o nombre del proveedor |
| ubicacion | String? | Ubicación en almacén |
| fechaEntrada | DateTime | Fecha de entrada al almacén |
| costoMetro | Float? | Costo por metro (prorrateado) |
| stockMinimo | Float? | Umbral de alerta de stock bajo |
| cantidadBobinas | Int? | Número de bobinas físicas |
| metrosInicialesPorBobina | Float? | Metros iniciales por bobina |

**Índices**: material, espesor, (material+espesor)

---

#### 14. **MovimientoStock**
Registro histórico de entradas y salidas de almacén.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| tipo | String | 'Entrada Manual', 'salida_bobina', 'Recepción Pedido', etc. |
| cantidad | Float | Cantidad (positiva entrada, negativa salida) |
| fecha | DateTime | Fecha del movimiento |
| referencia | String? | Referencia o motivo del movimiento |
| stockId | String? | FK - Stock afectado |

---

#### 15. **Config**
Configuración global del sistema.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| key | String | Clave de configuración (UNIQUE) |
| value | String | Valor de configuración |

**Claves utilizadas**:
- `iva_rate`: Tasa de IVA (ej: "0.21" para 21%)

---

#### 16. **Sequence**
Control de números secuenciales para documentos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| name | String | Nombre de la secuencia (PK) |
| value | Int | Valor actual de la secuencia |

**Secuencias utilizadas**:
- `presupuesto`: Para números de presupuesto
- `pedido`: Para números de pedido

---

#### 17. **Nota**
Tablón de notas del dashboard.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| content | String | Contenido de la nota |
| fecha | DateTime | Fecha de creación |

---

#### 18. **Material** y **Fabricante**
Catálogos auxiliares.

| Entidad | Campos | Descripción |
|---------|--------|-------------|
| Material | id, nombre (UNIQUE) | Catálogo de materiales |
| Fabricante | id, nombre (UNIQUE) | Catálogo de fabricantes |

---

#### 19. **PrecioEspecial**
Precios especiales por cliente y producto.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| descripcion | String | Descripción del precio especial |
| precio | Float | Precio especial |
| clienteId | String | FK - Cliente |
| productoId | String | FK - Producto |

**Constraint**: UNIQUE(clienteId, productoId)

---

#### 20. **ReglaDescuento** y **DescuentoTier**
Sistema de descuentos por volumen.

```
ReglaDescuento (1) ──▶ (*) DescuentoTier
```

| ReglaDescuento | Tipo | Descripción |
|----------------|------|-------------|
| id | String | PK |
| descripcion | String | Descripción de la regla |
| tipo | String | Tipo de descuento |
| categoria | String? | Categoría aplicable |
| tierCliente | String? | Tier de cliente |
| descuento | Float | Descuento base |
| fechaInicio | DateTime? | Inicio de vigencia |
| fechaFin | DateTime? | Fin de vigencia |

| DescuentoTier | Tipo | Descripción |
|---------------|------|-------------|
| id | String | PK |
| cantidadMinima | Int | Cantidad mínima para aplicar |
| descuento | Float | Porcentaje de descuento |
| reglaId | String | FK - ReglaDescuento |

---

#### 21. **Documento**
Archivos adjuntos asociados a productos o maquinaria.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | String (UUID) | Identificador único |
| tipo | String | Tipo de documento |
| referencia | String | Referencia del documento |
| descripcion | String? | Descripción |
| rutaArchivo | String | Ruta al archivo |
| fechaSubida | DateTime | Fecha de subida |
| productoId | String? | FK - Producto |
| maquinaUbicacion | String? | Ubicación de máquina |

---

## 🔄 FLUJOS DE NEGOCIO

### Flujo 1: Gestión de Compras (Pedidos a Proveedor)

```mermaid
flowchart TD
    A[Crear Pedido Proveedor] --> B{Tipo?}
    B -->|Nacional| C[Formulario Nacional]
    B -->|Importación| D[Formulario Importación]
    
    C --> E[Seleccionar Proveedor]
    D --> E
    
    E --> F[Seleccionar Material]
    F --> G[Añadir Bobinas]
    G --> H[Configurar: espesor, largo, ancho, precio/m]
    
    D --> I[Datos adicionales:<br/>Contenedor, Naviera, ETA<br/>Tasa cambio, Gastos totales]
    
    H --> J[Guardar Pedido<br/>Estado: Pendiente]
    I --> J
    
    J --> K[Cálculo automático<br/>costo prorrateado por metro]
    
    K --> L{¿Recibir pedido?}
    L -->|Sí| M[Acción: Recibir]
    M --> N[Crear registros Stock<br/>por cada bobina]
    N --> O[Crear MovimientoStock<br/>tipo: 'Recepción Pedido']
    O --> P[Actualizar estado<br/>a 'Recibido']
    
    L -->|Rastrear| Q[Link externo a naviera<br/>con número contenedor]
```

**Lógica de recepción de pedido**:
1. Por cada bobina del pedido:
   - Crear registro en Stock con metrosDisponibles = largo * cantidad
   - Guardar costoMetro prorrateado
   - Guardar cantidadBobinas y metrosInicialesPorBobina
2. Crear MovimientoStock de entrada
3. Cambiar estado del pedido a 'Recibido'

---

### Flujo 2: Gestión de Ventas (Presupuestos → Pedidos)

```mermaid
flowchart TD
    A[Crear Presupuesto] --> B[Seleccionar Cliente]
    B --> C[Añadir Items]
    
    C --> D{¿Producto existente?}
    D -->|Sí| E[Buscar en catálogo]
    D -->|No| F[Crear producto rápido]
    
    E --> G[Cargar precio/peso automático]
    F --> G
    
    G --> H[Ajustar cantidad]
    H --> I[Verificar stock disponible]
    
    I --> J[Seleccionar Regla de Margen]
    J --> K[Cálculo automático:<br/>Subtotal base<br/>+ Margen<br/>+ Gasto fijo<br/>+ IVA<br/>= Total]
    
    K --> L[Guardar Presupuesto<br/>Estado: Borrador]
    
    L --> M{Acciones}
    M -->|Editar| A
    M -->|Descargar PDF| N[Generar PDF]
    M -->|Aceptar| O[Cambiar a 'Aceptado']
    M -->|Crear Pedido| P[Convertir a Pedido]
    
    P --> Q[Crear Pedido<br/>con presupuestoId]
    Q --> R[Copiar items, totales,<br/>cliente, margen]
```

**Verificación de stock en tiempo real**:
```python
# Para cada item con producto asociado:
if producto.material and producto.espesor and producto.largo:
    largo_m = producto.largo / 1000
    metrosNecesarios = item.quantity * largo_m
    
    response = GET /api/stock-info/available-meters?material={}&espesor={}
    totalMetros = response.totalMetros
    
    if totalMetros >= metrosNecesarios:
        status = 'available'  # ✓ Verde
    elif totalMetros > 0:
        status = 'low'        # ⚠ Amarillo
    else:
        status = 'unavailable' # ✗ Rojo
```

---

### Flujo 3: Cálculo de Precios

```mermaid
flowchart LR
    A[Dimensiones:<br/>Largo mm, Ancho mm] --> B[Conversión a M²]
    B --> C[Área = largo/1000 * ancho/1000]
    
    D[Material + Espesor] --> E[Buscar TarifaMaterial]
    E --> F[Precio €/m², Peso kg/m²]
    
    C --> G[Cálculo Base]
    F --> G
    
    G --> H[Costo = Área * Precio/m²<br/>Peso = Área * Peso/m²]
    
    I[Cantidad] --> J[Subtotal Costo]
    H --> J
    J --> K[Subtotal = Costo * Cantidad]
    
    L[Regla de Margen] --> M[Aplicar Margen]
    K --> M
    M --> N[SubtotalVenta = Subtotal * Multiplicador + GastoFijo]
    
    O[Config: IVA Rate] --> P[Calcular IVA]
    N --> P
    P --> Q[Tax = SubtotalVenta * IVA_Rate]
    
    N --> R[Total Final]
    Q --> R
    R --> S[Total = SubtotalVenta + Tax]
```

---

### Flujo 4: Gestión de Almacén

```mermaid
flowchart TD
    A[Stock de Almacén] --> B{Operación}
    
    B -->|Entrada Manual| C[Formulario entrada]
    C --> D[Material, Espesor,<br/>Metros, Proveedor,<br/>Ubicación, Stock Mínimo]
    D --> E[Crear Stock]
    E --> F[Crear MovimientoStock<br/>tipo: 'Entrada Manual']
    
    B -->|Salida por Bobinas| G[Seleccionar Stock]
    G --> H[Indicar cantidad bobinas a retirar]
    H --> I{Validar}
    I -->|No hay suficientes bobinas| J[Error]
    I -->|OK| K[Calcular metros a descontar]
    K --> L[metrosADescontar = cantidadBobinas * metrosInicialesPorBobina]
    L --> M[Crear MovimientoStock<br/>tipo: 'salida_bobina'<br/>cantidad: -metros]
    M --> N{¿Stock agotado?}
    N -->|Sí| O[Eliminar registro Stock]
    N -->|No| P[Actualizar Stock:<br/>- cantidadBobinas<br/>- metrosDisponibles]
    
    B -->|Ver Historial| Q[Modal historial<br/>por stockId]
```

---

### Flujo 5: Calculadora de Piezas

```mermaid
flowchart TD
    A[Seleccionar Material] --> B[Cargar espesores disponibles<br/>de TarifaMaterial]
    B --> C[Seleccionar Espesor]
    C --> D[Introducir dimensiones:<br/>Ancho mm, Largo mm]
    D --> E[Introducir Cantidad]
    
    F[Seleccionar Margen<br/>opcional] --> G
    
    E --> G[Cálculo en tiempo real]
    G --> H[Mostrar:<br/>- Precio unitario<br/>- Peso unitario<br/>- Total precio<br/>- Total peso]
    
    H --> I[Añadir a Lista]
    I --> J[Actualizar totales generales]
    
    J --> K[Exportar PDF Presupuesto]
```

---

## 🧮 FÓRMULAS Y CÁLCULOS

### Cálculo de Precio de Producto

```python
def calculate_cost_and_weight(material_id, espesor, largo_mm, ancho_mm):
    """
    Calcula costo y peso de una pieza basándose en sus dimensiones.
    Dimensiones de entrada en milímetros.
    """
    # Obtener tarifa
    material = Material.get(id=material_id)
    tarifa = TarifaMaterial.get(material=material.nombre, espesor=espesor)
    
    if not tarifa or tarifa.precio <= 0:
        return {'costo': 0, 'peso': 0, 'precio': 0}
    
    # Convertir a metros
    largo_m = largo_mm / 1000
    ancho_m = ancho_mm / 1000
    
    # Calcular área
    area_m2 = largo_m * ancho_m
    
    # Calcular costo y peso
    costo = area_m2 * tarifa.precio  # €
    peso = area_m2 * tarifa.peso     # kg
    
    return {
        'costo': round(costo, 2),
        'peso': round(peso, 2),
        'precio': round(costo, 2)  # Precio base = costo
    }
```

### Cálculo de Precios por Tier

```python
def calculate_tiered_prices(costo_base):
    """
    Calcula los precios de venta para cada tier de cliente.
    """
    margenes = ReglaMargen.get_all()
    
    def apply_margin(costo, tier):
        regla = next((m for m in margenes if m.tierCliente == tier), None)
        if not regla:
            return None
        multiplicador = regla.multiplicador or 1
        gasto_fijo = regla.gastoFijo or 0
        return (costo * multiplicador) + gasto_fijo
    
    return {
        'precioVentaFab': apply_margin(costo_base, 'FABRICANTE'),
        'precioVentaInt': apply_margin(costo_base, 'INTERMEDIARIO'),
        'precioVentaFin': apply_margin(costo_base, 'CLIENTE FINAL'),
    }
```

### Cálculo de Totales en Presupuesto/Pedido

```python
def calculate_totals(items, margin_id, config):
    """
    Calcula subtotal, tax y total de un documento.
    """
    # IVA desde configuración
    iva_rate = float(config.get('iva_rate', 0.21))
    
    # Subtotal base (suma de costos)
    subtotal_base = sum(
        (item.quantity or 0) * (item.unitPrice or 0)
        for item in items
    )
    
    # Peso total
    peso_total = sum(
        (item.quantity or 0) * (item.pesoUnitario or 0)
        for item in items
    )
    
    # Aplicar margen
    subtotal_con_margen = subtotal_base
    if margin_id:
        regla = ReglaMargen.get(id=margin_id)
        if regla:
            multiplicador = regla.multiplicador or 1
            gasto_fijo = regla.gastoFijo or 0
            subtotal_con_margen = (subtotal_base * multiplicador) + gasto_fijo
    
    # Calcular IVA
    tax = subtotal_con_margen * iva_rate
    total = subtotal_con_margen + tax
    
    return {
        'subtotal': round(subtotal_con_margen, 2),
        'tax': round(tax, 2),
        'total': round(total, 2),
        'pesoTotal': round(peso_total, 3)
    }
```

### Cálculo de Costo Prorrateado en Pedido Proveedor

```python
def calculate_prorated_cost(pedido):
    """
    Calcula el costo por metro prorrateado incluyendo gastos.
    Para pedidos de importación: convierte divisas y prorretea gastos.
    """
    if pedido.estado == 'Recibido':
        # Ya guardado en bobinas
        return pedido.bobinas
    
    tasa_cambio = pedido.tasaCambio or 1
    gastos_totales = pedido.gastosTotales or 0
    
    # Costo total de bobinas (en divisa original)
    coste_total_bobinas = sum(
        b.precioMetro * (b.largo or 0)
        for b in pedido.bobinas
    )
    
    # Añadir gastos
    coste_total_divisa = coste_total_bobinas + gastos_totales
    
    # Convertir a euros
    coste_total_euros = coste_total_divisa * tasa_cambio
    
    # Total metros
    total_metros = sum(b.largo or 0 for b in pedido.bobinas)
    
    # Costo prorrateado
    if total_metros > 0:
        coste_por_metro = coste_total_euros / total_metros
    else:
        coste_por_metro = 0
    
    # Asignar a cada bobina
    for bobina in pedido.bobinas:
        bobina.costoFinalMetro = coste_por_metro
    
    return pedido.bobinas
```

---

## 🖥️ DETALLE DE INTERFAZ Y MÓDULOS

Esta sección describe con precisión milimétrica los campos, validaciones y componentes específicos de cada pantalla de la aplicación.

### 1. Dashboard Principal (`/`)
- **Header**: Título "Dashboard", Botón de búsqueda global.
- **KPIs (Tarjetas Superiores)**:
  - *Total Pedidos Cliente*: Conteo total.
  - *Total Presupuestos*: Conteo total.
  - *Pedidos Proveedor Pendientes*: Conteo de pedidos en estado 'Pendiente'.
- **Widgets Centrales**:
  - **Tablón de Notas**: Grid de post-its. Cada nota tiene botón "X" para borrar. Input de texto simple para añadir.
  - **Niveles de Stock Crítico**: Lista de materiales con `metrosDisponibles < stockMinimo`. Muestra nombre y metros restantes en rojo.
- **Timeline Lateral**:
  - **Movimientos Recientes**: Lista vertical cronológica (Timeline) de los últimos movimientos de almacén. Icono de flecha, tipo de movimiento, cantidad y fecha.

### 2. Calculadora de Piezas (`/calculadora`)
Herramienta central de venta rápida y presupuestación sencilla.
- **Estado Local**: `Material`, `Espesor`, `Margen`, `Dimensiones (Ancho/Largo mm)`, `Cantidad`.
- **Lógica de Interfaz**:
  - Selector de **Material**: Carga lista de API `/api/materiales`.
  - Selector de **Espesor**: Se desbloquea al elegir material. Muestra solo espesores existentes en `TarifaMaterial`.
  - Selector de **Margen**: Dropdown con `ReglaMargen`. Muestra "Descripción (xMultiplicador)". Default: Base (x1.00).
- **Cálculo en Real-Time** (React `useMemo`):
  - `PrecioBaseM2`: De la tarifa.
  - `CosteItem`: Area * PrecioBase.
  - `PrecioUnitarioVenta`: `(CosteItem * Multiplicador) + (GastoFijo / Cantidad)`.
- **Panel Total General**: Suma de precios y pesos de items agregados.
- **Acciones**:
  - **Añadir a Lista**: Botón grande, deshabilitado si cálculo inválido.
  - **Imprimir Presupuesto (PDF)**: Genera PDF neutro (sin logo, estilo "texto plano") usando `jspdf-autotable` theme 'plain'. Columnas: Descripción, Medidas, Cant, P.Unit, Total.

### 3. Módulo de Presupuestos (`/presupuestos`)
- **Vista de Lista**:
  - Dos secciones colapsables: **Aceptados** (verde/azul) y **Borradores** (amarillo/gris).
  - Columnas: Número, Cliente, Fecha, Total, Estado, Acciones (Ver).
- **Vista de Detalle (`/presupuestos/[id]`)**:
  - **Cabecera**: Número, Fecha, Badge de Estado. Dropdown para cambiar estado manualmente.
  - **Info Cliente**: Nombre, Dirección, Email.
  - **Tabla de Items (Lógica Compleja de Renderizado)**:
    - *Columnas Internas (Costos)*: P.Unit Costo, Total Costo.
    - *Columnas Externas (Venta)*: P.Unit Venta (Calculado dinámicamente con margen), Total Venta.
    - El frontend recalcula el precio de venta en tiempo real para mostrarlo: `(Costo * Multiplicador) + (GastoFijo / CantidadTotal)`.
  - **Panel de Totales (Sidebar Derecho)**:
    - Desglose de Costo Base.
    - Línea de "Margen (x1.5)" mostrando el beneficio neto.
    - Línea de "Gasto Fijo" si aplica.
    - Subtotal Venta.
    - IVA (Configurable, default 21%).
    - **Total Final**.
    - **Peso Total** (Dato logístico).
  - **Acciones**:
    - *Descargar PDF*: Cliente side fetch a `/api/presupuestos/[id]/pdf`.
    - *Crear Pedido*: POST a `/api/pedidos/from-presupuesto`. Redirige al nuevo pedido.
    - *Editar*: Navega a form de edición.
    - *Eliminar*.

### 4. Módulo de Pedidos (`/pedidos`)
- **Vista de Lista**:
  - Tabla de **Pedidos Activos** (Pendiente, Enviado).
  - Tabla colapsable de **Históricos** (Completado, Cancelado).
- **Vista de Detalle (`/pedidos/[id]`)**:
  - Similar a Presupuestos pero enfocado en seguimiento.
  - **Estados**: Dropdown con `Pendiente` -> `Enviado` -> `Completado`.
  - **Acciones**:
    - *Marcar como Completado*: Botón rápido directo.
    - *Ver Presupuesto Original*: Si viene de uno, link directo.
    - *Editar*: Abre Modal `ClientOrderForm` en modo edición.

### 5. Módulo de Almacén (`/almacen`)
- **Panel Principal**: Inventario Actual.
  - **Tabla**: Material, Espesor, Metros Disp., Cant. Bobinas, Proveedor.
  - **Acciones por Fila**:
    - *Baja (Restar)*: Abre Modal de Salida.
    - *Historial*: Abre Modal de movimientos filtrados por ese StockID.
- **Panel Lateral**: Timeline de Movimientos Recientes (últimos 10-20).
- **Modal de Entrada (Nuevo Stock)**:
  - Campos: Material, Espesor, Metros Totales, Stock Mínimo, Proveedor, Ubicación.
- **Modal de Salida (Baja)**:
  - Lógica crítica: Permite dar de baja por **Cantidad de Bobinas**.
  - Input: `CantidadBobinas`.
  - Input: `Referencia` (ej: "Pedido #123").
  - Botón "Baja Total": Pone la cantidad de bobinas igual al disponible.

### 6. Módulo de Gestión de Clientes (`/gestion/clientes`)
- **Tabla CRUD**: Lista de clientes.
- **Modal de Edición/Creación**:
  - Campo **Nombre** (Obligatorio).
  - Campo **Categoría** (Crucial para pricing): Select [`FABRICANTE`, `INTERMEDIARIO`, `CLIENTE FINAL`, `NORMAL`].
  - Campos contacto: Email, Dirección, Teléfono.

### 7. Formulario Universal de Pedido/Presupuesto (`ClientOrderForm`)
Componente compartido complejo usado en `/presupuestos/nuevo`, `/pedidos/nuevo` y ediciones.
- **Selector de Cliente**: Autocomplete o Select. Botón "+" para crear cliente rápido inline.
- **Selector de Items**:
  - Buscador de **Productos**: Muestra productos del cliente seleccionado.
  - Al seleccionar producto: Auto-rellena descripcion, precio costo, peso.
  - **Stock Check**: Verifica `/api/stock-info/available-meters`. Muestra punto Verde/Amarillo/Rojo si hay material suficiente para fabricarlo.
- **Selector de Margen Global**: Aplica a todo el documento. Re-calcula totales al cambiar.
- **Notas**: Textarea para observaciones internas o visibles en PDF.

---

## 🔌 API ENDPOINTS

### Clientes
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/clientes` | Lista todos los clientes |
| POST | `/api/clientes` | Crear cliente |
| GET | `/api/clientes/[id]` | Obtener cliente |
| PUT | `/api/clientes/[id]` | Actualizar cliente |
| DELETE | `/api/clientes/[id]` | Eliminar cliente |

### Productos
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/productos?clienteId=` | Lista productos (opcional filtro por cliente) |
| POST | `/api/productos` | Crear producto (calcula precio/peso automático) |
| GET | `/api/productos/[id]` | Obtener producto |
| PUT | `/api/productos/[id]` | Actualizar producto |
| DELETE | `/api/productos/[id]` | Eliminar producto |

### Presupuestos
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/presupuestos?clientId=` | Lista presupuestos |
| POST | `/api/presupuestos` | Crear presupuesto (genera número secuencial) |
| GET | `/api/presupuestos/[id]` | Obtener presupuesto con items y cliente |
| PUT | `/api/presupuestos/[id]` | Actualizar presupuesto |
| DELETE | `/api/presupuestos/[id]` | Eliminar presupuesto |
| GET | `/api/presupuestos/[id]/pdf` | Generar PDF |

### Pedidos
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/pedidos?clientId=` | Lista pedidos |
| POST | `/api/pedidos` | Crear pedido |
| POST | `/api/pedidos/from-presupuesto` | Crear pedido desde presupuesto |
| GET | `/api/pedidos/[id]` | Obtener pedido |
| PUT | `/api/pedidos/[id]` | Actualizar pedido |
| DELETE | `/api/pedidos/[id]` | Eliminar pedido |

### Pedidos Proveedor
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/pedidos-proveedores-data` | Lista con costo prorrateado calculado |
| POST | `/api/pedidos-proveedores-data` | Crear pedido proveedor |
| PUT | `/api/pedidos-proveedores-data/[id]` | Actualizar |
| DELETE | `/api/pedidos-proveedores-data/[id]` | Eliminar |

### Stock y Almacén
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/almacen-stock` | Lista todo el stock con nombres de proveedor |
| POST | `/api/almacen-stock` | Añadir stock manual |
| POST | `/api/almacen-stock?action=salida` | Dar de baja por bobinas |
| GET | `/api/movimientos` | Lista movimientos de stock |
| GET | `/api/movimientos?stockId=` | Movimientos de un stock específico |
| GET | `/api/stock-info/available-meters?material=&espesor=` | Metros disponibles filtrando |
| POST | `/api/stock-management/receive-order` | Recibir pedido proveedor → crear stock |

### Pricing
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/precios` | Lista TarifaMaterial |
| POST | `/api/precios` | Crear tarifa |
| PUT | `/api/precios` | Actualizar tarifa |
| DELETE | `/api/precios` | Eliminar tarifa |
| GET | `/api/pricing/margenes` | Lista ReglaMargen |
| POST | `/api/pricing/margenes` | Crear regla de margen |

### Catálogos
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/materiales` | Lista materiales |
| POST | `/api/materiales` | Crear material |
| GET | `/api/fabricantes` | Lista fabricantes |
| POST | `/api/fabricantes` | Crear fabricante |
| GET | `/api/proveedores` | Lista proveedores |
| POST | `/api/proveedores` | Crear proveedor |
| GET | `/api/configuracion/referencias` | Lista ReferenciaBobina |
| POST | `/api/configuracion/referencias` | Crear referencia |

### Dashboard y Config
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/dashboard` | KPIs, niveles stock, movimientos recientes |
| GET | `/api/config` | Configuración como objeto {key: value} |
| GET | `/api/notas` | Lista notas |
| POST | `/api/notas` | Crear nota |
| DELETE | `/api/notas/[id]` | Eliminar nota |
| GET | `/api/search?q=` | Búsqueda global |

---

## 🎨 COMPONENTES PRINCIPALES

### Componentes de Formulario
1. **ClientOrderForm**: Formulario unificado para Presupuestos y Pedidos
   - Selector de cliente con búsqueda y creación rápida
   - Lista de items con búsqueda de productos
   - Indicador de stock en tiempo real
   - Cálculo de totales con margen
   
2. **PedidoProveedorForm**: Formulario para pedidos a proveedor
   - Selector de proveedor
   - Selector de material
   - Lista de bobinas con referencias
   - Campos condicionales según tipo (Nacional/Importación)

3. **QuickProductForm**: Modal de creación rápida de productos
   - Auto-cálculo de precio y peso
   - Selector dinámico de espesores según material

### Componentes de Visualización
1. **TarifasTable**: Tabla de tarifas con simulador de márgenes
2. **MovimientosRecientesTable**: Timeline de movimientos
3. **NivelesStock**: Indicadores de stock bajo
4. **TablonNotas**: Widget de notas rápidas
5. **KPICard**: Tarjetas de indicadores

### Modales de Búsqueda
1. **ClienteSearchModal**: Búsqueda y selección de clientes
2. **ProductSearchModal**: Búsqueda y selección de productos
3. **ProveedorSearchModal**: Búsqueda de proveedores
4. **ReferenciaSearchModal**: Búsqueda de referencias de bobina

---

## 🔄 PATRONES DE IMPLEMENTACIÓN

### Patrón Singleton para Base de Datos
```javascript
// Evitar múltiples instancias en desarrollo con hot-reload
const globalForPrisma = globalThis;
export const db = globalForPrisma.prisma ?? new PrismaClient();
if (process.env.NODE_ENV !== 'production') {
    globalForPrisma.prisma = db;
}
```

### Manejadores CRUD Genéricos
```javascript
// Función factory para crear handlers CRUD estándar
export function crearManejadoresCRUD(modelName, options = {}, revalidationPath) {
    const model = db[modelName];
    
    const GET = async (request) => {
        const records = await model.findMany(options.findMany || {});
        return NextResponse.json(records);
    };
    
    const POST = async (request) => {
        const data = await request.json();
        const finalData = options.mapearCrear ? options.mapearCrear(data) : data;
        const newRecord = await model.create({ data: finalData });
        if (revalidationPath) revalidatePath(revalidationPath);
        return NextResponse.json(newRecord, { status: 201 });
    };
    
    return { GET, POST };
}
```

### Generación de Números Secuenciales
```javascript
async function getNextNumber(sequenceName, prefix) {
    const newNumber = await db.$transaction(async (tx) => {
        const sequence = await tx.sequence.findUnique({ where: { name: sequenceName } });
        
        if (!sequence) {
            await tx.sequence.create({ data: { name: sequenceName, value: 1 } });
            return 1;
        }
        
        const nextValue = sequence.value + 1;
        await tx.sequence.update({ where: { name: sequenceName }, data: { value: nextValue } });
        return nextValue;
    });
    
    const year = new Date().getFullYear();
    return `${prefix}${year}-${String(newNumber).padStart(3, '0')}`;
}
```

### Manejo de Errores API
```javascript
export const manejarErrorApi = (error) => {
    if (error instanceof Prisma.PrismaClientValidationError) {
        return NextResponse.json({ error: "Datos de entrada inválidos." }, { status: 400 });
    }
    if (error.code === 'P2002') {
        return NextResponse.json({ error: "Registro duplicado." }, { status: 409 });
    }
    if (error.code === 'P2025') {
        return NextResponse.json({ error: "Registro no encontrado." }, { status: 404 });
    }
    return NextResponse.json({ error: "Error interno del servidor." }, { status: 500 });
};
```

---

## 📄 GENERACIÓN DE PDFs

### Presupuesto PDF
El sistema genera PDFs de presupuesto con:
- Cabecera con número y fecha
- Información del cliente
- Tabla de items: Descripción, Medidas, Cantidad, P.Unit, Total
- Desglose de totales con margen
- Nota de validez (15 días)
- Impuestos no incluidos

Librerías utilizadas: jsPDF + jspdf-autotable

---

## 🔐 CONSIDERACIONES DE SEGURIDAD

### Actual
- Sin autenticación implementada
- API pública (solo red local asumida)

### Recomendaciones para Django
- Implementar Django REST Framework con autenticación JWT/Session
- Roles: Admin, Comercial, Almacén
- Permisos por vista y acción
- Auditoría de cambios

---

## 📊 ÍNDICES DE BASE DE DATOS

```sql
-- Stock
CREATE INDEX idx_stock_material ON Stock(material);
CREATE INDEX idx_stock_espesor ON Stock(espesor);
CREATE INDEX idx_stock_material_espesor ON Stock(material, espesor);

-- Pedido
CREATE INDEX idx_pedido_cliente ON Pedido(clienteId);
CREATE INDEX idx_pedido_estado ON Pedido(estado);
CREATE INDEX idx_pedido_fecha ON Pedido(fechaCreacion);

-- Producto
CREATE INDEX idx_producto_cliente ON Producto(clienteId);
CREATE INDEX idx_producto_nombre ON Producto(nombre);
```

---

## 🚀 SCRIPTS DE UTILIDAD

### Backup de Base de Datos
```bash
# scripts/backup.js
mysqldump -u user -p database > backup_$(date +%Y%m%d).sql
```

### Health Check
```bash
# scripts/health-check.js
# Verifica conexión DB, endpoints críticos
```

### Actualización de Servidor
```bash
# scripts/update-server.sh
git pull origin main
npm install
npm run generate
npm run db:migrate
npm run build
pm2 restart all
```

---

## 📝 NOTAS PARA MIGRACIÓN A DJANGO

### Mapeo de Tecnologías Sugerido
| Next.js/React | Django |
|---------------|--------|
| Prisma ORM | Django ORM |
| API Routes | Django REST Framework |
| SWR | Django + htmx / React SPA |
| TailwindCSS + DaisyUI | TailwindCSS + daisyUI / Bootstrap |
| UUID IDs | Django UUID Field |
| Sequence table | Django get_next_value() |

### Consideraciones Especiales
1. **IDs**: El sistema usa UUIDs generados por el cliente (uuid4). En Django, usar `models.UUIDField(default=uuid.uuid4, primary_key=True)`
2. **Secuencias**: Implementar custom sequence o usar paquete `django-sequences`
3. **Transacciones**: Prisma `$transaction` → Django `transaction.atomic()`
4. **Revalidación de caché**: Next.js `revalidatePath` → Django signals o cache invalidation
5. **Cálculos en Frontend**: Migrar lógica de `useMemo` a vistas/serializers de Django si se usa SSR

---

## 📌 RESUMEN DE ENTIDADES

| Entidad | Registros típicos | Criticidad |
|---------|-------------------|------------|
| Cliente | 50-500 | Alta |
| Producto | 100-1000 | Alta |
| TarifaMaterial | 20-50 | Alta |
| ReglaMargen | 3-10 | Alta |
| Presupuesto | 100-5000/año | Alta |
| Pedido | 50-2000/año | Alta |
| PedidoProveedor | 20-200/año | Media |
| Stock | 10-100 | Alta |
| MovimientoStock | 500-5000/año | Media |
| Proveedor | 10-50 | Media |
| ReferenciaBobina | 50-200 | Media |

---

*Documento generado el: 2025-12-10*
*Versión del proyecto analizado: Commit actual en rama main*

---

## 📂 ESTRUCTURA DE ARCHIVOS

```text
.
├── prisma/
│   ├── schema.prisma       # Definición de base de datos y modelos
│   ├── migrations/         # Historial de migraciones
│   └── dev.db             # Base de datos SQLite (desarrollo)
├── public/                 # Archivos estáticos
├── scripts/                # Scripts de mantenimiento y utilidades
├── src/
│   ├── app/               # Next.js App Router (Rutas y Páginas)
│   │   ├── api/           # API Endpoints
│   │   ├── almacen/       # Gestión de stock
│   │   ├── calculadora/   # Calculadora de precios
│   │   ├── configuracion/ # Configuración del sistema
│   │   ├── gestion/       # ABM de entidades base
│   │   ├── pedidos/       # Gestión de pedidos
│   │   ├── presupuestos/  # Gestión de presupuestos
│   │   ├── proveedores/   # Pedidos a proveedor
│   │   ├── tarifas/       # Visualizador de tarifas
│   │   └── page.js        # Dashboard principal
│   ├── components/        # Componentes React reutilizables
│   │   ├── ui/            # Componentes de interfaz base
│   │   ├── forms/         # Formularios complejos
│   │   └── tables/        # Tablas de datos
│   ├── lib/               # Utilidades de backend, DB connection
│   ├── utils/             # Helpers y funciones de utilidad
│   └── data/              # Datos estáticos o seeds
├── package.json           # Dependencias y scripts npm
├── next.config.mjs        # Configuración de Next.js
└── tailwind.config.js     # Configuración de estilos
```
