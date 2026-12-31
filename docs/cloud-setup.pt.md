# Cópia na nuvem: guia de configuração

A cópia é num só sentido: os ficheiros são enviados e nada é apagado na nuvem. Fica desligada até ser ligada no separador Cloud.

Pasta e WebDAV funcionam de imediato. Google Drive, OneDrive e Dropbox precisam de um ID de cliente registado uma vez (é gratuito, demora cerca de cinco minutos e não é segredo). As consolas mudam as páginas de tempos a tempos, por isso os nomes abaixo podem diferir um pouco.

## Pasta (sem conta)

1. Separador Cloud, Serviço: Pasta.
2. Escolher a pasta (uma pasta sincronizada do OneDrive ou do Dropbox, ou uma partilha do NAS, também serve).
3. Carregar em Testar e ligar a cópia.

## WebDAV ou NAS

1. Serviço: WebDAV. Endereço: o endereço completo da pasta, por exemplo `https://nas.example/remote.php/dav/files/nome/`.
2. Utilizador e palavra-passe (o ideal é uma palavra-passe de aplicação). A palavra-passe fica no cofre de credenciais do Windows.
3. Carregar em Testar e ligar a cópia.

## Google Drive

1. Abrir a consola Google Cloud e criar um projeto.
2. APIs e serviços, Biblioteca: ativar a "Google Drive API".
3. Ecrã de consentimento OAuth: tipo Externo, adicionar a própria conta Google como utilizador de teste. Para evitar um novo início de sessão de 7 em 7 dias, passar o estado de publicação a "Em produção" (não há revisão para uma app pessoal que só usa a permissão `drive.file`).
4. Credenciais, Criar credenciais, ID de cliente OAuth, tipo "App para computador".
5. No CallScribe: Serviço Google Drive, colar o ID de cliente e o Segredo de cliente (o segredo de uma app para computador não é confidencial), carregar em Iniciar sessão e aceitar no browser.

A app vê apenas os ficheiros que criou, nunca o resto do Drive.

## Microsoft OneDrive

1. Abrir o centro de administração Microsoft Entra, Registos de aplicações, Novo registo.
2. Contas: "Qualquer diretório organizacional e contas Microsoft pessoais".
3. Autenticação: adicionar a plataforma "Aplicações móveis e de ambiente de trabalho" com o endereço `http://localhost:53682/` e permitir fluxos de cliente público.
4. Permissões de API: Microsoft Graph, delegadas: `Files.ReadWrite.AppFolder` e `offline_access`.
5. No CallScribe: Serviço Microsoft OneDrive, colar o ID da aplicação (cliente) e carregar em Iniciar sessão.

Os ficheiros vão para uma pasta privada `Apps/<nome da app>` no OneDrive.

## Dropbox

1. Abrir a consola de apps do Dropbox, Criar app: "Scoped access", "App folder".
2. Permissões: ativar `files.content.write` e guardar.
3. Definições: adicionar o endereço de redirecionamento `http://127.0.0.1:53682/`.
4. No CallScribe: Serviço Dropbox, colar a App key como ID de cliente e carregar em Iniciar sessão.

## O que é copiado

Transcrições, sumários e notas. O áudio vem desligado porque é grande; a app mostra o tamanho antes de ser ligado. "Copiar agora" envia as alterações de imediato; caso contrário a cópia corre no intervalo escolhido.
