## Modo de uso

Ao acionar a opção de ajuda em `./covid.py -h` temos:
```
Versão do sqlite:  2.6.0
usage: covid.py [-h] [-i] [-n] [-v NOVODISTRITO] [-r REGISTRA] [-b BALANCO]

Sistema de acompanhamento da Covid-19.

optional arguments:
  -h, --help            show this help message and exit
  -i, --inicializa      inicializa banco de dados sqlite (elimina dados
                        existentes).
  -n, --novolocal       cadastra um novo local.
  -v NOVODISTRITO, --novodistrito NOVODISTRITO
                        <id do local> cadastra uma nova região para um local
                        existente.
  -r REGISTRA, --registra REGISTRA
                        <id do local> cadastra os dados do balanço para uma
                        cidade existente.
  -b BALANCO, --balanco BALANCO
                        <id do local> exibe os dados do balanço para uma
                        cidade existente.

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


