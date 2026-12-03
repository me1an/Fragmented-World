[English](../../../en/game-design/domains/space.md)

# Espaço

**ID:** FW-DOM-002 · **Estado: Proposta em discussão** · 2026-12-03

Princípio: manipular relações espaciais, posição, distância e geometria local. A Gravidade altera a aceleração gravitacional; o Espaço altera relações geométricas. Não é controlo universal de movimento, tempo ou matéria. Nenhuma operação, habilidade ou fórmula aprovada neste documento.

![Geometria espacial conceptual](../../../../assets/concepts/space-geometry.svg)

## Primitivas candidatas

| Operação | Representação |
|---|---|
| Transposição | Alterar a posição de um corpo entre locais válidos. |
| Aproximação | Reduzir a distância espacial entre pontos. |
| Afastamento | Aumentar a distância espacial entre pontos. |
| Distorção | Alterar a geometria de uma região. |
| Conexão | Estabelecer passagens entre locais válidos. |
| Descontinuidade | Interromper localmente a continuidade espacial; efeitos e limites por definir. |

Aproximação e afastamento podem ser parâmetros da mesma transformação geométrica; transposição e conexão partilham mapeamento de posições válidas; distorção é transformação local; descontinuidade exige delimitação própria. Não são seis sistemas independentes obrigatórios. As operações poderão ser combinadas após recuperação do conhecimento original, conforme regras de criação a aprovar.

## Fronteiras e proteção da progressão

Não cria massa, altera tempo, manipula gravidade diretamente, reescreve memórias ou torna qualquer local acessível. Não permite teleportar para coordenadas arbitrárias, atravessar bloqueios narrativos, ignorar checkpoints, sobrepor corpos a sólidos ou eliminar inimigos por corte espacial instantâneo. Proposta de condições: origem e destino elegíveis; volume livre; percurso e dependências narrativas válidos; consentimento/elegibilidade de aliados e regras de resistência a definir. Alcance, duração, custo, Ressonância, colisões, orientação e conservação de velocidade à saída permanecem em aberto. Não assumir viagem intermundos pelo Espaço sem requisitos narrativos e de Sintonia aplicáveis.

## Aplicações conceptuais — não são habilidades aprovadas

| Contexto | Hipótese de utilização |
|---|---|
| Combate | Deformação espacial localizada que produz tensão ou cisalhamento ficcional, sem depender de teleportar o boss. Dano e resistência por validar. |
| Defesa | Alterar trajetórias através da geometria de uma região ou aumentar o percurso de um ataque; não imunidade automática. |
| Mobilidade | Encurtar percurso ou estabelecer ligação entre pontos válidos; não acelerar o tempo. |
| Sobrevivência | Criar distância de perigos e reposicionar-se; manter vulnerabilidades e custos. |
| Exploração | Ligar superfícies acessíveis, atravessar lacunas permitidas; respeitar dependências narrativas. |
| Puzzle | Alterar distância ou ligação entre elementos sem mudar a sua matéria. |
| Corrida | Reduzir percurso permitido; validar passagens e checkpoints obrigatórios. |
| Cooperação | Criar oportunidades de posicionamento ou passagens para aliados, sem compensar automaticamente requisitos individuais. |

## Domínio e criação

Potência: magnitude da deformação; Controlo: precisão geométrica, posição e estabilidade de passagem; Eficiência: consumo; Amplitude: extensão, alcance e alvos; Cadência: ritmo de ativação e recuperação. Pilares aprovados, efeitos específicos propostos. Não definir multiplicadores, fórmulas ou habilidades definitivas antes de aprovação.

## Experiência visual e validação

Abrir localmente [space.html](../../../../tools/design-lab/space.html). Modelo de distância efetiva com contração/expansão e conexão ilustrativa; altera distância de exemplo, fator geométrico e elegibilidade do destino/checkpoint. Modelo não autoriza deslocação nem implementação: não simula colisão, física, custo real, combate, movimento ou rede.

Pendente: validar autonomia contra boss resistente, fronteiras com Gravidade/Vínculo/Selamento e regras de movimento/colisão. Próximo domínio: Tempo.

Referências: [FW-PROP-001](../artifact-domain-boundaries.md), [FW-DOM-001](gravity.md), LOG-20261130-120/121/124/125, [domínio e progressão](../../systems/skills-mastery.md).
