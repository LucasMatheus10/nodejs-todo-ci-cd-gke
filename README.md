# Projeto Devops - UND3

**Alunos:** Pedro Arthur Magalhães Alecrim e Lucas Matheus Matias da Silva
---

## Sobre o projeto

Este repositório contém um projeto de uma lista de tarefas simples usando Node.js. O foco principal é a implementação de um pipeline completo de Integração e Entrega Contínua (CI/CD) utilizando GitLab CI, que automatiza os testes, a construção de imagens Docker e o deploy da aplicação em um cluster Google Kubernetes Engine (GKE). Dessa forma, entregamos Aplicação em pleno funcionamento e com acesso seguro por Certificado SSL.

* **Segue o Link de acesso a aplicação**: https://lucas-pedro-devops-und3.duckdns.org/


---

## Visão Geral da Pipeline

A pipeline de CI/CD é definida no arquivo `.gitlab-ci.yml` e é composta por quatro **stages** (etapas) principais:

1.  **`test`**: Responsável por instalar as dependências do projeto e executar os testes unitários/de integração.
2.  **`build`**: Constrói a imagem Docker da aplicação após a etapa de teste ser concluída com sucesso.
3.  **`push`**: Envia a imagem Docker construída para o GitLab Container Registry.
4. **`deploy`**: Utiliza a imagem da aplicação e provisiona um Cluster em Nuvem via GKE para disponibiliza-la

### Variáveis

A pipeline utiliza as seguintes variáveis:

* **`IMAGE_NAME`**: Define o nome base da imagem Docker (ex: `registry.gitlab.com/pedroalec-group/devops-u2`).
* **`IMAGE_TAG`**: Define a tag da imagem Docker que será construída e enviada, usando o commit SHA curto para identificação única (ex: `$IMAGE_NAME:$CI_COMMIT_SHORT_SHA`).
* **`IMAGE_LATEST`**: Define a tag `latest` para a imagem, facilitando o acesso à versão mais recente (ex: `$IMAGE_NAME:latest`).
* **`GKE_ZONE`**: Define a zona do Cluster
* **`GKE_CLUSTER_NAME`**: Define nome do Cluster
* **`DEPLOYMENT_NAME`**: Define o nome do deploy

    
    
   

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


### 4. Stage: `deploy`

* **Propósito**: Entregar a aplicação utilizando Kubernetes na Cloud.
* **Configuração Utilizada**: Utiliza das variavéis locais para autenticar no cluster e realizar aplicação do arquivo `deployment.yml`.
    * `image: google/cloud-sdk:latest`: Aqui definimos a imagem do gcloud.
*    * Relizamos uma autenticação no GKE Pré-Deploy:  
    - echo $GCLOUD_SERVICE_KEY | base64 -d > ${HOME}/gcloud-service-key.json
    - gcloud auth activate-service-account --key-file ${HOME}/gcloud-service-key.json
    - gcloud config set project $GCP_PROJECT_ID
    - gcloud config set compute/zone $GKE_ZONE
    - gcloud container clusters get-credentials $GKE_CLUSTER_NAME --GKE_ZONE --project $GCP_PROJECT_ID

*    * E por fim aplicamos o cluster utilizando as configurações do `Deployment.yml` através do comando a seguir:
    - kubectl apply -f ./k8s
    - kubectl rollout restart deployment $DEPLOYMENT_NAME

---

## Configuração do Cluster

### `Deployment.yml`
* **Kind**: Deployment: Garante que um número específico de réplicas (cópias) da nossa aplicação esteja sempre a rodar. Se um pod falhar, o Deployment cria um novo.
* **Replicas**: 2
* **Template**: image: Aponta para a imagem Docker da nossa aplicação no GitLab Container Registry.

ports: Define a porta em que a nossa aplicação Node.js escuta dentro do contêiner.
* **Probes**: livenessProbe: Verifica se a aplicação está "viva". Se falhar, o Kubernetes reinicia o contêiner.

readinessProbe: Verifica se a aplicação está pronta para receber tráfego. Se falhar, o Kubernetes para de enviar requisições para este pod até que ele se recupere.

### `Service.yml`
Este arquivo cria uma camada de abstração e um ponto de acesso estável para os nossos pods.
* **Kind**: Service: Definindo um serviço na rede
* **Ports**: Utilizamos o protocolo TCP apontando da porta 80 para a 3000, mas apenas dentro do cluster por utilizarmos o `ClusterIP`.


### `Ingress.yml`
Este é o arquivo mais importante para expor a nossa aplicação ao mundo de forma segura 

* **Kind**: Ingress: Para definirmos regras para trafego HTTP e HTTPS
* **Annotations**: Informamos ao cluster que o controlador do Ingress será o `NGINX Ingress Controller` e ao `cert-manager` para utilizar um certificado SSL.
* **Spec**: Informamos o dominio do nosso site e a porta do nginx.


### `Cluster-issuer.yml`
Este arquivo é onde utilizamos o LetsEncrypt para gerar nosso certificado SSl. Acabamos passando por alguns problemas e tivemos que mexer em algumas configurações Default do Cert-Manager e por isso também temos os seguintes arquivos de configuração de certificado no projeto:

* **`Cert-manager-lease-binding.yml`**
* **`Cert-manager-lease-role.yml`**
* **`Backend-config.yml`**


## Como rodar

Anteriormente Rodavamos este projeto desta forma:
* Com o docker instalado, para rodar a aplicação basta executar o seguinte comando no seu terminal: `docker run --name devops -dp 3000:3000 registry.gitlab.com/pedroalec-group/devops-u2:latest` 
*  Podendo ser acessado colando o seguinte endereço no navegador: `http://localhost:3000/`

Atualmente, com o Pipeline CI/CD automatizado e utilização de Cluster em Cloud. Não se faz necessário rodar o projeto para ter acesso. 
* Basta apenas acessar a aplicação disponivel em: **https://lucas-pedro-devops-und3.duckdns.org/**
 

 