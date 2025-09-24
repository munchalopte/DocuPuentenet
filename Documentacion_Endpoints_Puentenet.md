# Documentación de Endpoints - Puentenet
## Relevamiento Septiembre 2025

---

## 📋 Índice
1. [Endpoints de Login y Autenticación](#endpoints-de-login-y-autenticación)
2. [Endpoints de BTrader](#endpoints-de-btrader)
3. [Endpoints de Chatbot](#endpoints-de-chatbot)
4. [Endpoints de Descarga de PDF](#endpoints-de-descarga-de-pdf)
5. [Resumen de Estados](#resumen-de-estados)

---

## 🔐 Endpoints de Login y Autenticación

### 1. Validación de Login
**Endpoint:** `POST /usuario/login/validar`

**Descripción:** Pre-validador del login que decide si el usuario debe ir a PIN, cambio de contraseña o proceder al login estándar de Spring Security.

**Request:**
```json
{
  "tipoDocumento": "DNI",
  "numeroDocumento": "123456789",
  "usuario": "admin",
  "password": "123456789"
}
```

**Response:**
```
redirect:/j_spring_security_check
```

**Estado:** ✅ Verificado

---

### 2. Login Spring Security
**Endpoint:** `POST /j_spring_security_check`

**Descripción:** Endpoint de Spring Security que procesa el login real.

**Request (x-www-form-urlencoded):**
```
j_username=cliente
j_password=123456789
j_tipo_documento=DNI
j_numero_documento=123456789
```

**Response:**
```
JSESSIONID
```

**Estado:** ✅ Verificado

---

## 🏦 Endpoints de BTrader

### 1. Login BTrader
**Endpoint:** `POST /api/btlogin`

**Descripción:** Login BTrader (documento + usuario + contraseña).

**Request:**
```json
{
  "tipoDni": "String",
  "dni": "String",
  "user": "String (email)",
  "pass": "String"
}
```

**Response:**
- `200 OK` - Login exitoso
- `401 Unauthorized` - Credenciales incorrectas
- `403 Forbidden` - Requiere acciones previas (crear preguntas de seguridad o reestablecer contraseña) con URL de continuación

**Estado:** ⚠️ En desuso, pero manteniendo el código

---

### 2. Crear Cuenta BTrader
**Endpoint:** `POST /api/crearcuenta`

**Descripción:** Alta vía BTrader. Crea cuenta comitente, usuario y participación titular si no existen.

**Request:**
```json
{
  "tipoDni": "String",
  "dni": "String",
  "user": "String (email)",
  "pass": "String",
  "numeroCuenta": "Long"
}
```

**Response:**
```json
{
  "status": "SUCCESS|FAIL",
  "message": "String",
  "cuentaCreada": "Boolean",
  "usuarioCreado": "Boolean"
}
```

**Estado:** ⚠️ En desuso, pero manteniendo el código

---

## 🤖 Endpoints de Chatbot

### 1. Reset de Contraseña
**Endpoint:** `POST /api/reset`

**Descripción:** Inicia el proceso de blanqueo/recupero para un usuario encontrado por documento; genera y envía un ticket por mail si corresponde.

**Request (x-www-form-urlencoded):**
```
tipo: DNI | IRPC | CI | LC | LE | PASAPORTE | CUIT | CUIL
numero: cadena alfanumérica (documento)
```

**Response:**
- `OK (00)`: `{ email: null, tel: null, error: "00 - OK" }`
- `Formato inválido (01)`: `"01 - Formato invalido"`
- `No registrado (02)`: `"02 - No registrado"`
- `No tiene usuario (04)`: `"04 - No tiene usuario"`
- `Error enviando email (05)`: `"05 - Error enviando email"`

**Estado:** ❌ Comentado (Se desactivó manteniendo el código)

---

### 2. Obtener Asesor Financiero
**Endpoint:** `POST /api/get-fa`

**Descripción:** Devuelve los datos de contacto del asesor financiero (FA) asignado al cliente a partir del documento.

**Request (x-www-form-urlencoded):**
```
tipo: DNI | IRPC | CI | LC | LE | PASAPORTE | CUIT | CUIL
numero: cadena alfanumérica (documento)
```

**Response:**
- `OK (00)`: `{ email: "<asesor@puentenet...>", tel: "...", error: "00 - OK" }`
- `Formato inválido (01)`: `"01 - Formato invalido"`
- `No registrado (02)`: `"02 - No registrado"`
- `Sin cuentas (03)`: `"03 - No tiene cuentas"`

**Estado:** ❌ Comentado (Se desactivó manteniendo el código)

---

## 📄 Endpoints de Descarga de PDF

### 1. Descargar PDF de Movimientos
**Endpoint:** `GET /cuentas/mi-cuenta/descargar-pdf-movimientos`

**Descripción:** Informe de movimientos por rango de fechas para una cuenta.

**Parámetros:**
- `idCuenta` (Long)
- `fechaDesde` (dd/MM/yyyy)
- `fechaHasta` (dd/MM/yyyy)
- `descripcion` (String)
- `mostrarDenominacion` (Boolean)

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ⚠️ Falta verificar

---

### 2. Descargar PDF de Movimiento Individual
**Endpoint:** `GET /cuentas/mi-cuenta/descargar-pdf-movimiento`

**Descripción:** Boleto/comprobante de un movimiento puntual.

**Parámetros:**
- `idCuenta` (Long)
- `idMovimiento` (Long)

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ✅ Verificado

---

### 3. Descargar PDF de Estado de Cuenta
**Endpoint:** `GET /cuentas/mi-cuenta/descargar-pdf-estado-cuenta`

**Descripción:** Estado de cuenta del período (carátula, tenencias, posición, gráficos, opcional flujo de fondos).

**Parámetros:**
- `idCuenta` (Long)
- `fecha` (dd/MM/yyyy)
- `mostrarDenominacion` (Boolean)
- `adjuntarFlujoFondos` (Boolean)
- `precioPromedioCompra` (Boolean)

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ✅ Verificado

---

### 4. Descargar PDF Período Fiscal
**Endpoint:** `GET /cuentas/mi-cuenta/descargar-pdf-periodo-fisca`

**Descripción:** Estado de cuenta + movimientos del año fiscal (1/1 a 31/12 del año de `fecha`).

**Parámetros:**
- `idCuenta` (Long)
- `fecha` (dd/MM/yyyy)

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ⚠️ Falta verificar

---

### 5. Descargar PDF Comprobantes Seleccionados
**Endpoint:** `GET /cuentas/mi-cuenta/descargar-pdf-comprobantes-seleccionados`

**Descripción:** Descargar múltiples comprobantes fusionados (máx 10), seleccionados previamente en sesión.

**Parámetros:**
- `idCuenta` (Long)
- `comprobantes` (Long[])

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ⚠️ Falta verificar

---

### 6. Exportar Flujo de Fondos
**Endpoint:** `GET /herramientas/flujo-de-fondos/exportar`

**Descripción:** Exportar a PDF el flujo de fondos calculado para una cartera de bonos.

**Parámetros:**
- `jsonBonosYCantidades` (String) - JSON { bonoId: cantidad, ... }

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ⚠️ Falta verificar

---

### 7. Exportar Precios a PDF
**Endpoint:** `POST /herramientas/exportar-precios/pdf`

**Descripción:** Exportar precios (rango de fechas e instrumentos) a PDF.

**Request:**
```json
{
  "desde": "dd/MM/yyyy",
  "hasta": "dd/MM/yyyy",
  "instrumentos": [
    { "id": "Long", "tipo": "String" }
  ]
}
```

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ⚠️ Falta verificar

---

### 8. Descargar Formulario PDF
**Endpoint:** `GET /info/formularios/get`

**Descripción:** Descargar un formulario PDF (desde FS configurado).

**Parámetros:**
- `id` (Long)

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ⚠️ Falta verificar

---

### 9. Descargar PDF de Prensa
**Endpoint:** `GET /prensa/pdf-prensa`

**Descripción:** Descargar un PDF de prensa.

**Parámetros:**
- `nombre` (String)

**Headers:**
```
Accept: application/pdf
Cookie: JSESSIONID={{new_session_id}}
```

**Response:** PDF

**Estado:** ⚠️ Falta verificar

---

## 📊 Resumen de Estados

### ✅ Endpoints Verificados (3)
- `POST /usuario/login/validar`
- `POST /j_spring_security_check`
- `GET /cuentas/mi-cuenta/descargar-pdf-movimiento`
- `GET /cuentas/mi-cuenta/descargar-pdf-estado-cuenta`

### ⚠️ Endpoints en Desuso (2)
- `POST /api/btlogin`
- `POST /api/crearcuenta`

### ❌ Endpoints Desactivados (2)
- `POST /api/reset`
- `POST /api/get-fa`

### ⚠️ Endpoints Pendientes de Verificación (7)
- `GET /cuentas/mi-cuenta/descargar-pdf-movimientos`
- `GET /cuentas/mi-cuenta/descargar-pdf-periodo-fisca`
- `GET /cuentas/mi-cuenta/descargar-pdf-comprobantes-seleccionados`
- `GET /herramientas/flujo-de-fondos/exportar`
- `POST /herramientas/exportar-precios/pdf`
- `GET /info/formularios/get`
- `GET /prensa/pdf-prensa`

---

## 🔍 Observaciones Generales

1. **Autenticación:** Todos los endpoints de PDF requieren autenticación mediante `JSESSIONID`
2. **Formato de Fechas:** Se utiliza el formato `dd/MM/yyyy` en la mayoría de endpoints
3. **Tipos de Documento:** Se soportan múltiples tipos: DNI, IRPC, CI, LC, LE, PASAPORTE, CUIT, CUIL
4. **Endpoints Legacy:** Varios endpoints de BTrader y Chatbot están en desuso pero mantienen el código
5. **Verificación Pendiente:** La mayoría de endpoints de PDF necesitan verificación adicional

---

*Documentación generada a partir del relevamiento de Septiembre 2025*
