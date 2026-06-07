# ☁️ Relatório de Implementação de Serviços AWS

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws)
![DIO](https://img.shields.io/badge/DIO-Bootcamp-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)

Projeto desenvolvido durante o Bootcamp da DIO com foco na aplicação de conceitos de computação em nuvem utilizando serviços da AWS para redução de custos operacionais.

---

## Índice

- [Objetivo do Desafio](#-objetivo-do-desafio)
- [Informações do Projeto](#-informações-do-projeto)
- [Introdução](#-introdução)
- [Serviços AWS Utilizados](#-serviços-aws-utilizados)
  - [Amazon S3](#1-amazon-s3)
  - [Amazon EC2 Auto Scaling](#2-amazon-ec2-auto-scaling)
  - [AWS Lambda](#3-aws-lambda)
- [Arquitetura da Solução](#-arquitetura-da-solução)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Resultados Esperados](#-resultados-esperados)
- [Conclusão](#-conclusão)
- [Referências](#-referências)
- [Autor](#-autor)

---

## Objetivo do Desafio

Este projeto foi desenvolvido como parte do Bootcamp da DIO (Digital Innovation One), com o objetivo de aplicar conceitos fundamentais de computação em nuvem utilizando serviços da AWS (Amazon Web Services).

O desafio consiste em analisar o cenário de uma empresa fictícia, identificar oportunidades de otimização de custos e propor soluções baseadas em serviços AWS capazes de aumentar a eficiência operacional, reduzir gastos com infraestrutura e melhorar a escalabilidade dos sistemas.

---

## Informações do Projeto

| Item | Informação |
|--------|-----------|
| Data | 07/06/2026 |
| Empresa | Abstergo Industries |
| Responsável | Vitor Hugo |

---

## Introdução

Este relatório apresenta o processo de implementação de serviços AWS na empresa **Abstergo Industries**.

O objetivo principal foi selecionar soluções em nuvem capazes de reduzir custos operacionais imediatos, aumentar a disponibilidade dos serviços e modernizar a infraestrutura tecnológica da organização.

---

# Serviços AWS Utilizados

## 1. Amazon S3

### Objetivo

Centralizar o armazenamento de arquivos corporativos, backups e documentos em um ambiente seguro e altamente disponível.

### Benefícios

- Redução de custos com servidores físicos;
- Alta durabilidade dos dados;
- Escalabilidade automática;
- Backup simplificado.

### Caso de Uso

A empresa armazenava arquivos em servidores locais que exigiam manutenção constante. Com a migração para o Amazon S3, os dados passaram a ser armazenados na nuvem, reduzindo custos com hardware e suporte.

---

## 2. Amazon EC2 Auto Scaling

### Objetivo

Ajustar automaticamente a quantidade de servidores conforme a demanda da aplicação.

### Benefícios

- Pagamento apenas pelos recursos utilizados;
- Maior disponibilidade;
- Redução de desperdício de recursos computacionais.

### Caso de Uso

A empresa mantinha servidores ativos durante todo o dia, mesmo em horários de baixa utilização. Com o Auto Scaling, novas instâncias são criadas apenas quando necessário.

---

## 3. AWS Lambda

### Objetivo

Executar tarefas sob demanda sem necessidade de servidores dedicados.

### Benefícios

- Modelo Serverless;
- Cobrança baseada na execução;
- Menor custo operacional;
- Facilidade de manutenção.

### Caso de Uso

Processos automatizados, como envio de relatórios e processamento de arquivos, passaram a ser executados por funções Lambda, eliminando a necessidade de servidores permanentes.

---

# Arquitetura da Solução

A arquitetura proposta integra armazenamento, processamento e escalabilidade automática utilizando serviços gerenciados da AWS.

## Diagrama Simplificado

```text
                Usuários
                    │
                    ▼
            Aplicação Web
                    │
                    ▼
        Amazon EC2 Auto Scaling
                    │
         ┌──────────┴──────────┐
         │                     │
         ▼                     ▼
     AWS Lambda         Amazon S3
         │                   │
         ▼                   ▼
 Processamento        Armazenamento
 Automatizado          de Arquivos
```

### Fluxo da Solução

1. Os usuários acessam a aplicação.
2. O Auto Scaling gerencia automaticamente as instâncias EC2.
3. Arquivos são armazenados no Amazon S3.
4. Funções AWS Lambda processam eventos e tarefas automatizadas.
5. A empresa reduz custos pagando apenas pelos recursos efetivamente utilizados.

### Arquitetura Visual

![Arquitetura AWS](./imagem/arquitetura-aws.png)


---

# Tecnologias Utilizadas

- Amazon S3
- Amazon EC2
- Amazon EC2 Auto Scaling
- AWS Lambda
- AWS Cloud

---

# Resultados Esperados

Com a implementação dos serviços propostos, espera-se:

1) Redução dos custos de infraestrutura;

2) Aumento da disponibilidade dos sistemas;

3) Maior escalabilidade;

4) Melhor gerenciamento de armazenamento;

5) Automatização de processos operacionais.

---

# Conclusão

A adoção dos serviços Amazon S3, Amazon EC2 Auto Scaling e AWS Lambda proporciona uma infraestrutura moderna, escalável e economicamente eficiente para a Abstergo Industries.

A estratégia permite reduzir investimentos em hardware local e aproveitar os benefícios do modelo de computação em nuvem da AWS.

---

# Referências

- https://aws.amazon.com/s3/
- https://aws.amazon.com/ec2/autoscaling/
- https://aws.amazon.com/lambda/

---

# Autor

**Vitor Hugo**

Projeto desenvolvido durante o Bootcamp da DIO.
