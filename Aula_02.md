Aula 02 — Conhecendo o Power BI e trabalhando com dados
Objetivo de hoje: aprender a importar, visualizar e organizar dados dentro do Power BI.

Vamos utilizar uma base fictícia de uma clínica veterinária, assim conseguimos relacionar os exercícios com situações reais de gestão.
1. Conhecendo as principais áreas



learn.microsoft.com


O Power BI possui três áreas principais:
1. Relatório: onde criamos gráficos, indicadores e painéis.
2. Dados: onde visualizamos as tabelas e seus registros.
3. Modelo: onde organizamos os relacionamentos entre tabelas.
2. Nosso primeiro exercício
Vamos trabalhar com uma pequena base de pacientes:
Paciente	Espécie	Idade	Consulta (R$)
Luke	Cão	5	180
João	Gato	3	150
Mel	Cão	8	200
Nina	Gato	2	160
Thor	Cão	4	180

Nossa missão será transformar esses dados em informações visuais.
3. Primeiro passo: importar os dados
No Power BI Desktop:
1. Clique em Página Inicial.
2. Procure a opção Inserir dados.
3. Digite os dados da nossa tabela.
4. Dê o nome Pacientes.
5. Clique em Carregar.


community.fabric.microsoft.com



Vamos conferir antes de avançar!
Quero acompanhar sua tela para não pularmos nenhuma etapa.



Aula 02 — Etapa 2: conhecendo os dados
1. Vamos observar nossa tabela
Na tela Dados, você deverá encontrar a tabela Pacientes, com as seguintes colunas:
- Paciente
- Espécie
- Idade
- Consulta (R$)
Cada linha representa um paciente. Cada coluna representa uma informação sobre ele.

Isso é um conceito fundamental em análise de dados.
2. Vamos criar nossa primeira medida
Uma das funcionalidades mais importantes do Power BI é criar cálculos automaticamente.

Imagine que você queira saber:

Quanto sua clínica faturou com as consultas registradas?

Para isso, vamos criar uma medida.
1. Na parte superior, procure a opção Modelagem.
2. Clique em Nova medida.
3. Aparecerá uma barra para digitar uma fórmula.
4. Digite:
Faturamento Total = SUM(Pacientes[Consulta (R$)])


5. Pressione Enter.








datadice.io


Conceito importante
Essa linguagem se chama DAX (Data Analysis Expressions).

Ela é utilizada para criar cálculos, indicadores e análises dentro do Power BI.

Nossa fórmula significa:
- Faturamento Total: nome da medida.
- SUM: função que soma os valores.
- Pacientes: nome da tabela.
- Consulta (R$): coluna que contém os valores das consultas.
3. Seu primeiro desafio
Considerando os cinco pacientes da nossa tabela, qual será o faturamento total?
Qual é o resultado da soma das cinco consultas?

R$ 670,00

x R$ 870,00

R$ 920,00

R$ 1.000,00

Conferir respostaResposta correta!
Isso mesmo! R$ 870,00. Você acabou de aplicar um conceito fundamental do Power BI.

Depois desse exercício, vamos criar nosso primeiro cartão visual (Card), que mostrará o faturamento total da clínica automaticamente.

Aula 02 — Etapa 3: criando nosso primeiro indicador (Card)
Agora vamos transformar aquele cálculo em uma informação visual.

Objetivo: exibir o faturamento total da clínica em um cartão no painel.
1. Volte para a tela Relatório
Na barra lateral esquerda, clique no ícone de Relatório (geralmente o primeiro ícone, com aparência de gráfico).
2. Inserir um cartão
1. No painel Visualizações, procure o visual chamado Cartão (Card).
2. Clique nele.
3. Um cartão vazio aparecerá na página.
4. No painel Dados, localize a medida Faturamento Total.
5. Arraste essa medida para o campo de dados do cartão.





learn.microsoft.com


3. Resultado esperado
FATURAMENTO TOTAL
R$ 870,00
Exemplo do nosso primeiro indicador.
Pronto! Você acabou de criar seu primeiro indicador visual no Power BI.
4. Vamos conferir
Você conseguiu encontrar o visual Cartão e inserir a medida Faturamento Total?

Sim

