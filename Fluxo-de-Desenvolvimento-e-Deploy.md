# Fluxo de Desenvolvimento e Deploy

Aqui está descrito todo o fluxo de desenvolvimento e integração contínua, baseado na [estrutura de versionamento do Git (Padrão Nvie)](https://nvie.com/posts/a-successful-git-branching-model/).

## Branches

* **develop**: A develop deve sempre conter o código mais atual, onde as branchs de features serão ramificadas tendo ela como base. É o local adequado para resolver os problemas de conflitos entre *commits*. Além disso é a branch do [ambiente de validação](https://staging.parlametria.org).

* **master**: A master irá contér todo código já testado, versionado que será entregue como base à *branch* develop. É basicamente o código do [ambiente de produção](https://parlametria.org).

### Branches Principais
![Branches Principais](https://nvie.com/img/main-branches@2x.png)

### Feature branches
![Feature branches](https://nvie.com/img/fb@2x.png)

## Integração Contínua
A integração contínua desse projeto é gerenciada pelo [Netlify](https://app.netlify.com/). A partir do momento em que entra um **Pull Request** nos branches `develop` e `master` são atualizados os ambientes de validação e produção, respectivamente.