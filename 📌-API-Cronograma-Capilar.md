# 📌 API Cronograma Capilar – Wiki Visual

## 📝 Sobre o Projeto
API REST para acompanhamento de **cronograma capilar**, permitindo registro de usuários, acompanhamento de tratamentos, registro de logs e feedbacks.  

**Status Atual:**  
- ✅ Funcionalidade principal implementada (registro, login, listagem de tratamentos, logs)  
- ⚪ Testes automatizados parcialmente implementados  
- ⚪ Feedback pós-tratamento planejado  

**Stack:** Node.js, Express, JWT, Mocha + Chai + Mochawesome  

---

## 🚀 Funcionalidades

| Funcionalidade | Status | Observações |
|----------------|--------|-------------|
| Registro de usuário e tipo de cabelo | ✅ Concluído | Tipos: 3b, 3c, 4a-4d |
| Login de usuário e emissão de JWT | ✅ Concluído | Testado com auth.test.js |
| Listagem de tratamentos | ✅ Concluído | `/treatments/list`, `/treatments/type/:type` |
| Registro de logs de lavagem/tratamento | ✅ Concluído | Requer autenticação |
| Listagem de logs do usuário | ✅ Concluído | Associado ao usuário autenticado |
| Feedback do usuário após tratamento | ⚪ Planejado | Implementar endpoint e testes |
| Documentação Swagger | ✅ Concluído | Local: `/docs` |
| Testes automatizados | ⚪ Parcial | auth.test.js, treatments.test.js, logs.test.js |
| Relatórios de testes HTML (Mochawesome) | ✅ Concluído | `mochawesome-report/mochawesome.html` |

---

## 📡 Endpoints

### 👤 Usuário

| Método | Endpoint | Descrição | Autenticação | Status |
|--------|----------|-----------|--------------|--------|
| POST | `/users/register` | Registrar usuário | ❌ Não | ✅ |
| POST | `/users/login` | Login e obtenção de JWT | ❌ Não | ✅ |

### 💆‍♀️ Tratamentos

| Método | Endpoint | Descrição | Autenticação | Status |
|--------|----------|-----------|--------------|--------|
| GET | `/treatments/list` | Listar todos os tratamentos | ❌ Não | ✅ |
| GET | `/treatments/type/:type` | Listar tratamentos por tipo | ❌ Não | ✅ |

### 📅 Logs de Lavagem

| Método | Endpoint | Descrição | Autenticação | Status |
|--------|----------|-----------|--------------|--------|
| POST | `/logs/add` | Adicionar log de lavagem | ✅ Sim | ✅ |
| GET | `/logs/list` | Listar logs do usuário | ✅ Sim | ✅ |

---

## 📂 Estrutura do Projeto

```text
ppp-turma02-hair/
├─ 📁 src/
│  ├─ 🧩 controllers/        — Lógica dos endpoints
│  │   ├─ authController.js
│  │   ├─ treatmentController.js
│  │   └─ logsController.js
│  ├─ 🌐 routes/             — Definição das rotas
│  │   ├─ authRoutes.js
│  │   ├─ treatmentRoutes.js
│  │   └─ logsRoutes.js
│  ├─ 📦 models/             — Modelos de dados em memória
│  │   ├─ userModel.js
│  │   ├─ treatmentModel.js
│  │   └─ logModel.js
│  └─ 🛡 middleware/         — Middleware (JWT)
│      └─ authMiddleware.js
├─ 🧪 test/                  — Testes automatizados
│  ├─ auth.test.js
│  ├─ treatments.test.js
│  ├─ logs.test.js
│  └─ helpers/api.js
├─ 📑 resources/
│  └─ swagger.json           — Documentação Swagger
├─ 📦 package.json
├─ 📦 package-lock.json
├─ ⚙️ jest.config.js
├─ 📝 README.md
└─ 🚫 .gitignore

---

## 🚀 Funcionalidades

| Funcionalidade | Status | Observações |
|----------------|--------|-------------|
| Registro/Login | ✅ | JWT integrado |
| Listagem de tratamentos | ✅ | Por tipo e completo |
| Registro/Listagem de logs | ✅ | Associado ao usuário |
| Feedback do usuário | ⚪ | Planejado |
| Documentação Swagger | ✅ | Local: `/docs` |
| Testes Automatizados | ⚪ | auth, treatments, logs |
| Testes Exploratório | ⚪ | Planejado |

---

## 📡 Endpoints Principais

### 👤 Usuário
| Método | Endpoint | Autenticação |
|--------|----------|--------------|
| POST | `/users/register` | ❌ |
| POST | `/users/login` | ❌ |

### 💆‍♀️ Tratamentos
| Método | Endpoint | Autenticação |
|--------|----------|--------------|
| GET | `/treatments/list` | ❌ |
| GET | `/treatments/type/:type` | ❌ |

### 📅 Logs
| Método | Endpoint | Autenticação |
|--------|----------|--------------|
| POST | `/logs/add` | ✅ |
| GET | `/logs/list` | ✅ |

---

## 🧪 Testes

### 1️⃣ Automatizados
- Relatórios: HTML gerado em `mochawesome-report/mochawesome.html`.

### 2️⃣ Exploratórios (Chater)
Testes manuais e exploratórios para detectar comportamentos inesperados:

- 💥 Payloads inválidos ou incompletos  
- 🔑 Tokens JWT expirados   
- 📄 Navegação na documentação Swagger  

### 3️⃣ Casos de Teste

#### 🔑 Autenticação
- Registro de usuário (válido e duplicado)  
- Login com credenciais corretas e incorretas  
- Teste de token JWT expirado ou inválido  

#### 💆‍♀️ Tratamentos
- Listagem completa  
- Filtragem por tipo  
- Tipos inválidos ou malformados  

#### 📅 Logs
- Registro de logs com e sem autenticação  
- Listagem de logs  
- Teste concorrente (múltiplas requisições)  

#### 🔒 Segurança
- Acesso com token inválido ou expirado  
- Tentativa de acesso a logs de outro usuário  

---

## 📊 Status Atual e Próximos Passos

| Funcionalidade | Status Atual | Próximos Passos |
|----------------|--------------|----------------|
| Registro/Login | ✅ | Cobertura completa de testes |
| Tratamentos | ✅ | Validar todos os tipos |
| Logs | ✅ | Adicionar feedback pós-tratamento |
| Feedback | ⚪ | Criar endpoint e testes |
| Testes Automatizados | ⚪ | Completar cenários |
| Testes Exploratórios | ⚪ | Criar checklist |
| Documentação Swagger | ✅ | Atualizar conforme alterações |

---

## 🏗 Próximos Passos
1. Implementar feedback do usuário ⚪  
2. Completar testes automatizados ⚪  
3. Executar testes exploratórios ⚪  
4. Atualizar documentação Swagger 📝  
5. Avaliar persistência em banco de dados 💾
