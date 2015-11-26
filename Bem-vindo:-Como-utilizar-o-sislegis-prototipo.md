# Esta é a wiki do sislegis-prototipo. 
Este protótipo serve apenas para validação pela gestão e guia para designers e desenvolvedores. Os componentes gerados atualmente não servem para aproveitamento de código no front-end, tão pouco para o back-end.
Estes elementos atualmente são gerados pelo Software "Axure".
Atualmente o link para acessar o protótipo navegável é:

https://pensandoodireito.github.io/sislegis-prototipo/prototipo/


## Como criar/atualizar
Para subir um protótipo novo, ou atualizar o existente, utilize a Branch (gh-pages), que é branch default para páginas estáticas do GitHub.

O endereço para acessar os protótipos em HTML podem ser definidos de qualquer forma, desde que estejam inseridos no contexto da branch gh-pages, e pode-se usar várias páginas, subpastas e divisões.

## Resolvendo problemas no HTML gerado pelo Axure
Se você vai atualizar os protótipos em HTML criados pelo axure do sislegis, fique atento ao problema com o "_" (underscore):
O axure cria imagens com underscore no começo dos nomes, isso faz o github entender que estes arquivos são elementos jekyll,  e não mostra-los na tela, gerando erro 404. Para Contornar este erro basta criar um arquivo .nojekyll na raiz do projeto para que o Git passe a ignorá-los;

