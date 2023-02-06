#### Modelo Conceptual

![Modelo Daniela](https://user-images.githubusercontent.com/124001251/217113547-27786c8e-e8c7-4b27-8848-ba5a6e3bd97e.png)

#### Glosario
|Concepto|Descripción|Observaciones|
|:----|:----|:----|
|Usuario|Representa a el usuario del sistema.| |
|Elemento|Representa a los elementos de seguridad del Usuario.| |
|Login|Representa un tipo de elemento que contiene la información necesaria para logearse a una URL.| |
|Tarjeta|Representa un tipo de elemento que contiene la información de una tarjeta.| |
|Identificación|Representa un tipo de elemento que contiene información de un documento de identificación.| |
|Secreto|Representa un tipo de elemento que contiene información referente a un secreto.| |
|Clave|Representa las claves que tiene el usuario y que utiliza en los elementos.| |
|Usuario-Elemento|Relaciona el Usuario y sus Elementos. Un Usuario puede tener cero o múltiples Elementos. Si el Usuario es eliminado los respectivos Elementos son también eliminados.| |
|Usuario-Clave|Relaciona el Usuario y sus Claves. Un Usuario puede tener cero o múltiples Claves. Si el Usuario es eliminado las respectivas Claves son también eliminados.| |
|Elemento-Login|Se define el Login como un subtipo de Elemento.| |
|Elemento-Tarjeta|Se define la Tarjeta como un subtipo de Elemento.| |
|Elemento-Identificación|Se define la Identificación como un subtipo de Elemento.| |
|Elemento-Secreto|Se define el Secreto como un subtipo de Elemento.| |
|Secreto-Clave|Relaciona el Secreto con su respectiva Clave. Un Secreto debe tener únicamente una Clave.| |
| |La clave no conoce el Secreto al que pertenece.| |
|Login-Clave|Relaciona el Login con su respectiva Clave. Un Login debe tener únicamente una Clave.| |
| |La Clave no conoce el Login al que pertenece.| |
|Tarjeta-Clave|Relaciona la Tarjeta con su respectiva Clave. Una Tarjeta debe tener únicamente una Clave. La clave no conoce la Tarjeta a la que pertenece.| |
