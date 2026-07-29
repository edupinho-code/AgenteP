# Agentic Payments BR — Jornada Interativa

Demo de página única que simula a jornada de um pagamento agêntico no mercado
brasileiro (cartão de crédito tokenizado e PIX via ITP/Banco), com três painéis:

1. **Chat** — conversa entre usuário e agente de IA
2. **Camadas técnicas** — motor de busca, guardrails Go Core, AP2/Mandates e a
   bifurcação Cartão × PIX, com o log de mensagens em tempo real
3. **Controles** — iniciar/pausar, passo a passo, reiniciar, barra de progresso
   e velocidade

## Como executar

Abrir `index.html` no navegador. Não há build, servidor, dependência ou
instalação — é um único arquivo HTML.

> As fontes (Inter e IBM Plex Mono) vêm do Google Fonts. Sem internet a demo
> continua funcionando normalmente, apenas com as fontes de sistema.

Atalhos de teclado: `ESPAÇO` play/pause · `←` `→` navegar · `R` reiniciar.

## Responsividade

A jornada e a lógica são idênticas em todos os tamanhos de tela; muda apenas o
arranjo dos painéis.

| Largura | Arranjo |
| --- | --- |
| ≥ 861px (Windows, tablet em paisagem) | Chat e painel técnico lado a lado, controles no rodapé |
| ≤ 860px (tablet retrato, celular) | Um painel por vez, alternado pelas abas **Chat / Técnico** |
| ≤ 620px | Controles em duas linhas (progresso acima, botões abaixo) |
| ≤ 430px (Razr 50 dobrado / tela externa) | Controles em linha única, cabeçalho técnico reduzido à fase atual |
| altura ≤ 620px (paisagem no celular) | Painel técnico rola por inteiro para o log não ser esmagado |
| altura ≤ 430px (tela externa do dobrável) | Campo de digitação decorativo é ocultado para devolver área de leitura |

Pontos de atenção tratados:

- A **barra de controles é um rodapé global**, fora do painel técnico — antes
  ela desaparecia junto com o painel quando a aba Chat estava ativa no celular.
- Balões e cards do chat têm largura fluida (`min(285px, 100vw - …)`), sem
  rolagem horizontal em nenhuma largura testada (verificado de 320px a 1440px).
- `100dvh` + `env(safe-area-inset-*)` para a barra do navegador Android e para
  o gesto de navegação do sistema.
- Alvos de toque de 38–46px no celular; `font-size: 16px` no campo de chat para
  evitar o zoom automático do iOS.
- `prefers-reduced-motion` respeitado e foco visível nos controles.
