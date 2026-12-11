# 🛒 API Lojinha · Testes automatizados com Java

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white)
![REST Assured](https://img.shields.io/badge/REST%20Assured-0f1420?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

Suíte de testes automatizados da **API Lojinha** (API REST de produtos e usuários criada para estudo de testes), escrita em **Java** com **JUnit 5** e **REST Assured**.

## 🎯 O que é testado

- Cadastro de produtos com dados válidos
- Regras de negócio de valor do produto (limites mínimo e máximo)
- Autenticação do usuário antes das chamadas protegidas
- Validação de status code e do corpo da resposta

## 🧱 Estrutura

~~~
src/test/java
├── dataFactory/   # Geração da massa de dados (produtos e usuários)
├── pojo/          # Objetos que representam o corpo das requisições
└── modulos/
    └── produto/   # Testes do módulo de produtos
~~~

**Boas práticas aplicadas**

- **Data Factory:** a massa de teste fica separada dos testes, o que deixa os cenários limpos e fáceis de manter
- **POJOs:** o corpo das requisições é montado com objetos Java e serializado com Jackson, sem JSON escrito à mão
- **Testes independentes:** cada teste prepara o próprio contexto

## ▶️ Como executar

~~~bash
mvn test
~~~

Pré-requisitos: Java 11+ e Maven.

---

Feito por **Matheus Schon** · [LinkedIn](https://www.linkedin.com/in/matheusschon)
