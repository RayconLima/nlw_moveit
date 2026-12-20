# MoveIt

Aplicação de desafios de pausa e alongamento inspirada no MoveIt da NLW: ciclos cronometrados liberam desafios, que concedem XP e podem aumentar o nível.

## Nota de estado — 20/12/2026

Esta é uma base de estudo, não uma versão atualizada ou pronta para produção. No histórico da branch `main`, o commit mais recente é `056f9ab` (`aula 3 finalizado`), de 27/02/2021.

O código implementa a interface e o fluxo básico de ciclos, desafios, XP e níveis. Ainda há limitações visíveis: o contador está configurado para apenas 6 segundos e o progresso fica somente em memória, então é perdido ao recarregar a página. Esta nota descreve o código existente; não certifica build, testes ou deploy.

## Executar localmente

Requer Node.js e Yarn:

```bash
yarn install
yarn dev
```

Abra [http://localhost:3000](http://localhost:3000).

## Tecnologias

Next.js 10, React 17 e TypeScript 4.2.
