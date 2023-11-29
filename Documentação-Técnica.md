## **Tecnologias e Ferramentas Utilizadas**

### Linguagens de Programação:

1. **Dart:**
   - Utilizada como linguagem principal para o desenvolvimento de aplicativos Flutter.

2. **Flutter:**
   - Framework utilizado para a construção da interface do aplicativo, proporcionando uma experiência de desenvolvimento multiplataforma.

3. **C++:**
   - Linguagem de programação utilizada em determinadas partes do projeto para otimização de desempenho.

4. **CMake:**
   - Ferramenta de código aberto para gerenciamento do processo de compilação, utilizada para facilitar a compilação de código C++.

5. **Swift:**
   - Linguagem utilizada para o desenvolvimento de funcionalidades específicas na plataforma iOS.

6. **HTML:**
   - Utilizado para a criação de páginas web e recursos específicos.

7. **C:**
   - Linguagem de programação de baixo nível utilizada em partes específicas do projeto.

### APIs e Serviços:

1. **API Google Maps:**
   - Integrada para fornecer funcionalidades de mapas no aplicativo, com configurações específicas para as plataformas iOS e Android.

2. **API Diocese (Banco de Dados):**
   - Utilizada para obter informações detalhadas sobre paróquias, horários de missa e outros dados relevantes relacionados à Diocese.

### Ambientes de Desenvolvimento:

1. **Android Studio:**
   - IDE (Integrated Development Environment) utilizado para o desenvolvimento Android, incluindo a configuração do ambiente Flutter.

2. **Visual Studio Code:**
   - Editor de código leve e poderoso utilizado para o desenvolvimento Dart e Flutter, com suporte a extensões, incluindo GitLens para uma integração eficiente com o Git.

### Ferramentas de Colaboração e Design:

1. **Postman:**
   - Ferramenta utilizada para testar e documentar APIs, facilitando o processo de desenvolvimento e integração.

2. **Git, GitHub, GitLens:**
   - Sistema de controle de versão distribuído (Git) e plataforma de hospedagem de código-fonte (GitHub), combinado com a extensão GitLens para o Visual Studio Code, para facilitar a colaboração e o rastreamento de mudanças.

3. **Java:**
   - Linguagem de programação utilizada em algumas partes do projeto, oferecendo versatilidade no desenvolvimento.

4. **Figma:**
   - Ferramenta de design colaborativo utilizada para criar e compartilhar protótipos de interfaces, auxiliando na definição da experiência do usuário.

### Flutter Packages:

1. **cupertino_icons: ^1.0.2:**
   - Pacote que fornece os ícones de Cupertino, utilizados para seguir as diretrizes de design do iOS.

2. **http: ^1.1.2:**
   - Pacote para realizar requisições HTTP, essencial para comunicação com APIs.

3. **flutter_config: ^2.0.2:**
   - Pacote utilizado para acessar configurações definidas no arquivo `.env`.

4. **google_maps_flutter: ^2.5.0:**
   - Pacote que integra os mapas do Google ao Flutter, essencial para a funcionalidade de localização no aplicativo.

5. **provider: ^6.1.1:**
   - Pacote utilizado para gerenciamento de estado no Flutter, facilitando a comunicação entre diferentes partes do aplicativo.

6. **geolocator: ^10.1.0:**
   - Pacote que fornece funcionalidades de geolocalização, essencial para recursos baseados em localização no aplicativo.

Essas tecnologias e ferramentas foram escolhidas para criar um ambiente de desenvolvimento robusto, eficiente e colaborativo para o projeto "Diocese Santos".

<br><br>

## **Clonando e Configurando o Projeto**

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