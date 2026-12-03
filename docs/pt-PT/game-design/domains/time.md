[English](../../../en/game-design/domains/time.md)

# Tempo

**ID:** FW-DOM-003 · **Estado: Proposta em discussão; direção de combate aceite** · 2026-12-03

Princípio: manipular localmente ritmo, duração e continuidade de acontecimentos. Não equivale a velocidade física direta, gravidade, alteração geométrica ou degradação estrutural. As operações, habilidades e fórmulas específicas continuam propostas.

![Conceito temporal](../../../../assets/concepts/time-flow.svg)

## Direção de combate aceite — evidência de discussão

Após a apresentação de exemplos de combate, o utilizador respondeu «esta bem». Regista-se aceitação da direção apresentada: o Tempo deve permitir dano direto autónomo, distinguindo resistência ao controlo temporal de resistência ao dano. Um boss imune à desaceleração não deve, por esse facto, ficar imune a todo o dano do artefacto. Não se interpreta esta resposta como aprovação do catálogo, nomes concretos de habilidades, retrocesso, valores ou fórmulas.

## Primitivas candidatas

| Operação | Representação |
|---|---|
| Aceleração | Aumentar o ritmo temporal de processos elegíveis. |
| Desaceleração | Diminuir o ritmo temporal de processos elegíveis. |
| Estase | Suspender temporariamente processos elegíveis. |
| Prolongamento | Aumentar a duração efetiva de um acontecimento elegível. |
| Abreviação | Reduzir a duração efetiva de um acontecimento elegível. |
| Retrocesso localizado | Restaurar um estado transitório anterior elegível; hipótese por validar. |

Aceleração, desaceleração e estase podem corresponder a parâmetros de ritmo de um mecanismo comum; prolongamento e abreviação atuam na duração elegível. Retrocesso é uma hipótese separada, com riscos de consistência de estado. Não constituem seis sistemas independentes obrigatórios.

## Fronteiras e proteção da progressão

Não reescreve o passado narrativo, memórias, progresso, recompensas ou cronómetros oficiais; não duplica recursos nem recupera livremente consumos, cooldowns, vida ou mortes. Se existir retrocesso, deverá respeitar estados elegíveis, colisões, dependências narrativas e autoridade do estado partilhado. Não assume viagem temporal global, envelhecimento instantâneo, imunidade, criação de energia ou alterações irreversíveis ilimitadas. Diferenciar Tempo de Entropia (degradação direta), Espaço (geometria) e Gravidade (aceleração gravitacional). Alcance, duração, custo, Ressonância, resistência, sincronização cooperativa e elegibilidade de processos por definir.

## Exemplos de habilidades — não aprovados

| Exemplo | Hipótese |
|---|---|
| Rutura Temporal | Dano direto por dessincronização temporal localizada; mecanismo ficcional a validar. |
| Campo de Estase | Abranda ou suspende processos e projéteis elegíveis; defesa e controlo. |
| Aceleração Temporal | Alterar o ritmo de ações e deslocação próprias; não equivale a controlar diretamente o momento linear. |
| Retrocesso Temporal | Regressar a uma posição anterior elegível mediante condições a definir. |
| Colapso Temporal | Instabilidade temporal localizada com dano continuado; mecanismo ficcional. |

Estilos ofensivo, defensivo e mobilidade são possibilidades de utilização do mesmo artefacto, não classes nem especializações permanentes. A capacidade de causar dano direto sem controlo efetivo deve ser demonstrada contra bosses resistentes.

## Aplicações conceptuais

| Contexto | Hipótese |
|---|---|
| Combate | Dano direto por dessincronização ou instabilidade temporal, independente da desaceleração aplicada; autonomia por validar. |
| Defesa | Abrandar projéteis elegíveis ou alterar janelas de reação. |
| Mobilidade | Alterar ritmo próprio sem teleportar. |
| Sobrevivência | Aumentar oportunidade de evasão; retrocesso posicional condicionado, se aprovado. |
| Exploração | Interagir com processos temporizados elegíveis, sem reescrever acontecimentos históricos. |
| Puzzles | Sincronizar mecanismos locais com ritmos diferentes. |
| Corridas | Alterar ritmo próprio e gerir janelas de passagem; checkpoints e cronómetro oficial protegidos. |
| Cooperação | Criar janelas temporais para ações coordenadas, sem substituir requisitos individuais. |

## Domínio e criação

Potência: magnitude da alteração temporal ou do efeito aplicável; Controlo: precisão, estabilidade e seleção de processos; Eficiência: consumo; Amplitude: extensão e alvos; Cadência: ritmo de ativação e recuperação. Pilares aprovados, aplicação específica proposta. Não confundir Cadência da habilidade com ritmo temporal do alvo. Conhecimento, reserva e Ressonância mantêm-se distintos.

## Experiência visual e validação

Abrir localmente [time.html](../../../../tools/design-lab/time.html). Modelo conceptual: resistência ao controlo reduz a desaceleração; dano direto de exemplo é independente dessa resistência e pode ter mitigação própria. Valores, percentagens e fórmulas não aprovados. Não simula física, dano efetivo de jogo, IA, cooldowns, rede ou retrocesso. Próximo domínio: Matéria.

Referências: [FW-PROP-001](../artifact-domain-boundaries.md), [FW-DOM-001](gravity.md), [FW-DOM-002](space.md), LOG-20261130-120/121/124/125, [domínio e progressão](../../systems/skills-mastery.md).
