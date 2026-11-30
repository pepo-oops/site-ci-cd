# Meu primeiro projeto CI/CD

Página HTML simples publicada automaticamente pelo GitHub Actions no GitHub Pages.

## Pipeline

- CI: executada em push para `main` e em pull requests para `main`.
- Validação: verifica se `index.html` existe.
- CD: após push na `main`, e somente se a CI passar, publica o site no GitHub Pages.

## Configuração necessária

No GitHub, abra Settings > Pages e escolha **GitHub Actions** como Build and deployment source.

Depois, faça push para a branch `main`. Acompanhe a execução na aba Actions.
