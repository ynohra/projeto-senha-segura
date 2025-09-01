# Senha Segura 🔒


O projeto **Senha Segura** é um serviço de validação de senhas que verifica se uma senha fornecida atende a critérios pré-definidos de segurança. Ele foi desenvolvido em **Java** com **Spring Boot** e utiliza **expressões regulares (Regex)** para validar os critérios de segurança.

---

## ✅ Regras de Validação

A senha deve conter:

| Critério | Regex |
|----------|-------|
| Pelo menos 8 caracteres | `.{8,}` |
| Pelo menos 1 letra maiúscula | `[A-Z]` |
| Pelo menos 1 letra minúscula | `[a-z]` |
| Pelo menos 1 dígito numérico | `[0-9]` |
| Pelo menos 1 caractere especial | `[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]` |

---

## 🚀 Endpoint

**POST** `/validate-password`

**Exemplo de Requisição:**

```json
{
    "password": "vYQIYxO&p$yfI^r"
}

```
**Resposta de sucesso (senha segura):**
````

HTTP/1.1 204 No Content

````
**Resposta de erro (senha insegura):**
```
HTTP/1.1 400 Bad Request

{
    "errors": [
        "A senha deve conter pelo menos uma letra maiúscula.",
        "A senha deve conter pelo menos um caractere especial."
    ]
}

````
---

| Senha            | Resultado                                             |
| ---------------- | ----------------------------------------------------- |
| `MinhaSenha@123` | ✅ Válida                                              |
| `senha123`       | ❌ Inválida (sem letra maiúscula e caractere especial) |
| `SENHA@ABC`      | ❌ Inválida (sem letra minúscula)                      |

---

## 🛠 Tecnologias

- Java 17 

- Spring Boot

- Maven

- Regex para validação das regras de senha

- Postman para testes da API

## 🚀 Como Executar

**Clone o repositório:**
```
git clone https://github.com/seu-usuario/senha-segura.git
cd senha-segura
```

**Execute o projeto:**
```
mvn spring-boot:run
```

**Teste a API em:**
```
http://localhost:8080/validate-password
```

## 👩‍💻 Autor

Yasmin Nohra

## 📄 Licença

MIT License
