# THERMOLAB — Grupo 9

Aplicação educacional interativa sobre a Lei de Resfriamento de Newton.

## Executar localmente
Abra `index.html` diretamente no navegador. Não há dependências de build ou backend.

## Publicar no Vercel
1. Extraia o ZIP.
2. Crie um repositório Git e envie o arquivo `index.html` para a raiz.
3. No Vercel, selecione **Add New → Project** e importe o repositório.
4. Como é um site estático, não precisa de build command. Deixe o output directory como `.` (raiz).
5. Faça o deploy.

## Conteúdo
- Dashboard térmico e simulador com parâmetros ajustáveis
- Gráfico SVG atualizado em tempo real
- Tabela de resultados e exportação CSV
- Resolução da EDO por etapas
- Comparação de cenários hipotéticos
- Desafio para calcular o tempo até 30 °C
- Discussão das aplicações e limitações do modelo

O modelo-base é T(t) = 25 + 50e^(-0,2t), com T(0)=75 °C e ambiente de 25 °C.
