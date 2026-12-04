# animacao2DII

Projeto Final da Disciplina **Animação 2D II**

**Desenvolvido por:** Rafael Girardi e Marcos Paulo.

## Descrição do Projeto

Criação de um conjunto de oito animações de um personagem bípede para jogos 2D, desenhado e animado no **Krita**, com implementação prevista na **Unity 6**.

O projeto busca aplicar os princípios fundamentais da animação 2D, priorizando a fluidez dos movimentos, a expressividade e a leitura das poses.

## Contexto

Jogo 2D de ação e aventura ambientado no Velho Oeste. O personagem utiliza uma corda com laço como sua principal ferramenta de combate. O público-alvo são jogadores que apreciam jogos 2D de ação e aventura.

## Personagem

O personagem escolhido é um **cowboy**, com idade aparente entre 30 e 40 anos. Confiante, descontraído, habilidoso e ágil, utiliza o laço como sua principal ferramenta de combate. Seus acessórios incluem chapéu, lenço, cinto, botas com esporas e uma corda.

O personagem foi desenvolvido no estilo **Thumbnail (silhueta)**, com elementos característicos que facilitam sua identificação mesmo sem detalhes internos. O chapéu, o lenço e a corda também contribuem para os movimentos secundários das animações.

## Estilo visual

- **Thumbnail (silhueta):** personagem representado por uma forma preenchida em preto, sem detalhes internos.
- **Perspectiva:** visão lateral (Side View).
- **Traço:** contornos definidos, poses legíveis e proporções consistentes.
- **Paleta de cores:** silhueta preta, fundo transparente nos sprites e fundo branco na apresentação dos quadros.
- **Princípios de animação:** antecipação, arcos, timing, spacing, squash e stretch e movimentos secundários.

## Lista de Animações

| **Animação** | **Quadros no PNG** | **Repete?** | **Descrição** |
|---|---:|---|---|
| Idle1 | 13 | Sim | Cowboy em repouso, com movimentos sutis de respiração. |
| Idle2 | 13 | Não | Ajusta a aba do chapéu e retorna à postura inicial. |
| Walk | 13 | Sim | Caminhada com passos firmes e descontraídos. |
| Run | 13 | Sim | Corrida com o tronco inclinado para a frente e passadas rápidas. |
| Jump | 13 | Não | Pulo vertical completo, da preparação à aterrissagem. |
| Attack | 13 | Não | Gira o laço acima da cabeça, lança à frente e recolhe a corda. |
| Hit | 13 | Não | Reage ao impacto frontal e recupera o equilíbrio. |
| Dead | 13 | Não | Perde o equilíbrio, cai no chão e permanece imóvel. |

## Frames das animações

![Frames das oito animações do Cowboy](SpriteSheets.png)

## Requisitos técnicos

| **Item** | **Configuração** |
|---|---|
| Tamanho | 256 x 256 pixels por sprite |
| FPS | 24 FPS |
| Perspectiva | Lateral |
| Pivô | Centro da base dos pés |
| Formato | Spritesheet e PNG com fundo transparente |
| Arquivos editáveis | Krita (.kra) |
| Motor de jogo | Unity 6 |

## Entregas

1. **Sprite sheets** dos oito movimentos do personagem.
2. **GIFs animados** de cada ação.
3. **Arquivos originais** de cada animação no formato do Krita (.kra).
4. **Estilo gráfico** Thumbnail – silhueta.
5. **Implementação** dos estados de animação na Unity 6.
6. **Repositório no GitHub** com a documentação e os arquivos do projeto.
