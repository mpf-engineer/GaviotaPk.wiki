# Requisitos del Sistema GaviotaParking
# Requisitos del Sistema GaviotaParking

- **R1:** El sistema debe permitir la entrada de un coche con abono activo al parking mediante la detección de su matrícula y la apertura automática de la barrera.
- **R2:** El sistema debe permitir la entrada de un coche sin abono, generando automáticamente un ticket con un código QR y abriendo la barrera.
- **R3:** El sistema debe permitir la salida de un vehículo con abono mediante la detección de su matrícula y la apertura automática de la barrera.
- **R4:** El sistema debe permitir la salida de un vehículo sin abono mediante el escaneo del ticket en la consola de la barrera, comprobando que el pago se realizó recientemente y abriendo la barrera.
- **R5:** El sistema debe reconocer los tickets y calcular el pago aplicando la tarifa correspondiente.
- **R6:** El sistema debe recibir pagos y verificar su corrección.
- **R7:** El sistema debe permitir a los administradores del parking modificar las tarifas de pago mediante la consola de administración.
- **R8:** El sistema debe permitir a los clientes adquirir abonos mediante la consola del parking.
- **R9:** El sistema debe generar informes mensuales sobre los ingresos del parking a partir de una fecha especificada.
- **R10:** El sistema debe generar informes diarios sobre los ingresos del parking a partir de una fecha especificada.
- **R11:** El sistema debe generar informes sobre las entradas y salidas en el parking en un día específico.
- **R12:** El sistema debe generar informes sobre las entradas y salidas en el parking para una matrícula específica.


## No Funcionales

### Seguridad
- El sistema debe asegurar la protección de los datos personales y de pago de los clientes mediante encriptación.
- Debe haber controles de acceso para los administradores del sistema.

### Rendimiento
- El tiempo de respuesta del sistema para la detección de matrícula y apertura de la barrera no debe exceder los 2 segundos.
- La generación de informes debe completarse en menos de 5 segundos para períodos de hasta un año.

### Disponibilidad
- El sistema debe estar disponible 24/7 con un tiempo de inactividad planificado máximo de 2 horas al mes para mantenimiento.

### Escalabilidad
- El sistema debe poder gestionar hasta 500 entradas y salidas por hora sin degradación en el rendimiento.
- Debe ser capaz de ampliarse para soportar hasta 10,000 abonos activos simultáneamente.

### Mantenibilidad
- El sistema debe estar diseñado de manera modular para facilitar la actualización y reemplazo de componentes sin afectar al resto del sistema.
- El código debe seguir estándares de codificación claros y estar bien documentado.

### Usabilidad
- Las interfaces de usuario deben ser intuitivas y accesibles, permitiendo a los usuarios realizar operaciones comunes en menos de 3 pasos.
- Debe proporcionar soporte multilingüe, incluyendo al menos español e inglés.

### Compatibilidad
- El sistema debe ser compatible con los principales sistemas operativos (Windows, macOS, Linux).
- Debe integrarse con sistemas de pago estándar (tarjetas de crédito, débito, y aplicaciones de pago móviles).

### Fiabilidad
- El sistema debe garantizar una tasa de error en la detección de matrículas inferior al 0.1%.
- Debe incluir mecanismos de recuperación automática en caso de fallos menores y notificar a los administradores de fallos críticos.

### Legalidad
- El sistema debe cumplir con las normativas locales e internacionales de protección de datos (como GDPR).
- Debe seguir las regulaciones locales relacionadas con la operación de parkings y el manejo de pagos electrónicos.

### Monitorización y Reportes
- El sistema debe incluir herramientas para monitorizar el estado de los equipos (cámaras, barreras, consolas de pago) en tiempo real.
- Debe generar alertas automáticas en caso de fallos o intentos de acceso no autorizado.

# Documentación JavaDoc y Swager
1. Lanzar la API con: 
```
mvn clean install
mvn spring-boot:run
```
2. JavaDoc: 
`mvn javadoc:javadoc`

3. Abrir en el navegador el Swager:
`http://localhost:8080/swagger-ui/index.html`




# Diagramas GaviotaParking
## Diagrama de Contexto
![](https://github.com/Ascastillo98/dss2023-2024GaviotaPk/blob/b9b84aca2b6bd78b5552c480a970d71e4b7971cf/Diagramas%20GaviotaParking/Diagramas%20C4/Diagrama%20de%20Contexto.png)

## Diagrama de Contenedores
![](https://github.com/Ascastillo98/dss2023-2024GaviotaPk/blob/b9b84aca2b6bd78b5552c480a970d71e4b7971cf/Diagramas%20GaviotaParking/Diagramas%20C4/Diagrama%20de%20Contenedores.png)

## Diagrama de Componentes
![](https://github.com/Ascastillo98/dss2023-2024GaviotaPk/blob/b9b84aca2b6bd78b5552c480a970d71e4b7971cf/Diagramas%20GaviotaParking/Diagramas%20C4/Diagrama%20de%20Componentes.png)

## Diagrama de Clases
![](https://github.com/Ascastillo98/dss2023-2024GaviotaPk/blob/cf84a9bced0a2f66d8ce7caee24e0b16fcbd7bde/Diagramas%20GaviotaParking/Diagrama%20de%20Clases/Diagrama%20de%20clases%20GaviotaParking.png)

## Diagramas de Secuencia
### Entrar a Parking
![](https://github.com/Ascastillo98/dss2023-2024GaviotaPk/blob/cf84a9bced0a2f66d8ce7caee24e0b16fcbd7bde/Diagramas%20GaviotaParking/Diagramas%20de%20Secuencia/entradaParking.png)

### Salir del Parking
![](https://github.com/Ascastillo98/dss2023-2024GaviotaPk/blob/cf84a9bced0a2f66d8ce7caee24e0b16fcbd7bde/Diagramas%20GaviotaParking/Diagramas%20de%20Secuencia/salidaParking.png)

### Pagar un ticket
![](https://github.com/Ascastillo98/dss2023-2024GaviotaPk/blob/cf84a9bced0a2f66d8ce7caee24e0b16fcbd7bde/Diagramas%20GaviotaParking/Diagramas%20de%20Secuencia/pagoTicket.png)

### Pagar un abono
![](https://github.com/Ascastillo98/dss2023-2024GaviotaPk/blob/cf84a9bced0a2f66d8ce7caee24e0b16fcbd7bde/Diagramas%20GaviotaParking/Diagramas%20de%20Secuencia/pagoAbono.png)