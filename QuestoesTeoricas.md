QUESTÕES PARTE TEÓRICA 

1 - Dados são elementos bruos, isolados e sem contexto. Informação é o resultado do processamento e interpretação de dados, atribuindo-lhes um significado útil para a tomada de decisões. Conhecimento tem que ver com a deliberação sobre que procedimentos seguir face àS informações que nos são fornecidas. Por exemplo, um medico tomar a decisão de seguir com um procedimento difícil sobre um jovem mas escolher não o fazer com uma pessa idosa, ambos sofrendo da mesma doença.


2 - Regras: a linguagem natural não possui regras muito rígidas, podendo assumer várias formas dentro da mesma linguagem. Uma linguagem estruturada já possui regras muito bem definidas e rigorosas.

    Ambiguidade: a linguagem natural possui ambiguidade tanto a nível lexical, como sintático, semântico e pragmático, depende fortemente do contexto e do conhecimento do mundo. A linguagem estruturada não permite ambiguidade. 

    Expressividade: A linguagem natural é bastante expressiva pois é falada por humanos. A linguagem natural não possui expressividade.

    Interpretabilidade: A linguagem natural é de díficil interpretação por máquinas sem processamento adequado. A linguagem estruturada já é concebida a pensar na comunicação entre máquinas.

    Validação: A linguagem natural não precisa de qualquer validação previa. A linguagem estruturada já necessita de validação, como por exemplo em json ou xml.

	Neste trabalho, e de modo abrangente também, a linguagem natural deve ser usada quando for necessária a comunicação para um humano. A linguagem estruturada sempre que for para comunicar entre máquinas, estabelecer regras para tanto html, xml, json.


3 - Existe ambiguidade lexical, sintática, semântica e pragmática. A lexical tem que ver com a mesma palavra poder possuir mais que um significado e não ser possível, à partida, identificar qual deles. Por exemplo, cor (de cores) e cor (de decorar algo).
A sintática indica que uma frase pode ser interpretada de mais que uma forma. Por exemplo: "a mãe da Joana disse à Joana que o carro dela avariou", tanto pode ser a Joana como da mãe.
A semântica puxa mais para o sentido global da frase. "um livro foi lido por todos os alunos", não se sabe se foi um livro igual ou livros diferentes.
A pragmática tem que ver com o pragmatismo da frase, como o nome indica. Uma frase ou uma pergunta pode ter um significado que se apenas analisando o que está escrito não é explícito. "Vais correr hoje?", um pergunta sim ou não, mas que pode ser subentendida como um convite para ir correr com a pessoa.
No léxico anotado de Princeton, chamado de WordeNet, estima-se que cada palavra possua em media 7,8 significados. Obviamente que isto leva a bastante ambiguidad e a uma necessidade de arranjar formas de contrariar isso, a Word Sense Disambiguation (WSD). A tradução automática é a aplicação mais õbvia para o WSD.
O WordNet Funciona com 3 bases de dados separadas, uma para nomes, outra para verbos e outra para adjetivos e advérbios. Cada base de dados contém um conjunto de lemas, cada um anotado com um conjunto de sentidos. É com base nestas atribuições que depois são efetuados cálculos para tentar determiner um sentido correto.



4 - Em informática, ontologia é uma forma estrutural que define conceitos e relações num domínio específico do conhecimento, de modo a que agentes de software partilhem um vocabulário inequívico. 
Os mapas concetuais formalizam relações entre conceitor com ligações explícitas e verbos de ligação; já os mapas mentais sáo livres, criativos e radiantes a partir de um centro.
O RDF é um modelo de triplos sujeito-predicado-objeto para descrever recursos na Web. 
OWL é uma linguagem para ontologies ricas sobre RDF, com diferentes perfis de expressividade e decidibilidade.
Dublin core é um conjunto de metadados descritivos amplamente adoptado, útil em repositórios e bibliotecas digitais.
Schema.org é um vocabulário colaborativo para marcar páginas web com significado.


8 - Compressão sem perdas quer dizer que nenhum dado é perdido ao fazer uma passage de dados, seja que de tipo for. Compressão com perdas já aceita uma perda de dados. No Código de Huffman, a entropia está relacionada com a quantidade de vezes que um dado caracter aparece na frase a ser investigada. Após calcular a entropia de cada caracter, atribui-se códigos binários mais curtos a instances mais comuns, isto causa com que o compriemnto médio seja menos, graças ao estudo da entropia. O RLE aumenta o tamanho dos dados quando for necessário guardar as suas informações.


9 - Os compuatdores organizam o armazenamento numa hierarquia: os registos do processador, depois as caches, depois o RAM, a segue o SSD/NVMe e HHD e na base, os arquivos terciários. Esta hierarquia existe por compromisso de custo/capacidade. Os registos do processador custam mais, têm maior velocidade e possuem menos memórioa, enquanto que os arquivos terciários vão ser o contrário, sejam eles quais forem. 
O RAID é uma combinação de discos com o objetivo de redundância e desempenho, não proteje contra falha de disco ou apagamento accidental.
Uma base de dados do modelo relacional possui tabelas, linhas, colunas, chaves primárias/estrangeiras e SQL.
Uma base de dados do modelo documental possui documentos JSON/BSON em coleções. Tem felxibilidade de esquemas e é adequado a conteúdos variãveis e APIs.
O modelo chave-valor funciona como pares de chave. Tem um acesso ultrarãpido.
Já o modelo em grafo funciona com nós e arestas com propiedades.


10 - O modelo booleano funciona com consltas em AND, OR e NOT, é simples e exato mas nao tem ordenação por relevância e é sensível a reformulações. O modelo vetorial apresenta os documentos e consultas num espaço de termos em que a similaridade do cosseno ordena os resultados; permite correspondência parcial e ranking. O modelo probabilístico estima um valor P com bases teóricas.
Sem um índice, cada pesquisa percorreria todos os documentos. O índice invertido mapeia cada termo em que ocorre, é a estrutura central dos motores de busca de texto, o que permite pesquisas rápidas em grandes textos.
O RAG tem que ver com a recuperação de informação. Recupera passagens relevantes e fornece-as como context ao LLM. 
Isto tudo não vem sem os seus riscos, neste caso de privacidade. Os logs de consultas revelam intenções possivelmente sensíveis e os sistemas devem fazer os possíveis para minimizer retenção destes, encripta-los e controlar acessos. 


11 - Tanto a classificação supervisionada e não supervisionada referem a tipos de Machine Learning. Para um mesmo conjunto de dados, com a classificação supervisionada nós iremos já ter dados pré-definidos que servem como exemplo de aprendizagem para classificar estes novos dados consoante critérios que nós já sabemos. Na classificação não supervisionada, não temos nenhum tipo de informação previa, analisando apenas a informação dos dados presentes. Assim, os agloramentos que irão originar poderão ser diferentes aos que surgem com classificação supervisionada, o que pode ser bom pois permite, possivelmente, ver semelhanças que doutra forma iria ser mais difícil de identificar.
Estes agloramentos podem-se definir como taxonomies, que são estruturas hierãrquicas fixas.
Folksonomias são categorias criadas pelos utilizadores, não por nenhum tipo de algoritmo, o utilizador define onde se enquadra a partir de "hashtags".
Os vocabulários controlados são termos definidos para evitar sinónimos redundantes. 