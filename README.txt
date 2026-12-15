BIBLIOTECA DA MEIA-NOITE 2.0 — PROTÓTIPO PWA

COMO PUBLICAR
1. Faça backup dos dados da versão atual antes de substituir arquivos.
2. Extraia este ZIP.
3. No repositório GitHub Pages, envie/substitua index.html, manifest.webmanifest, sw.js e a pasta icons.
4. Mantenha todos esses arquivos na raiz do repositório, com a pasta icons dentro dela.
5. Aguarde o GitHub Pages publicar e atualize o app no Chrome. Se aparecer conteúdo antigo, feche e reabra o app após a atualização do Service Worker.

DADOS E PRIVACIDADE
- Esta versão guarda dados no armazenamento local do navegador.
- O app tenta continuar lendo os registros antigos armazenados na chave bdmn_v1.
- Exporte um backup JSON antes de atualizar e guarde-o em local seguro.
- Limpar os dados do navegador pode apagar registros locais.
- Perfil nesta versão é local e não representa uma conta autenticada.
- Login Google, Google Drive, sincronização entre dispositivos, Notion e contas multiusuário NÃO estão conectados. Precisam de backend, autenticação e configuração segura.
- Pesquisa/importação automática de dados de obras não é universal; a interface orienta a busca externa e revisão manual.
- Lembretes são preferências locais; notificações push em segundo plano precisam de servidor.

FUNCIONALIDADES IMPLEMENTADAS NO PROTÓTIPO
- Painel inicial e metas locais.
- Estante separada do cadastro, com pesquisa, filtros e modos grade/lista.
- Páginas individuais com detalhes, diário, citações, galeria e histórico.
- Cadastro por formato, com campos variáveis e plataformas editáveis por texto (inclui Comikey).
- Status Em lançamento, último capítulo publicado/lido e duplicação independente.
- Coleção separada da estante.
- Leituras concluídas por ano e retrospectiva anual.
- Cronômetro e salvamento manual de sessões.
- Estatísticas e conquistas demonstrativas baseadas nos registros locais.
- Perfil local com foto/capa, temas e preferências.
- Exportação/importação JSON.
