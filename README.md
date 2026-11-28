# Azur Promilia — Tradução pt-BR

Tradução em português do Brasil para **Azur Promilia**, feita para usar com o patcher da comunidade
([Azur Promilia English Patch](https://github.com/Lani27/azur-promilia-english-patch), de Lani27).

Este repositório traz o pacote de tradução **mais atualizado**, com correções que ainda não chegaram
ao patch online. Você não precisa esperar a próxima atualização oficial.

- ✅ 72.190 textos traduzidos (100%)
- ✅ Nomes oficiais dos personagens mantidos
- ✅ Textos de interface ajustados para caber nos botões e painéis

<p align="center"><img src="imagens/exemplo-natureza.png" width="560" alt="Roda de elementos traduzida"></p>

---

## Por que importar este pacote?

No patch online, parte dos textos continuava em inglês, mesmo com "Português (Brasil)" selecionado.

![Por que alguns textos apareciam em inglês](imagens/por-que-ingles.png)

O patcher só usa uma frase traduzida quando o inglês dela é **exatamente igual** ao da época da tradução.
Quando o jogo ou o patcher atualiza e muda o inglês, mesmo que seja só um apóstrofo ou um espaço,
a tradução deixa de valer e o inglês aparece no lugar.

O pacote daqui é sempre ajustado ao inglês mais recente. Por isso fica 100% em português.

---

## Como instalar

**Antes:** tenha o patcher instalado e funcionando (siga o tutorial do repositório do patcher, linkado acima).

### 1. Baixe o pacote

Vá em **[Releases](../../releases/latest)** e baixe o arquivo **`pt-BR.language-pack.json.gz`**.

> ⚠️ **Não descompacte** o arquivo. Ele precisa continuar `.json.gz`.

### 2. Abra as configurações do patcher

Abra o patcher e clique em **Settings**, no canto superior direito.

![Clique em Settings](imagens/passo-settings.png)

### 3. Importe o pacote

Em **GAME LANGUAGE**, clique em **Import language pack…** e selecione o arquivo que você baixou.

![Clique em Import language pack](imagens/passo-importar.png)

### 4. Confira se deu certo

Volte para a tela principal do patcher. Em **TRANSLATION DATA** deve aparecer
**72190 translated; 0 use English fallback**.

![Confira o TRANSLATION DATA](imagens/passo-translation-data.png)

### 5. Abra o jogo

Clique em **Launch game**, no canto inferior direito.

![Clique em Launch game](imagens/passo-launch.png)

### 6. Confirme a atualização

Na primeira vez depois de importar, o patcher mostra a janela **"Translation update ready"**.
Clique em **Update and launch** para aplicar a tradução e abrir o jogo.

![Clique em Update and launch](imagens/passo-update-and-launch.png)

> Se clicar em **Cancel**, a tradução nova não é aplicada.

### 7. Aguarde a aplicação da tradução

Depois de clicar em **Update and launch**, o patcher começa a aplicar a tradução. Ele **reconstrói
os arquivos de texto do jogo** no seu PC com o pacote novo.

- ⏳ **Espere terminar.** Pode levar alguns minutos, conforme o seu PC.
- ❌ **Não feche o patcher** e não abra o jogo por fora enquanto ele trabalha.
- 📝 Dá para acompanhar o andamento no quadro **Patch journal**, do lado direito do patcher.
- 🎮 Quando terminar, o patcher **abre o jogo sozinho**, já em português.

Essa espera só acontece quando o pacote é novo, ou seja, na primeira vez depois de importar ou de
uma atualização do jogo ou do patcher. Nas próximas vezes, o **Launch game** abre o jogo direto.

> Se o processo for interrompido (por exemplo, se o PC desligar), abra o patcher de novo e clique em
> **Recover interrupted patch**, no canto inferior esquerdo. Depois repita o passo 5.

Pronto! O jogo abre em português. 🎉

---

## Como fica no jogo

| | |
|---|---|
| ![Tela de personagem](imagens/tela-personagem.jpg) | ![Perfil da personagem](imagens/tela-perfil.jpg) |
| ![Bênção Estelar](imagens/tela-bencao.jpg) | ![Abrigo de Kibos](imagens/tela-kibos.jpg) |
| ![Configurações de controle](imagens/tela-config.jpg) | ![Configurações da conta](imagens/tela-conta.jpg) |

### Sobre textos abreviados

O português costuma ser bem maior que o japonês e o inglês, e vários botões e campos do jogo têm
**tamanho fixo**. A fonte do jogo não diminui sozinha para caber, então o texto estoura ou é cortado.

Por isso, alguns textos de interface foram **abreviados de propósito** para caber, por exemplo:
"Desbloq." (Desbloquear), "Info." (Informações), "Config." (Configurações), "Vel." (Velocidade),
"Selecion.:" (Selecionado) e "Sede Fazenda" (Sede da Fazenda).

📖 **[Veja a lista completa de abreviações e o que cada uma significa](ABREVIACOES.md)**

Se algum botão ainda cortar o texto, é limite do layout do jogo, não erro de tradução. Abra uma
*Issue* com um print que a gente encurta na próxima versão.

Alguns textos pequenos continuam em inglês (ex.: "MORE", "BATTLE SKILL", "BIRTHDAY") porque fazem
parte da arte do jogo ou não ficam disponíveis para tradução no patcher.

---

## Como atualizar

Quando sair uma versão nova (veja o [CHANGELOG](CHANGELOG.md)), baixe o arquivo novo em
**[Releases](../../releases/latest)** e repita os passos 2 a 7. O pacote novo substitui o anterior.

## Perguntas comuns

**Alguns textos voltaram a aparecer em inglês.**
O jogo ou o patcher atualizou e mudou esses textos. Aguarde a próxima versão deste pacote. Ela sai assim que possível.

**Apareceu este erro ao importar:**

![Erro AP-LANGUAGE](imagens/erro-importacao.png)

Confira se o arquivo não foi descompactado nem renomeado e se o patcher está na versão mais recente.
Se continuar, abra uma *Issue* aqui com um print do erro.

**Quero voltar para o patch online.**
No patcher, em **GAME LANGUAGE**, selecione de novo o **Português (Brasil)** online.

**Achei um erro de tradução.**
Abra uma *Issue* com um print e, se possível, o texto como deveria ficar.

---

## Créditos

- Patcher e ferramentas de tradução: **Lani27**, [azur-promilia-english-patch](https://github.com/Lani27/azur-promilia-english-patch)
- Tradução pt-BR: comunidade brasileira de Azur Promilia

Projeto de fãs, sem vínculo com os desenvolvedores do jogo. Todos os direitos do jogo pertencem aos
seus respectivos donos.
