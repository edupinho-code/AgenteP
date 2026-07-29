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

| Tela | Arranjo |
| --- | --- |
| ≥ 861px (Windows, tablet em paisagem) | Chat e painel técnico lado a lado, controles no rodapé |
| ≤ 860px (tablet retrato, celular) | **Os 3 painéis visíveis**: chat em cima, **controles no meio**, camadas técnicas embaixo |
| ≤ 620px | Controles em duas linhas (progresso acima, botões abaixo) |
| ≤ 430px (Razr 50 dobrado / tela externa) | Controles em linha única, cabeçalho técnico reduzido à fase atual |
| altura ≤ 620px (paisagem no celular, tela externa) | Não há altura para empilhar: alterna entre Chat e Técnico, com os controles no topo |
| altura ≤ 430px | Campo de digitação decorativo é ocultado para devolver área de leitura |

No celular e no tablet o seletor no topo tem três estados — **Ambos** (padrão,
os 3 painéis juntos), **Chat** e **Técnico**, estes dois para dar tela cheia a
um painel quando for preciso ler algo em detalhe.

Pontos de atenção tratados:

- A **barra de controles é um rodapé global**, fora do painel técnico — antes
  ela desaparecia junto com o painel quando a aba Chat estava ativa no celular.
- No celular e no tablet **os controles não ficam na borda inferior**. Navegadores
  Android em modo edge-to-edge (padrão no Android 15) reportam altura de viewport
  incluindo a faixa da barra de navegação do sistema, e nem sempre devolvem
  `env(safe-area-inset-bottom)` — qualquer elemento colado embaixo é encoberto.
  Empilhado, a barra fica entre o chat e o painel técnico; em tela baixa, no topo.
  Na borda inferior sobra só o fim do log, que rola.
- A altura da janela ainda é medida em JS (`--app-h`, o menor entre `innerHeight`
  e `visualViewport.height`), com `100dvh` como fallback.
- Balões e cards do chat têm largura fluida (`min(285px, 100vw - …)`), sem
  rolagem horizontal em nenhuma largura testada (verificado de 320px a 1440px).
- Alvos de toque de 38–46px no celular; `font-size: 16px` no campo de chat para
  evitar o zoom automático do iOS.
- `prefers-reduced-motion` respeitado e foco visível nos controles.

### Regra de ouro das media queries

Toda consulta baseada em **altura** (`max-height`) é obrigatoriamente combinada
com `max-width: 860px`. Sem isso ela vaza para o layout de duas colunas do
desktop, onde as regras de linha do grid pressupõem o empilhado — o resultado
é a barra de controles caindo na mesma célula do painel técnico.

A verificação automatizada varre 140 combinações de viewport (14 larguras ×
10 alturas) checando três invariantes: nenhuma sobreposição entre os três
painéis, nenhuma rolagem horizontal e a barra de controles sempre dentro da
janela.
