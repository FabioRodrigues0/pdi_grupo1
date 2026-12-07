# Armazenamento e backup - BiblioPI
## 1. Proposta de armazenamento

> O arquivo fisico fica nas instalacões da biblioteca, o BiblioPI guarda registos (catalogos, emprestimos) e as versoes digitais (REVER COM O RESTANTE DO TRABALHO para bater certo)

| Tipo de dados | Tecnologia | Nível da hierarquia | Porquê este nível |
|---|---|---|---|
| Metadados | SSD (+ cache em RAM) | Secundário (+ primário) | Muito consultados: precisam do nível mais rápido que guarda dados de forma permanente; a RAM acelera as pesquisas mais frequentes |
| Ficheiros ativos | HDD (em RAID) | Secundário | Consultados com alguma frequência, mas pesados; o HDD é mais lento, mas comporta um excelente custo/beneficio face ao volume que permite|
| Arquivo de longo prazo | Fita LTO | Terciário | Raramente consultado: o mais barato e duradouro, mesmo sendo lento |

### Metadados - SSD (secundario (SSD), com cache em RAM (primario))

- **Segurança:** Media, o disco está ligado ao servidor e assim acessivel atraves da rede, por isso pode ser alvo de ransomware. Utilizar controlo de acessos por perfil e copias em backup;
- **Custo:** Médio, pemite uma performance equilibrada entre a velocidade (alta) e a capacidade (media/alta), resultando num equilibrio custo/beneficio.
- **Acessibilidade:** Muito Alta, os metadados são consultados de forma muito frequente (ex. pesquisa no catalogo) e por isso a velocidade dos SSD é preponderante.
- **Durabilidade:** Alta; não tem peças móveis e as escritas dos metadados são poucas, por isso o desgaste é lento. Os discos ficam em RAID.
- **Conformidade:** Garantida, contém dados pessoais dos utilizadores como (dados,emprestimos ou multas), por isso tem acesso restrito e encriptação. (Sujeita ao RGPD)
- **Soberania:** Ficam guardadas num servidor da instituicao em portugal, sob a lei portuguesa e o RGPD, sem depender de empresas estrangeiras.;

### Ficheiros ativos - HDD (secundario)

- **Segurança:** Media, o disco está ligado ao servidor e assim acessivel atraves da rede, por isso pode ser alvo de ransomware. Utilizar controlo de acessos por perfil e copias em backup;
- **Custo:** Baixo, o custo por GB é baixo e a capacidade alta, por isso é adequado a ficheiros mais pesados como videos e digitalizacoes.
- **Acessibilidade:** Media/baixa, mas ideal para este tipo de ficheiros como videos e digitalizacoes pois permite leitura sequencial;
- **Durabilidade:** Media, as peças mecânicas desgastam-se e um disco pode falhar, mas os discos ficam em RAID, por isso a falha de um não provoca perda de dados.
- **Conformidade:** Garantida pelo controlo de acessos; os PDFs e vídeos estão protegidos por direitos de autor, por isso só os utilizadores registados no BiblioPI os podem consultar.
- **Soberania:** HDD ficam guardadas num servidor da instituicao em portugal, sob a lei portuguesa e sujeita ao RGPD, sem depender de empresas estrangeiras.;


### Arquivo de longo prazo - fita LTO (terciário)
- **Segurança:** Muito Elevada, fica offline, desligada da rede; o ransomware não a consegue atingir.
- **Custo:** Baixo, a mais economica de todas as tecnologias, tendo em conta a capacidade.
- **Acessibilidade:** Baixa, acesso lento, mas aceitável para documentos raramente consultados.
- **Durabilidade:** Muito Elevada,conserva os dados durante décadas.
- **Conformidade:** permite cumprir os prazos de conservação definidos pelo RGPD.
- **Soberania:** as fitas ficam guardadas num cofre de outro polo da instituição, em Portugal.

### Complemento - Cloud (cópia de segurança)
- **Tipo usado:** cloud de objeto, numa região da UE (utiliza RGPG), para guardar uma cópia dos backups dos ficheiros ativos e dos metadados.
- **Porque objeto:** guarda ficheiros inteiros (PDFs, vídeos, backups) a baixo custo e permite cópias imutáveis, que não podem ser alteradas nem apagadas por administradores, funcionarios sendo até protegidas contra o ransomware (durante 30 dias, periodo de retenção de backups na cloud, em que não é possivel editar ou modificar ficheiro, apenas ler.)
- **Porque não bloco nem ficheiro:** o bloco serve para discos de máquinas virtuais e o ficheiro para pastas partilhadas; o BiblioPI já tem esses serviços nos servidores da instituição.
 **Porque não é o armazenamento principal:** os custos variam com o uso e os dados ficariam numa empresa externa (risco para a soberania). Por isso, só uma cópia dos backups fica na cloud, e numa região da UE.

 ## 2. Raid

### Metadados - Raid 10
- **Porquê:** Permite máxima velocidade de leitura/escrita sem perda de desempenho por paridade, garantido segurança e recuperacão rápida se um disco falhar.
- **Capacidade útil** É sempre 50% da capacidade total dos discos SSD instalados(sendo que caso os discos sejam diferentes é usado como referencia o menor). Ex. 4 SSD de 2 TB , total 8 TB, o que dá 4TB.
- **Tolerância a falhas:** Permite que 1 disco falhe sem perda de dados ou comprometimento de sistemas, isto por par. (A quantidade de discos do raid 10 é no minimo 4, 2 pares)

### Ficheiros Ativos - Raid 6
- **Porquê:** Fundamentalmente porque aguenta a falha de 2 discos durante a reconstrução. É rápido na leitura o que assegura aos utilizadores um bom desempenho ao abrir pdfs ou livros.
- **Capacidade útil** Cada 1 dos 6 discos tem capacidade de 8TB, o que dá 48 TB, no entanto 2 discos são guardados para a paridade (informação que permite reconstruir os discos que algum falhar). Totalizando 32 TB.
- **Tolerância a falhas:**  até 2 discos podem avariar ao mesmo tempo sem perda de dados; o sistema continua a funcionar enquanto os discos avariados são substituídos e reconstruídos.

### Nota:
Quando a ocupação chega aos 85%, os ficheiros que deixaram de ser consultados passam para o arquivo em fita, ex. video que não é consultado à 2 anos. E, se for preciso, acrescentam-se discos ao servidor. A capacidade gere-se com a hierarquia

### Porque o RAID não substitui o backup
- O RAID protege no caso de um disco avariar ou ficar danificado mas não é uma opção valida para backup porque copia imediatamente para todos os discos qualquer alteração como apagar uma pasta ou um ficheiro.
- **Exemplo:** se um bibliotecário apagar um PDF por engano, ou se um ransomware encriptar os ficheiros, o RAID replica o erro em todos os discos e não permite voltar atrás.
- Só o backup na (fita e cloud) guarda versões anteriores, que permitem recuperar os dados.

## 3. Sistema de ficheiros

### ext4
- **Porquê:** os servidores do BiblioPI usam Linux, em que o ext4 é o sistema de ficheiros mais comum neste tipo de projetos; é gratuito, estável e suporta ficheiros e volumes grandes (vídeos e digitalizações).
- **Metadados:**
  - **Permissões:** quem pode ler, escrever ou executar cada ficheiro (dono, grupo, outros);
  - **Dono e grupo:** a que utilizador e grupo pertence o ficheiro;
  - **Datas:** criação, última modificação e último acesso;
  - **Tamanho** do ficheiro (bytes);
  - **Journal (diário):** regista as operações antes de as executar, para recuperar o sistema de ficheiros após um crash ou uma falha de energia, sem corrupção.
  - **Inode:** estrutura que guarda os metadados de cada ficheiro (dono, permissões, datas, tamanho, localização no disco).
  - **Atributos alargados:** metadados extra guardados no próprio ficheiro, como o identificador do documento (ex.: DOC-0007), que o liga ao seu registo no catálogo.
- **Limitação:** os metadados do ext4 descrevem o **ficheiro**, não o **documento** (título, autor, assunto). Esses ficam nos metadados do catálogo (XML/JSON), guardados no SSD.

## 4. Modelos de base de dados

| Modelo | Parte do BiblioPI | Porquê |
|---|---|---|
| Relacional | Utilizadores, empréstimos e multas | Dados estruturados, com relações fixas (um utilizador tem vários empréstimos) e integridade garantida por chaves |
| Documental | Catálogo de documentos | Cada tipo de documento (livro, tese, vídeo) tem campos diferentes; o modelo documental aceita estruturas variáveis|
| Chave-valor | Sessões dos utilizadores e cache de pesquisas | Acesso muito rápido através de uma chave (ex.: id da sessão permite aceder aos dados da sessão) |
| Grafo | Relacões entre estudantes, professores e documentos (autoria,citações, documentos relacionados, recomendacão de livros para bibliografia UC)| Excelente para representar entidades e relações complexas. Rápido a seguir relacões,mas lento para outro tipo de tarefas como listar ou somar, que fica para o relacional |

## 5. Esquema relacional

### Utilizador

| Coluna | Tipo | Chave/Restrição | Descrição |
|---|---|---|---|
| id_utilizador | inteiro | PK | Identificador do utilizador |
| nome | texto | NOT NULL | Nome completo, para identificar o utilizador |
| email | texto | NOT NULL, UNIQUE | Email institucional da faculdade |
| perfil | texto | NOT NULL, valores: estudante, docente | Perfil do utilizador |

### Documento

| Coluna | Tipo | Chave/Restrição | Descrição |
|---|---|---|---|
| id_documento | texto (DOC-XXXX) | PK | Identificador do documento |
| titulo | texto | NOT NULL | Título do documento |
| tipo_documento | texto | NOT NULL, valores: livro, artigo, tese, relatório, conjunto de dados, multimédia | Tipo de documento |
| categoria | texto | NOT NULL, valores: geral, reserva, rara | Categoria do documento (regras da T2) |

### Emprestimo

| Coluna | Tipo | Chave/Restrição | Descrição |
|---|---|---|---|
| id_emprestimo | inteiro | PK | Identificador do empréstimo |
| id_utilizador | inteiro | FK: Utilizador, NOT NULL | Quem requisitou |
| id_documento | texto (DOC-XXXX) | FK: Documento, NOT NULL | O que foi requisitado |
| data_inicio | data | NOT NULL | Dia da requisição |
| data_fim_prevista | data | NOT NULL | Data limite (15, 60 ou 3 dias) |
| data_devolucao | data | | Vazia enquanto não for devolvido |

### Multa

| Coluna | Tipo | Chave/Restrição | Descrição |
|---|---|---|---|
| id_multa | inteiro | PK | Identificador da multa |
| id_emprestimo | inteiro | FK: Emprestimo, NOT NULL | Empréstimo em atraso |
| dias_atraso | inteiro | NOT NULL | Dias de atraso na devolução |
| valor | decimal | NOT NULL | Valor a pagar: (dias_atraso − 2) × 0,50 € (regra R3, primeiros 2 dias não são cotabilizados com penalizacão) |
| paga | booleano | NOT NULL | Indica se a multa já foi paga |

### Consultas

**Consulta 1 - Empréstimos em atraso**
- **Objetivo:** saber que livros estão por devolver depois do prazo.
- **Tabelas:** Emprestimo, Utilizador, Documento.
- **Condição:** data_devolucao vazia E data_fim_prevista anterior a hoje.
- **Resultado:** nome do utilizador, título do documento e data_fim_prevista, ordenados pela data mais antiga.

**Consulta 2 - Multa**
- **Objetivo:** Apurar o valor da multa do utilizador
- **Tabelas:** Emprestimo, Utilizador, Multa
- **Condição:** paga = falso E id_utilizador igual ao do utilizador pesquisado.
- **Resultado:** título do documento, dias_atraso e valor de cada multa, e a soma total a pagar.

**C3 — Obras de reserva emprestadas neste momento**
- **Objetivo:** saber que obras da bibliografia das UC estão fora da biblioteca.
- **Tabelas:** Emprestimo, Documento, Utilizador.
- **Condição:** categoria = "reserva" E data_devolucao vazia.
- **Resultado:** título do documento, nome do utilizador e data_fim_prevista, ordenados pela data mais próxima.

## Referências

- Amazon Web Services. (s.d.). *O que é armazenamento de objetos?* https://aws.amazon.com/pt/what-is/object-storage/ (consultado em 07/12/2026) 
- Comité Europeu para a Proteção de Dados. (s.d.). *Princípios básicos*. https://www.edpb.europa.eu/topics/key-gdpr-concepts/basic-principles_pt (consultado em 07/12/2026)
- Dell Technologies. (s.d.). *PowerEdge: What are the different RAID levels and their specifications*. https://www.dell.com/support/kbdoc/en-us/000128635 (consultado em 07/12/2026)
- Google Cloud. (s.d.). *Armazenamento de objetos x armazenamento em blocos x armazenamento de arquivos*. https://cloud.google.com/discover/object-vs-block-vs-file-storage?hl=pt-BR (consultado em 07/12/2026) 
- Lei n.º 58/2019, de 8 de agosto. Assegura a execução, na ordem jurídica nacional, do Regulamento (UE) 2016/679. *Diário da República*. https://diariodarepublica.pt/dr/detalhe/lei/58-2019-123815982 
- Seagate. (s.d.). *Níveis de RAID*. https://www.seagate.com/pt/pt/manuals/software/raid-manager/raid-levels/ (consultado em 07/12/2026)
- TechTarget. (s.d.). *How the 3-2-1-1-0 backup rule reflects modern needs*. https://www.techtarget.com/searchDataBackup/tip/How-the-3-2-1-1-0-backup-rule-reflects-modern-needs (consultado em 07/12/2026)
- Teixeira, H. (2026). *Aula 3 – Armazenamento e Recuperação* [Diapositivos]. ISPGAYA.
- Teixeira, H. (2026). *Aula 3 – Exercício 1: Conceção de uma infraestrutura de armazenamento e gestão da informação* [Enunciado e resolução]. ISPGAYA.
- Veeam. (s.d.). *O que é a regra 3-2-1 de backup?* https://www.veeam.com/blog/pt/321-backup-rule.html (consultado em 07/12/2026)