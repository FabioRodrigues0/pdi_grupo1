<!-- equivalencia_xml_json.md: tabela de mapeamento XML→JSON (elementos, atributos, 
namespaces, elementos repetidos, conteúdo misto, tipos de dados), com as perdas ou 
adaptações de cada um; 

comparação dos tamanhos em bytes de catalogo.xml e 
catalogo.json (diferença percentual); 

análise comparativa em pelo menos 8 critérios e 

recomendação fundamentada para o BiblioPI (armazenamento, intercâmbio, API).-->
# Erros validador Json

## ficheiro: catalogo_invalido.json
[*Site Utilizado para validar*] (https://www.jsonschemavalidator.net/)

Message:
String 'D-7' does not match regex pattern '^D-[0-9]{2}$'.
Schema path:
http://ispgaya.pt/pi/bibliopi/catalogo.schema.json#/$defs/IdType/Pattern
Message:
Array item count 0 is less than minimum count of 1.
Schema path:
http://ispgaya.pt/pi/bibliopi/catalogo.schema.json#/$defs/MetadadosType/properties/autores/MinimumItems
Message:
Value "caderneta" is not defined in enum.
Schema path:
http://ispgaya.pt/pi/bibliopi/catalogo.schema.json#/$defs/DocumentoType/properties/tipo/Enum
Message:
String '2023-17-45' does not validate against format 'date'.
Schema path:
http://ispgaya.pt/pi/bibliopi/catalogo.schema.json#/$defs/MetadadosType/properties/data/Format
Message:
String '97-98-72-2-89' does not match regex pattern '^97[89]-[0-9]{3}-[0-9]{3}-[0-9]{3}-[0-9]$'.
Schema path:
http://ispgaya.pt/pi/bibliopi/catalogo.schema.json#/$defs/DocumentoType/properties/livro/properties/isbn/Pattern
Message:
Integer 25 exceeds maximum value of 20.
Schema path:
http://ispgaya.pt/pi/bibliopi/catalogo.schema.json#/$defs/DocumentoType/properties/tese/properties/nota/Maximum

## ficheiro: sintaxe_invalido.json
 Error parsing JSON
Message:
Unexpected character encountered while parsing value: ;.

Apenas aparece um erro, no entanto tem 6 erros. Apenas este validaror deteta um erro, inical, e para de ler.

# Tarefas Comparativas


## 1. Tabela de perdas/adaptacao

|Aspeto| XML | JSON | Perdas ou Adaptacoes|
| ---  | --- | --- | --- |
|Elementos| Tag abertura e fecho. |'<nome>Tiago</nome>'| usa pares chave valor. "nome" :"Tiago"| Convertido em pares chave valor
|Atributos| Dentro da tag <livro id="L001">|nao tem atributos como xml| passam a pares chave valor
|Tipos de dados| texto | String, numero, boleano, lista e null | Necessario converter ex. "10" em texto para 10 numerico
|Listas | Nao existe lista propriamente, embora de para fazer genero arvore com elementos repetidos| arrays: listas ordenadas de valores com []| Os elementos repetidos passam a array
|Elemento Raiz|Obrigatorio|O elemento raiz pode ser de qualquer tipo de dados do JSON|
|Comentarios| Permite| Não permite|Sao perdidos
|Namespaces|Permite|Nao permite|perdem-se

## 2. Tamanho
|Tipo| Bytes | Diferença %|
| ---  | --- | --- |
| Catalg. XML | 15360 | Comparados com JSON sao mais 6.67%
| Catalg. JSON| 16384| Comparado com xml sao menos 6.25%

O Json normalmente ocupa menos espaço, o xml mais devido a necessiade de abrir e fechar tags, no nosso não é assim porque o json tem mais espaçamento/quebras de linhas para ficar mais organizado e facil de ler
 
 ## 3. Comparacao

 |Criterio| XML | Json|
| ---  | --- | --- |
|Legibilidade| Facil de ler (humanos e maq.) mas com muitas tags (abrir e fechar)| Menos complexo, mais simples
|Tamanho (mesmo conteudo)|normalmente ocupa mais espaço|geralmente é mais pequeno (no nosso catalogo ocupa mais essencialmente devido aos espaços, quebras de linha para ser mais facil ler )
|Comentarios| Permite|Não permite
|Bibliotecas|Muito Usado|Menos usado
|Tipos de dados| Tudo texto| String, numero, boleano, lista e null
|validacao|XSD|Schema Json
|Uso API e WEB|Menos usado|Muito Usado
|Estrutura|Em arvore| obejtos pares chave-valor

## 4. Recomendação BiblioPI

- **Guardar os dados:** numa base de dados (T8), com uma cópia em XML de segurança.
- **Trocar dados com outras bibliotecas:** em XML, porque é o formato mais utilizado para estes fins.
- **Mostrar os dados no site (API):** em JSON, porque é mais leve e mais fácil de usar na web.

