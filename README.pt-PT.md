<div align="center"><a name="readme-top"></a>

<img src=".github/capa.png" alt="KCU Estúdio" width="100%">

# KCU Estúdio

**O estúdio de vídeo com IA que corre no teu PC.**

[English](README.md) · **Português (Portugal)** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideias](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Índice</kbd></summary>

- [O que é e para quem](#o-que-é-e-para-quem)
- [O que precisas](#o-que-precisas)
- [Instalar](#instalar)
- [A primeira abertura](#a-primeira-abertura)
- [O Início](#o-início)
- [🙋 Pessoal](#-pessoal)
- [🔁 Copy & Paste](#-copy--paste)
- [🌑 Dark](#-dark)
- [✂️ Editor](#️-editor)
- [Legendas e voz no teu PC](#legendas-e-voz-no-teu-pc)
- [O assistente e a tua conta de IA](#o-assistente-e-a-tua-conta-de-ia)
- [Publicar e canais](#publicar-e-canais)
- [Dinheiro](#dinheiro)
- [Planos](#planos)
- [Atualizações](#atualizações)
- [Privacidade](#privacidade)
- [Perguntas frequentes](#perguntas-frequentes)
- [Quando algo não funciona](#quando-algo-não-funciona)
- [Pedir ajuda](#pedir-ajuda)
- [A chegar](#a-chegar)
- [O que há de novo](#o-que-há-de-novo)
- [💬 Comunidade](#-comunidade)
- [Licença e marca](#licença-e-marca)

</details>

> Esta página é o guia do KCU Estúdio: o que cada parte faz e como se usa. O código não é público.

**[🌐 Página do KCU Estúdio](https://lab.gguerreiro232.com/estudio/)** · **[🛒 Ver os planos](https://lab.gguerreiro232.com/estudio/#precos)** · **[⬇️ Instalador](https://github.com/KCU-Estudio/kcu-studio/releases/latest)**

Versão atual: **1.9.9** (20/12/2026) · Windows 10 ou 11 · em beta, com atualizações automáticas incluídas.

![O Editor do KCU Estúdio com um vídeo montado](docs/editor-montado.webp)

## O que é e para quem

O KCU Estúdio é uma aplicação para Windows que leva um vídeo da ideia ao ficheiro pronto a publicar. Junta no mesmo sítio o que costuma estar espalhado por várias ferramentas: edição, legendas, vozes, pesquisa de vídeos que resultaram e títulos.

É para quem faz vídeos para o YouTube, o TikTok ou o Instagram:

| Se tu… | Começa por |
|---|---|
| gravas a falar para a câmara | 🙋 **Pessoal** |
| queres refazer vídeos que já resultaram, com a tua marca | 🔁 **Copy & Paste** |
| tens um canal sem rosto e queres filmes longos | 🌑 **Dark** |
| preferes montar tudo à mão | ✂️ **Editor** |

```mermaid
flowchart LR
    ideia["💡 Ideia, link<br/>ou gravação tua"] --> estudio{{"🎬 KCU Estúdio"}}
    estudio --> dark["🌑 Dark<br/>filmes longos<br/>14 etapas"]
    estudio --> copy["🔁 Copy & Paste<br/>virais refeitos<br/>com a tua marca"]
    estudio --> pessoal["🙋 Pessoal<br/>tu gravas, ele edita<br/>com o teu molde"]
    dark & copy & pessoal --> editor["✂️ Editor<br/>cortes, legendas,<br/>cor e títulos"]
    editor --> pronto["📤 Pronto a publicar"]
```

## O que precisas

| | |
|---|---|
| **Sistema** | Windows 10 ou 11. Não há versão para Mac nem para Linux. |
| **Uma key** | Só para os planos pagos e para as 12 horas grátis do Completo. O plano Grátis não pede key nem cartão. |
| **Placa gráfica** | Não é obrigatória para as legendas e a voz: com placa são mais rápidas, sem placa correm no processador, mais devagar. |
| **Espaço em disco** | Conta com 10 GB livres. O instalador tem 0,3 MB e descarrega cerca de 1 GB. As legendas no PC são mais 486 MB, e só quando carregas no botão. |
| **Conta de IA** | Só para o assistente e o agente: uma conta Claude (Pro ou Max), paga à parte. |
| **Internet** | Para instalar, ativar a key, pesquisar canais, publicar e falar com o assistente. As legendas e as vozes «no PC» funcionam sem Internet depois de descarregadas. |

## Instalar

1. Abre a página do **[instalador](https://github.com/KCU-Estudio/kcu-studio/releases/latest)** e descarrega `KCU-Estudio-Instalar.exe`.
2. Corre o instalador. Se tens uma key, cola-a; se não tens, deixa em branco e ficas com o plano Grátis.
3. No fim, o KCU Estúdio abre no teu navegador, a correr no teu próprio PC.

Já o tens instalado? Não precisas de fazer nada: ele atualiza-se sozinho.

## A primeira abertura

1. **Prepara o teu Estúdio.** Dizes que vídeos queres fazer e entras logo no estúdio certo.
2. **Relatórios de erros, avisos e YouTube.** O mesmo ecrã pergunta um passo de cada vez. Nada é enviado sem o ligares.
3. **A conta de IA.** Para o assistente trabalhar contigo precisas de uma conta Claude (Pro ou Max). As chaves de serviços guardam-se em **Conta & ligações › Chaves privadas**.
4. **O primeiro vídeo.** O Início mostra o bloco «Para começar», com os passos do estúdio por onde começas.

Em cada página há um **?** no canto: explica para que serve essa página em três linhas e dá uma dica.

## O Início

![O Início do KCU Estúdio](docs/inicio.webp)

O que encontras:

- **Continuar:** o último trabalho em que mexeste, no topo.
- **Precisa de ti:** o que está à espera da tua aprovação.
- **Novidades do Estúdio:** o que mudou em cada versão.
- **Para começar:** os teus primeiros passos, um de cada vez, com o botão «Fazer agora».
- **Os teus projetos:** aquilo em que mexeste por último, em qualquer estúdio.
- **Procurar** (Ctrl K): escreves o que queres fazer e carregas em Enter.
- **Criar** (o «+» em baixo): escolhes em que estúdio começa o vídeo novo.
- **Trabalho**: um palco por canal, onde vês quem está a fazer cada vídeo, quem está à tua espera e quando um vídeo fica pronto.

![O ecrã Trabalho, com a equipa de cada palco](docs/trabalho.webp)

No separador **Números dos canais** tens os teus canais e redes lado a lado, e em **Atividade e atalhos** a tua semana, a meta e os atalhos.

![Números dos canais](docs/numeros-dos-canais.webp)

## 🙋 Pessoal

**O que faz.** Tu gravas, o Estúdio edita com o teu molde. O molde guarda o teu estilo: cortes, ritmo, legendas e música.

![Estúdio Pessoal](docs/pessoal.webp)

**Como se usa**

1. **Envias a gravação**, do telemóvel ou da webcam, sem cortar nada. Arrastas o vídeo ou clicas para o escolher. O molde Básico já vem escolhido.
2. **O Estúdio edita:** corta as pausas e põe legendas com o teu molde.
3. **Vês e publicas:** mudas o que quiseres e o vídeo sai para o teu canal quando disseres que sim.

Não tens uma gravação à mão? Há um vídeo de exemplo para experimentar.

Também podes usar **«Diz ao agente o que queres»**, no Pessoal, no Copy & Paste e no Dark: escreves por palavras tuas, com links e imagens, ele mostra o que percebeu e só começa quando disseres «É isto».

**As páginas**

| Página | Para quê |
|---|---|
| **Criar** | Novo vídeo: envias uma gravação e ela sai editada com o teu molde. |
| **Fila** | As gravações que estão a ser editadas e as prontas a publicar. |
| **Pesquisa** | Analisar um canal para ver o que lhe dá mais vistas e descobrir canais em alta no teu tema. |
| **Estilos** | O teu molde de edição. Se o mudares, os vídeos já feitos ficam como estão. |

**O que sai no fim.** O teu vídeo editado, pronto a rever e a publicar.

## 🔁 Copy & Paste

**O que faz.** Encontra os vídeos que mais rebentaram numa página e ajuda-te a refazê-los com a tua marca: título novo, cortes, legendas e a tua voz.

![Estúdio Copy & Paste](docs/copy-paste.webp)

> **Sê honesto contigo.** Um vídeo quase igual ao original pode custar-te o canal. O Estúdio diz-to no próprio ecrã: reciclar só resulta se o vídeo ficar mesmo diferente.

**Como se usa**

1. **Cola o link de uma página** do YouTube, TikTok ou Instagram. Também podes juntar vídeos que já tens no PC.
2. **Escolhe os vídeos** que queres reciclar.
3. **Recebe os shorts**, com título e descrição novos. Ficam na fila e saem às horas que escolheres para cada canal.

**As páginas**

| Página | Para quê |
|---|---|
| **Criar** | Escolher os vídeos, dar-lhes nome novo e prepará-los. |
| **Fila** | Os vídeos gerados e os que estão a publicar, à hora de cada canal. |
| **Pesquisa** | Canais virais e recentes, do mais visto ao menos visto. |
| **Estilos** | O template que vai por cima de cada vídeo: é ele que lhes dá a tua marca. |
| **Referências** | Os canais e páginas que guardaste para seguir. |

**O que sai no fim.** Shorts prontos, na fila de cada canal. Nada é publicado sem dizeres que sim.

## 🌑 Dark

**O que faz.** Filmes longos para canais sem rosto, da ideia ao envio. O filme passa por **14 etapas**, e cada etapa só fecha com prova de que ficou feita.

![Criar um filme no Dark](docs/dark-criar.webp)

**Como se usa**

1. Em **Criar**, respondes a 5 perguntas, ou escolhes uma ideia já pronta. Há três maneiras: **Completo** (as 14 etapas), **Rápido** (escolhes um modelo e o formato, escreves uma nota e o agente faz o resto) e **Ideias** (as que guardaste para mais tarde).
2. O Estúdio faz cada etapa, mostra o que fez e espera por ti nas que pedem a tua aprovação.
3. Na **Fila** vês o que falta em cada filme e continuas de onde ficou.

![A fila de filmes do Dark](docs/dark-fila.webp)

Na barra de cada filme, cada risco é uma etapa: **dourado** = feita com prova, **dourado claro** = à tua espera, **vermelho** = erro.

**As 14 etapas**

| # | Etapa | O que acontece |
|---|---|---|
| 1 | Guião e áudio | O guião, com gancho nos primeiros 5 segundos, e a narração. |
| 2 | Estilo pronto | Fica fixado o estilo do filme, com uma amostra de 45 a 60 segundos. |
| 3 | Legendas | Escolhes o estilo da legenda que fica no vídeo. O ficheiro `.srt` para o YouTube sai sempre. |
| 4 | Cor | A cor do filme inteiro: cenas, cartões e animações iguais. |
| 5 | Textura de filme | Grão, vinheta e a tremulação leve de projetor. |
| 6 | Som | Voz limpa, música baixa e efeitos; o volume da voz fica normalizado. |
| 7 | Cartões no ecrã | O que entra por cima das cenas no segundo em que a narração fala disso. |
| 8 | Destaques de nome e número | A etiqueta que aparece quando a narração cita um lugar, uma data ou um nome. |
| 9 | Respiro e enquadramento | Pausa no preto entre capítulos e barras de cinema. |
| 10 | Transições nos cortes | O que acontece na troca de uma cena para a outra. |
| 11 | Quando a transição aparece | Em todos os cortes, de tempos a tempos ou só nos capítulos. |
| 12 | Texturas por cima | Poeira, papel, VHS ou luz por cima do filme inteiro. |
| 13 | Montagem final | Conferes o resumo e sai o ficheiro final, verificado. |
| 14 | Rever e enviar | Controlo de qualidade, miniatura e agendar no YouTube pelo Estúdio. |

**As páginas**

| Página | Para quê |
|---|---|
| **Criar** | Filme novo: Completo, Rápido ou a partir das Ideias. |
| **Fila** | Os filmes, a **Linha do tempo** (voz, legendas, cenas, cartões, destaques e transições em pistas) e **Fotos e material**. |
| **Pesquisa** | Vídeos que explodiram em canais pequenos e sem rosto: prova de que a ideia é forte. |
| **Estilos** | Mais de 1300 vídeos feitos com IA, cada um com o seu prompt, e as receitas do Dark para vídeo longo (16:9) e Shorts (9:16). Também podes ensinar um estilo com um vídeo de exemplo. |
| **Canal e estratégia** | Análise do canal com nota de 0 a 10 em cada parte, clonar o que funciona num canal de referência e o passo a passo até ao primeiro vídeo. |

![A pesquisa de canais do Dark](docs/dark-pesquisa.webp)

Também crias um estilo teu, a partir de um vídeo de que gostas ou com o agente:

![Criar um estilo no Dark](img/dark-modelos.webp)

**O que sai no fim.** O filme final, as legendas em `.srt`, a miniatura e o envio agendado.

## ✂️ Editor

**O que faz.** Um editor de linha do tempo dentro do Estúdio. Vem em todos os planos, sem limite de horas.

![O painel do Editor](docs/editor-painel.webp)

**As páginas do Editor:** Painel, Projetos, Realizador, Cortes, Vozes, Biblioteca, Exportações e Uso.

### A linha do tempo

![A linha do tempo do Editor, com os modelos de título](docs/editor-linha-do-tempo.webp)

1. Abre ou cria um projeto em **Projetos**. Escolhes o formato (por exemplo 9:16).
2. À esquerda tens o que podes pôr no vídeo: **Multimédia, Áudio, Texto, Legendas, Elementos, Efeitos, Transições e Filtros**.
3. Arrastas para a linha do tempo, acertas nas propriedades à direita e vês o resultado ao centro.
4. O botão **Assistente** ajuda a montar. No fim, **Exportar**.

### Modelos prontos

Seis modelos que montam o vídeo num clique: **Reels/TikTok, Intro de YouTube, Promoção de produto, Antes e depois, Citação e Tutorial**. Depois trocas o fundo pelo teu vídeo e mudas os textos.

### Resultados

![O ecrã Resultados](docs/resultados.webp)

O antes e o depois de cada modelo pronto, lado a lado, com o tempo de montagem e os passos que farias à mão. Foram medidos por nós numa instância de teste, com vídeos de exemplo.

### Realizador

![O Realizador](docs/editor-realizador.webp)

Do pedido ao vídeo, em 4 passos:

1. Escreves a ideia.
2. Recebes o conceito, o guião e o storyboard por cenas.
3. Mudas o que quiseres e aprovas.
4. A voz, as imagens, a música e a montagem fazem-se sozinhas. Vês o vídeo no editor e exportas.

### Cortes

![Os Cortes](docs/editor-cortes.webp)

Tira os melhores momentos de um vídeo longo e deixa-os prontos para o telemóvel.

1. Cola o endereço de um vídeo, ou escolhe um ficheiro.
2. Escolhe a língua das legendas.
3. Carrega em **Criar cortes**.

## Legendas e voz no teu PC

- **Legendas.** O Estúdio ouve a voz do vídeo e escreve as legendas com o tempo de cada palavra, em português, inglês e mais 13 línguas.
- **Voz.** Escolhes a voz. As que dizem «no PC» são feitas no teu computador e, depois de descarregadas, funcionam sem Internet. As outras precisam de Internet: o texto da narração vai para o serviço que as faz.
- **As legendas** não têm custo por uso e, depois de descarregadas, funcionam **sem Internet**.
- **Só descarregam quando carregas no botão.** O Estúdio diz o tamanho antes (as legendas são 486 MB) e confere cada ficheiro antes de o guardar.
- Com placa gráfica são mais rápidas; sem ela, correm no processador.
- **Mais vozes** (desde a 1.9.7): cada uma só descarrega quando carregas no botão, e antes vês o tamanho e o tempo.

## O assistente e a tua conta de IA

- O assistente trabalha contigo dentro do Estúdio: ajuda a montar no Editor e responde no Início.
- **Não tem limite do nosso lado**, porque usa a tua própria conta de IA.
- Para o agente trabalhar contigo precisas de uma conta **Claude (Pro ou Max)**, paga à parte.
- O que pedes ao assistente é tratado pelo serviço de IA da tua conta.
- **Outro serviço de IA compatível** (desde a 1.9.7): endereço, chave e modelo, com «Testar ligação». A chave fica só no cofre do teu PC e só vai para o endereço onde a colaste; na Internet o endereço tem de começar por `https://`.

## Publicar e canais

![As Publicações](docs/publicacoes.webp)

- **Publicações** junta o **Calendário**, o **Histórico**, a **Meta** e os **Avisos no telemóvel**. Os vídeos ainda na fila arrastam-se para outro dia.
- Para publicar num canal, tens primeiro de o **ligar** (o Estúdio avisa quando um canal ainda não está ligado ao YouTube).
- Cada vídeo sai à hora que escolheste para o canal.
- **Nada é publicado sem dizeres que sim.**

## Dinheiro

![A área Dinheiro](docs/dinheiro.webp)

| Página | Para quê |
|---|---|
| **Resumo** | Quanto ganhaste com os convites e o próximo passo. |
| **Convida e ganha** | O teu link. Ganhas 40 % do primeiro pagamento de cada amigo que compre por ele, e o teu amigo tem 10 % de desconto. O link aparece depois de ativares uma key comprada na Whop. |
| **Monetizar** | Formas de ganhar dinheiro com cada estúdio, passo a passo. |
| **Desafios** | O desafio do mês. Ainda não começou. |

![Convida e ganha no KCU Estúdio](img/convida.webp)

## Planos

Há três planos. Os pagos são ao mês ou ao ano.

| Plano | O que abre |
|---|---|
| **Grátis** | O Editor, o Pessoal e os Cortes (até 3 por vídeo). Sem key, sem cartão e sem prazo. |
| **Criador** | Tudo o que o Grátis tem, mais Cortes sem limite, vozes avançadas, legendas noutras línguas, publicação agendada e o «Trabalho». |
| **Completo** | Tudo: também o Dark, o Copy & Paste e todas as músicas, sons, capas, transições e estilos. |

Para experimentares o Completo tens **12 horas de uso grátis**. O tempo só conta enquanto usas o Estúdio, e tens 14 dias para o gastar. Pede a key [na loja](https://whop.com/kcu-estudio-8e1c/).

Se um plano pago acabar, passas ao Grátis e o teu trabalho continua todo lá. Quem já tinha um plano fica com o preço e com o que tinha.

Os preços mudam e por isso não estão aqui: vê a **[página do KCU Estúdio](https://lab.gguerreiro232.com/estudio/#precos)**, de onde segues para a compra.

## Atualizações

O Estúdio atualiza-se sozinho. Cada atualização vem assinada e é verificada antes de ser instalada. As novidades de cada versão aparecem no Início.

## Privacidade

- **Corre no teu PC.** O Estúdio abre no navegador, mas é o teu computador que faz o trabalho.
- **As legendas e as vozes «no PC»** são feitas no teu computador e não saem dele. Se escolheres uma voz da Internet, o texto da narração vai para o serviço que a faz.
- **Os projetos do Editor** ficam guardados no teu PC.
- **Relatórios de erros** só são enviados se aceitares.
- **O assistente** usa a tua conta de IA: o que lhe pedes é tratado por esse serviço.
- **A key** é conferida pelo nosso servidor de licenças, que também entrega as atualizações.

## Perguntas frequentes

**Funciona em Mac ou Linux?**
Não. É para Windows 10 ou 11.

**Quanto custa?**
Há um plano Grátis. Os preços dos outros estão na [página do KCU Estúdio](https://lab.gguerreiro232.com/estudio/#precos).

**Preciso de uma conta de IA?**
Só para o assistente e o agente. As legendas são feitas no teu PC.

**Preciso de placa gráfica?**
Não para as legendas e a voz: sem placa correm no processador, mais devagar.

**Posso experimentar antes de pagar?**
Sim. O plano Grátis não tem prazo, e o Completo tem 12 horas de uso grátis. Ver [Planos](#planos).

**O Estúdio publica sozinho?**
Só o que aprovaste, à hora que escolheste. Nada é publicado sem dizeres que sim.

**O código é aberto?**
Não. Há uma parte aberta à comunidade: os [estilos de vídeo](https://github.com/KCU-Estudio/kcu-estudio-comunidade).

## Quando algo não funciona

| O que vês | O que fazer |
|---|---|
| O Editor não abre à primeira | Na primeira vez demora uns minutos a preparar-se. Espera e carrega em «Tentar outra vez». |
| A Linha do tempo do Dark está vazia | Só se preenche a partir da etapa «Legendas». Vê nas etapas do filme o que ainda falta. |
| Um canal não deixa publicar | Ainda não está ligado. Carrega em «Ligar o canal». |
| Uma ferramenta não responde | Em Conta & ligações › Ferramentas, verde = instalado e pronto; o resto diz o que falta ligar. |
| Não sabes para que serve uma página | Carrega no **?** do canto. |

## Pedir ajuda

- 💬 **[Discord do KCU Estúdio](https://discord.gg/PB48nVT9Ze):** dúvidas e ajuda privada por ticket.
- 🐞 **Um erro?** Abre uma [issue com o modelo «Erro»](https://github.com/KCU-Estudio/kcu-studio/issues/new/choose).
- 💡 **Uma ideia?** Deixa-a nas [Discussions](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

## A chegar

Em preparação, sem data:

- **Criar a tua própria voz.**
- **Desafios do mês.**

## O que há de novo

### Versão 1.9.9 (20/12/2026)

- **Três planos em vez de cinco**, com um Grátis sem key e sem prazo. O Editor deixou de contar horas.
- **«Diz ao agente o que queres»:** escreves por palavras tuas, ele mostra o que percebeu e só começa quando disseres «É isto».
- **Voz nova:** escolhes a voz do agente e a das narrações. Números, datas e preços são lidos como se dizem.
- **Dark, Estilos:** mais de 1300 vídeos feitos com IA, cada um com o seu prompt.
- **O «Trabalho» e a Aparência refeitos**, e podes guardar os teus próprios temas.
- **Convidar vale mais:** 2 horas por cada amigo que experimente, até 5 amigos.
- **Computadores acabados de formatar:** o primeiro vídeo do Pessoal e a exportação do Editor já funcionam sem instalares mais nada.

### Versão 1.9.8 (15/12/2026)

- **Letra nova** nos títulos, botões e menus: mais limpa e mais fácil de ler, no tema claro, no escuro e no telemóvel.
- **Catálogo de estilos mais leve:** cada cartão mostra o próprio vídeo, e as ferramentas aparecem com as iniciais.
- **Instalação e atualizações mais pequenas** e mais rápidas de descarregar.
- Pequenas correções de segurança e de desempenho.

### Versão 1.9.7 (15/12/2026)

- **Ecrã «Trabalho»:** um palco por canal, onde vês quem está a fazer cada vídeo, quem está à tua espera e quando um vídeo fica pronto.
- **Percurso guiado** no Dark e no Realizador, com o «Resumo do plano» sempre à vista (ideia, duração, estilo, voz, língua e tempo previsto).
- **«Fazer noutra língua»:** o mesmo vídeo em português do Brasil, inglês ou espanhol, só com guião, voz e legendas novos.
- **Mais vozes no teu PC**, sem Internet depois de ativares (antes de descarregar dizemos o tamanho e o tempo).
- **Diagnóstico do PC** em Conta › Ferramentas: diz se o teu PC é recomendado, chega ou é fraco, e liga o Modo leve com um botão.
- **Outro serviço de IA compatível** (endereço, chave e modelo), com «Testar ligação». A chave fica só no cofre do teu PC e só vai para o endereço onde a colaste; na Internet o endereço tem de ser `https://`.
- **«Pesquisar factos»** antes do guião, com as fontes à vista: o guião só usa as que aprovares.
- **Ajuda em cada ecrã:** a caixa «O que este ecrã faz» e o «?» na barra de lado.

### Versão 1.9.6 (14/12/2026)

- **Preços novos, mais baixos, também dentro do Estúdio:** os ecrãs dos planos e a assinatura do Editor mostram os mesmos preços da [página](https://lab.gguerreiro232.com/estudio/#precos).

### Versão 1.9.5

- **Foco no vídeo:** o Editor é o centro de tudo, com uma imagem nova, dourada.
- **Modelos prontos num clique** e o ecrã **Resultados**.
- **Legendas e voz no teu PC.**
- **O Editor passa a contar horas.**
- **Dinheiro › Monetizar:** catálogo por estúdio.

### Versão 1.9

- **Uma só barra para tudo:** os separadores de cada estúdio passaram para a barra da esquerda.
- **Telemóvel e tablet arrumados.**
- **Atividade em tempo real**, com barra e o tempo que falta.
- **Relatórios de erros com o teu sim.**
- **Estilos da comunidade**, com o nome de quem os fez. [Cria o teu](https://github.com/KCU-Estudio/kcu-estudio-comunidade).

## 💬 Comunidade

| | |
|---|---|
| 💬 **[Discord do KCU Estúdio](https://discord.gg/PB48nVT9Ze)** | Conversa, tira dúvidas e pede ajuda privada por ticket. |
| 🛒 **[KCU Estúdio na Whop](https://whop.com/kcu-estudio-8e1c/)** | Planos, novidades e a tua chave. |
| 📸 **[Instagram @kcuu.lab](https://www.instagram.com/kcuu.lab/)** | As novidades saem primeiro aqui. |
| 🏠 **[KCU Estúdio no GitHub](https://github.com/KCU-Estudio)** | A organização do produto. |
| 💡 **[Ideias no GitHub](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)** | Propõe melhorias: as boas entram, com o teu nome. |
| ▶️ **[KCU Lab no YouTube](https://www.youtube.com/@KCUuLab)** | Vídeos completos, do início ao fim, sem cortes. |
| 🧩 **[Comunidade de estilos](https://github.com/KCU-Estudio/kcu-estudio-comunidade)** | Cria estilos de vídeo para o Estúdio, com o teu nome nos créditos. |

Gostas do que estamos a fazer? Deixa uma ⭐ neste repositório. Ajuda outras pessoas a encontrar o Estúdio.

## Licença e marca

O KCU Estúdio **não é código aberto**: aqui estão só a apresentação e o instalador. O nome KCU, os logótipos e todas as imagens desta página (os prints do Estúdio incluídos) são do KCU Lab, com **todos os direitos reservados**. Não podem ser copiados nem usados noutros produtos, páginas ou anúncios. Ver [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/VOLTAR_AO_TOPO-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-comunidade-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[loja]: https://img.shields.io/badge/Loja-Whop-FA4616?style=flat-square&labelColor=black
[loja-link]: https://whop.com/kcu-services/
[licenca]: https://img.shields.io/badge/licença-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCU-Estudio/kcu-studio?style=flat-square&labelColor=black&color=E2B04A&label=atualizado
