Como sistema quero popular o banco de dados a partir das consultas feitas à API da Amazon.

#### Requisitos de aceitação
- A consulta deve ser feita primeiro ao BD e se não houver resultado a consulta deverá ser repassada à Amazon.
- Tendo sido encontrado algum item na consulta realizada à Amazon o sistema deve persistir o livro guardando as seguintes informaçÕes: 
    - Nome do livro
    - ISBN
    - ASIN
    - Nome do Autor
    - Nome da Editora
    - Genêro
    - foto miniatura
- Não deverá existir itens duplicados no BD
- Caso nada seja encontrado, nada deverá ser persistido