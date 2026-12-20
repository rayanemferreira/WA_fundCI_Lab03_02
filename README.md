# WebAcademy - Laboratório 03 - Exercício 02

Projeto Node.js/Express containerizado com Docker e pipeline no GitHub Actions para build e publicação da imagem de container.

## Execução local

```bash
npm install
npm start
```

A aplicação responde em `http://localhost:3000` com a mensagem `Bem vindos ao WebAcademy!!`.

## Docker

```bash
docker build . --tag web_app
docker run -it -p 3000:3000 web_app
```

## Pipeline

O workflow `.github/workflows/docker_build.yml` executa a cada `push`:

1. Checkout do código;
2. configuração do Docker Buildx;
3. login no registro de containers;
4. build e push da imagem `webacademy:latest`;
5. job de deploy simulado.

### Observação sobre o registro de imagens

O roteiro do laboratório utiliza o Docker Hub. Como não havia conta/token do Docker Hub disponível, o registro utilizado foi o GitHub Container Registry (GHCR), com autenticação pelo `GITHUB_TOKEN` nativo do GitHub Actions e permissão `packages: write`. O fluxo de build e publicação da imagem permanece o mesmo; a imagem é publicada em `ghcr.io/rayanemferreira/webacademy:latest`.
