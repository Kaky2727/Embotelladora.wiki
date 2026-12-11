# 🗄️ Persistencia y Conexión a Oracle Cloud

## 🔐 Conexión Segura (`OracleConnectionManager`)
* **Clase de utilidad pura:** Tiene constructor privado (`private OracleConnectionManager()`) y métodos estáticos (`getConnection()`), evitando instancias innecesarias.
* **Autenticación por Wallet:** Utiliza la propiedad `TNS_ADMIN` apuntando a la carpeta local del Wallet descomprimido (`cwallet.sso`, `tnsnames.ora`) y el alias correspondiente (`secuela_high`).
* **Seguridad en Git:** El `.gitignore` excluye archivos sensibles del Wallet y credenciales locales.

---

## 🔄 Patrón DAO y Transacciones Atómicas
* **Consultas Parametrizadas (`PreparedStatement`):** Todas las operaciones CRUD usan signos `?` para evitar inyección SQL y mapear tipos de datos con seguridad.
* **Atomicidad en Despachos (`commit` / `rollback`):**
  Al confirmar un despacho se ejecutan múltiples operaciones en cadena (guardar cabecera, insertar detalles y descontar stock de cada producto):
  1. Se desactiva el guardado automático (`conn.setAutoCommit(false)`).
  2. Si todas las inserciones y descuentos de stock tienen éxito, se confirma con `conn.commit()`.
  3. Si ocurre cualquier fallo o falta de stock a mitad del proceso, `conn.rollback()` revierte todo para que nunca quede un despacho guardado a medias ni stock descuadrado.
