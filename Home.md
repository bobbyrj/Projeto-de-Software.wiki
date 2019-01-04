Welcome to the Projeto-de-Software wiki!

https://github.com/bobbyrj/Projeto-de-Software
https://www.caelum.com.br/apostila-java-web/servlets/#pegando-os-parmetros-da-requisio


# páginas
1. **index**- página inicial
1. **login**- página de login
1. **uploadArquivo** - exibe a tela para selecionar o arquivo xml 
1. **selecionaProduto** - exibe os produtos disponíveis na nota fiscal e os itens que já tiveram suas notas fiscais inseridas
1. **insereProduto** - exibe um produto com a devida quantidade para inserção de numero de serie
1. **troca** - recebe o numero de serie para pesquisa no bd
1. **completaTroca** - escolhe o motivo da troca (garantia ou devolução) e se vai dar baixa ou trocar o produto inserindo o novo numero de serie
1. **erroBD** - exibe o erro ocorrido
1. **sucessoBD** - exibe a operação que foi realizada no bd
1. **geraRelatorio** - seleciona o tipo de relatório requerido
1. **resultadoRelatorio** - exibe o relatório selecionado

# servlet
1. **insereBD** - Inserção no banco de dados dos itens importados do xml
1. **insereTroca** - Inserção no banco de dados dos itens da troca
1. **trocaItem** - Redirecionar após verificar no BD o número de série do item a ser trocado
1. **completaTroca.jsp** - Troca item com número de serie validado no BD 
1. **erroBD.jsp** - erros relacionados ao banco de dados
1. **uploadArquivo** - guarda o arquivo selecionado no computador

# objetos
1. **arquivo**
1. **conexaoBD**
1. **item**
1. **notafiscal**
1. **produto**
1. **troca**
1. **usuarioBD**




