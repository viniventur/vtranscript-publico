<div align="center">

<img src="imagens/icone.png" width="96" alt="O ícone do vTranscript: dois balões de conversa sobrepostos, como tintas no papel">

# vTranscript

**As suas reuniões, transcritas no seu computador.**

O vTranscript ouve o microfone e o áudio do sistema, transcreve enquanto a reunião acontece e reconhece quem fala.<br>
Cada reunião fica guardada com as suas notas e a ata, sem robô na chamada e sem conta.

<br>

[![Baixar para Windows](https://img.shields.io/badge/Baixar_para_Windows-0088B0?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCcgZmlsbD0nbm9uZScgc3Ryb2tlPSd3aGl0ZScgc3Ryb2tlLXdpZHRoPScyLjQnIHN0cm9rZS1saW5lY2FwPSdyb3VuZCcgc3Ryb2tlLWxpbmVqb2luPSdyb3VuZCc+PHBhdGggZD0nTTEyIDN2MTInLz48cGF0aCBkPSdtNyAxMCA1IDUgNS01Jy8+PHBhdGggZD0nTTUgMjFoMTQnLz48L3N2Zz4=)](../../releases/latest)
[![Baixar para Mac](https://img.shields.io/badge/Baixar_para_Mac-0088B0?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCcgZmlsbD0nbm9uZScgc3Ryb2tlPSd3aGl0ZScgc3Ryb2tlLXdpZHRoPScyLjQnIHN0cm9rZS1saW5lY2FwPSdyb3VuZCcgc3Ryb2tlLWxpbmVqb2luPSdyb3VuZCc+PHBhdGggZD0nTTEyIDN2MTInLz48cGF0aCBkPSdtNyAxMCA1IDUgNS01Jy8+PHBhdGggZD0nTTUgMjFoMTQnLz48L3N2Zz4=)](../../releases/latest)

![Windows 10 e 11](https://img.shields.io/badge/Windows-10%20%C2%B7%2011-4b4745?style=flat-square&labelColor=201E1D)
![Instalador de 99 MB](https://img.shields.io/badge/instalador-99%20MB-4b4745?style=flat-square&labelColor=201E1D)
![macOS 15.5 ou mais novo, Apple Silicon](https://img.shields.io/badge/macOS-15.5%2B%20%C2%B7%20Apple%20Silicon-4b4745?style=flat-square&labelColor=201E1D)
![DMG de 124 MB](https://img.shields.io/badge/DMG-124%20MB-4b4745?style=flat-square&labelColor=201E1D)
![Grátis](https://img.shields.io/badge/pre%C3%A7o-gr%C3%A1tis-4b4745?style=flat-square&labelColor=201E1D)
![Versão de teste](https://img.shields.io/badge/vers%C3%A3o-beta-4b4745?style=flat-square&labelColor=201E1D)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/reuniao-escuro.webp">
  <img src="imagens/reuniao-claro.webp" alt="A página de uma reunião de exemplo: a transcrição em tom de jornal, com quem falou e a hora de cada fala, e os falantes e os destaques ao lado">
</picture>

<p align="center">
  <a href="#baixar-e-instalar"><b>Baixar</b></a> &nbsp;·&nbsp;
  <a href="#primeiros-passos">Primeiros passos</a> &nbsp;·&nbsp;
  <a href="#as-chaves-das-ias">As chaves das IAs</a> &nbsp;·&nbsp;
  <a href="#o-que-ele-faz">O que ele faz</a> &nbsp;·&nbsp;
  <a href="#privacidade">Privacidade</a> &nbsp;·&nbsp;
  <a href="#perguntas-frequentes">Perguntas</a>
</p>

<details>
<summary><b>In English</b></summary>
<br>

vTranscript is a free desktop app for your meetings, for Windows and for Macs with Apple Silicon.
- It listens to your microphone and to the system audio: Meet, Teams, Zoom or any other app, with no bot joining the
  call.
- It transcribes as the meeting happens and recognizes who is speaking by their voice.
- It notices when a meeting starts (Teams, Zoom, Meet in the browser and others) and offers to record it, with a
  ready-made consent message to paste in the meeting chat.
- It keeps every meeting with your notes, which take the main screen and accept Markdown, sorted into folders and with
  its attachments (images, spreadsheets, PDFs). Select several meetings to move, copy, export or delete them at once.
- With your own key from OpenAI, Anthropic (Claude), DeepSeek or xAI (Grok), it writes the minutes, which you can
  correct with a plain instruction, and answers questions in a chat: about one meeting, with a "What did I miss" button
  while it happens, or about a folder, a selection or all of your meetings. The AIs follow the order you choose, and
  when one runs out of credit, rejects the key or is down, the next one takes over.

Transcription runs on your computer, on an NVIDIA graphics card (Windows only) or on the CPU, or in the cloud, through
OpenAI, xAI (Grok) or DeepSeek, with your own key.
There is no account and no server. The interface is in Brazilian Portuguese.
[Download the latest installer](../../releases/latest).

</details>

## Por quê

Transcrever uma reunião costuma pedir um robô que entra na chamada, uma conta num serviço e o áudio de todo mundo na
nuvem de alguém. O vTranscript ouve pelo próprio computador, como você ouve: o seu microfone e o som que sai dos
alto-falantes. A transcrição fica no seu disco, ao lado das notas que você escreve durante a reunião, e dá para achar e
exportar depois.

## Baixar e instalar

### No Windows

1. **Baixe** o `vTranscript_x.y.z_x64-setup.exe` na [página da versão mais recente](../../releases/latest).
2. **Abra o instalador.** Ele instala só para você, sem pedir administrador, em `%LOCALAPPDATA%\vTranscript`.
3. **Abra o vTranscript** pelo menu Iniciar. A primeira abertura pergunta onde transcrever e baixa o que a escolha
   precisa.

> [!IMPORTANT]
> O instalador ainda não tem assinatura de código, por isso o Windows pode mostrar **"O Windows protegeu o
> computador"**. Clique em **Mais informações** e depois em **Executar assim mesmo**.

- **O sistema:** Windows 10 ou 11, de 64 bits.
  - O WebView2 já vem no Windows 11; no 10, o instalador o baixa se faltar.
  - Para transcrever na placa de vídeo, é preciso uma NVIDIA com o driver atualizado.
- **O que a primeira abertura baixa**, conforme a escolha:

  | Onde transcrever | O que baixa | Tamanho |
  | --- | --- | --- |
  | Na placa de vídeo (NVIDIA) | o pacote da GPU (o cuBLAS e o cuDNN da NVIDIA) e o modelo large-v3-turbo | 1,4 GB e 1,6 GB |
  | No processador | o modelo small | 486 MB |
  | Na nuvem da OpenAI | nada | — |

  A nuvem é uma fila: a OpenAI, o Grok e o DeepSeek, e o computador, se o modelo estiver baixado. A ordem se ajusta em
  Configurações › Assistente. O download corre enquanto você termina a primeira abertura. Até o modelo chegar, o Ao
  vivo diz quanto falta.
- **O espaço em disco:**
  - o app instalado ocupa uns 320 MB;
  - na placa de vídeo, reserve mais uns 4 GB; no processador, mais 0,5 GB;
  - os outros modelos, de 78 MB a 3,1 GB, só baixam se você escolher um deles em Configurações › Gravação.

### No Mac

1. **Baixe** o `vTranscript_x.y.z_aarch64.dmg` na [página da versão mais recente](../../releases/latest), abra-o e
   **arraste o vTranscript para Aplicativos**.
2. **Abra o vTranscript.** O macOS diz que não conseguiu verificar o app e não o abre: ele ainda não é notarizado pela
   Apple.
3. Em **Ajustes do Sistema › Privacidade e Segurança**, no fim da página, clique em **Abrir Mesmo Assim** ao lado do
   vTranscript, digite a senha do Mac e clique em **Abrir Mesmo Assim** de novo no aviso seguinte.
4. **Permita o microfone e a gravação do áudio do sistema**, que o macOS pergunta na primeira abertura. No passo Áudio,
   o teste do áudio do sistema toca um som curto e confere que o vTranscript o ouviu. Se um teste não ouvir nada, o
   **Abrir os Ajustes** leva ao lugar da permissão.

> [!IMPORTANT]
> A cada versão nova, os passos 2 e 3 se repetem, porque o DMG novo vem da internet. As permissões do microfone e do
> áudio do sistema ficam. Quem usa uma IA responde de novo à pergunta do Keychain sobre cada chave: **Permitir
> Sempre**, com a senha do Mac.

- **O sistema:** um Mac com Apple Silicon (M1 ou mais novo) e o macOS 15.5 ou mais novo.
- **Onde transcrever:** no processador, com o modelo small, que a primeira abertura baixa (486 MB), ou na nuvem (a
  OpenAI, o Grok ou o DeepSeek). O large-v3-turbo fica no limite e pode não acompanhar a reunião ao vivo.
- **O espaço em disco:** o app instalado ocupa uns 320 MB, mais o modelo escolhido.

## Primeiros passos

1. **Teste o áudio.** A primeira abertura pede o microfone e o áudio do sistema, com um teste de volume de cada: fale, e
   toque um vídeo.
2. **Escolha onde transcrever.**
   - Com uma placa NVIDIA, o vTranscript sugere a placa de vídeo, com o modelo mais preciso.
   - Sem ela, ele sugere o processador, com o modelo small.
   - A nuvem não baixa nada, mas manda o áudio para a IA e pede a [chave](#as-chaves-das-ias) dela. A primeira
     abertura não pede chave: ela se cola depois, em Configurações › Assistente.
3. **Ensine o vocabulário:** os nomes de pessoas e de clientes e as siglas que a transcrição deve escrever certo.
4. **Comece a ouvir** com `Ctrl+Alt+T` (no Mac, `⌃⌥T`), de qualquer lugar do sistema, ou pelo "Começar a ouvir".
   - A reunião online ouve o seu microfone e o áudio do sistema; a presencial, só o microfone.
   - Mudou no meio (alguém entrou pela chamada, ou a sala esvaziou)? Troque o tipo embaixo do título do Ao vivo: a
     reunião continua, sem parar de ouvir.
   - Para parar, use o mesmo atalho ou o "Parar reunião", que fica no lugar do botão enquanto a reunião acontece.

> [!NOTE]
> Gravar uma reunião pede o aviso a quem está nela. Avise os participantes, e respeite quem não quiser ser gravado. O
> vTranscript ajuda: ao começar a gravar, ele traz um texto pronto para colar no chat da reunião.

## As chaves das IAs

A transcrição no computador não precisa de chave. A chave de uma IA só entra em três casos:
- **a ata;**
- **o chat,** sobre uma reunião ou sobre várias;
- **a transcrição pela nuvem,** se você a escolher.

O vTranscript fala com quatro IAs, cada uma com a chave dela: a OpenAI, o Claude (da Anthropic), o DeepSeek e o Grok
(da xAI). Uma basta. Com mais de uma, elas formam uma fila, e quando a da vez falha, a próxima responde (veja
[Usa as IAs na sua ordem](#o-que-ele-faz)). O Claude não transcreve.

O pagamento vai para a sua conta em cada IA, por uso. Numa reunião de 1 hora, a ata custa uns US$ 0,07 no modelo padrão
da OpenAI, e cada pergunta ao chat, uns US$ 0,003. Uma pergunta sobre várias reuniões custa até uns US$ 0,015.

Na OpenAI, que vem primeiro na fila:

1. **Crie uma conta na plataforma da OpenAI**, em [platform.openai.com](https://platform.openai.com). Ela é separada do
   ChatGPT: a assinatura do ChatGPT Plus não vale aqui.
2. **Ponha créditos**, em [Billing](https://platform.openai.com/settings/organization/billing/overview). É pré-pago, e o
   mínimo que a OpenAI pede já dá para muitas atas.
3. **Crie a chave**, em [API keys](https://platform.openai.com/api-keys), com o "Create new secret key". Copie a chave,
   que começa com `sk-`: ela só aparece uma vez.
4. **Cole a chave no vTranscript**, na linha da OpenAI, em Configurações › Assistente, e clique em **Testar**.

O Claude, o DeepSeek e o Grok seguem o mesmo caminho, cada um na plataforma dele, também separada da assinatura do chat
e paga à parte: [platform.claude.com](https://platform.claude.com/settings/keys),
[platform.deepseek.com](https://platform.deepseek.com/api_keys) e [console.x.ai](https://console.x.ai). A chave se
cola na linha da IA.

As chaves ficam no Gerenciador de Credenciais do Windows ou no Keychain do Mac, uma por IA, e não num arquivo. Em
Configurações › Assistente, o histórico de custos mostra o que cada pedido custou e em qual IA, dia a dia, mês a mês,
com o total de cada uma.

## O que ele faz

- **Transcreve enquanto a reunião acontece.**
  - As falas aparecem poucos segundos depois de ditas, com quem falou e a hora.
  - A tela é das suas notas: elas e a transcrição ficam em abas, e quem fala acende numa faixa de iniciais. O `Ctrl+M`
    marca um momento.
  - Numa reunião online com caixa de som, a fala dos outros não volta pelo microfone como se fosse sua.
  - Na reunião presencial, só com o microfone, ele não divide a mesma pessoa em vários falantes e, no Windows, ouve sem
    os efeitos de áudio do sistema.
  - O tipo da reunião (online ou presencial) troca no meio dela, sem parar de ouvir. A reunião que teve fala nos dois
    fica como "Online e presencial".
- **Aceita Markdown nas notas.** `# título`, `- lista`, `1. lista`, `**negrito**` e `*itálico*` viram formatação,
  digitados ou colados de outro app. As exportações levam a formatação, sem os símbolos.
  - O `->` vira uma setinha (→).
  - O endereço de um site vira link com o espaço ou o Enter, e o clique abre no navegador. O Backspace logo depois
    desfaz, como no Word.
- **Avisa quando uma reunião começa.**
  - Quando o Teams, o Zoom, o Webex, o Slack, o GoTo, o Skype (no Windows), o FaceTime (no Mac) ou o navegador (o Meet
    e as outras reuniões na web) usa o microfone por mais de uns segundos, um aviso no canto da tela pergunta "Começou
    uma reunião?", com o **Gravar** e o **Agora não**.
  - O aviso não tira o foco de onde você está digitando e fecha sozinho em 20 segundos. Com um jogo, um vídeo ou uma
    apresentação em tela cheia, ele espera o fim.
  - O vTranscript precisa estar aberto, nem que seja só na bandeja (no Mac, na barra de menus). No Mac, ele espera com
    a tela bloqueada, mas não enxerga o Foco ("não perturbe").
- **Lembra de pedir o consentimento.** Ao começar a gravar, o vTranscript traz um texto pronto para colar no chat da
  reunião, com o **Copiar o aviso**. O texto é seu: ele se muda em Configurações › Gravação, onde o aviso e o lembrete
  também se desligam.
- **Reconhece as vozes.** Cadastre a sua voz e a de quem costuma estar nas reuniões, falando 12 segundos, e o vTranscript
  põe o nome nas falas. Uma voz que ele não conhece vira um "Falante 1" daquela reunião, que você pode nomear depois: o
  nome entra também na ata que já existe.
  - O nome se dá também durante a reunião, no Ao vivo: o clique no nome de uma fala, ou nas iniciais de quem falou, ao
    lado das abas, nomeia o "Falante 1" ou corrige quem a voz reconheceu, e as falas seguintes dele já chegam com o nome.
  - As vozes da reunião inteira são comparadas entre si enquanto ela acontece: a fala que ficou com a pessoa errada se
    acerta sozinha, e quem parecia dois "Falantes" vira um só.
  - Na dúvida, ele pergunta em vez de adivinhar: "O Falante 2 parece ser Ana", com a fala para conferir. Você confirma, diz
    que não é ou diz que é outra pessoa. Se dois "Falantes" parecem a mesma pessoa, ele pergunta se junta os dois.
  - A voz marcada para guardar se guarda quando a reunião termina, com todas as falas da pessoa.
- **Faz a ata,** com a [chave de uma IA](#as-chaves-das-ias).
  - Ela vem em tópicos, um assunto por vez, com os próximos passos no fim, cada um com o responsável e o prazo.
  - Depois de gerada, a ata é sua: ela se edita como um texto e se grava sozinha.
  - O **Ajustar a ata** corrige o que ela entendeu errado: diga o que mudar ("o que você entendeu como X é Y"), e só
    isso muda, com as suas edições.
  - Você escolhe o estilo (Conciso, Jornalístico ou Ata formal) e pode dar instruções só para aquela ata.
  - O "Parar e gerar ata" pede a ata quando a reunião termina. O "Parar", ao lado, para sem ela, e a ata se gera
    depois.
- **Continua a reunião parada.** O **Continuar**, no alto da página da reunião, a leva de volta ao Ao vivo, com as falas,
  as notas e os destaques de antes, e o que se diz depois entra no fim, no mesmo áudio. Uma linha marca cada volta
  ("Continuada em 16 dez, 09:12"). A ata que ela já tinha fica, com um aviso de que a parte nova não está nela.
- **Responde sobre a reunião,** com a [chave de uma IA](#as-chaves-das-ias).
  - A barra embaixo do Ao vivo e da página da reunião recebe perguntas como "quem ficou de mandar o contrato?". A
    resposta vem enquanto é escrita, com as falas citadas pela hora: o clique na citação mostra a fala na transcrição.
  - Durante a reunião, o **O que eu perdi** resume os últimos 5 minutos, começando pelo que perguntaram ou pediram a
    você. Os minutos se mudam em Configurações › Assistente.
  - O `/` no começo do campo abre as receitas: o Resumo, os Próximos passos e o E-mail de follow-up.
  - A resposta se copia ou vai para as notas, só com o texto ou com a hora das falas citadas, e as conversas ficam
    guardadas na reunião.
  - O **Expandir** abre o chat na tela toda, com as conversas numa coluna ao lado.
- **Responde sobre várias reuniões,** com a [chave de uma IA](#as-chaves-das-ias).
  - A barra embaixo da tela Reuniões recebe perguntas sobre todas as reuniões ("o que o cliente pediu nas últimas
    semanas?") ou, numa pasta, sobre as dela. Com o mouse em cima de uma pasta, o balão **Perguntar sobre…** já abre o
    chat dela.
  - Para perguntar sobre algumas, marque-as e use o **Perguntar sobre estas**.
  - Quando as reuniões cabem no pedido (umas 7 reuniões de 1 hora), elas vão inteiras. Quando não cabem, vão a lista
    de todas, os trechos que a busca acha com as palavras da pergunta e as atas.
  - As respostas citam a reunião e a fala, e o clique na citação abre a reunião naquela fala.
- **Usa as IAs na sua ordem.**
  - A ata e todos os chats seguem uma fila, em Configurações › Assistente: a OpenAI, o Claude, o DeepSeek e o Grok,
    nessa ordem, até você mudá-la pelas setas. Cada IA tem o modelo da ata e o do chat, e o **Usar** a tira da fila sem
    apagar a chave. A IA sem chave fica de fora.
  - Quando a IA da vez fica sem créditos, chega ao limite de gasto, recusa a chave ou fica fora do ar, o mesmo pedido
    passa para a próxima, com um aviso: "A OpenAI está sem créditos. Tentando pelo Claude…". Se a troca acontece no
    meio de uma resposta do chat, ela recomeça na próxima IA.
  - Embaixo da ata e de cada resposta, uma linha diz qual IA respondeu e com qual modelo.
  - A transcrição pela nuvem tem a fila dela: a OpenAI, o Grok, o DeepSeek e o No computador, que só entra com o modelo
    baixado. Ao vivo, o trecho que falhou vai à próxima, sem perder fala, e o Ao vivo diz quem passou a transcrever.
- **Guarda cada reunião.**
  - A lista mostra a duração e quem falou, com o filtro pelo título ou pelas pessoas.
  - O botão direito numa reunião abre o menu: renomear, mover para uma pasta, copiar a ata ou a transcrição, exportar,
    mandar para a lixeira.
  - A caixa de cada linha marca várias reuniões, para mover, copiar, exportar ou mandar para a lixeira de uma vez. O
    mover e a lixeira têm o **Desfazer**.
  - Tem destaques (citação, decisão, ação) e uma lixeira de 30 dias. O botão direito num destaque ou numa marca abre o
    menu dela: ir para a reunião ou para a fala, copiar o texto ou a citação, trocar o tipo, escrever a nota ou
    desmarcar, com o **Desfazer**.
  - O Importar áudio transcreve gravações e vídeos que você já tem.
  - Se você pedir, o áudio fica guardado, com um player na página da reunião. O **Tamanho das gravações**, em Reuniões,
    mostra quanto o áudio de cada reunião ocupa, e o **Abrir a pasta**, nas Configurações, abre a pasta das gravações.
  - O **Manter gravação**, na página da reunião, no Ao vivo ou no botão direito, guarda o áudio daquela reunião além do
    prazo.
- **Organiza em pastas.** As pastas ficam na barra lateral, e uma reunião entra em quantas você quiser, pelo
  **Adicionar à pasta**: na lista, na página da reunião ou no Ao vivo, desde o começo. Com uma pasta aberta, o Importar
  áudio já põe a reunião nela. A seta ao lado de Reuniões recolhe a lista das pastas.
- **Guarda os anexos.** A planilha que alguém mandou, o PDF da proposta, o print de um slide: eles entram pelo clipe,
  arrastados de uma pasta ou colados com o `Ctrl+V` (no Mac, `⌘V`), até 100 MB cada. As imagens abrem no próprio app,
  e os outros arquivos, no programa padrão do sistema.
- **Exporta** em PDF, DOCX, Markdown, TXT ou SRT, com a ata, as notas, os destaques e a transcrição. Com o áudio
  guardado, também em MP3.
- **Acha o que foi dito.** O `Ctrl+K` procura nas falas, nas notas, nas atas e nos títulos de todas as reuniões, sem
  acento e sem maiúsculas: "preco" acha "preço".
- **Acha as opções.** Nas Configurações, cada seção mostra as opções dela na coluna da esquerda, e o **Buscar** (ou o
  `Ctrl+F`) deixa só as que têm as palavras digitadas.
- **Avisa das versões novas.** Quando sai uma versão nova, a barra lateral mostra "Versão … disponível", e o clique
  abre a página dela aqui.
- **Cabe ao lado da reunião.** Com o `Windows` e as setas, a janela divide a tela com a chamada e encolhe até 440 × 400.
  Estreita, a barra lateral vira só ícones, e as colunas do lado dão lugar ao texto.
- **Tem tema claro, escuro e o liquid glass,** uma janela transparente com o desfoque do sistema.

![A lista das reuniões de exemplo, com a data, a duração e quem falou em cada uma](imagens/reunioes.webp)

![As notas de uma reunião de exemplo: a decisão e as tarefas, cada uma com o responsável](imagens/notas.webp)

![O passo Transcrição da primeira abertura: a placa de vídeo, o processador e a nuvem da OpenAI](imagens/transcricao.webp)

## Atalhos

| Atalho | O que faz |
| --- | --- |
| `Ctrl+Alt+T` | De qualquer lugar do Windows: começa a ouvir, ou para a reunião aberta |
| `Ctrl+M` | Na janela, durante a reunião: marca o momento |
| `Ctrl+K` | Na janela, de qualquer tela: abre a Buscar |
| `Ctrl+V` | Na página da reunião ou no Ao vivo, com uma imagem copiada (um print): anexa à reunião |
| `/` | No começo do campo do chat: as receitas |
| `Ctrl+A` | Em Reuniões, fora de um campo: marca todas as reuniões da tela |
| `Delete` | Em Reuniões, com o foco numa linha: manda a reunião (ou as marcadas) para a lixeira |
| `Shift+F10` | Com o foco numa reunião, numa pasta ou num destaque: abre o menu do botão direito |
| `Ctrl+F` | Nas Configurações: vai ao Buscar das opções |
| `Ctrl+Alt+=` / `Ctrl+Alt+-` | Com o liquid glass: menos ou mais transparente |
| `Ctrl+Alt+0` | Com o liquid glass: opaco |

No Mac, os atalhos são os mesmos, com o Control: `⌃⌥T`, `⌃M`, `⌃K`, `⌃F`, `⌃⌥=`, `⌃⌥-` e `⌃⌥0`. O print se cola com o `⌘V`,
como em qualquer app do Mac.

Fechar a janela só a esconde na bandeja, perto do relógio (no Mac, na barra de menus). Para sair, use o "Sair" do ícone
da bandeja ou, no Mac, o `⌘Q`: ele grava antes as notas e a ata que ainda não foram salvas.

## Privacidade

- **Sem conta, sem servidor, sem telemetria.** A rede só entra para baixar os modelos, para as IAs (a OpenAI, o Claude,
  o DeepSeek e o Grok), se você as usar, e para perguntar ao GitHub qual é a última versão do app (ao abrir e no máximo
  a cada 6 horas, sem mandar nada seu). O aviso de versão nova se desliga em Configurações › Privacidade e banco.
- **O áudio não sai do computador**, a não ser que você escolha a transcrição pela nuvem. Nesse caso, o áudio de cada
  trecho vai à primeira IA da fila da transcrição (a OpenAI, o Grok ou o DeepSeek), com a sua chave, e à próxima, se
  ela falhar.
- **O áudio só fica guardado se você ligar essa opção**, em Configurações › Gravação. Ele sai sozinho 30 dias depois de
  gravado; o prazo se muda ali. A reunião com o **Manter gravação** ligado fica fora do prazo e do "Apagar todo o
  áudio".
- **À IA, a ata e o chat levam só o texto:** a transcrição, com quem falou, as notas e as suas instruções (no
  Ajustar a ata, também a ata como está; no chat, a pergunta, a ata e a conversa). O chat de várias reuniões leva o
  texto das reuniões da pasta, das selecionadas ou de todas, até uns 500 mil caracteres. O áudio e os anexos nunca vão.
- **O que cada IA guarda:**
  - **A OpenAI:** a ata e o chat saem com o aviso para ela não guardar a resposta.
  - **O Claude:** guarda os pedidos por 30 dias e não os usa para treinar. Não transcreve.
  - **O Grok:** guarda os pedidos por 30 dias e não os usa para treinar.
  - **O DeepSeek:** pode usar os pedidos para treinar os modelos (a recusa é só por e-mail a eles) e guarda os dados na
    China. A documentação dele não diz por quanto tempo guarda o áudio. O app mostra esse aviso em Configurações ›
    Assistente.
- **A chave vale para as duas filas.** Uma IA com chave entra também na fila da transcrição, se a transcrição for pela
  nuvem e o Usar dela estiver ligado ali: o DeepSeek, por exemplo, passa a receber o áudio se as anteriores falharem.
  Para não mandar o áudio a uma IA, desligue o Usar dela na fila da transcrição.
- **O aviso de reunião só lê.** Para saber que um app passou a usar o microfone, o vTranscript lê o que o próprio
  Windows registra para acender o ícone do microfone na barra de tarefas; no Mac, pergunta ao Core Audio quais apps
  estão com o microfone. Ele não escreve nada ali e não guarda o que leu. E não grava sozinho: a gravação só começa
  quando você clica em **Gravar** ou usa o `Ctrl+Alt+T`.
- **Os anexos são cópias.** O original fica onde estava. O que veio da internet ou de um e-mail continua com a marca do
  Windows, e o Office o abre no Modo Protegido; no Mac, com a quarentena do Gatekeeper. Um programa ou um script
  anexado não abre pelo app, só pela pasta.
- **Os dados são seus.** Eles ficam em `%APPDATA%\br.com.viniciusventura.vtranscript\` (no Mac,
  `~/Library/Application Support/br.com.viniciusventura.vtranscript/`): o banco (`vtranscript.db`, um
  arquivo SQLite), a config, as vozes, o áudio guardado e os anexos. O "Apagar de vez" apaga a reunião do banco de
  verdade, e os anexos dela saem junto. As conversas do chat de várias reuniões perdem as citações dela, mas o texto das
  respostas fica até você apagar a conversa.

## Atualizar e desinstalar

- **Atualizar:** baixe o instalador novo nesta página e abra. Ele troca o app e mantém as reuniões, os modelos e as
  configurações. No Mac, arraste o vTranscript do DMG novo para Aplicativos e substitua o antigo.
  - O app não se atualiza sozinho, mas avisa: desde a 0.10.0, quando sai uma versão nova, a barra lateral mostra
    "Versão … disponível", e o clique abre a página dela aqui.
  - Numa versão anterior à 0.10.0, para saber das versões novas, use no GitHub o **Watch › Custom › Releases** desta
    página.
- **Fazer uma cópia dos seus dados:** saia do app (bandeja › Sair) e copie a pasta
  `%APPDATA%\br.com.viniciusventura.vtranscript\` (no Mac,
  `~/Library/Application Support/br.com.viniciusventura.vtranscript/`).
- **Desinstalar:** Configurações do Windows › Apps › vTranscript. Se você marcar o "Delete the application data", saem
  também as reuniões, os modelos e o pacote da GPU. No Mac, arraste o vTranscript de Aplicativos para o Lixo; para levar
  também as reuniões e os modelos, apague a pasta dos dados.

## Perguntas frequentes

<details>
<summary><b>É de graça?</b></summary>
<br>

Sim, o app é gratuito. Só as IAs cobram, cada uma na sua conta de lá, pelo que você usar: a ata, o chat e, se você
escolher, a transcrição pela nuvem.

</details>

<details>
<summary><b>Preciso de uma placa de vídeo?</b></summary>
<br>

Não. Sem uma NVIDIA, o vTranscript transcreve no processador com o modelo small, que acompanha a reunião na maioria dos
computadores. A placa de vídeo permite usar o large-v3-turbo, que erra menos nomes e termos. No Mac, a transcrição no
computador é sempre no processador.

</details>

<details>
<summary><b>Meus dados vão para algum lugar?</b></summary>
<br>

Não, se você transcreve no computador e não usa a ata nem o chat. Os dois mandam o texto da reunião à IA da vez (a
OpenAI, o Claude, o DeepSeek ou o Grok), com a sua chave. Veja [Privacidade](#privacidade).

</details>

<details>
<summary><b>Por que o Windows avisa na instalação?</b></summary>
<br>

O instalador ainda não tem assinatura de código, que é um certificado pago. Em "O Windows protegeu o computador", clique
em **Mais informações → Executar assim mesmo**. Para conferir se o arquivo é o publicado, compare o SHA-256 das notas da
versão com o do seu download, no PowerShell: `Get-FileHash .\vTranscript_*_x64-setup.exe`.

</details>

<details>
<summary><b>Por que o Mac não abre o app de primeira?</b></summary>
<br>

O app ainda não é notarizado pela Apple, que pede uma conta paga de desenvolvedor. Libere-o uma vez a cada versão em
Ajustes do Sistema › Privacidade e Segurança › **Abrir Mesmo Assim** (veja [No Mac](#no-mac)). Para conferir se o
arquivo é o publicado, compare o SHA-256 das notas da versão com o do seu download, no Terminal:
`shasum -a 256 vTranscript_*_aarch64.dmg`.

</details>

<details>
<summary><b>Como desligo o aviso de reunião?</b></summary>
<br>

Em Configurações › Gravação, desligue o **Avisar quando uma reunião começar**. O **Lembrete de consentimento** se
desliga ali também.

</details>

<details>
<summary><b>O download do modelo parou no meio. E agora?</b></summary>
<br>

Nada fica pela metade: cada arquivo só vale depois de conferido. Abra o app de novo e peça o download em Configurações ›
Gravação, ou no Ao vivo.

</details>

<details>
<summary><b>Funciona no Mac ou no Linux?</b></summary>
<br>

No Mac, sim, com Apple Silicon (M1 ou mais novo) e o macOS 15.5 ou mais novo (veja [No Mac](#no-mac)). No Mac com
processador Intel, não: as bibliotecas das vozes e do áudio só têm a versão para Apple Silicon. No Linux, também não.

</details>

<details>
<summary><b>Cadê o código?</b></summary>
<br>

O código-fonte não está aberto por enquanto. Este repositório guarda as versões e a documentação.

</details>

## Problemas e sugestões

Abra uma [issue](../../issues) ou fale comigo direto.

Se for um erro, conte o que você fazia na hora. Se puder, mande também o arquivo `vtranscript.log`, que fica em
`%APPDATA%\br.com.viniciusventura.vtranscript\logs\` (no Mac, em
`~/Library/Application Support/br.com.viniciusventura.vtranscript/logs/`).

## Licença

O vTranscript é gratuito, e todos os direitos são reservados: veja os [termos de uso](LICENSE). Os componentes de
terceiros que vão no instalador seguem as licenças deles: veja os [avisos de terceiros](AVISOS-DE-TERCEIROS.md).

As reuniões, as pessoas e as falas das capturas são inventadas.

<br>

<p align="center">
  <sub>Feito por <a href="https://viniciusventura.com.br">Vinícius Ventura</a> · Versão do Mac por Marina Paffer</sub>
</p>
