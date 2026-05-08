\# Automação de Segurança e Tráfego na AWS com Terraform



\## Sobre o Projeto

Este projeto demonstra a capacidade de provisionar e gerenciar a camada de segurança de redes na AWS utilizando Infraestrutura como Código (IaC). O foco principal é a definição estrita de regras de firewall (Security Groups) para controlar o tráfego de entrada e saída de um cluster de contêineres (Elastic Container Service - ECS) e de um balanceador de carga (Application Load Balancer - ALB).



\## Arquitetura e Tecnologias

\* Orquestração de Infraestrutura: Terraform

\* Provedor de Nuvem: Amazon Web Services (AWS)

\* Módulos Utilizados: `terraform-aws-modules/security-group/aws` (v5.1.0)

\* Componentes Alvo: AWS ECS (Fargate/EC2) e AWS ALB



\## Estrutura do Código

A infraestrutura foi desenhada de forma modular para garantir a reutilização de código e a manutenção simplificada das regras de rede:



\* providers.tf: Arquivo de configuração base que declara a AWS como provedor de nuvem para a execução do Terraform.

\* security\_group.tf: Contém as declarações de dois grupos de segurança distintos. O primeiro (`ecs-sg`) isola o tráfego das portas do serviço de contêineres, enquanto o segundo (`alb-sg`) restringe e gerencia as requisições que chegam ao balanceador de carga da aplicação. Ambos utilizam mapeamento dinâmico de variáveis de ambiente.



\## Como Executar o Projeto



\### Pré-requisitos

Para aplicar esta infraestrutura, é necessário:

1\. Terraform instalado no ambiente local.

2\. Conta ativa na AWS.

3\. Credenciais da AWS (Access Key e Secret Key) configuradas localmente.



\### Configuração de Autenticação

Nunca exponha chaves da AWS no código. Exporte suas credenciais temporariamente no terminal antes de iniciar o Terraform:



Para sistemas Linux/Mac (Git Bash):

```bash

export AWS\_ACCESS\_KEY\_ID="<SUA\_ACCESS\_KEY>"

export AWS\_SECRET\_ACCESS\_KEY="<SUA\_SECRET\_KEY>"

export AWS\_DEFAULT\_REGION="<SUA\_REGIAO>"

