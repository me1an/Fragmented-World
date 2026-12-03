[English](../../../en/game-design/domains/gravity.md)

# Gravidade

**ID:** FW-DOM-001 · **Estado: Proposta em discussão** · 2026-12-03

Princípio: manipulação de campos gravitacionais locais. A identidade é alterar a aceleração gravitacional e seus efeitos, não controlar toda a força ou movimento. Não confundir peso aparente com massa. Nenhuma característica, habilidade, fórmula ou catálogo aprovado neste documento.

![Campo gravitacional conceptual](../../../../assets/concepts/gravity-field.svg)

## Primitivas candidatas

| Operação | Representação |
|---|---|
| Atração | Atrair corpos para uma origem gravitacional. |
| Repulsão | Afastar através de campo inverso; regra ficcional. |
| Intensificação | Aumentar intensidade do campo. |
| Redução | Diminuir intensidade do campo. |
| Orientação | Alterar direção da gravidade local. |
| Compressão | Concentrar forças numa região; depende de gradientes, não alteração direta de material. |
| Neutralização | Compensar gravidade numa área delimitada. |

As operações podem sobrepor-se: intensificação/redução são parâmetros de magnitude; orientação altera o vetor; atração/repulsão são configurações radiais; compressão depende de gradiente; neutralização é compensação. Não constituem sete sistemas independentes nem sete habilidades obrigatórias.

## Limites e fronteiras

Não cria ou altera massa, não teletransporta, não altera tempo, não manipula magnetismo ou cognição, nem garante controlo absoluto de movimento. Campos inversos são ficção. Alcance, duração, custo, resistência, seleção de alvos, efeitos sobre aliados e objetos e tratamento de colisões são questões em aberto. Singularidades físicas reais e destruição ilimitada não são consequências necessárias do domínio.

## Aplicações conceptuais — não são habilidades aprovadas

| Contexto | Hipótese de utilização |
|---|---|
| Combate | Pressão diferencial e impacto físico por campo; não depende de deslocar o boss. Resistência a controlo não equivale automaticamente a imunidade a dano; perfil de dano por definir. |
| Defesa | Desviar trajetórias de projéteis físicos mediante campo e posicionamento; não bloqueia todo o dano. |
| Mobilidade | Reduzir peso aparente ou orientar queda própria; sem teleporte. |
| Exploração | Interagir com desníveis, cargas e superfícies; respeitar dependências narrativas. |
| Puzzle | Alterar peso efetivo ou deslocar objeto por aceleração gravitacional; não alterar sua forma. |
| Corrida | Gerir trajetória, aderência e aterragem por campos locais, sujeito a limites de controlo. |
| Cooperação | Criar oportunidades de posicionamento para outros domínios sem copiar as suas operações. |

## Domínio e criação

Potência: magnitude; Controlo: direção, precisão e estabilidade; Eficiência: custo; Amplitude: extensão e alvos; Cadência: ritmo de ativação. Aplicar os pilares aprovados sem aprovar fórmulas. A criação posterior de habilidades pode combinar primitivas dentro das fronteiras e exige conhecimento, reserva e Ressonância segundo regras a definir.

## Experiência visual e validação

Abrir localmente [gravity.html](../../../../tools/design-lab/gravity.html). Modelo vetorial 2D exclusivamente ilustrativo, sem física de jogo, IA, dano, colisões ou balanceamento. Alterar direção, intensidade, campo radial e resistência ao deslocamento; observar o vetor aplicado a um corpo. A resistência apenas reduz o deslocamento ilustrado, não demonstra dano a bosses.

Pendente: validar autonomia real contra boss resistente, definir fronteiras e aprovar primitivas antes de criar catálogo concreto. Próximo domínio: Espaço.

Referências: [FW-PROP-001](../artifact-domain-boundaries.md), LOG-20261130-120/121/124/125, [domínio e progressão](../../systems/skills-mastery.md).
