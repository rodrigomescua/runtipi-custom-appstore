<!-- Logo: https://cdn.jsdelivr.net/gh/selfhst/icons/png/holyarrs.png -->
HolyArrs reúne em uma única aplicação o gerenciamento de filmes, séries e músicas, substituindo fluxos que normalmente usam Sonarr, Radarr e Prowlarr.

**Para imports por hardlink sem duplicar os arquivos**, configure o downloader para montar exatamente o mesmo diretório `${ROOT_FOLDER_HOST}/media` como `/data`. Use essa estrutura dentro do volume:

```text
/data/
├── downloads/
│   ├── torrents/
│   └── usenet/
└── media/
    ├── movies/
    ├── tv/
    └── music/
```

Configure os diretórios de biblioteca no HolyArrs como `/data/media/movies`, `/data/media/tv` e `/data/media/music`. O caminho de downloads do downloader deve ficar sob `/data/downloads` e ser acessível pelo HolyArrs pelo mesmo caminho.

Hardlinks funcionam apenas quando origem e biblioteca estão no mesmo sistema de arquivos. Compartilhamentos, datasets ou discos diferentes podem fazer o HolyArrs copiar os arquivos. Para torrents, o hardlink permite manter o arquivo original disponível para seed.
