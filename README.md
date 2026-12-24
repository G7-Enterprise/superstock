# SuperStock — Beta pública

> ⚠️ **ESTA ES UNA VERSIÓN DE PRUEBA (BETA)**
> SuperStock está en fase beta. Puede contener errores. **Si encuentras un fallo, repórtalo** — tu reporte nos ayuda a corregirlo antes del lanzamiento comercial.

[![License: Propietario](https://img.shields.io/badge/Licencia-Propietario-red)](LICENSE)

---


<p align="center">
<img src="assets/portada-windows.png" alt="SuperStock — Punto de venta e inventario para Windows" width="720">
</p>

▶️ **[Ver el video de presentación](https://g7-enterprise.github.io/superstock/assets/video-superstock.mp4)** — SuperStock en acción

## 🌐 Idiomas

- **Español** — este archivo
- [English](README.en.md) · [Italiano](README.it.md) · [Français](README.fr.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

El **instalador** incluye además **português (Brasil)** — 7 idiomas en total.

---

## ¿Qué es SuperStock?

SuperStock es un sistema de punto de venta e inventario para Windows con:

- 💰 **Caja y ventas** — tickets, pagos mixtos, crédito, devoluciones, cierres de turno
- 📦 **Inventario por lotes** — entradas, salidas, stock mínimo, mermas, apartados con anticipo
- 👥 **Clientes y crédito** — cartera, agenda, historial de compras
- 📱 **App móvil Android** — catálogo, pedidos desde el teléfono, cola de cobros en la Master
- 🌐 **Red Master/Esclavo** — una tienda central y varias cajas autónomas que sincronizan
- 🧾 **Catálogo web HTML/PDF** — para publicar tu tienda en línea
- 🧑‍💼 **RRHH** — empleados, fichaje, horarios, vacaciones, evaluaciones, nómina
- 🌍 **Interfaz en 6 idiomas** + **manual interactivo** con voz en 6 idiomas
- 🔒 **Licencias por equipo** con prueba gratuita de 30 días

---

## 📥 Requisitos

| Componente | Requisito |
|---|---|
| Sistema | Windows 10/11 (64 bits) |
| Base de datos | [XAMPP](https://www.apachefriends.org/) con **MySQL** (puerto 3306) — [descarga oficial](https://www.apachefriends.org/download.html) |
| Red (opcional) | Para modo Master/Esclavo: red local entre equipos |
| Móvil (opcional) | Android 8+ para la app SuperStock Mobile |

> **No incluyas XAMPP en la prueba si ya tienes MySQL/MariaDB** — solo necesitas el servicio corriendo en el puerto 3306.


📖 **[Manual interactivo en línea](https://g7-enterprise.github.io/superstock/manual/)** — disponible en 6 idiomas con lectura de voz.

⬇️ **[Descargar XAMPP](https://www.apachefriends.org/download.html)** — elige el instalador para Windows.

---

## 🚀 Instalación (resumen)

1. Instala **XAMPP** y arranca **MySQL** desde el panel de control.
2. Ejecuta `SuperStock_Network_Setup_vX.X.X.exe` → elige idioma → **Master** (tienda única) o **Slave** (caja autónoma que se conecta a una Master).
3. Al primer arranque, el asistente te pedirá los **datos de la empresa** (el `tenant_id` se genera solo), el **RUC** y el **usuario administrador**.
4. El programa crea la base de datos automáticamente.

> El **tenant_id** identifica tu empresa en la nube. No lo compartas ni lo cambies manualmente.

📖 **Manual completo**: se instala junto al programa (`MANUAL_SUPERSTOCK_INTERACTIVO_*.html`) y también está disponible en el menú de ayuda, con selector de idioma y lectura de voz.

---

## 📱 App móvil

<p align="center">
<img src="assets/portada-android.png" alt="SuperStock Mobile para Android" width="360">
</p>


`SuperStock_Mobile.apk` — catálogo, pedidos y cobros desde Android, funciona desde cualquier lugar con internet. Vinculación por **código** generado en el Master (Licencias móviles) o por QR/red local.

---

## 🐛 Cómo reportar errores (¡importante!)

Abre un **Issue** en este repo con:

- [ ] **Versión** del programa (aparece en el título de la ventana / `version.json`)
- [ ] **Qué hacías** (ej: "cancelar venta", "cambiar idioma a alemán")
- [ ] **Qué pasó** (texto exacto del error o comportamiento raro)
- [ ] **Captura de pantalla** si aplica
- [ ] **Logs**: búscalos en la carpeta de instalación (`logs/` o junto al exe) y adjunta el más reciente

Plantilla rápida:

```
Versión: 4.6.xxx
Pasos: 1) ... 2) ...
Resultado esperado: ...
Resultado actual: ...
```

---

<details>
<summary>🔍 Palabras clave y criterios de búsqueda</summary>

SuperStock es un **sistema de punto de venta (POS) e inventario** para Windows y Android, multimoneda (USD/NIO), con facturación, control de stock, clientes, crédito y sincronización móvil.

### Por funcionalidad
sistema de inventario · control de inventario · punto de venta · software de facturación · caja registradora · control de stock y cobros · facturación multimoneda · POS dólares y córdobas · cálculo de tasa de cambio · cobro mixto efectivo/tarjeta/crédito · control de mermas y devoluciones · catálogo de productos con imagen · control de fechas de caducidad · gestión de clientes y cartera de crédito · agenda de clientes · cierre de caja · exento de IVA · descuentos por porcentaje y monto · inventario por lotes · apartados con anticipo · RRHH y nómina · sincronización móvil · integración con WhatsApp · control de usuarios y permisos

### Por tipo de negocio
software para tiendas de ropa · boutiques · perfumerías y cosméticos · farmacias · supermercados y minimarkets · ferreterías · distribuidoras · comercios minoristas (retail) · pymes · erp para negocios

### Por región e idioma
sistema de facturación Nicaragua · POS Nicaragua (córdobas y dólares) · software de inventario en español · sistema de caja en español · control de stock Latinoamérica

### En inglés
inventory management system · point of sale (POS) software · stock control system · billing and invoicing software · multichannel retail POS · desktop POS application · multi-user POS over LAN · Android POS companion app

</details>

---

## ⚖️ Aviso legal — BETA

- Esta es una **versión de prueba** sin garantía. Usa **datos de prueba**, no datos reales de clientes.
- El programa está protegido por licencia: cada PC se identifica por hardware y tiene **30 días de prueba**.
- No redistribuyas el instalador como propio ni elimines los avisos de licencia.
- Los errores encontrados durante la beta serán corregidos antes del lanzamiento comercial.

© 2026 G7 Enterprise — Todos los derechos reservados.
