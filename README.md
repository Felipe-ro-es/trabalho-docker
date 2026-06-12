# Docker e Docker Compose

Resumo escrito sobre **Docker** e **Docker Compose**: o que são, para que servem e como
são usados no dia a dia do desenvolvimento de software. O objetivo é demonstrar a compreensão
dos conceitos de container, imagem, Dockerfile e orquestração de múltiplos serviços.

## O que é Docker?

Docker é uma plataforma de **containerização**: uma ferramenta que empacota uma aplicação
junto com tudo o que ela precisa para rodar — código, bibliotecas, dependências, variáveis de
ambiente e configurações — dentro de uma unidade isolada e padronizada chamada **container**.

Um container é um ambiente leve e isolado que roda sobre o sistema operacional da máquina
hospedeira (o *host*), compartilhando o kernel dela, mas mantendo seus próprios processos,
sistema de arquivos e dependências separados do resto do sistema. É parecido com uma máquina
virtual, mas com uma diferença importante: o container **não** carrega um sistema operacional
completo. Ele reaproveita o kernel do host, o que o torna muito mais rápido para iniciar e
muito mais econômico em memória e disco.

### O problema do "funciona na minha máquina"

Esse é o problema clássico que o Docker resolve. Ele acontece quando um software roda
perfeitamente no computador do desenvolvedor, mas quebra no computador de um colega, no
servidor de testes ou em produção. A causa quase sempre é alguma diferença de ambiente:
versão diferente do Node, do Python ou do banco; uma biblioteca presente em um lugar e
ausente em outro; uma variável de ambiente configurada só localmente.

O Docker resolve isso porque o container **leva o ambiente junto com a aplicação**. Em vez de
depender de como cada máquina está configurada, todos passam a rodar exatamente o mesmo
container, com as mesmas versões e dependências. Se funciona dentro do container na minha
máquina, vai funcionar dentro do mesmo container em qualquer outra máquina e no servidor.
O ambiente deixa de ser uma variável imprevisível e passa a ser algo definido, versionado e
reproduzível.

## Imagem vs Container

Esses dois conceitos costumam ser confundidos, mas têm papéis diferentes:

- **Imagem (image):** é o "molde" da aplicação. Um pacote estático, somente leitura, que
  contém tudo o que é necessário para criar o ambiente (sistema base, dependências, código e
  instruções de configuração). A imagem não roda sozinha — ela apenas descreve o que deve
  existir.
- **Container:** é a instância **em execução** de uma imagem. Quando você "liga" uma imagem,
  o Docker cria um container a partir dela. O container é dinâmico: tem processos rodando,
  pode gravar dados e pode ser iniciado, parado e removido.

Uma analogia útil é a da orientação a objetos: a **imagem é como uma classe** e o **container
é como um objeto** (uma instância dessa classe). A partir de **uma mesma imagem** é possível
criar **vários containers** idênticos ao mesmo tempo.

## O que é um Dockerfile?

O **Dockerfile** é um arquivo de texto com um passo a passo de instruções para construir uma
imagem Docker. É a "receita" que descreve, de forma automatizada e versionável, como a imagem
deve ser montada. A partir dele, o comando `docker build` lê as instruções e gera a imagem.

A grande vantagem é que montar o ambiente deixa de ser um processo manual e passa a ficar
documentado em código: qualquer pessoa com o Dockerfile consegue reconstruir exatamente a
mesma imagem, garantindo a reprodutibilidade.

Exemplo de um Dockerfile simples para uma aplicação Node.js:

```dockerfile
# Imagem base oficial do Node
FROM node:20-alpine

# Diretório de trabalho dentro do container
WORKDIR /app

# Copia os arquivos de dependências e instala
COPY package*.json ./
RUN npm install

# Copia o restante do código
COPY . .

# Porta que a aplicação expõe
EXPOSE 3000

# Comando executado quando o container inicia
CMD ["npm", "start"]
```

## O que é Docker Compose?

O **Docker Compose** é uma ferramenta para definir e gerenciar **aplicações compostas por
vários containers** de uma vez só, usando um único arquivo de configuração chamado
`docker-compose.yml`, escrito em YAML.

**Qual problema ele resolve:** aplicações reais raramente são um container só. Um sistema web
típico pode precisar de um container para a API, outro para o banco de dados e outro para um
cache, por exemplo. Sem o Compose, seria necessário subir cada container manualmente com
comandos `docker run` longos, configurando portas, volumes, variáveis de ambiente e a rede
entre eles um a um, e na ordem certa — trabalhoso e fácil de errar. O Compose permite
descrever **todos os serviços e como eles se conectam** em um único arquivo declarativo, e
subir tudo com um comando só.

**Como se relaciona com o Docker:** o Compose não substitui o Docker — ele trabalha **em cima**
dele. O Docker continua sendo o motor que constrói as imagens e roda os containers; o Compose
é uma camada de orquestração que coordena vários desses containers como uma aplicação única.

**Quando usar:** sempre que a aplicação precisar de **mais de um container** trabalhando junto,
especialmente no ambiente de desenvolvimento local.

Exemplo de um `docker-compose.yml` com uma API e um banco de dados:

```yaml
services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgres://user:senha@db:5432/meubanco
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=senha
      - POSTGRES_DB=meubanco
    volumes:
      - dados_db:/var/lib/postgresql/data

volumes:
  dados_db:
```

## Exemplo Prático

Quando executamos `docker compose up` dentro de uma pasta que contém um `docker-compose.yml`,
acontece, em linhas gerais, o seguinte:

1. **Leitura do arquivo:** o Compose lê o `docker-compose.yml` e identifica todos os serviços
   definidos (no exemplo acima, `web` e `db`) e suas configurações — portas, volumes,
   variáveis de ambiente e dependências.
2. **Preparação das imagens:** para cada serviço, ele verifica qual imagem usar. Se aponta para
   uma imagem pronta (como `postgres:16`), baixa do Docker Hub caso ainda não exista
   localmente; se usa `build`, constrói a imagem a partir do Dockerfile.
3. **Criação da rede:** o Compose cria automaticamente uma rede compartilhada, permitindo que
   os containers se comuniquem usando o nome do serviço como endereço (a `web` alcança o banco
   apenas pelo host `db`), sem configurar IPs manualmente.
4. **Criação e inicialização dos containers:** cria um container para cada serviço e os inicia
   respeitando a ordem de dependências (`depends_on`), de modo que o banco suba antes da
   aplicação que depende dele. Volumes são montados para persistir dados e as portas são
   mapeadas para o host.
5. **Execução em conjunto:** todos os containers passam a rodar juntos, formando a aplicação
   completa, com os logs agrupados no terminal. Usando `docker compose up -d`, ele roda em
   segundo plano.

Em resumo, um único comando transforma a descrição declarada no arquivo YAML em um ambiente
inteiro, conectado e funcionando — e, com `docker compose down`, esse mesmo ambiente é
derrubado e limpo de forma igualmente simples.

## Referências

- Documentação oficial do Docker — <https://docs.docker.com/>
- Docker — Get started / Overview — <https://docs.docker.com/get-started/>
- Dockerfile reference — <https://docs.docker.com/reference/dockerfile/>
- Docker Compose — Overview — <https://docs.docker.com/compose/>
- Compose file reference — <https://docs.docker.com/reference/compose-file/>
