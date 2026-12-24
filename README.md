# Cadastro de Pessoas em React Native

App de celular para cadastrar, buscar, editar e excluir pessoas.

## Tecnologias

- **React Native** e **Expo**, para o app
- **React Navigation**, para trocar de tela
- **JSON Server**, para simular a API e o banco de dados

## Como usar

Você precisa do Node.js e do aplicativo Expo Go no celular. O celular e o computador devem estar na mesma rede Wi-Fi.

Baixe o projeto e instale as dependências:

```bash
git clone https://github.com/coltrox/Cadastro-Pessoas-React-Native.git
cd Cadastro-Pessoas-React-Native
npm install
```

Em `src/servers/configApi.js`, coloque o IP do seu computador:

```js
export const API_URL = "http://SEU_IP:8080";
```

Inicie a API simulada:

```bash
npx json-server --host 0.0.0.0 --port 8080 database.json
```

Em outro terminal, inicie o app:

```bash
npx expo start
```

Leia o QR code com o Expo Go.
