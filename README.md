# Telegram Weather Chatbot - n8n

Chatbot desenvolvido no n8n para consultar a temperatura atual de cidades utilizando a API da OpenWeather e integração com Telegram.

## Funcionalidades

- Recebe mensagens via Telegram
- Normaliza texto recebido:
  - remove acentos
  - converte para minúsculas
  - remove espaços extras

- Consulta clima atual na OpenWeather API
- Retorna temperatura formatada ao usuário
- Tratamento de erros para cidades inválidas

---

# Tecnologias utilizadas

- n8n
- Telegram Bot API
- OpenWeather API

---

# Estrutura do Workflow

```text id="q4f7ma"
Telegram Trigger
    ↓
Input Locale
    ↓
Format Input
    ↓
HTTP Request (OpenWeather)
    ↓
IF (statusCode == 200)
 ├── Success
 └── Fallback
    ↓
Telegram Send Message
```

---

# Como importar o workflow

1. Abra o n8n
2. Vá em:
   - Workflows
   - Import from File

3. Selecione:
   - `workflow-telegram-chatbot.json`

---

# Configuração das Credenciais

O workflow utiliza o sistema nativo de Credentials do n8n.

## 1. Telegram Credential

### Criar bot no Telegram

1. Abra o Telegram
2. Procure por:
   - `@BotFather`

3. Execute:
   - `/newbot`

4. Copie o token gerado

---

### Criar credencial no n8n

1. Vá em:
   - Credentials
   - Create Credential

2. Escolha:
   - `Telegram API`

3. Cole o token do bot
4. Salve a credencial

---

# 2. OpenWeather Credential

## Criar conta

Acesse:

```text id="x9k1dt"
https://openweathermap.org/api
```

Crie sua conta e gere uma API Key.

---

## Criar credencial no n8n

1. Vá em:
   - Credentials
   - Create Credential

2. Escolha:
   - `OpenWeatherMap account`

3. Cole o token do OpenWeather

4. Salve a credencial

---

# Configuração do Workflow

Após importar o workflow:

1. Abra os nodes:
   - `Telegram Trigger`
   - `Send Response`
   - `HTTP Request`

2. Associe as credenciais criadas anteriormente.

---

# Formato esperado de entrada

O chatbot espera mensagens no formato:

```text id="m8u2cr"
Cidade,UF
```

Exemplos:

```text id="d7z4ly"
São Paulo,SP
Chapecó,SC
Rio de Janeiro,RJ
```

O workflow também:

- remove acentos
- remove espaços extras
- converte texto para minúsculas

---

# Exemplos de resposta

## Sucesso

```text id="q5b9nw"
🌤️ A temperatura em Chapecó é de 22°C.
```

## Erro

```text id="a3x8pk"
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

---

# Tratamento de erros

O workflow utiliza:

- validação de status HTTP
- fallback para cidades inválidas
- mensagens amigáveis ao usuário

---

# Segurança

Este repositório NÃO contém:

- tokens do Telegram
- API Keys da OpenWeather
- credenciais exportadas do n8n

Todas as credenciais devem ser configuradas localmente no ambiente do n8n utilizando o sistema nativo de Credentials.

---

# Arquivos do projeto

```text id="t4n6zs"
workflow-telegram-chatbot.json
README.md
```
