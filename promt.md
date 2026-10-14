```text
# PROMPT PARA AGENTE: CREAR DESDE CERO UN SISTEMA DE GESTIÓN DE SEGUROS

Actúa como desarrollador sénior especializado en Java 26, JavaFX, Maven, MySQL/JDBC, JUnit 5 y arquitectura hexagonal. Crea desde cero, en el workspace actual, un sistema de escritorio para gestionar seguros de vida y de vehículo.

El workspace puede estar vacío. No presupongas que ya existen archivos ni código. Inspecciona primero su contenido y crea la estructura necesaria. Si encuentras archivos existentes, consérvalos salvo que sean incompatibles; no sobrescribas cambios del usuario sin revisarlos.

El repositorio `https://github.com/jsyh1/Hexagonal.git` es únicamente una referencia de organización arquitectónica. No lo modifiques ni copies su lógica funcional. No hagas commits, push ni operaciones remotas.

## 1. Inspección y diseño inicial

Antes de editar:

1. Examina el workspace y las instrucciones locales.
2. Comprueba las versiones disponibles de Java, Maven y las herramientas de pruebas.
3. Si necesitas consultar el repositorio de referencia, hazlo en modo de solo lectura.
4. Presenta un resumen breve de la estructura encontrada, el diseño propuesto y las verificaciones posibles.
5. No declares exitosas compilaciones, pruebas, conexión MySQL ni ejecución visual antes de realizarlas.

## 2. Tecnologías y estructura

Utiliza:

- Java 26.
- Maven, no Gradle.
- JavaFX 26 con FXML.
- MySQL y JDBC con MySQL Connector/J.
- JUnit 5.
- Javadoc en español.
- Diagramas PlantUML editables.

Conserva esta organización de paquetes, incluida la escritura `aplication` con una sola “p”:

```text
src/main/java/
  `module-info.java`
  co/edu/poli/aplication/
    domain/model/
    port/in/
    port/out/
    service/
  co/edu/poli/infrastructure/
    persistence/
    ui/
  co/edu/poli/vista/App.java
`vista.fxml`
src/test/java/
docs/database/
docs/uml/
`pom.xml`
`README.md`
.gitignore
`.env.example`
```

No introduzcas Spring Boot, Quarkus ni frameworks ajenos a estos requisitos. Configura Maven para Java 26, JavaFX, JUnit, Connector/J, ejecución de `co.edu.poli.vista.App` y generación de Javadoc. Asegura que `module-info.java`, FXML, controlador y clase principal estén correctamente vinculados.

## 3. Modelo de dominio obligatorio

Implementa entidades validadas, con Javadoc y sin dependencias de JavaFX, JDBC o MySQL:

- `Seguro`, abstracto:
  - `id` técnico para CRUD.
  - `numeroPoliza: String`, obligatorio y único en persistencia.
  - `fechaExpedicion: LocalDate`, obligatoria.
  - `valor: BigDecimal`, obligatorio y no negativo.
  - `estado: EstadoSeguro`.
  - relación con `Asegurado`.
- `SeguroVida extends Seguro`:
  - `nombreBeneficiario: String`, obligatorio.
  - `parentesco: String`, obligatorio.
- `SeguroVehiculo extends Seguro`:
  - `marca: String`, obligatoria.
- `Asegurado`:
  - `id` técnico.
  - `identificacion: String`, obligatoria y única.
  - `nombre: String`, obligatorio.
  - `correoElectronico: String`, obligatorio y validado con una regla básica.
- `EstadoSeguro`: incluye estados adecuados, por ejemplo `ACTIVO`, `VENCIDO`, `CANCELADO` y `PENDIENTE`.

No agregues como campos funcionales `nombre` o `descripcion` del seguro, `fechaInicio`, `fechaFin`, `valorPrima`, `valorCobertura`, `placa`, `modelo` ni `valorAsegurado`. No confundas fecha de expedición con fecha de inicio de vigencia. No omitas `parentesco`.

No agregues transiciones de estado que bloqueen actualizaciones legítimas del CRUD. Un mismo asegurado puede tener varias pólizas.

## 4. Arquitectura hexagonal y operaciones

Define puertos de entrada individuales en `co.edu.poli.aplication.port.in` para:

- Crear seguro.
- Consultar seguro por ID.
- Consultar seguro por número de póliza.
- Listar seguros.
- Actualizar seguro.
- Eliminar seguro.
- Listar asegurados disponibles.

Define `SeguroRepository` en `co.edu.poli.aplication.port.out`, usando tipos del dominio y `Optional` cuando corresponda.

Implementa los casos de uso en `co.edu.poli.aplication.service`. Los servicios deben depender de `SeguroRepository`, nunca de `MysqlSeguroRepository`. No crees una interfaz DAO paralela.

## 5. Persistencia MySQL

Crea `MysqlSeguroRepository` con JDBC y consultas parametrizadas. Usa `PreparedStatement`, `try-with-resources`, manejo comprensible de errores y transacciones para operaciones que modifiquen la tabla común y una tabla de subtipo.

El esquema nuevo debe contener:

- `asegurados`: `id`, `identificacion` única, `nombre`, `correo_electronico`.
- `seguros`: `id`, `numero_poliza` único, `fecha_expedicion`, `valor DECIMAL`, `estado`, `tipo`, `asegurado_id`.
- `seguros_vida`: `seguro_id`, `nombre_beneficiario`, `parentesco`.
- `seguros_vehiculo`: `seguro_id`, `marca`.

Incluye claves primarias/foráneas, restricciones sobre campos obligatorios y valores, y un índice útil para consultas. Permite varias pólizas por asegurado. Guarda el esquema en `docs/database/schema.sql`.

Al crear y consultar, persiste y reconstruye los subtipos correctamente. Al cambiar un seguro de vida a vehículo o viceversa durante una actualización, elimina el detalle anterior e inserta el nuevo en una transacción, sin dejar filas huérfanas o detalles de ambos subtipos.

No implementes CRUD de asegurados en la interfaz. El catálogo puede incluir datos ficticios claramente identificados para instalación y prueba.

## 6. Configuración y seguridad

La aplicación debe leer configuración desde variables de entorno o `.env`:

```text
DB_HOST
DB_PORT
DB_NAME
DB_USER
DB_PASSWORD
```

- No pongas usuario ni contraseña predeterminados en el código.
- Crea `.env.example` con valores ficticios.
- Ignora `.env` y credenciales locales en `.gitignore`.
- No leas ni muestres valores secretos en terminal, README o informe.
- Si aparece una credencial codificada o expuesta, quítala del código y recomienda rotarla si pudo ser real.

Si se descubre una base de datos anterior, no ejecutes operaciones destructivas. No agregues una migración salvo que sea necesaria; si lo es, crea scripts separados y aditivos, conserva columnas/datos anteriores y documenta qué valores requieren captura manual. Nunca conviertas datos semánticamente distintos ni inventes fechas o parentescos.

## 7. Interfaz JavaFX

Implementa `Controller` en `co.edu.poli.infrastructure.ui` y `vista.fxml` con:

Campos comunes:
- Número de póliza.
- Fecha de expedición.
- Valor.
- Estado.
- Asegurado.

Para vida:
- Nombre del beneficiario.
- Parentesco.

Para vehículo:
- Marca.

Los campos específicos deben cambiar según el tipo seleccionado. La interfaz debe permitir crear, consultar por ID o póliza, listar, actualizar y eliminar. Muestra mensajes comprensibles para validaciones y errores.

Selecciona asegurados desde el catálogo MySQL; no agregues botones para crear, modificar o eliminar asegurados. Al cargar una póliza para editar, selecciona al asegurado por ID, no por identidad de objeto.

## 8. Pruebas automatizadas

Crea pruebas unitarias que no necesiten MySQL para validar:

- Campos obligatorios, identificación, correo y marca.
- Herencia y tipos concretos.
- `BigDecimal`, `LocalDate` y `EstadoSeguro`.
- Creación, búsqueda, actualización, eliminación y duplicidad de póliza en servicios.

Crea `MysqlSeguroRepositoryIT` como prueba separada de integración, activada explícitamente mediante `-Dmysql.integration=true`. Debe comprobar:

- Crear y recuperar ambos subtipos.
- Persistir beneficiario y parentesco.
- Persistir la marca.
- Relación entre póliza y asegurado.
- Varias pólizas para el mismo asegurado.
- Actualización, incluido el cambio entre subtipos.
- Consistencia de las tablas de detalle.
- Conservación del asegurado y eliminación efectiva de la póliza.

No marques una prueba como exitosa si no se ejecutó.

## 9. Diagramas y documentación

Crea los siguientes diagramas PlantUML editables y coherentes con las clases reales:

- `docs/uml/diagrama-clases-seguros.puml`
- `docs/uml/arquitectura-hexagonal.puml`
- `docs/uml/persistencia-servicios.puml`

Representa entidades, relaciones, herencia, casos de uso, servicios, `SeguroRepository` y el adaptador MySQL. No incluyas atributos retirados, clases inexistentes ni interfaces DAO duplicadas. Comprueba que PlantUML pueda procesarlos y renderizarlos cuando la herramienta esté disponible.

El README debe documentar:

- Descripción, funcionalidades y tecnologías.
- Estructura de paquetes y arquitectura hexagonal.
- Entidades y atributos definitivos.
- Configuración de MySQL y variables de entorno.
- Creación del esquema.
- Compilación, ejecución y pruebas.
- Operaciones CRUD.
- Enlaces a los tres diagramas.
- Limitaciones verificadas.

Documenta las clases, interfaces, servicios y adaptadores públicos modificados mediante Javadoc en español. No documentes funcionalidades inexistentes.

## 10. Verificación final

Con JDK 26 activo, ejecuta:

```bash
mvn clean test
mvn clean package javadoc:javadoc
mvn -Dmysql.integration=true -Dtest=MysqlSeguroRepositoryIT test
```

Ejecuta la integración contra MySQL configurado con `docs/database/schema.sql`. Verifica los enlaces de IDs y eventos de FXML contra el controlador. Ejecuta visualmente JavaFX solo cuando haya entorno gráfico; si no lo hay, informa que la interfaz no se probó visualmente, aunque el FXML compile o sea XML válido.

Comprueba también:

- Que no queden campos retirados en dominio, JDBC, interfaz ni UML.
- Que el README corresponda al código.
- Que `.env` esté ignorado y no haya secretos versionados.
- Que `git diff --check` pase.
- Que no se hayan realizado cambios remotos.

## 11. Informe final

Entrega un informe con archivos creados/modificados, entidades, esquema, interfaz, diagramas, README, resultados reales de Maven/Javadoc/pruebas, estado de la integración MySQL y limitaciones pendientes.

No declares el proyecto terminado si una verificación requerida no se pudo ejecutar. No inventes resultados.
```

Ese prompt sí está orientado a crear la estructura completa en un workspace vacío y también contempla adaptar archivos si ya existen.