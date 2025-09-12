# Implementando sua Primeira Stack com AWS CloudFormation

![AWS](https://img.shields.io/badge/AWS-CloudFormation-orange?style=for-the-badge&logo=amazonaws)  
![IaC](https://img.shields.io/badge/IaC-Infrastructure%20as%20Code-blue?style=for-the-badge)  
![Bootcamp](https://img.shields.io/badge/DIO-Bootcamp-success?style=for-the-badge)  

Repositório criado como material de apoio para os estudos do "Desafio de Projeto: Implementando sua Primeira Stack com AWS CloudFormation" da [DIO](https://www.dio.me/), reunindo conceitos, anotações e práticas sobre **AWS CloudFormation**.
<br>
Bootcamp Code Girls 2025

---

## 📑 Índice  
1. [📌 O que é](#-o-que-é) 
2. [🚀 Principais características](#-principais-características)  
3. [📦 Conceito de Stack](#-conceito-de-stack)  
4. [🛠️ Fluxo para criar uma Stack pelo Console](#️-fluxo-para-criar-uma-stack-pelo-console)  
5. [🔗 Fontes](#fontes)  
6. [✍️ Anotação pessoal](#️-anotação-pessoal)  

---

## O que é? 📌
O **AWS CloudFormation** é um serviço de *Infraestrutura como Código (IaC)* que permite automatizar a criação, configuração e gerenciamento de recursos na AWS por meio de **templates** escritos em **JSON** ou **YAML**.  

---

## Principais características: 🚀
- **Automação:** provisiona recursos de forma padronizada e repetível.  
- **Templates reutilizáveis:** podemos utilizá-los quantas vezes quisermos.  
- **Pagamento:** você paga apenas pelos recursos (stacks) criados, não pelo uso do CloudFormation em si.  
- **Escalabilidade:** suporta desde um recurso simples (ex: uma instância EC2) até arquiteturas complexas.  
- **Controle de versão:** é possível versionar os templates para manter histórico de mudanças.  

---

## Conceito de Stack: 📦
- Uma **Stack** é o conjunto de recursos criados e gerenciados a partir de um template no CloudFormation.  
- Cada stack pode ser **atualizada**, **replicada** ou **removida** conforme necessário.  

---

## Fluxo para criar uma Stack pelo Console: 🛠️
1. Acesse: **Console > CloudFormation > Stacks > Create stack**  
2. Selecione o template:  
   - *Prepare template*  
   - *Specify template* ou *Select a sample template*  
3. Configure os detalhes da stack:  
   - *Specify stack details*  
   - Permissões  
   - Opções avançadas (*Advanced options*)  
4. Revise as configurações e crie a stack:  
   - *Review and create*  
   - Defina um nome para a stack (*Provide a stack name*)  
   - Clique em **Create**

---

Fontes: 🔗

[Documentação oficial do AWS CloudFormation](https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/UserGuide/Welcome.html)
<br>
[Guia de início rápido com CloudFormation](https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/UserGuide/GettingStarted.html)

---

✍️ Anotação Pessoal:

Este repositório foi criado como parte do bootcamp Code Girls da DIO, servindo como material de apoio para meus estudos e futuras implementações em AWS CloudFormation. ☁️🚀
