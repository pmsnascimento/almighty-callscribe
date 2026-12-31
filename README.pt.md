English: [README.md](README.md)

<p align="center"><img src="assets/logo.svg" width="96" alt="Almighty CallScribe"></p>

# Almighty CallScribe

**Gravar, transcrever e resumir reuniões online.** Uma aplicação na barra do Windows transcreve as chamadas no próprio computador; só o texto segue para o fornecedor do resumo.

Windows 10 e 11 · O áudio fica no computador · Utilização pessoal gratuita

## Capturas de ecrã

![A página Estado](docs/screenshots/pt/status.png)
![A janela que acompanha a reunião](docs/screenshots/pt/overlay.png)
![Um resumo](docs/screenshots/pt/meetings-summary.png)

## O que resolve

As chamadas não deixam tempo para notas. O CallScribe grava cada reunião e escreve depois a transcrição, as decisões e as tarefas.

## Como funciona

1. O uso do microfone por uma aplicação de reuniões (o Teams em primeiro lugar) inicia a gravação.
2. O microfone («Eu») e o áudio do sistema («Outros») são guardados em separado.
3. Com o computador parado, o áudio é transcrito localmente em português ou inglês.
4. A transcrição, nunca o áudio, é resumida e arquivada em Markdown.

## Funcionalidades

- **Automático:** começa e para com a chamada.
- **Duas vozes:** «Eu» e «Outros» identificados.
- **Resumos:** em português de Portugal e inglês britânico.
- **Processamento em repouso:** pausa quando o computador está em uso.
- **Pasta própria:** pode ser aberta como cofre do Obsidian.
- **Segura em falhas:** perde no máximo um segundo.

## Privacidade e dados

- Por defeito, o áudio e a transcrição ficam no computador.
- Com uma chave definida, o texto da transcrição, o título da reunião e os nomes seguem para o fornecedor do resumo.
- A cópia na nuvem é opcional e vem desligada, incluindo a do áudio. Depois de ligada, copia transcrições, resumos e notas.
- Procura diária de atualizações no GitHub (pode ser desligada). A versão nova é instalada de forma automática num momento calmo; o interruptor **Instalar sozinha** em **Sobre** desliga-o, e a instalação passa a precisar de um clique.
- Um token do GitHub guardado nunca é enviado às versões públicas.
- Os ficheiros de transcrição são descarregados na primeira utilização.
- As chaves ficam no Gestor de Credenciais do Windows.

## Idiomas

A interface está em ficheiros de idioma simples. É possível adicionar um idioma em falta sem alterar a aplicação. Ver [Adicionar um idioma](docs/manual.pt.md#adicionar-um-idioma).

## Aviso

São gravadas outras pessoas. Gravar pessoas exige o consentimento delas. Informar todos os participantes e obter o consentimento antes de gravar.

## Obter

Descarregar `CallScribe-Setup-<version>.exe` da [última versão](https://github.com/pmsnascimento/almighty-callscribe/releases/latest) e executar.

Início rápido: adicionar uma chave de fornecedor em **Definições** e entrar numa chamada.

Manual: [Português](docs/manual.pt.md) · [English](docs/manual.md).

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](LICENSE).

## Detalhes técnicos

C# · Python · reconhecimento de voz no dispositivo · GPU ou CPU
