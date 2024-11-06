## Arquitectura del Sistema
El sistema sigue una arquitectura en capas, diseñada para separar las responsabilidades en el back-end de manera modular. Esta separación facilita el mantenimiento, la escalabilidad y la seguridad del sistema.

- **Capa de presentación**: Interactúa con la capa de negocio a través de una API, sirviendo como intermediario entre el cliente y el servidor.
- **Capa de lógica de negocio**: Implementa la lógica del negocio, gestionando el flujo de pedidos, la asignación de repartidores y el procesamiento de datos. Esta capa también se encarga de manejar las reglas de negocio y las validaciones. 
- **Capa de datos**: Gestiona la persistencia de datos en la base de datos Derby. Incluye los modelos y consultas necesarias para la gestión de usuarios, pedidos y otros datos esenciales.

## Estructura del Código

```plaintext
NextGenSoftware/
├── .idea            
├── RepartoDomicilio 
│   └── src/     # Código fuente del proyecto
│       ├── main/           
│       │   ├── java/es/uclm/repartodomicilio/
│       │   │                 ├── business 
│       │   │                 │    ├── controller
│       │   │                 │    │   ├── GestorClientes.java
│       │   │                 │    │   ├── GestorLogin.java
│       │   │                 │    │   ├── GestorPedidos.java
│       │   │                 │    │   ├── GestorRegistrar.java
│       │   │                 │    │   ├── GestorRepartos.java
│       │   │                 │    │   └── GestorRestaurantes.java
│       │   │                 │    ├── entity   
│       │   │                 │    │   ├── CartaMenu.java
│       │   │                 │    │   ├── Cliente.java
│       │   │                 │    │   ├── CodigoPostal.java
│       │   │                 │    │   ├── Direccion.java
│       │   │                 │    │   ├── EstadoPedido.java
│       │   │                 │    │   ├── ItemMenu.java
│       │   │                 │    │   ├── ItemMenu2.java
│       │   │                 │    │   ├── Login.java
│       │   │                 │    │   ├── MetodoPago.java
│       │   │                 │    │   ├── Pago.java
│       │   │                 │    │   ├── Pedido.java
│       │   │                 │    │   ├── Register.java
│       │   │                 │    │   ├── Repartidor.java
│       │   │                 │    │   ├── Restaurante.java
│       │   │                 │    │   ├── ServicioEntrega.java
│       │   │                 │    │   ├── TipoItemMenu.java
│       │   │                 │    │   └── Usuario.java
│       │   │                 │    └── persistence
│       │   │                 │        ├── ClienteDAO.java
│       │   │                 │        ├── RepartidorDAO.java 
│       │   │                 │        └── RestauranteDAO.java
│       │   │                 ├── RepartoDomicilioApplication.java
│       │   │                 └── ServletInitializer.java
│       │   └── resources  
│       │       ├── templates
│       │       │   ├── Login.html
│       │       │   ├── Registro.html
│       │       │   ├── Repartidor.html
│       │       │   ├── Restaurante.html
│       │       │   ├── VistaCliente.html
│       │       │   ├── VistaRepartidor.html
│       │       │   ├── VistaRestuarante.html
│       │       │   ├── listarRestaurantes.html
│       │       │   ├── perfilRepartidor.html
│       │       │   ├── registradoCliente.html
│       │       │   ├── registroCliente.html
│       │       │   ├── resultLogin.html
│       │       │   ├── resultRepartidor.html
│       │       │   ├── resultRestaurante.html
│       │       │   └── serviciosEntregasRepartidor.html
│       │       └── application.properties
│       │       
│       └── test/java/es/uclm/repartodomicilio/  # Pruebas y test unitarios
│                             └── RepartoDomicilioApplicationTests.java           
│      
│           
├── .gitignore               
└── README.md  

## Descripción de Carpetas Principales

## Descripción de Módulos Clave

## Base de Datos
La base de datos en Derby está estructurada para almacenar toda la información necesaria para el funcionamiento del sistema. A continuación, se describen las tablas y sus relaciones principales.

## Flujos de Trabajo en el Back-End

## Integración con el Front-End

## Tecnologías Utilizadas
- Editor de código: Intellij IDEA 
- BBDD: Derby Embebido

## Pruebas y Calidad


