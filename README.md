# Meu-site-hPROJETO: REDE SOCIAL PARA ARTISTAS VISÃO GERAL 

A plataforma será uma rede social exclusiva para artistas, criada para conectar músicos, cantores, rappers, produtores, compositores, beatmakers, DJs, designers, fotógrafos, videomakers e outros profissionais da arte.

O objetivo é permitir que artistas divulguem seus trabalhos, encontrem parceiros para colaborações, façam networking, construam audiência e desenvolvam suas carreiras em um ambiente focado exclusivamente na arte.

PÚBLICO-ALVO Cantores Rappers Compositores Produtores musicais Beatmakers DJs Bandas Designers gráficos Fotógrafos Videomakers Artistas independentes Empresários do ramo artístico FUNCIONALIDADES PRINCIPAIS Sistema de Cadastro 

Cada usuário poderá criar uma conta contendo:

Nome artístico Nome real (opcional) E-mail Senha Data de nascimento Cidade Estado País Foto de perfil Foto de capa Biografia Perfil do Artista 

Cada artista terá uma página própria contendo:

Informações Nome artístico Foto de perfil Foto de capa Biografia Cidade Gênero musical Quantidade de seguidores Quantidade de publicações Portfólio Músicas Vídeos Fotos Projetos Trabalhos realizados Estatísticas Visualizações Curtidas Seguidores Compartilhamentos FEED DE PUBLICAÇÕES 

O feed será semelhante às redes sociais tradicionais.

O artista poderá publicar: Textos Fotos Vídeos Músicas Projetos Divulgação de eventos Interações Curtir Comentar Compartilhar Salvar publicação SISTEMA DE MÚSICAS 

Os artistas poderão:

Enviar músicas próprias Criar playlists Organizar álbuns Adicionar capa da música Informar letra Informar gênero musical Player Integrado Play Pause Próxima faixa Faixa anterior Controle de volume SISTEMA DE CHAT 

Os usuários poderão:

Conversar em privado Enviar áudios Enviar imagens Enviar vídeos Compartilhar músicas Recursos Online Offline Visualizado Digitando... SISTEMA DE SEGUIDORES 

Os usuários poderão:

Seguir artistas Deixar de seguir Ver lista de seguidores Ver quem estão seguindo SISTEMA DE BUSCA Busca por: Nome artístico Cidade Estado País Gênero musical Tipo de artista Categorias Rap Trap Funk Rock Pop Sertanejo Gospel MPB Eletrônica Outros SISTEMA DE COLABORAÇÕES 

Área dedicada para oportunidades.

Exemplos 

"Procuro produtor"

"Procuro beatmaker"

"Procuro cantor"

"Procuro compositor"

"Procuro designer"

"Procuro videomaker"

SISTEMA DE EVENTOS 

Os artistas poderão criar:

Shows Festivais Apresentações Encontros artísticos Informações Data Horário Local Cidade Valor Descrição SISTEMA DE NOTIFICAÇÕES 

Notificações para:

Novos seguidores Curtidas Comentários Mensagens Convites para colaboração PAINEL ADMINISTRATIVO 

O administrador poderá:

Gerenciar usuários Remover conteúdos inadequados Suspender contas Ver estatísticas gerais Aprovar perfis verificados PERFIL VERIFICADO 

Usuários poderão solicitar verificação.

Benefícios:

Selo de verificado Destaque nas pesquisas Mais visibilidade SISTEMA PREMIUM 

Plano pago opcional.

Benefícios:

Perfil em destaque Mais alcance Estatísticas avançadas Uploads maiores Destaque em pesquisas FORMAS DE MONETIZAÇÃO Assinaturas Premium 

Planos mensais.

Publicidade 

Anúncios para artistas e empresas.

Marketplace 

Venda de:

Beats Artes Capas Mixagem Masterização Produção musical Destaque de Perfil 

Pagamento para aparecer em destaque.

DIFERENCIAL DA PLATAFORMA 

Enquanto outras redes sociais são generalistas, esta plataforma será totalmente voltada para artistas.

Ela funcionará como:

Rede social Portfólio online Plataforma de networking Marketplace artístico Ferramenta de divulgação OBJETIVO FINAL 

Criar o maior ecossistema digital para artistas independentes, permitindo que talentos se conectem, colaborem, divulguem seus trabalhos e transformem sua arte em oportunidades reais.

✓ Cadastro
✓ Login
✓ Perfil artístico
✓ Feed de publicações
✓ Curtidas
✓ Comentários
✓ Seguidores
✓ Chat privado
✓ Upload de música
✓ Upload de imagem
✓ Busca de artistasPOST   /api/auth/register
POST   /api/auth/login

GET    /api/users
GET    /api/users/:id
PUT    /api/users/:id

POST   /api/posts
GET    /api/posts
DELETE /api/posts/:id

POST   /api/comments
POST   /api/likes

POST   /api/follow
POST   /api/unfollow

GET    /api/messages/:userId
POST   /api/messagesCREATE TABLE users (
    id SERIAL PRIMARY KEY,
    artist_name VARCHAR(100),
    email VARCHAR(255) UNIQUE,
    password_hash TEXT,
    bio TEXT,
    city VARCHAR(100),
    genre VARCHAR(100),
    profile_image TEXT,
    cover_image TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    content TEXT,
    media_url TEXT,
    media_type VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE comments (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    post_id INTEGER REFERENCES posts(id),
    content TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE likes (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    post_id INTEGER REFERENCES posts(id)
);

CREATE TABLE followers (
    id SERIAL PRIMARY KEY,
    follower_id INTEGER REFERENCES users(id),
    following_id INTEGER REFERENCES users(id)
);

CREATE TABLE messages (
    id SERIAL PRIMARY KEY,
    sender_id INTEGER REFERENCES users(id),
    receiver_id INTEGER REFERENCES users(id),
    message TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
