# Evidência 01 - Docker

Comandos executados:

docker build -t jornada-fullstack:v1 .

docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1

docker ps

curl -I http://localhost:18081

Resultado:

Imagem criada com sucesso:
jornada-fullstack:v1

Container criado:
jornada-web

# Evidência 01 - Docker

## Comandos executados

```bash
docker build -t jornada-fullstack:v1 .
docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1
docker ps
curl -I http://localhost:18081
```

## Resultado

A imagem foi criada com sucesso.

O container chamado `jornada-web` foi iniciado e ficou em execução.

Ao testar a aplicação com o comando `curl`, obtive a resposta:

```text
HTTP/1.1 200 OK
```

Também consegui acessar a aplicação pelo navegador no endereço:

```text
http://localhost:18081
```

## O que eu aprendi

### Qual a diferença entre imagem e container?

A imagem é o pacote da aplicação já preparado para ser executado.

O container é a aplicação funcionando de verdade a partir dessa imagem.

### Por que usamos Node.js e Nginx?

O Node.js foi usado para gerar os arquivos do projeto.

O Nginx foi usado para disponibilizar esses arquivos no navegador.

Assim, o Node constrói a aplicação e o Nginx publica a aplicação.
