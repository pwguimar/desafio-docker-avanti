# Desafio Docker: Gerador de Saudações (Bootcamp DevOps – Atlântico Avanti)

Este repositório contém a solução completa para o desafio do módulo de Docker do Bootcamp Atlântico Avanti. O objetivo principal foi a construção de imagens Docker otimizadas, sua publicação no Docker Hub e a orquestração de uma arquitetura de microsserviços utilizando Docker Compose.

## 📋 Contexto do Desafio

A aplicação "Gerador de Saudações" é composta por três componentes que trabalham de forma integrada para fornecer uma experiência dinâmica ao usuário:

1.  **Frontend (Página Principal):** Uma interface HTML simples que consome as APIs dos microsserviços.
2.  **Microsserviço de Pessoas Aleatórias:** Responsável por sortear e gerenciar nomes de pessoas de forma aleatória.
3.  **Microsserviço de Saudações Aleatórias:** Responsável por sortear e gerenciar frases de saudações de forma aleatória.

A missão incluiu as seguintes etapas:

*   Criação de Dockerfiles otimizados para cada componente.
*   Build das imagens Docker.
*   Publicação das imagens no Docker Hub.
*   Orquestração completa da arquitetura de microsserviços utilizando Docker Compose.

## 🏗️ Arquitetura e Tecnologias

A aplicação segue uma arquitetura de microsserviços, onde cada componente é encapsulado em um contêiner Docker e todos se comunicam através de uma rede Docker interna.

### 🔧 Tecnologias Utilizadas

| Componente                 | Tecnologia           | Descrição                                         |
| :------------------------- | :------------------- | :------------------------------------------------ |
| Frontend                   | Nginx (Alpine)       | Servidor web para servir os arquivos estáticos HTML, CSS e JS. |
| MS Pessoas Aleatórias      | Python (FastAPI)     | API REST para gerenciamento e sorteio de nomes, utilizando SQLite como banco de dados. |
| MS Saudações Aleatórias    | Go (Gin Framework)   | API REST para gerenciamento e sorteio de saudações, utilizando SQLite como banco de dados. |
| Orquestração               | Docker Compose       | Ferramenta para definir e executar aplicações Docker multi-contêineres. |
| Repositório de Imagens     | Docker Hub           | Plataforma para armazenar e compartilhar as imagens Docker construídas. |

## 📌 Descrição dos Diretórios

*   `ms-pessoas-aleatorias/`: Contém o código-fonte da aplicação Python (FastAPI) e seu `Dockerfile`.
*   `ms-saudacoes-aleatorias/`: Contém o código-fonte da aplicação Go (Gin) e seu `Dockerfile`.
*   `site-gerador-saudacoes/`: Contém os arquivos estáticos do frontend (HTML, CSS, JS) e seu `Dockerfile`.
*   `docker-compose.yaml`: O arquivo de configuração para orquestrar todos os serviços da aplicação.

## ⚙️ Pré-requisitos

Para executar este projeto, você precisará ter instalado em sua máquina:

*   [Docker Desktop](https://www.docker.com/products/docker-desktop/) (inclui Docker Engine e Docker Compose)
*   Uma conta no [Docker Hub](https://hub.docker.com/) (para as imagens publicadas)

## 🚀 Passo a Passo para Execução

Siga os passos abaixo para subir a aplicação localmente:

1.  **Clone o Repositório:**
    ```bash
    git clone <URL_DO_SEU_REPOSITORIO_GITHUB>
    cd desafio-docker-avanti
    ```

2.  **Limpe o Ambiente Docker (Opcional, mas recomendado para garantir que as imagens sejam puxadas do Docker Hub):**
    Este comando remove todos os contêineres, imagens, volumes e redes não utilizados.
    ```bash
    sudo docker system prune -a --volumes
    ```

3.  **Inicie a Aplicação com Docker Compose:**
    Navegue até a pasta raiz do projeto (onde se encontra o `docker-compose.yaml`) e execute:
    ```bash
    sudo docker compose up -d
    ```
    Este comando fará o download das imagens publicadas no Docker Hub e iniciará todos os serviços em segundo plano.

4.  **Acesse a Aplicação:**
    Após a execução bem-sucedida, os serviços estarão disponíveis nos seguintes endereços:

    *   **Aplicação Web (Frontend):** [http://localhost/](http://localhost/) — Interface principal que exibe as saudações e permite o cadastro.
    *   **API de Pessoas:** [http://localhost:8000/](http://localhost:8000/) — Serviço FastAPI para sorteio de nomes (Documentação interativa em [http://localhost:8000/docs](http://localhost:8000/docs)).
    *   **API de Saudações:** [http://localhost:8080/](http://localhost:8080/) — Serviço Go para sorteio de frases (Endpoint principal em [http://localhost:8080/api/saudacoes/aleatorio](http://localhost:8080/api/saudacoes/aleatorio)).

## ✅ Evidências de Entrega

Para a avaliação do desafio, foram fornecidas as seguintes evidências:

*   **Repositório GitHub:** Contém todos os Dockerfiles e o arquivo `docker-compose.yaml`.
*   **Captura de Tela:** Uma imagem da aplicação "Gerador de Saudações" funcionando no navegador, acessível via `http://localhost/`.

---

**Próximos Passos (Objetivos e Completos):**

1.  **Crie o arquivo `README.md`:**
    *   Navegue até a pasta raiz do seu projeto: `cd ~/desafio-docker-avanti`
    *   Crie um novo arquivo chamado `README.md` (ex: `code README.md`).
    *   **Copie e cole o conteúdo do `README.md` fornecido acima** neste novo arquivo.
    *   Salve o arquivo.

2.  **Continue com os passos de entrega:**
    *   Suba a aplicação com `sudo docker compose up -d` (se ainda não o fez após o `prune`).
    *   Tire a captura de tela da página funcionando.
    *   Envie as alterações para o seu repositório GitHub (incluindo o novo `README.md`).
    *   Forneça o link do GitHub e a captura de tela ao professor.

---


