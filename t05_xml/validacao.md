# Relatório de Validação XML / XSD — BiblioPI (Desporto)

## 1. Ferramenta usada
* **Ferramenta:** `xmllint` (`libxml2` versão 20914)
* **Esquema principal:** `catalogo.xsd` (importa `dc_subset.xsd` e `adm.xsd`)

---

## 2. Validação do ficheiro válido (`catalogo.xml`)

Comando:
```bash
xmllint --noout --schema catalogo.xsd catalogo.xml
```

Resultado:
```text
catalogo.xml validates
```

O ficheiro tem **20 documentos** de **Desporto** (5 livros, 5 artigos, 5 teses e 5 relatórios), todos válidos.  
Captura em: `evidencias/01_validacao_catalogo_valido.png`

---

## 3. Ficheiro não bem formado (`testes/nao_bem_formado.xml`)

Comando:
```bash
xmllint --noout testes/nao_bem_formado.xml
```

Erros obtidos:
```text
testes/nao_bem_formado.xml:9: parser error : AttValue: " or ' expected
  <documento id=D-01 tipo="livro">
                ^
testes/nao_bem_formado.xml:12: parser error : Opening and ending tag mismatch: title line 12 and titulo
      <dc:title>Treino no Futebol</dc:titulo>
                                             ^
testes/nao_bem_formado.xml:14: parser error : xmlParseEntityRef: no name
      <dc:creator>Jorge & Beatriz</dc:creator>
                         ^
```

Explicação:
1. **Linha 9:** `id=D-01` está sem aspas (devia ser `id="D-01"`).
2. **Linha 12:** abre com `<dc:title>` e fecha com `</dc:titulo>`.
3. **Linha 14:** o carácter `&` tem de ser escrito como `&amp;`.

Captura em: `evidencias/02_erros_nao_bem_formado.png`

---

## 4. Ficheiro bem formado mas inválido (`testes/catalogo_invalido.xml`)

O comando `xmllint --noout testes/catalogo_invalido.xml` passou sem erros (XML bem formado).  
Ao validar contra o XSD:

```bash
xmllint --noout --schema catalogo.xsd testes/catalogo_invalido.xml
```

Erros obtidos:
```text
testes/catalogo_invalido.xml:21: element isbn: Schemas validity error : Element '{http://ispgaya.pt/pi/bibliopi}isbn': [facet 'pattern'] The value '123-ERRADO' is not accepted by the pattern '97[89]-[0-9]{3}-[0-9]{3}-[0-9]{3}-[0-9]'.
testes/catalogo_invalido.xml:39: element language: Schemas validity error : Element '{http://purl.org/dc/elements/1.1/}language': [facet 'enumeration'] The value 'zz' is not an element of the set {'pt', 'en', 'es'}.
testes/catalogo_invalido.xml:63: element ano: Schemas validity error : Element '{http://ispgaya.pt/pi/bibliopi}ano': [facet 'minInclusive'] The value '1890' is less than the minimum value allowed ('1950').
testes/catalogo_invalido.xml:85: element nota: Schemas validity error : Element '{http://ispgaya.pt/pi/bibliopi}nota': [facet 'totalDigits'] The value '18.555' has more digits than are allowed ('4').
testes/catalogo_invalido.xml:85: element nota: Schemas validity error : Element '{http://ispgaya.pt/pi/bibliopi}nota': [facet 'fractionDigits'] The value '18.555' has more fractional digits than are allowed ('2').
testes/catalogo_invalido.xml:97: element creator: Schemas validity error : Element '{http://purl.org/dc/elements/1.1/}creator': [facet 'minLength'] The value has a length of '1'; this underruns the allowed minimum length of '2'.
testes/catalogo_invalido.xml:127: Schemas validity error : Element '{http://ispgaya.pt/pi/bibliopi}relacao': No match found for key-sequence ['D-99'] of keyref '{http://ispgaya.pt/pi/bibliopi}fkRelacao'.
testes/catalogo_invalido.xml fails to validate
```

Explicação dos 6 erros:
1. **Linha 21 (`pattern`):** `123-ERRADO` não segue o formato ISBN-13.
2. **Linha 39 (`enumeration`):** `zz` não está na lista permitida (`pt`, `en`, `es`).
3. **Linha 63 (`minInclusive`):** `1890` é menor do que o mínimo `1950`.
4. **Linha 85 (`totalDigits` / `fractionDigits`):** `18.555` ultrapassa 4 dígitos totais e 2 casas decimais.
5. **Linha 97 (`minLength`):** `A` tem menos de 2 caracteres.
6. **Linha 127 (`keyref`):** `destino="D-99"` aponta para um documento que não existe.

Captura em: `evidencias/03_erros_catalogo_invalido.png`
