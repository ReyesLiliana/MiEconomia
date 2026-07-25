# 💰 Mi Economía

Aplicación para el control de ingresos y gastos personales.


# Descripción

**Mi Economía** es una aplicación diseñada para ayudar a los usuarios a administrar sus finanzas personales. Permite registrar ingresos y gastos, consultar el saldo disponible y visualizar el historial de movimientos realizados.



# Objetivo

Desarrollar una aplicación sencilla que facilite el control de las finanzas personales mediante el registro de ingresos y gastos.



# Funcionalidades

- Registrar ingresos.
- Registrar gastos.
- Consultar el saldo disponible.
- Visualizar el historial de movimientos.
- Generar un resumen de ingresos y gastos.



# Caso de uso

## Registrar un gasto

**Actor:** Usuario

**Descripción:** El usuario registra un gasto indicando el monto, la categoría y una breve descripción.

**Resultado esperado:** El sistema almacena la información y actualiza el saldo disponible.



# Historia de usuario

**Como** usuario,

**quiero** registrar mis ingresos y gastos,

**para** llevar un mejor control de mi dinero y conocer mi saldo disponible.



# Diagrama UML (Caso de uso)

```text
                +-----------+
                | Usuario   |
                +-----------+
                      |
      ----------------------------------
      |         |          |           |
 Registrar  Registrar  Consultar   Ver historial
 ingreso      gasto      saldo      de movimientos
```



# Diagrama de flujo

```text
Inicio
   |
   v
Ingresar al sistema
   |
   v
Seleccionar una opción
   |
   +-------------------------+
   |                         |
Registrar ingreso    Registrar gasto
   |                         |
Guardar información  Guardar información
   |                         |
   +------------+------------+
                |
                v
        Actualizar saldo
                |
                v
      Mostrar información
                |
                v
               Fin
```



# Documentación técnica

## Requisitos

- Computadora con acceso a Internet.
- Navegador web.
- Git.
- GitHub.

## Tecnologías utilizadas

| Tecnología | Descripción |
|------------|-------------|
| Markdown | Lenguaje de marcado para crear documentación. |
| Git | Sistema de control de versiones. |
| GitHub | Plataforma para alojar y compartir proyectos. |



# Instalación

1. Clonar el repositorio.
2. Abrir la carpeta del proyecto.
3. Ejecutar la aplicación.


# Uso

1. Registrar un ingreso.
2. Registrar un gasto.
3. Consultar el saldo disponible.
4. Revisar el historial de movimientos.



# Estructura del proyecto

```text
MiEconomia/
│
├── README.md
├── docs/
├── src/
└── img/
```



# Autor

**Liliana Reyes**
