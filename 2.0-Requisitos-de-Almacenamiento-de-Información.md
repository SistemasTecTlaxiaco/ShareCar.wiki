## RI–01 Información sobre vehículos

| **Campo**           | **Descripción**                                                                           |
|---------------------|-------------------------------------------------------------------------------------------|
| **Objetivos Asociados** | - **OBJ–01** Facilitar la gestión de vehículos para alquiler compartido.                  |
| **Requisitos Asociados** | - **RF–01** Alta de vehículos. <br> - **RF–02** Consulta de vehículos en tiempo real.<br> - **RF–03** Gestión del estado del vehículo. |
| **Descripción**     | El sistema deberá almacenar la información correspondiente a los vehículos de alquiler compartido, incluyendo detalles específicos y el estado del vehículo. |
| **Datos Específicos**   | - Marca y modelo del vehículo.<br> - Estado del vehículo (disponible, en alquiler, en mantenimiento).<br> - Ubicación actual del vehículo.<br> - Tarifas de alquiler por tiempo o distancia.<br> - Historial de alquiler del vehículo. |
| **Intervalo Temporal** | Presente y pasado. |
| **Estabilidad**     | Alta                                                                                       |
| **Comentarios**     | Ninguno                                                                                    |

---

## RI–02 Información sobre propietarios

| **Campo**           | **Descripción**                                                                           |
|---------------------|-------------------------------------------------------------------------------------------|
| **Objetivos Asociados** | - **OBJ–02** Facilitar la gestión de datos de los propietarios de los vehículos compartidos. |
| **Requisitos Asociados** | - **RF–04** Alta de propietario.<br> - **RF–05** Consulta de información de propietario.<br> - **RF–06** Modificación de datos de propietario. |
| **Descripción**     | El sistema deberá almacenar la información de los propietarios de los vehículos para mantener actualizados los datos relevantes para la gestión de alquiler compartido. |
| **Datos Específicos**   | - Nombre y apellido del propietario.<br> - Información de contacto (teléfono, correo electrónico).<br> - Dirección del propietario.<br> - Calificaciones recibidas en la plataforma.<br> - Vehículos registrados bajo su propiedad. |
| **Intervalo Temporal** | Solo presente. |
| **Estabilidad**     | Alta                                                                                       |
| **Comentarios**     | Ninguno                                                                                    |

---

## RI–03 Información sobre alquileres

| **Campo**           | **Descripción**                                                                           |
|---------------------|-------------------------------------------------------------------------------------------|
| **Objetivos Asociados** | - **OBJ–03** Gestionar las transacciones de alquiler de vehículos.                     |
| **Requisitos Asociados** | - **RF–07** Registro de alquileres.<br> - **RF–08** Gestión de pagos.<br> - **RF–09** Calificaciones de usuarios y propietarios. |
| **Descripción**     | El sistema deberá registrar y gestionar todas las transacciones de alquiler de vehículos, incluyendo pagos y calificaciones de los involucrados. |
| **Datos Específicos**   | - Identificador del alquiler.<br> - Fecha y hora de inicio y fin del alquiler.<br> - Monto total de la transacción.<br> - Método de pago utilizado.<br> - Calificación de ambas partes (usuario y propietario).<br> - Contrato inteligente vinculado a la transacción. |
| **Intervalo Temporal** | Solo presente y futuro. |
| **Estabilidad**     | Alta                                                                                       |
| **Comentarios**     | La tecnología **blockchain** asegura la transparencia e inmutabilidad de las transacciones. |

---

## RI–04 Información sobre usuarios

| **Campo**           | **Descripción**                                                                           |
|---------------------|-------------------------------------------------------------------------------------------|
| **Objetivos Asociados** | - **OBJ–04** Facilitar la gestión de datos de los usuarios de la plataforma de alquiler compartido. |
| **Requisitos Asociados** | - **RF–10** Alta de usuario.<br> - **RF–11** Consulta de información de usuario.<br> - **RF–12** Modificación de datos de usuario. |
| **Descripción**     | El sistema deberá almacenar la información de los usuarios que alquilan vehículos, permitiendo gestionar sus perfiles y calificaciones. |
| **Datos Específicos**   | - Nombre y apellido del usuario.<br> - Información de contacto (teléfono, correo electrónico).<br> - Historial de alquileres previos.<br> - Calificaciones obtenidas como arrendatario.<br> - Método de pago preferido. |
| **Intervalo Temporal** | Solo presente. |
| **Estabilidad**     | Alta                                                                                       |
| **Comentarios**     | Ninguno                                                                                    |
