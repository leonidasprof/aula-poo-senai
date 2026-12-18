# Missão Pré-venda: Programação Orientada a Objetos em Python

Aula interativa e gamificada que apresenta os conceitos de **classe, objeto, atributo e método** a partir de uma situação real: o sistema que vende os ingressos de uma sessão de cinema.

Material preparado por **Leônidas Leandro de Souza** para a etapa didático-pedagógica do processo seletivo SENAI/PE, Cód. 677, Docente I em Análise e Desenvolvimento de Sistemas.

**Acesse a aula:** https://leonidasprof.github.io/aula-poo-senai/
**Plano de aula em PDF:** https://leonidasprof.github.io/aula-poo-senai/plano-de-aula.pdf

---

## A situação de aprendizagem

Na pré-venda de Vingadores: Doutor Destino, sessões esgotaram em minutos. Por trás de cada ingresso existe um programa que precisa saber quantos lugares cada sessão tem e nunca vender um assento que não existe.

A turma constrói, em Python, a peça central desse sistema: a classe `Sessao`.

## Público

Estudantes no primeiro contato com Programação Orientada a Objetos, que já conhecem variáveis, tipos de dados, condicionais e funções.

## Como a aula está organizada

A página tem 13 etapas, divididas em dois atos. A ideia é separar o entendimento do conceito da escrita do código, para que o aluno chegue à sintaxe já sabendo o que ela representa.

### Ato 1: os conceitos, sem nenhum código

| Etapa | O que acontece |
|---|---|
| Abertura | A missão e a pergunta central: como representar cada sessão de cinema em Python sem repetir código? |
| Cinema sem POO | O aluno vende ingressos num programa feito com variáveis soltas, até a sessão de 40 poltronas chegar a 42 vendidos. Duas poltronas que não existem aparecem fora da sala. |
| O problema | Os dois problemas ganham nome (informação espalhada e regra esquecida) e a POO aparece como solução, com um antes e depois visual. |
| Objeto | Duas salas de cinema desenhadas lado a lado: cada sessão concreta é um objeto. |
| Atributo | A sessão carrega cinco etiquetas ilustradas (filme, sala, horário, capacidade, vendidos). Cada etiqueta é um atributo. |
| Método | Uma sala interativa: a ação de vender 2 ingressos funciona, a de vender 50 é recusada pela regra. |
| Classe | Uma ficha em branco que gera várias sessões preenchidas. A ficha é a classe, cada sessão é um objeto. |

Os conceitos aparecem do concreto para o abstrato: objeto, atributo, método e, por fim, classe.

### Ato 2: os mesmos conceitos em Python

| Etapa | O que acontece |
|---|---|
| Classe em Python | A classe `Sessao` é construída diante da turma, parte por parte, com a explicação de cada linha. O aluno completa `class Sessao:` |
| Objeto em Python | O aluno cria `sessao_19h` chamando a classe pelo nome, e o mapa de assentos aparece. |
| Atributo em Python | `print(sessao_19h.capacidade)` mostra 40. |
| Método em Python | `sessao_19h.vender(2)` vende dois ingressos e restam 38. |
| Desafio final | Um grupo de 40 fãs chega. O aluno consulta os lugares livres e decide qual sessão atende: `sessao_imax.vender(40)`. |
| Fechamento | A frase âncora e a ponte para a próxima aula, sobre herança. |

No código, a ordem segue o que o Python exige: o molde (classe) precisa existir antes de qualquer sessão nascer dele.

## Recursos didáticos da página

**Fixação de conceitos.** Ao fim de cada conceito do ato 1, o aluno arrasta o termo até a resposta correta, entre quatro opções. A resposta certa nunca repete a explicação: ela traz um exemplo novo do cinema (por exemplo, "o horário de início da sessão: 16h" para atributo). As opções erradas são confusões típicas entre os conceitos, e cada uma devolve uma dica. A etapa só avança com o acerto. No celular, também é possível tocar no termo e depois na resposta.

**Laboratórios no estilo Colab.** Cada conceito do ato 2 tem um laboratório com código curto, comentado em português, e uma única lacuna. O aluno pode digitar ou tocar numa das peças sugeridas. Ao executar, ele vê a saída como o Python mostraria e, em caso de erro, a mensagem real do Python traduzida em linguagem simples. Há dicas em três níveis e solução comentada após três tentativas.

**Gamificação.** XP, cinco insígnias, barra de progresso em dois atos e um mapa de assentos que reage a cada execução. Errar nunca tira pontos.

## Metodologias

- Sala de aula invertida: a página é enviada antes da aula.
- Aprendizagem baseada em problema: cada conceito responde a uma parte do problema da pré-venda.
- Storytelling e jornada do herói: o aluno é quem resolve a missão.
- Do concreto ao abstrato: primeiro o cinema e a imagem, depois o código.
- Avaliação formativa: feedback imediato em cada atividade.

## Código de referência

Todos os números exibidos na página correspondem à saída deste código, executado em Python 3.

```python
class Sessao:
    def __init__(self, filme, sala, horario, capacidade):
        self.filme = filme
        self.sala = sala
        self.horario = horario
        self.capacidade = capacidade
        self.vendidos = 0

    def vender(self, quantidade):
        if self.vendidos + quantidade <= self.capacidade:
            self.vendidos = self.vendidos + quantidade
            print(f"{quantidade} ingressos vendidos. Restam {self.disponiveis()}.")
        else:
            print(f"Venda recusada: só restam {self.disponiveis()} assentos.")

    def disponiveis(self):
        return self.capacidade - self.vendidos


sessao_19h = Sessao("Vingadores: Doutor Destino", "Sala 3", "19h", 40)
sessao_imax = Sessao("Vingadores: Doutor Destino", "IMAX", "22h", 60)

print(sessao_19h.capacidade)   # 40
sessao_19h.vender(2)           # 2 ingressos vendidos. Restam 38.
sessao_19h.vender(40)          # Venda recusada: só restam 38 assentos.
sessao_imax.vender(40)         # 40 ingressos vendidos. Restam 20.
```

Frase âncora da aula: **classe é o molde, objeto é a sessão criada, atributo é o que ela guarda, método é o que ela faz.**

## Modo professor

Abrindo a página com `?professor` no fim do endereço, aparece um cronômetro discreto, que se expande ao ser clicado:

https://leonidasprof.github.io/aula-poo-senai/?professor

| Tecla | Ação |
|---|---|
| Setas | avançam e voltam as etapas |
| L | abre o laboratório da etapa |
| Alt + R | preenche a resposta no laboratório |
| F | tela cheia |
| P | mostra ou esconde o modo professor |

O painel do cronômetro também tem botões para pular uma etapa e reiniciar a jornada.

## Aspectos técnicos

- Um único arquivo, `index.html`, com HTML, CSS e JavaScript, sem bibliotecas nem dependências.
- A execução do Python é simulada em JavaScript, com as mesmas saídas e mensagens de erro da linguagem.
- Layout responsivo, testado em computador (1920x1080 e 1366x768) e celular.
- Acessibilidade: alto contraste, navegação por teclado e respeito à preferência de movimento reduzido.
- O arquivo funciona aberto direto no navegador, também sem internet. Nesse caso, apenas as fontes personalizadas são substituídas pelas do sistema.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | A página da aula |
| `plano-de-aula.pdf` | O plano de aula completo |
| `README.md` | Esta descrição |

## Referências

- BACICH, Lilian; MORAN, José (org.). *Metodologias ativas para uma educação inovadora*: uma abordagem teórico-prática. Porto Alegre: Penso, 2018.
- BERGMANN, Jonathan; SAMS, Aaron. *Sala de aula invertida*: uma metodologia ativa de aprendizagem. Rio de Janeiro: LTC, 2016.
- CAMPBELL, Joseph. *O herói de mil faces*. São Paulo: Cultrix/Pensamento, 2007.
- KAPP, Karl M. *The gamification of learning and instruction*. San Francisco: Pfeiffer, 2012.
- MENEZES, Nilo Ney Coutinho. *Introdução à programação com Python*. 3. ed. São Paulo: Novatec, 2019.
- PYTHON SOFTWARE FOUNDATION. *Tutorial do Python: Classes*. Disponível em: https://docs.python.org/pt-br/3/tutorial/classes.html.
- SENAI. Departamento Nacional. *Metodologia SENAI de educação profissional*. Brasília: SENAI/DN, 2013.
