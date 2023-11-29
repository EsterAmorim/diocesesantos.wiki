**Clonando e Configurando o Projeto - Diocese Santos**

Se você pretende contribuir ou executar localmente o projeto "Celebrando 100 Anos - Diocese Santos", siga as etapas abaixo para clonar o repositório, configurar um ambiente de desenvolvimento Dart Flutter e adicionar as chaves de API necessárias ao arquivo `.env`.
**Clonando e Configurando o Ambiente de Desenvolvimento - Projeto Dart Flutter com Requisições de Maps API e API da Diocese**

**Pré-requisitos:**
- Flutter instalado: [Flutter Installation Guide](https://flutter.dev/docs/get-started/install)
- Ambiente de desenvolvimento configurado para Android e iOS.

**Passos**

### Clonando o Repositório
1. Abra seu terminal e navegue até o diretório onde deseja clonar o projeto.
```bash
cd caminho/do/seu/diretorio
```

2. Clone o repositório do GitHub.
```bash
git clone https://github.com/EsterAmorim/diocesesantos.git
```

### Configurando o Ambiente de Desenvolvimento
3. Certifique-se de ter o Flutter instalado em seu sistema. Se ainda não tiver, siga as instruções em [flutter.dev](https://flutter.dev/docs/get-started/install).

4. Navegue até o diretório do projeto.
```bash
cd diocesesantos
```

5. Execute o comando `flutter pub get` para obter as dependências do projeto.
```bash
flutter pub get
```

### Adicionando Chaves de API ao `.env`
6. Crie um arquivo chamado `.env` na raiz do projeto e adicione as chaves de API necessárias.
```dotenv
# .env

ANDROID_MAPS_APIKEY=sua_chave_de_api_do_maps_para_android
IOS_MAPS_APIKEY=sua_chave_de_api_do_maps_para_ios
DIOCESE_APIKEY=sua_chave_de_api_da_diocese
```
Substitua `sua_chave_de_api_do_maps_para_android`, `sua_chave_de_api_do_maps_para_ios`, e `sua_chave_de_api_da_diocese` pelos valores reais de suas chaves de API.


Ao configurar as chaves de API no arquivo `.env`, é crucial garantir que este arquivo sensível não seja versionado no controle de código para manter a segurança das chaves. Para fazer isso, adicione o arquivo `.env` ao `.gitignore`. 

1. **Abra ou Crie o Arquivo `.gitignore`:**
   - Se não existir, crie um arquivo chamado `.gitignore` no diretório raiz do seu projeto.

2. **Adicione a Entrada para Ignorar o `.env`:**
   - Abra o arquivo `.gitignore` e adicione a seguinte linha para garantir que o `.env` não seja rastreado pelo Git:
     ```gitignore
     .env
     ```

3. **Salve e Comite as Mudanças:**
   - Salve o arquivo `.gitignore`.
   - Execute os seguintes comandos no terminal para comitar as mudanças:
     ```bash
     git add .gitignore
     git commit -m "Adicionar .env ao .gitignore"
     ```

Certificando-se de que o `.env` está no `.gitignore`, você evita acidentalmente compartilhar suas chaves de API sensíveis no repositório Git.
### Executando o Projeto
7. Agora, você pode executar o aplicativo Flutter no seu emulador ou dispositivo.
```bash
flutter run
```

O aplicativo será compilado e iniciado no seu ambiente de desenvolvimento.

**Observações:**
- Certifique-se de que o ambiente Android e iOS esteja configurado corretamente.
- Se você encontrar problemas com as chaves de API, verifique se os nomes das variáveis no `.env` correspondem aos utilizados no código do projeto.
- Este guia assume que o Flutter, Dart e os ambientes Android e iOS estão devidamente configurados no seu sistema. Certifique-se de seguir as instruções oficiais do Flutter para configuração específica do seu sistema operacional.