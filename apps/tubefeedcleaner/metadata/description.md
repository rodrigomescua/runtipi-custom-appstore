# YouTube Feed Cleaner

Automatiza a limpeza do feed de inscrições do YouTube por palavras e frases, com painel web para configurar regras e acompanhar o histórico. O serviço mantém o estado e o perfil autenticado do navegador em volumes persistentes.

## Atualização de instalações existentes

Para preservar a sessão do YouTube, pare o app antes de atualizar. Na pasta de dados do app no host, copie `data/chrome/cleaner-profile` para `data/cleaner-profile`, preservando permissões e mantendo a pasta antiga como backup. Se o destino já existir, confira o conteúdo antes de copiar. Depois, atualize e inicie o app.

## Segurança

O painel não tem autenticação própria e permite controlar a conta do YouTube conectada. Mantenha o app em uma rede confiável e proteja o acesso por um proxy autenticado antes de disponibilizá-lo remotamente.

<!-- Logo source: https://cdn.jsdelivr.net/gh/selfhst/icons@main/png/youtube.png (selfh.st/icons, YouTube) -->
