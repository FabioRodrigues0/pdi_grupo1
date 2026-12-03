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