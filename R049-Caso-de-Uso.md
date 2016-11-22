|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R049 |
|Nombre caso de uso:| La estampa debe tener la información de la calificación y de comentarios de otros usuarios. |
|Autor: | MISO 4203 |
|Actor:| Artist, Client, Administrador|
|Resumen:| El actor puede guardar el comentario realizado |
|Precondición: | El usuario debe estar autenticado para poder visualizar el campo de texto donde escribirá su comentario y los botones para realizar la acción de guardar su comentario. |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación, autenticándose, y hace click sobre la imagen de alguna estampa. |
|                        | 2. EL sistema despliega la vista detalle de la estampa donde se puede visualizar la calificación de la estampa y los comentarios registrados de otros usuarios, además hay un campo de texto reservado para que el usuario guarde su comentario. |
|                        | 3. El usuario digita su comentario y a continuar hace click sobre el botón Comment para que el texto digitado sea guardado. |
|                        | 4. El comentario digitado es guardado en el campo respectivo de la estampa. |
|Postcondición:| Ahora se puede visualizar no solo los comentarios registrados por los otros usuarios sino además el comentario que acabo de guardar el usuario actual.|
|Caminos de excepción: |Si el usuario autenticado hace click sobre el botón Cancel el aplicativo simplemente borra todo lo que el digitó y oculta los botones Comment y Cancel|