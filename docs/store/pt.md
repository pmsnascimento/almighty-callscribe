# Almighty CallScribe

## Descrição curta

Grava as reuniões online e escreve a transcrição e um resumo num computador com Windows.

## Descrição

Num dia cheio de chamadas é difícil ouvir, pensar e tirar notas ao mesmo tempo, e mais tarde ninguém se lembra de quem decidiu o quê. O CallScribe deteta quando uma aplicação de reuniões (em primeiro lugar o Teams) usa o microfone e grava a reunião. Mais tarde, com o computador parado, escreve a transcrição e um resumo.

## Funcionalidades

- A gravação começa e termina sozinha com a reunião.
- Transcrição em português ou inglês, feita no próprio computador.
- Resumos em português europeu e inglês britânico, com decisões, ações, questões em aberto e ata.
- O processamento corre com o computador parado e para quando o computador volta a ser usado.
- As notas são ficheiros Markdown numa pasta própria, que pode ser aberta como cofre do Obsidian.
- Uma falha ou um corte de energia perde no máximo um segundo de áudio.
- Cópia opcional para Google Drive, OneDrive, Dropbox, WebDAV ou qualquer pasta.
- Na mesma janela: fornecedores de sumários e chaves, cópia na cloud, verificação do microfone, comunicação de problemas, exportação e importação das definições, outras línguas, tema claro e escuro.
- Se não for possível fazer os resumos, a gravação e as transcrições continuam.

## Privacidade

- Por defeito, o áudio fica no computador. Só sai se for ligada a cópia do áudio na nuvem (vem desligada).
- Depois de definida uma chave, o texto da transcrição vai para o fornecedor de resumos de forma automática. O áudio não é enviado.
- A app pergunta ao GitHub se há uma versão nova, de forma automática, uma vez por dia. Pode ser desligado. Por defeito, a versão nova é instalada de forma automática num momento calmo (sem gravação nem trabalho em espera); o interruptor "Instalar sozinha" está em Sobre.
- Os modelos de reconhecimento de voz e de separação de vozes são descarregados quando são precisos pela primeira vez.
- A app nunca envia o relatório de problemas.
- As chaves ficam no Gestor de Credenciais do Windows.
- Gravar pessoas exige o consentimento delas. Informar todos os participantes e obter o consentimento antes de gravar.

## Requisitos

- Windows 10 ou 11, com microfone. Não são necessários direitos de administrador.
- Internet para o primeiro descarregamento dos ficheiros de reconhecimento de voz e para os resumos.
- Uma chave de um fornecedor de resumos.
- A placa gráfica é usada quando funciona, mas não é obrigatória.
- Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa.

## Novidades na versão 0.9.26

- O núcleo arrancado pela janela passa a assinalar que iniciou bem: as cópias antigas de atualizações são apagadas e a atualização automática seguinte já não restaura a versão anterior.
- A atualização automática fecha primeiro a janela e o núcleo da instalação. Com a janela aberta, o instalador não a conseguia fechar e a versão anterior era restaurada. O restauro só para os programas desta instalação.

## Novidades na versão 0.9.25

- A atualização instala-se sozinha num momento calmo (sem gravação nem fila), com percentagem e um interruptor em Sobre.
- O instalador é retido e a assinatura é verificada de novo mesmo antes de correr; é aceite o certificado de reserva da suite.
- O token do GitHub nunca é enviado às versões públicas.

## Novidades na versão 0.9.24

- Página Estado: cartão "Última reunião" com a versão curta e o botão "Ler em voz alta".
- Reuniões: "Abrir pasta"; enquanto as vozes são separadas ou os nomes são procurados, a página mostra o que está a acontecer e atualiza sozinha.
- Monitorização: gráfico de linhas com CPU, memória, disco e I/O (ao vivo, 1 h, 24 h, 7 d), valores ao passar o rato e "Limpar histórico".
- Sobre: botões README, Versões e Ver as apps, "Copiar dados" e a linha da licença.

## Novidades na versão 0.9.23

- Página Cloud: campo do segredo de cliente (Google), botão Testar em todos os serviços e guia passo a passo.
- Exportar, importar e repor as definições, adicionar um ficheiro de língua, "Exportar inglês", "Processar agora" e "Abrir pasta".

## Novidades na versão 0.9.22

- Os fornecedores de sumários e as chaves, a cópia na cloud, a verificação do microfone e a comunicação de problemas estão agora na janela principal.
- A definição Tema funciona: claro, escuro ou como o Windows.
- Os estados das reuniões e o separador da transcrição estão traduzidos.
- Os níveis de som da janela da reunião aparecem num computador em português, e as caixas cortadas ou brancas estão corrigidas.

## Novidades na versão 0.9.21

- Os níveis de som da janela da reunião aparecem num computador em português.
- Botões, datas, listas e nomes deixam de aparecer cortados.
- Os manuais têm imagens novas e explicam o que sai do computador, e quando.
