# 🎨 Frontend - Nutri A.I

## Descrição

Pasta contendo toda a interface web da aplicação Nutri A.I, desenvolvida em HTML, CSS e JavaScript puro.

## 📁 Estrutura

```
frontend/
├── public/
│   ├── index.html          # Página inicial
│   ├── form.html           # Formulário de coleta de dados
│   ├── result.html         # Página de resultados
│   ├── instrucao.html      # Instruções de uso
│   ├── css/
│   │   ├── style.css       # Estilos principais
│   │   ├── resultado.css   # Estilos da página de resultados
│   │   └── images/         # Imagens (logo, ícones, etc)
│   └── js/
│       ├── script.js       # Lógica do formulário e comunicação com backend
│       ├── result.js       # Lógica da página de resultados
│       └── sensor.js       # Integração com sensores
└── README.md              # Este arquivo
```

## 🚀 Como Executar

### Opção 1: Servidor Python (Recomendado para Desenvolvimento)

```bash
cd frontend/public
python -m http.server 3000
```

Acesse em seu navegador: **http://localhost:3000**

### Opção 2: http-server (Node.js)

```bash
npm install -g http-server
cd frontend/public
http-server -p 3000
```

### Opção 3: Nginx/Apache (Produção)

Configure seu servidor web para servir os arquivos da pasta `public/`.

Exemplo para Nginx:
```nginx
server {
    listen 80;
    server_name seu-dominio.com;

    location / {
        root /caminho/para/frontend/public;
        try_files $uri $uri/ /index.html;
    }
}
```

## 🔗 Comunicação com Backend

O frontend faz requisições HTTP para a API do backend em:

```
http://localhost:8080/api/v1/diagnose/run-analysis
```

**Arquivo responsável:** `js/script.js`

Se você alterar a porta ou domínio do backend, atualize a URL em `js/script.js`.

## 🛠️ Dependências

- Navegador moderno com suporte a:
  - Fetch API
  - FormData
  - Canvas API (para captura de câmera)
  - LocalStorage

Nenhuma biblioteca externa é necessária. O código usa JavaScript vanilla.

## 📝 Páginas

### 1. **index.html** - Página Inicial
- Apresenta o aplicativo
- Links para iniciar avaliação ou ver instruções

### 2. **form.html** - Formulário
- Coleta dados do paciente (nome, idade, gênero)
- Captura foto da câmera
- Coleta peso e altura (via sensores)
- Envia dados para o backend analisar

### 3. **result.html** - Resultados
- Exibe diagnóstico nutricional
- Mostra histórico de análises
- Permite nova coleta ou retorno ao início

### 4. **instrucao.html** - Instruções
- Orienta o usuário sobre como usar o aplicativo

## 🔧 Variáveis de Ambiente

Configure a URL do backend editando em `js/script.js`:

```javascript
const BACKEND_URL = 'http://localhost:8080'; // Altere conforme necessário
```

## 🐛 Troubleshooting

### Erro: "Falha na conexão com o servidor"
- Verifique se o backend está rodando em `http://localhost:8080`
- Verifique a URL em `js/script.js`
- Verifique se CORS está configurado no backend

### Erro: "Câmera não está acessível"
- Verifique permissões do navegador
- Use HTTPS em produção (câmera requer contexto seguro)

### Arquivo CSS/JS não carrega
- Verifique os caminhos relativos nos arquivos HTML
- Certifique-se de que o servidor está servindo os arquivos estáticos corretamente

