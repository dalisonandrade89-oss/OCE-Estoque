# OCE — Ocupação de Estoque

Webapp local (um único HTML) que lê a exportação **“Posições vazias”** do WMS e devolve a ocupação por rua, com histórico semanal, variações e destaques prontos para o relatório.

- **Versão atual:** `1.2.0` (01/12/2026) — ver [CHANGELOG.md](CHANGELOG.md)
- **Arquivos:** `OCE_Ocupacao_de_Estoque.html` (app) · `ocupacao_dados.json` (histórico) — **mantenha os dois na mesma pasta**.

## Uso semanal
1. Abra o HTML no **Chrome ou Edge**. O Chrome pede, a cada abertura, que você reconecte o JSON (aviso amarelo → **Reconectar**).
2. **Importar Posições vazias** → escolha o arquivo (com ou sem cabeçalho; a coluna B é a Rua) → confirme a data.
3. Com o aviso **verde**, a semana já foi gravada no `ocupacao_dados.json`.
4. Use **Copiar resumo** para o e-mail ou imprima a tela (Ctrl+P).

## Aviso de gravação (topo da tela)
| Cor | Significado | O que fazer |
|---|---|---|
| Vermelho | Nenhum JSON conectado (ou falha ao gravar) | **Conectar JSON** (arquivo existente) ou **Criar JSON** |
| Amarelo | Arquivo conhecido, sem permissão nesta sessão, ou navegador sem suporte | **Reconectar**; sem suporte, use **Baixar JSON** após cada importação |
| Verde | Gravando automaticamente | Nada |

Primeira vez: **Conectar JSON** → selecione `ocupacao_dados.json` da pasta do app.

## Formato do JSON (esquema 1)
```json
{
"app":"OCE","esquema":1,"salvoEm":"2026-12-01T02:43:43.000Z","limites":{"atencao":85,"critico":90},
"semanas":{
"2026-11-30":{"totais":[108,551,…23 valores],"livres":[21,141,…23 valores]}
}
}
```
- Uma entrada por semana (data ISO); `totais` e `livres` com **23 valores**, ruas 1 a 23 em ordem.
- Ocupados = totais − livres (calculado pelo app). Edição manual é possível, mas arquivo inválido é rejeitado.

## Regras
- **Livres** = quantidade de linhas da exportação por rua (coluna B). Linhas com rua fora de 1–23 são ignoradas e informadas.
- **Total de endereços** de uma semana nova herda o da semana mais recente; quando a estrutura física mudar, use **Atualizar total de endereços** (vale para a semana selecionada e as posteriores). Para corrigir a quantidade de livres de uma semana, use **Editar livres da semana**.
- **Semáforo:** OK < atenção ≤ Atenção < crítico ≤ Crítico (padrão 85% / 90%, editáveis).
- Comparativos usam o **registro anterior** e o último registro até 28 dias antes; a data de cada um aparece no texto.

## Limitações
- Gravação automática só em Chrome/Edge; Firefox/Safari usam *Baixar/Abrir JSON*.
- O Chrome não guarda a permissão de gravação entre sessões; é preciso um clique em *Reconectar* ao abrir.
- Duas pessoas gravando o mesmo JSON ao mesmo tempo (pasta de rede) podem sobrescrever uma à outra.
- Leitura de Excel (SheetJS) e gráficos (Chart.js) vêm do CDN cdnjs: é preciso internet na abertura.
- Semana 05/10/2026 (1.333 livres) parece inconsistente na planilha de origem; revisar.

## Versionamento (regra do projeto)
A cada modificação: (1) subir a versão e acrescentar a entrada em `APP` no HTML (`version`, `date`, `changes`); (2) registrar no `CHANGELOG.md`; (3) abrir o HTML, importar um arquivo de teste e conferir o aviso, o rodapé e o console sem erros.
