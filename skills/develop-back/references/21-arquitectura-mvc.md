## 21. Arquitectura MVC (Controller → Service → `IDbManager`)

Segunda forma de la solución, junto a la de §1 (Clean, con Onion como variante, §1.5). Leer antes de la primera
edición en un repo MVC (§21.1) o cuando en un repo nuevo se elige MVC.

En un repo MVC esta referencia **reemplaza** a 01 §1 a §1.2 y §1.4, 03, 04, 05 §5.1 a §5.3, 06 y 07. El resto
de la skill rige igual (seguridad, flujo de trabajo, agente, configuración, SPs, contrato); qué aplica y qué no,
en §21.7. Los ejemplos usan `Corp.Helper` y `Corp.Data` como placeholder de las librerías de la empresa: en el
repo, los nombres reales.

### 21.1 Cuándo es MVC

Un repo es MVC si tiene al menos dos de estos signos:

- Un proyecto de datos (`DataModel` o similar) con `Interfaces/`, `Service/` y `Models/`, sin `Application` ni `Domain`.
- Controllers que heredan de `CustomController` (`Corp.Helper.Controllers`) y llaman a un `I<Feature>Service`, sin mediator.
- Services que reciben `IDbManager` (`Corp.Helper.DB`) y ejecutan stored procedures.
- Registro de services en `<Api>/Helpers/ServicesExtensions.cs` (`AddServicesInjection`).

| Situación | Forma |
| :--- | :--- |
| Repo existente con esos signos | MVC (esta referencia) |
| Repo existente con `Application` / `Domain` / mediator | La de §1, u Onion (§1.5) |
| Repo nuevo | Preguntar antes de crear nada (§13.6), con la recomendada según la tabla de abajo |
| Repo nuevo sin usuario que responda | La de §1, listada como supuesto en el reporte |

Qué recomendar en un repo nuevo:

| Tipo de uso | Recomendada |
| :--- | :--- |
| API de un sistema que ya es MVC: comparte `Corp.Helper` / `Corp.Data`, la base y sus SPs, auth Windows con impersonación | MVC |
| API independiente, reglas en C#, integraciones, más de un host | La de §1 (u Onion, §1.5) |

- No se mezclan formas en un repo ni se migra de una a otra sin pedido explícito. Un módulo nuevo en un repo MVC es MVC.
- Hosts que solo reenvían (un BFF que llama a la API con un proxy HTTP, un gateway YARP) quedan fuera de esta
  referencia: se tocan solo si el pedido los nombra, siguiendo su archivo vecino.

### 21.2 Estructura

```
<Solucion>/
├── <Api>/                            # Host ASP.NET Core
│   ├── Controllers/                  # un controller por recurso, hereda CustomController
│   ├── Helpers/ServicesExtensions.cs # AddServicesInjection: registro de los services
│   ├── Options/                      # clases de config del host
│   ├── appsettings.{Config}.json
│   └── Program.cs
└── DataModel/                        # services y modelos
    ├── Interfaces/                   # I<Feature>Service
    ├── Service/                      # <Feature>Service : I<Feature>Service
    └── Models/
        ├── Base/                     # bases compartidas (IdBase, ...)
        ├── ModelsParameters/         # lo que entra: filtros, paginado (PageObject)
        ├── ModelsResult/             # lo que sale cuando no es un modelo del feature (Response, PageResponseObject)
        └── <Feature>/                # modelos del feature, en carpeta cuando son varios
```

| Qué | Dónde |
| :--- | :--- |
| Endpoint | `<Api>/Controllers/<Recurso>Controller.cs` |
| Interfaz del service | `DataModel/Interfaces/I<Feature>Service.cs` |
| Service | `DataModel/Service/<Feature>Service.cs`, registrado `AddScoped` en `AddServicesInjection` |
| Modelo de entrada o salida | `DataModel/Models/` (o su subcarpeta), donde está el del vecino |
| Script del SP | Donde el repo versiona SPs (§18.4); si no los versiona, avisar en una línea |

Dependencias: `<Api>` → `DataModel`; `DataModel` → `Corp.Helper`, `Corp.Data`. `DataModel` no referencia al
host ni a ASP.NET Core MVC (`HttpContext`, `IActionResult`). No se crean proyectos nuevos sin pedido.

**Naming: el del repo.** Se copia el del archivo vecino: nombres del dominio en español, propiedades en
camelCase iguales a las columnas del SP y al JSON del front, rutas `get<Cosa>/<param>/{param}`, sufijo `Async`
solo si el service ya lo usa. No se renombra lo existente. Código nuevo: una clase por archivo y los límites de
§1.3 (controller 150 líneas, clase 300, método 40); un archivo existente que ya los pasa recibe igual el método
del mismo recurso y se reporta en una línea.

### 21.3 Flujo de un pedido

`Controller` → `ImpersontedControllerActionAsync(service.Metodo, args)` → `Service` → `IDbManager` → SP.
El SP valida y devuelve `errorCode` / `errorMsg`; el service lanza `CustomException`; el `catch` del action la
convierte en respuesta con `CustomErrorStatusCode`. El controller envuelve el éxito en `ResponseApi<T>`.

### 21.4 Controller

```csharp
[Route("api/items")]
public class ItemsController : CustomController
{
    private readonly IItemsService itemsService;

    public ItemsController(IItemsService itemsService)
    {
        this.itemsService = itemsService;
    }

    [HttpGet, Route("getItemsByArea/idArea/{idArea}")]
    public async Task<IActionResult> GetItemsByArea(int idArea)
    {
        try
        {
            List<Item> res = await ImpersontedControllerActionAsync<int, List<Item>>(itemsService.GetItemsByArea, idArea);
            return Ok(new ResponseApi<List<Item>>(HttpStatusCode.OK, "Ok", res));
        }
        catch (Exception e)
        {
            return this.CustomErrorStatusCode(e.InnerException ?? e);
        }
    }

    [HttpPost, Route("addItem")]
    public async Task<IActionResult> AddItem([FromBody] ItemAlta data)
    {
        try
        {
            string res = await ImpersontedControllerActionAsync<ItemAlta, string>(itemsService.AddItem, data);
            return Ok(new ResponseApi<string>(HttpStatusCode.OK, "Ok", res));
        }
        catch (Exception e)
        {
            return this.CustomErrorStatusCode(e.InnerException ?? e);
        }
    }
}
```

- El action llama al service por `ImpersontedControllerActionAsync`, como los vecinos: corre con la identidad
  del usuario. Llamarlo directo cambia la identidad con la que se ejecuta el SP y sus permisos.
- Éxito: `Ok(new ResponseApi<T>(HttpStatusCode.OK, "Ok", res))`. Listado vacío: igual, con la lista vacía.
- **Todo action con `try/catch`**: el cuerpo en el `try`; un solo `catch (Exception e)` que devuelve
  `this.CustomErrorStatusCode(e.InnerException ?? e)`. `ImpersontedControllerActionAsync` envuelve la excepción
  del service: sin desenvolver `InnerException`, la `CustomException(412, ...)` llega como otro error y el front
  recibe otro status y otro cuerpo. Es la forma del repo; no se reemplaza por `CustomExceptionHandler` sin pedido.
- El `catch` no hace nada más: sin lógica, sin logs propios (los hace `CustomErrorStatusCode` o el logger del
  repo), sin otro status armado a mano, sin `catch` vacío.
- Sin lógica, sin validación y sin parseos: parámetros de ruta tipados (`int idItem`), nunca `string` + `TryParse`.
- Sin `CancellationToken`: `IDbManager` no lo recibe.
- Auth: la de los vecinos (hoy autenticación Windows de IIS). Un endpoint nuevo queda al menos tan protegido como
  ellos; nunca `[AllowAnonymous]` en código nuevo (§11.1).

### 21.5 Service

```csharp
public class ItemsService : IItemsService
{
    protected IDbManager contextManager;

    public ItemsService(IDbManager contextManager)
    {
        this.contextManager = contextManager;
    }

    public Task<List<Item>> GetItemsByArea(int idArea) =>
        this.contextManager.ExecuteListAsync<Item>(
            "dbo.GetItemsByArea",
            [new DbParameter(nameof(idArea), ParameterDirection.Input, idArea)]);

    public async Task<string> AddItem(ItemAlta data)
    {
        try
        {
            await contextManager.beginTransactionAsync();
            List<DbParameter> parameters = [];
            DbParameter.AddInputParameter(ref parameters, new Dictionary<string, object>()
            {
                { nameof(data.idArea), data.idArea },
                { nameof(data.motivo), data.motivo ?? (object)DBNull.Value }
            });
            DbParameter.AddOutputParameter(ref parameters, new Dictionary<string, object>()
            {
                { "errorCode", 0 },
                { "errorMsg", "" }
            });
            await this.contextManager.ExecuteNonQueryAsync("dbo.AddItem", parameters);
            var errorCode = await this.contextManager.GetOutParameterAsync<int>("errorCode");
            string errorMsg = await this.contextManager.GetOutParameterAsync<string>("errorMsg");
            if (errorCode != 0)
            {
                throw new CustomException(412, errorMsg);
            }
            await contextManager.commitTransactionAsync();
            return errorMsg;
        }
        catch
        {
            await this.contextManager.rollBackTransactionAsync();
            throw;
        }
    }
}
```

- Interfaz en `Interfaces/`, implementación en `Service/`, `AddScoped` en `AddServicesInjection`.
- Recibe `IDbManager`. Si la operación ya existe en la librería compartida (`Corp.Data`, `I<X>ServiceCorp`), se
  usa esa y no se duplica la llamada al SP. A la librería se le pasa el `IDbManager` inyectado; el cast a la
  clase concreta solo si su firma lo exige.
- **Lectura**: `ExecuteListAsync<T>` con `DbParameter` por parámetro, en una expresión si no hay más lógica.
- **Escritura**: transacción del `IDbManager` como el vecino (`beginTransactionAsync` → SP → `commitTransactionAsync`).
  Todo error hace `rollBackTransactionAsync` y se relanza tal cual (`catch { ...; throw; }`).
- **Errores de negocio**: el SP devuelve `errorCode` / `errorMsg` de salida; `errorCode != 0` →
  `CustomException(412, errorMsg)`. `errorMsg` es un mensaje escrito en el SP para el usuario. Nunca el mensaje
  de una `SqlException` ni de otra excepción al cliente.
- **Validación**: en el SP, como el repo. Lo que el SP no puede validar (formato de un texto, un rango que no
  llega a la base) va al principio del service con `CustomException(412, "<mensaje>")`. Nunca en el controller.
- Efectos fuera de la base (mail, notificaciones, otra API) **después** del commit: si fallan no deshacen la
  operación, se loguean con el logger del repo.
- SQL: solo SPs con `DbParameter`; nunca SQL armado con input (regla 3, §11). SQL dinámico dentro del SP: §18.6.
  T-SQL del SP: §18.5.
- Listados paginados (`PageObject`: `index`, `cantElem`): el SP ordena por una clave única al final (sin orden
  estable las páginas repiten o saltean filas) y `cantElem` tiene un tope en el service o en el SP (sin tope, un
  pedido trae la tabla entera).
- Un service que ya pasa 300 líneas recibe igual el método de su feature y se reporta en una línea; un feature
  nuevo va en un service nuevo.

### 21.6 Modelos

- Clases con `{ get; set; }` y el naming del repo (§21.2), como el modelo vecino. Sin `record` ni primary
  constructors si el repo no los usa.
- Entrada: solo los campos que el SP recibe. Los permisos no se deciden con un id que viene del body: los
  resuelve el SP con la identidad impersonada o el código vecino (§11, BOLA).
- Salida: el modelo del feature (columnas = propiedades), envuelto en `ResponseApi<T>` por el controller.
- Mismo nombre del modelo en C# y en TypeScript cuando el front lo tipa (skill de frontend §2.11).

### 21.7 Qué de la skill aplica en MVC

| Regla o referencia | En MVC |
| :--- | :--- |
| Regla 1, controllers delgados | Sí, con `ImpersontedControllerActionAsync` en vez de mediator y el `try/catch` del repo (§21.4) |
| Regla 2, `CancellationToken` | No: `IDbManager` no lo recibe |
| Regla 3, SQL parametrizado | Sí |
| Regla 4, FluentValidation + `Guard` | No: validación en el SP y en el service (§21.5) |
| Regla 5, excepciones tipadas + `ProblemDetails` | `CustomException` + `try/catch` con `CustomErrorStatusCode` (§21.4). Nunca `ex.Message` de una excepción interna ni stack trace al cliente: sí |
| Regla 6, `IUnitOfWork` | Transacción del `IDbManager` (§21.5) |
| Regla 7, secretos | Sí |
| Regla 8, tamaños y capas | Tamaños sí en código nuevo; capas, las de §21.2 |
| Regla 9, listados | Orden estable y tope de página, sí; vacío ⇒ `200` con lista vacía, como el repo |
| 02 C# | `async` de punta a punta, nunca `.Result` / `.Wait()`; records y primary constructors, solo si el repo los usa |
| 08 Configuración y DI | Sí, con el registro de §21.2 |
| 09, 10 | Sí; logger del repo. Tests: si el repo tiene proyecto de tests; si no, no se crea sin pedido |
| 11 Seguridad, 13 Flujo, 14 Agente | Sí, completas |
| 17 Contrato OpenAPI | Sí, si la API expone OpenAPI |
| 18 Stored procedures | §18.4 a §18.9 sí; §18.1 a §18.3 no (se usa `IDbManager`) |
| 12 Deuda | Sí, más §21.8 |
| checklists | Estructura, Controller, Handler y Datos se reemplazan por §21.9; el resto, igual |

### 21.8 Deuda conocida en repos MVC

No se copia en código nuevo ni se arregla fuera de alcance; se reporta en una línea (igual que §12).

- Validación o parseo en el controller (`string id` + `int.TryParse` + `throw`).
- `catch (Exception e)` que castea a `ExternalException` para sacar un código: si no lo es, `InvalidCastException`
  tapa el error real; y el `e.Message` sale al cliente.
- Services que atrapan todo y devuelven `Response { errorCode = 1, errorMessage = ex.Message }`: el error queda
  como éxito HTTP y filtra el mensaje interno.
- Varias clases por archivo en `Models/`; modelos duplicados entre proyectos.
- Código comentado y comentarios del tipo "descomentar cuando...".
- Logs con `Console.WriteLine` de `Path + QueryString` (§16 lo trata en gateways).

### 21.9 Checklist MVC

- [ ] Controller: hereda `CustomController`, action con `ImpersontedControllerActionAsync` y `ResponseApi<T>` dentro
  del `try`, `catch` con `CustomErrorStatusCode(e.InnerException ?? e)` y nada más, sin lógica ni parseos.
- [ ] Endpoint al menos tan protegido como sus vecinos; sin `[AllowAnonymous]`.
- [ ] Service con interfaz, registrado en `AddServicesInjection`; reusa la librería compartida si ya tiene la operación.
- [ ] Solo SPs con `DbParameter`; `errorCode != 0` → `CustomException(412, errorMsg)`; rollback y `throw` en todo error.
- [ ] Ningún `catch` que trague el error o lo devuelva como éxito; ningún `ex.Message` al cliente.
- [ ] Mail, notificaciones y llamadas externas después del commit.
- [ ] Listado: orden estable en el SP y tope de `cantElem`.
- [ ] Script del SP versionado donde el repo los versiona (§18.4).
- [ ] Código nuevo dentro de los tamaños de §1.3; una clase por archivo.
