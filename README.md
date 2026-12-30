# Amethyst

# PRD — Plataforma de Gestão Inteligente de Conhecimento

**Versão:** 0.1  
**Status:** Draft  
**Fase:** Product Discovery concluído / Product Definition iniciado  
**Tipo de produto:** Plataforma web de assistência inteligente baseada em espaços de trabalho.

---

# 1. Visão geral

## 1.1. Descrição do produto

A plataforma será uma solução de gestão inteligente de conhecimento que permitirá aos usuários organizar informações em espaços de trabalho independentes e interagir com um assistente conversacional capaz de utilizar essas informações para responder perguntas, realizar análises e produzir sínteses contextualizadas.

O assistente combinará conhecimento documental, histórico de conversas, memória consolidada e conhecimento geral do modelo de linguagem.

Adicionalmente, poderá utilizar ferramentas disponibilizadas pela plataforma, como pesquisa na internet, mediante solicitação explícita do usuário.

O produto terá como principal interface uma experiência conversacional.

## 1.2. Objetivos do produto

- Permitir a organização de conhecimento em espaços de trabalho independentes.
- Facilitar a recuperação de informações presentes em diferentes documentos.
- Oferecer respostas contextualizadas a partir do conhecimento disponível.
- Permitir análises e sínteses envolvendo múltiplas fontes.
- Preservar o contexto de interações anteriores.
- Oferecer transparência sobre a origem das informações utilizadas.
- Utilizar técnicas de Inteligência Artificial para melhorar a qualidade e relevância das respostas.

## 1.3. Público-alvo

O público inicial será composto por usuários individuais que precisam organizar informações e utilizá-las como contexto para interações com modelos de Inteligência Artificial.

A plataforma não será inicialmente especializada em um domínio específico.

Possíveis cenários de utilização incluem:

- Estudos individuais.
- Pesquisas.
- Desenvolvimento de software.
- Documentação técnica.
- Organização de conhecimento profissional.
- Análise de documentos.
- Gestão de informações pessoais.

---

# 2. Princípios do produto

A evolução do produto deverá respeitar os seguintes princípios:

**Contextualização:** as respostas devem considerar o conhecimento disponível no espaço de trabalho.

**Isolamento:** informações de diferentes espaços de trabalho não devem ser compartilhadas automaticamente.

**Transparência:** o assistente deve identificar a procedência das informações utilizadas.

**Confiabilidade:** o assistente deve reconhecer incertezas, ausência de informações e contradições.

**Simplicidade:** a experiência principal deve permanecer centrada na interação conversacional.

**Flexibilidade:** a plataforma deve ser aplicável a diferentes domínios de conhecimento.

**Controle do usuário:** o usuário deve conseguir gerenciar seus documentos, conversas e memória consolidada.

---

# 3. Modelo conceitual

A plataforma será organizada hierarquicamente:

Usuário → Espaços de trabalho → Biblioteca e conversas.

Cada espaço de trabalho possuirá:

- Uma biblioteca de documentos permanentes.
- Uma coleção de conversas.
- Uma memória consolidada das conversas.
- Instruções personalizadas para o assistente.
- Configurações contextuais próprias.

Cada conversa possuirá:

- Histórico de mensagens.
- Configuração de memória.
- Anexos temporários.
- Eventuais informações derivadas para recuperação contextual.

Os espaços de trabalho serão independentes entre si.

---

# 4. Requisitos funcionais

## RF-001 — Gerenciamento de usuários

A plataforma deverá permitir cadastro e autenticação individual.

Cada usuário terá acesso exclusivamente aos seus próprios espaços de trabalho.

Não haverá compartilhamento ou colaboração entre usuários no MVP.

## RF-002 — Gerenciamento de espaços de trabalho

O usuário deverá conseguir:

- Criar espaços de trabalho.
- Listar seus espaços.
- Visualizar um espaço.
- Renomear espaços.
- Excluir espaços.

Cada espaço deverá possuir isolamento lógico de documentos, conversas, memória e contexto.

## RF-003 — Instruções personalizadas

Cada espaço deverá permitir a definição de instruções personalizadas para o assistente.

As instruções poderão contemplar:

- Objetivo do espaço.
- Contexto ou domínio de atuação.
- Preferências de comunicação.
- Formato das respostas.
- Orientações adicionais.

O usuário poderá editar essas instruções a qualquer momento.

As alterações serão aplicadas às próximas interações e não modificarão respostas anteriores.

As instruções de um espaço não deverão interferir em outros espaços.

## RF-004 — Biblioteca de documentos

Cada espaço deverá possuir uma biblioteca de documentos permanentes.

O usuário deverá conseguir:

- Adicionar documentos.
- Visualizar documentos cadastrados.
- Consultar o status de processamento.
- Identificar falhas de ingestão.
- Excluir documentos.

Os formatos iniciais suportados serão:

- PDF.
- TXT.
- Markdown.

A arquitetura deverá permitir a inclusão de novos formatos futuramente.

## RF-005 — Processamento de documentos

A inclusão de documentos deverá iniciar um fluxo de processamento.

O sistema deverá permitir acompanhar estados como:

- Aguardando processamento.
- Em processamento.
- Processado.
- Falha no processamento.

Os documentos processados deverão estar disponíveis para recuperação contextual.

A estratégia de extração, segmentação, indexação e armazenamento será definida durante o projeto técnico.

## RF-006 — Exclusão de documentos

A exclusão de um documento deverá invalidar todas as informações derivadas dele.

Isso inclui:

- Arquivo original.
- Conteúdo extraído.
- Segmentos de texto.
- Embeddings.
- Referências e metadados associados.

A invalidação lógica deverá ocorrer imediatamente.

A exclusão física poderá acontecer de maneira assíncrona.

Consultas iniciadas após a exclusão não poderão utilizar o conteúdo daquele documento.

## RF-007 — Gerenciamento de conversas

O usuário deverá conseguir:

- Criar conversas.
- Listar conversas.
- Renomear conversas.
- Arquivar conversas.
- Restaurar conversas arquivadas.
- Excluir conversas.

Conversas arquivadas deverão ficar disponíveis em uma listagem específica.

O arquivamento não deverá remover o histórico nem impedir sua utilização pela memória do projeto.

A exclusão deverá invalidar o histórico e todas as informações derivadas daquela conversa.

## RF-008 — Assistente conversacional

Cada espaço deverá disponibilizar um assistente conversacional.

O assistente deverá permitir:

- Responder perguntas.
- Consultar documentos.
- Localizar informações.
- Explicar conteúdos.
- Analisar documentos.
- Comparar informações entre fontes.
- Produzir sínteses.
- Identificar semelhanças e divergências.

A experiência deverá ser centrada no chat.

## RF-009 — Recuperação contextual

O assistente deverá utilizar informações disponíveis no espaço de trabalho para contextualizar suas respostas.

A recuperação deverá considerar:

- Documentos permanentes.
- Histórico da conversa atual.
- Memória consolidada de outras conversas, quando habilitada.
- Conhecimento geral do modelo.

A implementação poderá utilizar estratégias como busca semântica, busca lexical, busca híbrida e outras técnicas de recuperação.

A estratégia definitiva será estabelecida durante a implementação.

## RF-010 — Memória da conversa e memória do projeto

Cada conversa deverá possuir uma configuração de memória.

Duas modalidades estarão disponíveis:

**Memória da conversa**

O assistente poderá considerar somente o histórico da conversa atual.

**Memória do projeto**

O assistente poderá considerar o histórico atual e recuperar informações relevantes de outras conversas do mesmo espaço.

A configuração será individual por conversa.

O padrão inicial será memória da conversa.

Nenhuma modalidade poderá acessar informações de outros espaços de trabalho.

## RF-011 — Geração automática de memória

A aplicação deverá gerar automaticamente resumos das conversas.

A geração será disparada após o consumo de uma quantidade predefinida de tokens.

O limite será definido pela aplicação e não poderá ser configurado pelo usuário.

Os resumos deverão preservar:

- Assuntos discutidos.
- Principais conclusões.
- Decisões tomadas.
- Preferências e restrições explicitadas.
- Questões pendentes.

Deverá existir distinção entre decisões confirmadas pelo usuário, hipóteses e recomendações do assistente.

A estratégia de geração e atualização dos resumos será definida posteriormente.

## RF-012 — Gerenciamento da memória

O usuário deverá conseguir visualizar e gerenciar a memória consolidada do espaço.

A interface deverá permitir identificar a conversa de origem de cada informação.

As operações disponíveis deverão contemplar, no mínimo:

- Visualização dos resumos.
- Identificação das fontes de origem.
- Atualização da memória.
- Exclusão de informações consolidadas.

O comportamento detalhado dessas operações será refinado durante a definição da experiência do usuário.

## RF-013 — Anexos temporários

O usuário deverá conseguir anexar documentos diretamente a uma conversa.

Esses documentos:

- Serão associados à conversa específica.
- Não serão adicionados automaticamente à biblioteca permanente.
- Não estarão disponíveis para outras conversas.
- Poderão ser utilizados como contexto para responder às perguntas daquela conversa.

O ciclo de vida dos anexos temporários será independente da biblioteca permanente.

## RF-014 — Promoção de anexos

O usuário poderá promover um anexo temporário para a biblioteca permanente do espaço.

A aplicação deverá aproveitar o arquivo já armazenado, evitando novo upload desnecessário.

A promoção deverá iniciar o processamento necessário para inclusão na biblioteca.

O documento somente deverá ser disponibilizado como permanente após o processamento bem-sucedido.

## RF-015 — Pesquisa externa

O assistente poderá realizar pesquisas na internet quando solicitado explicitamente pelo usuário.

A pesquisa externa deverá ser identificada como fonte independente.

O assistente não deverá realizar pesquisas automaticamente apenas porque não encontrou informações suficientes nos documentos.

Os resultados deverão preservar referências às fontes externas utilizadas.

## RF-016 — Conhecimento geral do modelo

O assistente poderá utilizar seu conhecimento geral para complementar respostas.

Quando não encontrar suporte documental para determinada informação, deverá deixar isso explícito.

Não poderá inventar referências documentais.

Deverá distinguir informações recuperadas das fontes, conhecimento geral e inferências.

## RF-017 — Tratamento de incertezas

O assistente deverá:

- Admitir quando não souber responder.
- Informar quando não encontrar contexto suficiente.
- Reconhecer possíveis erros nas respostas.
- Identificar contradições entre fontes.
- Evitar apresentar informações não verificadas como fatos documentados.

## RF-018 — Referências e procedência

As respostas deverão apresentar referências aos documentos e conversas utilizados quando aplicável.

As referências deverão permitir identificar a origem das informações.

O sistema deverá preservar a rastreabilidade entre informações recuperadas e suas respectivas fontes.

---

# 5. Regras de negócio

**RN-001:** cada usuário poderá possuir múltiplos espaços de trabalho.

**RN-002:** cada documento permanente pertencerá a exatamente um espaço.

**RN-003:** cada conversa pertencerá a exatamente um espaço.

**RN-004:** documentos e conversas não serão compartilhados automaticamente entre espaços.

**RN-005:** a memória do projeto somente poderá recuperar informações de conversas do mesmo espaço.

**RN-006:** a configuração de memória será individual por conversa.

**RN-007:** arquivar uma conversa não deverá invalidar sua memória consolidada.

**RN-008:** excluir uma conversa deverá invalidar suas informações derivadas.

**RN-009:** excluir um documento deverá invalidar suas informações derivadas.

**RN-010:** anexos temporários não participarão automaticamente da biblioteca permanente.

**RN-011:** a promoção de um anexo deverá permitir sua inclusão permanente sem novo upload.

**RN-012:** a pesquisa externa dependerá de solicitação explícita do usuário.

**RN-013:** a plataforma será responsável pela seleção do modelo de linguagem.

**RN-014:** o usuário não poderá selecionar modelos ou alterar parâmetros técnicos de geração.

**RN-015:** alterações nas instruções de um espaço serão aplicadas às próximas interações.

**RN-016:** informações de fontes divergentes deverão ser apresentadas como divergentes, sem seleção arbitrária de uma versão.

---

# 6. Requisitos não funcionais

Os requisitos abaixo estabelecem direções iniciais. Seus valores quantitativos ainda precisarão ser definidos.

## RNF-001 — Isolamento e segurança

A aplicação deverá garantir isolamento entre usuários e espaços de trabalho.

Esse isolamento deverá ser aplicado a:

- Documentos.
- Conversas.
- Memórias.
- Embeddings.
- Recuperação contextual.
- Arquivos temporários.

## RNF-002 — Consistência na exclusão

A invalidação lógica deverá impedir o uso de informações excluídas em novas consultas.

Processamentos assíncronos deverão respeitar o estado de exclusão dos respectivos recursos.

## RNF-003 — Processamento assíncrono

Operações potencialmente demoradas deverão ser executadas em segundo plano quando apropriado.

Exemplos:

- Ingestão documental.
- Geração de resumos.
- Atualização da memória.
- Exclusão física de dados derivados.

## RNF-004 — Observabilidade

A aplicação deverá permitir acompanhar falhas e comportamentos dos principais componentes.

Deverão ser considerados:

- Falhas de ingestão.
- Falhas de recuperação.
- Erros de geração.
- Falhas em ferramentas externas.
- Latência das operações.
- Consumo de tokens.
- Custos de processamento.

## RNF-005 — Confiabilidade

A aplicação deverá preservar a rastreabilidade entre fontes e respostas.

Deverá ser possível avaliar a qualidade das respostas e identificar a origem de erros.

## RNF-006 — Escalabilidade

A arquitetura deverá permitir evolução independente dos componentes de ingestão, recuperação, geração e memória.

## RNF-007 — Disponibilidade

A aplicação deverá tratar indisponibilidade de provedores de IA, armazenamento e serviços externos sem comprometer a integridade dos dados.

## RNF-008 — Privacidade

Os dados dos usuários deverão ser tratados de maneira isolada e protegida.

As políticas de retenção, armazenamento e processamento por provedores externos deverão ser definidas antes da disponibilização pública.

---

# 7. Configurações técnicas

No MVP, as configurações técnicas serão gerenciadas pela aplicação.

O usuário não poderá configurar:

- Modelo de linguagem.
- Provedor de IA.
- Parâmetros de geração.
- Estratégias de recuperação.
- Limites de tokens.
- Configurações internas de ferramentas.

As configurações serão definidas inicialmente por deploy.

A arquitetura deverá permitir futura substituição da origem dessas configurações por um repositório ou serviço externo de configuração.

Recomenda-se encapsular o acesso às configurações em uma abstração própria.

---

# 8. Processamento e arquitetura conceitual

A plataforma deverá combinar operações síncronas e assíncronas.

## Operações síncronas

- Envio de mensagens.
- Recebimento de respostas.
- Recuperação contextual.
- Consulta documental.
- Execução de ferramentas necessárias à resposta.

## Operações assíncronas

- Ingestão documental.
- Geração de resumos.
- Atualização da memória consolidada.
- Exclusão física de dados derivados.

A implementação deverá considerar mecanismos de controle de concorrência, idempotência e consistência eventual.

---

# 9. Avaliação de qualidade

A qualidade do assistente será avaliada por quatro dimensões.

**Precisão:** correção das respostas produzidas.

**Aderência às fontes:** capacidade das referências de sustentar as informações apresentadas.

**Relevância:** qualidade dos documentos e trechos recuperados.

**Honestidade:** capacidade de reconhecer incertezas, ausência de informações e limitações.

A avaliação deverá considerar todo o pipeline, incluindo:

- Ingestão.
- Extração de conteúdo.
- Segmentação.
- Recuperação.
- Montagem do contexto.
- Execução de ferramentas.
- Geração da resposta.

---

# 10. Escopo do MVP

O MVP deverá contemplar a experiência completa de assistência contextualizada.

| Módulo           | Escopo                                      |
| ---------------- | ------------------------------------------- |
| Autenticação     | Cadastro e login individual                 |
| Espaços          | Criar, listar, renomear e excluir           |
| Instruções       | Personalização por espaço                   |
| Biblioteca       | Inclusão, visualização e exclusão           |
| Ingestão         | PDF, TXT e Markdown                         |
| Chat             | Conversas contextualizadas                  |
| Recuperação      | Busca documental e referências              |
| Conversas        | Criar, listar, renomear, arquivar e excluir |
| Memória          | Memória da conversa e do projeto            |
| Resumos          | Geração automática por consumo de tokens    |
| Anexos           | Anexos temporários e promoção               |
| Pesquisa externa | Pesquisa sob demanda                        |
| Confiabilidade   | Procedência, incerteza e contradições       |

A implementação será incremental, mas esses módulos compõem a visão pretendida para o MVP.

---

# 11. Fora do escopo inicial

Não fazem parte do escopo inicial:

- Compartilhamento de espaços.
- Colaboração entre usuários.
- Seleção de modelos pelo usuário.
- Roteamento dinâmico entre modelos.
- Agentes autônomos.
- Execução proativa de tarefas.
- Pesquisa automática na internet.
- Assistentes especializados por domínio.
- Aplicação de técnicas educacionais como geração automática de exercícios e flashcards.
- Gestão empresarial de conhecimento.

Essas funcionalidades poderão ser reavaliadas em versões futuras.

---

# 12. Questões em aberto

As decisões abaixo ainda precisam ser tomadas ou detalhadas.

## Produto e experiência

- Definição da estrutura visual da plataforma.
- Jornada de criação e utilização de espaços.
- Interface de gerenciamento da memória.
- Experiência de visualização das referências.
- Comportamento de edição e atualização dos resumos.
- Detalhamento da experiência de anexos temporários.

## Documentos

- Limites técnicos de upload.
- Tratamento de documentos duplicados.
- Atualização e versionamento de documentos.
- Estratégia para arquivos parcialmente processados.
- Política de retenção dos anexos temporários.

## Memória

- Estratégia de atualização incremental dos resumos.
- Tratamento de resumos desatualizados.
- Consolidação de informações contraditórias.
- Estratégia de recuperação das memórias.
- Comportamento diante de processamento concorrente.

## Inteligência Artificial

- Modelo e provedor inicial.
- Estratégia de chunking.
- Modelo de embeddings.
- Banco de dados vetorial.
- Busca híbrida.
- Reranking.
- Estratégia de montagem de contexto.
- Estratégia de citações.
- Ferramentas disponíveis inicialmente.

## Infraestrutura e operação

- Stack tecnológica.
- Banco de dados.
- Armazenamento de arquivos.
- Sistema de filas.
- Estratégia de deploy.
- Monitoramento.
- Gestão de custos.
- Requisitos quantitativos de latência e disponibilidade.
- Política de retenção e privacidade.

---

# 13. Critérios de sucesso

O produto deverá demonstrar que consegue:

1. Isolar corretamente informações entre espaços de trabalho.
2. Ingerir e recuperar documentos com qualidade.
3. Responder perguntas utilizando múltiplas fontes.
4. Apresentar referências verificáveis.
5. Distinguir conhecimento documental de conhecimento geral.
6. Recuperar informações relevantes de conversas anteriores.
7. Gerar e manter memórias consolidadas.
8. Invalidar corretamente informações excluídas.
9. Reconhecer quando não possui informações suficientes.
10. Manter uma experiência conversacional consistente.

As métricas quantitativas e metas de desempenho serão definidas durante a etapa de validação técnica e definição dos indicadores do produto.

---

# 14. Diretriz de evolução

O produto deverá evoluir incrementalmente.

A arquitetura deverá permitir experimentar diferentes técnicas de Inteligência Artificial sem exigir mudanças fundamentais no modelo conceitual do produto.

A prioridade será construir uma aplicação funcional e confiável, utilizando problemas reais do produto como motivação para estudar e aplicar conceitos de Engenharia de IA.

O PRD será atualizado conforme novas decisões forem tomadas durante o desenvolvimento.

---

**Fim do documento — PRD v0.1**
