#### Modelo Conceptual
![image](https://user-images.githubusercontent.com/123520441/217113361-66eb8553-6552-4d0a-85d2-2a6a53dd0921.png)

#### Glosario
|Concepto|Descripción|Observaciones|
|:----|:----|:----|
|Usuario|Representa al usuario de la aplicación. Es quien ingresa, maneja las claves y los elementos | |
|Elemento|Representa los elementos que un usuario puede manejar en la aplicación| |
|Login|Representa un tipo de elemento que contiene información de Login a sitios web que requieren email y contraseña| |
|Secreto|Representa un tipo de elemento que contiene un secreto del usuario| |
|Identificacion|Representa un tipo de elemento cuya información es relevante a un documento de identificación| |
|Tarjeta|Representa un tipo de elemento que contiene información a una tarjeta bancaria| |
|Clave|Representa las diferentes claves que el usuario almacena y utiliza en los elementos de Login, Secreto y Tarjeta| |
|Usuario - Elemento|Relaciona los elementos que ha creado el cliente. Un usuario puede tener varios elementos, pero un elemento solo puede pertenecer a un usuario|En caso de que un usuario se elimine, la información de los elementos también debe ser eliminada|
|Elemento – (Login / Secreto / Identificación / Tarjeta)|Relaciona los tipos de elementos que pueden ser creados por un usuario: Login, Secreto, Identificación o Tarjeta| |
|Login – Clave|Relaciona la única clave que posee un elemento Login. Una clave no conoce a que Login pertenece| |
|Secreto – Clave|Relaciona la única clave que posee un elemento Secreto. Una clave no conoce a que Secreto pertenece| |
|Tarjeta – Clave|Relaciona la única clave que posee un elemento Tarjeta. Una clave no conoce a que Tarjeta pertenece| |
|Usuario – Clave|Relaciona las claves favoritas que puede manejar un usuario. Un usuario puede tener varias claves, una clave solo puede pertenecer a un usuario|En caso de que un usuario se elimine, la información de las claves también debe ser eliminada|
