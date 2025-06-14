
# Projeto Devops - UND2
Alunos: 
Pedro Arthur Magalhães Alecrim e Lucas Matheus Matias da Silva

# Sobre o projeto

Este repositório contém um projeto de uma aplicação de uma lista de tarefas simples usando node.js, integrando uma pipeline de Integração Contínua/Entrega Contínua (CI/CD) configurada no GitLab, juntamente com um `Dockerfile` para empacotar a aplicação em uma imagem Docker e disponibiliza-la para uso público após etapas de teste.

## Visão Geral da Pipeline

A pipeline de CI/CD é definida no arquivo `.gitlab-ci.yml` e é composta por duas **stages** (etapas) principais:

1.  **`test`**: Responsável por instalar as dependências do projeto e executar os testes unitários/de integração.
2.  **`build_and_push`**: Após a etapa de teste ser concluída com sucesso, esta etapa constrói a imagem Docker da aplicação e a envia para o GitLab Container Registry.

### Variáveis

A pipeline utiliza a seguinte variável:

* **`IMAGE_TAG`**: Define a tag completa da imagem Docker que será construída e enviada para o registry. Por padrão, está configurada como `registry.gitlab.com/pedroalec-group/devops-u2:latest`.

---

## Detalhamento das Stages

### 1. Stage: `test`

* **Propósito**: Garantir a qualidade do código através da execução de testes.
* **Imagem Utilizada**: `node:20` - Uma imagem Docker base com Node.js na versão 20, adequada para projetos Node.js.
* **Comandos Executados**:
    * `yarn install`: Instala todas as dependências do projeto definidas no `package.json`.
    * `yarn test`: Executa os scripts de teste configurados no projeto. Se algum teste falhar, esta etapa falhará e a pipeline será interrompida.

### 2. Stage: `build_and_push`

* **Propósito**: Construir a imagem Docker da aplicação e publicá-la no GitLab Container Registry.
* **Imagem Utilizada**: `docker:24.0.5` - Uma imagem que contém o cliente Docker CLI.
* **Serviços**: `docker:24.0.5-dind` (Docker-in-Docker) - Este serviço é essencial para que o Docker possa ser executado dentro do ambiente do job, permitindo a construção e manipulação de imagens Docker.
* **Comandos Executados**:
    * `docker build -t $IMAGE_TAG .`: Constrói a imagem Docker. O `-t $IMAGE_TAG` taggeia a imagem com o nome e a tag definidos na variável `IMAGE_TAG`. O `.` indica que o `Dockerfile` está no diretório atual.
    * `echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin registry.gitlab.com`: Realiza o login no GitLab Container Registry usando as variáveis de ambiente pré-definidas pelo GitLab (`CI_REGISTRY_USER` e `CI_REGISTRY_PASSWORD`). O login é feito de forma segura passando a senha via `stdin`.
    * `docker push $IMAGE_TAG`: Envia (faz o push) a imagem construída para o GitLab Container Registry.
* **Condições de Execução**:
    * `only: - main`: Este job só será executado quando houver um push ou merge request para a branch **`main`**.
    * `dependencies: - test`: Este job só iniciará após a conclusão bem-sucedida do job `test`.

---
## Como rodar

* Com o docker instalado, para rodar a aplicação basta executar o seguinte comando no seu terminal: `docker run --name devops -dp 3000:3000 registry.gitlab.com/pedroalec-group/devops-u2:latest` 
*  Podendo ser acessado colando o seguinte endereço no navegador: `http://localhost:3000/`

 