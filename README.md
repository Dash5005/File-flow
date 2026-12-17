# File-flow

File-flow e um projeto que visa ajudar pessoas que lidam com muitos arquivos, e precisam gerenciar estes de forma rápida. Este projeto Roda 100% no navegador: nenhum arquivo sai do computador, não acessa nenhuma pastas principal e funciona de maneira offline.

Ferramenta local para fazer **backup** e **organizar** os arquivos de uma pasta antes de formatar ou reinstalar uma máquina. Roda 100% no navegador: nenhum arquivo sai do computador e funciona offline.

## O que faz

Uma varredura alimenta dois modos:

- **Backup:** gera um `.zip` com os arquivos agrupados por categoria (documentos, imagens, vídeos, músicas e código). Você desmarca o que não quer incluir.
- **Organizar em pastas:** você monta uma estrutura (pasta → subpasta), define o destino de cada arquivo ou de um lote e exporta:
  - um **`.zip` organizado**, ou
  - um **script Python** que move os arquivos de verdade no disco, com opção de desfazer (`--undo`).

Ignora automaticamente `node_modules`, `.git`, `AppData`, pastas de sistema, arquivos ocultos e temporários.

## Como usar

Precisa de Python 3 e de um navegador Chrome ou Edge (Firefox e Safari funcionam pelo seletor alternativo).

```bash
python start.py
```

Abre `http://127.0.0.1:5173`. No Windows, também dá para dar duplo clique em `start.bat`.
Opções: `--port 8080` e `--no-browser`.

1. Clique em **Escolher pasta do usuário**.
2. Escolha **Backup** ou **Organizar em pastas**.
3. Gere o `.zip` (vai para Downloads) ou baixe o script.

Para usar o script, salve `fileflow_organize.py` dentro da pasta a organizar e rode:

```bash
python fileflow_organize.py          # pede confirmação antes de mover
python fileflow_organize.py --undo   # devolve tudo ao lugar original
```

O script só roda dentro de uma subpasta do seu usuário, nunca sobrescreve arquivos e grava um manifesto `.fileflow_undo.json`.

## Estrutura

```
index.html        casca da interface
start.py          servidor local (biblioteca padrão)
css/              estilos e tema claro/escuro
js/
  main.js         orquestra: varredura → modo → arquivo gerado
  config.js       categorias, extensões e listas de bloqueio
  scanner.js      varredura da pasta
  organize.js     estrutura de pastas e destinos
  zip.js          montagem e download dos .zip
  python-script.js  gerador do script Python
  ui/             abas, lista de backup e árvore de pastas
vendor/           JSZip 3.10.1 (local, para rodar offline)
```

## Tecnologias

HTML, CSS e JavaScript puro (módulos ES), File System Access API, JSZip e Python 3. Sem framework, sem `npm install`, sem build.