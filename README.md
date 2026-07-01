# Laboratório – Infraestrutura Automatizada com AWS CloudFormation

## 📖 Objetivo

Este laboratório teve como objetivo compreender como automatizar a criação de infraestrutura em nuvem utilizando o **AWS CloudFormation**. A prática permitiu conhecer o conceito de **Infraestrutura como Código (Infrastructure as Code – IaC)**, possibilitando criar e gerenciar recursos da AWS de forma automatizada.

---

## ☁️ O que é o AWS CloudFormation?

O AWS CloudFormation é um serviço da AWS que permite criar e gerenciar recursos em nuvem por meio de arquivos de configuração (templates) escritos em **YAML** ou **JSON**.

Com ele, é possível automatizar a criação de servidores, redes, bancos de dados e outros serviços, garantindo padronização e facilidade de manutenção da infraestrutura.

---

## ✅ Vantagens do CloudFormation

- Automação da infraestrutura.
- Redução de erros manuais.
- Padronização dos ambientes.
- Facilidade para replicar projetos.
- Controle de versões dos templates.
- Maior agilidade na implantação de recursos.

---

## 📚 Conceitos Aprendidos

### Infrastructure as Code (IaC)

Consiste em criar e gerenciar infraestrutura utilizando código, em vez de configurar recursos manualmente.

### Template

Arquivo em YAML ou JSON que descreve todos os recursos que serão criados.

### Stack

Conjunto de recursos criados a partir de um template do CloudFormation.

### Recursos

Exemplos de recursos que podem ser provisionados:

- Amazon EC2
- Amazon S3
- Amazon VPC
- IAM
- Amazon RDS
- Security Groups

---

## 🔄 Fluxo de Funcionamento

1. Criar um template em YAML ou JSON.
2. Enviar o template para o AWS CloudFormation.
3. O CloudFormation interpreta o arquivo.
4. Os recursos são criados automaticamente.
5. Alterações futuras são realizadas atualizando a Stack.

---

## 💡 Insights

Durante a realização do laboratório foi possível observar que:

- A automação reduz tarefas repetitivas.
- O uso de templates diminui erros humanos.
- A Infraestrutura como Código facilita a manutenção dos ambientes.
- O GitHub é uma excelente ferramenta para versionar templates.
- CloudFormation é uma habilidade importante para profissionais de Cloud e DevOps.

---

## 🎯 Conclusão

O AWS CloudFormation simplifica o gerenciamento da infraestrutura em nuvem por meio da automação. Seu uso torna os ambientes mais padronizados, seguros e fáceis de reproduzir, sendo uma ferramenta essencial para projetos modernos em Cloud Computing.

---

## 📁 Estrutura do Repositório

```text
aws-cloudformation-lab/
│
├── README.md
├── templates/
│   └── exemplo-template.yaml
└── imagens/
    └── evidencia.png
```

---

## 👩‍💻 Autora

**Mirella Maria dos Reis**

Projeto desenvolvido como parte do laboratório de AWS CloudFormation.
