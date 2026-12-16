# Email Microservice — Desafio Uber

Microserviço REST para envio de e-mails desenvolvido em **Java 17** com **Spring Boot** e **AWS Simple Email Service (SES)**, baseado no desafio técnico de back-end da Uber.

## Tecnologias

- Java 17
- Spring Boot
- Maven
- AWS SES

## Arquitetura

- **Controller (`EmailSenderController`):** recebe as requisições HTTP.
- **UseCase / Service (`EmailSenderUseCase`, `EmailSenderService`):** regra de negócio do envio.
- **Gateway / Infra (`EmailSenderGateway`, `SesEmailSender`):** integração com o AWS SES.
- **Config (`AwsSesConfig`):** configuração dos beans da AWS.

## Endpoint

`POST /api/email/send`

```json
{
  "to": "destinatario@email.com",
  "subject": "Assunto do e-mail",
  "body": "Conteúdo da mensagem"
}
```

## Configuração e execução

1. Configure as credenciais da AWS no `application.properties` (com remetente verificado no AWS SES):

```properties
aws.region=us-east-1
aws.accessKeyId=SUA_ACCESS_KEY
aws.secretKey=SUA_SECRET_KEY
server.port=8080
```

2. Execute com Maven:

```bash
git clone https://github.com/raissacvf/Desafio-Uber.git
cd Desafio-Uber
mvn spring-boot:run
```
