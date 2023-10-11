# Projeto de Gestão de Transações Imobiliárias

### Objetivos do projeto

Desenvolver um sistema de gestão de transações imobiliárias que permita a agentes, compradores e avaliadores colaborar eficazmente, garantindo a transparência e eficiência em todo o ciclo de vida de uma transação.

#### Problemas a resolver

* Complexidade das transações imobiliárias.
* Dificuldade em direcionar propriedades que correspondam aos critérios dos compradores.
* Falta de transparência nas etapas de negociação e documentação legal.
* Necessidade de melhorar a comunicação entre todas as partes envolvidas nas transações.
* Gerenciamento ineficiente de documentos legais e contratos.

#### Objetivos de Negócio e benefícios do projeto:

* Redução do tempo médio necessário para realizar uma transação imobiliária.
* Facilitação na pesquisa e seleção de propriedades.
* Maior transparência e segurança nas negociações e documentação legal.
* Melhorar a comunicação entre compradores, vendedores e agentes imobiliários.
* Simplificação do processo de gestão de documentos legais.
* Aumento da eficiência operacional das agências imobiliárias.
* Potencial aumento das vendas.

---

### Diagrama de Contexto

*O diagrama de contexto será inserido aqui após a sua criação no Visual Paradigm.*

---

### Descrição de Stakeholders

#### Roda dos interessados
Para identificar os stakeholders utilizámos a técnica da roda dos interessados:

![Roda dos interessados](https://i.postimg.cc/vT04trFg/Roda-dos-interessados.jpg)
![Roda dos interessados](https://github.com/zorkpt/repo_TP-AMS/blob/main/Roda%20dos%20interessados.jpg)


#### Descrição dos Stakeholders

##### Internos:

- **Administrador**: Dono e realiza a gestão da empresa com foco na sua rentabilidade.
- **Agente Imobiliário**: Representa a agência e é responsável por negociar propostas.

##### Clientes:

- **Comprador**: Procura propriedades para comprar. Interage com o sistema para enviar propostas.
- **Vendedor**: Deseja vender sua propriedade e interage com o sistema para listar e avaliar propostas.

##### Fornecedores:

- **Empresas de Segurança de Dados**: Oferecem soluções de segurança de dados para proteger informações sensíveis e pessoais armazenadas no sistema.
- **Empresas de Soluções de Software**: Empresas que fornecem software, ferramentas de desenvolvimento ou componentes de software necessários para construir e manter o sistema de gestão de transações imobiliárias.
- **Fornecedores de Hardware**: Empresas que fornecem hardware de computação, como servidores, computadores e dispositivos de rede necessários para executar o sistema.
- **Fornecedores de Serviços de Pagamento Online**: Empresas que fornecem soluções de pagamento online, que podem ser integradas ao sistema para facilitar o pagamento de transações.

##### Competidores:

- **Plataformas de Registo de Propriedades Online**
- **Empresas de Software de Gestão Imobiliária**
- **Plataformas de Leilões Imobiliários Online**
- **Startups de Tecnologia Imobiliária**

##### Reguladores:

- **Instituto dos Registos e do Notariado (IRN)**: O IRN é responsável pelo registo de propriedades e pela gestão de escrituras e documentos legais relacionados a transações imobiliárias em Portugal. Eles regulam o processo de escritura pública, que é essencial em transações imobiliárias.
- **Autoridade Tributária e Aduaneira**: A Autoridade Tributária é responsável pela cobrança de impostos sobre transações imobiliárias, incluindo o Imposto Municipal sobre Transmissões Onerosas de Imóveis (IMT) e o Imposto de Selo. Eles têm regulamentos específicos sobre a tributação de transações imobiliárias.
- **Comissão do Mercado de Valores Mobiliários (CMVM)**: A CMVM regula o mercado financeiro em Portugal e algumas transações imobiliárias. Eles regulamentam a transparência e a divulgação de informações financeiras relacionadas a esses investimentos.
- **Reguladores de Proteção de Dados**: Em conformidade com o Regulamento Geral de Proteção de Dados (RGPD) da União Europeia, reguladores de proteção de dados em Portugal, como a Comissão Nacional de Proteção de Dados (CNPD), supervisionam o tratamento de dados pessoais relacionados a transações imobiliárias.
- **Instituições Financeiras Reguladoras**: Os reguladores que supervisionam as atividades de bancos e instituições financeiras, como o Banco de Portugal etc.., podem ser relevantes quando transações imobiliárias envolvem financiamento ou hipotecas.
- **Entidades Locais e Câmaras Municipais**: As autoridades locais e as câmaras municipais podem impor regulamentos de planeamento urbano e construção, que são essenciais em transações imobiliárias.

##### Parceiros:

- **Avaliador Externo**: Faz a avaliação da propriedade envolvida na transação.
- **Marketing e Publicidade**: Agências de marketing e publicidade que podem ajudar a promover o sistema.
- **Parceiros Jurídicos e de Conformidade**: Advogados ou consultores jurídicos especializados em regulamentação imobiliária e conformidade com as leis, ajudando a garantir que o sistema cumpra todas as obrigações legais.

***

### Áreas Funcionais
#### Gestão de Utilizadores e Contas
* Criação de novas contas de utilizador
* Autenticação segura de utilizadores
* Autorização de acesso com base em permissões
* Edição e eliminação de perfis de utilizadores

#### Pesquisa e Listagem de Propriedades
* Pesquisa de propriedades por critérios como localização, preço, tipo e características
* Listagem de propriedades disponíveis
* Visualização de detalhes de propriedades e fotografias

#### Gestão de Transações e Contratos
* Criação de propostas de compra ou venda
* Gerar contratos legais com detalhes das transações
* Acompanhamento das etapas das transações
* Registo e gestão de pagamentos e comissões

#### Sistema de Comunicação
* Mensagens internas entre utilizadores, agentes imobiliários e administradores
* Notificações de atualizações de propriedades ou transações
* Agendamento de visitas a propriedades
* Suporte ao cliente através de chat ou mensagens

#### Relatórios e Análises
* Gerar relatórios sobre transações
* Análises de mercado e tendências imobiliárias
* Acompanhamento do desempenho dos agentes imobiliários

#### Gestão de Documentação Legal
* Armazenamento seguro de documentos legais, como contratos e escrituras
* Gestão de documentos necessários para transações imobiliárias
* Garantia de conformidade com regulamentos e leis indicadas

#### Gestão de Administração e Segurança
* Gestão de utilizadores e permissões de acesso
* Manutenção do sistema, incluindo backups e atualizações
* Garantia de segurança de dados e proteção da privacidade
* Conformidade com regulamentos RGPD

#### Interação com Terceiros
* Trocas de informações com serviços externos, como bancos e serviços de pagamento online

#### Avaliação e Negociação
* Avaliação externa de propostas de compra ou aluguer
* Facilitação das negociações entre compradores e vendedores
* Tomada de decisão sobre a aceitação ou rejeição de propostas com base na análise e margem de lucro

---


