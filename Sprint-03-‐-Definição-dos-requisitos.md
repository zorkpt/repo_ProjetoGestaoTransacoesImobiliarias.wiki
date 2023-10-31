## <a name="_toc149676405"></a>**Modelo de casos de uso (CdU):**
![](Aspose.Words.f823f41c-b521-4aa9-985d-18f11f32a75d.001.png)

<a name="_toc149676413"></a>**Figura 5 - Diagrama de casos de uso**

<a name="_toc149676414"></a>**Tabela 1 - Lista de casos de uso**

|<a name="_hlk149658043"></a>**Nº caso de uso**|**Nome caso de uso**|**Descrição caso de uso**|
| :- | :- | :- |
|**UC01**|Criar relatórios do lucro da empresa|Permite ao administrador criar relatórios relacionados ao lucro da empresa|
|**UC02**|Criar relatórios de desempenho de vendas de imóveis por equipas de agentes imobiliários|Permite ao gestor de área criar relatórios de desempenho das vendas realizadas por diferentes equipas de agentes imobiliários|
|**UC03**|Validar avaliações e reavaliações dos imóveis|O gestor de área pode validar as avaliações e reavaliações feitas para os imóveis|
|**UC04**|Avaliar contraproposta do cliente|O gestor de área pode avaliar a contraproposta feita por um cliente durante uma negociação imobiliária|
|**Nº caso de uso**|**Nome caso de uso**|**Descrição caso de uso**|
|**UC05**|Registar contraproposta do cliente|Permite ao agente imobiliário registar uma contraproposta de negociação de um imóvel despoletada pelo cliente|
|**UC06**|Agendar visitas aos imóveis com o cliente|O agente imobiliário pode agendar visitas a imóveis com o cliente|
|**UC07**|Registar imóveis|O agente imobiliário tem a capacidade de registar novos imóveis no sistema|
|**UC08**|Efetuar negócio do imóvel|O agente imobiliário pode finalizar e efetuar o negócio de um imóvel|
|**UC09**|Criar documentação da compra ou venda do imóvel|Permite ao agente imobiliário criar documentação necessária para formalizar a compra ou venda de um imóvel|
|**UC10**|Avaliar um imóvel|O avaliador externo pode realizar uma avaliação de um imóvel|
|**UC11**|Criar relatórios de avaliação dos imóveis|O avaliador externo pode criar relatórios baseados nas avaliações feitas aos imóveis.|
|**UC12**|Propor venda|O cliente pode propor a venda de um imóvel|
|**UC13**|Propor compra|O cliente pode propor a compra de um imóvel|


## <a name="_toc149676406"></a>**Regras de negócio:**
<a name="_toc149676415"></a>**Tabela 2 - Lista de regras de negócio**

|**Nº da RN**|**Nome da RN**|**Descrição da RN**|**Origem da RN**|
| :- | :- | :- | :- |
|**RN01**|Verificação de Elegibilidade para Compra ou Venda|Antes de permitir que um cliente compre ou venda um imóvel, o sistema deve verificar se o cliente cumpre os critérios de elegibilidade (idade mínima, documentação válida, etc.)|Restrições legais e políticas organizacionais|
|**RN02**|Avaliação de Imóveis|Todos os imóveis registados para venda devem ser avaliados por um avaliador externo credenciado|Procedimentos operacionais e políticas organizacionais|
|**RN03**|Agendamento de Visitas|As visitas aos imóveis só podem ser agendadas por agentes imobiliários e devem ser confirmadas pelo vendedor e pelo comprador|Procedimentos operacionais|
|**RN04**|Gestão de Documentação|Todos os documentos necessários para a transação devem ser armazenados de forma segura e só podem ser acedidos por pessoas autorizadas|Restrições legais e políticas organizacionais|
|**RN05**|Pagamentos Seguros|Todas as transações financeiras devem ser processadas através de um gateway de pagamento seguro|Restrições legais e políticas organizacionais|
|**RN06**|Comissões e Taxas|As comissões e taxas aplicáveis devem ser claramente comunicadas a todas as partes antes da conclusão da transação|Políticas organizacionais|
|**RN07**|Relatórios Financeiros|Os relatórios financeiros só podem ser gerados e acedidos por administradores|Políticas organizacionais|

|**Nº da RN**|**Nome da RN**|**Descrição da RN**|**Origem da RN**|
| :- | :- | :- | :- |
|**RN08**|Negociação de Preço|Qualquer negociação de preço ou contraproposta deve ser validada pelo gestor de área|Procedimentos operacionais|
|**RN09**|Publicidade e Promoção|A publicidade de imóveis disponíveis deve seguir as diretrizes de marketing da empresa e as leis de publicidade|Restrições legais e políticas organizacionais|
|**RN10**|Prazos de Resposta|Agentes imobiliários devem responder aos clientes dentro de um prazo definido (por exemplo, 24 horas)|Procedimentos operacionais|
|**RN11**|Revisão de Publicidade|Todas publicidades dos imóveis devem ser revisadas e aprovadas por um gestor de área antes de serem publicadas|Políticas organizacionais|
|**RN12**|Histórico de Transações|O sistema deve manter um histórico completo de todas as transações imobiliárias realizadas|Restrições legais e políticas organizacionais|
|**RN13**|Conformidade Fiscal|Todas as transações devem ser reportadas às autoridades fiscais conforme as leis locais e nacionais|Restrições legais|
|**RN14**|Avaliações de Clientes|Os clientes podem avaliar agentes imobiliários com base no serviço prestado, mas todas as avaliações devem ser moderadas antes de serem publicadas|Políticas organizacionais|
|**RN15**|Limites de Preço|O sistema deve permitir a definição de um intervalo de preço mínimo e máximo para a pesquisa de imóveis|Procedimentos operacionais|

**

|**Nº da RN**|**Nome da RN**|**Descrição da RN**|**Origem da RN**|
| :- | :- | :- | :- |
|**RN16**|Verificação de Identidade|A identidade de todos os clientes deve ser verificada usando documentação apropriada antes de qualquer transação|Restrições legais|
|**RN17**|Condições de Cancelamento|As condições sob as quais uma transação pode ser cancelada devem ser claramente definidas e comunicadas a todas as partes|Políticas organizacionais|
|**RN18**|Acesso a Relatórios|Apenas administradores e gestores de área têm acesso a relatórios financeiros e de desempenho|Políticas organizacionais|
|**RN19**|Conflitos de Interesse|Qualquer conflito de interesse entre agentes imobiliários e clientes deve ser declarado e gerido de acordo com as diretrizes da empresa|Restrições legais e políticas organizacionais|
|**RN20**|Limite de Anúncios por Vendedor|Cada vendedor pode ter um número máximo de anúncios ativos simultaneamente|Políticas organizacionais|
|**RN21**|Prazo para Conclusão de Venda|Uma vez iniciada a negociação, o agente imobiliário e o cliente têm um prazo máximo (por exemplo, 30 dias) para concluir a venda.|Procedimentos operacionais|
|**RN22**|Verificação de Crédito para Compradores|Antes de concluir uma venda, o crédito do comprador deve ser verificado.|Restrições legais e políticas organizacionais|
|**RN23**|Comissões para Agentes Imobiliários|As comissões para agentes imobiliários são calculadas com base numa percentagem fixa do valor de venda do imóvel|Políticas organizacionais|
|**RN24**|Publicidade de Imóveis|Os imóveis que estão há mais tempo no sistema sem venda devem ser mais frequentemente promovidos em campanhas publicitárias|Políticas organizacionais|
**


|<a name="_hlk149660171"></a>**Nº da RN**|**Nome da RN**|**Descrição da RN**|**Origem da RN**|
| :- | :- | :- | :- |
|**RN25**|Prioridade de Atendimento|Clientes que já realizaram transações bem-sucedidas anteriormente têm prioridade|Políticas organizacionais|
|**RN26**|Confidencialidade de Dados|Todos os dados pessoais dos clientes devem ser armazenados de forma segura e em conformidade com as leis de proteção de dados|Restrições legais|
|**RN27**|Avaliação de Desempenho dos Agentes|O desempenho dos agentes imobiliários deve ser avaliado semestralmente com base em métricas como número de vendas concluídas, satisfação do cliente, etc.|Políticas organizacionais|
|**RN28**|Revisão de Preços|Os preços dos imóveis devem ser revistos a cada 6 meses ou em caso de mudanças significativas no mercado imobiliário|Procedimentos operacionais|
|**RN29**|Condições para Devolução de Pagamentos|As condições sob as quais os pagamentos podem ser devolvidos ou cancelados devem ser claramente definidas.|Políticas organizacionais|


## <a name="_toc149676407"></a>**Requisitos não funcionais – técnicos:**
<a name="_toc149676416"></a>**Tabela 3 - Lista de requisitos não funcionais**

|**Nº do RNF**|**Nome do RNF**|**Descrição do RNF**|**Categoria do RNF**|
| :- | :- | :- | :- |
|**RNF01**|Tempo de Resposta|O sistema deve ser capaz de carregar páginas e responder a consultas em menos de 2 segundos|Desempenho|
|**RNF02**|Segurança dos Dados|Todos os dados sensíveis devem ser criptografados usando algoritmos de criptografia de padrão industrial|Segurança|
|**RNF03**|Compatibilidade de Navegadores|O sistema deve ser compatível com os navegadores mais populares, como Chrome, Firefox, Safari e Edge|Compatibilidade|
|**RNF04**|Escalabilidade|O sistema deve ser capaz de suportar até 10.000 pessoas em simultâneos|Escalabilidade|
|**RNF05**|Backup Automático|Backups automáticos dos dados devem ser realizados diariamente|Segurança|
|**RNF06**|Autenticação de Dois Fatores|Para aceder áreas sensíveis do sistema, como relatórios financeiros, deve ser exigida autenticação de dois fatores|Segurança|
|**RNF07**|Acessibilidade|O sistema deve ser acessível e seguir as diretrizes para acessibilidade na web|Usabilidade|
|**RNF08**|Logs de Auditoria|Todas as ações críticas realizadas no sistema devem ser registadas em logs de auditoria|Segurança|
|**RNF09**|Interface Responsiva|O sistema deve ser responsivo e adaptar-se a diferentes tamanhos de ecrãs, incluindo dispositivos móveis|Usabilidade|
**


|**Nº do RNF**|**Nome do RNF**|**Descrição do RNF**|**Categoria do RNF**|
| :- | :- | :- | :- |
|**RNF10**|Integração com APIs de Pagamento|O sistema deve ser capaz de integrar-se com APIs de pagamento como PayPal, Cripto, etc.|Integração|
|**RNF11**|Documentação Técnica|Deve haver documentação técnica completa para facilitar a manutenção e futuras atualizações do sistema.|Manutenção|
|**RNF12**|Testes Automatizados|O sistema deve ter uma cobertura de testes automatizados de pelo menos 80%|Qualidade|
|**RNF13**|Monitorização em Tempo Real|O sistema deve fornecer ferramentas de monitorização em tempo real para seguir métricas como tempo de atividade, erros e uso de recursos.|Manutenção|
|**RNF14**|Notificações por E-mail/SMS|O sistema deve enviar notificações automáticas por e-mail ou SMS para eventos importantes, como a conclusão de uma venda|Usabilidade|
|**RNF15**|Conformidade com Regulamentos|O sistema deve cumprir regulamentos locais e internacionais, como o RGPD para a proteção de dados|Legal|
|**RNF16**|Recuperação de Falhas|O sistema deve ter um plano de recuperação de falhas para restaurar funcionalidades em caso de falha crítica|Segurança|


## <a name="_toc149676408"></a>**Pressupostos e restrições:**
<a name="_toc149676417"></a>**Tabela 4 - Lista de pressupostos e restrições**

|**Nº do PC**|**Nome do PC**|**Descrição do PC**|
| :- | :- | :- |
|**PC01**|Disponibilidade de Recursos|Assume-se que todos os recursos humanos e tecnológicos necessários estarão disponíveis durante o ciclo de vida do projeto|
|**PC02**|Conhecimento Técnico|Presume-se que a equipa tem o conhecimento técnico necessário para desenvolver o sistema|
|**PC03**|Cooperação dos Stakeholders|Assume-se que todos os stakeholders, como agentes imobiliários e avaliadores externos, estarão disponíveis e cooperativos durante o projeto|
|**PC04**|Conformidade Legal|Assume-se que todas as atividades do projeto estarão em conformidade com as leis e regulamentos locais e internacionais|
|**PC05**|Dados de Mercado|Presume-se que os dados de mercado necessários para avaliações de imóveis estarão disponíveis e são fiáveis|
|**PC06**|Orçamento|O projeto tem um orçamento fixo que não pode ser excedido|
|**PC07**|Prazo de Entrega|O sistema deve ser desenvolvido e lançado até uma data específica|
|**PC08**|Acesso a Dados Sensíveis|O acesso a dados sensíveis, como informações financeiras dos clientes, é restrito a utilizadores autorizados. |
|**PC09**|Horas de Trabalho|A equipa de desenvolvimento tem um número fixo de horas de trabalho por semana, limitando o tempo disponível para o projeto|

