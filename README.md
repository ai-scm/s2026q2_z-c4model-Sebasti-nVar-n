# Arquitectura C4 - Daily Scrum Bot para MS Teams
# 1. Introducción al Modelo C4 🏗️
Como es la primera vez que realizo un ejercicio utilizando el modelo C4, he comprendido que esta técnica permite una descomposición jerárquica del sistema, facilitando la comunicación técnica:

Nivel 1 (Contexto) 🌍: Es la vista de mayor nivel. Identifica el sistema central y su relación
con los usuarios y otros sistemas externos, sin entrar en detalles tecnológicos.

Nivel 2 (Contenedores) 📦: Realiza un "zoom" al sistema central para mostrar los
contenedores tecnológicos (aplicaciones, servicios, bases de datos) y cómo se
comunican entre sí.

Nivel 3 (Componentes) 🧩: Desglosa un contenedor específico en sus componentes internos.
Define la lógica funcional, los servicios y los módulos que ejecutan las reglas de negocio del sistema.

# 2. Descripción y Justificación del Diseño 💡
El sistema se ha estructurado bajo un enfoque de servicios orientados a eventos, donde el Teams
 Bot App actúa como el punto de entrada (Gateway) para la interacción conversacional en Microsoft Teams.
 La lógica de negocio fue aislada en el contenedor Business Logic API, permitiendo gestionar las reglas de validación y detección de bloqueos
 (como la lógica de repetición de tres días) de forma centralizada. Esta separación es fundamental para garantizar la escalabilidad
 y el mantenimiento del sistema, permitiendo modificar las reglas de negocio sin afectar la capa de comunicación con los usuarios. 🚀

La arquitectura favorece la desacoplación: el Scheduler Service trabaja de forma 
independiente para las notificaciones programadas, mientras que el Data Access Object (DAO) abstrae la complejidad de la persistencia de datos.
Esta estructura asegura que, si en el futuro se requiere integrar con otra plataforma o cambiar el gestor de base de datos,
el impacto en el código sea mínimo, manteniendo la integridad del motor de alertas y validaciones. 🛡️

# 3. 🖼️ Diagramas del Modelo
Todos los niveles (C1, C2 y C3) se encuentran organizados por pestañas en el mismo archivo de diseño:

Archivo de Arquitectura C4:https://wgcp.sharepoint.com/:u:/s/NUVU-Proyectos/IQDPDx1qZ-KRSa9iMu8RgO2PAbSFHuCxX6AaM5ujkq3jf_Q?e=AP69Fj

# 4. Tecnologías Propuestas 🛠️
Entorno: Node.js 🟢

API Framework: Express ⚡

Bot Framework: Microsoft Bot Framework SDK 🌐

Base de Datos: PostgreSQL en AWS RDS 🐘

Programación de tareas: node-cron ⏰
