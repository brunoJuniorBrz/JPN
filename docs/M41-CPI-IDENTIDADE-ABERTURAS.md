# M41 — Identidade das aberturas no equilíbrio de vazões

04/12/2026. Plano: M41, alternativas de pressão interna rastreáveis.

O caminho detailed-flow-balance descartava o ID ao converter as aberturas em pares área/Ce. Repetir um ID podia contar a mesma abertura duas vezes e alterar Cpi. A correção rejeita IDs repetidos dentro de cada cenário antes do cálculo, sem deduplicação silenciosa. IDs podem ser reutilizados em cenários independentes.

Regressão: duplicata idêntica e duplicata com Ce distinto devem falhar; duas áreas iguais com Ce distintos devem produzir Cpi no ponto médio, independentemente da ordem. Mantidos coeficientes existentes e tolerância de seis casas decimais para pressão em Pa. A validação não comprova que IDs distintos representam aberturas físicas distintas, nem verifica áreas declaradas contra levantamento. Não altera solver, rigidez, apoios, materiais ou norma. CI e revisão técnica pendentes; nenhum merge ou liberação. computedStructuralApproval=false; fabricationRelease=false; NOT_READY_BLOCKED.
