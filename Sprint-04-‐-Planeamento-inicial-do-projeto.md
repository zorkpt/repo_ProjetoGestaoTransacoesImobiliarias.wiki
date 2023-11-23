a16368, a26339 e a26342
# <a name="_toc151487567"></a>**Sprint 04 - Planeamento inicial do projeto**
## <a name="_toc151487568"></a>**Arquitetura Técnica:**
1. **Servidores**:
   1. Optámos por servidores virtuais (em nuvem), as escolhas incluem fornecedores de nuvem como Azure ou Google Cloud que oferecem vários serviços (IaaS, PaaS, SaaS) e são selecionados com base na escalabilidade, custo, disponibilidade geográfica e conformidade com as leis de proteção de dados. Será uma arquitetura importante a adotar perante a aglomeração de dados de clientes ou imóveis dentro do sistema.
   1. Optámos por “descartar” a possibilidade de servidores físicos.
1. **Linguagens e Frameworks**:
- ***Linguagens de Programação:***

  Vamos explorar linguagens de programação como JavaScript e C#, escolhidas com base na experiência da equipa, nos requisitos de desempenho, no ecossistema de desenvolvimento e na adequação às necessidades do projeto. 

JavaScript é essencial para o desenvolvimento web, especialmente quando combinado com frameworks como Angular, React e Vue.js, que são baseados em JavaScript e oferecem uma rica experiência de user interface. 

Por outro lado, C# destaca-se como uma linguagem versátil e potente, ideal para construir APIs robustas para aplicações web, especialmente quando utilizamos o framework ASP.NET. Esta combinação oferece uma plataforma eficiente e escalável para o backend de aplicações web, facilitando a integração com diversos sistemas e garantindo um desempenho confiável.

- ***Linguagens de Marcação e Estilo:***

  Para complementar, vamos explorar linguagens de marcação e estilo como HTML e CSS, que são fundamentais para o desenvolvimento web. HTML é a espinha dorsal de qualquer página web, enquanto CSS é essencial para o design. Essas linguagens serão utilizadas em conjunto com os frameworks JavaScript para criar user interfaces atraentes e responsivas.
**


1. **Bases de Dados**:
   1. Como base de dados vamos explorar o MySQLServer, para efetuar modelos de dados relacionais com base na experiência da equipa.
1. **Bibliotecas:**

- Como bibliotecas de manipulação de dados vamos explorar D3.js para JavaScript: É uma biblioteca JavaScript poderosa e flexível para manipular documentos baseados em dados. D3 ajuda a trazer dados à vida utilizando HTML, SVG e CSS o que poderá ser essencial no nosso desenvolvimento web.
1. **Ferramentas de DevOps**:
- Para uma integração contínua/entrega, contínua (CI/CD) vamos explorar o GitLab CI ou GitHub Actions para automatizar o pipeline de deployment.
- Como IDE vamos trabalhar sobretudo em plataformas como Visual Studio Code e Visual Studio 2022.
1. **APIs**:
- **REST**: Para projetar APIs web em C# que poderá fazer uma “ligação” à nossa plataforma web.
### <a name="_toc151487569"></a>**Representação gráfica da arquitetura:**
![](Aspose.Words.4be251c6-d766-45d5-950f-6cdd9f420b3c.001.png)

<a name="_toc151487577"></a>**Figura 6 - Representação gráfica da arquitetura**

## <a name="_toc151487570"></a>**Preparação do Product Backlog:**
<a name="_toc151487583"></a>**Tabela 5 - Tabela de Products Backlog**

|Nr.|Funcionalidade|Descrição|Restrições|Prioridade|
| :- | :- | :- | :- | :- |
|1|Pesquisa de Imóveis|Como comprador, quero uma pesquisa avançada de imóveis para encontrar a casa dos meus sonhos. |Conclusão depende da disponibilidade de dados de imóveis.|Imprescindível|
|2|Destaque de Imóveis|Como vendedor, desejo um sistema de recomendações personalizadas para ajudar a destacar o meu imóvel no mercado a negrito com base nas preferências do comprador.|Necessita de algoritmos de recomendação implementados.|Imprescindível|
|3|Visualização de imóveis do vendedor|Como vendedor, desejo um painel de controlo para monitorar o desempenho dos meus imóveis registados, incluindo visualizações e interações de potenciais compradores. |Requer integração com dados de visualizações e interações. |Imprescindível|
|4|Ferramenta de tradução|Como comprador (estrangeiro), desejo uma opção de tradução automática de conteúdo para facilitar a compreensão em diferentes idiomas. |Requer integração com serviços de assinatura eletrónica. |Imprescindível|
|5|Segurança dos dados|Como administrador, desejo uma funcionalidade de registo e auditoria de atividades para garantir a segurança e conformidade dos dados. |Depende de tecnologias de tradução automática (Google Tradutor)|Imprescindível|
|6|Ferramenta de avaliações|Como avaliador externo, desejo um template de avaliações, bem como um local onde posso visualizar todos os imóveis pendentes de avaliação.|Requer formatos e procedimentos de avaliação estabelecidos. |Imprescindível|
|7|Formulário para submissão de avaliações|Como avaliador externo, desejo formulário onde possa submeter uma avaliação e ficar assoaciada a um imóvel específico.|Requer integração com informações de imóveis. |Imprescindível|
|8|Ferramenta de documentação|Como agente imobiliário, desejo uma ferramenta que simplifique a documentação do imóvel, incluindo contratos e relatórios de avaliação. |Requer integração com sistemas de documentação.|Muito Alta|
|9|Chat em tempo real|Como cliente, desejo uma função de chat em tempo real para obter assistência imediata de um agente imobiliário enquanto estou a utilizar a plataforma. |Depende da disponibilidade de agentes para chat em tempo real.|Muito Alta|
|10|Ferramenta de relatório de negócios por equipa|Como gestores de área, queremos uma ferramenta que permita visualizar o número de negócios realizados por cada agente imobiliário e por cada equipa de agentes.|Depende de dados de negócios de agentes e equipas. |Muito Alta|
|11|Ferramenta de visualização geral do lucro e negócios da empresa|Como administrador, desejo uma ferramenta que permita verificar o número de negócios feitos no país, bem como, relatorios de lucratividade.|Depende de dados de negócios e lucratividade. |Muito Alta|
|12|Notificações/Comunicações|Como comprador, desejo um sistema de notificações por e-mail para ser informado sobre novos imóveis que correspondem aos meus critérios de pesquisa. |Depende de infraestrutura de e-mails e configurações de notificações.|Alta|
|13|Ferramenta de assinaturas eletrónicas|Como agente imobiliário, desejo uma funcionalidade de assinatura eletrónica para acelerar o processo de fecho de negócios e contratos. |Nenhuma restrição específica mencionada |Alta|
|14|Ferramenta de formação interna|Como novo agente imobiliário, desejo formação e módulos de formação para usar eficazmente a plataforma da "Casa Ideal." |Requer desenvolvimento de conteúdo de formação e materiais interativos. |Normal|
|15|Ferramenta de recrutamento|Como gestores de área, queremos uma ferramenta de recrutamento de agentes imobiliários para selecionar e integrar novos agentes. |Requer procedimentos de recrutamento e integração estabelecidos.|Normal|
|16|Tutoriais e funcionalidades|Como novo agente imobiliário, desejo um guia interativo e tutoriais integrados na plataforma para aprender a utilizar todas as funcionalidades. |Requer políticas de segurança de dados bem definidas. |Normal|
|17|Notícias|Como interessado em imóveis, quero um portal de notícias para obter informações sobre o mercado imobiliário e as notícias da "Casa Ideal." |Dependente de fontes de notícias externas e atualizações regulares.|Baixa|


# <a name="_toc151487571"></a>**1ª versão do diagrama de classes:**
![Uma imagem com texto, captura de ecrã, design

Descrição gerada automaticamente](Aspose.Words.4be251c6-d766-45d5-950f-6cdd9f420b3c.002.png)

<a name="_toc151487578"></a>**Figura 7 - 1ª Versão Diagrama de Classes**

Projeto de Gestão de Transações Imobiliárias	— 3