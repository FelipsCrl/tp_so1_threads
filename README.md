
# SISTEMA AGRODEV

TIME: CONECTADEV

INTEGRANTES: Felipe de Castro Leal Ribeiro, Camily Leal Silva,Gabriel Mendonça de Oliveira,Sofia Maria de Jesus Leal

### RESUMO
uma plataforma web intuitiva e de fácil acesso para gestão agropecuária, desenvolvida pela ConectaDev para auxiliar pequenos produtores rurais no gerenciamento de suas fazendas, safras, finanças e produtividade. O sistema permite cadastrar safras, registrar e categorizar despesas, controlar vendas e clientes e acompanhar atividades dos funcionários. A partir desses dados, o AgroDev apresenta gráficos, indicadores e relatórios, facilitando a visualização dos resultados e o acompanhamento de cada safra.

### OBJETIVO
Desenvolver um sistema de gestão agropecuária voltado para pequenos produtores rurais, com foco no controle de entradas e saídas financeiras, no acompanhamento das safras e da produtividade e na organização das informações da fazenda por meio de gráficos e indicadores intuitivos.

### JUSTIFICATIVA
Pequenos produtores rurais podem enfrentar dificuldades para organizar e acompanhar informações relacionadas às suas despesas, vendas, safras e produtividade, especialmente quando dependem de anotações manuais ou informações descentralizadas. Nesse contexto, o AgroDev busca centralizar essas informações em uma única plataforma, transformando os dados do dia a dia em informações claras que auxiliem o produtor no acompanhamento de seus resultados e na tomada de decisões durante cada safra.

# TECNOLOGIAS UTLIZADAS

### LARAVEL
O Laravel será utilizado como framework principal para o desenvolvimento da aplicação. A escolha se deve à sua estrutura organizada, que facilita a implementação das funcionalidades, gerenciamento de rotas, regras de negócio e comunicação com o banco de dados.

### HTML
O HTML será utilizado para estruturar as páginas da aplicação, definindo os elementos que serão apresentados ao usuário. Sua utilização é essencial para a construção da interface e permite organizar o conteúdo de forma semântica e estruturada.

### CSS
O CSS será utilizado para definir a apresentação visual da aplicação, permitindo personalizar elementos como cores, tamanhos, espaçamentos e disposição dos componentes. A tecnologia será utilizada para garantir uma interface organizada e adequada às necessidades do sistema.

### JavaScript
O JavaScript será utilizado para adicionar interatividade e comportamentos dinâmicos à aplicação, permitindo melhorar a experiência do usuário por meio de recursos como validações, atualizações de informações e interações com os elementos da interface.

### BOOTSTRAP
O Bootstrap será utilizado como framework de estilos para auxiliar na construção da interface. A escolha se deve à disponibilidade de componentes prontos, facilitando a criação de uma interface padronizada, organizada e adaptável a diferentes tamanhos de tela.

### MySQL
O MySQL será utilizado como sistema gerenciador de banco de dados da aplicação. A escolha se deve ao fato de ser um banco de dados relacional amplamente utilizado, adequado para armazenar e relacionar as informações do sistema de forma estruturada, além de possuir integração com o Laravel.

### GitHub
O GitHub será utilizado para hospedagem do código-fonte e gerenciamento do desenvolvimento do projeto. Sua utilização permitirá o controle de versões por meio do Git, possibilitando acompanhar as alterações realizadas, manter um histórico do desenvolvimento e facilitar o trabalho colaborativo entre os integrantes da equipe.

# LIMITE WIP
O projeto utilizará limites WIP para organizar o fluxo de tarefas no quadro Kanban, permitindo no máximo 2 cartões em "Em andamento" e 2 cartões em "Revisão". Quando o limite for atingido, novas tarefas deverão aguardar até que haja espaço. O WIP considera a quantidade de cartões, independentemente do número de pessoas trabalhando em cada tarefa.

# EXECUÇÃO e TESTES
### Instalar as dependências
composer install && npm install

### Executar o produto
php artisan serve (abre em [http://127.0.0.1:8000](http://127.0.0.1:8000))

### Rodar os testes
php artisan test (executa os testes)
php artisan test --coverage (executa os testes e calcula a cobertura do código)

# RESULTADOS FINAIS
#### Branch: master
#### Status: VERDE
#### Testes: 37 passed (63 assertions) — após a refatoração continuou 37 passed (63 assertions), incluindo o caso de exceção quando o cliente não pertence à fazenda.
Integridade da suíte: A suíte roda com o comando do README, todos os testes passam no commit avaliado e nenhum commit de ficha altera asserção de teste.

#### OBS: A cobertura caiu de **29,2% para 25,9%** sem perda de qualidade: todos os **37 testes (63 asserções)** passaram, mas eliminar código duplicado reduziu linhas repetidas que antes inflavam o total coberto.


