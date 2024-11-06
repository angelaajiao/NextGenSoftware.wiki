## Arquitectura del Sistema 
El sistema sigue una arquitectura en capas, diseñada para separar las responsabilidades en el back-end de manera modular. Esta separación facilita el mantenimiento, la escalabilidad y la seguridad del sistema.

- **Capa de presentación**: Interactúa con la capa de negocio a través de una API, sirviendo como intermediario entre el cliente y el servidor.
- **Capa de lógica de negocio**: Implementa la lógica del negocio, gestionando el flujo de pedidos, la asignación de repartidores y el procesamiento de datos. Esta capa también se encarga de manejar las reglas de negocio y las validaciones. 
- **Capa de datos**: Gestiona la persistencia de datos en la base de datos Derby. Incluye los modelos y consultas necesarias para la gestión de usuarios, pedidos y otros datos esenciales.

## Base de Datos
La base de datos en Derby está estructurada para almacenar toda la información necesaria para el funcionamiento del sistema. A continuación, se describen las tablas y sus relaciones principales.

## Tecnologías Utilizadas
- Editor de código: Intellij IDEA 
- BBDD: Derby Embebido

## Estructura del Código

```plaintext
NextGenSoftware/
├── .idea                    # Configuración específica del proyecto para IntelliJ IDEA
├── RepartoDomicilio         # Directorio principal del proyecto de reparto a domicilio
│   └── src/                 # Código fuente del proyecto
│       ├── main/           
│       │   ├── java/es/uclm/repartodomicilio/
│       │   │                 ├── business 
│       │   │                 │    ├── controller
│       │   │                 │    │   ├── GestorClientes.java         # Controlador para gestionar operaciones de clientes
│       │   │                 │    │   ├── GestorLogin.java            # Controlador para la lógica de inicio de sesión
│       │   │                 │    │   ├── GestorPedidos.java          # Controlador para gestionar pedidos
│       │   │                 │    │   ├── GestorRegistrar.java        # Controlador para la lógica de registro de usuarios
│       │   │                 │    │   ├── GestorRepartos.java         # Controlador para la lógica de gestión de repartos
│       │   │                 │    │   └── GestorRestaurantes.java     # Controlador para gestionar operaciones de restaurantes
│       │   │                 │    ├── entity   
│       │   │                 │    │   ├── CartaMenu.java              # Entidad para representar el menú de un restaurante
│       │   │                 │    │   ├── Cliente.java                # Entidad que representa a un cliente en el sistema
│       │   │                 │    │   ├── CodigoPostal.java           # Entidad para representar el código postal
│       │   │                 │    │   ├── Direccion.java              # Entidad que representa una dirección
│       │   │                 │    │   ├── EstadoPedido.java           # Entidad que representa el estado de un pedido
│       │   │                 │    │   ├── ItemMenu.java               # Entidad para un ítem individual del menú
│       │   │                 │    │   ├── ItemMenu2.java              # Entidad alternativa o extendida para un ítem de menú
│       │   │                 │    │   ├── Login.java                  # Entidad que representa los datos de inicio de sesión
│       │   │                 │    │   ├── MetodoPago.java             # Entidad para los métodos de pago disponibles
│       │   │                 │    │   ├── Pago.java                   # Entidad que representa un pago realizado
│       │   │                 │    │   ├── Pedido.java                 # Entidad para representar un pedido
│       │   │                 │    │   ├── Register.java               # Entidad para gestionar datos de registro
│       │   │                 │    │   ├── Repartidor.java             # Entidad que representa a un repartidor
│       │   │                 │    │   ├── Restaurante.java            # Entidad que representa un restaurante
│       │   │                 │    │   ├── ServicioEntrega.java        # Entidad para representar un servicio de entrega
│       │   │                 │    │   ├── TipoItemMenu.java           # Entidad para representar el tipo de un ítem del menú
│       │   │                 │    │   └── Usuario.java                # Entidad que representa a un usuario genérico
│       │   │                 │    └── persistence
│       │   │                 │        ├── ClienteDAO.java             # DAO para acceder a datos del cliente en la base de datos
│       │   │                 │        ├── RepartidorDAO.java          # DAO para acceder a datos de repartidores en la base de datos
│       │   │                 │        └── RestauranteDAO.java         # DAO para acceder a datos de restaurantes en la base de datos
│       │   │                 ├── RepartoDomicilioApplication.java     # Clase principal de la aplicación que arranca el proyecto
│       │   │                 └── ServletInitializer.java              # Configuración del servlet, inicializa el servlet en el entorno
│       │   └── resources  
│       │       ├── templates
│       │       │   ├── Login.html                     # Página HTML para el inicio de sesión de usuarios
│       │       │   ├── Registro.html                  # Página HTML para registro de nuevos usuarios
│       │       │   ├── Repartidor.html                # Página HTML para interfaz de repartidor
│       │       │   ├── Restaurante.html               # Página HTML para interfaz de restaurante
│       │       │   ├── VistaCliente.html              # Página HTML para vista del cliente
│       │       │   ├── VistaRepartidor.html           # Página HTML para vista del repartidor
│       │       │   ├── VistaRestuarante.html          # Página HTML para vista del restaurante
│       │       │   ├── listarRestaurantes.html        # Página HTML para listar restaurantes disponibles
│       │       │   ├── perfilRepartidor.html          # Página HTML para mostrar el perfil del repartidor
│       │       │   ├── registradoCliente.html         # Página HTML para confirmar el registro exitoso del cliente
│       │       │   ├── registroCliente.html           # Página HTML para el formulario de registro del cliente
│       │       │   ├── resultLogin.html               # Página HTML para mostrar el resultado del login
│       │       │   ├── resultRepartidor.html          # Página HTML para mostrar el resultado del registro de repartidor
│       │       │   ├── resultRestaurante.html         # Página HTML para mostrar el resultado del registro de restaurante
│       │       │   └── serviciosEntregasRepartidor.html # Página HTML para servicios de entrega asignados a repartidor
│       │       └── application.properties             # Archivo de configuración para la aplicación Spring Boot
│       │       
│       └── test/java/es/uclm/repartodomicilio/        
│                             └── RepartoDomicilioApplicationTests.java  # Clase de pruebas unitarias para la aplicación
│      
│           
├── .gitignore               # Archivo que especifica qué archivos o carpetas deben ignorarse en el control de versiones
└── README.md                




