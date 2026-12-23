# Red Skull Engine — arquitetura da prévia 0.9

## Objetivo

Engine 3D modular em C++ e OpenGL para jogos independentes, com foco em
desempenho, previsibilidade, reaproveitamento e desenvolvimento assistido por IA.
A Godot é referência de organização por cenas, recursos e subsistemas; a Red
Skull Engine não é um fork da Godot. C.A.R. é o primeiro jogo em desenvolvimento
que utiliza e valida partes dessa infraestrutura.

## Visão geral

O diagrama distingue a arquitetura-alvo e os recursos efetivamente demonstrados.
Não significa que toda a estrutura já esteja ligada ao executável principal.

```mermaid
flowchart TD
    A["Entrada: teclado / mouse / controle"] --> B["Loop e ações"]
    B --> C["Entidades, componentes e cenas"]
    C --> D["Simulação / Física (Jolt)"]
    C --> E["Animação e comportamento"]
    C --> F["Recursos e memória"]
    F --> G["Modelos, texturas e áudio"]
    D --> H["Estado interpolado"]
    E --> H
    H --> I["Câmera / visibilidade"]
    G --> J["Renderização (OpenGL)"]
    I --> J
    J --> K["Iluminação, pós-processo e HUD"]
    L["Ferramentas de desenvolvimento / QA"] -.-> C
    L -.-> F
    L -.-> J
    C --> M["Regras específicas do jogo C.A.R."]
```

## Responsabilidades dos módulos

| Módulo | Responsabilidade | Estado na prévia |
|---|---|---|
| Core | Matemática, tempo, ciclo de vida e tick fixo | Base demonstrada |
| Memória | Reservas RAII, limites por categoria, alocação PMR, contadores | Laboratório 0.9 |
| Cenas | Entidades, transforms, componentes e recursos declarativos | Laboratórios separados |
| Recursos | Catálogo de modelos, verificação, cache e albedo | Laboratórios 0.8–0.9 |
| Renderização | OpenGL, visibilidade, materiais e apresentação | Jogo e laboratórios |
| Inputs/câmera | Mapeamento de ações, câmera livre e orbital | Parcial |
| Física | Encapsulamento Jolt, colisões e corpos | Jogo e laboratório |
| Animação | Locomoção, camadas e estados | Recursos do jogo; módulo genérico incompleto |
| Áudio | Efeitos, música e reprodução | Recursos do jogo; módulo genérico incompleto |
| Mundo | Chunks, streaming, descarte de objetos fora da visão | Recursos do jogo; integração incremental |
| IA de NPCs | Movimento, comportamento e navegação | Parcial; módulo genérico em desenvolvimento |
| UI/persistência | HUD, menus, opções e saves | Parcial |
| Ferramentas/QA | Testes, configuração e descoberta de capacidades por agentes | Base interna demonstrada |

## Fluxo de uma cena

1. Dados descritivos de uma cena informam identidades, transforms e componentes.
2. O carregador valida referências e prepara a representação em memória.
3. Sucessivos ticks fixos atualizam os estados de física e gameplay; renderização
   interpola o estado, aplica a câmera e determina a geometria a processar.
4. Modelos repetidos podem compartilhar a mesma geometria/textura em cache.
5. O gerenciador de recursos controla o ciclo de vida e permite descarregar
   objetos sem manter suas reservas indefinidamente.

A integração completa entre catálogo de modelos reais, cenas e física é uma
próxima etapa. Hoje os testes de cena e o laboratório de recursos ainda são
aplicações separadas. O jogo possui sistemas específicos já funcionando.

## O que o laboratório 0.9 demonstra

O showroom apresenta quatro instâncias referenciando dois modelos, com
compartilhamento dos recursos dos modelos repetidos. O painel diferencia
alocação de instâncias, payload de malhas CPU, buffers temporários e estimativas
de geometria/texturas GPU. A tecla U descarrega as instâncias e libera a memória
contabilizada; L recarrega, B exercita limites e recusa controlada.

As medidas são bytes monitorados pelo laboratório, não uso total de RAM/VRAM
nem promessa de performance. A biblioteca gráfica pode alocar recursos
temporários antes da decisão de admissão de um modelo residente.

## Desenvolvimento assistido por IA

A engine possui contratos e documentação estruturada para que agentes encontrem
o módulo responsável e seus testes. A organização separa direção/especificação,
pesquisa, arte, engenharia, desempenho, integração e QA independente. O agente
sugere ou implementa mudanças em escopos delimitados; testes constituem o gate
de integração. A IA não precisa estar rodando para abrir ou jogar o C.A.R.
Nem os modelos de IA, nem suas credenciais, nem os perfis internos, nem o
código-fonte da engine fazem parte desta distribuição.

## Bibliotecas e projeto

- C++: lógica, dados, lifetime e integração.
- OpenGL e raylib: janela, desenho, entrada e backend gráfico.
- Jolt Physics: física 3D.
- glTF/GLB: um dos formatos de intercâmbio de modelos, com subconjunto
  documentado nos testes de recursos.
- C.A.R.: jogo consumidor, com regras e ativos próprios; não faz parte do
  núcleo genérico da engine.

Esta documentação é uma visão pública da arquitetura, não um SDK, projeto
open-source ou garantia de que todos os módulos estão prontos. O desenvolvimento
posterior permanecerá privado.
