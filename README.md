# Mr. Boom

Site de treino de hipertrofia: cada pessoa cria a própria conta, espera a liberação do administrador e vê o próprio treino, com bonecos animados, cronômetro de descanso e registro de cargas que aparece em todos os celulares em que ela entrar.

- `index.html`: o site
- `api/conta.js`: criar conta, entrar, liberar ou recusar pedidos e guardar as respostas das perguntas do primeiro acesso
- `api/logs.js`: guarda as cargas de cada pessoa num banco de dados (Redis da Upstash, ligado pela Vercel)
- `api/_lib.js`: o que as duas rotas usam em comum (banco, senhas e sessões)
- `api/_desempenho.js`: calcula o desempenho de cada pessoa a partir das cargas anotadas (usado por `api/conta.js`)
- `sw.js` e `manifest.webmanifest`: deixam o site abrir sem internet e ser instalado no celular como aplicativo, com os ícones `icon-192.png`, `icon-512.png`, `icon-maskable.png` e `apple-touch-icon.png`

## Como funciona a entrada

- Quem quer usar o Mr. Boom toca em **Criar conta** na tela de entrada e escolhe nome, usuário e senha. A conta fica esperando liberação.
- O administrador entra com o usuário `joao` e a senha que é a variável `TREINO_PIN` da Vercel. No menu **Pessoas**, ele vê os pedidos e toca em **Liberar** ou **Recusar**. Enquanto houver pedidos, aparece um aviso no topo do treino dele.
- Depois de liberada, a pessoa responde 8 perguntas: quantos dias e quais dias treina, há quanto tempo faz musculação, quanto tempo tem por treino, se quer dar mais atenção a alguma parte do corpo, peso e altura (se quiser), se tem lesão ou limitação e se tem alguma situação de saúde que pede liberação médica. Com 2 ou 3 dias, o treino é de corpo inteiro; com 4 ou 5, é dividido em parte de cima e pernas. As fases contam a partir do dia em que ela começa.
- Quem já tinha treino antes das perguntas de saúde vê um aviso no alto do treino para responder as 3 perguntas novas. O começo do ciclo não muda.
- A senha é digitada uma vez em cada celular. O site grava um cookie que vale 400 dias e se renova a cada uso, então a pessoa continua logada até tocar em **Sair**.
- Cada pessoa vê e grava só as próprias cargas.
- **Editar perfil** (menu da conta) abre as respostas já marcadas e, em cima, **Seus dados**: nome, foto de perfil e troca de senha. Dá para mudar dias por semana, quais dias, tempo, foco, peso, altura, lesões e saúde sem perder as cargas; as fases só recomeçam se a pessoa marcar o ciclo novo. O usuário de entrar não muda. Ao trocar a senha, o celular em uso continua logado e os outros aparelhos pedem a senha nova.
- Se alguém esquecer a senha, o administrador define uma nova em **Pessoas → Trocar senha**. Os celulares dessa pessoa pedem a senha nova uma vez.
- Depois de 10 senhas erradas seguidas, o site espera 15 minutos antes de aceitar novas tentativas daquele endereço. Cada conexão cria no máximo 10 contas por hora, e ficam no máximo 30 pedidos esperando.

## Treino de 5 dias

- **Mesmo volume, treinos mais curtos.** São os mesmos 30 exercícios e as mesmas séries do treino de 4 dias, divididos em 5: **Inferior A**, **Superior A**, **Inferior B** (sem a panturrilha em pé), **Superior B** (só peito e costas) e **Ombros e braços** (elevação lateral, crucifixo invertido, rosca Scott, tríceps na barra, panturrilha em pé e prancha lateral). Cada músculo continua treinado duas vezes por semana.
- **Por quê.** Com o mesmo número de séries, treinar mais vezes por semana não deu mais músculo (Schoenfeld, Grgic e Krieger, 2019, meta-análise de 25 estudos), e o que pesa é o total de séries. Por isso o quinto dia serve para quem prefere treinos mais curtos, não para fazer mais, e cada músculo continua em 2 dias só para dividir as séries.
- **Duração.** O plano de 5 dias mostra a duração de cada treino pelo número de exercícios (8 min de aquecimento + uns 7,4 min por exercício): de 40 a 60 min, ou de 30 a 45 min no treino curto.
- **Cor.** O dia de ombros e braços usa a anilha branca (5 kg), com borda escura para aparecer no fundo claro.

## Esforço e amplitude

- **Repetições que sobram.** Diminuem a cada fase: 2–3 na Adaptação (para acertar a técnica), 1–2 na Base e, na Progressão, 1–2 nos compostos e 0–1 nos isolados e nas máquinas. Séries mais perto da falha dão mais hipertrofia (Robinson et al., 2024), parar a 1–2 da falha rende o mesmo que ir até ela e cansa menos (Refalo et al., 2024), e chegar perto da falha é mais seguro em isolados e máquinas.
- **Amplitude.** O leg press pede para descer o máximo possível sem tirar o quadril do banco, e os tríceps na polia voltam até as mãos chegarem perto do peito, que é a parte em que o músculo fica alongado (Kassiano et al., 2023; Wolf et al., 2025). As versões para quem tem dor no joelho continuam com a descida limitada.

## Animações dos exercícios

Cada exercício tem um boneco animado (54 animações, contando as vistas extras) com:

- **Ritmo:** embaixo do boneco, uma linha parada com as fases e o tempo de cada uma (*Suba 1 s · Segure 0,5 s · Desça devagar 2,2 s*). A fase do momento fica mais escura, sem barra andando, para não tirar a atenção do boneco.
- **Músculo-alvo:** em magenta no boneco, com uma dica curta para pensar no músculo. Para hipertrofia, pensar no músculo que trabalha deu mais crescimento num estudo com 12 semanas de treino (Schoenfeld et al., 2018, PubMed 29533715).
- **Erro comum:** o botão *Erro comum* mostra, em vermelho, o erro mais frequente daquele exercício e marca o ponto do erro. Ver o erro ao lado do certo, sabendo qual é qual, ajuda a aprender o que evitar (Tang et al., 2022; Andrieux e Proteau, 2016).
- **Câmera lenta:** deixa o movimento na metade da velocidade. É opcional porque os estudos não mostram vantagem clara da câmera lenta para todo mundo.
- **Outra vista:** agachamento com halter, agachamento no Smith e afundo também aparecem de frente (dá para ver o joelho entrando), e o desenvolvimento na máquina aparece de lado (dá para ver a lombar saindo do encosto).

Boneco em vez de vídeo: nos estudos, aprender vendo um boneco ou pontos de luz deu o mesmo resultado que ver um vídeo (Horn, Williams e Scott, 2002), e o boneco é leve, funciona sem internet e segue as cores do app. Quem usa *reduzir movimento* no celular vê o boneco parado, com a posição final em cinza e o ritmo escrito.

## Carga total ou por lado

Ao lado da carga há uma escolha pequena: **total** ou **por lado**. Marque *por lado* quando anotar o peso de um lado só (uma anilha de cada lado, um halter em cada mão). O app guarda o que você digitou e, para comparar os treinos (gráfico, maior carga, recorde, sugestão de subir ou baixar, desempenho em Pessoas), soma os dois lados.

- Com *por lado* marcado e a carga digitada, aparece a conta embaixo (ex.: 12,5 kg de cada lado = 25 kg no total).
- A escolha já vem como estava no último treino daquele exercício.
- Nos últimos treinos, **Era por lado** / **Era o total** corrige um registro antigo anotado do jeito errado.
- Os registros de antes desta mudança contam como total.
- A planilha ganhou as colunas *Carga é* (total ou por lado) e *Carga total (kg)*.

## Saúde e lesões

- **Lesões e limitações.** Para cada parte marcada (pescoço, ombro, cotovelo ou punho, lombar, quadril, joelho, tornozelo ou pé, osteoporose), o treino troca os exercícios que costumam forçar aquela parte, sem repetir exercício no mesmo dia, e escreve um cuidado no cartão dos que continuam. O exercício trocado mostra no nome o que ele substituiu. No alto do treino aparecem a escala de dor e a lista do que mudou. Em **Outra**, o app não troca nada e pede para a pessoa perguntar ao fisioterapeuta ou ao professor.
- **Liberação médica.** Quem marca que tem uma situação de saúde e ainda não falou com um médico vê, no alto do treino, o aviso para passar pelo médico antes de começar.
- **Proteína.** Com o peso, a seção Proteína mostra quanto comer por dia (1,6 g por kg). Se o peso e a altura indicarem IMC de 30 ou mais, a seção indica um nutricionista em vez de dar um número.
- **Privacidade.** As respostas de saúde aparecem só para a própria pessoa. A lista **Pessoas** mostra nome, usuário, modelo de treino e o desempenho (treinos e cargas anotados), nunca as respostas de saúde. A tela de criar conta avisa que o administrador acompanha os treinos e as cargas. Os dados ficam guardados no Redis da Upstash, junto com a conta da pessoa: são dados de saúde, então deixe o acesso à Vercel e à Upstash só com você. Para apagar, a pessoa refaz as perguntas deixando peso e altura em branco e marcando **Não tenho**, ou o administrador remove a conta.

## Visual

- **Marca.** O símbolo é uma explosão com pontas, porque formas angulosas passam ideia de força e resistência. O laranja fica só no símbolo e nos botões principais. Os ícones do aplicativo usam o mesmo símbolo sobre fundo escuro.
- **Leitura.** A letra é a Atkinson Hyperlegible, feita para ser fácil de ler. O passo a passo dos exercícios usa 17 px, porque instruções fáceis de ler fazem o exercício parecer mais fácil de fazer. Texto escuro sobre fundo claro é o padrão; o modo escuro aparece quando o celular está nele.
- **Toque.** Marcar exercício feito tem 54 px, e os outros botões têm pelo menos 44 a 48 px, para acertar com o polegar.
- **Menos coisa na tela.** Como progredir, Proteína, Cuidados, Por que o treino é assim e Registro de cargas começam recolhidas e abrem com um toque. O Registro abre sozinho quando há cargas esperando para ir à nuvem.
- **Progresso.** O treino do dia mostra quanto falta, e a fase mostra a semana do ciclo.

## Foto de perfil

- **Onde escolher.** No menu da conta, **Foto de perfil**. Dá para usar uma foto, um dos 12 ícones (halter, anilha, kettlebell, raio, chama, estrela, coroa, montanha, coração, troféu, alvo e o símbolo do Mr. Boom) ou as iniciais, os dois últimos com 6 cores de fundo. Sem escolha, aparecem as iniciais, numa cor tirada do usuário.
- **Onde aparece.** No botão da conta e, para o administrador, dentro do anel de desempenho em **Pessoas** (a porcentagem vai para um selo embaixo do anel) e no alto da janela de desempenho.
- **A foto.** O celular corta o meio da foto em quadrado e reduz para 192 × 192 px em JPEG antes de enviar, então ela fica com poucos kB. O servidor só aceita JPEG de até 60 kB. A foto fica no Redis (`mrboom:fotos`), separada do resto (`mrboom:avatares` guarda só o tipo, o ícone e a cor), e sai pelo endereço `/api/conta?foto=<id>`, que só responde para a própria pessoa e para o administrador. Trocar para ícone ou iniciais apaga a foto, e remover a pessoa apaga tudo.
- **Contraste.** O branco dos ícones e das iniciais tem pelo menos 5,2:1 sobre todas as cores de fundo.

## Desempenho em Pessoas (só o administrador)

- **No ícone.** Cada pessoa com acesso tem um anel em volta da foto de perfil, com um selo embaixo: o número do selo é quanto dos treinos combinados ela fez nas últimas 4 semanas (ou desde o começo, se começou há menos tempo). Ao lado aparece a situação, com ícone e texto: **Em dia** (75% ou mais), **Irregular**, **Parado** (nada anotado há mais de 14 dias), **Sem cargas anotadas** ou **Ainda não respondeu as perguntas**.
- **Na janela.** Tocar no anel abre uma janela com os treinos por semana (8 semanas, com a meta tracejada), o último treino, as semanas seguidas na meta, o volume (carga × repetições) e a carga de cada exercício desde o começo do plano.
- **Como conta.** Um treino conta quando há carga ou repetição anotada no dia: treino feito sem anotar não aparece. A meta são os dias por semana que a pessoa escolheu. Se a média das últimas 4 semanas fica abaixo de 2 treinos, a janela lembra que a OMS recomenda fortalecimento muscular em pelo menos 2 dias por semana. Acompanhar o próprio progresso ajuda a chegar na meta (Harkin et al., 2016, *Psychological Bulletin*, meta-análise de 138 estudos).

## Uso anônimo e velocidade

- **O que é contado.** Abrir o app, abrir um exercício, anotar carga (uma vez por exercício, sem o valor), marcar feito, treino completo, começar o descanso, o teclado fechar (e se a página pulou) e erro na tela. Vão junto só o sistema (iOS, Android…), a versão do Safari, se o app está instalado e, ao abrir, o tipo de plano, os dias por semana e a fase.
- **O que não vai.** Nome, usuário, e-mail, carga, repetição, peso, altura, lesão, nome de exercício ou resposta de saúde. Também não vai o IP: o envio não tem o campo `ip`, como o SDK do próprio Amplitude faz quando o rastreio de IP está desligado. Cada aparelho ganha um número aleatório, sem ligação com a conta.
- **Onde fica.** No Amplitude, com servidores na Europa (`api.eu.amplitude.com`). A chave que está no código é a chave pública de envio: ela deixa mandar eventos, mas não ler os dados.
- **Desligar.** Em **Registro de cargas → Privacidade → Desligar o uso anônimo**. Quem tem Global Privacy Control ou Do Not Track ligado no navegador já começa desligado. No computador de testes (localhost) nada é enviado.
- **Vercel.** O app também carrega o Web Analytics (visitas) e o Speed Insights (velocidade das telas) da Vercel, que não usam cookies. Eles só começam a contar depois de ligados no painel do projeto: aba **Analytics → Enable** e aba **Speed Insights → Enable**.

## Cores, e por quê

- **Nada depende só da cor.** Cerca de 8% dos homens e 0,4% a 0,5% das mulheres têm algum tipo de daltonismo, quase sempre vermelho-verde (Birch, 2012, *JOSA A*; Simunovic, 2010, *Eye*). Por isso a situação de cada pessoa tem ícone e texto, as barras abaixo da meta são listradas e a semana mostra o nome de cada treino embaixo da cor.
- **Anilhas que daltônicos separam.** As cores dos treinos continuam as das anilhas olímpicas, mas o vermelho ficou mais fechado (#B5300F) e o verde puxou para o azul (#00806B), como na paleta de Okabe e Ito (*Color Universal Design*). Na simulação de protanopia, a diferença entre o treino C e o D subiu de ΔE 11,5 (quase iguais) para 36. O amarelo não chega a 3:1 no branco, então ganhou uma borda escura onde a cor é a única marca.
- **Contraste.** Texto com pelo menos 4,5:1 e bordas de campos, anel e barras com pelo menos 3:1 (WCAG 2.2, critérios 1.4.3 e 1.4.11). As bordas dos campos e do botão de marcar feito passaram de 1,38:1 para 3,5:1, e o laranja dos botões, de 2,95:1 para 3,19:1.
- **Um tom só, quente, para quantidade.** O desempenho usa só o laranja da marca (#DE6112, um pouco mais fechado para passar de 3:1 também no fundo cinza): o tamanho do anel e a altura das barras mostram o quanto, como nos esquemas sequenciais do ColorBrewer (Harrower e Brewer, 2003). **Em dia** é o selo laranja cheio, **Irregular** é o mesmo laranja só no contorno, e **Parado** fica em cinza, sempre com ícone e texto.
- **Frio não é triste; escuro e cinza é que são.** No estudo com 4.598 pessoas de 30 países (Jonauskaite et al., 2020, *Psychological Science*), tristeza ficou ligada ao preto e ao cinza. Brilho pesa mais na sensação de prazer do que o tom (Valdez e Mehrabian, 1994). Cor mais saturada e clara aumenta a agitação, e não necessariamente a sensação boa (Wilms e Oberfeld, 2018). O laranja foi escolha de preferência e de identidade com a marca.
- **Vermelho só para alerta de saúde.** O vermelho aparece só no aviso de procurar um médico. A ideia de que ver vermelho atrapalha o desempenho (Elliot et al., 2007) não se confirmou depois: uma meta-análise de 2020 (Gnambs, *Psychonomic Bulletin & Review*) não achou efeito depois de corrigir o viés de publicação. Então o vermelho não foi tirado por "psicologia das cores", e sim para não confundir aviso de saúde com desempenho.
- **O que a teoria das cores não sustenta.** Os efeitos de cor no esporte são pequenos e dependem do contexto: vestir vermelho pesou só em lutas equilibradas (Hill e Barton, 2005, *Nature*), e ver verde baixou o esforço percebido em bicicleta (Akers et al., 2012), mas não em corrida (Briki e Majed, 2019). Por isso as decisões aqui seguem legibilidade e acessibilidade, que têm evidência forte, e não promessas de motivação pela cor.

## Como publicar (uns 10 minutos, tudo pelo navegador)

1. **Crie o repositório no GitHub.** Entre em github.com, clique em **New**, dê um nome, como `mrboom`, marque **Private** e clique em **Create repository**.
2. **Envie os arquivos.** Na página do repositório, clique em **uploading an existing file**. Arraste o `index.html`, o `sw.js`, o `manifest.webmanifest`, os ícones, a pasta `api` e este `README.md` e clique em **Commit changes**. Confira se os quatro arquivos `.js` da API ficaram dentro da pasta `api`.
3. **Importe na Vercel.** Entre em vercel.com com **Continue with GitHub**. Clique em **Add New… → Project**, escolha o repositório, clique em **Import** e depois em **Deploy**, sem mudar nada.
4. **Ligue o banco de dados.** No projeto, abra a aba **Storage**, clique em **Create Database** e escolha **Upstash for Redis**, no plano **Free**. Conecte ao projeto, com Production, Preview e Development marcados. A Vercel cria sozinha as variáveis `KV_REST_API_URL` e `KV_REST_API_TOKEN`.
5. **Crie a senha do administrador.** Em **Settings → Environment Variables**, adicione a variável `TREINO_PIN` com uma senha só sua e clique em **Save**.
6. **Publique de novo.** Na aba **Deployments**, abra o menu **⋯** do último deploy e clique em **Redeploy**, para o banco e a senha passarem a valer.
7. **Teste.** Abra o endereço do site e entre com o usuário `joao` e a senha do administrador. Mande o endereço para quem vai usar: cada pessoa cria a própria conta, e você libera em **Pessoas**.

## Atualizar o site depois

No GitHub, use **Add file → Upload files** para substituir os arquivos. Para os arquivos da API, entre primeiro na pasta `api` e faça o upload lá dentro. A Vercel publica a versão nova sozinha em cerca de um minuto. Com internet, o celular sempre abre a versão nova. A cópia guardada só é usada quando não há sinal.

## Bom saber

- Anote a carga e as repetições de cada série. É pelas repetições que o app avisa quando dá para subir a carga e quando é melhor baixar um pouco.
- Exercícios com alternativa têm a escolha **Principal / Alternativa** no alto do cartão. Escolhendo a alternativa, o nome, a animação, o passo a passo e o registro de cargas passam a ser dela.
- A seção **Por que o treino é assim** explica cada escolha com o estudo que a sustenta: tríceps com o braço acima da cabeça, panturrilha trabalhando alongada, agachamento fundo, ritmo das repetições, treino com lesão e outras.
- A seção **Seu progresso** mostra os dias de treino das últimas 4 semanas, o que ajustar no próximo treino e a evolução da carga em cada exercício.
- Em **Registro de cargas**, o botão **Baixar planilha** gera um arquivo com as cargas da pessoa, que abre no Excel e no Google Planilhas.
- Para usar como aplicativo: no Android, toque em **Instalar** no aviso do site ou, no Chrome, em **⋮ → Instalar app**. No iPhone, abra no Safari, toque em **Compartilhar** e depois em **Adicionar à Tela de Início**. No iPhone, o app da tela inicial pede a senha uma vez, separado do Safari.
- Se a internet cair na academia, a anotação fica guardada no celular e vai sozinha para a nuvem quando a conexão voltar, mesmo que o site seja fechado antes.
- Para trocar a senha do administrador, mude a variável `TREINO_PIN` na Vercel e faça **Redeploy**.
- O treino do João segue os aparelhos da Smart Fit de Patos de Minas: Smith no lugar do hack (na unidade sem Smith, leg press 45°) e panturrilha no leg press no lugar da panturrilha em pé.
- No iPhone, se a página pular sozinha para o fim ao fechar o teclado, o app volta para o exercício que estava sendo anotado. Para investigar um caso, o administrador tem **Copiar diagnóstico da tela** no menu.
