# Sprint_challenge_python_01
Bem-vindo à Sprint 1 do projeto Totem FlexMedia. Nesta etapa, você dará os primeiros passos para construir o protótipo do nosso totem inteligente interativo, que será capaz de oferecer informações educativas, culturais e de lazer para os visitantes. 

Estrutura do Programa

Lista de dicionários: A variável informacoes é uma lista que armazena dicionários, onde cada dicionário contém os campos titulo, tipo e descricao.
Funções:

cadastrar_informacao(lista): Solicita ao usuário o título, tipo e descrição, cria um dicionário com essas informações e o adiciona à lista.
listar_informacoes(lista): Exibe todas as informações armazenadas na lista, numerando os registros e mostrando os campos de cada um.
exibir_menu(): Função auxiliar para exibir o menu de opções.
main(): Controla o fluxo do programa com um laço while que mantém o menu ativo até que o usuário escolha a opção "0 - Sair".


Estruturas de decisão e repetição:

O laço while True mantém o programa rodando até a escolha da opção de saída.
A estrutura if/elif/else trata as escolhas do usuário no menu, chamando as funções apropriadas ou exibindo uma mensagem de erro para opções inválidas.



Boas Práticas

O código está comentado para facilitar a compreensão.
Nomes de variáveis e funções são claros e descritivos.
A estrutura é modular, com funções específicas para cada tarefa.
O programa trata casos como lista vazia (ao listar informações) e opções inválidas no menu.
