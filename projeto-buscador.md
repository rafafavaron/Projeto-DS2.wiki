ENGENHARIA DE PRODUTO DO BUSCADOR DE PRODUTOS ESPORTIVOS 


Autores: 
	Data de emissão:

Revisor:
	Data de revisão:



Versão 01.00


 
FOLHA DE CONTROLE DE REVISÕES
Número da revisão	Data de emissão	Registro de modificações
00	09/09/19	* Processo de negocio
* Visão Infraestrutura
* Funções de software
* Requisitos não funcionais

* 01	09/09/19	Visão tecnologia 
* 02	13/09/19	Visão computação 
* 03	16/09/19	Visão Empresa
* 04	16/09/19	Visão Informação
* 05	30/09/19	Detalhes do produto
* 06		
* 07		
* 08		
* 09		
* 10		



Envolvidos na elaboração 
* Caio Marques Ribeiro,
* Rafael Favaron,
* Rafael Fecchio,
* Fellipe Roveri.
 
Controle de Versão
Versão	Data	Razões para alteração	Responsável
1.00		Versão Inicial	
			
			
			
 
1.	OBJETIVO
–	Criar um serviço de busca de produto de esporte para ajudar ao consumidor a achar produtos com o melhor preço em lojas de confiança na internet com rapidez 

2.	DETALHES DO PRODUTO

Um site que ira buscar as melhores empresas na internet que seja confiável e tenha o melhor preço para o consumirdor, para o consumidor achar rapidamente um site confiável e com um preço barato para economizar sem ter muita procura.

  * 1. O caso de uso começa quando o usuário entra em nosso sitema e faz a busca sobre o produto desejado.
  * 2. O sistema faz a busca na base de dados que temos e mostra o resultado na tela.
    * 2.1. O sitema mostra todas as alternativas de sites existentes com nossa parceria, e valores de cada empresa.
  * 3. O Cliente seleciona o site desejado e é redirecionato para dar seguimento a sua busca.
  * 4. Ao final da compra do cliente, nós recebemos uma porcentagem da parceiria acordada com cada empresa que apresentamos em nosso site 
 
3.      VISÕES

Nessa seção do documento são descritas as visões do sistema, cada visão é uma abordagem ao sistema proposto evidenciando características específicas. Dessa forma, cada visão evidência as informações mais importantes do software para o interesse de análise de cada público alvo.

3.1	Visão – Empresa
 ![](https://github.com/rafafavaron/Projeto-DS2/blob/master/empresa.png)


3.1.1	– Modelar os  Processos de Negócio 
Eu como consumidor preciso encontrar o produto com o menor preço para economizar nas minhas compras.
•Considero está história atendida se:
–for possível buscar um produto por nome,
–for mostrado o nome da loja; foto, preço e descrição do produto.
–for possível filtrar produtos por preço
–existir um botão que acessa o site de venda da loja.

3.2	Visão - informação 
![](https://github.com/rafafavaron/Projeto-DS2/blob/master/informaçao%20.png)

3.3	Visão – Computação
![](https://github.com/rafafavaron/Projeto-DS2/blob/master/computaçao.png)

3.4	Visão – Infraestrutura
 ![](https://github.com/rafafavaron/Projeto-DS2/blob/master/infraestrutura.png)
	
3.5	Visão – Tecnologia
 ![](https://github.com/rafafavaron/Projeto-DS2/blob/master/tecnologia.png)

4.1	Funções do Software
Tabela 1 - Lista de Requisitos funcionais

ID RF	Descrição
1	Buscar um produto por nome 
2	Filtrar produto por menor preço
3	Registrar produtos buscados pelo usuário
4	Registrar encaminhamento para as lojas
5	Pesquisar produtos por categoria


4.2	 RNF
Tabela 2 - Lista de Requisitos não funcionais

1 O sistema deve ser pensado para ter disponibilidade de 95% e suportar 100 usuários simultâneos e tempo de resposta de 4 segundos.

2 Usuários sem nenhum treinamento devem conseguir buscar um produto com no máximo dois cliques.

6.0 Prototipos de tela
Index:
![](https://github.com/rafafavaron/Projeto-DS2/blob/master/pagina%20inicial.png)

Resultado da busca:
![](https://github.com/rafafavaron/Projeto-DS2/blob/master/busca.png)

Redirecionamento para o site do Parceiro:
![](https://github.com/rafafavaron/Projeto-DS2/blob/master/Compra.png)