# Relatório de Implementação de Serviços AWS  
## Projeto de Redução de Custos – Abstergo Industries

**Empresa:** Abstergo Industries  
**Setor:** Farmacêutico  
**Responsável:** Equipe de TI / Cloud Architecture  
**Data:** Dezembro de 2025  

---

## 1. Introdução

Este relatório apresenta a proposta de adoção de serviços de computação em nuvem da **Amazon Web Services (AWS)** pela empresa **Abstergo Industries**, organização fictícia do setor farmacêutico. O projeto tem como objetivo principal demonstrar a viabilidade técnica e financeira da migração de uma infraestrutura tradicional (on-premises) para a nuvem, com foco na **redução imediata de custos operacionais**, aumento de escalabilidade e maior confiabilidade dos serviços de TI.

---

## 2. Objetivo do Projeto

- Reduzir custos com infraestrutura física e manutenção
- Eliminar gastos com aquisição e renovação de servidores
- Aumentar escalabilidade e disponibilidade dos sistemas
- Melhorar a gestão de dados e backups
- Demonstrar financeiramente os benefícios da computação em nuvem

---

## 3. Serviços AWS Selecionados

### 3.1 Amazon EC2 – Elastic Compute Cloud
**Foco:** Computação sob demanda  

**Caso de uso:**  
Hospedagem das aplicações corporativas internas, sistemas de controle de produção e aplicações administrativas.

**Justificativa da mudança:**  
A utilização do EC2 elimina a necessidade de servidores físicos, reduzindo custos com aquisição de hardware, energia elétrica e manutenção. O modelo de pagamento sob demanda permite maior controle financeiro e escalabilidade automática.

---

### 3.2 Amazon S3 – Simple Storage Service
**Foco:** Armazenamento de dados escalável e seguro  

**Caso de uso:**  
Armazenamento de documentos regulatórios, dados de pesquisa clínica, arquivos administrativos e backups.

**Modelo adotado:**  
- **Amazon S3 Standard** para dados acessados com frequência  
- **Amazon S3 Glacier Deep Archive** para retenção de dados históricos

**Justificativa da mudança:**  
O setor farmacêutico exige retenção de dados por longos períodos. O uso do S3 combinado com Glacier reduz significativamente os custos de armazenamento e garante alta durabilidade dos dados.

---

### 3.3 Amazon RDS – Relational Database Service
**Foco:** Banco de dados gerenciado  

**Caso de uso:**  
Armazenamento de dados transacionais e informações corporativas críticas.

**Justificativa da mudança:**  
O RDS reduz a complexidade de administração de bancos de dados, oferecendo backups automáticos, alta disponibilidade e segurança integrada, eliminando custos operacionais elevados do ambiente local.

---

## 4. Análise de Custos

### 4.1 Custos Mensais – Ambiente On-Premises

| Categoria        | Descrição                     | Custo Mensal (R$) |
|------------------|-------------------------------|------------------|
| Computação       | Servidores físicos            | 18.000           |
| Armazenamento    | Storage local                 | 4.000            |
| Banco de Dados   | Licenças e manutenção         | 6.000            |
| Backup           | Soluções locais               | 2.000            |
| Manutenção       | Suporte e infraestrutura      | 5.000            |
| **Total**        |                               | **35.000**       |

---

### 4.2 Custos Mensais – Ambiente AWS

| Categoria                    | Serviço AWS        | Custo Mensal (R$) |
|-----------------------------|--------------------|------------------|
| Computação                  | Amazon EC2         | 6.500            |
| Armazenamento               | Amazon S3          | 1.200            |
| Banco de Dados              | Amazon RDS         | 2.500            |
| Backup                      | Incluso no serviço | 0                |
| Suporte                     | AWS Support        | 1.500            |
| **Total**                   |                    | **11.700**       |

---

### 4.3 Comparativo Anual de Custos

| Ambiente     | Custo Mensal (R$) | Custo Anual (R$) |
|-------------|------------------|-----------------|
| On-Premises | 35.000           | 420.000         |
| AWS         | 11.700           | 140.400         |

---

## 5. Indicadores Financeiros (KPIs)

- **Custo Mensal On-Premises:** R$ 35.000  
- **Custo Mensal AWS:** R$ 11.700  
- **Economia Mensal:** R$ 23.300  
- **Redução Percentual de Custos:** **≈ 66%**

---

## 6. Conclusão

A análise apresentada demonstra que a adoção dos serviços AWS representa uma alternativa financeiramente vantajosa para a Abstergo Industries. A redução estimada de aproximadamente **66% nos custos mensais de infraestrutura** comprova que a computação em nuvem é uma solução eficiente, escalável e adequada às exigências do setor farmacêutico.

Recomenda-se a continuidade do projeto e a expansão gradual do uso de serviços em nuvem.

---

## 7. Anexos e Referências

- Dashboard Financeiro (Excel)  
- Documentação Oficial AWS:
  - https://docs.aws.amazon.com/ec2/
  - https://docs.aws.amazon.com/s3/
  - https://docs.aws.amazon.com/rds/
