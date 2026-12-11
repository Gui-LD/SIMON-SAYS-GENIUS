# 🎮 Genius — Simon Says

Um jogo de memória inspirado no clássico brinquedo eletrônico **Genius (Simon Says)**, com visual retrô dos anos 80.

O objetivo é observar uma sequência de luzes e sons e reproduzi-la na mesma ordem. A cada rodada, uma nova cor é adicionada à sequência, aumentando progressivamente a dificuldade.

## ✨ Funcionalidades

- **Três modos de jogo:**
  - 🕹️ **Clássico:** utilize os botões coloridos ou o teclado para repetir a sequência.
  - 🎤 **Voz:** fale o nome das cores na ordem apresentada.
  - 📷 **Câmera:** utilize movimentos das mãos nos cantos da imagem capturada pela webcam para selecionar as cores.
- **Dificuldade progressiva:** as sequências ficam maiores e mais rápidas a cada rodada.
- **Sistema de pontuação:** acompanhe a rodada atual e seu recorde.
- **Recordes individuais:** cada modo possui seu próprio recorde, salvo no navegador.
- **Efeitos sonoros:** sons gerados pela Web Audio API.
- **Modo estrito:** um erro encerra a partida.
- **Controle de som:** possibilidade de ativar ou desativar os efeitos sonoros.
- **Interface responsiva:** adaptada para diferentes tamanhos de tela.

## 🕹️ Como jogar

1. Clique em **INICIAR** para começar.
2. Observe atentamente a sequência de luzes e sons.
3. Repita a sequência na mesma ordem, selecionando as cores correspondentes.
4. A cada rodada, uma nova cor será adicionada.
5. Continue acertando para alcançar a maior pontuação possível!

### 🎨 Cores e controles

| Cor | Tecla |
|---|---|
| 🟢 Verde | Q ou 1 |
| 🔴 Vermelho | W ou 2 |
| 🟡 Amarelo | A ou 3 |
| 🔵 Azul | S ou 4 |

Também é possível clicar diretamente nos botões coloridos.

A tecla **Espaço** inicia ou reinicia uma partida quando ela não está em andamento.

## 🎤 Modo Voz

No modo Voz, o jogador deve falar o nome das cores na ordem correta.

Cores reconhecidas:
- Verde
- Vermelho
- Amarelo
- Azul

É necessário permitir o acesso ao microfone no navegador.

## 📷 Modo Câmera

No modo Câmera, o jogo utiliza a webcam para detectar movimentos nos quatro cantos da imagem.

Cada canto representa uma cor. Para jogar, fique centralizado diante da câmera e movimente a mão sobre o canto correspondente à cor desejada.

É necessário permitir o acesso à câmera. Esse modo deve ser executado diretamente em um navegador compatível, fora de ambientes que bloqueiem o acesso à webcam.

## ⚙️ Configurações

- **Modo estrito:** ligado por padrão. Ao errar, a partida termina. Quando desligado, é possível tentar novamente a sequência.
- **Som:** permite ativar ou desativar os efeitos sonoros.
- **Zerar recorde:** apaga o recorde do modo atualmente selecionado.

## 💻 Tecnologias utilizadas

- **HTML5:** estrutura da aplicação.
- **CSS3:** estilização, animações e layout responsivo.
- **JavaScript:** lógica e funcionamento do jogo.
- **Web Audio API:** geração dos efeitos sonoros.
- **Web Speech API:** reconhecimento de voz no navegador.
- **MediaDevices API:** acesso à câmera.
- **Canvas API:** processamento de imagem e detecção de movimentos.
- **LocalStorage:** armazenamento dos recordes e preferências.

## 🚀 Como executar

1. Baixe ou clone o projeto.
2. Localize o arquivo `index.html`.
3. Abra o arquivo em um navegador moderno, preferencialmente Google Chrome ou Microsoft Edge.
4. Clique em **INICIAR** e divirta-se!

Para utilizar os recursos de microfone e câmera, permita as respectivas permissões do navegador. Esses recursos podem exigir HTTPS ou execução em `localhost`, dependendo do navegador.

## 🎯 Objetivo do projeto

Desenvolver uma versão digital e interativa do clássico jogo Genius, combinando memória, atenção e velocidade de raciocínio com diferentes formas de interação: teclado, mouse, voz e câmera.

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

**Divirta-se e teste sua memória! 🧠🎮**
