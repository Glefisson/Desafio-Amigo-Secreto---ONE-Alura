🎁 Desafio Amigo Secreto - AluraONE
Este projeto foi desenvolvido como parte do desafio de programação do programa Oracle Next Education (ONE) em parceria com a Alura . O objetivo foi desenvolver um aplicativo web interativo e funcional para realizar sorteios de amigos secretos de forma simples e aleatoria.

🚀 Sobre o Projeto
O Sorteador de Amigo Secreto é um aplicativo front-end que permite aos usuários:

Adicione uma lista de participantes para o sorteio.
Visualize todos os nomes aumentados.
Realizar um sorteio aleatório para descobrir quem é o amigo secreto.
Reiniciar o sistema para realizar um novo sorteio com uma nova lista.
A interface foi projetada para ser limpa, intuitiva e totalmente responsiva.

✅ Funcionalidades Implementadas
Adição de Nomes: Campo de texto para inserir os nomes dos participantes um a um.
Validação de entrada: O sistema impede a adição de nomes em branco, exibindo um alerta ao usuário.
Lista de Participantes: Os nomes ampliados são exibidos dinamicamente na tela.
Sorteio Aleatório: Um clique no botão "Sortear" seleciona aleatoriamente um nome da lista e exibe como resultado.
Ciclo de Sorteio Completo: Após o sorteio, o botão principal se transforma em "Novo Sorteio", permitindo ao usuário limpar todos os dados (lista de nomes e resultados) para começar de novo.
💻 Recursos Utilizados
O projeto foi construído utilizando as tecnologias fundamentais do desenvolvimento web front-end:

HTML5: Para a estrutura semântica da página.
CSS3: Para estilização, layout e design responsivo, incluindo o uso do Google Fonts para uma tipografia agradável.
JavaScript (ES6+): Para toda a lógica, interatividade, manipulação do DOM e gerenciamento de estado da aplicação.
🧠 Como Funciona o Programa
A lógica da aplicação é gerenciada detalhadamente pelo JavaScript, dividida em funções claras e com responsabilidades bem definidas.

1. Estrutura de Dados
Um array chamado amigosé a "fonte da verdade" do programa. Ele armazena, em memória, todos os nomes que o usuário adiciona.
2. Adicionar Amigos ( adicionarAmigo())
Quando o usuário clica em "Adicionar", esta função é chamada.
Ela captura o valor do campo de texto, valida se não está vazio, adiciona o nome ao array amigose, em seguida, manipula o DOM para criar e exibir um novo item de lista ( <li>) na tela, mantendo uma interface sincronizada com os dados.
3. Gerenciar Sorteio e Reset ( gerenciarSorteioReset())
Esta é a função "inteligente" principal, atrelada ao botão de sortear/reiniciar.
Ela verifica o estado atual da aplicação através do texto do próprio botão:
Se o texto para "Sortear amigo" , a função valida se existem participantes na lista e, em caso positivo, chama a função sortearAmigo()e altera o botão para o modo "Novo Sorteio".
Se o texto para "Novo Sorteio" , ela entende que o ciclo deve ser reiniciado, chamando a função reiniciarSorteio()e revertendo o botão ao seu estado inicial.
4. Realizar o Sorteio ( sortearAmigo())
Esta função contém a lógica do sorteio em si.
Ela é utilizada Math.random()para gerar um índice aleatório baseado no tamanho do array amigos.
Com o índice em mãos, ela seleciona o nome sorteado e exibe a área de resultado na tela.
5. Reiniciar ( reiniciarSorteio())
Responsável por "limpar" a aplicação para um novo uso.
Ela redefine o array amigospara um array vazio ( []) e limpa o conteúdo HTML ( innerHTML = '') da lista de participantes e da área de resultado, removendo-os da tela.
📂 Como Executar
Este é um projeto específico, não necessitando de um servidor ou dependências complexas.

Faça o download ou clone este repositório.
Abra o arquivo index.html em seu navegador de preferência.
Pronto! A aplicação estará funcionando.
