# Design geg-labs · A · Laboratório

Guia visual comum dos apps e sites da geg-labs. Nasceu na [GEG Store](https://github.com/geg-labs/geg-store) e vale
para **Android** (views programáticas, sem Compose/AppCompat) e **web** (CSS puro).

**Figma (biblioteca):** https://www.figma.com/design/ZVnuHxZBYCavzsDaWTqVX5
- **Capa**: resumo e níveis de aderência.
- **Fundamentos**: cores (claro/escuro), tipografia, medidas, sombras e ícones (`ic/*`).
- **Componentes**: Botão de ação, Botão de diálogo, Chip de filtro, Chip de ação, Interruptor, Campo, Item de menu,
  Menu, Diálogo, Ícone de app, Cartão de app e Cabeçalho, cada um com variante `Tema=Claro/Escuro`.

Para mudar o visual de todos os projetos, mude **primeiro aqui e no Figma**, depois em cada projeto.
O arquivo está no plano Starter: só 1 modo por coleção de variáveis (por isso há duas coleções, "Cor · Claro" e
"Cor · Escuro", e as variantes `Tema`) e não dá para publicar como biblioteca. Para usar em outro arquivo, copie os
componentes de lá.

## Documentos
| Arquivo | Conteúdo |
|---|---|
| [tokens.md](tokens.md) | cores, tipografia, medidas, raios e sombras, com os nomes no Android e na web |
| [componentes.md](componentes.md) | anatomia e medidas de cada componente |
| [movimento.md](movimento.md) | durações, curvas e animações características |
| [icones.md](icones.md) | ícones de interface e ícone de app |
| [web/tokens.css](web/tokens.css) | variáveis CSS prontas, com tema claro/escuro |

## Princípios
1. **Puxa do logo.** O verde em gradiente (`#74C01C` → `#00940F`) e o padrão orgânico de faixas são a assinatura.
   Aparecem no cabeçalho e no ícone, não espalhados pela tela inteira.
2. **Cartões flutuando sobre o gradiente.** Superfícies claras (ou escuras) com raio grande, sobrepondo o cabeçalho.
3. **Pílulas e tons, não bordas.** Botões e chips são pílulas preenchidas ou tonais (fundo suave + texto forte), sem contorno.
4. **Claro e escuro sempre.** Todo token tem os dois valores; no escuro, nada de sombra: borda branca a 6%.
5. **Movimento curto e com propósito.** 150–360 ms, sem bibliotecas; respeite "animações desligadas" do sistema.
6. **Sem dependências à toa.** Android: views próprias com `Canvas`/`Path` e `ValueAnimator`. Web: CSS e um pouco de JS.
7. **Texto em português, curto e direto.** Mensagens de erro no formato `O que houve · o que fazer`.

## Níveis de aderência
Cada projeto declara um nível. Quanto mais alto o número, mais liberdade.

| Nível | Nome | Obrigatório | Livre |
|---|---|---|---|
| 1 | **Estrito** | tokens, tipografia, medidas, componentes e movimento exatamente como aqui | só o conteúdo |
| 2 | **Família** | papéis de cor (`fundo`, `superficie`, `primaria`, `erro`…), tipografia, raios, ícones, movimento | layout, componentes novos; a `primaria` e o gradiente podem trocar de matiz, mantendo contraste e papéis |
| 3 | **Livre** | princípios, as duas fontes e o ícone de app no estilo da casa | todo o resto |

Na dúvida, use **Família**. A GEG Store é **Estrito** (é a referência).

### Como declarar no projeto
No `CLAUDE.md` (ou README) do repositório:

```md
## Design
Segue o guia geg-labs (https://github.com/geg-labs/.github/tree/main/design), nível **Família**.
Figma: https://www.figma.com/design/ZVnuHxZBYCavzsDaWTqVX5
Desvios: <liste aqui o que este projeto faz diferente e por quê>.
```

O Claude lê o guia antes de mexer no visual e não sai do nível declarado sem pedir.

## Fontes
Plus Jakarta Sans (Medium, SemiBold, Bold, ExtraBold) e JetBrains Mono Medium, ambas OFL (Google Fonts).
- **Android**: `.ttf` em `app/src/main/assets/fonts/` com a licença junto; carregar com `Typeface.createFromAsset`
  (ver `object Fonts` na GEG Store) e cair nas fontes do sistema se falhar.
- **Web**: Google Fonts ou os arquivos servidos pelo próprio site (`@font-face`), com `font-display: swap`.
