# Projeto Devops - UND2

**Alunos:** Pedro Arthur Magalhães Alecrim e Lucas Matheus Matias da Silvagi
---

## Sobre o projeto

Este repositório contém um projeto de uma aplicação de uma lista de tarefas simples usando Node.js, integrando uma pipeline de Integração Contínua/Entrega Contínua (CI/CD) configurada no GitLab, juntamente com um `Dockerfile` para empacotar a aplicação em uma imagem Docker e disponibilizá-la para uso público após etapas de teste e construção.

---

## Visão Geral da Pipeline

A pipeline de CI/CD é definida no arquivo `.gitlab-ci.yml` e é composta por três **stages** (etapas) principais:

1.  **`test`**: Responsável por instalar as dependências do projeto e executar os testes unitários/de integração.
2.  **`build`**: Constrói a imagem Docker da aplicação após a etapa de teste ser concluída com sucesso.
3.  **`push`**: Envia a imagem Docker construída para o GitLab Container Registry.

### Variáveis

A pipeline utiliza as seguintes variáveis:

* **`IMAGE_NAME`**: Define o nome base da imagem Docker (ex: `registry.gitlab.com/pedroalec-group/devops-u2`).
* **`IMAGE_TAG`**: Define a tag da imagem Docker que será construída e enviada, usando o commit SHA curto para identificação única (ex: `$IMAGE_NAME:$CI_COMMIT_SHORT_SHA`).
* **`IMAGE_LATEST`**: Define a tag `latest` para a imagem, facilitando o acesso à versão mais recente (ex: `$IMAGE_NAME:latest`).

---

## Detalhamento das Stages

### 1. Stage: `test`

* **Propósito**: Garantir a qualidade do código através da execução de testes.
* **Imagem Utilizada**: `node:20` - Uma imagem Docker base com Node.js na versão 20, adequada para projetos Node.js.
* **Comandos Executados**:
    * `yarn install`: Instala todas as dependências do projeto definidas no `package.json`.
    * `yarn test`: Executa os scripts de teste configurados no projeto. Se algum teste falhar, esta etapa falhará e a pipeline será interrompida.

### 2. Stage: `build`

* **Propósito**: Construir a imagem Docker da aplicação.
* **Imagem Utilizada**: `docker:24.0.5` - Uma imagem que contém o cliente Docker CLI.
* **Serviços**: `docker:24.0.5-dind` (Docker-in-Docker) - Este serviço é essencial para que o Docker possa ser executado dentro do ambiente do job, permitindo a construção e manipulação de imagens Docker.
* **Variáveis Específicas do Job**:
    * `DOCKER_HOST: tcp://docker:2375/`: Especifica o host do daemon Docker dentro do contêiner de serviço dind.
    * `DOCKER_TLS_CERTDIR: ""`: Desabilita o TLS para o Docker, comum em ambientes Docker-in-Docker para simplificar a configuração.
* **Comandos Executados**:
    * `docker build -t $IMAGE_TAG .`: Constrói a imagem Docker. O `-t $IMAGE_TAG` taggeia a imagem com o nome e a tag definidos pela variável `IMAGE_TAG` (que inclui o commit SHA). O `.` indica que o `Dockerfile` está no diretório atual.
    * `docker tag $IMAGE_TAG $IMAGE_LATEST`: Cria uma tag adicional `latest` para a imagem recém-construída, garantindo que a versão mais recente seja sempre acessível por uma tag estável.
* **Condições de Execução**:
    * `dependencies: - test`: Este job só iniciará após a conclusão bem-sucedida do job `test`.

### 3. Stage: `push`

* **Propósito**: Publicar a imagem Docker construída no GitLab Container Registry.
* **Imagem Utilizada**: `docker:24.0.5` - Uma imagem que contém o cliente Docker CLI.
* **Serviços**: `docker:24.0.5-dind` (Docker-in-Docker) - Permite a manipulação de imagens Docker.
* **Variáveis Específicas do Job**:
    * `DOCKER_HOST: tcp://docker:2375/`: Especifica o host do daemon Docker dentro do contêiner de serviço dind.
    * `DOCKER_TLS_CERTDIR: ""`: Desabilita o TLS para o Docker.
* **Comandos Executados**:
    * `set -e`: Garante que o script saia imediatamente se qualquer comando falhar.
    * `echo "🔨 Fazendo build da imagem..."`: Mensagem informativa.
    * `docker build -t $IMAGE_TAG .`: Realiza o build da imagem novamente para garantir que a imagem está disponível para o push. Embora a imagem já tenha sido construída na etapa `build`, essa linha aqui assegura que a imagem exista no ambiente atual do job `push`.
    * `echo "🔐 Logando no registry GitLab..."`: Mensagem informativa.
    * `echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin registry.gitlab.com`: Realiza o login no GitLab Container Registry usando as variáveis de ambiente pré-definidas pelo GitLab (`CI_REGISTRY_USER` e `CI_REGISTRY_PASSWORD`). O login é feito de forma segura passando a senha via `stdin`.
    * `echo "📤 Enviando imagem $IMAGE_TAG para o container registry..."`: Mensagem informativa.
    * `docker push $IMAGE_TAG`: Envia (faz o push) a imagem taggeada com o commit SHA para o GitLab Container Registry.
    * `docker push $IMAGE_LATEST`: Envia (faz o push) a imagem taggeada como `latest` para o GitLab Container Registry.
* **Condições de Execução**:
    * `only: - main` e `only: - tags`: Este job só será executado quando houver um push ou merge request para a branch **`main`** ou para alguma versão em que foi utilizada uma **`tag`**.
    * `dependencies: - build`: Este job só iniciará após a conclusão bem-sucedida do job `build`.

---

## Como rodar

* Com o docker instalado, para rodar a aplicação basta executar o seguinte comando no seu terminal: `docker run --name devops -dp 3000:3000 registry.gitlab.com/pedroalec-group/devops-u2:latest` 
*  Podendo ser acessado colando o seguinte endereço no navegador: `http://localhost:3000/`

 