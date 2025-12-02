Guia de Instalação e Configuração

Este documento detalha o passo a passo técnico para configurar o ambiente de desenvolvimento, instalar as dependências e executar a plataforma Full-Stack localmente.

🛠️ 1. Pré-requisitos do Sistema

Antes de clonar o repositório, certifique-se de que sua máquina possui as seguintes ferramentas instaladas e configuradas:

[Node.js](https://nodejs.org/) (Versão 18 LTS ou superior).

[PostgreSQL](https://www.postgresql.org/) (Servidor de banco de dados rodando na porta padrão 5432).

[Android Studio](https://developer.android.com/studio) (Com SDK e Emulador configurados para desenvolvimento React Native).

[Git](https://git-scm.com/) (Para clonagem do repositório).

Chave de API do Google Cloud (Com Generative Language API e Places API ativadas).

📥 2. Clonando o Repositório

Abra seu terminal e execute os comandos abaixo para baixar o código fonte:

git clone https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
cd projeto_tcc


🗄️ 3. Configuração do Banco de Dados

Crie um banco de dados no PostgreSQL chamado empreendimentos.

Execute o script SQL abaixo para criar as tabelas e relacionamentos necessários:

-- Tabela de Usuários (Administradores Web)
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    sobrenome VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    senha_hash VARCHAR(255) NOT NULL,
    data_criacao TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Tabela de Empresas
CREATE TABLE empresas (
    id SERIAL PRIMARY KEY,
    usuario_id INTEGER REFERENCES usuarios(id) ON DELETE SET NULL,
    cnpj VARCHAR(18) UNIQUE NOT NULL,
    razao_social VARCHAR(255) NOT NULL,
    nome_fantasia VARCHAR(255),
    data_abertura DATE,
    natureza_juridica VARCHAR(255),
    is_ativa BOOLEAN DEFAULT true,
    data_cadastro TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Tabela de Imóveis
CREATE TABLE imoveis (
    id SERIAL PRIMARY KEY,
    usuario_id INTEGER REFERENCES usuarios(id) ON DELETE SET NULL,
    empresa_id INTEGER NOT NULL REFERENCES empresas(id) ON DELETE CASCADE,
    nome_residencial VARCHAR(255) NOT NULL,
    tipo_imovel VARCHAR(100),
    unidade VARCHAR(50) NOT NULL,
    valor NUMERIC(12, 2) NOT NULL,
    cep VARCHAR(9),
    rua VARCHAR(255),
    numero VARCHAR(20),
    bairro VARCHAR(100),
    cidade VARCHAR(100),
    estado VARCHAR(2),
    complemento TEXT,
    link_google_maps TEXT,
    situacao VARCHAR(100) DEFAULT 'Na planta',
    data_entrega_prevista DATE,
    is_financiamento_liberado BOOLEAN DEFAULT false,
    financiamento_aceito VARCHAR(255),
    descricao_ia TEXT, -- Campo para I.A.
    visitante_atual_id INTEGER, -- Campo para controle de visita
    data_cadastro TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Tabela de Usuários Mobile (Corretores)
CREATE TABLE usuarios_mobile (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    sobrenome VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    senha_hash VARCHAR(255) NOT NULL,
    cadastrado_por_usuario_id INTEGER REFERENCES usuarios(id),
    data_criacao TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Tabela Pivô (Vínculo Empresa <-> Usuário Mobile)
CREATE TABLE empresa_usuarios_mobile (
    empresa_id INTEGER NOT NULL REFERENCES empresas(id) ON DELETE CASCADE,
    usuario_id INTEGER NOT NULL REFERENCES usuarios_mobile(id) ON DELETE CASCADE,
    PRIMARY KEY (empresa_id, usuario_id)
);

-- Tabelas de Mídia
CREATE TABLE fotos_imoveis (
    id SERIAL PRIMARY KEY,
    imovel_id INTEGER NOT NULL REFERENCES imoveis(id) ON DELETE CASCADE,
    empresa_id INTEGER NOT NULL REFERENCES empresas(id) ON DELETE CASCADE,
    usuario_id INTEGER REFERENCES usuarios(id) ON DELETE SET NULL,
    link_foto TEXT NOT NULL,
    titulo VARCHAR(255),
    data_upload TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE documentos (
    id SERIAL PRIMARY KEY,
    imovel_id INTEGER NOT NULL REFERENCES imoveis(id) ON DELETE CASCADE,
    usuario_id INTEGER REFERENCES usuarios(id) ON DELETE SET NULL,
    titulo VARCHAR(255) NOT NULL,
    link_documento TEXT NOT NULL,
    data_upload TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);


⚙️ 4. Instalação e Configuração dos Módulos

O projeto é dividido em três pastas principais. Você deve instalar as dependências em cada uma delas.

4.1. Backend (API)

cd backend
npm install


Configuração de Variáveis:

Abra o arquivo backend/services/aiService.js.

Insira sua chave de API do Google Cloud na constante GOOGLE_API_KEY.

Crie o arquivo backend/vocabulario_corretor.txt e insira as frases de estilo desejadas.

Certifique-se de que as credenciais do banco de dados no arquivo backend/db.js correspondem ao seu PostgreSQL local (usuário, senha, host).

4.2. Frontend Web

cd frontend
npm install


4.3. Frontend Mobile

cd AppMobile
npm install


⚠️ Atenção Crítica para Mobile:
O Android Emulator não reconhece localhost. Você deve alterar o IP da API nos arquivos do App Mobile para o IP da sua máquina na rede local (ex: 192.168.0.X).

Arquivos para alterar:

src/screens/LoginScreen.js

src/screens/EmpresaSelecaoScreen.js

src/screens/ImovelListaScreen.js

src/screens/ImovelDetalhesScreen.js

🚀 5. Executando o Projeto

Para rodar a solução completa, mantenha 4 terminais abertos:

Terminal 1 (Backend):

cd backend
npm run dev


Terminal 2 (Frontend Web):

cd frontend
npm start


Terminal 3 (Metro Bundler):

cd AppMobile
npx react-native start


Terminal 4 (Compilação Android):

cd AppMobile
npx react-native run-android


✅ Testes Automatizados

Para validar a integridade do sistema e a conexão com as APIs de I.A., execute os testes unitários no backend:

cd backend
npm test