# PRD — Plataforma de Gestão Inteligente de Conhecimento

**Versão:** 0.2  
**Status:** Draft  
**Fase:** Product Definition  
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

Cada documento permanente pertencerá a exatamente um espaço de trabalho e possuirá ciclo de vida independente dos demais documentos.

---

# 4. Requisitos funcionais

## RF-001 — Gerenciamento de usuários

A plataforma deverá permitir cadastro e autenticação individual.

O método inicial de autenticação será e-mail e senha, com confirmação obrigatória do endereço de e-mail.

Qualquer pessoa poderá realizar o cadastro, sem necessidade de convite ou aprovação manual.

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

Cada espaço terá exatamente um proprietário no MVP.

## RF-003 — Instruções personalizadas

Cada espaço deverá permitir a definição de instruções personalizadas para o assistente.

As instruções poderão contemplar:

- Objetivo do espaço.
- Contexto ou domínio de atuação.
- Preferências de comunicação.
- Formato das respostas.
- Orientações adicionais.

Todos os campos serão opcionais e poderão ser editados independentemente.

O usuário deverá salvar explicitamente as alterações.

As alterações serão aplicadas às próximas interações e não modificarão respostas anteriores.

As instruções de um espaço não deverão interferir em outros espaços.

## RF-004 — Biblioteca de documentos

Cada espaço deverá possuir uma biblioteca de documentos permanentes.

O usuário deverá conseguir:

- Adicionar documentos.
- Visualizar documentos cadastrados.
- Consultar o status de processamento.
- Identificar falhas de ingestão.
- Consultar detalhes de um documento.
- Visualizar o arquivo original.
- Baixar o arquivo original.
- Excluir documentos elegíveis.

Os formatos iniciais suportados serão:

- PDF.
- TXT.
- Markdown.

A arquitetura deverá permitir a inclusão de novos formatos futuramente.

O envio de documentos será realizado exclusivamente pela biblioteca no escopo desta jornada. O comportamento de anexos enviados diretamente no chat será especificado na jornada de interação com o assistente.

## RF-005 — Upload e validação de documentos

A interface deverá permitir selecionar e enviar até 20 arquivos em uma mesma operação de interação.

Cada arquivo deverá ser tratado como uma operação independente de upload e processamento.

O limite máximo será de 10 MB por documento.

Não haverá limite adicional definido para a soma dos tamanhos dos arquivos selecionados em uma operação.

A aplicação deverá validar individualmente cada arquivo antes de iniciar seu processamento, considerando:

- Formato suportado.
- Tamanho máximo permitido.
- Duplicidade em relação aos documentos já cadastrados no mesmo espaço de trabalho.

Arquivos inválidos deverão ser rejeitados individualmente, com apresentação do motivo da rejeição.

A rejeição de um arquivo não deverá impedir o envio e processamento dos demais arquivos válidos.

## RF-006 — Detecção e tratamento de documentos duplicados

A aplicação deverá detectar documentos duplicados por meio do cálculo de SHA-256 sobre os bytes do arquivo original.

A verificação deverá considerar os documentos já cadastrados no mesmo espaço de trabalho.

O nome do arquivo não deverá ser utilizado como critério de identificação de duplicidade.

Quando um arquivo duplicado for identificado:

- O sistema deverá informar o usuário.
- O documento não deverá ser cadastrado novamente.
- O documento existente não deverá ser substituído ou alterado.
- A duplicidade não deverá interromper o processamento dos demais arquivos selecionados.

No MVP, não será realizada comparação por conteúdo textual normalizado ou similaridade semântica.

## RF-007 — Processamento de documentos

A inclusão de documentos válidos deverá iniciar um fluxo individual de processamento.

O sistema deverá permitir acompanhar estados como:

- Aguardando processamento.
- Em processamento.
- Processado.
- Falha.
- Cancelado.

Cada documento deverá possuir seu próprio ciclo de vida, status e resultado de processamento.

O envio de vários arquivos em uma mesma operação de interface não deverá criar uma entidade de lote no domínio.

Os documentos processados deverão estar disponíveis para recuperação contextual.

A estratégia de extração, segmentação, indexação e armazenamento será definida durante o projeto técnico.

## RF-008 — Cancelamento de processamento

O usuário poderá cancelar manualmente o processamento de um documento específico.

O cancelamento deverá afetar somente o documento selecionado, sem interromper o processamento dos demais.

Documentos já concluídos permanecerão disponíveis.

Documentos cancelados não poderão ser utilizados na recuperação de conhecimento.

Não haverá funcionalidade de retomada de uma tentativa cancelada.

Para processar novamente um documento cancelado, o usuário deverá enviar o arquivo outra vez.

Dados intermediários produzidos durante uma tentativa cancelada deverão ser invalidados ou descartados, impedindo que informações parcialmente processadas sejam disponibilizadas para consultas.

## RF-009 — Tratamento de falhas de processamento

Falhas internas durante o processamento deverão ser identificadas e apresentadas ao usuário.

O documento deverá permanecer com status de falha.

Não haverá funcionalidade de reprocessamento de uma tentativa existente no MVP.

Para tentar novamente, o usuário deverá enviar o arquivo outra vez.

A nova tentativa deverá ser independente da anterior.

Dados intermediários de tentativas malsucedidas deverão ser invalidados ou descartados.

Falhas individuais não deverão afetar outros documentos em processamento.

## RF-010 — Exclusão de documentos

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

A exclusão deverá estar disponível somente para documentos que não estejam aguardando processamento nem em processamento.

Documentos processados, com falha ou cancelados poderão ser excluídos.

A aplicação deverá exigir confirmação explícita antes de executar a exclusão.

A confirmação deverá informar que a exclusão é irreversível e, quando aplicável, que o conteúdo deixará de estar disponível para consultas e recuperação pelo assistente.

## RF-011 — Listagem de documentos

A biblioteca deverá apresentar uma listagem dos documentos cadastrados no espaço de trabalho.

Cada item deverá apresentar, no mínimo:

- Nome original do arquivo.
- Formato.
- Tamanho.
- Data de envio.
- Status atual do processamento.
- Motivo da falha, quando aplicável.

As informações deverão ser atualizadas conforme o processamento evolui.

## RF-012 — Detalhes e acesso ao documento original

O usuário poderá abrir um documento da biblioteca para consultar seus metadados e informações relevantes sobre o processamento.

A visualização dos detalhes deverá contemplar:

- Nome, formato e tamanho.
- Data de envio.
- Status atual.
- Mensagens de erro, quando houver falha.
- Informações relevantes sobre o processamento.

Artefatos internos, como chunks, embeddings e índices vetoriais, não serão expostos na interface.

O usuário também poderá visualizar e baixar o arquivo original diretamente pela biblioteca, sem precisar realizar novo upload.

O acesso ao arquivo original deverá respeitar o isolamento do espaço de trabalho.

## RF-013 — Gerenciamento de conversas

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

## RF-014 — Assistente conversacional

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

## RF-015 — Recuperação contextual

O assistente deverá utilizar informações disponíveis no espaço de trabalho para contextualizar suas respostas.

A recuperação deverá considerar:

- Documentos permanentes.
- Histórico da conversa atual.
- Memória consolidada de outras conversas, quando habilitada.
- Conhecimento geral do modelo.

A implementação poderá utilizar estratégias como busca semântica, busca lexical, busca híbrida e outras técnicas de recuperação.

A estratégia definitiva será estabelecida durante a implementação.

## RF-016 — Memória da conversa e memória do projeto

Cada conversa deverá possuir uma configuração de memória.

Duas modalidades estarão disponíveis:

**Memória da conversa**

O assistente poderá considerar somente o histórico da conversa atual.

**Memória do projeto**

O assistente poderá considerar o histórico atual e recuperar informações relevantes de outras conversas do mesmo espaço.

A configuração será individual por conversa.

O padrão inicial será memória da conversa.

Nenhuma modalidade poderá acessar informações de outros espaços de trabalho.

## RF-017 — Geração automática de memória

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

## RF-018 — Gerenciamento da memória

O usuário deverá conseguir visualizar e gerenciar a memória consolidada do espaço.

A interface deverá permitir identificar a conversa de origem de cada informação.

As operações disponíveis deverão contemplar, no mínimo:

- Visualização dos resumos.
- Identificação das fontes de origem.
- Atualização da memória.
- Exclusão de informações consolidadas.

O comportamento detalhado dessas operações será refinado durante a definição da experiência do usuário.

## RF-019 — Anexos temporários

O usuário deverá conseguir anexar documentos diretamente a uma conversa.

Esses documentos:

- Serão associados à conversa específica.
- Não serão adicionados automaticamente à biblioteca permanente.
- Não estarão disponíveis para outras conversas.
- Poderão ser utilizados como contexto para responder às perguntas daquela conversa.

O ciclo de vida dos anexos temporários será independente da biblioteca permanente.

## RF-020 — Promoção de anexos

O usuário poderá promover um anexo temporário para a biblioteca permanente do espaço.

A aplicação deverá aproveitar o arquivo já armazenado, evitando novo upload desnecessário.

A promoção deverá iniciar o processamento necessário para inclusão na biblioteca.

O documento somente deverá ser disponibilizado como permanente após o processamento bem-sucedido.

## RF-021 — Pesquisa externa

O assistente poderá realizar pesquisas na internet quando solicitado explicitamente pelo usuário.

A pesquisa externa deverá ser identificada como fonte independente.

O assistente não deverá realizar pesquisas automaticamente apenas porque não encontrou informações suficientes nos documentos.

Os resultados deverão preservar referências às fontes externas utilizadas.

## RF-022 — Conhecimento geral do modelo

O assistente poderá utilizar seu conhecimento geral para complementar respostas.

Quando não encontrar suporte documental para determinada informação, deverá deixar isso explícito.

Não poderá inventar referências documentais.

Deverá distinguir informações recuperadas das fontes, conhecimento geral e inferências.

## RF-023 — Tratamento de incertezas

O assistente deverá:

- Admitir quando não souber responder.
- Informar quando não encontrar contexto suficiente.
- Reconhecer possíveis erros nas respostas.
- Identificar contradições entre fontes.
- Evitar apresentar informações não verificadas como fatos documentados.

## RF-024 — Referências e procedência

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

**RN-017:** cada operação de seleção e envio pela biblioteca poderá conter até 20 arquivos.

**RN-018:** cada documento poderá possuir no máximo 10 MB.

**RN-019:** não haverá limite adicional definido para o tamanho total dos arquivos selecionados em uma operação.

**RN-020:** os formatos aceitos inicialmente serão PDF, TXT e Markdown.

**RN-021:** a validação de formato, tamanho e duplicidade deverá ocorrer individualmente por arquivo.

**RN-022:** a rejeição de um documento não deverá impedir o processamento dos demais arquivos válidos selecionados.

**RN-023:** cada documento deverá possuir ciclo de vida e processamento independentes, sem necessidade de entidade de lote no domínio.

**RN-024:** a detecção de duplicidade deverá utilizar SHA-256 calculado sobre os bytes do arquivo original.

**RN-025:** a detecção de duplicidade deverá considerar os documentos cadastrados no mesmo espaço de trabalho.

**RN-026:** documentos duplicados não deverão ser cadastrados novamente nem substituir documentos existentes.

**RN-027:** o cancelamento de processamento deverá ser individual e iniciado manualmente pelo usuário.

**RN-028:** uma tentativa cancelada não poderá ser retomada. O usuário deverá enviar novamente o arquivo para iniciar outra tentativa.

**RN-029:** falhas de processamento não poderão ser reprocessadas diretamente no MVP. Uma nova tentativa dependerá de novo upload.

**RN-030:** dados intermediários de tentativas canceladas ou malsucedidas não poderão permanecer disponíveis para recuperação contextual.

**RN-031:** documentos aguardando processamento ou em processamento não poderão ser excluídos.

**RN-032:** documentos processados, com falha ou cancelados poderão ser excluídos.

**RN-033:** toda exclusão de documento exigirá confirmação explícita do usuário.

**RN-034:** o envio de vários arquivos em uma mesma operação de interface não estabelecerá associação de domínio entre os documentos.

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

O processamento documental deverá preservar a independência entre documentos, inclusive diante de cancelamentos e falhas.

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

O processamento documental deverá permitir acompanhar individualmente o estado de cada documento.

Uma operação de interface que envolva vários arquivos não deverá exigir processamento conjunto ou transação única para todos eles.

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

A qualidade da ingestão documental também deverá ser observada em relação à validação, detecção de duplicidade, tratamento de falhas e consistência dos dados derivados.

---

# 10. Escopo do MVP

O MVP deverá contemplar a experiência completa de assistência contextualizada.

| Módulo           | Escopo                                                                |
| ---------------- | --------------------------------------------------------------------- |
| Autenticação     | Cadastro e login individual, com confirmação de e-mail                |
| Espaços          | Criar, listar, renomear e excluir                                     |
| Instruções       | Personalização por espaço                                             |
| Biblioteca       | Inclusão, listagem, detalhes, visualização, download e exclusão       |
| Ingestão         | PDF, TXT e Markdown                                                   |
| Upload           | Até 20 arquivos por operação de interface e 10 MB por documento       |
| Validação        | Formato, tamanho e duplicidade por SHA-256                            |
| Processamento    | Ciclo de vida independente por documento                              |
| Cancelamento     | Cancelamento manual e individual                                      |
| Falhas           | Identificação e comunicação de falhas; nova tentativa por novo upload |
| Chat             | Conversas contextualizadas                                            |
| Recuperação      | Busca documental e referências                                        |
| Conversas        | Criar, listar, renomear, arquivar e excluir                           |
| Memória          | Memória da conversa e do projeto                                      |
| Resumos          | Geração automática por consumo de tokens                              |
| Anexos           | Anexos temporários e promoção                                         |
| Pesquisa externa | Pesquisa sob demanda                                                  |
| Confiabilidade   | Procedência, incerteza e contradições                                 |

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
- Detecção de duplicidade por similaridade semântica ou comparação avançada de conteúdo.
- Retomada de processamento cancelado.
- Reprocessamento direto de documentos com falha.

Essas funcionalidades poderão ser reavaliadas em versões futuras.

---

# 12. Questões em aberto

As decisões abaixo ainda precisam ser tomadas ou detalhadas.

## Produto e experiência

- Definição da estrutura visual da plataforma.
- Interface de gerenciamento da memória.
- Experiência de visualização das referências.
- Comportamento de edição e atualização dos resumos.
- Detalhamento da experiência de anexos temporários.

## Documentos

- Atualização e versionamento de documentos.
- Política de retenção dos anexos temporários.
- Definição técnica precisa do limite de 10 MB.
- Limites técnicos adicionais de upload, armazenamento e processamento.
- Tratamento técnico de arquivos parcialmente processados.
- Mensagens e níveis de detalhe apresentados para falhas de ingestão.
- Comportamento técnico da interrupção de operações de processamento em andamento.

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
11. Processar documentos independentemente, sem que falhas ou cancelamentos individuais comprometam outros documentos.
12. Detectar arquivos duplicados no mesmo espaço de trabalho.
13. Preservar a consistência dos dados derivados após cancelamentos, falhas e exclusões.

As métricas quantitativas e metas de desempenho serão definidas durante a etapa de validação técnica e definição dos indicadores do produto.

---

# 14. Diretriz de evolução

O produto deverá evoluir incrementalmente.

A arquitetura deverá permitir experimentar diferentes técnicas de Inteligência Artificial sem exigir mudanças fundamentais no modelo conceitual do produto.

A prioridade será construir uma aplicação funcional e confiável, utilizando problemas reais do produto como motivação para estudar e aplicar conceitos de Engenharia de IA.

O PRD será atualizado conforme novas decisões forem tomadas durante o desenvolvimento.

---

**Histórico de versões**

| Versão | Alterações                                                                                                                                                                                                |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0.1    | Estrutura inicial do PRD, visão, princípios, requisitos gerais e escopo preliminar.                                                                                                                       |
| 0.2    | Incorporação das decisões da jornada de documentos: upload, validação, limites, duplicidade, processamento independente, cancelamento, falhas, exclusão, listagem, detalhes e acesso ao arquivo original. |

**Fim do documento — PRD v0.2**
