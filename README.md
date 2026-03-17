# dashboard-kubernetes

Dashboard es una interfaz de usuario de Kubernetes basada en la web. Se puede usar para implementar aplicaciones en contenedores en un clúster de Kubernetes, solucionar problemas de su aplicación en contenedores y administrar los recursos del clúster. Puede usar Dashboard para obtener una descripción general de las aplicaciones que se ejecutan en su clúster. Por ejemplo, puede escalar una implementación, iniciar una actualización continua, reiniciar un pod o implementar nuevas aplicaciones mediante un asistente de implementación. El panel proporciona información sobre el estado de los recursos de Kubernetes en su clúster y sobre cualquier error.

<img width="705" height="246" alt="image" src="https://github.com/user-attachments/assets/acf48e80-e589-4e56-b55d-a0288207ca4b" />

<img width="860" height="95" alt="image" src="https://github.com/user-attachments/assets/4ac1c669-8b47-43fe-9bfa-60d6e40784d5" />


Vista de bienvenida:
Cuando acceda a Dashboard en un clúster vacío, vemos la página de bienvenida. Esta página contiene un enlace a este documento, así como un botón para implementar su primera aplicación. Puede ver qué aplicaciones del sistema se ejecutan de forma predeterminada en el espacio de kube-system nombres de su clúster, por ejemplo, el panel mismo.

<img width="1008" height="626" alt="image" src="https://github.com/user-attachments/assets/54bbcb38-d00e-47d3-b238-41fdfbbeec28" />



Implementación de aplicaciones en contenedores:
Dashboard le permite crear e implementar una aplicación en contenedores como una implementación y un servicio opcional con un asistente simple. Puede especificar manualmente los detalles de la aplicación o cargar un archivo de manifiesto YAML o JSON que contengan la configuración de la aplicación.
Especificación de los detalles de la aplicación:
- Nombre de la aplicación (obligatorio): nombre de su aplicación. Se agregará una etiqueta con el nombre a la implementación y el servicio que se implementará.
Debe comenzar con un carácter en minúscula y terminar con un carácter en minúscula o número y contener letras en minúscula, números y guiones.
- Imagen de contenedor: la URL de una imagen de contenedor Docker pública en cualquier registro, o una imagen privada. La especificación de la imagen del contenedor debe terminar con 2 puntos.
- Número de pods: el número objetivo de pods en los que desea que se implemente su aplicación. El valor debe ser un número entero positivo.
- Servicio: para algunas partes de su aplicación es posible que desee exponer un Servicio en una IP externa, tal vez pública, fuera de su clúster.

Puede expandir la sección Opciones avanzadas donde se puede especificar más configuraciones:
- Descripción: el texto se agregará como una anotación a la implementación y se mostrará en los detalles de la aplicación.
- Etiquetas: Las etiquetas predeterminadas que se utilizarán para su aplicación son el nombre y la versión de la aplicación. Puede especificar etiquetas adicionales para que se apliquen a la implementación, el servicio y los pods, como versión, entorno, nivel, partición y seguimiento de versión.
- Espacio de nombres: Kubernetes admite varios clústeres virtuales respaldados por el mismo clúster físico. Estos clústeres virtuales se denominan espacios de nombres. Le permiten dividir los recursos en grupos con nombres lógicos.
Dashboard ofrece los espacios de nombres disponibles en una lista desplegable y le permite crear un nuevo espacio de nombres. El nombre del espacio de nombres puede contener un máximo de 63 caracteres alfanuméricos y guiones, pero sin letras mayúsculas.

<img width="957" height="514" alt="image" src="https://github.com/user-attachments/assets/eb42a163-ce6e-407b-9d4c-01729990a33c" />

- Secreto de extracción de imagen: en caso de que la imagen del contenedor de Docker especificada sea privada, es posible que se requieran credenciales secretas de extracción.
Dashboard ofrece los secretos disponibles en una lista desplegable y le permite crear un nuevo secreto. El nombre secreto debe seguir la sintaxis del nombre de dominio DNS.
El contenido de un secreto debe estar codificado en base64 y especificado en un archivo .dockercfg. El nombre secreto consta de máximo de 253 caracteres.
- Requisito de CPU (núcleos) y Requisito de memoria (MiB): puede especificar los límites mínimos de recursos para el contenedor. De manera predeterminada, los pods se ejecutan con límites ilimitados de CPU y memoria.
- Ejecutar comando y Ejecutar argumentos de comando: de manera predeterminada, sus contenedores ejecutan el comando de punto de entrada predeterminado de la imagen Docker especificada. Puede usar las opciones y los argumentos del comando para anular el valor predeterminado.
- Ejecutar como privilegiado: determina si los procesos en contenedores privilegiados son equivalentes a los procesos que se ejecutan como root en el host. Los contenedores privilegiados pueden hacer uso de capacidades como manipular la pila de red y acceder a dispositivos.
- Variable de entorno: Kubernetes expone los Servicios a través de variables de entorno. Puede componer una variable de entorno o pasar argumentos a sus comandos utilizando los valores de las variables de entorno. Se pueden utilizar en aplicaciones para encontrar un Servicio. Los valores pueden hacer referencia a otras variables utilizando la sintaxis $(VAR_NAMR).


USO DEL PANEL:
- Navegación: Cuando hay objetos de Kubernetes definidos en el clúster, Dashboard los muestra en la vista inicial. Solo se muestran los objetos del espacio de nombres predeterminado y esto se puede cambiar usando el selector de espacio de nombres ubicado en el menú de navegación.
Dashboard muestra la mayoría de los tipos de objetos de Kubernetes y los agrupa en algunas categorías de menú.
- Descripción general del administrador: Para los administradores de clústeres y espacios de nombres, Dashboard enumera los nodos, espacios de nombres, volúmenes persistentes y tiene vistas detalladas para ellos. La vista de detalles muestra las métricas de un nodo, su especificación, estado, recursos asignados, eventos y pods que se ejecutan en el nodo.
- Cargas de trabajo: Muestra todas las aplicaciones que se ejecutan en el espacio de nombres seleccionado. La vista enumera las aplicaciones por tipo de carga de trabajo. Cada tipo de carga de trabajo se puede ver por separado. Las listas resumen información procesable sobre las cargas de trabajo, como la cantidad de pods listos para un ReplicaSet o el uso de memoria actual para un Pod.
Las vistas detalladas de las cargas de trabajo muestran información de estado y especificación y relaciones de superficie entre objetos.
- Servicios: Muestra los recursos de Kubernetes que permiten exponer los servicios al mundo externo y descubrirlos dentro de un clúster. Las vistas de servicio e ingreso muestran los pods a los que se dirigen, puntos finales internos para conexiones de clúster y puntos finales externos para usuarios externos.
- Almacenamiento: La vista de almacenamiento muestra los recursos de PersistentVolumeClaim que utilizan las aplicaciones para almacenar datos.
- ConfigMaps y secretos: Muestra los recursos de Kubernetes que se utilizan para la configuración en vivo de aplicaciones que se ejecutan en clústeres. La vista permite editar y administrar objetos de configuración y muestra secretos ocultos de forma predeterminada.
- Visor de registros: Las lista de pods y las páginas de detalles se vinculan a un visor de registros integrado en Dashboard. El visor permite profundizar en los registros de los contenedores que pertenecen a un solo Pod.


## Licencia 📄
Bajo licencia GNU General Public License v3.0


## Autor
Alejandro Velaz

🎓 Formación: ASIR
