# Biblioteca da Meia-Noite — PWA inicial

## O que já funciona nesta versão
- Cadastro de obras em vários formatos.
- Capa por upload de imagem ou URL.
- Progresso e status de leitura.
- Cronômetro com tempo real decorrido, pausa e retomada.
- Salvamento manual de sessões com páginas/capítulos e anotações.
- Histórico e estatísticas básicas.
- Exportação/importação de backup JSON.
- Manifesto PWA, ícones e service worker para instalação/offline.

## Como testar
Abra `index.html` para testar as funções básicas. O navegador pode limitar instalação e service worker em `file://`.
Para testar como PWA, hospede toda a pasta em um endereço HTTPS (por exemplo, um serviço de hospedagem estática) e abra o endereço no Chrome do Android.

No Samsung/Chrome: menu ⋮ → Instalar app (ou Adicionar à tela inicial).

## Ainda não conectado
Google Login/Drive, sincronização entre dispositivos e sincronização bidirecional com Notion não estão ativos. Eles exigem OAuth, backend seguro, autorização do usuário e configuração das bases do Notion. Não coloque tokens, senhas ou segredos neste projeto estático.

## Próximas etapas técnicas
1. Hospedar em HTTPS e validar instalação no Galaxy A35.
2. Criar backend e autenticação Google.
3. Implementar backup automático no Drive e sincronização entre dispositivos.
4. Conectar Notion com sincronização bidirecional, IDs estáveis e resolução de conflitos.
5. Adicionar gestão de conta e isolamento de dados antes de abrir a versão multiusuário.
