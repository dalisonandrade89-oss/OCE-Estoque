# Changelog

Todas as mudanças do **OCE (Ocupação de Estoque)** ficam registradas aqui.
Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) · Versionamento: [SemVer](https://semver.org/lang/pt-BR/) (`MAJOR.MINOR.PATCH`).
A versão mostrada no rodapé do app vem da constante `APP` no HTML e **tem de coincidir** com a entrada mais recente deste arquivo.

| Tipo de mudança | Sobe | Exemplo |
|---|---|---|
| Quebra de compatibilidade (formato do JSON muda, troca de arquitetura) | MAJOR | 1.4.2 → 2.0.0 |
| Funcionalidade nova, novo indicador ou gráfico | MINOR | 1.1.0 → 1.2.0 |
| Correção de bug, ajuste de texto/estilo, atualização só dos dados embutidos | PATCH | 1.1.0 → 1.1.1 |

**Regra do projeto:** toda modificação no webapp sobe a versão, atualiza `APP` no HTML e ganha uma entrada aqui.

---

## [Não lançado]

_Nada por enquanto._

---

## [1.2.0] — 2026-12-01

### Corrigido
- **“Editar livres da semana”** (antes “Editar totais da semana”): a janela mostrava e gravava o *total de endereços* da rua, mas o dado a corrigir é a **quantidade de endereços livres**. Agora edita os livres das ruas 1 a 23 da semana selecionada.

### Adicionado
- Botão **Atualizar total de endereços**: altera a quantidade de endereços (capacidade) das ruas após mudança física do estoque. Vale para a semana selecionada e as posteriores; semanas anteriores mantêm o total da época. Novas importações herdam o total da semana mais recente.
- Validação nas duas edições: livres não pode ser maior que o total da rua.

---

## [1.1.0] — 2026-11-30

### Adicionado
- **Dados em arquivo `.json`** (`ocupacao_dados.json`, na mesma pasta do app). Com o arquivo conectado, cada importação, exclusão, edição de totais ou mudança de limites é gravada nele automaticamente (Chrome/Edge, File System Access API).
- **Aviso visual no topo da tela** sobre o estado da gravação:
  - vermelho: nenhum JSON conectado (dados só no navegador) ou falha de gravação;
  - amarelo: arquivo conhecido, mas desconectado (precisa de permissão) ou navegador sem suporte;
  - verde: gravando automaticamente, com o horário da última gravação.
- Botões **Conectar JSON**, **Criar JSON**, **Reconectar** e **Trocar arquivo**; no painel de controles, **Baixar JSON** e **Abrir JSON** (plano B para qualquer navegador).
- Validação do arquivo ao abrir: rejeita JSON que não seja do OCE ou com semana inválida, sem sobrescrever o histórico.
- Se os dados do navegador forem mais recentes que o arquivo, o app pergunta qual prevalece.
- **Versão e histórico de versões no rodapé** (clique na versão); título da aba inclui a versão.

### Observações
- O `localStorage` continua como cópia de reserva. O JSON é o arquivo oficial do histórico.

---

## [1.0.0] — 2026-11-30

Versão inicial.

### Funcionalidades
- Importação da exportação “Posições vazias” (.xls/.xlsx), com ou sem a linha de cabeçalho (coluna B = Rua).
- Dashboard: % de ocupação, destaques automáticos da semana, indicadores (total, ocupados, livres, ruas em atenção/críticas), gráfico por rua, evolução dos livres, tabela por rua com semáforo e variações vs. semana anterior e ~1 mês.
- Histórico de 44 semanas (05/01 a 30/11/2026) embutido; limites de atenção/crítico editáveis (padrão 85%/90%).
- Copiar resumo para e-mail, exportar CSV, tema claro/escuro.
