# AWS Certified Solutions Architect – Professional (SAP-C02)

Material comentado em português — primeira parte (questões 1–5 de 75). Respostas propostas por análise técnica, não gabarito oficial. A ordem das alternativas segue o README extraído do HTML. Valores de exemplos são ilustrativos.

## Questão 1

**Categoria:** Excelência Operacional e Automação

Uma startup de streaming de mídia implantou centenas de microsserviços conteinerizados usando Amazon ECS com AWS Fargate. Para ampliar a observabilidade de sua arquitetura distribuída, utiliza AWS Distro for OpenTelemetry para coletar rastreamentos e métricas das aplicações. À medida que novas funcionalidades são lançadas, aumenta continuamente a quantidade de tarefas ECS em execução. A empresa também planeja usar ECS Anywhere para executar e gerenciar aplicações conteinerizadas em seu datacenter local, otimizando suas cargas de trabalho na nuvem.

A equipe de engenharia deseja prevenir interrupções decorrentes do atingimento dos limites de recursos. Precisa receber alertas quando a quantidade de vCPUs do Fargate em execução simultânea ultrapassar 75% da cota máxima do serviço. A equipe está preocupada com limites de throttling e cotas e precisa calcular diretamente a utilização atual de vCPUs como percentual do limite aplicável. Um arquiteto de soluções deve projetar uma solução que envie uma notificação quando o limiar for atingido.

**Qual solução atende aos requisitos com a MAIOR eficiência operacional?**

- **A.** Utilize Amazon CloudWatch para monitorar a estatística `SampleCount` de cada serviço no cluster ECS. Crie um alarme baseado na expressão `sample count/SERVICE_QUOTA(service)*100` quando ultrapassar 75. Use Amazon SNS para notificar a equipe.
- **B.** Utilize Amazon CloudWatch para monitorar as cotas de serviço por meio das métricas publicadas no namespace `AWS/Usage`. Configure um alarme quando `metricId/SERVICE_QUOTA(metricId)*100` for superior a 75. Configure Amazon SNS para enviar notificações à equipe.
- **C.** Utilize AWS Service Quotas para solicitar aumento do limite de tarefas Fargate para 200% do limite atual. Configure AWS Health Dashboard para monitorar problemas de cotas e Amazon EventBridge para acionar uma função AWS Lambda que envie notificações via Amazon SNS quando a utilização atingir 75% do novo limite.
- **D.** Utilize CloudWatch Container Insights para monitorar clusters e tarefas ECS. Crie um dashboard personalizado que mostre a quantidade atual de tarefas Fargate e o limite da conta. Configure um alarme baseado em uma métrica personalizada que calcule o percentual de tarefas utilizadas.

<details>
<summary>📖 Resposta e explicação</summary>

### ✅ Resposta correta: B

#### 1. Entendendo o problema

A cota é o limite de vCPUs que podem ser alocadas simultaneamente na região para a categoria de capacidade Fargate aplicável. Não é uma cota financeira nem o percentual de processamento da CPU. Uma tarefa com 2 vCPUs alocadas ocupa 2 vCPUs da cota mesmo quando está ociosa.

| Informação | Valor |
|---|---:|
| Cota máxima | 1.000 vCPUs |
| Tarefas em execução | 400 |
| vCPUs por tarefa | 2 |
| vCPUs alocadas | 800 |
| Utilização da cota | 80% |

#### 2. Conceitos necessários

| Conceito | Definição |
|---|---|
| ECS | Orquestração de contêineres. |
| Fargate | Capacidade computacional sem administração de servidores. |
| Service Quotas | Consulta e solicitação de aumento de limites de recursos. |
| AWS/Usage | Namespace de métricas de utilização de recursos. |
| Metric Math | Operações matemáticas sobre métricas do CloudWatch. |
| SNS | Distribuição de notificações a assinantes. |

#### 3. Por que B está correta?

`SERVICE_QUOTA(metricId)` retorna a cota associada à métrica compatível. A métrica representa os recursos alocados. Dividir a utilização pela cota permite obter o percentual sem manter manualmente o limite.

$$\frac{800}{1000}\times100=80\%$$

```mermaid
flowchart TD
 A[Fargate: 800 vCPUs] --> B[CloudWatch AWS/Usage]
 B --> C[Metric Math: 80%]
 C --> D[CloudWatch Alarm: acima de 75%]
 D --> E[Amazon SNS]
```

#### 4. Por que as demais estão incorretas?

- **A:** `SampleCount` conta amostras, não vCPUs. Cinco medições de 800 vCPUs resultam em cinco amostras, não em cinco vCPUs. Dividir 5 por 1.000 não mede a utilização da cota.
- **C:** Aumentar o limite não implementa o monitoramento. AWS Health informa eventos de saúde, mas não fornece o cálculo contínuo solicitado. EventBridge e Lambda acrescentam complexidade sem resolver essa lacuna.
- **D:** Contar tarefas não equivale a contar vCPUs: 100 tarefas de 1 vCPU consomem 100 vCPUs; 100 tarefas de 4 vCPUs consomem 400. A métrica proposta mede a unidade errada e exige manutenção adicional.

#### 5. O que memorizar para a prova

**AWS/Usage + SERVICE_QUOTA() + CloudWatch Alarm + SNS.** Diferencie recursos alocados, utilização de processamento e quantidade de amostras.

</details>

---

## Questão 2

**Categoria:** Projeto e implementação de arquiteturas para a nuvem

Uma startup inovadora de terceirização de processos de negócios (BPO) planeja lançar um sistema de central de atendimento escalável e econômico na AWS. Atualmente utiliza Amazon AppFlow para sincronizar registros de clientes de seu CRM com Amazon S3 para relatórios e análises. O sistema deve receber chamadas de milhares de clientes e fornecer fluxos de atendimento automatizados.

Os clientes devem conseguir realizar tarefas básicas, como alterar senhas ou consultar saldos, sem falar com um atendente. O sistema deve oferecer recursos avançados de aprendizado profundo, incluindo reconhecimento automático de fala (ASR) e compreensão de linguagem natural (NLU), para proporcionar interações conversacionais naturais. Também deve consultar outras aplicações de negócio e retornar informações relevantes aos clientes. A startup já utiliza uma máquina de estados AWS Step Functions para orquestrar processos de backend em várias aplicações de negócio.

**Qual é a solução MAIS adequada?**

- **A.** Configure uma central de atendimento na nuvem com Amazon Connect. Crie um chatbot conversacional com Amazon Lex, utilizando ASR e NLU para reconhecer a intenção do cliente, e integre-o ao Connect. Conecte a solução às aplicações de negócio e sistemas internos usando funções AWS Lambda.
- **B.** Configure uma central com Amazon Connect. Configure Amazon Bedrock Knowledge Bases para recuperar informações de suporte e gerar respostas a perguntas comuns. Utilize menus de URA baseados no teclado para identificar solicitações e invoque funções Lambda para recuperar informações das aplicações de negócio.
- **C.** Configure uma central com AWS Elemental MediaConnect. Crie um chatbot conversacional com Amazon Polly, utilizando ASR e NLU para reconhecer a intenção do cliente, e integre-o ao MediaConnect. Conecte a solução aos sistemas internos com funções Lambda.
- **D.** Configure uma central com Amazon Connect. Crie um chatbot conversacional com Amazon Comprehend, utilizando ASR e NLU para reconhecer a intenção do cliente, e integre-o ao Connect. Conecte a solução aos sistemas internos com funções Lambda.

<details>
<summary>📖 Resposta e explicação</summary>

### ✅ Resposta correta: A

#### 1. Entendendo o problema

A empresa precisa automatizar chamadas telefônicas usando linguagem natural e executar operações reais nos sistemas internos, não apenas responder perguntas frequentes.

#### 2. Conceitos necessários

| Serviço ou conceito | Função |
|---|---|
| Amazon Connect | Central de atendimento e fluxos de chamadas. |
| ASR | Converte fala em texto. |
| NLU | Identifica a intenção e informações relevantes na linguagem natural. |
| Amazon Lex | Cria interfaces conversacionais com reconhecimento de fala e intenção. |
| Lambda | Executa código para consultar sistemas ou iniciar operações. |
| Polly | Converte texto em fala. |
| Comprehend | Analisa texto, entidades e sentimentos. |
| MediaConnect | Transporte de fluxos de vídeo profissionais. |

#### 3. Por que A está correta?

Quando o cliente diz “quero consultar meu saldo”, Lex reconhece a fala e identifica a intenção de consulta de saldo. Connect conduz o fluxo de atendimento e Lambda consulta o backend após as verificações de identidade necessárias. A função pode integrar os processos existentes do Step Functions.

```mermaid
flowchart LR
 A[Cliente] --> B[Amazon Connect]
 B <--> C[Amazon Lex]
 C <--> D[AWS Lambda]
 D <--> E[Sistemas internos]
```

#### 4. Por que as demais estão incorretas?

- **B:** Knowledge Bases recupera conhecimento para respostas generativas, mas o menu por teclado proposto não implementa a interação natural por fala exigida. Recuperar documentos também não substitui uma operação transacional de consulta de saldo.
- **C:** MediaConnect transporta vídeo, não é uma central telefônica. Polly sintetiza fala, mas não realiza reconhecimento de fala nem identificação de intenção.
- **D:** Comprehend analisa texto, mas não oferece por si só o fluxo conversacional com reconhecimento de fala exigido. Lex é o serviço especializado nesse caso.

#### 5. O que memorizar para a prova

**Connect = atendimento; Lex = conversação; Polly = texto para fala; Lambda = integração com sistemas.**

</details>

---

## Questão 3

**Categoria:** Projeto e implementação de arquiteturas para a nuvem

Uma empresa internacional de câmbio possui uma aplicação serverless de negociação de moedas construída com AWS SAM e hospedada no AWS Serverless Application Repository. Milhões de usuários no mundo utilizam seu portal 24 horas por dia para negociar moedas. Recentemente, a empresa recebeu muitas reclamações de que o login demora alguns minutos, incluindo erros HTTP 504 ocasionais. Como arquiteto de soluções, você deve otimizar o sistema e reduzir significativamente o tempo de login para melhorar a satisfação dos clientes.

**Quais medidas melhoram o desempenho com custo mínimo? (Selecione DUAS.)**

- **A.** Implante a aplicação em várias regiões AWS. Configure um registro Route 53 com política de roteamento por latência para direcionar o tráfego à região que oferece a melhor latência ao usuário.
- **B.** Configure VPCs geograficamente distribuídas em várias regiões AWS e crie uma VPC de trânsito para conectar todos os recursos. Implante a função Lambda em cada região com AWS SAM para atender às solicitações mais rapidamente.
- **C.** Aumente a taxa de acertos do cache da distribuição CloudFront configurando a origem para adicionar a diretiva `Cache-Control max-age` aos objetos, com o maior valor praticável.
- **D.** Utilize Lambda@Edge para personalizar o conteúdo entregue pelo CloudFront e executar o processo de autenticação em localidades AWS mais próximas dos usuários.
- **E.** Configure failover de origem criando um grupo com duas origens. Defina uma como primária e outra como secundária, para a qual o CloudFront alterna automaticamente quando a primária retorna determinados códigos HTTP de falha.

<details>
<summary>📖 Resposta e explicação</summary>

### Resposta proposta: C e D (com ressalva)

#### 1. Entendendo o problema

A questão busca reduzir a latência percebida por usuários distribuídos globalmente, sem duplicar toda a infraestrutura. HTTP 504 significa que um intermediário não recebeu uma resposta do servidor upstream dentro do prazo esperado.

#### 2. Conceitos necessários

| Conceito | Definição |
|---|---|
| CloudFront | CDN que entrega conteúdo por pontos de presença próximos dos clientes. |
| Cache hit | Solicitação atendida pelo cache, sem consultar a origem. |
| max-age | Tempo durante o qual uma resposta pode ser considerada fresca pelo cache. |
| Lambda@Edge | Executa funções associadas a eventos do CloudFront em infraestrutura distribuída. |
| Route 53 latency routing | Direciona consultas DNS conforme a latência estimada para regiões configuradas. |

#### 3. Por que C e D são as respostas propostas?

C reduz consultas à origem para objetos cacheáveis, como JavaScript e imagens do portal. D permite executar lógica de autenticação apropriada, como validação de tokens, mais perto do usuário. Isso pode reduzir a latência sem replicar toda a aplicação.

Exemplo: se 90 de 100 solicitações de arquivos estáticos forem atendidas pelo cache, apenas 10 precisarão chegar à origem.

**Ressalva:** não se deve armazenar indiscriminadamente respostas de login ou dados privados em cache compartilhado. Lambda@Edge não elimina a latência de consultas a um provedor de identidade remoto. O enunciado não comprova a causa dos 504; a resposta é uma interpretação provável da intenção da prova, não um diagnóstico garantido.

#### 4. Por que as demais estão incorretas?

- **A:** Pode reduzir latência, mas replicar a aplicação em múltiplas regiões tende a exigir mais infraestrutura e sincronização de estado. É menos alinhada ao requisito de custo mínimo.
- **B:** Uma VPC de trânsito conecta redes, mas não acelera automaticamente autenticação. Acrescenta complexidade de rede e implantação regional.
- **E:** Failover melhora disponibilidade quando a origem falha, mas não reduz diretamente a latência normal do login. Além disso, o failover de origem do CloudFront não se aplica a requisições POST de login.

#### 5. O que memorizar para a prova

Cache reduz acesso à origem; computação na borda reduz distância para lógica adequada; failover trata falhas. Não confunda desempenho com disponibilidade.

</details>

---

## Questão 4

**Categoria:** Projeto e implementação de arquiteturas para a nuvem

Uma multinacional farmacêutica hospeda sua aplicação proprietária de gestão de pesquisas em instâncias Amazon EC2 em sub-redes privadas de uma VPC. Funcionários autorizados acessam a aplicação de estações de trabalho corporativas por meio de uma aplicação cliente dedicada. A rede local está conectada à AWS por uma conexão AWS Direct Connect (DX) existente, oferecendo desempenho consistente e acesso de baixa latência aos recursos na nuvem.

Após uma auditoria de segurança, a equipe de conformidade exige que todo o tráfego entre a rede corporativa e a VPC seja criptografado em trânsito. A empresa deseja manter a conexão Direct Connect e implementar criptografia IPsec sem encaminhar o tráfego VPN pela internet pública.

**Qual solução atende aos requisitos com a MENOR sobrecarga operacional?**

- **A.** Crie uma interface virtual pública na conexão Direct Connect existente. Estabeleça uma AWS Site-to-Site VPN para a VPC pela internet pública e configure a rede corporativa para encaminhar o tráfego pelos túneis VPN.
- **B.** Crie uma interface virtual pública na conexão Direct Connect existente e anuncie os prefixos IP públicos necessários usando BGP. Estabeleça uma AWS Site-to-Site VPN para a VPC sobre Direct Connect e configure a rede corporativa para encaminhar o tráfego pelos túneis criptografados.
- **C.** Crie uma interface virtual privada na conexão Direct Connect existente e anuncie os prefixos de rede necessários usando BGP. Estabeleça uma AWS Site-to-Site VPN para a VPC pela internet pública e encaminhe o tráfego pelos túneis VPN.
- **D.** Crie uma interface virtual privada na conexão Direct Connect existente e configure roteamento BGP para a VPC. Estabeleça uma AWS Site-to-Site VPN diretamente sobre a interface virtual privada e encaminhe o tráfego pelos túneis criptografados.

<details>
<summary>📖 Resposta e explicação</summary>

### ✅ Resposta correta: B

#### 1. Entendendo o problema

Uma conexão dedicada não é necessariamente criptografada. A empresa quer adicionar criptografia IPsec ao caminho existente sem passar pela internet pública.

#### 2. Conceitos necessários

| Conceito | Definição |
|---|---|
| Direct Connect | Conexão dedicada entre rede externa e AWS. |
| Public VIF | Interface virtual para alcançar endpoints públicos da AWS pela conexão dedicada. |
| Private VIF | Interface virtual para conectividade privada com VPCs. |
| BGP | Protocolo de troca de rotas entre redes. |
| Site-to-Site VPN | Túneis IPsec entre redes. |

#### 3. Por que B está correta?

A interface pública permite alcançar os endpoints públicos da VPN AWS pelo Direct Connect. Ter endereço IP público não implica que o pacote percorra a internet pública: o caminho físico pode continuar sendo a conexão dedicada. Os túneis IPsec protegem o conteúdo em trânsito.

```mermaid
flowchart LR
 A[Rede corporativa] --> B[Direct Connect - Public VIF]
 B --> C[Endpoint VPN AWS]
 C --> D[VPC privada]
 A -. Tunel IPsec .-> C
```

#### 4. Por que as demais estão incorretas?

- **A:** A VPN é estabelecida explicitamente pela internet pública, contrariando o requisito.
- **C:** Também utiliza a internet pública para a VPN, independentemente da existência da interface privada.
- **D:** Uma Private VIF comum não oferece diretamente o caminho para os endpoints públicos da VPN. Existe VPN com IP privado sobre Direct Connect, mas essa arquitetura exige Transit Gateway e Transit VIF, não a Private VIF descrita.

#### 5. O que memorizar para a prova

Direct Connect não implica criptografia IPsec. Public VIF pode alcançar endpoints públicos AWS sem passar pela internet pública. VPN privada sobre Direct Connect é uma arquitetura distinta.

</details>

---

## Questão 5

**Categoria:** Projeto e implementação de arquiteturas para a nuvem

Uma empresa hospeda seu sistema de imigração online em uma única instância Amazon EC2 de grande porte, com volumes Amazon EBS anexados para armazenar os dados dos candidatos. A plataforma também utiliza Amazon Bedrock para fornecer um chatbot de IA generativa que auxilia candidatos em dúvidas e envio de documentos.

O sistema de registro recebe informações dos usuários, incluindo documentos e fotos, e realiza verificação e processamento automatizados para determinar se o candidato é elegível à imigração. O sistema fica indisponível em momentos de aumento repentino de usuários. A arquitetura precisa ser melhorada, pois o processamento demora muito e os volumes EBS anexados não são suficientes para armazenar a quantidade crescente de dados enviados.

**Qual opção é recomendada para obter alta disponibilidade e armazenamento mais escalável?**

- **A.** Atualize a arquitetura para utilizar um bucket Amazon S3 com replicação entre regiões (CRR) como armazenamento. Configure uma fila Amazon SQS para distribuir tarefas a um grupo de instâncias EC2 com Auto Scaling, ajustando a quantidade de instâncias conforme o tamanho da fila. Utilize AWS CloudFormation para replicar a arquitetura em outra região.
- **B.** Utilize EBS com IOPS provisionadas para armazenar arquivos, Amazon SNS para distribuir tarefas a instâncias EC2 em paralelo e Auto Scaling para ajustar o grupo conforme o número de notificações SNS. Utilize CloudFormation para replicar a arquitetura em outra região.
- **C.** Utilize Amazon SNS para distribuir tarefas a um grupo de instâncias EC2. Utilize Auto Scaling para aumentar ou diminuir dinamicamente o grupo conforme o tamanho da fila Amazon SQS.
- **D.** Atualize o armazenamento principal para EBS com IOPS provisionadas e altere a arquitetura para utilizar uma fila Amazon SQS para distribuir tarefas a instâncias EC2. Utilize Auto Scaling para ajustar o grupo conforme o tamanho da fila SQS.

<details>
<summary>📖 Resposta e explicação</summary>

### ✅ Resposta correta: A

#### 1. Entendendo o problema

Existem dois gargalos: processamento concentrado em uma máquina e armazenamento em volumes de capacidade finita. A solução deve desacoplar a recepção dos documentos do processamento e permitir que ambos cresçam independentemente.

#### 2. Conceitos necessários

| Serviço | Definição |
|---|---|
| EBS | Armazenamento em blocos com capacidade provisionada, associado a uma zona de disponibilidade. |
| S3 | Armazenamento de objetos escalável, adequado para documentos e fotos. |
| CRR | Replicação assíncrona de objetos entre regiões. |
| SQS | Fila durável que permite desacoplar produtores e consumidores. |
| Auto Scaling | Ajusta a capacidade de instâncias conforme métricas e políticas. |
| CloudFormation | Provisiona infraestrutura declarativamente. |

#### 3. Por que A está correta?

Documentos ficam no S3 e a fila guarda mensagens que identificam os trabalhos pendentes. Várias instâncias podem consumir mensagens em paralelo. Se chegam 1.000 trabalhos e cada instância processa 100 por minuto, dez instâncias podem processá-los em aproximadamente um minuto, desconsiderando sobrecargas.

```mermaid
flowchart LR
 A[Envio de documentos] --> B[Amazon S3]
 A --> C[Amazon SQS]
 C --> D[EC2 Auto Scaling]
 D --> B
 B --> E[S3 em outra regiao]
```

CRR e CloudFormation ajudam na recuperação regional; não garantem sozinhos failover automático. O grupo EC2 deve ser distribuído entre zonas para alta disponibilidade regional. Na prática, a métrica de backlog por instância pode ser mais apropriada para escalar consumidores.

#### 4. Por que as demais estão incorretas?

- **B:** IOPS provisionadas melhoram desempenho de operações de disco, mas não transformam EBS em armazenamento de objetos escalável. SNS distribui notificações, mas não oferece diretamente uma fila de trabalhos pendentes para consumidores concorrentes.
- **C:** Propõe escalar pela fila SQS sem estabelecer essa fila na arquitetura. Também não resolve o problema de armazenamento.
- **D:** SQS e Auto Scaling resolvem parte do gargalo de processamento, mas EBS continua sendo armazenamento em blocos provisionado. Não oferece a mesma adequação do S3 para um volume crescente de documentos independentes.

#### 5. O que memorizar para a prova

**S3 para objetos + SQS para trabalhos pendentes + Auto Scaling para consumidores.** IOPS mede desempenho de operações de armazenamento, não capacidade total.

</details>
