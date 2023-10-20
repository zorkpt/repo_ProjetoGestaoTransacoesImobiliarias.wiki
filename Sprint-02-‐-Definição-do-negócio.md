# Processos de negócios (PN)

1. Compra de Imóveis (Processo core da empresa)
2. Venda de Imóveis (Processo core da empresa)
3. Avaliação de Imóveis (Processo core da empresa)
4. Agendamento de visitas aos Imóveis (Processo core da empresa)
5. Gestão de Documentação

## Descrição dos PN:

### 1. Processo de Compra de Imóveis:
#### Descrição: 
Este é o processo central da empresa, no qual os compradores interessados em adquirir imóveis pesquisam as opções disponíveis e procedem com a compra.
#### Fluxo: 
Compradores exploram os imóveis registados, selecionam os que correspondem aos seus critérios, entram em contato com agentes imobiliários para agendar visitas. Os avaliadores externos auxiliam os agentes imobiliários no processo de custo do imóvel e na transação do mesmo.
#### Objetivo: 
Facilitar a aquisição de imóveis por parte dos compradores, tornando o processo o mais transparente e eficiente possível.

### 2. Processo de Venda de Imóveis:
#### Descrição: 
Este processo central da empresa envolve os vendedores que desejam registar os seus imóveis para venda, tornando-os visíveis para possíveis compradores.
#### Fluxo: 
Vendedores entram em contato com os agentes imobiliários, que ajudam a registar os imóveis. Os agentes auxiliam na negociação com compradores e no fecho da venda.
#### Objetivo: 
Facilitar a venda de imóveis, proporcionando aos vendedores o apoio necessário e tornando os imóveis disponíveis no mercado.

### 3. Processo de Avaliação de Imóveis:
#### Descrição: 
Este processo trata da avaliação dos imóveis por avaliadores externos para determinar o seu valor de mercado.
#### Fluxo: 
Avaliadores externos recebem informação dos agentes imobiliários acerca do imóvel em questão, realizam análises e geram relatórios detalhados, que são usados para definir preços de venda apropriados.
#### Objetivo: 
Garantir que os imóveis sejam precificados de maneira justa e competitiva no mercado.

### 4. Processo de Agendamento de Visitas aos Imóveis:
#### Descrição: 
Esse processo permite que os compradores agendem visitas presenciais aos imóveis que têm interesse.
#### Fluxo: 
Compradores interessados num imóvel entram em contacto com agentes imobiliários para agendar visitas. Os agentes coordenam as visitas e acompanham os compradores.
#### Objetivo: 
Facilitar a visualização dos imóveis, ajudando os compradores a tomar decisões informadas.

### 5. Processo de Gestão de Documentação:
#### Descrição: 
Esse processo envolve a organização, armazenamento e gestão de documentos necessários para transações imobiliárias, como contratos, relatórios de avaliação e certificados.
#### Fluxo: 
Documentos relevantes são coletados, armazenados e gerenciados de maneira segura, permitindo acesso quando necessário durante o processo de compra e venda do imóvel.
#### Objetivo: 
Assegurar que todas as transações sejam documentadas adequadamente, seguindo as regulamentações e requisitos legais.

## Modelação do diagrama BPMN dos PN's principais:

![Diagrama BPMN Processo de venda de imóveis](https://github.com/zorkpt/repo_ProjetoGestaoTransacoesImobiliarias/blob/main/img/AMS_Venda.png)

![Diagrama BPMN Processo de compra de imóveis](https://github.com/zorkpt/repo_ProjetoGestaoTransacoesImobiliarias/blob/main/img/AMS_Compra.png)

#  Modelo de domínio

## Diagrama de classes de domínio:

![Diagrama de Classes de Domínio](https://github.com/zorkpt/repo_ProjetoGestaoTransacoesImobiliarias/blob/main/img/DiagramadeClassesInicial.png)

## Conceitos e Termos:
* Imóvel: Refere-se a uma propriedade, como uma casa, apartamento ou terreno, que está disponível para compra ou venda.
* Transações: Refere-se a um pagamento realizado através da compra ou venda de um imóvel.

## Entidades:

* Administrador: Um administrador é um utilizador com privilégios especiais que lida com a gestão financeira da empresa imobiliária. Monitorizam as finanças e o lucro da empresa.
* Gestor de Área: Um gestor de área é um profissional responsável por supervisionar e coordenar as atividades das equipas de agentes imobiliários numa região geográfica específica.
* Agente Imobiliário: Um agente imobiliário é um profissional que atua como intermediário entre vendedores e compradores. Eles ajudam na venda de imóveis e na negociação de transações.
* Avaliador Externo: Um avaliador externo é um profissional que avalia imóveis para determinar seu valor de mercado. Eles geram relatórios de avaliação.
* Cliente: Um cliente é uma pessoa ou entidade que procura comprar ou vender um imóvel. Eles podem ser compradores ou vendedores.
* Comprador: Um comprador é um cliente interessado em adquirir um imóvel.
* Vendedor: Um vendedor é um cliente que deseja registar um imóvel para posteriormente ser comprado.
* Imóvel: Um imóvel é uma propriedade disponível para compra ou venda. Ele pode ser do tipo "Moradia," "Apartamento" ou "Terreno."
* Moradia: Uma moradia é um tipo específico de imóvel que se refere a casas unifamiliares.
* Apartamento: Um apartamento é um tipo específico de imóvel que consiste em unidades habitacionais dentro de edifícios multifamiliares.
* Terreno: Um terreno é um tipo específico de imóvel que se refere a propriedades de terra vazia.
* Cidade: Uma cidade é uma área urbana onde os imóveis estão localizados.
* Freguesia: Uma freguesia é uma subdivisão administrativa menor dentro de uma cidade.
* Rua: Uma rua é um local específico onde um imóvel está situado.
* Transação: Representa uma transação imobiliária específica, que pode ser a compra ou venda de um imóvel. Ela regista informações essenciais relacionadas à transação.