# LicitAI

Pipeline em Python que transforma documentos de licitações, contratos administrativos e legislação brasileira em dados estruturados. Ele extrai o texto, classifica o documento, segmenta o conteúdo pela estrutura jurídica e gera JSON rastreável até o arquivo de origem, como base para uma futura arquitetura RAG (*Retrieval-Augmented Generation*).

> **Projeto em desenvolvimento.** Este README descreve a branch `main`. Embeddings, ChromaDB e busca por similaridade estão em desenvolvimento na branch `develop` e ainda não foram integralmente validados.

## O problema

Documentos de contratações públicas chegam em formatos variados, às vezes digitalizados, com cabeçalhos repetidos e tabelas que perdem o sentido em texto corrido. Suas estruturas também diferem: leis têm artigos, contratos têm cláusulas e editais têm seções numeradas.

Cortar esse material em blocos de tamanho fixo separa regras de suas condições e apaga a referência à origem. O LicitAI segmenta cada documento pela sua própria estrutura e registra essa referência nos metadados.

## Pipeline

```mermaid
flowchart TD
    A["Documento<br/>data/raw"] --> B["Extração de texto<br/>com OCR como alternativa para PDFs"]
    B --> C["JSON do documento<br/>data/interim"]
    C --> D{"Classificação<br/>documental"}
    D -- "lei" --> E["LawChunker<br/>artigos"]
    D -- "edital, contrato, ata,<br/>aditivo, declaração" --> F["SectionChunker<br/>cláusulas e seções"]
    D -- "outros" --> G["GenericChunker<br/>blocos de texto"]
    E --> H["JSON de chunks e tabelas<br/>data/processed"]
    F --> H
    G --> H
    H -.-> I["Embeddings, ChromaDB e busca<br/>branch develop"]
    I -.-> J["Respostas com LLM"]

    classDef ok fill:#d1f0d9,stroke:#2e7d32,color:#111
    classDef parcial fill:#fff3cd,stroke:#b58900,color:#111
    classDef futuro fill:#eeeeee,stroke:#777777,color:#333,stroke-dasharray:5 5
    class A,B,C,F,G,H ok
    class D,E,I parcial
    class J futuro
```

Verde: implementado. Amarelo: parcial ou em desenvolvimento. Cinza: planejado.

- **Extração e OCR:** os extratores são tentados em ordem até que um obtenha texto. Em PDFs, a sequência é `pdfplumber`, `pypdf` e, por último, OCR em português com Tesseract a 300 DPI.
- **Tabelas:** as tabelas de PDF extraídas pelo `pdfplumber` viram chunks próprios, com página e índice de origem.
- **Classificação:** regras sobre o nome do arquivo e o conteúdo identificam seis tipos documentais, além do genérico.
- **Limpeza:** cabeçalhos, rodapés e numeração de página são removidos antes da segmentação estrutural.
- **Erros:** a falha de um extrator não interrompe o fluxo. Esgotadas as opções, é lançada `DocumentExtractionError`. Se um chunker especializado não produz resultado, o genérico assume.

## Estratégias de chunking

| Documento | Unidade principal | Subdivisão acima de 1.800 caracteres |
|---|---|---|
| Contratos, atas e aditivos | Cláusula (`CLÁUSULA PRIMEIRA – DO OBJETO`) ou seção numerada | Subitens (`1.1`) e alíneas (`a)`) |
| Editais | Seção numerada (`1. DO OBJETO`) | Subitens e alíneas |
| Modelos de declaração | Item com marcação (`1. ( ) Declaro...`) | Subitens e alíneas |
| Leis | Artigo, com título, capítulo e seção nos metadados | Incisos (`I -`) e parágrafos com hífen (`§ 1º -`) |
| Outros | Bloco de até 1.000 caracteres, cortado entre palavras | Não se aplica |

Quando uma unidade é dividida, seu cabeçalho se repete nas partes seguintes. O preâmbulo de editais e contratos também é preservado.

## Exemplo de entrada e saída

Entrada: `data/raw/RENOVAÇÃO-DE-ATA.pdf`, um aditivo de 2 páginas. A execução gera 5 chunks: preâmbulo, três cláusulas e uma tabela. Este é o chunk da primeira cláusula, com o conteúdo abreviado:

```json
{
    "chunk_id": "1ec1ed69-0887-41e6-8e8f-b60861c8b9b7",
    "document_id": "d7ab35c1-2858-493a-b04c-d0d70e3bed31",
    "chunk_index": 1,
    "content": "CLÁUSULA PRIMEIRA – DO OBJETO\nO objeto da presente ata trata da renovação [...]",
    "metadata": {
        "file_name": "RENOVAÇÃO-DE-ATA.pdf",
        "document_type": "addendum",
        "source_path": "data/raw/RENOVAÇÃO-DE-ATA.pdf",
        "section_type": "clause",
        "section_title": "CLÁUSULA PRIMEIRA – DO OBJETO",
        "section_number": "CLÁUSULA PRIMEIRA ",
        "section_part": null,
        "processed_at": "2026-12-07T09:17:33.581664",
        "document_size": 2989,
        "file_size_bytes": 118635,
        "page_count": 2
    }
}
```

O chunk de tabela mantém a relação entre as colunas:

```text
LOTE/ ITEM | DESCRIÇÃO | VALOR ANTERIOR R$ | % | VALOR REAJUSTADO R$
01/01 | Horas técnicas para manutenção [...] | 98,00 | 3,81 | 101,73
```

## Arquitetura

```text
app/main.py          # Composição e execução do pipeline
modules/documents/   # Extração: caso de uso, contrato e extratores por formato
modules/chunks/      # Classificação, segmentação e persistência dos chunks
data/                # raw (entrada), interim (texto extraído), processed (chunks)
tests/               # Testes automatizados e fixtures
```

Cada módulo separa `application`, `domain` e `infra`. O extrator é injetado no caso de uso, o que permite testá-lo com um dublê. Para suportar um novo formato, implemente `DocumentExtractorRepository` e registre a classe no `SmartDocumentExtractor`. Um novo tipo documental exige uma regra de classificação e um chunker associado em `ChunkDocumentUseCase`.

| Tecnologia | Responsabilidade no projeto |
|---|---|
| Python | Linguagem do pipeline; ODT e CSV são lidos com a biblioteca padrão |
| pdfplumber e pypdf | Texto e tabelas de PDF |
| pdf2image, Poppler, pytesseract e Tesseract | OCR |
| python-docx | Documentos DOCX |
| pandas, openpyxl e odfpy | Planilhas XLSX e ODS |
| pytest e GitHub Actions | Testes e integração contínua |

## Instalação e execução

Requer Python 3.11 ou superior. Em Debian ou Ubuntu, instale o suporte a ambientes virtuais e as dependências de OCR:

```bash
sudo apt-get update
sudo apt-get install -y python3-venv poppler-utils tesseract-ocr tesseract-ocr-por
```

```bash
git clone https://github.com/Rzirbes/rag-manager-licitai.git
cd rag-manager-licitai
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Execute o pipeline a partir da raiz do repositório:

```bash
python -m app.main
```

O documento de entrada é definido em `arquivo_alvo`, no arquivo `app/main.py`. Não há variáveis de ambiente a configurar.

## Testes e qualidade de dados

```bash
pytest tests/ -v
```

A suíte da `main` tem 8 testes, todos aprovados na última verificação local (Python 3.13). O [GitHub Actions](.github/workflows/ci.yml) a executa com Python 3.11 em pushes e pull requests para `main` e `develop`.

| Alvo | Testes | Cenários |
|---|---|---|
| Caso de uso de extração | 2 | Texto e metadados obrigatórios; conversão de falhas em erro específico |
| Extrator `pypdf` | 3 | PDF real; extensão inválida; arquivo inexistente |
| `SmartDocumentExtractor` | 3 | PDF real; DOCX corrompido; arquivo inexistente |

Durante a execução, o pipeline rejeita extensões incompatíveis e textos vazios, e descarta tabelas com menos de 2 linhas, 2 colunas ou 6 células. Não há validação do JSON por schema nem testes dedicados a OCR, classificação e chunking.

Em uma verificação manual com documentos reais, as minutas de contrato e de ata foram segmentadas em 12 a 19 cláusulas cada, e o modelo de declarações, em 11 itens.

## Status de desenvolvimento

| Funcionalidade | Status | Observação |
|---|---|---|
| Extração de PDF, DOCX, ODT, XLSX, ODS e CSV | Implementada | CSV em UTF-8, separado por vírgula |
| OCR em português | Implementada | Sem teste automatizado |
| Tabelas de PDF, metadados e saída em JSON | Implementada | Número de páginas estimado em DOCX e ODT |
| Chunking de contratos, atas, aditivos e declarações | Implementada | Sem teste automatizado |
| Classificação documental | Parcialmente implementada | Baseada em regras; pode confundir editais com leis |
| Chunking de editais e leis | Parcialmente implementada | Depende da classificação e do layout |
| Testes automatizados | Parcialmente implementada | Cobrem a extração |
| Embeddings, ChromaDB e busca por similaridade | Parcialmente implementada | Somente na `develop`, sem validação integral |
| Integração com LLMs | Planejada | Sem implementação |

## Limitações conhecidas

- Editais que citam "Lei nº" podem ser classificados como lei e receber segmentação genérica.
- Páginas em colunas, como as do Diário Oficial, podem ter o texto intercalado.
- Os padrões de limpeza foram ajustados aos documentos usados no desenvolvimento e podem remover linhas úteis.
- O tamanho dos chunks é um alvo: blocos sem subdivisões e tabelas podem ultrapassá-lo.

## Melhorias futuras

Possibilidades de evolução, sem compromisso de entrega:

- **Dados:** coleta automatizada em fontes públicas, prevenção de duplicidades, validação de completude, monitoramento da extração e processamento assíncrono.
- **IA:** validação dos embeddings, da indexação vetorial e da busca semântica; integração com LLMs e avaliação das respostas RAG.
