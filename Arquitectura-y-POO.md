# 🏗️ Arquitectura y Programación Orientada a Objetos

El proyecto separa estrictamente la interfaz visual, la lógica de negocio y el acceso a datos:

| Paquete | Responsabilidad | Clases Principales |
| :--- | :--- | :--- |
| `model` | Entidades del dominio, contratos y estados | `Producto`, `BebidaCarbonatada`, `BebidaNatural`, `AguaEmbotellada`, `Cliente`, `Despacho`, `DetalleDespacho`, `EstadoDespacho`, `Gestionable`, `GestionInventario` |
| `dao` | Traducción entre objetos Java y tablas SQL | `ProductoDAO`, `OracleProductoDAO`, `ClienteDAO`, `OracleClienteDAO`, `DespachoDAO`, `OracleDespachoDAO` |
| `repository` | Abstracción intermedia entre DAO y Service | Repositorios de productos, clientes y despachos |
| `service` | Reglas de negocio y validaciones previas | `ProductoService`, `ClienteService`, `DespachoService` |
| `controller` | Manejo de eventos de la interfaz JavaFX | `MainController`, `ClienteDialogController` |
| `exception` | Manejo controlado de errores del dominio | `DespachoInvalidoException`, `StockInsuficienteException` |
| `util` | Herramientas transversales | `OracleConnectionManager` |

---

## 💡 Pilares POO Aplicados (Puntos clave para explicar)

* **Herencia y Clases Abstractas:** `Producto` define los atributos y reglas base (código, nombre, precio, stock, tamaño). Sus tres subclases (`BebidaCarbonatada`, `BebidaNatural`, `AguaEmbotellada`) heredan esa estructura y añaden sus atributos propios.
* **Polimorfismo:** Al consultar o listar inventario, el sistema maneja colecciones tipadas de `Producto`. El método `mapearProducto()` en `OracleProductoDAO` reconstruye dinámicamente la subclase exacta según el discriminador de la tabla (`CARBONATADA`, `NATURAL`, `AGUA`).
* **Interfaces (`Gestionable`, `GestionInventario`):** Definen contratos obligatorios de comportamiento sin acoplar la implementación.
* **Encapsulamiento:** Atributos privados con validaciones en sus *setters* y credenciales ocultas (`private static final`) en `OracleConnectionManager`.
