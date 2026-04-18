# local-certificates

![Banner do projeto local-certificates](./banner.png)

`local-certificates` é um guia prático para gerar e organizar certificados HTTPS
locais de desenvolvimento usando [`mkcert`](https://github.com/FiloSottile/mkcert).

A ideia é facilitar a configuração de ambientes locais seguros para APIs,
frontends, serviços em Docker Compose e testes que exigem TLS/HTTPS, usando
endereços como `localhost`, `127.0.0.1` e `::1`.

> Este projeto é voltado apenas para desenvolvimento local. Não use estes
> certificados em produção.

## Quando Usar

Use este guia quando você precisa rodar aplicações locais com HTTPS, por exemplo:

* APIs locais.
* Frontends servidos em `https://localhost`.
* Serviços em Docker Compose que precisam montar certificado e chave.
* Testes de integrações que exigem TLS/HTTPS.

## Pré-Requisitos

* `mkcert` instalado na máquina.
* Permissão para instalar a autoridade certificadora local do `mkcert`.
* Pasta `certs/` existente no projeto.

## Guia Rápido

1. Instale o `mkcert`.
2. Execute `mkcert -install` uma única vez na máquina ou usuário.
3. Gere o certificado dentro da pasta `certs/`.
4. Configure seus serviços locais para usar os arquivos gerados.

## Instalação No Windows

### Usando Chocolatey

```powershell
choco install mkcert
```

### Usando o binário oficial

Baixe o executável mais recente no repositório oficial do `mkcert`:

```text
https://github.com/FiloSottile/mkcert/releases
```

Depois, deixe o executável disponível no `PATH` para poder chamar `mkcert` pelo
terminal.

## Instalação No Ubuntu/Linux

Instale a dependência necessária para integração com navegadores baseados em NSS,
como Firefox:

```bash
sudo apt install libnss3-tools
```

Baixe e instale o binário oficial:

```bash
curl -JLO "https://dl.filippo.io/mkcert/latest?for=linux/amd64"
chmod +x mkcert-v*-linux-amd64
sudo cp mkcert-v*-linux-amd64 /usr/local/bin/mkcert
```

Confirme a instalação:

```bash
mkcert --version
```

## Instalar A CA Local

Execute uma única vez por máquina ou usuário:

```bash
mkcert -install
```

No Windows, o mesmo comando pode ser executado no PowerShell:

```powershell
mkcert -install
```

Esse comando cria e registra uma autoridade certificadora local confiável para a
sua máquina.

## Gerar Certificados

No Windows:

```powershell
mkcert -cert-file .\certs\localhost.crt -key-file .\certs\localhost.key localhost 127.0.0.1 ::1
```

No Ubuntu/Linux:

```bash
mkcert -cert-file ./certs/localhost.crt -key-file ./certs/localhost.key localhost 127.0.0.1 ::1
```

Arquivos gerados:

```text
certs/localhost.crt
certs/localhost.key
```

## Uso Em Serviços Locais

Configure sua aplicação para usar:

```text
certs/localhost.crt
certs/localhost.key
```

Exemplo em Docker Compose:

```yaml
services:
  app:
    volumes:
      - ./certs:/certs:ro
```

Dentro do container:

```text
/certs/localhost.crt
/certs/localhost.key
```

## Segurança E Boas Práticas

* Não compartilhe chaves privadas, como `certs/localhost.key`.
* Não compartilhe arquivos internos da CA local criada pelo `mkcert`.
* Não use estes certificados em produção.
* Gere certificados separados se precisar incluir outros domínios locais.
* Mantenha os certificados fora do Git. Este projeto já ignora os arquivos em
  `certs/`, preservando apenas `certs/.gitkeep`.

## Solução De Problemas

### O navegador ainda mostra aviso de certificado

Execute novamente:

```bash
mkcert -install
```

Depois reinicie o navegador e gere o certificado novamente, se necessário.

### O serviço não encontra os arquivos

Confira se os arquivos existem:

```bash
ls certs
```

No Windows:

```powershell
Get-ChildItem .\certs
```

### O certificado não funciona para outro domínio local

Inclua o domínio ao gerar um novo certificado:

```bash
mkcert -cert-file ./certs/localhost.crt -key-file ./certs/localhost.key localhost 127.0.0.1 ::1 meu-servico.local
```

## Conclusão

Com o `mkcert` configurado e os certificados organizados na pasta `certs/`, seus
serviços locais podem rodar com HTTPS de forma simples, previsível e mais próxima
de um ambiente real.

Sempre mantenha as chaves privadas fora do versionamento, gere novos certificados
quando precisar incluir outros domínios locais e lembre-se: este fluxo é destinado
somente a desenvolvimento local, nunca a produção.
