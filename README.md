# 📦 App de Gestão de Expedição com Integração ERP

> Aplicativo mobile/web desenvolvido do zero para gestão de expedição logística em tempo real, com integração direta ao ERP Omie via API REST.

-----

## 🎯 Sobre o Projeto

Este app foi desenvolvido para resolver um problema crítico na operação de expedição de uma empresa: o processo de baixa de notas fiscais na doca era feito manualmente via formulário, levava até **10 minutos por ocorrência** e tinha alta taxa de falha silenciosa.

A solução substituiu esse processo por um app mobile usado diretamente na doca pelos operadores, integrando em tempo real com o ERP da empresa.

-----

## ⚡ Resultados

|Antes                           |Depois                            |
|--------------------------------|----------------------------------|
|⏱️ 2 a 10 minutos por baixa      |✅ 3 a 5 segundos                  |
|❌ Falhas silenciosas frequentes |✅ Feedback imediato ao operador   |
|📋 Processo manual via formulário|✅ Automação completa              |
|🔍 Sem visibilidade de erros     |✅ Sistema de exceções e pendências|

-----

## 🔧 Stack & Tecnologias

- **AppSheet** — Plataforma No-Code para desenvolvimento do app
- **Google Sheets** — Banco de dados em tempo real
- **Google Apps Script** — Middleware de integração (servidor intermediário)
- **API REST Omie ERP** — Integração com sistema de gestão
- **Webhooks** — Comunicação assíncrona entre sistemas

-----

## 🏗️ Arquitetura

```
Operador (App Mobile)
        ↓
   AppSheet Bot
        ↓
Google Apps Script (Middleware)
        ↓
   API REST Omie
        ↓
  ERP atualizado ✅
```

-----

## 📱 Funcionalidades

### Gestão de Expedição

- Listagem de notas fiscais agrupadas por transportadora
- Bipagem de NFs na doca com registro em tempo real
- Progresso de bipagem por transportadora (`X / Y notas`)
- Sistema de cores dinâmico por status:
  - 🟠 **Laranja** — Nota pendente de bipagem
  - 🟢 **Verde** — Nota bipada/coletada
  - 🔴 **Vermelho** — Nota não localizada

### Integração com ERP

- Chamada automática ao método `TrocarEtapaPedido` da API Omie
- Mudança de etapa de **“Faturado”** para **“Enviado”** automaticamente
- Acionado via Bot com gatilho em mudança de status

### Sistema de Exceções

- **Não Localizadas** — NFs sinalizadas como não encontradas na doca
- **Pendências** — Notas sem transportadora ou sem NF vinculada
- **Desfazer Erro** — Reversão de bipagens incorretas

### Automações

- Bot com gatilho automático por mudança de dados
- Sync forçado após ações do operador
- Actions encadeadas para fluxos complexos

-----

## 🧠 Conceitos Técnicos Aplicados

### Integração de Sistemas

- Consumo de API REST com autenticação via `app_key` e `app_secret`
- Google Apps Script como middleware para contornar restrições de segurança corporativa
- Tratamento de erros e feedback ao operador

### Modelagem de Dados

- 5 tabelas relacionadas: `Pedidos`, `APP_BIPAGEM`, `ListarNF`, `Checkout_Coleta`, `Notas_Ocultas`
- Slices para segmentação inteligente:
  - `Pedidos_Ativos` — Apenas notas válidas para expedição
  - `Pedidos_Pendentes` — Notas com pendências
  - `Notas_Ocultas` — Notas não localizadas
- Fórmulas complexas com `SELECT`, `FILTER`, `COUNT`, `IN`, `ISBLANK`

### UX e Lógica de Negócio

- Format Rules condicionais para sistema de cores
- Agrupamento dinâmico por transportadora
- Fluxo de exceção para casos especiais
- Interface otimizada para uso em ambiente de doca (mobile-first)

-----

## 🔄 Fluxo Principal

```
1. Planilha Pedidos ← dados do Omie ERP
2. Operador abre o app na doca
3. Visualiza NFs agrupadas por transportadora
4. Bipa cada NF conforme carrega no caminhão
5. Confirma o envio → Bot dispara
6. Apps Script recebe e chama API Omie
7. Etapa do pedido atualizada no ERP ✅
8. Nota some do app automaticamente
```

-----

## 💡 Desafios Superados

- **Restrição de webhooks corporativos** — Contornada com Google Apps Script como middleware
- **NFs sem transportadora** — Slice de pendências para tratamento separado
- **Contagem incorreta de bipagens** — Exclusão de registros “Não Localizada” das métricas
- **Latência do processo anterior** — Substituída por integração direta e síncrona

-----

## 👨‍💻 Desenvolvedor

**Rafael Miranda**

- 📧 raffa_newgate@hotmail.com
- 🏢 Lenvie Parfums — Gestão de Expedição e Logística

-----

> *Projeto desenvolvido para uso interno, substituindo processo manual por automação integrada com ERP em ambiente produtivo real.*
