# AWS-CloudFormation
Este repositório foi desenvolvido como parte do desafio da [DIO](https://www.dio.me/) na trilha de AWS Cloud Practitioner.   O objetivo foi **automatizar a criação de recursos AWS** utilizando o **AWS CloudFormation**, aplicando o conceito de **Infraestrutura como Código (IaC)

Objetivos do Desafio
- Implementar uma infraestrutura automatizada usando **CloudFormation**;
- Documentar o processo técnico e os aprendizados;
- Utilizar o **GitHub** como repositório de documentação técnica.

Tecnologias e Serviços Utilizados
- **AWS CloudFormation**
- **Amazon EC2**
- **Amazon S3**
- **AWS Management Console**
- **YAML**

Abaixo está o template YAML criado e executado no CloudFormation:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Template para criação automatizada de uma infraestrutura simples na AWS

Resources:
  MeuBucketS3:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: meu-bucket-cloudformation-${AWS::AccountId}

  MinhaInstanciaEC2:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c02fb55956c7d316
      InstanceType: t2.micro
      Tags:
        - Key: Name
          Value: EC2-Automation-DIO
