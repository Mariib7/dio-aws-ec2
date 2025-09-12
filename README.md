# Desafio-aws-ec2
Projeto de arquitetura

Desafio AWS – Gerenciamento de Instâncias EC2

Este repositório contém a entrega do *Desafio 01 de AWS , onde aprendi a criar e gerenciar uma instância EC2, configurar serviços relacionados e documentar a arquitetura em nuvem utilizando o **draw.io*.


## 📘 O que eu aprendi

Durante o desafio, pratiquei os seguintes conceitos:

- Criar uma instância *EC2* (máquina virtual na nuvem).
- Configurar *grupos de segurança* para controlar acessos.
- Conectar via *SSH* na instância.
- Entender como funciona o *EBS* (armazenamento em blocos) ligado ao EC2.
- Utilizar o *S3* (armazenamento de objetos).
- Explorar o *Lambda*, que executa funções automaticamente quando disparado por eventos.
- Criar um *diagrama no draw.io* para representar a arquitetura.

---

## 🏗️ Arquitetura desenvolvida

A arquitetura criada conecta os serviços da seguinte forma:

1. *Usuário* acessa a aplicação rodando no *EC2*.  
2. O *EBS* funciona como disco rígido do EC2, armazenando dados do sistema e da aplicação.  
3. O *EC2* pode interagir com o *S3*, enviando ou recuperando arquivos.  
4. Quando um arquivo chega no *S3, ele pode acionar uma **Lambda Function* para processar dados automaticamente.  


## 📊 Diagrama da Arquitetura

Diagrama criado no *draw.io* representando a solução:  
