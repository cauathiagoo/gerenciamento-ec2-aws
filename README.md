# Gerenciamento de Instâncias EC2 na AWS

## 📖 Descrição

Este repositório foi criado como parte do desafio prático do bootcamp **GFT - Fundamentos de Cloud com AWS**, oferecido pela DIO.

O objetivo deste projeto é consolidar os conhecimentos adquiridos sobre computação em nuvem na AWS, com foco no gerenciamento de instâncias EC2 e nos principais serviços relacionados ao armazenamento e banco de dados.

---

## 🎯 Objetivos de Aprendizagem

- Compreender o funcionamento das instâncias Amazon EC2;
- Entender os diferentes tipos de instâncias disponíveis;
- Conhecer o Amazon EBS para armazenamento persistente;
- Entender o uso do Amazon S3 para armazenamento de objetos;
- Compreender o papel do Amazon RDS para bancos de dados gerenciados;
- Documentar a experiência prática utilizando GitHub.

---

## ☁️ Serviços AWS Estudados

### Amazon EC2
O Amazon EC2 (Elastic Compute Cloud) é um serviço que permite criar e gerenciar máquinas virtuais na nuvem AWS.

Principais aprendizados:
- Criação e gerenciamento de instâncias;
- Tipos de instâncias para diferentes cargas de trabalho;
- Escalabilidade e flexibilidade dos recursos computacionais.

### Amazon EBS
O Amazon EBS (Elastic Block Store) fornece armazenamento persistente para instâncias EC2.

Principais aprendizados:
- Volumes podem ser anexados às instâncias EC2;
- Os dados permanecem armazenados mesmo após reinicializações;
- Ideal para aplicações que necessitam de armazenamento persistente.

### Amazon S3
O Amazon S3 (Simple Storage Service) é um serviço de armazenamento de objetos altamente escalável.

Principais aprendizados:
- Armazenamento de arquivos e objetos;
- Alta disponibilidade e durabilidade;
- Utilização para backups, documentos, imagens e outros conteúdos.

### Amazon RDS
O Amazon RDS (Relational Database Service) simplifica a criação e administração de bancos de dados relacionais.

Principais aprendizados:
- Banco de dados gerenciado pela AWS;
- Redução de tarefas administrativas;
- Facilidade para escalabilidade e manutenção.

---

## 🏗️ Arquitetura Básica Estudada

A arquitetura abaixo representa a relação entre os serviços estudados durante o desafio.

- A aplicação é executada em uma instância EC2;
- O armazenamento persistente é realizado através do Amazon EBS;
- Arquivos e objetos podem ser armazenados no Amazon S3;
- Dados estruturados são mantidos em um banco de dados Amazon RDS.

![Arquitetura AWS](./images/arquitetura-final.png)

---

## 💡 Insights Obtidos

Durante o desenvolvimento deste desafio, compreendi melhor a diferença entre os principais serviços de armazenamento da AWS:

- EBS funciona como um disco anexado à instância EC2;
- S3 é utilizado para armazenamento de objetos;
- RDS é responsável pelo armazenamento estruturado em banco de dados;
- EC2 representa a camada computacional responsável pela execução das aplicações.

Também tive contato com conceitos de otimização de recursos e com a ferramenta AWS Pricing Calculator.

---

## 🚀 Conclusão

Este desafio permitiu reforçar conceitos fundamentais de computação em nuvem e compreender como diferentes serviços da AWS trabalham em conjunto para compor uma arquitetura básica de aplicação.

O conhecimento adquirido servirá como base para estudos futuros em Cloud Computing, DevOps e Arquitetura de Soluções na AWS.

---

## 🔗 Autor

**Cauã Thiago**

Projeto desenvolvido durante o bootcamp **GFT - Fundamentos de Cloud com AWS** na plataforma DIO.
