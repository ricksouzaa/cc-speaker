# Registro de mudanças

Todas as mudanças que importam para quem usa o plugin `speak` ficam aqui. O formato segue o
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões seguem o
[Versionamento Semântico](https://semver.org/lang/pt-BR/). Cada versão tem a sua marca `vX.Y.Z` e a sua página em
[Releases](https://github.com/ricksouzaa/cc-speaker/releases), com as notas copiadas daqui.

## [Não lançado]

## [0.37.6] - 2026-12-26

### Corrigido
- **Cowl soa mais natural.** Continua dito como falam os aeromodelistas no Brasil, agora na forma escolhida de ouvido entre cinco, no lugar do "cou" da 0.37.4, que soava estranho.

## [0.37.5] - 2026-12-26

### Corrigido
- **PA18 soa melhor: "peá dezoito".** As duas letras agora saem emendadas, do jeito escolhido de ouvido, no lugar do "pê-á" da 0.37.4.

## [0.37.4] - 2026-12-26

### Corrigido
- **Palavras de aeromodelismo ganham pronúncia própria.** Piper sai "páiper", cowl "cou", aileron "ailerôn" e longarina "longarína", além dos plurais. PA18 sai "pê-á dezoito", escrito junto, com hífen, com espaço ou por extenso.
- **ESC é dito como uma palavra, "ésque", sem soletrar.** Vale para o controlador de velocidade e para a tecla Esc.

## [0.37.3] - 2026-12-18

### Corrigido
- **RENAVE é dito como palavra.** A sigla era soletrada letra por letra; agora sai "Renave", do jeito que se fala, como já acontecia com o RENAVAM.

## [0.37.2] - 2026-12-18

### Corrigido
- **CNPJ e ICMS saem inteiros.** A voz engolia o fim das duas siglas: CNPJ saía só "cê-ene-pê". Agora são ditas letra por letra, separadas, "cê-ene-pê-jóta" e "i-cê-eme-ésse", do jeito escolhido de ouvido. Vale também no plural (CNPJs), em minúsculas e dentro de um nome de classe (CnpjService).
- **"CPF/CNPJ" não some mais da fala.** Duas siglas separadas por barra eram confundidas com um caminho de arquivo e ficavam de fora; agora a barra é dita "ou": "CPF ou CNPJ", "PF ou PJ". Pares que formam um nome só, como TCP/IP, PIS/COFINS, ICMS/ST e OAB/SP, são ditos sem o "ou".

## [0.37.1] - 2026-12-08

### Corrigido
- **Mais cinquenta palavras em inglês do código soam como entre programadores.** Entre elas estão builder, provider, handler, header, query, profile, path, proxy, snapshot e environment, além dos plurais. Algumas já escolhidas ganharam um jeito melhor de falar, como password, contract e collection. Editor e interceptor mudam só dentro de um nome de classe, porque também são palavras do português.

## [0.37.0] - 2026-12-04

### Adicionado
- **Nomes emendados são lidos palavra por palavra.** Um nome de classe como PasswordPolicyService era dito como uma palavra só, comprida e embolada; agora sai "Password Policy Service", e cada palavra em inglês ganha a sua pronúncia. Siglas no meio do nome são soletradas, como em XMLHttpRequest. Nomes que já tinham pronúncia própria, como GitHub e RabbitMQ, ficam como estavam.

### Corrigido
- **Setenta palavras em inglês do código soam como entre programadores.** São nomes comuns em classes e componentes, como service, controller, policy, tenant, field, user, test e password, além dos plurais. Cada uma foi escolhida de ouvido entre três jeitos de falar. Item e role mudam só dentro de um nome de classe, porque também são palavras do português.

## [0.36.7] - 2026-12-01

### Corrigido
- **Board soa como entre programadores.** A voz abria o "o"; agora sai "bôurd", com o "ô" fechado, escolhido de ouvido.

## [0.36.6] - 2026-11-27

### Corrigido
- **JSON e Anthropic soam como entre programadores.** JSON era soletrado letra por letra; agora sai "djêison". Anthropic, que a voz lia como português, sai "êntrópic". Os dois foram escolhidos de ouvido.

## [0.36.5] - 2026-11-25

### Corrigido
- **RabbitMQ soa como entre programadores.** A voz lia o nome do jeito que se escreve; agora sai "rébit-eme-quiú" (e "Rabbit" sozinho, "rébit"), escolhido de ouvido.

## [0.36.4] - 2026-11-25

### Corrigido
- **A NFSe não termina mais com um S a mais.** Ela saía "eni-efi-essi-é", e a voz punha um chiado de S depois do último "é". Agora sai "ene-éfi-éci-é", que termina na vogal e foi escolhido de ouvido.

## [0.36.3] - 2026-11-25

### Corrigido
- **Documentos fiscais soam como se fala no Brasil.** NFe, BPe, NFCe, MDFe e NFSe saem com as letras do jeito brasileiro e o "é" no fim: "eni-efi-é", "bê-pê-é", "eni-efi-cê-é". Antes a voz lia a sigla como palavra ou, com hífen (NF-e), dizia "e" em vez de "é". O CTe sai "cêtê-é", que soou certo todas as vezes. DANFE, DACTE e SEFAZ são ditos como palavra, em vez de soletrados.

## [0.36.2] - 2026-11-23

### Corrigido
- **"Template" soa sempre igual.** A voz falava a palavra de dois jeitos na mesma fala: errado no começo da frase e certo no meio. Agora sai sempre "têmpleite" (e "têmpleites" no plural), escolhido de ouvido.

## [0.36.1] - 2026-11-19

### Corrigido
- **"Token" soa como entre programadores.** A voz lia como português; agora sai "tôuquen" (e "tôuquens" no plural), escolhido de ouvido.

## [0.36.0] - 2026-11-19

### Alterado
- **Resposta curta não ganha resumo: a voz lê a própria resposta.** Quando a resposta inteira cabe no tamanho do resumo (uma frase curta no tamanho pequeno, duas ou três no médio, um parágrafo no grande), o Claude não escreve mais a linha 🔊, que ficaria do tamanho da resposta, ou maior. O plugin lê a resposta inteira no lugar, e o aviso de "faltou a linha 🔊" não aparece por ela. O "Ouvir de novo" e o botão de pausar seguem a resposta inteira. Respostas maiores continuam com o resumo como antes.

## [0.35.11] - 2026-11-19

### Corrigido
- **Listas numeradas dizem o número de cada item.** Em "1. Data; 2. Horário", o número sumia da voz, com tabulação antes ou sem ela. Agora ele sai seguido de uma pausa curta: "um, Data; dois, Horário", como já acontecia com as listas marcadas com letras. Vale para "1." e "1)", também dentro de citações e títulos.
- **"Fail-open" e PgBouncer soam como entre programadores.** A voz lia os dois como português; agora saem "fêil-ôupen" e "pê-gê báuncer", escolhidos de ouvido.

## [0.35.10] - 2026-11-19

### Corrigido
- **Nomes de bibliotecas soam como se fala entre programadores.** Caffeine sai "cafín", driver sai "dráiver", Postgres sai "póst-grés" e commons-lang sai "cómons léng". Antes, a voz lia esses nomes como palavras em português. Flyway já soava bem e ficou como está. E "commons-lang3" entre crases não some mais da fala: sai "cómons léng três".

## [0.35.9] - 2026-11-19

### Corrigido
- **Listas marcadas com letras são lidas direito.** Em "a. item; b. item", a letra sozinha quase não saía na voz. Agora ela sai pelo nome, seguida de uma pausa curta: "á, item; bê, item". Vale para "a.", "b)" e "(c)" no começo da linha ou depois de dois-pontos e ponto e vírgula. Uma letra sozinha antes de ponto também sai pelo nome ("a opção b." vira "a opção bê."). Abreviações como "e.g." e "i.e." ficam como estão.

## [0.35.8] - 2026-11-18

### Corrigido
- **Palavras escritas em maiúsculas não são mais soletradas.** COMMON, SYSTEM, DEBUG, USER ou FALHA eram lidas letra por letra, como sigla. Agora, uma palavra de quatro a seis letras que está no dicionário do sistema (inglês ou português) é falada como palavra. Siglas de verdade, como IBGE, HTML e CNPJ, continuam soletradas, e as de duas ou três letras também (LOG, CPU). Sem dicionário no sistema, nada muda; o Linux costuma trazer um, e o Mac traz o de inglês.
- **Uma letra colada a um número sai com o nome da letra.** Em listas de requisitos, R1 a R19 saem como "érre um" a "érre dezenove"; antes a letra sozinha saía errada em alguns. Vale para qualquer maiúscula sozinha antes de um número, com ou sem hífen: H2, A4, S3, R-7.

## [0.35.7] - 2026-11-18

### Corrigido
- **O motor de voz não para mais quando uma limpeza do sistema remove o Python dele.** O ambiente do motor podia ficar sobre o Python do sistema, e um `apt autoremove`, depois de atualizar o Ubuntu, removia esse Python. A partir daí o plugin dizia que o motor não estava instalado. Agora o `speak install` usa sempre o Python que o uv guarda na sua pasta pessoal. Se o ambiente ainda estiver sobre o Python do sistema, mesmo funcionando, ele é refeito. O modelo e as vozes não são baixados de novo.

## [0.35.6] - 2026-11-17

### Corrigido
- **"Pipeline" soa mais natural: "páipi-láini", como se fala no Brasil.** O "páiplaine" da 0.35.5 ainda soava estranho. Vale também para "pipelines".

## [0.35.5] - 2026-11-17

### Corrigido
- **"Pipeline" é falado como em inglês, "páiplaine".** Antes, a voz lia como se escreve, algo como "pipelíni". Vale também para "pipelines".

## [0.35.4] - 2026-11-17

### Corrigido
- **CI e CD são falados em inglês quando o assunto é software.** CI sai como "si ai" (antes, "ceí"). CD sai como "si-dí" quando a mesma linha fala de CI ou de entrega de software (pipeline, deploy, build, esteira); fora disso continua "cedê", como no CD de música. E "CI/CD" escrito com barra não some mais da fala: antes era tomado por um caminho de arquivo.

## [0.35.3] - 2026-11-17

### Corrigido
- **A última palavra da frase não sai mais cortada.** Uma palavra longa no fim da frase às vezes perdia o final: "repositório" saía "reposito", ou nem saía. Agora a voz continua um instante a mais depois do fim de cada frase. A pausa entre as frases fica cerca de 0,3 segundo maior. Quem já tem o motor instalado recebe o ajuste sozinho, na próxima fala.

## [0.35.2] - 2026-11-16

### Corrigido
- **"Maven" é falado como em inglês, "mêivem".** Antes, a voz lia como palavra em português, "mávem".

## [0.35.1] - 2026-11-16

### Corrigido
- **"OK" é falado como "okei".** Antes, a voz dizia algo como "oco" em metade das vezes. Vale para "OK", "ok", "Ok" e "okay".

## [0.35.0] - 2026-11-16

### Alterado
- **A voz começa a falar mais cedo.** Com a máquina livre, a espera até o primeiro som de um resumo de duas frases caiu de cerca de 1,65 para cerca de 1,3 segundo. O motor agora liga enquanto o tocador e o resto do programa abrem, e não depois. E a fala guarda o ritmo do motor: na fala seguinte, ela começa já no primeiro áudio, sem parar antes para medi-lo, quando a máquina não está mais ocupada do que naquela vez e o motor respondeu no tempo de costume. Se a máquina ficar ocupada de repente, a voz volta a medir antes de tocar, e a fala continua indo até o fim sem parar no meio.

## [0.34.1] - 2026-11-16

### Corrigido
- **O aviso de quem fala mostrava o nome do ramo em vez do projeto.** Numa sessão que trabalha numa cópia de trabalho do git (worktree), cuja pasta costuma ter o nome do ramo, o aviso dizia "🔊 Jane falando em sobras-teste-bateria". Agora diz o nome do repositório ("🔊 Jane falando em smart-platform"), também quando a sessão está numa subpasta do projeto.

## [0.34.0] - 2026-11-16

### Alterado
- **O aviso de quem fala perdeu o "speak:" da frente.** Ele agora aparece logo acima do campo de texto, só com o ícone e quem fala ("🔊 Jane falando em projeto"), e some quando a fala acaba. Antes ele ficava na linha de status, embaixo do campo, onde o Claude Code sempre escreve o nome do plugin na frente e não deixa tirar. O `[-]` no fim da linha é do Claude Code e serve para recolher a faixa. No VS Code, que não tem essa faixa, nada muda.

## [0.33.2] - 2026-11-16

### Corrigido
- **A pausa longa e o recomeço depois de um ponto final.** O plugin cortava a fala em pedaços e pedia cada um ao motor separadamente. Entre um pedaço e outro ficava quase um segundo de silêncio, e a frase seguinte recomeçava do zero, como uma fala nova ("…da comunidade. [pausa] Das palavras…"). Agora a fala vai inteira ao motor, que passa de uma frase para a outra no ritmo de quem fala: as pausas entre frases caíram para 0,3 a 0,6 segundo, e o primeiro som continua chegando cedo. No Mac, que nunca foi testado num Mac de verdade, a fala continua indo em pedaços.
- **Mais termos de TI em inglês ditos do jeito certo.** Medimos como a voz diz 137 termos comuns de TI; 121 já saíam certos. Agora diff, feature, sidebar, runtime, parser, staging, insight, queue, response, update, login, issue e agent (e os plurais) também saem como se fala ("issue" saía "isso", "agent" saía "a gente"). Fetch continua como o motor lê: nenhuma grafia tentada melhorou.
- **Os verbos do HTTP não são mais soletrados.** GET, POST, PUT, DELETE e PATCH, em maiúsculas, saíam letra por letra, como siglas. Agora são lidos como palavras, e GET, PUT e DELETE com o som do inglês.

## [0.33.1] - 2026-11-16

### Corrigido
- Nada muda para quem usa a 0.33.0. Esta versão só corrige dois testes do projeto que, desde a 0.33.0, precisavam do `numpy` e falhavam nas máquinas de teste do GitHub, onde ele não está instalado.

## [0.33.0] - 2026-11-16

### Alterado
- **A voz começa a falar mais cedo.** O som agora sai enquanto o motor ainda gera o resto da frase, em vez de esperar a frase inteira ficar pronta. Com a máquina livre, a espera até o primeiro som de um resumo de duas frases caiu de cerca de 2,9 para cerca de 1,7 segundo. Com a máquina ocupada nada muda: a voz continua esperando juntar áudio suficiente para ir até o fim sem parar. No Mac, que nunca foi testado num Mac de verdade, a fala continua indo frase por frase.

### Corrigido
- **A pausa no meio da fala depois de uma primeira frase curta.** Quando a fala começava com uma frase curta ("Publiquei a versão nova:"), o resto podia demorar uns 3 segundos para vir, e a voz ficava calada no meio. Agora ela só começa quando dá para seguir sem parar.

## [0.32.0] - 2026-11-15

### Alterado
- **No terminal, o aviso de quem está falando voltou para logo embaixo do campo de texto**, onde ficava até a 0.22.0. Da 0.22.1 à 0.31.0 ele aparecia no canto direito do rodapé, onde quase não se via. O preço é o `speak:` na frente ("speak: 🔊 Jane falando agora"), que o Claude Code escreve antes de toda linha de status de plugin e não deixa tirar. No VS Code e nos aplicativos nada muda.

### Corrigido
- **"restart", "handoff", "branch", "branches" e "main" saem como se fala.** O motor lia "main" como "mãe" e tropeçava nas outras; agora o plugin as escreve do jeito que ele acerta, como já fazia com "plugin" e "commit".

## [0.31.0] - 2026-11-15

### Alterado
- **A voz padrão agora é a Jane** (da 0.28.0 à 0.30.0 era a Eve). Quem nunca escolheu uma voz passa a ouvi-la; para voltar à Eve, `/speak voice eve`. Quem tinha escolhido uma voz que continua no plugin fica com ela.
- Quem tinha guardada a Estelle, a Fantine, a Mary ou a Vera, que saíram em versões anteriores, também passa a ouvir a Jane.
- A Jane é a primeira da lista no painel e na ajuda: Jane, Eve e Lola; depois Rafael, Giovanni e George. Nada é baixado nesta atualização.

## [0.30.0] - 2026-11-15

### Quebra
- **A voz agora usa um modelo só, o maior.** A escolha entre o modelo maior e o normal, que existia desde a 0.25.0, saiu: `/speak model` e a linha "Modelo da voz" do painel não existem mais, e o comando escrito responde que a escolha saiu. Quem tinha escolhido o modelo normal passa ao maior sem fazer nada: ao atualizar, o plugin baixa o modelo maior no lugar do normal (cerca de 820 MB, em segundo plano), e a voz fica calada até o download terminar; o progresso aparece embaixo do campo de texto e no `/speak status`. O modelo maior pede cerca de 2 GB de memória enquanto a voz fala e leva de 5 a 6 segundos até o primeiro som. Quem já estava no maior, que é o padrão desde a 0.26.0, não baixa nada.

### Removido
- A linha `modelo:` do `/speak status`, que dizia qual dos dois modelos estava em uso.

## [0.29.0] - 2026-11-14

### Quebra
- **Ficaram três vozes de cada: Eve, Jane e Lola; Rafael, Giovanni e George.** Mary, Vera e Charles saíram, para o motor ocupar menos espaço. Quem tinha escolhido a Mary ou a Vera passa a ouvir a Eve, e quem tinha escolhido o Charles passa a ouvir o Giovanni, sem fazer nada; `/speak voice mary`, `vera` e `charles` não são mais aceitos. Ao atualizar, o plugin apaga os arquivos das três, baixa o do Giovanni e o programa do motor (cerca de 30 MB no modelo maior, 10 MB no normal), e a voz fica calada por alguns segundos, até terminar.

### Adicionado
- **Voz masculina Giovanni**, no lugar do Charles: `/speak voice giovanni`, ou a linha "Voz de leitura" do painel. Ela fala um pouco mais devagar que as outras.

### Alterado
- Com seis vozes em vez de oito, o motor ficou menor: cerca de 820 MB para baixar no modelo maior (860 MB no disco) e 260 MB no normal (300 MB no disco).

## [0.28.0] - 2026-11-14

### Alterado
- **A voz padrão agora é a Eve** (na 0.27.0 era a Jane). Quem nunca escolheu uma voz passa a ouvi-la; para voltar à Jane, `/speak voice jane`. Quem tinha escolhido uma voz que continua no plugin fica com ela.
- Quem tinha guardada a Estelle ou a Fantine, que saíram na 0.27.0, também passa a ouvir a Eve.
- A Eve é a primeira da lista no painel e na ajuda: Eve, Jane, Mary, Vera e Lola; depois Rafael, Charles e George. Nada é baixado nesta atualização.

## [0.27.0] - 2026-11-14

### Quebra
- **As vozes Estelle e Fantine saíram do plugin.** Quem tinha escolhido uma delas passa a ouvir a Jane, sem fazer nada; `/speak voice estelle` e `/speak voice fantine` não são mais aceitos. Ao atualizar, o plugin apaga do disco os arquivos das duas (cerca de 55 MB no modelo maior) e baixa de novo só o programa do motor (cerca de 10 MB); a voz fica calada por alguns segundos, até terminar.

### Alterado
- **A voz padrão agora é a Jane** (era a Lola). Quem nunca escolheu uma voz passa a ouvi-la; para voltar à Lola, `/speak voice lola`.
- As vozes femininas agora são cinco, nesta ordem no painel e na ajuda: Jane, Eve, Mary, Vera e Lola. As masculinas continuam Rafael, Charles e George.
- Com duas vozes a menos, o motor ficou um pouco menor: cerca de 880 MB para baixar no modelo maior e 280 MB no normal.

### Corrigido
- **O fim da frase não é mais engolido.** De vez em quando o motor parava antes da última sílaba: "validação" saía "valida". Agora o plugin pede a ele mais certeza de que a frase acabou antes de parar. Medido sem tocar som, com a voz Jane no modelo maior: antes, a palavra saiu cortada em 4 de 52 falas; depois, em nenhuma de 52. No modelo normal a fala fica uns 4% mais longa, por uma pausa um pouco maior no fim de cada frase.
- **"Pull request" ganhou outra escrita para o motor**, porque na voz Jane "pull" saía com som de "puro" e "request" com a entonação errada. Das seis escritas medidas no modelo maior, a nova foi a que saiu certa mais vezes.
- O aviso de instalação diz quanto falta baixar, e não o tamanho do motor inteiro: numa atualização como esta, cerca de 10 MB em vez de 900 MB.

## [0.26.0] - 2026-11-14

### Adicionado
- **Quatro vozes femininas novas: Eve, Jane, Mary e Vera.** Escolha com `/speak voice eve` (ou `jane`, `mary`, `vera`), na linha "Voz de leitura" do painel ou pedindo ao Claude. Agora são sete femininas e três masculinas; a padrão continua Lola.

### Alterado
- **O modelo maior passou a ser o padrão.** De ouvido, ele pronuncia melhor: no modelo normal, "cinquenta" saía errado dentro de um número (50, 250, 1.250), e no maior sai certo. Quem nunca escolheu um modelo passa a usar o maior: ao atualizar, o plugin baixa o motor de novo em segundo plano (cerca de 950 MB) e a voz fica calada até terminar. Ele pesa mais: cerca de 2 GB de memória durante a fala e 5 a 6 segundos até o primeiro som, contra 1 GB e 2 a 3 segundos do normal.
- Quem já tinha escolhido um modelo com `/speak model` continua nele; a atualização baixa só o que falta (as quatro vozes novas e o programa do motor: cerca de 50 MB no normal, 130 MB no maior). Para usar o normal, o comando é `/speak model normal` (cerca de 310 MB).
- O painel e o `/speak model` mostram o maior primeiro, marcado como padrão.
- O README avisa de um limite do motor: ele não repete uma fala igual, e de vez em quando engole o fim de uma palavra. Numa frase longa, "validação" saiu "valida" em uma ou duas de cada dez vezes, no modelo maior. Não há ajuste do motor para isso, e reescrever a palavra piorou; ouvir de novo costuma sair certo.

## [0.25.0] - 2026-11-14

### Adicionado
- **Escolha do modelo da voz.** O motor tem dois modelos de português, e agora dá para trocar: `/speak model large` usa o maior e `/speak model normal` volta ao padrão. No painel é a linha "Modelo da voz". O maior lê melhor siglas e palavras em inglês e custa mais: cerca de 850 MB para baixar, 2 GB de memória durante a fala e o dobro da espera até o primeiro som. Só um modelo fica no disco: ao trocar, o outro é baixado em segundo plano e a voz fica calada até terminar.
- O `/speak status` mostra o modelo em uso.

### Corrigido
- **Os números voltaram a ser falados.** O motor novo não lê algarismos: na 0.24.0, um valor, uma hora ou uma porcentagem saíam como ruído e estragavam a frase em volta. Agora o plugin escreve tudo por extenso antes de falar: números inteiros e com vírgula, valores em reais ("R$ 1.250,00" vira "mil duzentos e cinquenta reais"), porcentagens, horas ("23h30"), datas ("14/11/2026"), ordinais ("1º"), unidades ("280 MB") e versões.
- **As siglas voltaram a ser entendidas.** O motor novo erra palavras escritas em maiúsculas. A sigla soletrada agora vai com os nomes das letras numa palavra só ("IBGE" vira "ibegeé"), e a que se lê como palavra (SUS, ONU, NASA) vai só com a primeira letra maiúscula. SAC entrou na lista das que se leem como palavra. Vale também para a sigla no plural ("APIs") e para a colada a um número ("UTF-8", "MP3").
- Número romano (capítulo XIV) é lido como número, e uma palavra toda em maiúsculas ("ATENÇÃO") deixa de sair como ruído.
- Um valor com ponto de milhar ("1.250") não é mais lido como número de versão ("um ponto duzentos e cinquenta"), e uma data escrita com barras não some mais da fala.
- "Pull request" ganhou outra escrita para o motor, porque "request" saía com o som errado.
- A frase passada ao `speak test` e ao `speak say` recebe o mesmo preparo de números e siglas que uma resposta.
- **"Publico" não sai mais como "público".** Um verbo escrito igual a um nome com acento (publico, inicio, termino, calculo, pratica, critica e outros) saía com a sílaba forte do nome. A palavra "teste" também ganhou outra escrita para o motor, porque saía parecida com "texto".
- Um intervalo de horas ("14h-16h"), um valor por período ("R$ 30/ano") e uma velocidade ("120 km/h") não somem mais da fala.
- O tamanho do resumo é medido no texto como foi escrito: os números por extenso não fazem mais a fala ser cortada antes do fim.

### Alterado
- Mais termos em inglês são reescritos para o motor: release, commit, downtime e Slack.
- O aviso de instalação diz o tamanho do modelo escolhido.
- Escolher um modelo enquanto outra instalação roda não pede mais nada depois: o modelo escolhido é baixado em seguida, sozinho. E escolher um modelo tenta de novo uma instalação que tinha falhado.

## [0.24.0] - 2026-11-14

### Alterado
- **Motor de voz novo: o Pocket TTS, da Kyutai, entra no lugar do Kokoro.** A fala sai mais fluida e natural. Continua tudo na sua máquina: sem conta, sem custo e sem rede na hora de falar.
- **Seis vozes novas.** Femininas: Lola (a padrão), Estelle e Fantine. Masculinas: Rafael, Charles e George. Só o Rafael foi gravado em português; as outras são vozes de outras línguas falando português com o modelo de português. Troque pelo painel, por `/speak voice rafael` ou em palavras ("troca para a voz do Rafael").
- **A fala fica pronta mais depressa:** nos testes, a mesma resposta foi gerada em cerca de metade do tempo do motor antigo.
- **A velocidade mudou de jeito.** O motor novo fala numa velocidade só, que é o 1x. As outras velocidades são a mesma fala esticada ou encurtada no tempo, no mesmo tom: a voz não fica mais grossa nem mais fina. O 2x agora é o dobro de verdade. Perto do 1x quase não se nota; nos extremos o som pode perder naturalidade.
- **A instalação baixa menos:** cerca de 280 MB (antes 350), e cada arquivo baixado é conferido antes de ser usado.
- No `/speak status`, a linha da voz mostra a voz, se é feminina ou masculina, e a `velocidade aplicada`.

### Removido
- Sai o motor Kokoro, com as vozes **Dora, Alex e Santa**.
- Sai a **pronúncia do inglês por sons** que chegou na 0.23.0, junto com o arquivo `config/english`. O motor novo só recebe texto escrito e não aceita os sons prontos. No lugar, o plugin escreve do jeito que se fala alguns termos comuns (plugin, GitHub, pull request, bug, backend); os outros termos em inglês saem como o motor os lê, com as regras do português.

### Quebra
- **O motor é baixado de novo.** Depois de atualizar o plugin, o motor novo se instala sozinho na próxima sessão (cerca de 280 MB, alguns minutos), com o progresso embaixo do campo de texto, e os arquivos do Kokoro são apagados da pasta de dados. Até a instalação terminar, a voz fica calada. Sem internet nessa hora, rode `/speak install` quando tiver.
- **No Linux, o motor novo pede Ubuntu 22.04, Debian 12 ou mais novo** (glibc 2.34), em x86_64 ou ARM de 64 bits. Num sistema mais antigo a instalação para e diz que o programa do motor não roda ali; a 0.23.0 é a última versão que funciona nesses sistemas.
- `/speak voice dora`, `alex` e `santa` deixam de existir. Quem tinha escolhido a Dora passa a ouvir a Lola; quem tinha o Alex ou o Santa passa a ouvir o Rafael. Não é preciso fazer nada.
- O arquivo `config/english` não tem mais efeito.
- `CLAUDE_SPEAK_SPEED` agora é a velocidade da fala como você a ouve, em que 1 é o normal. Antes era o número entregue ao motor antigo, em que o normal era 1.1.

## [0.23.0] - 2026-11-13

### Adicionado
- **Termos técnicos em inglês voltam a ser falados com a pronúncia do inglês,** na mesma voz: plugin, commit, push, deploy, build, pull request, GitHub, backend, token, cache e outros. Antes saíam aportuguesados ("plu-jín", "jítch-úb"). Desta vez a frase inteira é gerada de uma vez, com os sons do inglês no lugar dos termos, sem a emenda de áudios que deixou a 0.16.0 estranha.
- Para incluir outros termos, escreva-os no arquivo `config/english` da pasta de dados, um por linha ou vários na mesma linha, separados por espaço (as linhas que começam com `#` são comentários).

## [0.22.1] - 2026-11-13

### Alterado
- **A velocidade da fala agora aparece com ponto,** como os tocadores de vídeo e de áudio mostram: `0.9x`, `1.25x`. Vale para o painel, o `/speak status` e as respostas do `/speak speed`. Para escrever nada muda: `/speak speed 0.9` e `/speak speed 0,9` continuam valendo igual.
- Quando uma resposta cita a velocidade desse jeito, a voz lê o número inteiro ("um ponto vinte e cinco xis"), sem engolir o ponto.
- **No terminal, o aviso de quem está falando perdeu o `speak:` da frente** e aparece só do ícone em diante: "🔊 Dora falando agora". O Claude Code escreve o nome do plugin antes de toda linha de status e não deixa tirar; por isso o aviso mudou de lugar e agora fica no canto direito do rodapé, na linha do modo (num terminal estreito, na linha de baixo). No VS Code e nos aplicativos ele continua na linha de status, com o `speak:`. Os avisos da instalação do motor seguem na linha de status em todo lugar.

## [0.22.0] - 2026-11-13

### Adicionado
- **Velocidade da fala.** Agora você escolhe se a voz fala mais devagar ou mais rápido, de 0,5x a 2x. O 1x é a velocidade normal da voz escolhida, a mesma de antes: quem não mexer não nota diferença. Escolha pelo painel (linha "Velocidade da fala"), por `/speak speed 0,9` (qualquer número de 0,5 a 2, com vírgula ou ponto; com `all` no fim, vale para todas as sessões) ou em palavras, como "fala mais devagar".
- A velocidade nova vale a partir da próxima fala. Para ouvir a diferença na hora, use "Ouvir de novo": a mesma resposta é lida outra vez, já na velocidade escolhida.
- `/speak status` mostra a escolha na linha `velocidade da fala`.
- **O aviso de quem está falando agora diz a voz.** Na linha embaixo do campo de texto aparece "🔊 Alex falando agora" na sessão que fala e "🔊 Dora falando em <pasta do projeto>" nas outras sessões.

### Alterado
- No `/speak status`, a linha da voz passa a dizer `velocidade no motor`, para não se confundir com a escolha: é o número que o motor recebe, a velocidade normal da voz vezes a escolha. O motor aceita de 0,5 a 2 nesse número, e por isso o 2x fica hoje um pouco abaixo do dobro.
- `CLAUDE_SPEAK_SPEED` continua valendo mais que a escolha, como antes. Quando ela está definida, a escolha fica guardada mas não vale, e o plugin avisa: no `/speak status`, no painel e na resposta do `/speak speed`.

### Removido
- Sai a **voz Alice**. Ela era a Dora misturada com uma voz americana e, de ouvido, não ficou muito diferente da Dora. Ficam a Dora, o Alex e o Santa.

### Quebra
- `/speak voice alice` deixa de existir, e a Alice sai do painel. Quem a tinha escolhido passa a ouvir a Dora, sem erro e sem precisar fazer nada; para outra voz, use o painel ou `/speak voice alex`.

## [0.21.2] - 2026-11-10

### Corrigido
- Numa conversa reaberta num processo novo (o **Orca** faz isso ao reabrir as sessões, e também `claude --resume`), a primeira resposta depois de ligar a voz ou o "só o resumo escrito" vinha sem a linha 🔊, e o resumo só voltava na mensagem seguinte. O plugin achava que a conversa era nova e não avisava o modelo, que seguia os avisos antigos de "não escreva a linha". Agora, nessa primeira mensagem, o modelo é avisado uma vez de que a linha voltou a ser pedida.

## [0.21.1] - 2026-11-06

### Corrigido
- No chat do **Orca** (e em outros programas que abrem o Claude Code sem a tela dele), o aviso "🔊 falando agora" ficava na conversa depois que a fala acabava, e cada aviso virava uma linha a mais. Agora, sem uma tela do Claude Code que desenhe a linha de estado, o plugin não manda esses avisos. A voz, os comandos `/speak` e os pedidos em palavras funcionam igual. O painel do `/speak` e os botões embaixo da resposta continuam só no terminal e no VS Code, porque o Orca desenha a conversa com a própria tela.

## [0.21.0] - 2026-11-05

### Removido
- Sai o **resumo em mensagem própria** (`/speak split`, a linha do painel e o pedido em palavras). No app do celular, onde ele serviria, a resposta e o resumo chegam juntos numa resposta só, e o botão de ler em voz alta lê tudo. No computador a voz do plugin já lê só o resumo. A escolha guardada e as respostas que esperavam a linha 🔊 são apagadas sozinhas.

### Quebra
- `/speak split` e `speak split` deixam de existir. O resumo volta a vir sempre no fim da resposta.

## [0.20.1] - 2026-11-05

### Alterado
- O resumo em mensagem própria volta a vir **desligado**, como na 0.19.0, para não gastar uma chamada a mais do modelo em toda resposta. Ligue quando for ouvir pelo celular: `/speak split on` (ou `/speak split on all`), o painel ou peça em palavras. Quem ligou de propósito continua com ele ligado.

## [0.20.0] - 2026-11-05

### Alterado
- O resumo em mensagem própria passa a vir **ligado**: o Claude responde sem a linha 🔊 e manda a linha sozinha logo depois, pronta para o botão de ler em voz alta do app do celular. Quem já escolheu desligado continua assim. Para voltar ao resumo no fim da resposta, use `/speak split off all`, o painel ou peça em palavras.
- Com isso, cada resposta custa uma chamada a mais do modelo enquanto a escolha estiver ligada.

## [0.19.0] - 2026-11-05

### Adicionado
- Nova escolha: **resumo em mensagem própria**. Ligada, o Claude responde sem a linha 🔊 e, logo depois, manda a linha sozinha numa segunda mensagem. Assim, o botão de ler em voz alta do app do celular toca só o resumo. Escolha pelo painel (linha "Resumo em mensagem própria"), por `/speak split on` e `/speak split off` (com `all` no fim, para todas as sessões) ou em palavras, como "manda o resumo numa mensagem separada".
- A voz do plugin lê o resumo uma vez só, e "Ouvir de novo" guarda a resposta inteira com o resumo no fim, como antes.
- Custa uma chamada a mais do modelo por resposta, só enquanto a escolha está ligada. Vale com a voz ligada ou só com o resumo escrito, e não muda nada na leitura inteira ou com a voz desligada.
- `/speak status` mostra a escolha na linha `resumo em mensagem própria`.

## [0.18.0] - 2026-11-05

### Adicionado
- Novo estado da voz: **só o resumo escrito**. A voz fica calada, mas o Claude continua escrevendo a linha 🔊 com o resumo no fim de cada resposta, para você ler sem ouvir (numa reunião, por exemplo). Escolha pelo painel (linha "Voz"), por `/speak quiet` (ou `/speak quiet all`) ou em palavras, como "cala a voz mas deixa o resumo". A linha de estado mostra `voz: só o resumo escrito`, e o painel avisa que a voz está calada nesta sessão e o resumo continua escrito.
- O resumo escrito continua saindo mesmo sem o motor de voz instalado. Na leitura inteira, esse estado vale como voz desligada.
- "Ouvir de novo" (e `/speak again`) continua tocando a resposta em qualquer estado, inclusive com a voz calada.

## [0.17.2] - 2026-11-05

### Corrigido
- Depois de desligar e religar a voz, as sessões que já estavam trabalhando continuavam sem escrever a linha 🔊: o aviso de que a voz tinha voltado era dado uma vez só e o Claude podia ignorá-lo, no meio de vários avisos antigos de "voz desligada". Agora, com a voz ligada e no modo resumo, o aviso se repete a cada mensagem nova enquanto a última resposta da sessão estiver sem a linha 🔊, e para quando ela volta. O aviso também diz que os avisos antigos de "não escreva a linha" não valem mais.

## [0.17.1] - 2026-10-30

### Corrigido
- Ao pausar a fala no Linux, o som não fica mais chiando, como se repetisse o trecho em que você pausou. A pausa agora manda silêncio ao tocador em vez de congelá-lo, e a fala continua de onde parou. A pausa passa a levar até cerca de um quarto de segundo para ser ouvida.

## [0.17.0] - 2026-10-30

### Removido
- Os termos em inglês voltam a ser falados em português, como antes da 0.16.0: a pronúncia inglesa no meio da frase ficou estranha. Saem a lista de termos e o arquivo `config/english`.

### Quebra
- O arquivo `config/english`, se você criou um, deixa de ter efeito e pode ser apagado.

## [0.16.0] - 2026-10-30

### Adicionado
- Termos técnicos em inglês no meio do texto (reload, plugins, commit, push, deploy, build, GitHub e outros) passam a ser falados com a pronúncia do inglês, na mesma voz. Para incluir outros, escreva-os no arquivo `config/english` da pasta de dados.

### Corrigido
- A última letra de siglas soletradas terminadas em E (como o IBGE) saía curta demais; agora sai inteira.
- ENEM passa a ser falado "ê-nêi", sem o som final que o motor inventava.

## [0.15.2] - 2026-10-30

### Alterado
- A regra que o Claude lê para escrever a linha 🔊 agora deixa escrever número de versão e sigla do jeito normal, sem por extenso: o plugin já lê "0.15.1" como "0 ponto 15 ponto 1" e soletra as siglas. Assim o resumo e o texto completo mostram a mesma coisa.

## [0.15.1] - 2026-10-30

### Corrigido
- IPVA, IPCA, ONG, USP, CIPA e DNIT saíam da lista de siglas lidas como palavra: agora são soletradas, como a maioria das pessoas fala. Quem as lê como palavra pode pô-las no arquivo `config/words`.

## [0.15.0] - 2026-10-30

### Adicionado
- As siglas em maiúsculas agora são soletradas antes de falar: "IBGE" vira "i bê gê é" e "ANTT" vira "á êne tê tê". Antes o motor tentava ler como palavra e errava.
- As siglas que se leem como palavra (SUS, PIX, ENEM, ONU, NASA, Anvisa e várias outras) e os números romanos continuam como estavam. Para incluir outra, escreva-a numa linha do arquivo `config/words` da pasta de dados.

## [0.14.6] - 2026-10-30

### Corrigido
- Ao ligar a voz de novo (`/speak on` ou `/speak on all`), as sessões que tinham sido avisadas de que a voz estava desligada voltam a escrever a linha 🔊 já na mensagem seguinte. Antes o aviso de volta só existia para a leitura que passava de inteira para resumo, e essas sessões ficavam sem resumo e sem voz por algumas respostas.

## [0.14.5] - 2026-10-29

### Alterado
- O README mostra só os selos que se atualizam sozinhos (versão, testes e licença). Saíram os de sistemas, de Python e de voz local, que repetiam o texto e podiam ficar desatualizados.

## [0.14.4] - 2026-10-29

### Adicionado
- O README mostra selos de versão, de estado dos testes automáticos, de licença, de sistemas aceitos, de Python e de voz local.

## [0.14.3] - 2026-10-29

### Corrigido
- Os testes automáticos do macOS no GitHub voltam a poder passar: cinco testes que só valem no Linux (tocador em tempo real e espera do microfone na retomada da fala) agora são pulados no Mac. O programa não mudou.

## [0.14.2] - 2026-10-29

### Adicionado
- `speak check` mostra também a linha `microfone:` (livre, em uso ou não deu para saber), para ajudar a achar por que a voz espera, principalmente no Mac.
- Arquivos `CONTRIBUTING.md` e `SECURITY.md` no repositório.

### Alterado
- O README explica o que fazer no Mac quando o microfone embutido parece sempre em uso: `/speak mic play`.

## [0.14.1] - 2026-10-29

### Alterado
- Quem apontava a pasta de dados com `CLAUDE_PLUGIN_DATA` deve usar `CLAUDE_SPEAK_DATA`.

### Corrigido
- O painel do `/speak` e os ganchos sempre usam a mesma pasta de dados. Numa cópia de desenvolvimento (`--plugin-dir`) eles podiam usar pastas diferentes, porque só os ganchos recebiam a variável `CLAUDE_PLUGIN_DATA` do Claude Code. Ela deixou de ser lida: a pasta vem de `CLAUDE_SPEAK_DATA`, se existir, ou de onde o plugin está instalado. Numa instalação normal nada muda.

## [0.14.0] - 2026-10-29

### Adicionado
- Voz Alice: a Dora mais suave, feita misturando a Dora com uma voz americana do próprio arquivo de vozes (nada novo para baixar), com leitura em português e velocidade padrão 1,05. Escolha no painel ou com `/speak voice alice`; quem já tinha Dora, Alex ou Santa guardada continua como estava.

## [0.13.1] - 2026-10-29

### Corrigido
- O aviso de que a voz está sendo instalada sai uma vez só: quando o módulo do painel e o início da sessão tentavam instalar ao mesmo tempo (máquina carregada), os dois podiam avisar. Agora avisa quem de fato começou a instalação; a sessão que abre com a instalação já em andamento não repete o aviso na tela (o progresso segue na linha de status).
- Duas sessões abertas juntas na primeira vez depois de atualizar não rodam mais ao mesmo tempo a limpeza única dos arquivos de sessão do modelo antigo.
- Mudança de pastas antigas para a nova entre discos que falha por um erro inesperado já não deixa para trás a cópia pela metade (`<pasta>.part-<número>`).
- Um arquivo de ambiente da sessão (`CLAUDE_ENV_FILE`) com bytes que não são texto não faz o gancho de começo repetir a linha `export CLAUDE_SPEAK_DATA=...` a cada sessão.

## [0.13.0] - 2026-10-29

### Adicionado
- `/speak pause` congela a fala que está tocando, de qualquer sessão, no ponto exato; enquanto ela fica pausada, a próxima fala da fila toca. `/speak resume` (ou, em palavras, "continua", "continuar de onde parou") a retoma: na hora, se nada toca, ou na frente da fila, assim que a que toca terminar. `/speak stop`, sair da sessão e o fim de uma sessão encerram as falas pausadas.
- O botão que deu o play (Resumo ou Resposta inteira, sob a última resposta e na linha "Ouvir de novo" do painel) vira "⏸ Pausar" enquanto a fala desta sessão toca e "▶ Continuar" quando ela está pausada.
- A linha de status sob o campo de texto avisa, em todas as sessões, quem está falando: "🔊 falando agora" na sessão dona da fala, "🔊 falando: <pasta do projeto>" nas outras e "⏸ fala pausada" na dona quando pausada. A linha da instalação da voz continua vencendo.
- `/speak status` mostra o que toca agora e o que está pausado.

## [0.12.0] - 2026-10-29

### Adicionado
- Com a máquina carregada, a voz junta fala pronta suficiente antes de começar, para tocar até o fim sem parar entre as frases; com a máquina livre, começa na hora, como antes.
- No Linux, o tocador de áudio pede prioridade de tempo real ao sistema (sem senha), para o som não picotar no meio da palavra quando o processador está cheio. Se o sistema recusar, toca como antes.

## [0.11.1] - 2026-10-29

### Corrigido
- Falas esperando a vez leem o microfone uma vez por segundo em vez de sete, e de novo logo antes de tocar: vinte falas presas na fila gastavam mais de um núcleo inteiro do processador.
- A pasta de dados do `speak` vence a de outro plugin que esteja exportada no mesmo terminal.

## [0.11.0] - 2026-10-29

### Adicionado
- Botões Resumo e Resposta inteira abaixo da última resposta, para ouvir de novo sem abrir o painel.

## [0.10.0] - 2026-10-29

### Alterado
- Só a subida de versão: a novidade da 0.9.1 (o painel mostra o tamanho do resumo apenas no modo resumo) pedia o número do meio.

## [0.9.1] - 2026-10-29

### Alterado
- O painel só mostra o tamanho do resumo no modo resumo.

### Corrigido
- Em "toca" e "toca nesta reunião", o ditado do Claude Code continua cortando a fala.
- A voz lê comandos de barra (por exemplo, "barra speak stop").
- A linha 🔊 não vai na recapitulação nem em textos que o próprio Claude Code gera.

## [0.9.0] - 2026-10-29

### Adicionado
- A versão aparece no `speak status` e no rodapé do painel.
- `speak update` atualiza o catálogo e o plugin de uma vez.

## [0.8.1] - 2026-10-29

### Corrigido
- Uma fala que espera o microfone não trava mais a fila das sessões que tocam durante a reunião.

## [0.8.0] - 2026-10-29

### Adicionado
- Ouvir de novo a última fala da sessão, como tocou, só o resumo ou a resposta inteira (`speak again`), mesmo com a
  voz desligada.

## [0.7.5] - 2026-10-29

### Alterado
- Interno: testes mais estáveis (guarda da pasta real e microfone simulado no Mac).

## [0.7.4] - 2026-10-29

### Corrigido
- A voz não lê nomes de ramo, códigos de commit, HEAD nem código entre crases com hífen, sublinhado ou número.

## [0.7.3] - 2026-10-29

### Alterado
- Documentação: decisões do menu, da instalação visível e do Mac nos próximos passos.

## [0.7.2] - 2026-10-29

### Alterado
- Documentação: regra do fluxo do git do projeto.

## [0.7.1] - 2026-10-29

### Alterado
- README reorganizado em tabelas, com o padrão de cada opção e uma seção de problemas.

## [0.7.0] - 2026-10-29

### Adicionado
- Opção do microfone: espera, toca ou toca nesta reunião.

## [0.6.2] - 2026-10-29

### Corrigido
- Plugin ativado no meio da sessão instala o motor ali mesmo e avisa na conversa (#2).

## [0.6.1] - 2026-10-29

### Corrigido
- O gancho de início de sessão não falha quando falta a pasta `lib/`.
- No Mac, o fluxo de áudio abre com prazo e o corte pelo microfone não fica esperando.
- O gancho de início de sessão também roda ao bifurcar uma conversa.

### Alterado
- Interno: testes isolados da pasta de dados real e rodando também no Python 3.9 do Mac.

## [0.6.0] - 2026-10-29

### Alterado
- Documentação do menu do `/speak`, da pasta de dados e do Mac.

## [0.5.11] - 2026-10-29

### Corrigido
- A vigia do microfone para quando a fala termina.
- O corte da fala ao fim da sessão acontece sob a trava da fila.

## [0.5.10] - 2026-10-29

### Adicionado
- O fim de uma sessão corta a fala daquela sessão, sem mexer nas outras.

### Corrigido
- O progresso da instalação tolera uma leitura falha e não rouba o foco do menu.

## [0.5.9] - 2026-10-29

### Adicionado
- A instalação do motor mostra o progresso e avisa na tela quando acaba ou falha (#1).

## [0.5.8] - 2026-10-29

### Corrigido
- O menu do `/speak` usa listas nativas, que recebem o foco e abrem também no VS Code.
- O gancho avisa quando a leitura volta ao resumo no meio da sessão.

## [0.5.7] - 2026-10-29

### Alterado
- A linha 🔊 só é pedida no modo resumo, que passa a ser o padrão.

## [0.5.6] - 2026-10-29

### Adicionado
- O `/speak` abre um menu que fica aberto até o Esc.
- No Mac, o som toca pelo `sounddevice` e cai para o `afplay` em qualquer falha.

### Corrigido
- O microfone do Mac ignora a saída padrão e pula o dispositivo com erro.

## [0.5.5] - 2026-10-28

### Adicionado
- Som e microfone no Mac.

## [0.5.4] - 2026-10-28

### Corrigido
- "Só esta sessão" e "todas as sessões" são guardadas como escolhas distintas.
- A marca de falha da instalação guarda a versão do plugin.

## [0.5.3] - 2026-10-28

### Corrigido
- Uma instalação espera a que já está rodando, e o status diz que está instalando.

## [0.5.2] - 2026-10-28

### Alterado
- Motor, escolhas e estado passam para a pasta de dados do plugin; as pastas antigas se mudam sozinhas.
- O que depende do sistema fica numa peça própria (Linux e Mac).

## [0.5.1] - 2026-10-28

### Corrigido
- Com um `pw-play` antigo, sem `--raw`, a voz toca pelo `paplay` ou pelo `aplay`.

## [0.5.0] - 2026-10-28

### Alterado
- O `/speak` pergunta em caixas de escolha no lugar do painel.

## [0.4.0] - 2026-10-28

### Removido
- Modo celular: o botão de ler em voz alta do próprio app cobre o caso.

## [0.3.0] - 2026-10-28

### Alterado
- O `/speak` abre uma lista em vez de perguntar.

## [0.2.1] - 2026-10-28

### Adicionado
- Todo comando também por palavras, com menu quando falta a escolha.

## [0.2.0] - 2026-10-28

### Adicionado
- Modo celular (mp3 pelo controle remoto).

## [0.1.2] - 2026-10-28

### Removido
- A guarda da voz antiga.

## [0.1.1] - 2026-10-28

### Adicionado
- Menus de setas em `/speak:mode`, `/speak:size` e `/speak:voice`.
- Licença MIT.

## [0.1.0] - 2026-10-28

### Adicionado
- Primeira versão do plugin `speak`: ganchos em Python, comandos de barra, tamanho do resumo e escolha da voz.

[Não lançado]: https://github.com/ricksouzaa/cc-speaker/compare/v0.37.6...HEAD
[0.37.6]: https://github.com/ricksouzaa/cc-speaker/compare/v0.37.5...v0.37.6
[0.37.5]: https://github.com/ricksouzaa/cc-speaker/compare/v0.37.4...v0.37.5
[0.37.4]: https://github.com/ricksouzaa/cc-speaker/compare/v0.37.3...v0.37.4
[0.37.3]: https://github.com/ricksouzaa/cc-speaker/compare/v0.37.2...v0.37.3
[0.37.2]: https://github.com/ricksouzaa/cc-speaker/compare/v0.37.1...v0.37.2
[0.37.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.37.0...v0.37.1
[0.37.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.36.7...v0.37.0
[0.36.7]: https://github.com/ricksouzaa/cc-speaker/compare/v0.36.6...v0.36.7
[0.36.6]: https://github.com/ricksouzaa/cc-speaker/compare/v0.36.5...v0.36.6
[0.36.5]: https://github.com/ricksouzaa/cc-speaker/compare/v0.36.4...v0.36.5
[0.36.4]: https://github.com/ricksouzaa/cc-speaker/compare/v0.36.3...v0.36.4
[0.36.3]: https://github.com/ricksouzaa/cc-speaker/compare/v0.36.2...v0.36.3
[0.36.2]: https://github.com/ricksouzaa/cc-speaker/compare/v0.36.1...v0.36.2
[0.36.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.36.0...v0.36.1
[0.36.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.11...v0.36.0
[0.35.11]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.10...v0.35.11
[0.35.10]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.9...v0.35.10
[0.35.9]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.8...v0.35.9
[0.35.8]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.7...v0.35.8
[0.35.7]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.6...v0.35.7
[0.35.6]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.5...v0.35.6
[0.35.5]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.4...v0.35.5
[0.35.4]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.3...v0.35.4
[0.35.3]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.2...v0.35.3
[0.35.2]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.1...v0.35.2
[0.35.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.35.0...v0.35.1
[0.35.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.34.1...v0.35.0
[0.34.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.34.0...v0.34.1
[0.34.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.33.2...v0.34.0
[0.33.2]: https://github.com/ricksouzaa/cc-speaker/compare/v0.33.1...v0.33.2
[0.33.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.33.0...v0.33.1
[0.33.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.32.0...v0.33.0
[0.32.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.31.0...v0.32.0
[0.31.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.30.0...v0.31.0
[0.30.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.29.0...v0.30.0
[0.29.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.28.0...v0.29.0
[0.28.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.27.0...v0.28.0
[0.27.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.26.0...v0.27.0
[0.26.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.25.0...v0.26.0
[0.25.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.24.0...v0.25.0
[0.24.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.22.1...v0.23.0
[0.22.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.22.0...v0.22.1
[0.22.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.21.2...v0.22.0
[0.21.2]: https://github.com/ricksouzaa/cc-speaker/compare/v0.21.1...v0.21.2
[0.21.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.21.0...v0.21.1
[0.21.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.20.1...v0.21.0
[0.20.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.20.0...v0.20.1
[0.20.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.19.0...v0.20.0
[0.19.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.17.2...v0.18.0
[0.17.2]: https://github.com/ricksouzaa/cc-speaker/compare/v0.17.1...v0.17.2
[0.17.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.15.2...v0.16.0
[0.15.2]: https://github.com/ricksouzaa/cc-speaker/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/ricksouzaa/cc-speaker/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/ricksouzaa/cc-speaker/compare/v0.14.6...v0.15.0
[0.14.6]: https://github.com/ricksouzaa/cc-speaker/compare/v0.14.5...v0.14.6
[0.14.5]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.14.5
[0.14.4]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.14.4
[0.14.3]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.14.3
[0.14.2]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.14.2
[0.14.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.14.1
[0.14.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.14.0
[0.13.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.13.1
[0.13.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.13.0
[0.12.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.12.0
[0.11.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.11.1
[0.11.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.11.0
[0.10.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.10.0
[0.9.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.9.1
[0.9.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.9.0
[0.8.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.8.1
[0.8.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.8.0
[0.7.5]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.7.5
[0.7.4]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.7.4
[0.7.3]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.7.3
[0.7.2]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.7.2
[0.7.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.7.1
[0.7.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.7.0
[0.6.2]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.6.2
[0.6.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.6.1
[0.6.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.6.0
[0.5.11]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.11
[0.5.10]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.10
[0.5.9]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.9
[0.5.8]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.8
[0.5.7]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.7
[0.5.6]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.6
[0.5.5]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.5
[0.5.4]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.4
[0.5.3]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.3
[0.5.2]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.2
[0.5.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.1
[0.5.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.5.0
[0.4.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.4.0
[0.3.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.3.0
[0.2.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.2.1
[0.2.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.2.0
[0.1.2]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.1.2
[0.1.1]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.1.1
[0.1.0]: https://github.com/ricksouzaa/cc-speaker/releases/tag/v0.1.0
