\# Orquestração Serverless de Contêineres na AWS com Terraform



\## Sobre o Projeto

Este repositório demonstra a criação de uma infraestrutura altamente disponível e escalável na AWS para a execução de contêineres. Utilizando a abordagem de Infraestrutura como Código (IaC) com Terraform, o projeto provisiona um cluster Amazon ECS rodando no modo Fargate (Serverless), eliminando a necessidade de gerenciar instâncias EC2 subjacentes. 



O tráfego de entrada é gerenciado por um Application Load Balancer (ALB), garantindo distribuição eficiente de carga e resiliência. Todo o ambiente de provisionamento é isolado utilizando um contêiner Docker.



\## Diferenciais da Arquitetura

\* \*\*Serverless Compute:\*\* Utilização do AWS Fargate para orquestração de contêineres (`nginx:latest`) sem gestão de servidores.

\* \*\*Balanceamento de Carga:\*\* Roteamento de tráfego HTTP otimizado através de um AWS ALB e Target Groups.

\* \*\*Observabilidade:\*\* Integração nativa da Task Definition do ECS com o Amazon CloudWatch para centralização de logs estruturados.

\* \*\*Segurança e Modularização:\*\* Uso de módulos oficiais (`terraform-aws-modules/security-group/aws`) para gerenciamento rigoroso de regras de Ingress e Egress entre o Load Balancer e os contêineres.

\* \*\*Gestão de Segredos:\*\* Configuração para injeção de variáveis de ambiente diretamente de um arquivo seguro hospedado no Amazon S3.



\## Tecnologias Empregadas

\* \*\*Cloud Provider:\*\* Amazon Web Services (ECS, Fargate, ALB, CloudWatch, S3, IAM)

\* \*\*IaC:\*\* Terraform (v1.6.6)

\* \*\*Containerização e Web:\*\* Docker e Nginx



\## Estrutura do Repositório

\* `Dockerfile`: Prepara a imagem Ubuntu com o binário exato do Terraform e a AWS CLI.

\* `main.tf`: Centraliza a declaração do ECS Cluster, Task Definition, Service, CloudWatch Logs e ALB.

\* `security\_group.tf`: Declaração modularizada dos Security Groups.

\* `variables.tf` / `terraform.tfvars`: Parametrização da infraestrutura (VPC CIDR, Subnets, Portas, Imagem Docker).

\* `outputs.tf`: Exporta o DNS público gerado pelo Load Balancer para acesso à aplicação.



\## Como Executar



\### 1. Construir a Imagem do Ambiente IaC

```bash

docker build -t terraform-ecs-env .

