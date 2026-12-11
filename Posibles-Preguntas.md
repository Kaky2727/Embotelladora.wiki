

##  Arquitectura y Diseño (MVC + DAO + Service)

* **¿Por qué separaste el proyecto en tantas carpetas (`model`, `dao`, `service`, `controller`) en vez de poner todo junto?**
  * Para que cada parte tenga una sola responsabilidad y sea fácil de mantener. Las pantallas (`controller` y `.fxml`) solo muestran datos, `service` revisa las reglas del negocio, y los `dao` son los únicos que hablan con Oracle. Si mañana cambio de base de datos, solo toco los `dao` sin romper las pantallas.
* **¿Qué diferencia hay entre el `DAO` y el `Service`?**
  * El `Service` es el filtro de reglas (por ejemplo, revisar que el RUT del cliente no esté repetido o que haya stock suficiente). El `DAO` es el traductor técnico que convierte objetos Java en sentencias SQL (`INSERT`, `SELECT`, `UPDATE`, `DELETE`) para Oracle.

---

##  Programación Orientada a Objetos (POO)

* **¿Dónde aplicaste Herencia y Polimorfismo?**
  * En los productos: `Producto` es la clase padre con los datos comunes (código, nombre, precio, stock), y de ella heredan `BebidaCarbonatada`, `BebidaNatural` y `AguaEmbotellada`. Gracias al polimorfismo, el inventario guarda y recorre todos los productos en una misma lista de tipo `Producto`, y en `OracleProductoDAO` el método `mapearProducto()` identifica el tipo de bebida desde la tabla y reconstruye la subclase exacta.
* **¿Para qué creaste excepciones propias como `StockInsuficienteException` y `DespachoInvalidoException`?**
  * Para controlar errores propios del negocio sin que el programa se caiga ni muestre mensajes técnicos crudos. Cuando ocurre una de estas excepciones, el controlador la captura y le muestra un aviso claro al usuario en pantalla.
* **¿Para qué sirven las interfaces `Gestionable` y `GestionInventario`?**
  * Funcionan como contratos que obligan a implementar ciertos métodos clave en el sistema, asegurando un comportamiento uniforme sin depender de cómo esté programado cada detalle por dentro.

---

##  Base de Datos y Oracle Cloud

* **¿Cómo aseguraste las credenciales y la conexión a Oracle Cloud?**
  * Centralicé la conexión en `OracleConnectionManager`, que tiene las credenciales marcadas como `private` para que ninguna otra clase pueda leerlas, y un constructor privado para evitar crear copias innecesarias. Además, el archivo `.gitignore` bloquea la carpeta del Wallet para que nunca se suba al repositorio público de GitHub.
* **¿Qué pasa si falla la conexión o hay un error justo a mitad de confirmar un despacho?**
  * El proceso es **atómico**: al confirmar un despacho se desactiva el autoguardado (`setAutoCommit(false)`), se guarda el despacho, sus detalles y se descuenta el stock. Si cualquier paso falla o falta stock en uno de los productos, se ejecuta `conn.rollback()`, deshaciendo todo para que nunca quede un despacho guardado a medias ni el inventario descuadrado.
* **¿Por qué usas `PreparedStatement` con signos `?` en las consultas SQL?**
  * Para evitar ataques de inyección SQL y asegurar que Java envíe cada dato (textos, números, fechas) en el formato exacto que espera la tabla de Oracle.

---

##  Reglas del Negocio (Despachos)

* **¿Se puede modificar un despacho después de confirmarlo o cancelarlo?**
  * No. Un despacho nace en estado `PENDIENTE`, donde sí permite agregar o sumar productos. Una vez que pasa a `CONFIRMADO` (tras descontar stock) o `CANCELADO`, queda bloqueado y cualquier intento de edición lanza `DespachoInvalidoException`.
