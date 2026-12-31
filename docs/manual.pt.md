# Almighty CallScribe: manual do utilizador

O resumo e a instalação estão no [README](../README.md). Aqui está o manual em português de Portugal.

> **Aviso de consentimento:** a aplicação grava as vozes de outras pessoas. Gravar pessoas exige o consentimento delas. Informar todos os participantes e obter o consentimento antes de gravar.

## O que faz e como funciona
O CallScribe deteta quando uma aplicação de reuniões usa o microfone e grava, em separado, o microfone («Eu») e o áudio do sistema («Outros»). Nos períodos de inatividade do computador, o áudio é transcrito localmente. A transcrição é depois resumida por um fornecedor à escolha e arquivada em ficheiros Markdown, com decisões, tarefas e perguntas em aberto. Por defeito, o áudio fica no computador; apenas o texto da transcrição segue para o fornecedor do resumo, e só depois de definida uma chave.

## Funcionalidades

- **Automático.** Começa a gravar quando uma app de reuniões usa o microfone e para quando a chamada acaba.
- **Transcrição e resumo** em português de Portugal e inglês britânico, com decisões, ações, perguntas em aberto e ata.
- **Trabalha na ausência.** O processamento corre com o computador parado e para logo que volta a ser usado.
- **Notas numa pasta própria.** Uma biblioteca em Markdown que pode ser aberta como cofre do Obsidian.
- **Segura por desenho.** Uma falha ou um corte de energia perde no máximo um segundo de áudio. O áudio nunca é apagado antes de existirem a transcrição e o resumo.
- **Cópia na nuvem opcional.** Google Drive, OneDrive, Dropbox, WebDAV ou qualquer pasta. Desligada por defeito; o áudio também.
- **Continua quando os resumos não se fazem.** A gravação, as transcrições e o armazenamento continuam e o ícone diz o que está em pausa.
- **Privada.** As chaves ficam no Gestor de Credenciais do Windows e, por defeito, o áudio fica no computador. O que sai está descrito em [Privacidade](#privacidade-o-que-sai-do-computador).

## Primeiros passos

1. Descarregar `CallScribe-Setup-<versão>.exe` da página de Releases e executar (não precisa de administrador).
2. O CallScribe arranca com o Windows. O ícone fica na barra.
3. Clicar no ícone, abrir **Definições** e, em **Fornecedores de sumários**, premir **Editar** e colar a chave do fornecedor (ver [Fornecedores de sumários e chaves](#fornecedores-de-sumários-e-chaves)).
4. Entrar numa chamada do Teams. O ícone passa a ter um ponto vermelho e a gravação começa sozinha. Quando a chamada acaba, a reunião fica guardada. Após 2 minutos sem uso do computador, é transcrita e resumida.

## Ícone da barra

O ícone são cinco barras azuis com um ponto no canto. O ponto mostra o estado.

| Estado | Ponto | Significado |
|---|---|---|
| Pronto | verde | À escuta, sem reunião detetada |
| A gravar | vermelho a pulsar, barras a mexer | A gravar uma reunião |
| A processar | azul, barras a mexer | A escrever transcrições e resumos |
| Em pausa | amarelo | O trabalho espera porque o computador está em uso, ou a gravação está em pausa |
| Atenção | amarelo | Algo não funciona (a página Estado diz o quê) |
| Sem ligação ao núcleo | cinzento | A parte que grava não responde |

![Os estados do ícone da barra](screenshots/pt/tray-icons.png)

Passar o rato por cima mostra o estado. Um clique no ícone (ou o menu **Abrir Almighty CallScribe**) abre a janela. O menu mostra o estado e tem **Abrir Almighty CallScribe**, **Definições** e **Sair**.

![O menu do ícone em repouso](screenshots/pt/tray-menu.png) ![O menu do ícone durante uma gravação](screenshots/pt/tray-menu-recording.png)

## Durante uma reunião

Uma janela pequena mostra o nível ao vivo do som da reunião e do microfone, e o tempo. Nela é possível escolher o que se grava e o microfone, pausar, silenciar e parar. Arrastar muda-a de sítio.

![A janela que acompanha a reunião](screenshots/pt/overlay.png)

## A janela

As páginas são Estado, Reuniões e Cloud e, em baixo, Definições, Monitorização e Sobre. Um **?** explica cada definição. A definição **Tema** (em Sobre) escolhe o tema claro, o escuro ou o do Windows.

**Estado** mostra o estado, a reunião que está a ser gravada e quantas reuniões esperam processamento. **Gravar** e **Parar** controlam uma gravação à mão.

**Testar microfone** mostra o nível de cada microfone: ao falar, a barra que se mexer indica o microfone com som, e **Usar** escolhe-o. Nada é gravado. **Processar agora** faz o trabalho em espera sem aguardar que o computador fique parado, e **Abrir pasta** abre a biblioteca.

![A página Estado](screenshots/pt/status.png) ![A página Estado no tema claro](screenshots/pt/status-light.png)

![Verificar microfone](screenshots/pt/mic-check.png)

Durante a gravação, as fontes de som também se mudam aqui.

![A página Estado durante uma gravação](screenshots/pt/status-recording.png)

**Reuniões** encontra uma reunião e mostra a transcrição e os resumos. O título, o texto e os nomes podem ser corrigidos: um clique num nome da transcrição muda-o em todas as falas. **Reprocessar** volta a separar as vozes com o número de pessoas indicado.

![Uma transcrição na página Reuniões](screenshots/pt/meetings.png)

**Definições** reúne arranque, gravação, deteção, transcrição, sumários, fornecedores de sumários e arquivo.

![Definições: arranque e gravação](screenshots/pt/settings-general.png)

![Definições: transcrição](screenshots/pt/settings-transcription.png)

**Monitorização** tem as definições da medição de recursos e do registo.

![A página Monitorização](screenshots/pt/monitoring.png)

**Sobre** tem a versão, as atualizações, a língua, o tema e **Comunicar um problema**.

![A página Sobre](screenshots/pt/about.png)

## Ficheiro de definições

No fim das **Definições**, **Exportar** grava todas as definições num ficheiro `.json`, **Importar** volta a lê-lo e **Repor valores** (depois de uma pergunta) volta aos valores de origem. O ficheiro não tem chaves nem palavras-passe: ficam no cofre de credenciais do Windows, também depois de repor ou importar. As reuniões nunca são apagadas; se a pasta da biblioteca tiver sido mudada, basta voltar a indicá-la para as ver. Só importar ficheiros de origem fidedigna: o ficheiro define também o destino da cópia na nuvem e dos resumos. Um ficheiro danificado, ou com valores de tipo errado, não altera nada.

![O ficheiro de definições](screenshots/pt/settings-file.png)

## Adicionar um idioma

Vêm incluídos o inglês, o português, o espanhol e o francês. Cada língua é um ficheiro `.json`.

1. Copiar o ficheiro inglês, `%LOCALAPPDATA%\Programs\CallScribe\_internal\callscribe\locales\en.json` (pasta de instalação por defeito), para outra pasta.
2. Na cópia, mudar o `_code` (por exemplo `de`) e o `_name` (o nome da língua) e traduzir os valores. As chaves e os `{marcadores}` ficam como em inglês.
3. Em **Sobre**, premir **Adicionar língua** e escolher o ficheiro.

O ficheiro é verificado, copiado para `%LOCALAPPDATA%\CallScribe\locales` e usado de imediato. Se faltarem textos, a aplicação pergunta antes e mostra-os em inglês. Alguns textos da janela existem apenas em português e inglês.

As traduções podem ser enviadas através de Issues.

## Fornecedores de sumários e chaves

Em **Definições**, os **Fornecedores de sumários** são tentados de cima para baixo. Cada um pode ser ligado ou desligado, mudado de posição, editado, removido ou adicionado. **Editar** tem o modelo e a chave (o router local tem também o endereço). A chave fica no cofre de credenciais do Windows e a janela não a volta a mostrar. A caixa vazia mantém a chave atual. No início só o MiMo está ligado.

![Definições: fornecedores de sumários](screenshots/pt/settings-providers.png)

![A chave de um fornecedor](screenshots/pt/provider-key.png)

## Qualidade do resumo

Um só conjunto de instruções produz o resumo, as decisões, as ações, as perguntas em aberto e a ata. Proíbe factos inventados, mantém números e razões, e usa inglês britânico simples ou português europeu rigoroso. Uma verificação procura palavras e gerúndios do português do Brasil e pede uma reescrita se os encontrar.

![Um resumo no separador Reuniões](screenshots/pt/meetings-summary.png)

## Onde ficam os dados

A biblioteca fica em `D:\CallScribeLibrary` (ou em `%LOCALAPPDATA%\CallScribe\data` se não houver disco D:; muda-se em **Definições**, **Pasta do arquivo**). Esta pasta pode ser aberta como cofre no Obsidian: cada nota é Markdown com cabeçalho (data, app, língua, etiquetas) e ligações, e o `index.md` lista todas as reuniões. Cada reunião tem a sua pasta `sessions\<data>_<app>\` com a transcrição (`transcript.md` e `.json`, guardadas para sempre), os resumos (`summary.pt-PT.md` e `summary.en-GB.md`, guardados para sempre) e o áudio comprimido (Opus por defeito, apagado ao fim de 90 dias; **Guardar áudio (dias)** a 0 guarda-o sempre). As definições ficam em `%LOCALAPPDATA%\CallScribe\config.json` e o registo em `%LOCALAPPDATA%\CallScribe\logs\callscribe.log`.

![Definições: sumários e arquivo](screenshots/pt/settings-library.png)

## Cópia na nuvem

A página **Cloud** copia a biblioteca para uma conta na nuvem, um NAS ou uma pasta. Vem desligada.

![A página Cloud](screenshots/pt/cloud.png)

- Passo a passo de cada serviço: [cloud-setup.pt.md](cloud-setup.pt.md).
- Serviços: Google Drive, Microsoft OneDrive e Dropbox (início de sessão no navegador), WebDAV (Nextcloud, ownCloud, Synology, QNAP e outros NAS) e qualquer pasta normal.
- O que copiar: transcrições, resumos e notas com o índice. **O áudio vem desligado.** É grande e gasta armazenamento e largura de banda, por isso o interruptor pede confirmação e mostra quanto áudio a biblioteca tem.
- Num só sentido: a biblioteca é copiada, nada é apagado na nuvem, e a app não cifra os ficheiros. Só os ficheiros alterados são enviados, e nada se copia enquanto uma reunião está a ser gravada.
- Google Drive, OneDrive e Dropbox precisam do ID de cliente de uma aplicação registada no serviço (não é segredo). Ver [cloud-setup.pt.md](cloud-setup.pt.md).
- Se o início de sessão expirar, a rede cair ou a conta estiver cheia, só a cópia para. A app diz porquê.

## Quando algo para

Se os resumos não se conseguem fazer (sem chave, chave recusada, sem crédito, sem ligação), tudo o resto continua: gravação, transcrições, compressão do áudio, armazenamento e limpeza. O estado passa a **Atenção** e a página Estado diz o que está em pausa e porquê. Os resumos são tentados outra vez automaticamente (com atrasos crescentes).

## Segura por desenho

- O áudio é escrito em ficheiros de 60 segundos e gravado de segundo a segundo. Uma falha ou um corte de energia perde no máximo um segundo.
- Depois de uma falha, a reunião inacabada é encontrada no arranque seguinte e processada normalmente.
- Cada parte da transcrição é guardada à parte. Se o computador for usado, o trabalho para logo e continua depois do mesmo sítio.
- O áudio só é comprimido (Opus) depois de existir a transcrição, e os ficheiros em bruto só são apagados depois de o comprimido ser lido de volta e verificado.
- Os trabalhos que falham são repetidos com atrasos crescentes. O áudio nunca é apagado antes de existirem a transcrição e o resumo.

## Atualizações
A app procura versões novas de forma automática. Por defeito, também as instala de forma automática, num momento calmo.

- **Quando:** pouco depois do arranque e depois a cada 24 horas. Uma verificação falhada é repetida após 15 minutos. O botão **Verificar**, no cartão **Versão e atualizações** de **Sobre**, verifica de imediato.
- **Onde aparece:** no mesmo cartão, como "Nova versão disponível". Durante a descarga mostra a percentagem.
- **Instalação:** por defeito, a versão nova é instalada de forma automática num momento calmo: sem gravação e sem trabalho em espera. O interruptor **Instalar sozinha**, no cartão **Atualizações** de **Sobre**, desliga-o; o botão **Atualizar** descarrega e instala depois de um clique. Nos dois casos, a janela e o núcleo da instalação são fechados primeiro, o instalador corre e a app volta a arrancar. Se a versão nova não arrancar, é reposta a anterior, e uma versão que falhou não é instalada outra vez de forma automática.
- **Condições:** nunca durante uma gravação; a soma SHA-256 tem de coincidir e o instalador é retido e a assinatura é verificada de novo mesmo antes de correr (o certificado esperado).
- **O que é enviado:** um pedido ao GitHub (`api.github.com`; as descargas vêm dos servidores de ficheiros do GitHub) com o nome `CallScribe-updater`. Sem dados de reuniões nem cookies. Não é preciso token, e um token do GitHub guardado nunca é enviado às versões públicas.
- **Desligar:** em **Sobre**, cartão **Atualizações**, desligar **Procurar atualizações**. **Verificar a cada (horas)** muda a frequência (1 a 720). O botão **Verificar** continua a funcionar.

## Privacidade: o que sai do computador

Por defeito, só o texto da transcrição é enviado a terceiros; a cópia opcional na nuvem pode enviar também transcrições e resumos. O que sai, e quando:

- **O texto da transcrição** vai para o fornecedor de resumos de forma automática, depois de definida uma chave: para o resumo, o título da reunião e os nomes de quem fala. O áudio não é enviado. Sem chave, nada é enviado.
- **Atualizações:** a app pergunta ao GitHub se há uma versão nova, de forma automática, uma vez por dia. Pode ser desligado. A versão nova é instalada de forma automática num momento calmo, salvo se o interruptor **Instalar sozinha** (Sobre) estiver desligado. Ver [Atualizações](#atualizações).
- **Descargas:** os modelos de reconhecimento de voz e de separação de vozes são descarregados quando são precisos pela primeira vez (Hugging Face e GitHub; num computador com placa NVIDIA, também PyPI).
- **Cópia na nuvem (opcional):** vem desligada. Depois de ligada, copia transcrições, resumos e notas de forma automática. O áudio só é copiado se o respetivo interruptor também estiver ligado (vem desligado).
- **Relatório de problemas:** a app nunca o envia.

## Comunicar um problema

Em **Sobre**, **Comunicar um problema**: a app não envia nada. A janela mostra o que entra no relatório (definições e registo censurados, mais os ficheiros juntos à mão, que não são censurados). **Guardar zip** cria o ficheiro e abre a pasta; **Copiar texto** copia-o. Depois pode ser anexado a um problema no GitHub.

![Comunicar um problema](screenshots/pt/report.png)

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](../LICENSE).
