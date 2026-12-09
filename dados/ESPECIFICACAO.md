# Especificação de exportação do corpus

Corte inclusivo: 1889-11-14. Enviar dados auditados em CSV, JSON, JSONL ou Parquet. Não é necessário reprocessar o corpus antes de verificar os relatórios existentes.

| Arquivo sugerido | Campos mínimos |
|---|---|
| resumo.json | versão, data de geração, documentos, palavras, tokens, unidade da participação brasileira, hash do manifesto |
| inventario.parquet | id, título, autor, data original, precisão da data, país de publicação, gênero, fonte, identificador ou URL, palavras, tokens, estado de inclusão, direitos |
| distribuicao.csv | ano, país, gênero, fonte, documentos, palavras, tokens |
| frequencias.parquet | termo, ano ou década, país (se disponível), ocorrências, total de palavras do subconjunto |
| auditoria.md | regras de corte, deduplicação, OCR, exclusões, casos ambíguos, resultados de verificações temporais |
| treinamento.json | arquitetura, parâmetros reais, tokenizer, tamanho do vocabulário, split, checkpoint, estágio, métricas |

Datas incertas devem ser identificadas; não inventar mês ou dia. Para documentos de 1889, comprovar inclusão antes ou no dia do corte. Distinguir publicação original de edição digitalizada. Separar origem de publicação de localização do repositório digital. Frequência normalizada por milhão de palavras = ocorrências / palavras do subconjunto * 1.000.000. Ausência de cobertura não equivale a zero ocorrências.

## Publicação

Revisar direitos, privacidade, credenciais, proveniência, denominadores e consistência dos totais antes de publicar. Manter corpus bruto e artefatos privados fora do repositório público. Exportar índices agregados e particionados para navegação estática. O formato atual da importação local do Atlas aceita lista JSON com year, date, country, genre, source e terms (contagens por documento), até 100 mil registros e 25 MB. Esse formato é transitório e não deve ser confundido com o índice público completo.
