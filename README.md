# PomoWork · O robozinho de pausas

Um robozinho que fica no canto da tela e lembra a pessoa de beber água, tomar um cafezinho, levantar e conversar com os colegas, com bom humor.

> **Repositório de portfólio.** Mostra o que o projeto faz. O código-fonte fica em um repositório privado.

![Telas do PomoWork: bom dia, trabalhando, aviso de pausa e despedida](imagens/telas.png)

## A ideia

Um cuidado com o **clima do trabalho**: orientar a hora de pausar e trazer leveza ao dia, **sem vigiar ninguém**.

- Sem cronômetro na tela.
- Sem registro de tempo trabalhado.
- Sem perguntas sobre a pessoa.
- Sem envio de dados pela internet.

## Um dia com o robô

| Momento | O que acontece |
|---|---|
| **A partir das 8:00** | O robô aparece, dá bom dia pelo nome 🙌🏻 e deseja um dia abençoado |
| **Durante o trabalho** | Depois do clique, sai pela lateral, clareando até sumir |
| **Hora da pausa** | Volta com a cor cheia, muda de pose e chama com uma frase sorteada |
| **Volta do almoço** | Brinca com a barriguinha cheia e chama para recomeçar |
| **Fim do expediente** | Coloca a mochila, se despede e vai embora |

Os horários podem ser ajustados por quem usa.

## Lembretes

| Lembrete | Intervalo padrão | Exemplo de recado |
|---|---|---|
| 💧 Água | 40 minutos | "Hora da água! Glub glub!" |
| ☕ Cafezinho e conversa | 1 hora | "Bora tomar um café? É a hora do cafezinho!" |
| 🚻 Banheiro | 2 horas | "Aproveita a voltinha e passa no banheiro." |

Os intervalos são uma escolha do projeto e podem ser ajustados por quem usa.

## Pensado para não atrapalhar

- Fora dos recados, o robô **não ocupa a tela** (há a opção de deixá-lo transparente).
- Avisos próximos aparecem **em um balão só**.
- Sem resposta, o robô **pisca e chama de novo**, sem tirar o foco do teclado.
- A janela **não rouba o foco do teclado**.
- Cada aviso pode ser adiado por 5 minutos.
- **Modo reunião** silencia o robô por 1 hora.
- Tela bloqueada não recebe aviso, e uma ausência longa já conta como pausa.
- O robô pode ser arrastado, escondido ou fechado pelo ícone perto do relógio.

## Tecnologias

| Tecnologia | Para que é usada |
|---|---|
| **Python** | Linguagem do projeto |
| **PySide6** | Janela do robô, balões e ícone perto do relógio |
| **pytest** | Testes automatizados |
| **PyInstaller** | Gera o programa para Windows |

## Como foi construído

1. Definição da ideia e das regras de pausa.
2. Documento do projeto antes do código.
3. Construção em partes, com testes escritos antes de cada comportamento.
4. Ajustes de visual depois de usar o app.

## Situação

Primeira versão funcionando no Windows, com **116 testes automatizados**.

Próximos passos: imagem própria do robô bebendo água e, mais adiante, voz.

## Quer conhecer o código?

O acesso é liberado por convite da autora.

---

© 2026 Júllia Melo. Todos os direitos reservados. O texto e as imagens deste repositório não podem ser usados ou copiados sem autorização.
