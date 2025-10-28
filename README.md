# AWSStepFunctions_SantanderCodeGirls
Entendendo Desafio 
Agora é a sua hora de brilhar e construir um perfil de destaque na DIO! Explore todos os conceitos abordados até aqui, aplique os conhecimentos adquiridos nas aulas e documente sua experiência para demonstrar sua compreensão dos temas discutidos.

Descrição do Desafio
Este laboratório tem como objetivo consolidar seus workflows automatizados com AWS Step Functions. O entregável é um repositório organizado contendo anotações e insights adquiridos durante a prática, servindo como material de apoio para os seus estudos e futuras implementações.

Objetivos de Aprendizagem 
Ao concluir este desafio, você será capaz de: 
 Aplicar os conceitos aprendidos em um ambiente prático; 
 Documentar processos técnicos de forma clara e estruturada;
 Utilizar o GitHub como ferramenta para compartilhamento de documentação técnica.
Criar um repositório público no GitHub contendo: 
 Um arquivo README.md detalhado 
 Quaisquer arquivos adicionais que sejam relevantes para documentar sua experiência 
 Opcionalmente, capturas de tela relevantes organizadas em uma pasta /images 

AWS Step Function
 Orquestração de serviços da AWS (como Lambda, SNS, SQS, DynamoDB, ECS, etc)
 Automatizar fluxos
 Contrutor visual para criar fluxos de trabalho
 Serviço que facilita a coordenação de apps, microserviços, etc..
 Auxilia na construção de rotinas
 Não é necessario ter todos os recursos criados na elaboração do workflow. Os recursos podem ser criados após a definição. 
 Fluxo de trabalho simples, com definições de "sucesso" ou "falha" com base em uma entrada de dados.

Exemplo simplificado:
{
  "StartAt": "ValidarDados",
  "States": {
    "ValidarDados": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:validarDados",
      "Next": "ProcessarPagamento"
    },
    "ProcessarPagamento": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:processarPagamento",
      "End": true
    }
  }
}

