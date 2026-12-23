# C.A.R. — Crime, Asphalt & Respect
### Red Skull Studio | Prévia técnica gratuita

Uma cidade costeira explorável com visual retrô inspirado na era PS2, direção arcade
e câmera em terceira pessoa. Esta edição é um recorte de desenvolvimento, não o
jogo final comercial.

## Download V53 / Engine 0.12

**[Baixar a prévia gratuita para Windows x64](https://github.com/PsychoButterflyX/CAR-Red-Skull-Preview/releases/download/v0.12-preview-2026-12-23/CAR-Preview-V53-Engine-0.12-Windows-x64.zip)** | [Notas da versão](https://github.com/PsychoButterflyX/CAR-Red-Skull-Preview/releases/tag/v0.12-preview-2026-12-23)

## Como jogar

1. Baixe o arquivo ZIP para Windows x64 na seção **Releases**.
2. Extraia o ZIP inteiro para uma pasta local. Não execute os arquivos dentro do ZIP.
3. Abra **JOGAR-CAR.cmd**.
4. Para experimentar a base da engine, abra **TESTAR-RED-SKULL-3D-V12.cmd**
   separadamente, depois de fechar o jogo.

Requer Windows x64 com driver gráfico compatível com OpenGL 3.3. O jogo é
compilado; não é necessário instalar Godot, Blender, Python ou compiladores.
O executável de distribuição utiliza o mesmo código-base V53, com física Jolt e câmera nativa; o protocolo de testes automatizados foi desativado nesta compilação pública. Desempenho depende da máquina e do driver. Esta prévia não possui assinatura
digital comercial; o Windows pode mostrar um aviso de aplicativo desconhecido.
Confira a origem e a soma SHA-256 publicada antes de executar.

### Controles principais

| Ação | Tecla |
|---|---|
| Caminhar / dirigir | W, A, S, D |
| Câmara | Mouse |
| Correr / turbo no carro | Shift |
| Pular / freio de mão no carro | Espaço |
| Entrar/sair do carro | E |
| Faróis | F |
| Modo visual retrô | F9 |
| Alternar estações de rádio / ligar e desligar | Setas esquerda/direita/baixo |
| Menu de pausa (ambiente, mapa, áudio, tutorial) | TAB |
| Mapa | M |
| Alternar tela cheia / janela | F11 |
| Foco da câmera | Botão direito do mouse |
| Voltar/fechar menu ou liberar cursor | Esc |
| Sair do jogo | TAB > Sair do jogo > Confirmar |

O mundo aberto, a direção, a movimentação, a câmera, trânsito e pedestres,
iluminação e apresentação retrô são os focos da demonstração. Conteúdo, sistemas
e otimizações ainda estão em desenvolvimento; não interprete a prévia como o
produto comercial completo ou como garantia de qualidade/desempenho final.

## Red Skull Engine

O laboratório 0.12 é independente e demonstra oito direções de caminhada e
corrida, câmera livre/foco, pulo, aterrissagem, colisão por cápsula Jolt e
transições de animação. Use WASD, Shift, Espaço, botão direito do mouse,
setas para girar a câmera, P para pausar, R para reiniciar e Esc para sair.
O controlador 0.12 ainda não está integrado ao jogo V53.

O jogo agora abre em tela cheia e inclui quatro páginas no menu TAB: Ambiente,
Mapa, Áudio (seis canais e preferências locais) e Tutorial. Reiniciar e sair exigem
confirmação. Missões e equipamentos da versão Godot ainda não estão portados.
Os previews Ambiente/Interface demonstram apenas áudio do menu.

**[Entenda a arquitetura →](ARCHITECTURE.md)**

O repositório público contém apenas esta distribuição congelada e sua
documentação. O código-fonte do jogo, da engine e as revisões posteriores não
integram a edição pública. Download gratuito não significa código aberto ou
autorização de redistribuição dos recursos isolados.

© 2026 Red Skull Studio. Todos os direitos reservados às obras próprias.
Bibliotecas e conteúdos de terceiros mantêm seus próprios termos e créditos,
incluídos no pacote, quando aplicável.
