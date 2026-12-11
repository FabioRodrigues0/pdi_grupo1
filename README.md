# Grupo 9 — BiblioPI

## Identificação do grupo e do subtema

- **Grupo:** 9
- **Projeto:** BiblioPI
- **Subtema:** Desporto

| Elemento        | Número     |
| --------------- | ---------- |
| Fábio Rodrigues | 2025111557 |
| Tiago Martino   | 2025111053 |
| Vasco Almeida   | 2025104897 |

## Mapa da estrutura de pastas

- **Ferramenta:** tree
- **Passos:**
  1. `tree` no terminal na pasta

```text
PdI_GrupoX/
├── analise_inquerito.xlsx
├── declaracao_honra_assinada.md
├── declaracao_honra.md
├── evidencias
│   ├── t07_w3c_catalog.png
│   ├── t07_w3c_doc-artigo.png
│   ├── t07_w3c_doc-livro.png
│   ├── t07_w3c_doc-tese.png
│   ├── t07_w3c_index.png
│   ├── t07_w3c_pesquisa.png
│   └── t07_w3c_requisicao.png
├── README.md
├── registo_horas.csv
├── t01_registo
│   ├── analise_inquerito.xlsx
│   ├── inquerito_codebook.md
│   └── inquerito_dados.csv
├── t02_linguagem
│   ├── ambiguidade.md
│   ├── regras.json
│   └── regras.xml
├── t03_conceitos
│   ├── mapa_conceptual.jpg
│   └── mapa_mental.jpg
├── t04_compressao
│   ├── arvore_comum.xml
│   ├── arvore_grupo.json
│   └── compressao.md
├── t05_xml
│   ├── 01_validacao_catalogo_valido.png
│   ├── 02_erros_nao_bem_formado.png
│   ├── 03_erros_catalogo_invalido.png
│   ├── adm.xsd
│   ├── catalogo.xml
│   ├── catalogo.xsd
│   ├── dc_subset.xsd
│   ├── testes
│   │   ├── catalogo_invalido.xml
│   │   └── nao_bem_formado.xml
│   └── validacao.md
├── t06_json
│   ├── catalogo.json
│   ├── catalogo.schema.json
│   ├── equivalencia_xml_json.md
│   └── testes
│       ├── catalogo_invalido.json
│       └── sintaxe_invalida.json
├── t07_portal
│   ├── catalogo.html
│   ├── documentos
│   │   ├── doc-artigo.html
│   │   ├── doc-livro.html
│   │   └── doc-tese.html
│   ├── index.html
│   ├── pesquisa.html
│   └── requisicao.html
├── t08_armazenamento
│   ├── armazenamento.md
│   └── plano_backup.json
└── teoria
    └── respostas.md
```

## Validação dos artefactos

### T01 — Registo do inquérito

- **Artefactos:** `t01_registo/inquerito_dados.csv`, `t01_registo/inquerito_codebook.md`, `t01_registo/analise_inquerito.xlsx`
- **Ferramentas:** `Google Forms`(inquerito_dados.csv), `Google Sheets`(analise_inquerito.xlsx)
- **Passos:**
  1. Elaboraçao do inquerito atravez do `Google Forms`
  2. Convertido o inquerito para o `Google Sheets`
  3. Analise dos resultados, `Microsoft Excell`

### T02 — Linguagem

- **Artefactos:** `t02_linguagem/regras.xml`, `t02_linguagem/regras.json`, `t02_linguagem/ambiguidade.md`
- **Ferramenta:** `jsonschemavalidator.net`, `W3Schools`, `XMLValidations.com`
- **Passos:**
  1. identificar as ambiguidade, com consulta do suporte teorico
  2. Definição de regras da `BiblioPI` com resuloção das ambiguidades do enuciado
  3. Realização das regras em xml e do json

### T03 — Conceitos

- **Artefactos:** `t03_conceitos/mapa_mental.jpg`, `t03_conceitos/mapa_conceptual.jpg`
- **Ferramenta:** `Mirio`
- **Passos:**
  1. Identificar os varios tipo de recursos que estão presentes na biblioteca
  2. Alteraçao apos ter as regras concluidas

### T04 — Compressão

- **Artefactos:** `t04_compressao/compressao.md`, `t04_compressao/arvore_comum.xml`, `t04_compressao/arvore_grupo.json`
- **Ferramenta:**
- **Passos:**
  1. Fazer a arvore
  2. Entropia
  3. caracteres codificados
  4. calculos juntando tudo

### T05 — XML / XSD

- **Artefactos:** `t05_xml/catalogo.xml`, `t05_xml/catalogo.xsd`, `t05_xml/dc_subset.xsd`, `t05_xml/adm.xsd`, `t05_xml/testes/`
- **Ferramenta:** `FreeFromatter`
- **Passos:**
  1. Na pasta `t05_xml/`, validar o catálogo: `xmllint --noout --schema catalogo.xsd catalogo.xml`
  2. Confirmar que o XML partido não é bem formado: `xmllint --noout testes/nao_bem_formado.xml`
  3. Confirmar que o XML bem formado falha no esquema: `xmllint --noout --schema catalogo.xsd testes/catalogo_invalido.xml`

### T06 — JSON

- **Artefactos:** `t06_json/catalogo.json`, `t06_json/catalogo.schema.json`, `t06_json/equivalencia_xml_json.md`, `t06_json/testes/`
- **Ferramenta:** `jsonschemavalidator.net`
- **Passos:**
  1. Copiar para o site o json e o schema e correr

### T07 — Portal

- **Artefactos:** `t07_portal/index.html`, `catalogo.html`, `pesquisa.html`, `requisicao.html`, `documentos/doc-livro.html`, `doc-artigo.html`, `doc-tese.html`
- **Ferramenta:** `W3C`, `Schema.org`
- **Passos:**
  1. Elaboração das varias paginas
  2. Nos `documentos/doc-*****.html` pesquisar o correspondente no `Schema.org` e colar na pagina
  3. Importar ficheiro no site `W3C` e correr, se houver erros corrigir e voltar a fazer ate nao ter erros
  4. Não tendo erros tirar print ao site

### T08 — Armazenamento

- **Artefactos:** `t08_armazenamento/armazenamento.md`, `t08_armazenamento/plano_backup.json`
- **Ferramenta:** por completar
- **Passos:**
  1. por completar

### Teoria

- **Artefactos:** `teoria/respostas.md`
- **Ferramenta:**
- **Passos:**
  1. Realização das respostas com consulta do suporte teorico de aula

## Distribuição de trabalho

| Elemento        | Número     | Tarefas               |
| --------------- | ---------- | --------------------- |
| Fábio Rodrigues | 2025111557 | T03, T07, T09         |
| Tiago Martino   | 2025111053 | T02, T06, T08, Teoria |
| Vasco Almeida   | 2025104897 | T01, T04, T05, Teoria |

O detalhe das horas está em `registo_horas.csv`.

## Limitações conhecidas

- Demasiado ambiguidades no pdf de apresentação do projeto que leva a varias duvidas
- Falta de pratica sobre as linguagens `xml` e `json` previamente a realização do trabalho
