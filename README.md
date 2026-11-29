# Manual do Avalis

Fonte do manual do usuário do Avalis (plugin `local_avalis` do Moodle). Publicado em
https://docs.avalis.v3rtech.com.br pelo serviço de manuais do truenas-v3rtech (motor Starlight),
que lê este repositório a cada 2 minutos. Não há GitHub Pages.

- `conteudo/`: páginas em Markdown (o caminho do arquivo é o endereço).
- `produto.config.json`: identidade, papéis, temas e busca.
- `publico/`: arquivos servidos como estão (capturas de tela em `assets/img/`).
- `redirecionamentos.json`, `urls-antigas.txt`, `testes/busca.json`: apoio aos testes do modelo.

Publicar: faça commit no `main`, `git push` e rode `tools/manuais.sh publicar avalis`
(no repositório `v3rtech-scripts`). Detalhes: `v3rtech-infra/docs/v3rtech-manuais.md`.
