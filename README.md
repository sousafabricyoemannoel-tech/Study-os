# STUDY OS — versão inicial

PWA de organização acadêmica, com interface responsiva e armazenamento local.

## Executar localmente

O modo mais simples é abrir `index.html` no navegador. Para testar instalação PWA e Service Worker, sirva a pasta por HTTP/HTTPS (por exemplo, com um servidor local de desenvolvimento). O Service Worker não funciona em `file://`.

## Funcionalidades implementadas
- Dashboard acadêmico
- Cadastro de disciplinas
- Planejamento e tarefas
- Flashcards manuais
- Biblioteca com metadados e anexos locais (limite inicial de 8 MB por arquivo)
- Notas e simulados
- Cursos, módulos/aulas e progresso
- Temporizador de foco e registro de sessões
- Relatórios básicos
- Exportação e importação de backup JSON
- Manifest e Service Worker para instalação/cache do shell

## Limitações desta fundação
- Os dados ficam em `localStorage`; a sincronização em nuvem ainda não foi conectada.
- Para produção, migrar dados e anexos para IndexedDB e implementar autenticação, API e sincronização com resolução de conflitos.
- O timer é uma primeira implementação de foco; a duração da sessão precisa ser validada e refinada antes de uso como métrica oficial.
