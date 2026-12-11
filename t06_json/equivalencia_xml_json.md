<!-- equivalencia_xml_json.md: tabela de mapeamento XML→JSON (elementos, atributos, 
namespaces, elementos repetidos, conteúdo misto, tipos de dados), com as perdas ou 
adaptações de cada um; 

comparação dos tamanhos em bytes de catalogo.xml e 
catalogo.json (diferença percentual); 

análise comparativa em pelo menos 8 critérios e 

recomendação fundamentada para o BiblioPI (armazenamento, intercâmbio, API).-->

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

