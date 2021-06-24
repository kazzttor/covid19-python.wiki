## Modo de uso

Ao acionar a opção de ajuda em `./covid.py -h` temos:
```
Versão do sqlite:  2.6.0
usage: covid.py [-h] [-i] [-n] [-v idlocal] [-r idlocal] [-b idlocal]
                [-x idlocal] [-d data] [--uti [taxadeuti]]
                [--isolamento [taxadeisolamento]]
                [--ocupacao [taxadeocupacao]]
                [--vacinacao Vacinados1dose Vacinados2dose]

Sistema de acompanhamento da Covid-19.

optional arguments:
  -h, --help            show this help message and exit
  -i, --inicializa      inicializa banco de dados sqlite (elimina dados
                        existentes).
  -n, --novolocal       cadastra um novo local.
  -v idlocal, --novodistrito idlocal
                        cadastra uma nova região para um local existente.
  -r idlocal, --registra idlocal
                        cadastra os dados do balanço para uma cidade
                        existente.
  -b idlocal, --balanco idlocal
                        exibe os dados do balanço para uma cidade existente.
  -x idlocal, --exclui idlocal
                        exclui os dados do balanço para uma cidade existente.
  -d data, --data data  (opera com as opções -b e -r) define a data de
                        referência. Omitido -b assume a data atual, -r será
                        solicitado.
  --uti [taxadeuti]     registra somente a taxa de uti para o local (requer -r
                        e a data deve estar registrada).
  --isolamento [taxadeisolamento]
                        registra somente a taxa de uti para o local (requer -r
                        e a data deve estar registrada).
  --ocupacao [taxadeocupacao]
                        registra somente a taxa de ocupação de leitos para o
                        local (requer -r e a data deve estar registrada).
  --vacinacao Vacinados1dose Vacinados2dose
                        registra somente a quantidade de pessoas vacinadas
                        para o local (requer -r e -d definidos e é exigido
                        dois valores: vacinados da 1ª dose e da 2ª dose).

Observe as mensagens após a execução em caso de erros.
```
### Função inicializa (-i)

Esta instala a base de dados vazia. Esta base de dados é um arquivo de banco de dados SQLite de nome `covid.db3`.

A base de dados possui três tabelas inter-relacionadas:

- A tabela **locais** é onde estão registrados os locais de medição.
- A tabela **distritos** onde estão registrados os distritos. Todo local possui ao menos um distrito vinculado, que é o distrito-pai. Neste distrito agregador, é que são registrados todas as estatísticas.
- A tabela **balanços** são onde são registradas as informações de casos, mortes e algumas estatísticas. As estatísticas podem também ser obtidas por meio de cálculos, mas para tornar o processamento mais rápido, alguns dados estatísticos, como a taxa de crescimento, taxa de letalidade e taxa de incidência são calculados no momento da inclusão dos dados e registrados na base de dados.

### Função novolocal (-n)

Para a operação do sistema, a primeira informação a ser fornecida é a do local objeto de estudo. Todas as informações são solicitadas pela função, que tem aspecto de assistente.

As informações solicitadas são:

1. **Nome do Local**: o nome do local a ser observado;
2. **População**: a população (número inteiro), informação necessária para calcular a taxa de incidência.
3. **Tipo de local**: É uma categorização do local, por área de abrangência (cidade, estado, país, continente, mundo e outro). Deve-se digitar apenas uma letra correspondente ao tipo de local, conforme informado pelo sistema (não é caso sensitivo, ou seja, não diferencia letra maiúscula ou minúscula):
	- C: Cidade
	- E: Estado
	- P: País
	- N: contiNente
	- M: Mundo
	- O: Outro
4. **Data de início dos registros**: Refere-se ao dia do início das observações. O valor padrão é o dia atual, no formato `AAAA-MM-DD`, sendo AAAA o ano com 4 dígitos, MM o mês com 2 dígitos (incluído zero a esquerda) e DD o dia com 2 dígitos (incluído zero a esquerda). 

Em seguida, serão exibidas as informações do local a ser cadastrado. Confirme a inclusão do local com `s` para sim, ou cancele com `n` para não.

Ao confirmar serão feitos dois registros, um para o local e outro para a tabela distritos, criando um _distrito-pai_ vinculado ao local cadastrado. Ao cancelar o algoritmo se encerra sem gravar nenhuma informação.

**Distrito-pai** é um distrito especial vinculado ao local, onde serão totalizados todos os dados dos distritos, além de permitir a inclusão de informações adicionais, como o número de recuperados, a taxa de ocupação de leitos e UTI e taxa de isolamento.

### Função novodistrito (-v <id do distrito-pai>)

Nesta função é cadastrado um novo distrito que é a subdivisão do distrito. Para operação do sistema é necessária a criação de pelo menos um distrito, para inserção dos dados. Portanto, cada local terá pelo menos dois registros de distritos, um distrito de registro e um distrito-pai. A finalidade do programa é realimente uma análise setorizada de um determinado local.

Ao cadastrar irá apresentar essa mensagem:

```
== Cadastro de novo distrito ==

Vamos cadastrar um novo distrito, que é uma subdivisão de um local já cadastrado.
Pode cadastrar quantos quiser e será usado para um balanço específico.
Para cadastrar é preciso responder a algumas perguntas, como o nome do distrito, população, tipo de local, e a data do início das observações.
Cadastrando novo distrito para o seguinte local:  Diadema
Digite o nome do novo distrito:

```
Digite o número do distrito e tecle <enter>.

Ao cadastrar o distrito, também será solicitado o tipo, como no cadastro de local.

```
Escolha o tipo de distrito:
        B - para bairro
        C - para cidade
        E - para estado
        P - para país
        N - para continente
        C - para mundo
        O - para outro
Digite a letra correspondente ao tipo do novo distrito:

```
Também será solicitado a data do início das medições, que tem como valor padrão, a data de início das medições do local.
```
Digite da data de início das medições (formato 2020-05-02 - padrão data inicio do local):
```
Informe, se desejar o macrodistrito, que é um agrupamento de distritos.
```
Macrodistrito - é um nome de um agrupamento de distritos, geralmente em regiões vizinhas (opcional):
```
São exibidos os dados para confirmação do cadastro, digite s para sim ou n para não. Caso não confirmado, os dados não serão salvos.
```
Verifique os dados:
Nome do distrito: spc
Tipo: B - Bairro
Data de início das medições : 2020-05-02
Sem macrodistrito atribuído.
Está tudo certo? Confirma? (s/n)
```

Qual os dados cadastrados, podemos dar início aos registros e também a consulta.

### Função registra (-r <id do distrito>)

A função registra possui um modo interativo: vai percorrendo os distritos, onde o usuário vai informar para cada distrito a quantidade atualizada de casos e óbitos. O sistema compara com o total dos dias anteriores, informando a quantidade nova de casos que será registrada na base de dados. Quando todos todos os distritos tiverem com os dados registrados, será feita a consolidação dos dados para o local, onde serão confirmadas as quantidades de casos e mortes, e é registrada a quantidade de pessoas recuperadas, vacinadas, percentual de taxa de ocupação de leitos e UTI e taxa de isolamento.

