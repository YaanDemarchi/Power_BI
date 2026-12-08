1. O que é Power BI?
apps.microsoft.com
O Microsoft Power BI é uma ferramenta da Microsoft utilizada para transformar dados em informações visuais que ajudam empresas a tomar decisões.

Imagine uma empresa que possui milhares de informações sobre:
- Clientes.
- Vendas.
- Produtos.
- Faturamento.
- Despesas.
- Estoque.
O Power BI consegue organizar essas informações e transformá-las em gráficos, indicadores e painéis interativos.

Esses painéis são chamados de Dashboards.
2. O que podemos fazer com Power BI?
Análise de vendas

Identificar faturamento, produtos mais vendidos e desempenho.
Análise financeira

Acompanhar receitas, despesas e resultados.
Análise de saúde

Analisar atendimentos, pacientes e procedimentos.
Indicadores empresariais

Acompanhar metas e desempenho de negócios.
3. Power BI, SQL e Python: qual a diferença?
Essas três ferramentas podem trabalhar juntas.
Ferramenta	Principal função
SQL	Consultar e organizar dados em bancos de dados.
Python	Programar, automatizar e analisar dados.
Power BI	Criar relatórios e visualizações de dados.
Um exemplo prático:

Imagine uma clínica veterinária fictícia.
1. O SQL consulta o banco de dados e encontra todos os pacientes.
2. O Python pode analisar informações e automatizar tarefas.
3. O Power BI transforma os dados em gráficos e relatórios.
excelverton.com.br
4. Nosso plano de estudos
Minha sugestão é seguir esta sequência:
1. Aula 01 — Introdução ao Power BI
   
   Conhecer a ferramenta e sua interface.
2. Aula 02 — Importação de dados
   
   Aprender a importar planilhas do Excel e arquivos CSV.
3. Aula 03 — Tratamento de dados
   
   Conhecer o Power Query e aprender a organizar informações.
4. Aula 04 — Visualizações
   
   Criar gráficos, tabelas e indicadores.
5. Aula 05 — DAX
   
   Aprender fórmulas e cálculos dentro do Power BI.
6. Aula 06 — Projeto prático
   
   Criar um dashboard completo de uma clínica veterinária fictícia.
5. Vamos começar?
Primeiro, precisamos preparar o ambiente de estudos.
Power BI Desktop

É o programa que utilizaremos para aprender e criar nossos primeiros dashboards. Pode ser baixado gratuitamente no Windows.

Acessar página oficial do Power BI Desktop.
Uma pergunta antes de começarmos:

Você já tem o Power BI instalado no seu computador ou ainda precisamos fazer a instalação?

Vamos por partes, assim como fizemos com Python e SQL!

Não possuo instalado
Perfeito! Então vamos fazer a instalação juntos, passo a passo. Não precisa ter conhecimento prévio. 

Como você utiliza Windows, recomendo instalar pela Microsoft Store, pois ela facilita as atualizações automáticas.
Etapa 1 — Baixar o Power BI


Após baixar o app, 

Aula 01 — Conhecendo o Power BI
1. Abra o Power BI Desktop
Ao abrir o programa, você provavelmente verá uma tela inicial com opções como:
- Obter dados.
- Excel.
- SQL Server.
- Colar dados.
- Abrir outros relatórios.
Por enquanto, vamos utilizar a opção Inserir dados, que permite criar uma pequena tabela diretamente no Power BI.
2. Criando nossa primeira tabela
Clique em Inserir dados (ou Enter data, dependendo do idioma).

Vamos criar uma tabela chamada Atendimentos.

Insira estas informações:
Paciente	Espécie	Idade	Valor
Luke	Cão	5	180
João	Gato	3	150
Thor	Cão	8	220
Mel	Gato	2	150
Bob	Cão	4	180
Nina	Gato	6	200
Max	Cão	1	150
Luna	Gato	4	180


learn.microsoft.com


Depois:
1. Nomeie a tabela como Atendimentos.
2. Clique em Carregar.
Pronto! Você acabou de criar sua primeira tabela no Power BI.
3. Conhecendo a interface



proprofs.com


Existem três áreas importantes:
Área	Função
Relatório	Onde criamos gráficos e dashboards.
Dados	Onde visualizamos nossas tabelas.
Modelo	Onde organizamos relacionamentos entre tabelas.

Também existe o painel de Visualizações, onde encontramos gráficos, tabelas e cartões.


Antes de avançar, quero explicar um conceito importante: no Power BI, os dados são a matéria-prima dos nossos relatórios.
1. Entendendo a tela de Dados

learn.microsoft.com


Nessa tela, você consegue:
- Visualizar os registros da tabela.
- Conferir os nomes das colunas.
- Verificar os tipos de dados.
- Identificar possíveis erros nas informações.
Observe também o painel à direita, chamado Dados (ou Campos em versões anteriores). Nele deve aparecer nossa tabela Atendimentos.
2. Entendendo os tipos de dados
Cada coluna possui um tipo de informação.
Coluna	Tipo de dado
Paciente	Texto
Espécie	Texto
Idade	Número inteiro
Valor	Número inteiro ou decimal

Isso é importante porque o Power BI precisa saber como interpretar cada informação.

Por exemplo:
- Idade pode ser utilizada em cálculos.
- Valor pode ser somado.
- Espécie pode ser utilizada para separar cães e gatos.
3. Vamos conferir sua tabela
Quero que você faça uma pequena verificação:
1. Clique na coluna Paciente.
2. Observe a opção Tipo de dados na barra superior.
3. Faça o mesmo com Idade.
4. Confira também a coluna Valor.
Não precisa alterar nada se os tipos já estiverem corretos.
4. Nosso primeiro conceito de análise de dados
Imagine que o responsável pela clínica pergunte:

"Quantos cães e gatos foram atendidos?"

Temos oito registros na tabela:
- 4 cães.
- 4 gatos.
- 8 atendimentos no total.
O Power BI consegue transformar essas informações em um gráfico automaticamente.
