&nbsp;

## Configurações do ambiente

Para que possa executar o projeto, vamos começar configurando o ambiente de desenvolvimento, com algumas ferramentas fundamentais.

&nbsp;

## Preparando o ambiente

Sem mais delongas,teremos três etapas principais das instalações:

- [Node Js (LTS) + NPM;](#nodejs)
- [Yarn;](#yarn)
- [Expo;](#expo)
- [VsCode;](#vscode)

&nbsp;

# NodeJs

O primeiro passo é instalar o Node.js, que vem acompanhado do NPM.

&nbsp;

<h3><strong>Linux (Ubuntu/Debian)</strong></h3>

Verifique se você possui o curl instalado rodando no terminal o comando:

```cl
$ curl --version
```

Caso ele retorne a versão, pode pular para o próximo passo. Caso não, basta rodar o comando:

```cl
$ sudo apt install curl
```

Com o curl instalado, execute o comando de instalação da versão LTS mais recente disponível:

- Ubuntu

```cl
$ curl -sL <https://deb.nodesource.com/setup_lts.x> | sudo -E bash -
$ sudo apt-get install -y nodejs
```

- Debian (como root)

```cl
$ curl -sL <https://deb.nodesource.com/setup_lts.x> | bash -
$ apt-get install -y nodejs
```

Reinicie o terminal para as alterações fazerem efeito.

Confira a instalação com esses comandos:

```cl
$ node -v

$ npm -v
```
Caso retorne as versões do Node e NPM, sua instalação foi um sucesso.

&nbsp;

# Yarn

Execute o comando no terminal:
```cl
$ npm install --global yarn
```

Reinicie o terminal para as alterações fazerem efeito.

Confira a instalação com o comando:

```cl
$ yarn --version
```
Caso retorne a versão do Yarn (acima de 1.0 e abaixo de 2.0), a instalação ocorreu com sucesso.

&nbsp;

# Expo

Com o Node e Yarn instalados, abra o terminal e execute:

```cl
$ yarn global add expo-cli
```

Caso você prefira utilizar o npm, basta executar:

```cl
$ npm install expo-cli --global
```

Para verificar se a instalação ocorreu com sucesso, execute:

```cl
$ expo --version
```

Se retornar a versão da cli do Expo, a instalação ocorreu com sucesso.

&nbsp;

# VsCode
&nbsp;

Baixe o programa no site oficinal do [VsCode](https://code.visualstudio.com/).

&nbsp;

![Vscode](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f9dddb31-2111-4767-9e21-2c3f5f5fc85a/vscode.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210629T000048Z&X-Amz-Expires=86400&X-Amz-Signature=3c38ef5c1d1f642e0f26187981533a3323b9873223537a764589bf6080fd41fc&X-Amz-SignedHeaders=host)

&nbsp;

Volte para o [início](https://github.com/LeoGianluca/gameplay-react-native) do repositório.