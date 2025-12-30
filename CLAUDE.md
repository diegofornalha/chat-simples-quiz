# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Visão Geral

Frontend web em **vanilla JavaScript (ES6+)** para cliente de chat interativo com Claude. Suporta Quiz, RAG (Retrieval-Augmented Generation), múltiplos modelos e ferramentas. Interface 100% em Português Brasileiro que se comunica com backend FastAPI em `http://localhost:8001`.

## Executar o Projeto

```bash
# Pré-requisito: Backend FastAPI rodando em localhost:8001
# Servir frontend com qualquer servidor HTTP estático
python -m http.server 3000
# Ou usar extensão Live Server do VS Code
```

Não há build, lint ou testes configurados - é vanilla JS servido estaticamente.

## Arquitetura

### Estrutura Principal
```
chat-simples-quiz/
├── html/                      # Páginas HTML
│   ├── new.html               # Chat principal (página default)
│   ├── quiz.html              # Interface de Quiz interativo
│   ├── config.html            # Configuração de RAG
│   ├── search.html            # Teste de busca RAG
│   ├── documents_rag.html     # Gerenciador de documentos
│   ├── session-viewer.html    # Visualizador de sessões
│   └── audit.html             # Dashboard de auditoria
├── js/                        # Módulos JavaScript
│   ├── app.js                 # ClaudeChatApp - classe principal (core)
│   ├── autosave.js            # Autosave local (10s interval)
│   ├── debug.js               # Debug panel (ativar com localStorage DEBUG=true)
│   ├── debug-visual.js        # Overlay visual em tempo real
│   ├── metrics.js             # Performance metrics e custos
│   ├── tool-indicator.js      # Indicador de ferramentas em uso
│   ├── search.js              # Busca dentro de conversas
│   ├── shortcuts.js           # Atalhos de teclado
│   ├── notifications.js       # Notificações desktop
│   └── templates.js           # Templates de prompts
└── css/
    └── style.css              # Estilos unificados com tema dark/light
```

### Fluxo de Dados
1. User Input → `sendMessage()` com AbortController
2. POST `/chat` para backend (headers: Content-Type, X-API-Key)
3. Backend processa com Claude Agent + RAG + Tool calls
4. `handleServerMessage()` processa eventos: text_chunk, thinking, tool_start/result
5. Renderização: Markdown (marked.js) + Syntax highlighting (hljs) + RAG citations
6. Persistência: localStorage + backend via sessão

### Classe Principal: ClaudeChatApp (`app.js`)
```javascript
// Métodos principais
sendMessage()               // Envia mensagem para Claude
handleServerMessage()       // Processa eventos do backend
appendToCurrentMessage()    // Streaming de resposta
finalizeMessage()           // Finaliza resposta
handleToolEvent()           // Processa tool calls
renderMarkdownSafe()        // Markdown seguro com sanitização
saveLocalHistory()          // Persiste em localStorage
```

### Armazenamento Local (localStorage keys)
- `claude_chat_history_v1` - Histórico de mensagens
- `claude_chat_theme` - Tema (light/dark)
- `chat_api_key` - API Key do backend
- `claude_chat_conversations` - Autosave de conversas

## API Backend Consumida

```
GET  /                    # Health check
POST /chat                # Enviar mensagem
GET  /model               # Modelo ativo
GET  /sessions            # Listar sessões
GET  /sessions/{id}       # Detalhe da sessão
```

Headers: `Content-Type: application/json`, `X-API-Key: <api_key>`

## Debug e Desenvolvimento

```javascript
// Ativar debug panel
localStorage.setItem('DEBUG', 'true');
// Reload página - aparece panel com 4 tabs: Logs, Métricas, Network, Performance

// Log programático
window.debugVisual?.log('info', 'Mensagem');
window.debugVisual?.log('error', 'Erro', { detalhes });
```

### Atalhos de Teclado
- `Escape` - Limpar input
- `Ctrl+K` - Templates
- `Ctrl+/` - Ajuda
- `Ctrl+E` - Exportar
- `Ctrl+Shift+C` - Limpar chat

## Padrões de Código

### Segurança XSS
```javascript
escapeHtml()           // Text → safe HTML
sanitizeHtml()         // HTML → safe HTML (remove scripts)
renderMarkdownSafe()   // Markdown seguro com sanitização
```

### Cancelamento de Requisições
```javascript
currentAbortController = new AbortController();
// Para cancelar:
currentAbortController.abort();
```

### Tratamento de Erros
```javascript
try {
    // Operação
} catch (err) {
    window.debugVisual?.log('error', '❌ Erro', err);
    this.showError(err.message);
}
```

## Dependências Externas (CDN)

- **marked.js** - Renderização Markdown
- **highlight.js** - Syntax highlighting

## Modelos Suportados

- Haiku 4.5 ⚡ (rápido)
- Sonnet 4.5 🎯 (balanceado)
- Opus 4.5 🧠 (avançado)

Seletor via dropdown com sincronização de status.
