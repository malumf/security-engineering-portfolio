# Credit Analysis | AWS Cloud Architecture

<p align="center">
  <img src="https://img.shields.io/badge/AWS-CLOUD%20ARCHITECTURE-b91c1c?style=for-the-badge&labelColor=18181b" alt="AWS Cloud Architecture"/>
  <img src="https://img.shields.io/badge/LEVEL-INTRODUCTORY-52525b?style=for-the-badge&labelColor=18181b" alt="Introductory"/>
  <img src="https://img.shields.io/badge/TYPE-ARCHITECTURE%20DESIGN-b91c1c?style=for-the-badge&labelColor=18181b" alt="Architecture Design"/>
</p>

<p align="center">
  <strong>Cloud architecture fundamentals through a credit analysis use case.</strong>
</p>

---

# 🇧🇷 Português

## 1. Sobre o projeto

Este projeto apresenta uma proposta introdutória de arquitetura em nuvem para automatizar etapas de um processo de análise de crédito.

O cenário considera uma instituição financeira na qual clientes enviam documentos para solicitar crédito. A proposta utiliza serviços da Amazon Web Services (AWS) para estruturar o armazenamento dos documentos, o processamento das informações e a orquestração das etapas de análise.

O exercício foi desenvolvido no contexto do **Bootcamp Code Girls, promovido pela DIO**, como uma atividade de aprendizado sobre arquitetura e serviços cloud.

O resultado é um desenho arquitetural conceitual, acompanhado de uma descrição dos componentes e do fluxo proposto. Não há evidência de implantação ou validação operacional dos recursos apresentados.

## 2. Objetivos

- Traduzir um cenário de negócio em uma proposta de arquitetura cloud.
- Identificar serviços AWS adequados às diferentes etapas do processamento.
- Explorar conceitos de arquitetura orientada a eventos e orquestração de workflows.
- Compreender a separação entre sub-redes públicas e privadas.
- Identificar requisitos iniciais de segurança para o tratamento de documentos.

## 3. Arquitetura proposta

A solução foi desenhada em uma região AWS, com uma VPC dividida em sub-redes públicas e privadas.

Os documentos enviados pelos clientes seriam armazenados no Amazon S3. O processamento seria distribuído entre funções AWS Lambda e uma instância Amazon EC2, enquanto o AWS Step Functions coordenaria as etapas do workflow.

### Diagrama

![Diagrama da arquitetura AWS para análise de crédito](./arquiterura-drawio.png)

*Figura 1. Proposta conceitual de arquitetura para processamento de documentos de análise de crédito.*

### Componentes identificados

| Serviço ou componente | Responsabilidade proposta |
|---|---|
| **Amazon S3** | Armazenamento dos documentos enviados e dos resultados do processamento. |
| **AWS Lambda** | Execução de tarefas pontuais, validações e inicialização do workflow. |
| **AWS Step Functions** | Orquestração das etapas de processamento e controle do fluxo de execução. |
| **Amazon EC2** | Execução de tarefas de processamento que demandem um ambiente computacional dedicado. |
| **Amazon VPC** | Isolamento lógico dos recursos de rede da aplicação. |
| **Public Subnet** | Segmento destinado aos componentes que necessitem de conectividade pública. |
| **Private Subnet** | Segmento destinado aos recursos internos, sem exposição direta à internet. |
| **Internet Gateway** | Conectividade entre a VPC e a internet, conforme as regras de roteamento. |
| **NAT Gateway** | Permite que recursos em sub-redes privadas iniciem conexões externas sem receber conexões de entrada diretamente da internet. |

## 4. Fluxo de processamento

O fluxo abaixo descreve o comportamento pretendido para a solução:

1. O cliente envia um documento pela interface da aplicação bancária.
2. O documento é armazenado em um bucket do Amazon S3.
3. Um evento associado ao armazenamento inicia uma função AWS Lambda.
4. A função Lambda inicia uma execução do AWS Step Functions.
5. O workflow coordena as tarefas de processamento:
   - Funções Lambda executam operações menores, validações e integrações.
   - Uma instância EC2 pode executar tarefas que demandem processamento dedicado.
6. Os resultados são armazenados no ambiente definido para a aplicação.
7. O resultado pode ser encaminhado aos sistemas internos responsáveis pela continuidade do processo.

A implementação dos mecanismos de disparo, integração entre tarefas, persistência e notificação ainda precisaria ser especificada.

## 5. Considerações de segurança

O desenho apresenta uma separação inicial entre sub-redes públicas e privadas. A partir dessa estrutura, alguns controles devem ser considerados em uma implementação real.

| Controle | Consideração |
|---|---|
| **IAM** | Definir permissões específicas para cada serviço, seguindo o princípio do menor privilégio. |
| **Amazon S3** | Bloquear acesso público e configurar criptografia dos documentos armazenados. |
| **Network Security** | Restringir tráfego por meio de Security Groups e tabelas de rotas. |
| **Private Subnet** | Manter recursos internos sem exposição direta à internet. |
| **Encryption** | Proteger dados em trânsito e em repouso. |
| **Logging** | Registrar atividades e operações relevantes para auditoria. |
| **Data Protection** | Definir políticas de retenção e acesso aos documentos financeiros. |

Esses itens representam requisitos e pontos de atenção para uma futura implementação. O diagrama, isoladamente, não comprova que esses controles foram configurados.

## 6. Pontos para evolução

Uma implementação posterior exigiria detalhar decisões que não estão completamente especificadas no desenho original:

- Definição dos eventos que iniciam o processamento no S3.
- Separação entre buckets de entrada e saída.
- Definição das integrações entre Step Functions, Lambda e EC2.
- Tratamento de falhas, novas tentativas e processamento duplicado.
- Estratégia de autenticação e autorização da aplicação.
- Políticas de criptografia, retenção e auditoria.
- Monitoramento, alertas e controle de custos.

Esses pontos podem orientar uma evolução do exercício para um laboratório funcional.

## 7. Aprendizados

O exercício permitiu trabalhar conceitos iniciais de:

- Arquitetura de soluções em nuvem.
- Organização de recursos em uma VPC.
- Diferenças entre sub-redes públicas e privadas.
- Armazenamento de objetos com Amazon S3.
- Computação serverless com AWS Lambda.
- Orquestração com AWS Step Functions.
- Uso de instâncias Amazon EC2 em arquiteturas cloud.
- Considerações iniciais de segurança de infraestrutura.

## 8. Referências

- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [Amazon S3](https://docs.aws.amazon.com/s3/)
- [AWS Lambda](https://docs.aws.amazon.com/lambda/)
- [AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [Amazon EC2](https://docs.aws.amazon.com/ec2/)
- [Amazon VPC](https://docs.aws.amazon.com/vpc/)

---

# 🇺🇸 English

## 1. About the Project

This project presents an introductory cloud architecture proposal for automating stages of a credit analysis process.

The scenario considers a financial institution where customers submit documents when applying for credit. The proposal uses Amazon Web Services (AWS) to organize document storage, information processing and workflow orchestration.

The exercise was developed as part of the **Code Girls Bootcamp, promoted by DIO**, as a learning activity focused on cloud architecture and AWS services.

The outcome is a conceptual architecture diagram accompanied by descriptions of its components and proposed workflow. There is no evidence of deployment or operational validation of the proposed resources.

## 2. Objectives

- Translate a business scenario into a cloud architecture proposal.
- Identify AWS services for different processing stages.
- Explore event-driven architecture and workflow orchestration concepts.
- Understand public and private subnet separation.
- Identify initial security requirements for document handling.

## 3. Proposed Architecture

The solution was designed within an AWS Region, using a VPC divided into public and private subnets.

Customer documents would be stored in Amazon S3. Processing tasks would be distributed between AWS Lambda functions and an Amazon EC2 instance, while AWS Step Functions would coordinate the workflow.

### Architecture Diagram

![AWS credit analysis architecture diagram](./arquiterura-drawio.png)

*Figure 1. Conceptual architecture proposal for credit analysis document processing.*

### Identified Components

| Service or component | Proposed responsibility |
|---|---|
| **Amazon S3** | Storage for submitted documents and processing results. |
| **AWS Lambda** | Execution of individual tasks, validations and workflow initiation. |
| **AWS Step Functions** | Orchestration of processing stages and workflow execution. |
| **Amazon EC2** | Execution of tasks requiring a dedicated compute environment. |
| **Amazon VPC** | Logical isolation of the application's network resources. |
| **Public Subnet** | Network segment for components requiring public connectivity. |
| **Private Subnet** | Network segment for internal resources without direct internet exposure. |
| **Internet Gateway** | Connectivity between the VPC and the internet, according to routing rules. |
| **NAT Gateway** | Allows resources in private subnets to initiate external connections without directly receiving inbound internet connections. |

## 4. Processing Workflow

The following sequence describes the intended behavior of the proposed solution:

1. The customer uploads a document through the banking application's interface.
2. The document is stored in an Amazon S3 bucket.
3. An event associated with the storage operation triggers an AWS Lambda function.
4. The Lambda function starts an AWS Step Functions execution.
5. The workflow coordinates processing tasks:
   - Lambda functions perform smaller operations, validations and integrations.
   - An EC2 instance may execute tasks requiring dedicated compute resources.
6. Processing results are stored in the application's designated storage environment.
7. Results may be forwarded to internal systems responsible for subsequent processing.

The implementation of event triggers, task integrations, persistence and notifications would require further specification.

## 5. Security Considerations

The diagram introduces an initial separation between public and private subnets. A real implementation would need to address the following controls.

| Control | Consideration |
|---|---|
| **IAM** | Define service-specific permissions following the principle of least privilege. |
| **Amazon S3** | Block public access and configure encryption for stored documents. |
| **Network Security** | Restrict traffic through Security Groups and route tables. |
| **Private Subnet** | Keep internal resources without direct internet exposure. |
| **Encryption** | Protect data at rest and in transit. |
| **Logging** | Record relevant activities and operations for auditing. |
| **Data Protection** | Define retention and access policies for financial documents. |

These items represent requirements and considerations for a future implementation. The diagram alone does not demonstrate that these controls have been configured.

## 6. Future Improvements

A subsequent implementation would require further architectural decisions:

- Define the events that trigger processing from S3.
- Separate input and output buckets.
- Specify integrations between Step Functions, Lambda and EC2.
- Implement failure handling, retries and duplicate processing controls.
- Define application authentication and authorization.
- Configure encryption, retention and auditing policies.
- Implement monitoring, alerts and cost controls.

These topics provide a starting point for evolving the exercise into a functional lab.

## 7. Learning Outcomes

This exercise covered introductory concepts related to:

- Cloud solution architecture.
- Resource organization within a VPC.
- Public and private subnet differences.
- Object storage with Amazon S3.
- Serverless computing with AWS Lambda.
- Workflow orchestration with AWS Step Functions.
- Amazon EC2 in cloud architectures.
- Initial infrastructure security considerations.

## 8. References

- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [Amazon S3](https://docs.aws.amazon.com/s3/)
- [AWS Lambda](https://docs.aws.amazon.com/lambda/)
- [AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [Amazon EC2](https://docs.aws.amazon.com/ec2/)
- [Amazon VPC](https://docs.aws.amazon.com/vpc/)

---

<p align="center">
  <sub>Code Girls Bootcamp · DIO · AWS Cloud Architecture</sub>
</p>