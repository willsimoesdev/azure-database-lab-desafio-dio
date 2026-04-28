# ☁️ Azure SQL Database Lab — Guia Prático e Documentado

## 📌 Visão Geral

Este projeto documenta, de forma prática e estruturada, o processo de criação e configuração de uma instância de banco de dados na plataforma Microsoft Azure.

O objetivo vai além da execução técnica: busca consolidar conceitos de computação em nuvem, segurança, conectividade e boas práticas de documentação.

---

## 🎯 Objetivos

* Criar uma instância de banco de dados no Azure
* Configurar acesso seguro via rede
* Realizar conexão externa com ferramentas de banco
* Documentar o processo de forma profissional
* Construir material reutilizável para projetos futuros

---

## 🧱 Arquitetura da Solução

A estrutura utilizada segue o modelo padrão de provisionamento do Azure:

Cliente (SSMS / App)
↓
Azure SQL Server (Logical Server)
↓
Azure SQL Database

### Componentes:

* **Azure SQL Server**

  * Responsável pela autenticação e gerenciamento do banco
* **Azure SQL Database**

  * Banco de dados totalmente gerenciado (PaaS)
* **Firewall e Rede**

  * Controle de acesso por IP

---

## ☁️ Tipos de Serviço (Comparativo)

| Serviço              | Descrição                            | Quando usar                  |
| -------------------- | ------------------------------------ | ---------------------------- |
| Azure SQL Database   | Banco isolado, totalmente gerenciado | Aplicações modernas          |
| SQL Managed Instance | Alta compatibilidade com SQL Server  | Migração de sistemas legados |
| SQL Server em VM     | Controle total da infraestrutura     | Cenários específicos         |

---

## ⚙️ Etapas de Implementação

### 1. Criação do Resource Group

* Agrupamento lógico dos recursos
* Facilita gerenciamento e exclusão

---

### 2. Criação do Azure SQL Server

Configurações principais:

* Nome do servidor (único globalmente)
* Região (latência)
* Usuário administrador
* Senha segura

---

### 3. Criação do Banco de Dados

* Escolha do tipo: Azure SQL Database
* Definição de:

  * Nome
  * Camada de desempenho (DTU ou vCore)
  * Região

---

### 4. Configuração de Rede e Segurança

* Liberação de IP no firewall
* Opção de acesso público habilitada

---

### 5. Teste de Conexão

Ferramentas utilizadas:

* SQL Server Management Studio (SSMS)
* Azure Data Studio

Parâmetros:

* Server: nome-do-servidor.database.windows.net
* Authentication: SQL Server Authentication

---

## 🔐 Segurança e Boas Práticas

* Utilizar senhas fortes
* Liberar apenas IP necessário
* Evitar acesso público em produção
* Utilizar Azure Active Directory quando possível
* Monitorar custos e uso

---

## 💰 Custos (Importante)

* Utilização de camada gratuita ou básica
* Cobrança baseada em:

  * Tempo de uso
  * Performance escolhida
* Recomendação: deletar recursos após testes

---

## 🔌 Exemplo de Conexão (.NET)

```csharp
var connectionString = "Server=tcp:seu-servidor.database.windows.net,1433;Initial Catalog=seu-banco;Persist Security Info=False;User ID=usuario;Password=senha;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;";
```

---

## 🧠 Principais Aprendizados

* Diferença entre banco gerenciado e infraestrutura tradicional
* Importância da configuração de rede
* Segurança como parte essencial da aplicação
* Estrutura de recursos no Azure
* Documentação como ferramenta profissional

---

## 🚧 Possíveis Evoluções

* Integração com API em ASP.NET Core
* Uso de Entity Framework Core
* Implementação de autenticação via Azure AD
* Automação com Terraform ou Bicep
* Monitoramento com Azure Monitor

---

## 📚 Referências

* Microsoft Learn
* Documentação oficial do Azure
* DIO

---

## 👨‍💻 Autor

Willian Assis Simões
